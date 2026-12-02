# 存量项目部署现状盘点（迁移台账）

> 盘点时间：2026-08-27。迁移原则：**理解现状 → 逐个迁移 → 迁移一个释放一个旧端口**。
> 每完成一行就在"状态"列打勾，并更新日期。

## ⚠️ 盘点发现的风险（优先处理）

1. **3 个容器没有重启策略（restart=no），服务器重启后不会自动恢复**：
   - `home-delivery-redis-1`（home-delivery 的缓存/队列）
   - `portrait-mysql-1`、`portrait-redis-1`（portrait 的数据库和缓存）
   → 这就是"重启影响部署"的隐患源头。迁移时由 Dokploy 接管即自动解决；
     未迁移前可临时修复：`docker update --restart unless-stopped <容器名>`
   （2026-08-28 复核+清理：portrait 的 mysql 实际已迁共享实例，孤儿容器为空壳——
   删除前复核 0 表/共享库 9 表，用户确认后已删除容器+卷+portrait_default 网络）
2. **mysql-shared 把 3306 和 3307 同时暴露到 0.0.0.0**：多项目共享库 + 双端口暴露，
   内网可接受但建议迁移期收敛为仅 127.0.0.1 或集群内访问
3. **5 个独立 frpc 容器**（frpc-deploy/frpc-hd/frpc-nc/frpc-mall/ps-frpc）：
   是公网入口隧道，迁移项目时**必须同步改 frp 配置**指向新端口/域名，否则外网断流

## compose 项目（9 个，按建议迁移顺序）

| 顺序 | 项目 | 目录 | 容器构成 | 当前端口 | 复杂度 | 状态 |
|---|---|---|---|---|---|---|
| 1 | captureli-license | /home/coz/captureli-license | 单服务 | 127.0.0.1:8401 | ★ 试点首选 | ✅ 2026-08-27 |
| 2 | inven-monitor | /home/coz/inven-monitor | 单后端 | 127.0.0.1:8400 | ★ | ✅ 2026-08-27 |
| 3 | polystudio | /home/coz/polystudio | 单后端 | 127.0.0.1:8310 | ★ | ✅ 2026-08-27 |
| 4 | name_culture | /home/coz/name_culture | 后端+redis | 127.0.0.1:8500 | ★★ | ✅ 2026-08-28 |
| 5 | pymall-intranet | /home/coz/pymall | 单后端 | 0.0.0.0:9200 | ★★ 有 frpc | ✅ 2026-08-28 |
| 6 | weixin-article-publisher | /home/coz/weixin-article-publisher | publisher+dailyhot | 0.0.0.0:8001 | ★★ | ✅ 2026-08-28 |
| 7 | home-delivery | /home/coz/home-delivery | api+celery×2+redis | 0.0.0.0:8100 | ★★★ celery | ✅ 2026-08-28 |
| 8 | portrait | /home/coz/portrait | 后端+celery+redis | 0.0.0.0:8200 | ★★ | ✅ 2026-08-28 |
| 9 | mysql-shared | /home/coz/mysql-shared | 共享 MySQL | 3306/3307 | ★★★ 依赖方多 | ✅ 2026-08-28 |

## 独立容器（非 compose，需逐一确认归属）

| 容器 | 镜像 | 说明 | 处置 |
|---|---|---|---|
| frpc-deploy / frpc-hd / frpc-nc / frpc-mall / ps-frpc | snowdreamtech/frpc | 公网隧道 | 保持独立，迁移项目时改配置 |
| minio | - | 对象存储 | 保持独立或迁入 Dokploy（有官方模板） |
| dailyhotapi | imsyy/dailyhot-api | 公共服务 API | 可迁入 Dokploy（低优先） |
| xboard | ghcr.io/cedar2025/xboard | 面板（6 个 bind 挂载） | 保持独立，不动 |

## 每个项目的迁移流程（通用）

1. 读项目目录的 compose 文件 + .env，记录：镜像构建方式、环境变量、volume、依赖（mysql/redis/frp）
2. 仓库接入中央流水线（复制 examples/project-ci.yml，改 project-name）
3. Dokploy 建 Compose 服务（镜像 ghcr.io/coolcrow/<name>-backend:staging-latest，
   **service 里必须加 `pull_policy: always`**，volume 用 external 挂旧卷保数据）
4. 仓库配置 secret `DOKPLOY_API_KEY` + 变量 `DOKPLOY_API_URL`（或复用账号级配置）
5. ci.yml 填 `dokploy-compose-id`（Dokploy API 创建后返回的 composeId）
6. 验证新部署健康（日志 + 接口探活）
7. **有 frp 的项目**：改 frpc 配置指向新入口，验证外网访问
8. 停旧 compose（`docker compose stop`，先不删），观察 1-2 天
9. 确认稳定后 `docker compose down`，释放旧端口，台账打勾

### captureli-license 迁移备忘（试点，2026-08-27 完成）

- 仓库：coolcrow/captureli-license（私有，源码已 git 化推送）
- Dokploy：project=captureli / composeId=xs70P1RqjF0qhvD6UKh8w
- 数据：外部卷 captureli-license_license_data（licenses.db 原样保留，零拷贝）
- frp：frpc-hd 127.0.0.1:8401 → 公网 8094，配置零改动
- 已知问题：WECHAT_MERCHANT_PRIVATE_KEY_PEM 路径悬空（/home/ubuntu/...，迁移前就存在，
  如启用微信支付需提供 pem 并放入数据卷后改 env）
- 遗留：production job 目前复用 staging 的 composeId；启用 tag 发布时需为生产单独建
  compose 服务（image 用 production-latest）并替换变量

### inven-monitor 迁移备忘（2026-08-27 完成）

- 仓库：coolcrow/inven-monitor（私有，源码已 git 化推送，main 分支）
- Dokploy：project=inven-monitor / composeId=xMcuwc4YGWkWn_08jsTar
- 数据：外部卷 inven-monitor_certs_data + inven-monitor_uploads_data 原样保留
- 数据库：共享 mysql-shared（192.168.31.114:3306/inven_monitor），Dokploy env 里
  DATABASE_URL 显式指向 192.168.31.114（不能用 .env 里的 127.0.0.1）
- frp：frpc-hd 127.0.0.1:8400 → 公网 8093（inven-monitor.aibolt.tech），配置零改动
- runner：/home/coz/actions-runner-inven-monitor（coolcrow 无 sudo 权限，改用
  systemd --user + linger 常驻；captureli 的 runner 是系统级服务，两者并存）
- conftest 改造：TEST_DB_URL 支持环境变量注入 + 会话级自动建 schema（对齐
  scripts/init_test_db.py），中央模板的 test-backend-mysql job 可直接跑
- ✅ 测试已修复（同日 90e6b70）：16 个陈旧断言更新至 v2 商业模式语义，
  全量 671 passed + 1 xfail（xfail 记录已知 bug：员工注册未校验 from_store 租户类型，
  传品牌 id 会把员工建进品牌租户，待修）
- ⚠️ 存量问题（迁移前 2026-08-25 即存在，非迁移引入）：启动 bootstrap 报
  "Multiple rows were found when one or none was required"，非致命（被捕获、服务正常）；
  已排除超管/套餐/邀请码/演示数据等全部 scalar_one 查找，精确定位需给 bootstrap.py
  的 logger.error 加 exc_info 后重启看 traceback
- 备注：测试套件较慢（db fixture 每用例 TRUNCATE 全部 45 张表，全量 12-45 分钟，
  磁盘压力大时显著变慢），后续可按模块声明依赖表优化
- 旧 compose：已 stop 未 down（docker-compose.intranet.yml），观察 1-2 天稳定后
  `docker compose -f docker-compose.intranet.yml down` 清理（8400 端口已被新服务占用，无冲突）

### polystudio 迁移备忘（2026-08-27 完成，零停机切换）

- 仓库：coolcrow/PolyStudio（已有 git 历史与 CI，未重推全量）
- Dokploy：project=polystudio / composeId=7n7X9ffyO1e6gSGDF_gcj
- 流水线拆分：**后端走中央流水线（backend-cd.yml）**；前端仍走 deploy.yml 的
  cvm-edge job（GH runner 构建 → scp → CVM 静态托管），两条链路并存
- 原 ci.yml 恢复为测试流水线（前端 + PR 后端门禁），中央流水线在 backend-cd.yml
- 数据：外部卷 polystudio_storage_data（129M 生成媒体）零拷贝共享；MySQL 专用账号
  polystudio@mysql-shared
- frp：ps-frpc 经 docker 网络别名 `ps_backend:8000` 直连（非宿主端口）——
  新容器接入同一外部网络 polystudio_polystudio_internal 并接管别名，frp 配置零改动
- 切换方式：新容器先以 ps_backend_new 别名 + 8311 并行验证 → 停旧 → 改别名/端口
  重部署，**停机仅 3 秒**（生产服务推荐此模式）
- 首次部署 ghcr 拉取极慢（1.7GB 镜像 ~1MB/min，凌晨时段）：改用服务器本地构建镜像
  + 临时去 pull_policy 完成首部署；
  ✅ 已修复并实测验证（08-28）：完整组合 = 中央模板构建后 `--load` 落本机 daemon
  （bc80967）+ compose `pull_policy: missing`（三项目已统一修改）——实测容器
  3 秒重建、镜像 ID 与 CI 构建产物一致，ACR 方案不再需要；
  原理备注：--load 导出未压缩层，digest 与 ghcr 压缩 blob 不匹配，故
  pull_policy: always 的 "Already exists" 命中不了本地构建层（实测大层仍重新下载），
  必须用 missing 让 compose 直用本地 tag 跳过拉取
  ⚠️ 夜间 github.com 劣化会拖垮 runner checkout（08-28 01:00-01:58 实测中断，
  验证运行因此重跑过一次）；Mac 本机代理 127.0.0.1:7897 可用，服务器经 LAN
  （192.168.31.98:7897）待代理开启 Allow LAN 后可配 git http proxy
- 旧 deploy.yml 的 intranet-backend job（CVM 跳板 SSH 构建）已移除
- 中央模板新增 test-apt-packages 输入（cv2 测试需要 libgl1，f12ede0）
- 旧 compose：已 stop 未 down，观察 1-2 天后清理（ps-frpc 依赖的
  polystudio_polystudio_internal 网络不会被 down 移除，新容器仍在用）
- ✅ 安全加固（08-28）：remote URL 已去除内嵌 PAT（改干净 URL，服务器推送走
  credential helper 注入，不入配置文件）；
  ⚠️ 该全权限 PAT 本身仍有效，需在 GitHub → Settings → Developer settings →
  Tokens 手动吊销轮换（无法代操作，属账号级操作）

### name_culture 迁移备忘（2026-08-28 完成，7 秒切换）

- 仓库：coolcrow/name_culture（新建私有仓库 + git 化首推，211 文件）
- Dokploy：project=name_culture / composeId=3VkpvqqToHpvj3qZJPSc5
- 双服务：backend + redis（128mb LRU 缓存）；MySQL 走共享实例（root 账号）
- 数据：bind mount 绝对路径零拷贝（static 1.9M / data 16K / redis RDB 12K）
- frp：frpc-nc 127.0.0.1:8500 → CVM 8095 → nc_nginx → name-culture.aibolt.tech，零改动
- 切换：8501 并行验证（health/db/redis 全绿）→ 停旧双容器 → 8500 + redis
  数据目录 + APP_NAME 修正 → **7 秒恢复**，公网 200
- 测试修复：get_mp_access_token 测试 patch get_sync 隔离 DB 依赖（CI 无库环境
  下连接错误先于凭证检查抛出）
- ⚠️ Dokploy 注入坑：Dokploy 会向 compose 的 .env 注入 APP_NAME=<appName>，
  覆盖 pydantic 默认值——app_name 有展示意义的项目需在 environment 显式声明
- 网络事件：测试修复推送撞上第二轮 github.com 中断（08-28 02:45+），经
  Mac LAN 克隆服务器仓库 + 本机代理中转推送解决；runner checkout 抓到窗口幸存
- 旧 compose：已 stop 未 down（backend+redis），观察后清理

### pymall-intranet 迁移备忘（2026-08-28 完成，6 秒切换）

- 仓库：coolcrow/pymall（新建私有仓库 + git 化首推，234 文件）
- Dokploy：project=pymall / composeId=jMBH89rv1ZtE4wbdiu0oD
- 范围：仅内网 API 容器（web/admin/h5 留在 CVM 全栈 compose；admin-web/h5 构建
  走存量 CI 的 GH-hosted job，backend job 改 PR-only 避免与中央流水线重复）
- 数据：bind mount 绝对路径零拷贝（certs 12K / backups 44K / uploads 2.2M）
- frp：frpc-mall 经 **172.17.0.1:9200**（docker0 网关而非 127.0.0.1）→ CVM 8097
  → mall.aibolt.tech——新容器保持 0.0.0.0:9200 绑定即**零 frp 改动**
  （台账原担心的"必须同步改 frp"在保持端口绑定的前提下不需要）
- 切换：9201 并行验证 → 停旧 → 9200 → **6 秒恢复**，公网 200（frp 链路实测）
- 测试：SQLite 内存库（StaticPool，无需 MySQL job）；test-apt-packages:
  fonts-noto-cjk（海报渲染中文字体，存量 CI 同款依赖）
- 坑：`git commit -am` 不包含新文件——backend-cd.yml 首次漏提（workflow 未注册），
  补提解决；新文件必须显式 git add
- 旧容器：pymall-api-intranet 已 stop 未 down

### weixin-article-publisher 迁移备忘（2026-08-28 完成，3 秒切换）

- 仓库：coolcrow/weixin-article-publisher（新建私有仓库 + git 化，242 文件）
- Dokploy：project=weixin-article-publisher / composeId=hT_tLf9G8cUZoq9SNYeqL
- 双服务：publisher（构建型，源码根目录）+ dailyhot（imsyy/dailyhot-api 现成镜像，
  容器网络 DNS 互访 http://dailyhot:6688）
- **无 frp**：纯内网服务，Chrome 扩展（extension/ 源码在仓库）经
  http://192.168.31.114:8001 直连，保持 0.0.0.0 绑定即零改动
- MySQL：host.docker.internal（host-gateway）→ 宿主 mysql-shared，
  extra_hosts 保持原配置零改动；whisper 死 URL（deferred）保持原样
- 切换：8002 并行验证（health + dailyhot 网络互通）→ 停旧双容器 → 8001
  → **3 秒恢复**
- 测试：conftest 增加 TEST_DB_URL 解析（中央模板 MySQL job 约定，同 inven-monitor），
  测试库 article_app_test；needs-mysql: true
- 坑①：Dockerfile `COPY .env .` 在 CI 必挂（.env 被 gitignore）——改 `.env*` 通配，
  运行期配置以容器 env 为准
- 坑②：ssh heredoc 嵌套引号会被 shell 吃掉引号导致脚本挂（且 git add 在补丁失败后
  仍执行，把 extension.pem 私钥暂存了，幸未提交）——多行补丁一律走本地编辑 + scp
- ⚠️ 安全备注：JWT_SECRET=your-jwt-secret-change-me（弱占位符）在生产运行，
  建议轮换（会使现有登录 token 失效，需用户择机操作）
- 独立容器 dailyhotapi（0.0.0.0:6688）不属于本 compose，未动
- 旧 compose：已 stop 未 down（publisher+dailyhot 双容器）

### home-delivery 迁移备忘（2026-08-28 完成，6 秒切换，首个 celery 项目）

- 仓库：coolcrow/home-delivery（已有历史仓库，**master 分支**保持原约定；同步了
  服务器侧 17 天漂移 + migrations SQL 首次入库）
- Dokploy：project=home-delivery / composeId=RZe4zbC5m-M5mBAxTGJri
- 四服务：api + celery-worker + celery-beat + redis——worker/beat 与 api 同镜像
  不同 command；切换前检查 redis 队列深度（=0 无损窗口）
- 切换：8101 四容器并行验证（worker Connected/ready + beat 调度正常）→
  停旧 → 8100 + redis 6380 → **6 秒恢复**；frp（frpc-hd 8100→8090）零改动
- 测试修复（22→6→0 三轮）：根因是**生产库手动加列**（coach_cash/car_cash/
  cash_status）而模型/迁移/测试内联 DDL 全没跟上——修复 = 测试 DDL 对齐生产
  列集 + 种子/断言从 amount 迁到 cash/coach_cash 语义
- pyproject 修复：setuptools 显式包发现（app*，多顶层目录下 pip install . 必炸）
  + fakeredis 移入主依赖（测试容器直跑）
- ✅ 代理方案（08-28 定稿）：三层覆盖——①宿主侧 ~/.gitconfig + /etc/gitconfig；
  ②runner 容器侧由中央模板注入 job env HTTPS_PROXY/HTTP_PROXY/NO_PROXY（263f383，
  容器内 git/pip 确定性走代理，不依赖 runner 的 HOME/gitconfig 拷贝机制——该机制
  时灵时不灵，job env 是唯一可靠注入通道）；③验证运行 33143189447 全绿且日志
  实锤 env 已注入 step 环境。前提是 Mac 代理在线——CI 只在 push 后运行而 push
  必然来自开着的 Mac，天然满足；Mac 换 IP 需改模板 proxy 默认值（建议绑静态 IP）
- 数据：static bind mount（1.8M）零拷贝；MySQL 专用账号 hd@mysql-shared
- 旧 compose：已 stop 未 down（api/worker/beat/redis 四容器）

### portrait 迁移备忘（2026-08-28 完成，9 秒切换）

- 仓库：coolcrow/portrait（新建私有仓库 + git 化，89 文件）
- Dokploy：project=portrait / composeId=GpJ4G_p6iUEfXYxjUCatL
- 三服务：backend（uvicorn 2 workers）+ celery-worker（concurrency=2）+ redis
  （127.0.0.1:6381，无 beat——比 home-delivery 简单一档）
- 数据：insightface_models 外部卷 601M 零拷贝挂载（并行阶段已验证容器内可见）；
  DB 在共享实例（9 表 0.3MB，root 账号）
- frp：frpc-hd 127.0.0.1:8200 → CVM 8091 → portrait.aibolt.tech，保持绑定零改动
- 切换：8201 并行验证 → 停旧三容器 → 8200 + redis 6381 → **9 秒恢复**，公网 200
- 测试：项目此前**无测试**——新建冒烟测试（import app.main 验证依赖链）+
  conftest（env 兜底 + **sys.path 注入 backend/**：pytest prepend 只插 tests/，
  app 包必须手动入 path，home-delivery 同款必备项）+ pytest.ini
- 敏感文件 admin_credentials.txt（含明文管理员密码）已 gitignore 未入库
- test-apt-packages: build-essential libgl1 libglib2.0（insightface 原生依赖）
- ✅ 孤儿已清理（08-28 用户确认）：portrait-mysql-1 + portrait_mysql_data 卷 +
  portrait_default 网络（删除前复核 0 表空壳；模型卷 600M 不受影响）
- 旧 compose：已 stop 未 down（backend/celery-worker/redis）

### mysql-shared 迁移备忘（2026-08-28 完成，~7 秒断连窗口，9/9 收官）

- 无仓库/CI 环节（纯基础设施接管）：Dokploy project=mysql-shared /
  composeId=luWRC_r5FanBxqUwso22E
- 同卷接管：external 卷 mysql-shared_mysql-data 数据零移动；镜像 mysql:8.0
  用本地 8.0.46（pull_policy: missing 防版本漂移）；init-users.sql 绝对路径 bind
- 配置原样复制：4G buffer pool / max-connections 400 / utf8mb4 /
  skip-name-resolve / 双端口 3306+3307（3307 切换前有活跃连接，保留）
- 切换序列：backup.sh 全量备份（2.6M）→ 停旧 → 部署 → **15:20:47 停旧 →
  15:20:54 ready，总断连约 7 秒**
- 验证：版本 8.0.46 一致、七大应用全部健康（hd database:ok 实证重连）、
  连接池惰性恢复（初始 19 条逐步增长）
- ✅ 3307 客户端身份已查明（08-28 15:30 复核）：服务器侧无任何活跃配置/容器
  引用 3307（仅 home-delivery 死备份目录与映射自身）——切换前那条连接应为
  外部/管理端客户端（Navicat 类）；端口保留可用，重连即恢复，无服务依赖风险
- 旧容器 mysql-shared 已 stop 未删（回滚保险：docker start mysql-shared）
- 备份位置：/mnt/data/apps/mysql-shared/backups/（backup.sh，14 天保留）
- 服务清单（11 库）：data_engine / home_delivery / inven_monitor /
  name_culture / ntaoke_db / oneapi / polystudio / portrait / pymall /
  warehouse_kpi / weixin_publisher

## ✅ 迁移收官（2026-08-28 17:50 CST）

八个旧 compose 已全部 down（严格无 -v），后置验证：七应用 + 共享 MySQL
健康全绿、关键数据卷完好（mysql-shared_mysql-data / portrait_insightface_models /
polystudio_storage_data / captureli-license_license_data）、旧容器全部清除。
两个未能删除的旧网络（均为正常现象）：
- polystudio_polystudio_internal：ps-frpc + 新 backend 在用（frp 链路依赖，保留即正确）
- portrait_default：被孤儿 portrait-mysql-1 占用（孤儿清理后自动可删）
**迁移战役 9/9 完成。**

### corps_portal 官网接入（2026-08-28，CI/CD 平台第 10 个项目）

- 仓库：coolcrow/corps_portal（原纯本地仓库，建远程 + WIP 一并提交对齐线上——
  线上已含第 6 款产品 pymall，git 落后会导致首部署回退）
- 部署目标：CVM ubuntu@43.139.120.168:/var/www/corps_portal（nginx 静态托管
  www.aibolt.tech，Next.js `output: 'export'` 静态导出）
- 流水线：GH-hosted 构建 → tar → scp → **CVM 原子切换**（sudo mv + chown
  交还 ubuntu）→ 公网 version.txt 验证
- Secrets：CVM_HOST / CVM_USER / CVM_SSH_KEY（Mac id_rsa 注入）
- 首次自动部署 7014ade 已验证；**此后改官网 = push main 即发布**
- 坑：/var/www 为 root 属主，ubuntu 的 mv/mkdir 被拒（手动 deploy.sh 只
  rsync 进子目录从未触发）——切换步骤带 sudo 解决
- 原手动部署入口 deploy/deploy.sh 保留可用（紧急绕开 CI 时用）

## 前端自动化补齐（2026-08-28 完成，治理决策执行完毕）

架构认知：CVM 上 `nc_nginx` 容器为公网总入口（80/443），各前端为静态目录
挂载进容器；pymall web 走独立的 pymall-web-1 容器。

**治理决策（用户 08-28 拍板）**：nc/inven 前端源码并入部署仓库 + **双向
paths 条件触发**（改后端不碰前端、反之亦然）；~~portrait 前端暂缓（未实施）~~
→ ✅ portrait 前端已于 2026-12-02 补齐（见文末备忘）。
→ 此后前端开发在部署仓库进行（name_culture / inven-monitor），
旧开发仓库 name-culture / inven_monitor_saas 转遗留（建议归档）。

已自动化（build→scp→rsync→version.txt 验证，GH-hosted runner）：
- **corps_portal 官网**：www.aibolt.tech ✓（原子切换，deploy/deploy.sh 备用）
- **pymall web**（admin+h5 双构建）→ /srv/pymall/* ✓ 48e1d2b
- **home-delivery admin** → /home/ubuntu/home-delivery-admin（d2d 裸域）✓
- **captureli 页面**：web/ 静态入库 → /var/www/captureli ✓
- **nc（name_culture）**：admin-web + uni-app H5 → admin-dist + h5 ✓ 08018b0
  （H5 源码=uni-app/ 而非 h5/——线上 uni.*.css 为证）
- **inven（inven-monitor）**：admin-web + landing → webroot ✓ 27e7b88
  （源码自 saas 开发线并入；backend paths 用显式清单——根级布局无法反向排除）
- polystudio ps2（迁移期已自动化）✓

坑（新增）：web/ 类目录加入仓库必给 pyproject 补 `[tool.setuptools.packages.find]`；
deploy workflow 的 paths 过滤改动自身文件会触发一次过渡部署（一次性成本）。

### tokensuit 接入（2026-08-29，CI/CD 平台第 11 个项目）

- 仓库：coolcrow/tokensuit（新建私有仓库 + git 化，204 文件）
- Dokploy：project=tokensuit / composeId=Ik5-nSc3Un90i84nhSi0M
- 六服务：gateway×2 副本（healthcheck）+ console + worker + redis（AOF + 密码
  + noeviction 256mb）+ web（nginx 静态 + 反代 console），同一镜像不同 command
- MySQL：共享实例（13 表，root 账号）；Redis 独立带密码 + AOF 持久化
- skip-tests: true——Python 3.14 + uv.lock + 真实 Redis/Mongo 测试基建与中央
  模板不兼容，先跑构建→部署链路，测试入 CI 待项目稳定后适配
- 坑①：Dokploy compose 漏 redis 服务的 `environment: REDIS_PASSWORD` 声明
  → healthcheck 读不到密码 → 全栈起不来
- 坑②：REDIS_URL 用旧容器名 `tokensuit-redis` 做 hostname → Dokploy 网络
  DNS 名是 `redis`（compose 服务名）→ worker 反复 restart
- 坑③：细粒度 token 缺 `workflows` scope → 无法推 workflow 文件到 GitHub
  → 走 Mac OAuth（gh CLI）推送解决；后续可给 token 补该权限
- 独立容器保留：tokensuit-frpc（隧道）、tokensuit-one-api（API 聚合）、
  tokensuit-mock-upstream（负载测试）——不属于 compose 范围
- 中央模板新增：`skip-tests` 输入（测试基建未就绪项目的过渡方案）

## 分层发布（2026-08-29 实施，9 项目全覆盖）

**用法**：
- push `dev` → 快速通道（跳过测试，直接构建+部署，~1 分钟）
- push `main` → 完整流水线（测试全绿才发，~5-18 分钟）
- 日常迭代在 dev 分支，确认稳定后 `git checkout main && git merge dev && git push`

**实现**：每项目 `.github/workflows/deploy-dev.yml`（push dev 分支触发，
使用中央模板 + `skip-tests: true`，部署到同一 composeId），dev 分支已创建。

**适用项目**（9 个）：inven-monitor / PolyStudio / name_culture / pymall /
weixin-article-publisher / home-delivery / portrait / captureli-license / tokensuit

### 技术债四项清偿（2026-08-29 全部完成）

- ✅ **bootstrap Multiple rows 根因修复**：brand_store 表 (demo品牌, 示例门店)
  存在 3 行重复（无唯一约束 + 历史多次重启各插一行）→ scalar_one_or_none 必炸
  → bootstrap 整体跳过。修复 = 幂等去重（保留最早行清理重复），部署后日志实证
  "清理 2 行重复"。附带：loguru 不认 stdlib 的 exc_info，traceback 需用
  logger.exception()
- ✅ **from_store 租户类型校验**：员工注册路径加 tenant_type != store 拒绝
  （原传品牌 id 会把员工建进品牌租户）；xfail 解除，测试转正通过
- ✅ **测试性能**：conftest 清理从逐表 TRUNCATE（每表一次 DDL+fsync，
  671×45≈3 万次造成 IO 风暴，极端时 45 分钟）改为**单事务批量 DELETE**
  （整个清理一次落盘），实测测试 job 稳定 430 秒
- ✅ **3307 端口收敛**：Dokploy mysql compose 移除 3307 映射（查明无服务
  依赖，仅外部管理端曾用），重建后应用连接无感

## seal 图片盖章工具（CI/CD 平台第 12 个项目，2026-08-30 接入）

- 仓库：coolcrow/seal（src/ 模板 + build.mjs 零依赖拼装，产物自包含单文件）
- 部署目标：CVM ubuntu@43.139.120.168:/home/ubuntu/seal（nc_nginx 挂载
  /usr/share/nginx/html/seal:ro）
- 域名：seal.aibolt.tech（A → 43.139.120.168，Let's Encrypt HTTP-01，
  acme.sh install-cert 到 name_culture/nginx/certs/seal-*.pem，自动续期已挂 reloadcmd）
- 流水线：deploy-static.yml——GH-hosted，scp 到 ~/seal/.tmpdeploy 后逐文件同盘 mv
  （原子替换），服务端 gzip -9 -k 生成 .gz（nginx gzip_static on 分发，传输量 -66%），
  验证 = 服务器 md5 + 公网全页面 200 双重比对
- Secrets：CVM_HOST / CVM_USER / CVM_SSH_KEY（同 corps_portal 三件）
- 工具集：/stamp/ 盖章（多章/骑缝章/A4拼版/抠图/扫描件增强）、/id-photo/ 证件照、
  /watermark/ 批量水印、/pdf/ PDF工具（合并/拆分/压缩/转图/图转PDF）

### ⚠️ nc_nginx 容器挂载清单（重建时必须全部包含）

2026-09-15 故障：容器被重建时丢失 seal 挂载 + conf.d 中新增的
00-server-tokens-off.conf 与主配置 server_tokens 重复导致崩溃。
**重建 nc_nginx 时必须核对以下全部挂载：**

```bash
docker run -d --name nc_nginx \
  --network name_culture_default \
  -p 80:80 -p 443:443 \
  --restart unless-stopped \
  -v /home/ubuntu/landing-site:/usr/share/nginx/html/aibolt-landing:ro \
  -v /var/www/captureli:/var/www/captureli:ro \
  -v /home/ubuntu/portrait-h5:/usr/share/nginx/html/portrait:ro \
  -v /home/ubuntu/name_culture/nginx/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /home/ubuntu/name_culture/nginx/conf.d:/etc/nginx/conf.d:ro \
  -v /home/ubuntu/name_culture/admin-dist:/usr/share/nginx/html/admin:ro \
  -v /home/ubuntu/inven-monitor/webroot:/usr/share/nginx/html/inven-monitor:ro \
  -v /home/ubuntu/home-delivery-admin:/usr/share/nginx/html/d2d:ro \
  -v /home/ubuntu/portrait-admin:/usr/share/nginx/html/portrait-admin:ro \
  -v /home/ubuntu/name_culture/nginx/certs:/etc/nginx/certs:ro \
  -v /home/ubuntu/name_culture/h5:/usr/share/nginx/html/h5:ro \
  -v /home/ubuntu/name_culture/landing:/usr/share/nginx/html/landing:ro \
  -v /home/ubuntu/seal:/usr/share/nginx/html/seal:ro \
  $(docker inspect nc_nginx --format '{{.Image}}')
```

注意事项：
- conf.d 目录中不得有与主配置 nginx.conf 重复的指令（如 server_tokens）
- seal 挂载在最后，新增工具时追加到 ~/seal/ 下即可（nginx try_files 自动发现）
- 重建前先 `docker inspect nc_nginx > /tmp/backup.json` 保存当前配置
- 坑：GH-hosted runner 的 ~/.ssh 属 root，密钥必须写 $RUNNER_TEMP
- 坑：d2d-subdomains 证书是三商户多 SAN 而非泛域名——新 *.d2d 站点不能直接复用

### pump_sm 接入备忘（2026-11-01，搁置遗留系统环境重建，非迁移）

- 仓库：coolcrow/pump_sm（新建私有仓库，干净历史首提交——旧目录 pump_sm_orig 含明文密码不外带）
- 业务：旧版 2C 短信运营门户（Flask 2.2/SQLAlchemy 2.0/py3.10，4 进程入口：web/schedule/persist×2 + celery）
- Dokploy：project=pump-sm（0bIpZHUeyGW6fuJ-tbKcD）/ composeId=uCRXGE2W0neDAXh1kdFdO，端口 **8600**
- 部署形态：单镜像 8 服务（web/schedule/persist×2/celery + **缺失组件 mock×3**）；skip-tests 过渡
  （py3.12 测试容器装不了老 gevent；本地已用 py3.10+freeze 快照完成 S1-S5 全链路冒烟）
- 中间件**专用而非共享**：pump-sm-mysql(13306)/redis(16379)/rabbitmq(5673,15673)/jasmin 0.10.14×2(14001/14002)
  ——deploy/local/docker-compose.yml 自管，restart=unless-stopped；未迁 mysql-shared（后续可选）
- 关键缺口（待找回/重写，暂以镜像内 deploy/local/mocks/ 替代）：①泵进程（消费 submit.portal.all）
  ②自研 smpp-mgr 包装服务（portal 的 JASMIN 地址实际指向它，非 Jasmin 原生 REST）
- 坑：gh api 调 registration-token 必须 -X POST（默认 GET 返回 404 误报无权限）；
  DOKPLOY_API_URL 变量不带 /api（模板自拼，带 /api 会变 /api/api/ 404）；
  runner 目录 cp 源必须选实体文件布局（weixin 是符号链接布局，cp -a 会复制出指向原目录的假 runner）

### pump_sm 去Mock化：真实组件上线（2026-11-01 晚）

- 两个遗失组件按协议重写并替换部署里的 mock：`pump_sm_pump_service.py`（MQ→jasmin HTTP /send，
  DLR 走 jasmin dlr-thrower 原生 AMQP 链）+ `pump_sm_smpp_mgr_service.py`（jcli telnet 可编程驱动）
- 真实历史数据已从 legacy tarball 恢复（mysql:5.7 datadir 中转法，5 用户/207 表）
- 通用坑（jasmin 0.10.14）：SMPP 密码≤8字节；messaging 交换机 durable=False 且只能由 jasmin 声明；
  容器注入 rabbit 凭据须整目录挂载 /etc/jasmin（单文件挂载与 entrypoint 的 sed -i 不兼容）

### pump_sm SMPP 运营商模拟器上线（2026-11-01 深夜收官）

- jasmin-dcr2 卸下"运营商"角色回归 DCR2 节点本位；运营商由 `pump_sm_smpp_simulator.py` 接管
  （smpp.pdu3 编解码 + 号段规则 + 延迟 deliver_sm 标准回执），容器化随 backend 镜像部署
- 终态回执链首次全通：sim→dcr1(dlr-thrower)→rabbit→persist→DB（DELIVRD/UNDELIV/REJECTD 精确落库）
- **通用级大坑：jasmin 的 txamqp 存在 py3 字节长度缺陷**——AMQP 属性表字符串按字符数而非 UTF-8
  字节数声明长度，中文文本直接打死 Rabbit 的 parse_table（channel 崩→连接断）。凡与 jasmin 0.10
  联动的 AMQP 消息，headers 中的字符串必须 ASCII 化
- rabbit 镜像定版 3.8（jasmin 同代）；jasmin /etc/jasmin/store 必须显式 bind（镜像 VOLUME 声明
  会以匿名卷盖住父目录挂载，容器重建即失忆）；jcli 改配置后必须验 persist 落盘文件

### pump_sm 红色档加固（2026-11-02 凌晨）

- 生产 SQL echo 归零（新增 container profile）；celery worker 同步关闭
- jcli 弃默认口令（md5 入 cfg + compose command 经 .env 插值注入 `-p`）——**关键机制**：jasmind 启动
  用 `-u/-p` 自登录执行 profile 自动加载，改密码不同步此参数 = 每次重启配置全空
- jasmin 日志落主机 + 全服务 json-file 10m×3 限额；MySQL 每日备份（04:30，/mnt/data/projects/backups）
- 巡检告警 cron（*/5：容器/队列深度/连接器消费者/当日分表/悬挂单/磁盘→企微 webhook 可配）
- **巡检首跑立功**：130 条 state=0 计费悬挂单——免费路由(rate 0)下 jasmin 无 bill 回调、门户预扣单
  结构性无人核销（对账缺口实锤，已列中期优化项）；历史测试单已核销归档

### pump_sm 短期档完成（2026-11-02 凌晨）

- **CI 端到端冒烟 job 上线**（smoke-e2e：登录→发送→模拟器→DLR→DB 终态断言）——首飞即捕获 mgr
  /user/detail 响应结构缺陷（portal 依赖嵌套 group.gid/max_bindings/enabled/route_list，已补全）；
  发送端点 imp_sms_task 实为无 CSRF 纯表单（考古确认）
- persist 双进程 SQL 参数化（表名白名单校验）；毒消息改 reject+死信日志（不再无限重投卡死队列）；
  mid→表名映射 TTL 3→7 天
- celery 容器退场（代码保留；确认全库无 .delay/.apply_async 生产者）
- 对账脚本上线（cron 05:00）：免费路由阶段悬挂单>24h 免单归档 + jasmin/门户余额差异告警
  （真实计费通道接入后第一步自动核销必须下线，改强告警——已写入脚本头部注释）

### pump_sm 中期档①②（2026-11-02）

- **MySQL 收编 mysql-shared 完成**：pump_sm_db 落共享实例（root/my-secret-pw，3306），应用容器已切流并
  三重验证（login/全链路冒烟/shared 落库）；strict 模式差异用会话级 sql_mode（pymysql init_command）
  对齐专用库行为，零 schema 改动；专用库 pump-sm-mysql(13306) 保留运行作热备——回滚=compose 改回
  两行 DB env + deploy，分钟级
- 运维目标统一 ~/.pump_sm_ops.env（备份/巡检/对账/冒烟四脚本 source），切流与回滚只动这一个文件
- jasmin 用户密码随机化（SMPP 8 字节限制内 per-user 生成，Channel 与 jasmin 双写同步）
- alembic 基线入库（63c6f36584c1，已 stamp；动态分表类不在 metadata，天然排除）
- 巡检新增 CARRIER jcli 真实绑定态（捕获"有消费者但会话僵死"盲区）
- 网络事件：mihomo 上游僵死导致 github.com RST（api.github.com 不受影响）——重启 mihomo 即愈，
  git 推送失败先查代理服务再怀疑网络

### pump_sm 中期档②（2026-11-02 早）

- 监控栈：prometheus 19090 / grafana 13000（admin/pump_sm_grafana），采集 node+mysql-shared+redis+
  rabbit(插件15692)+jasmin(/metrics×2)，看板自动供给；告警仍走 cron 巡检单一路径
- 存量客户 jasmin 重建工具（随机密码 Channel/jasmin 双写，超时回查加固——mgr 建号多轮 jcli 会话
  客户端超时须≥60s，超时≠失败）；alice/lucy/lily 网关侧已就绪
- 通用坑：rabbit 任何重启（含启插件）都会连带非 durable 的 messaging 交换机消失，
  恢复=重启 jasmin+应用容器全量（实测 3 分钟全绿）

### pump_sm sign HMAC 化（2026-11-02）

- create_sign = HMAC-SHA256(SECRET_KEY, payload)，格式 hmac$<hex64>；14 处写入点全量替换
  （含 create_password as create_sign 的两处别名导入）；verify_sign 双格式兼容
- 历史数据重签：users+consume_his 全量 → hmac 格式（md5 残留 0）
- **两个踩坑（重签类迁移通用）**：①payload 必须与校验端逐字一致——NULL 兜底差异即全军覆没
  （lucy 被 ban 接口误封即此）；②重签必须用**生产 SECRET_KEY**（本地 dev 默认 key 签出的
  签名容器全部校验失败，且 smoke 不覆盖 verify 环节拦不住）——事后补了容器侧 verify 终验
- 决策记档：公网入口暂不开放（内网测试期）；真实通道暂不接（模拟器即长期测试载体）

## 新增项目（非迁移，直接中央流水线）

| 项目 | 仓库 | Dokploy | 端口 | runner | 数据库 | 状态 |
|---|---|---|---|---|---|---|
| retireclock | coolcrow/retireclock | composeId=SDyEpX5JZW6Muu0xzywFi | 8601 | actions-runner-retireclock | mysql-shared/retireclock（专用账号） | ✅ 2026-11-18 |

### retireclock 接入备忘（2026-11-18）

- 后端 FastAPI：/healthz、/api/track（埋点）、/api/config（策略热更下发）、
  /api/wxacode + /api/subscribe/send（WECHAT_APPID/SECRET 凭据门控，未配 503）
- 凭据文件：服务器 ~/retireclock-backend.env（DATABASE_URL/TEST_DB_URL，600）
- compose 必须 `env_file: - .env`，否则 Dokploy env 字段不进容器（踩坑：默认 URL 落 127.0.0.1）
- runner 全新解压安装（cp -r 旧 runner 会带版本目录符号链接与 .runner_migrated，不可用；
  externals 去重软链指向 /mnt/data 共享副本会导致容器 job 挂载 /__e/node24 失败——需真实目录）
- 首次 ghcr 推送 250MB 镜像经代理约 25 分钟，可能撞中央模板 25min 超时；重跑续传即可
- gh api 取 runner registration-token 必须显式 -X POST（默认 GET 返回 404）

### retireclock 公网入口预置（2026-11-18，待 DNS 激活）

- 隧道：frpc-rc 独立容器（不并入 frpc-hd，零爆炸半径），127.0.0.1:8601 → CVM remotePort 8106
  （8096 已被占用——frpc 配置清单要含 CVM 本地监听，不能只看 frpc 目录）
- CVM 已备：~/retireclock-nginx.conf（4443 ssl proxy_protocol → 172.20.0.1:8106）、
  ~/retireclock-public.sh（DNS 检查→acme standalone 8104 签证→install-cert→激活→自检）
- 激活条件：DNSPod 手工加 A 记录 retireclock.aibolt.tech → 43.139.120.168 后跑一键脚本

### portrait CI/CD 补齐备忘（2026-12-02）

背景：后端 08-28 已迁移在跑，但本地开发仓库（/mnt/data/projects/portrait，含
38 个测试文件+frontend+miniprogram+docs）与 GitHub 部署仓库（仅 90 文件后端）
两条断头历史；前端（admin+H5）一直 deploy.sh 手动 rsync；Sep 7 双流水线失败
（网络层）无人跟进。本次一次收口：

- **仓库合并**：本地 master → main，`git merge origin/main --allow-unrelated-histories`
  （backend/app 两边逐字节一致零风险；Dockerfile 取服务器版带清华源；conftest
  手工合并 = 服务器版 env 兜底+sys.path 注入 + 本地版 client fixture）
- **完整测试入 CI**：166 例全 mock（5.7s，无外部依赖），`needs-mysql: false`
  维持；backend-cd 加 `paths: [backend/**]` 双向隔离（nc 同款）
- **deploy-web.yml**：admin（vue-tsc+vite）+ H5（uni build）GH-hosted 双构建 →
  scp → rsync 到 CVM portrait-admin/portrait-h5 → version.txt 公网验证
  （https://portrait.aibolt.tech/version.txt + /admin/version.txt）
- **CVM 三件 secret**：复用本机 `~/.ssh/tokensuit_cvm`（GH-hosted runner 公网
  直连 CVM sshd，与 Mac id_rsa 等价）
- **h5/ 构建产物目录退役**：产物入库是反模式（smilerz 08-30 手改产物塞 favicon
  即其恶果——源码链路缺失的无奈）；favicon 回源 miniprogram/public/ + index.html
- dev 分支同步至 f57d4c1，快速通道恢复可用

**坑（通用级，全平台受益）**：

- 坑①（buildx 拉取根因，修复两次历史失败）：国内递归 DNS 对
  auth.docker.io/registry-1.docker.io **全量投毒**（返回 Twitter/Facebook 段假
  IP，连 223.5.5.5 都投毒），且 buildkit 的 registry auth 拉取**无视 builder
  的 HTTPS_PROXY env** 直连假 IP → 间歇性构建失败（2026-09-07、2026-12-02
  portrait 两次同因；08-30 成功纯属当天 DNS 碰巧干净）。**唯一稳定通道 =
  registry mirror**（docker.m.daocloud.io / docker.1ms.run 域名不受投毒、
  直连 401 正常）。修复：`docker buildx rm shared --keep-state` 后带
  `--config ~/buildkitd-shared.toml`（mirror 配置）重建；中央模板 builder
  创建步已加同款配置（c0e59cb）——**存量 builder 必须手动重建才生效**
- 坑②：mirror 后基础镜像 tag digest 与旧直拉不同 → 层缓存一次性全失效 →
  全量重构建+重推 ghcr（1.5GB 超 25min job 超时×2；中断的 blob 上传不提交、
  每次全新推，**重跑不续传**——retireclock 的"续传"结论对其 250MB 体量成立、
  对 GB 级不成立）。兜底 = polystudio 同款：本地 `--load` + Dokploy API 手动
  部署，CI 推送后台自行磨完
- 坑③（前端通用）：**uni build 不拷贝 vite publicDir 到产物**——favicon 等
  public/ 静态文件必须 workflow 里显式 `cp` 进 dist 根（nc 的 uni-app H5 若
  用到 public/ 同样中招）
- 坑④：`~/github-pat`（gitconfig credential helper 注入用全权限 PAT）已失效
  （401）——改 `!gh auth git-credential`（gho_ token 有 repo+workflow scope，
  gh auth login 过即可 git push）；PAT 生命周期需人工轮换，gh CLI 会自刷新
- mihomo 僵死重启即愈（第 N 次实证：先查代理服务再怀疑网络）
- 数据现状备注：portrait 库 scenes/users/orders 均 0 行（packages 3）——
  产品尚无真实数据/场景库空，与部署无关，属运营侧待办
