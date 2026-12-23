# API 接口

## Go 版联动接口

下表适用于 [Go 版 `20261223-1500`](https://github.com/li-peifeng/Avdb-OTA/releases/tag/go-20261223-1500)。路径相对于 Avdb 服务地址。Avdb 签发的 `X-API-Key`、网页登录 JWT 和 Yori 的刮削密钥用途不同。[创建访问令牌](访问令牌) · [Yori 演员映射操作](演员管理#yori-自定义演员映射) · [Magic Tools 接口](Magic-Tools-接口参考)

| 方法与路径 | Avdb 鉴权 | 用途 |
| --- | --- | --- |
| `GET /api/v1/tokens/open-apis` | JWT | 读取本机[开放接口摘要](访问令牌#核对开放范围)，不含完整请求模型 |
| `GET /api/v1/database/actor/mapping` | 访问令牌 | [分页读取普通演员映射表](访问令牌#演员映射表接口) |
| `GET /api/v1/actors/custom-mappings` | 访问令牌 | 查看自定义表的 `records` 和 `total_count` |
| `PUT /api/v1/actors/custom-mappings` | 访问令牌 | 按原名合并导入，沿用[版本 1 的请求格式](#自定义演员映射)。展示名冲突时整批拒绝，未提交的记录保留 |
| `DELETE /api/v1/actors/custom-mappings` | 访问令牌 | 清空整张自定义导入表，保留普通映射、Emby 人物和视频文件 |
| `POST /api/v1/javdb/subscriptions/avbase/preview` | 访问令牌或 JWT | 选择 AVBASE 并配置 Trawl 后查询订阅对象，返回 `target` 和样例作品 `sample`，不会创建订阅 |
| `DELETE /api/v1/download-log/{log_id}` | JWT | 删除单条下载记录。建议传入查询参数 `delete_token`，使用下载记录搜索结果中的同名字段核对记录。提交中的记录无法删除，下载器任务及文件保留 |

要核对 Yori 的推送结果，可用下面的只读请求查看 Avdb 已导入的自定义映射。将 `AVDB_BASE_URL` 设为 Avdb 服务地址（保留反向代理前缀，末尾不加 `/`），将 `AVDB_API_TOKEN` 设为 Avdb 访问令牌。成功时 `code` 为 `0`，`data.total_count` 为已导入的总数。

~~~bash
curl -fsS "$AVDB_BASE_URL/api/v1/actors/custom-mappings" \
  -H "X-API-Key: $AVDB_API_TOKEN"
~~~

预览 AVBASE 订阅时提交 JSON，例如 `{"kind":"code","name":"HMN"}`。网页「＋ AVBASE」提供 `movie`、`actor`、`code`、`series`、`maker` 和 `director` 六种入口，名称格式见[订阅规则](订阅规则#使用-avbase-发现作品)。预览接口的 `kind` 还可填 `label`，此时 `name` 填厂牌原名。该接口路径仍以 `/api/v1/javdb/` 开头。

## Python 版接口存档

以下内容适用于 [Avdb Python 版 20261217-0921](https://github.com/li-peifeng/Avdb-OTA/commit/913b820c9af84353621b5f9a74b2c83b4bc3cc91)，共注册 **366 组 HTTP 方法与路径**，其中 359 组常规接口、6 组图片 `HEAD` 接口，另有 1 组已停用的兼容入口 `cleanup-zero`。每行列出鉴权、参数、请求体、用途及结果。点击请求体名称可查看字段，查找路径时保留末尾的 `/`。

> 此页保留旧版接口供查阅。Go 版更新请看[镜像自更新](镜像自更新)。Emby 插件的接口由 Emby 提供，单独列在 [Magic Tools 接口参考](Magic-Tools-接口参考)。

## 快速入口

| 我想做什么 | 先看这里 |
| --- | --- |
| 让程序读取本地资料 | [创建访问令牌](访问令牌) · [按番号查本地资源](#按番号查本地资源) · [分页同步演员映射](访问令牌#演员映射表接口) |
| 使用网页登录权限 | [登录取得 JWT](#登录取得-jwt) · [筛选资源](#资源搜索) · [运行日志流](#运行日志流) |
| 下载或跟踪任务 | [同帖选一条](#从同帖多链接中下载一条) · [批量下载](#后台批量下载任务) · [下载记录重提](#下载记录重提与资源发布范围) |
| 对接上游服务 | [JavDB 账号](#javdbloginpayload) · [搜索与订阅](#javdb-搜索与订阅) · [JavDB 正片播放](#javdb-正片播放) · [Emby 播放](#emby-播放) · [回调](#回调鉴权) |
| 按模块查接口 | [全部接口](#接口目录) · [请求体模型](#请求体模型速查) · [上传文件](#文件上传) · [返回值与错误](#通用响应与错误) |

在自己的 Avdb 地址后加 `/docs` 打开交互文档，`/redoc` 打开阅读版，`/openapi.json` 获取机器可读描述。`/docs/oauth2-redirect` 供交互文档处理授权回跳。四个地址都支持 `GET` 和 `HEAD`，不计入上面的 `/api/` 业务接口数。`GET /api/v1/emby/link` 可用，但不会出现在 OpenAPI 中。

侧边栏「访问令牌 → 目前开放接口」通过 `GET /api/v1/tokens/open-apis` 读取 **177 项**，其中 173 项接受访问令牌或 JWT，4 项仅接受访问令牌。查询目录本身需 JWT。目录仍会列出已停用的 `cleanup-zero`。该列表省略 `HEAD` 和在处理请求时单独校验凭据的接口，播放与回调请按下表调用。

## 调用约定

### 基础地址

示例中的 `AVDB_BASE_URL` 是 Avdb 服务地址，例如 `https://avdb.example.com`。反向代理配置了路径前缀时要带上前缀，末尾不加 `/`。示例用环境变量传入地址、账号密码和令牌，按需要设置 `AVDB_BASE_URL`、`AVDB_USERNAME`、`AVDB_PASSWORD`、`AVDB_JWT` 或 `AVDB_API_TOKEN`。

### 鉴权标记

| 标记 | 调用方式 | 说明 |
| --- | --- | --- |
| `API Key/JWT` | `X-API-Key: YOUR_API_TOKEN` 或 `Authorization: Bearer YOUR_JWT` | 当前路由接受 Avdb 访问令牌或登录 JWT。优先使用 Header，不要把令牌放在 URL。 |
| `API Key` | `X-API-Key: YOUR_API_TOKEN` | 只接受访问令牌；普通演员映射读取及自定义演员映射读写接口使用此模式。 |
| `JWT` | `Authorization: Bearer YOUR_JWT` | 必须先登录取得 JWT；不能只发送 `X-API-Key`。 |
| `Webhook` | 由对应服务验证回调 | Emby 和 Telegram 分别使用各自的回调设置。见本页[回调鉴权](#回调鉴权)。 |
| `播放会话` | 使用 [Emby 播放](#emby-播放) 返回的 URL | 直传视频可以用 `sid` 或 Avdb 令牌、JWT。HLS 分片必须用清单内的 `sid`、`asset`。 |
| `公开` | 无需 Avdb 访问令牌或登录 JWT | 登录、重置、扫码等操作仍须提供对应的凭据、口令或临时会话。 |

`API Key/JWT` 也兼容 `api_key`、`access_token` 查询参数和 `jwt_token` Cookie。请求地址可能出现在浏览器历史和代理日志中，建议只用一种鉴权方式，优先使用请求头。涉及账号初始化、修改或重置的接口会从查询参数接收敏感内容，务必使用可信的 HTTPS 连接并避免记录完整地址。

访问令牌不是 Emby API Key。AVDB 服务端使用自己的配置访问 Emby、TMDB、Gfriends 或 Jalbum；外部程序不要发送这些上游凭证。

调用 JavDB 路由时，先按表内标记向 Avdb 鉴权。在线搜索 `/api/v1/javdb/search`、标签和影片详情还要求「设置 → 个人 → 在线账户」有有效的 JavDB 登录。使用本地演员搜索 `/api/v1/javdb/search/actors/local`、匹配已有影片订阅的本地资源，以及从公开演员作品列表发现番号时，可以不登录 JavDB。个人收藏、想看/看过、TOP 250 订阅检查和受限的在线资源依赖 JavDB 登录。[在线资源与账户要求](在线资源)

### 登录取得 JWT

登录时将账号密码按 `application/x-www-form-urlencoded` 表单提交。

~~~bash
curl -fsS "$AVDB_BASE_URL/api/v1/users/login" \
  --data-urlencode "username=$AVDB_USERNAME" \
  --data-urlencode "password=$AVDB_PASSWORD"
~~~

取得 `data.access_token` 后将它保存为 `AVDB_JWT`，在需要 JWT 的请求中发送以下请求头。

~~~http
Authorization: Bearer YOUR_JWT
~~~

若 `data.requires_2fa=true`，请在 15 分钟内将 `data.otp_token` 作为 `otp_token` 提交给 `POST /api/v1/users/login/2fa`，同一表单还需提供 `otp_code` 或 `recovery_code`。使用第二次返回的 `data.access_token`。

### API Key 调用示例

在侧边栏「访问令牌」创建令牌后，可先从本地读取统计信息，验证连接和鉴权。

~~~bash
curl -fsS "$AVDB_BASE_URL/api/v1/stats" \
  -H "X-API-Key: $AVDB_API_TOKEN"
~~~

### R18 数据库调用

R18 数据库与 OTA 接口均要求 JWT。先调用 `GET /api/v1/r18/dump/status` 查看本地版本、行数和当前任务，再调用 `POST /api/v1/r18/update-source/check` 检查增量源；返回可用增量链条后调用 `POST /api/v1/r18/update-source/apply` 重新校验并启动下载、校验和导入。若返回 `baseline_pending`，应等待增量基线就绪后再检查。全量在线导入使用 `POST /api/v1/r18/dump/import`。本地 `.sql.gz` 或 `.gz` 文件通过 multipart 上传到 `POST /api/v1/r18/dump/import-manual` 的 `file` 字段。

`POST /api/v1/r18/ota/export` 和 `POST /api/v1/r18/ota/publish` 分别启动 R18 OTA 包导出与发布任务。服务端在成功导入后才替换本地可用数据，异常文件不会覆盖上一份有效数据库。

### 通用响应与错误

先检查 HTTP 状态码。对于以下格式的 JSON，还要检查业务状态 `code`。`0` 代表成功，非零时读取 `message`，即便 HTTP 为 200 也可能操作失败。

~~~json
{
  "code": 0,
  "message": "操作成功",
  "data": {}
}
~~~

- `/api/v1/stats` 直接返回 `version`、`total`、`tables`、`history` 等字段。`/api/webhook/emby-count` 直接返回 `count`。部分 Emby 操作和回调用 `msg` 表示结果。
- 资源和下载记录的分页响应看 `data.items`、`page`、`pageSize`、`total`、`hasMore`。演员映射和订阅分页使用 `page_size` 与 `has_next`，字段名不能混用。
- 图片、文件、HLS 和 SSE 按 `Content-Type` 读取。遇到 302 或 307，检查 `Location` 的目标主机，跨域时不要转发 Avdb 凭据。
- 非 2xx 响应优先查看 `detail`。401 检查凭据、上游会话或播放链接，403 检查操作权限，404 检查资源是否存在或已过期，422 核对字段、类型、范围和必填请求头，502 或 503 检查上游连接。写入或下载超时时先核对状态，避免重复提交。

### 请求体格式

- 默认使用 `application/json`，包括 JavDB 账号登录和 Telegram 监控。
- Avdb 用户登录、两步验证和 Passkey 表单使用 `application/x-www-form-urlencoded`。
- 文件上传接口使用 `multipart/form-data`。
- 演员本地头像上传还接受原始 `image/*` 或 `application/octet-stream` 请求体，单文件最大 20 MB。
- 目录分别列出路径参数和查询参数。路径参数都必填，查询参数名后的 `*` 表示必填。

## 接口目录

| 模块 | 接口分类 |
| --- | --- |
| 账号与检索 | [用户与登录](#用户与登录22-条) · [访问令牌](#访问令牌4-条) · [资源与下载](#资源与下载27-条) |
| 媒体与配置 | [Emby 媒体与播放](#emby-媒体与播放19-条) · [演员](#演员33-条) · [配置与运行状态](#配置与运行状态33-条) |
| 同步与订阅 | [数据库与同步](#数据库与同步31-条) · [JavDB 在线资源与订阅](#javdb-在线资源与订阅107-条) · [TG 监控](#tg-监控32-条) |
| 数据库与计划 | [R18 数据库与 OTA](#r18-数据库与-ota9-条) · [任务计划](#任务计划11-条) · [下载规则](#下载规则4-条) |
| 记录与图片 | [下载记录](#下载记录4-条) · [统计](#统计1-条) · [图片代理](#图片代理9-条) |
| 导航与回调 | [Emby 导航](#emby-导航1-条) · [Webhook](#webhook13-条) · [图片响应头](#图片响应头) |

`path:` 表示替换路径中的 `{占位符}`，`query:` 表示 URL 查询参数，`*` 表示必填，等号后为默认值。未注明类型的参数按文本传入。没有默认值的可选项可以省略。请求体列为 `-` 时无需发送请求体。

> **部分 GET 会执行操作。** 请勿让预览器或爬虫自动打开下载、任务运行或停止、生成重置口令及发起扫码等地址。清空、导入、删除、发布和批量写入前，请确认目标并备份。

### 用户与登录（22 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/users/` | `JWT` | - | - | 读取当前用户名、头像与两步验证状态 |
| POST | `/api/v1/users/` | `公开` | query:username*<br>query:password* | - | 首次创建账号。已初始化时返回 403 |
| PUT | `/api/v1/users/` | `JWT` | query:username<br>query:current_password<br>query:new_password<br>query:two_factor_enabled（布尔）<br>query:two_factor_secret<br>query:two_factor_code | - | 修改账号、密码或两步验证设置 |
| POST | `/api/v1/users/2fa/disable/admin` | `公开` | - | [管理员关闭两步验证表单](#管理员关闭两步验证表单body_disable_2fa_by_admin_api_v1_users_2fa_disable_admin_post) | 在服务所在主机上用管理员恢复口令关闭两步验证 |
| POST | `/api/v1/users/2fa/disable/passkey/begin` | `JWT` | - | - | 创建用于关闭两步验证的通行密钥挑战 |
| POST | `/api/v1/users/2fa/disable/passkey/finish` | `JWT` | - | [Passkey 关闭两步验证表单](#passkey-关闭两步验证表单body_disable_2fa_by_passkey_finish_api_v1_users_2fa_disable_passkey_finish_post) | 验证当前账号的通行密钥并关闭两步验证 |
| POST | `/api/v1/users/2fa/recovery-codes/regen` | `JWT` | - | [恢复码表单](#恢复码表单body_regenerate_2fa_recovery_codes_api_v1_users_2fa_recovery_codes_regen_post) | 校验密码并重新生成恢复码，旧码失效 |
| POST | `/api/v1/users/2fa/setup` | `JWT` | - | [两步验证设置表单](#两步验证设置表单body_setup_2fa_api_v1_users_2fa_setup_post) | 获取两步验证绑定资料，按需重新生成密钥 |
| GET | `/api/v1/users/avatar` | `公开` | - | - | 读取头像图片，未设置时返回 404 |
| POST | `/api/v1/users/avatar` | `JWT` | - | [用户头像上传表单](#文件上传) | 上传并替换登录头像 |
| GET | `/api/v1/users/initialized` | `公开` | - | - | 用 `data.initialized` 判断是否已有账号 |
| POST | `/api/v1/users/login` | `公开` | - | [登录表单](#登录表单body_login_api_v1_users_login_post) | 密码登录，返回 JWT 或两步验证所需的临时口令 |
| POST | `/api/v1/users/login/2fa` | `公开` | - | [二次验证表单](#二次验证表单body_login_2fa_api_v1_users_login_2fa_post) | 验证动态码或恢复码，成功后返回 JWT |
| POST | `/api/v1/users/login/passkey/available` | `公开` | - | [Passkey 可用性表单](#passkey-可用性表单body_login_passkey_available_api_v1_users_login_passkey_available_post)（可省略） | 查询账号能否使用通行密钥登录 |
| POST | `/api/v1/users/login/passkey/begin` | `公开` | - | [Passkey 登录开始表单](#passkey-登录开始表单body_login_passkey_begin_api_v1_users_login_passkey_begin_post)（可省略） | 获取登录挑战与 `state_token` |
| POST | `/api/v1/users/login/passkey/finish` | `公开` | - | [Passkey 登录完成表单](#passkey-登录完成表单body_login_passkey_finish_api_v1_users_login_passkey_finish_post) | 提交浏览器生成的凭据和挑战状态，返回 JWT |
| GET | `/api/v1/users/passkeys` | `JWT` | - | - | 列出已注册的通行密钥 |
| POST | `/api/v1/users/passkeys/register/begin` | `JWT` | - | [Passkey 注册开始表单](#passkey-注册开始表单body_register_passkey_begin_api_v1_users_passkeys_register_begin_post) | 核验密码并返回注册挑战 |
| POST | `/api/v1/users/passkeys/register/finish` | `JWT` | - | [Passkey 注册完成表单](#passkey-注册完成表单body_register_passkey_finish_api_v1_users_passkeys_register_finish_post) | 保存新通行密钥与显示名称 |
| DELETE | `/api/v1/users/passkeys/{credential_id}` | `JWT` | path:credential_id | - | 移除指定的通行密钥 |
| DELETE | `/api/v1/users/reset` | `公开` | query:token* | - | 使用重置口令清除登录账号，之后需要重新创建 |
| GET | `/api/v1/users/reset-token` | `公开` | - | - | 生成有效期为 1 小时的重置口令，仅写入服务端日志 |

### 访问令牌（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/tokens/` | `JWT` | - | - | 列出令牌及其值，`data` 含敏感信息 |
| POST | `/api/v1/tokens/` | `JWT` | query:key* | - | 按用途名称 `key` 创建令牌，成功后重新读取列表获取令牌值 |
| GET | `/api/v1/tokens/open-apis` | `JWT` | - | - | 返回令牌页面的接口目录及查询参数摘要 |
| DELETE | `/api/v1/tokens/{token_id}` | `JWT` | path:token_id（整数） | - | 撤销指定 ID 的访问令牌 |

### 资源与下载（27 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/articles/categories` | `JWT` | - | - | 列出资源分类 |
| GET | `/api/v1/articles/download` | `JWT` | query:tid*（整数） | - | 按下载规则提交指定资源 |
| GET | `/api/v1/articles/download/batch` | `JWT` | query:tids*<br>query:include_resource_groups=false（布尔） | - | 按规则提交一批资源，返回[后台任务](#后台批量下载任务) |
| GET | `/api/v1/articles/download/batch/tasks` | `API Key/JWT` | - | - | 列出当前调用者发起的批次及每批的处理结果 |
| GET | `/api/v1/articles/download/manul` | `API Key/JWT` | query:tid*（整数）<br>query:downloader*<br>query:save_path* | - | 用指定下载器和目录提交一条资源 |
| GET | `/api/v1/articles/download/manul/batch` | `API Key/JWT` | query:tids*<br>query:downloader*<br>query:save_path*<br>query:include_resource_groups=false（布尔） | - | 用指定下载器和目录批量提交，返回[后台任务](#后台批量下载任务) |
| POST | `/api/v1/articles/download/link` | `JWT` | - | [ArticleLinkDownload](#从同帖多链接中下载一条) | 只提交同组中选定的一条有效链接 |
| POST | `/api/v1/articles/download/raw/manul` | `API Key/JWT` | - | [RawManualDownloadPayload](#rawmanualdownloadpayloadrawmanualdownloadpayload) | 向指定下载器推送磁力或 ED2K 链接 |
| POST | `/api/v1/articles/import/excel` | `JWT` | query:scope（ltxjav） | [资源文件上传表单](#文件上传) | 从表格或 ZIP 包导入资源，按 `scope` 核对范围 |
| POST | `/api/v1/articles/magnets` | `JWT` | - | [MagnetBatchQuery](#magnetbatchquerymagnetbatchquery) | 按 ID 数组批量读取资源链接，可展开同组链接 |
| POST | `/api/v1/articles/search` | `JWT` | - | [ArticleQuery](#articlequeryarticlequery) | 按番号、关键词或状态检索本地资源，返回分页结果 |
| POST | `/api/v1/articles/library-status` | `JWT` | - | [ArticleLibraryStatusQuery](#articlelibrarystatusqueryarticlelibrarystatusquery) | 批量读取入库情况、资源链接数量与本地字幕匹配结果 |
| GET | `/api/v1/articles/torrents` | `API Key/JWT` | query:keyword<br>query:num（二选一） | - | 按番号或关键词列出本地资源，返回 `data[]`，详见[查询示例](#按番号查本地资源) |
| GET | `/api/v1/articles/r18-gallery` | `API Key/JWT` | query:number*<br>query:existing_stills=0（整数）<br>query:include_primary=false（布尔）<br>query:high_resolution=false（布尔） | - | 获取 R18 图片资料，`include_primary=true` 时可返回 `thumb` 与 `poster` |
| GET | `/api/v1/articles/r18-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:kind=gallery<br>query:position=0（整数）<br>query:high_resolution=false（布尔） | - | 读取指定 R18 封面或海报图片 |
| GET | `/api/v1/articles/r18-gallery/still` | `API Key/JWT` | query:number*<br>query:source_url* | - | 读取对应番号的 R18 剧照图片 |
| GET | `/api/v1/articles/javdb-gallery` | `API Key/JWT` | query:number*<br>query:existing_stills=0（整数）<br>query:force=false（布尔） | - | 查询 JavDB 剧照，检查 `images`、`skipped` 和 `reason` |
| GET | `/api/v1/articles/javdb-rating` | `API Key/JWT` | query:number* | - | 查询影片评分，返回 `score`、缓存状态和原因 |
| GET | `/api/v1/articles/javdb-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:position=0（整数） | - | 读取剧照列表中的指定 JavDB 图片 |
| POST | `/api/v1/articles/r18-image-cache/clear` | `API Key/JWT` | - | - | 清空 R18 图片缓存 |
| GET | `/api/v1/articles/r18-image-cache/stats` | `API Key/JWT` | - | - | 查看 R18 图片缓存占用情况 |
| GET | `/api/v1/articles/{tid}/cover` | `API Key/JWT` | path:tid（整数） | - | 获取资源封面图片 |
| GET | `/api/v1/articles/{tid}/image` | `API Key/JWT` | path:tid（整数）<br>query:source_url*<br>query:role=preview<br>query:position=0（整数） | - | 获取对应资源的指定预览图或封面 |
| GET | `/api/v1/articles/{tid}/images` | `JWT` | path:tid（整数） | - | 列出资源预览图 |
| GET | `/api/v1/articles/{tid}/javdb-images` | `JWT` | path:tid（整数） | - | 读取该资源关联的 JavDB 图片列表 |
| DELETE | `/api/v1/articles/{tid}/ltx` | `JWT` | path:tid（整数）<br>query:include_resource_groups=false（布尔） | - | 兼容旧版的资源排除入口，作用同 `curated` |
| DELETE | `/api/v1/articles/{tid}/curated` | `JWT` | path:tid（整数）<br>query:include_resource_groups=false（布尔） | - | 标记 LTX 或 LTXJAV 资源为已排除，可按组处理，媒体文件保留 |

取 R18 主图时，沿用 `r18-gallery` 返回的图片 URL。直接调用 `r18-gallery/image` 时，封面传 `kind=thumb`，海报传 `kind=poster`。默认值 `gallery` 不提供主图，会返回 404。

`r18-gallery` 提供本地 R18.DEV 主图；`r18-gallery/still` 校验并代理当前番号的 R18 剧照。`javdb-gallery` 虽保留兼容名称，现在优先返回有效 R18 剧照，没有时才按已启用的 JavDB 剧照兜底开关获取 `preview_images`，R18 分支带有 `source: "r18"`，JavDB 兜底响应保留 `images/total/skipped/reason`，不能假设一定含 `source`。`{tid}/images` 返回首阶段图片，`{tid}/javdb-images` 负责第二阶段补齐，同样优先 R18。`{tid}/cover` 依次尝试 R18、原图和 JavDB 候选，全部失败才返回 404；旧 `{tid}/image` 封面请求会转入同一流程。LTXJAV 的封面优先使用同号资源或 JavDB，可回退到频道原帖首图。其 `{tid}/javdb-images` 返回 `skipped=true` 和 `reason=ltxjav_source_images`。图片接口另保留 6 条配套 `HEAD` 路由。图片候选需符合当前番号和允许的来源；R18 候选还校验图片内容与 30 KiB 下限，JavDB 剧照代理不采用该字节门槛。JavDB 登录失效时停止其图片兜底，重新保存有效登录后恢复。`javdb-rating` 返回指定番号精确匹配到的 JavDB 原始 5 分制评分和非敏感原因，不会直接写入 Emby；在线评分和 Emby 查询共用有效期 10 天的持久缓存，响应带有 `cached`、`cached_at` 和 `expires_at` 缓存信息。

#### 同帖资源组

`include_resource_groups` 是可选布尔参数，默认 `false`。搜索时启用后，同一 Telegram 消息中同番号的 LTX 或 LTXJAV 资源可合为一个结果，`resource_links` 包含组内可用链接。复制磁力、批量下载或排除资源时启用该参数，指定的 `tid` 会扩展为其所在组的有效条目。排除接口只修改资源库状态。按组查看时，其中一条链接已有成功提交记录，该组即显示已下载。要逐条判断，可关闭分组查询。

#### 从同帖多链接中下载一条

用登录取得的 JWT 调用 `POST /api/v1/articles/download/link`，发送 JSON 对象。四个字段均必填。

| 字段 | 填法 |
| --- | --- |
| `tid` | 正整数，使用资源搜索返回的条目 ID。 |
| `link` | 从该组的 `resource_links` 中选取一条完整原始链接。 |
| `downloader` | 指定下载器，或传 `auto` 按下载规则选择。 |
| `save_path` | 指定下载路径。自动模式仍须传非空字符串，实际路径以规则为准。 |

服务器会校验链接是否仍属于该条目或同组有效资源。提示「链接已变更或已排除」时重新搜索再选择。若要提交整组，使用下方批量接口并传 `include_resource_groups=true`。[资源卡操作](资源库#同帖多链接)

#### 后台批量下载任务

`GET /api/v1/articles/download/batch` 按下载规则推送资源，`GET /api/v1/articles/download/manul/batch` 使用指定下载器和目录；`tids` 为英文逗号分隔的正整数 ID，重复 ID 会去重。两者现在立即返回后台任务快照，`code=0` 表示已入队；客户端应改为查询 `GET /api/v1/articles/download/batch/tasks` 跟踪结果，该接口只返回当前鉴权身份创建的任务。

任务对象包含：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `id` | string | 后台任务 ID |
| `status` | `queued \| running \| completed \| failed` | 排队、执行中、执行结束、异常中止 |
| `total` / `processed` | integer | 去重后的总数 / 已处理数量 |
| `success_count` / `failed_count` | integer | 成功 / 失败推送数量 |
| `message` | string | 当前提示或最终结果汇总 |
| `created_at` | number | Unix 秒时间戳 |
| `finished_at` | number \| null | 结束时间戳，未结束时为 `null` |
| `success_tids` | integer[]，可选 | 少于 30 项的批次在处理后提供成功 ID |
| `failed_items` | object[]，可选 | 少于 30 项的批次在处理后提供失败项，每项包含 `tid` 和 `message` |

`completed` 表示本批处理已结束，可能仍有失败项，应同时检查 `failed_count`；`failed` 表示任务异常中止。成功数量表示向下载器提交成功，不表示文件已下载完成。逐项失败不会中断其余资源的推送。

批次串行执行，排队与运行中合计最多 20 批，满额时返回队列已满提示。任务存于服务内存，重启后清空；已结束任务最多保留最新 100 条且不超过 24 小时，历史下载提交仍查询 [下载记录](下载记录)。

### Emby 媒体与播放（19 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}` | `API Key/JWT` | path:emby_item_id | - | 向 Emby 提交删除媒体项的请求，可能删除源文件 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/detail` | `API Key/JWT` | path:emby_item_id | - | 从 Emby 实时读取影片详情 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/asset` | `播放会话` | path:emby_item_id<br>query:sid*<br>query:asset*<br>query:tid（整数） | - | 按主清单返回的会话和资源标识读取子清单或分片 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/master.m3u8` | `API Key/JWT` | path:emby_item_id<br>query:tid（整数） | - | 获取兼容播放的 HLS 主清单，含临时分片地址 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-meta` | `API Key/JWT` | path:emby_item_id<br>query:tid（整数） | - | 获取标题 `title`、演员 `actors` 和简介 `overview` |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream` | `播放会话` | path:emby_item_id<br>query:tid（整数）<br>query:display_name | - | 获取视频流，支持字节范围和 STRM 重定向 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/file/{display_name}` | `播放会话` | path:emby_item_id<br>path:display_name<br>query:tid（整数） | - | 按指定显示文件名取流，鉴权及响应同 `emby-stream` |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/link` | `API Key/JWT` | path:emby_item_id<br>query:tid（整数）<br>query:title | - | 生成短期播放地址 `data.url` 和到期时间 `expires_at` |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - | 取消当前 Emby 用户的收藏 |
| POST | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - | 将影片加入当前 Emby 用户的收藏 |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/user-state` | `API Key/JWT` | path:emby_item_id | - | 查看当前 Emby 用户对这部影片的状态 |
| GET | `/api/v1/articles/emby-library` | `API Key/JWT` | query:page=1（整数）<br>query:page_size=36（整数）<br>query:sort_by=date_created<br>query:sort_order=desc<br>query:keyword<br>query:tag<br>query:actor<br>query:year<br>query:genre<br>query:media_format<br>query:resolution<br>query:filter_option=none | - | 分页查看所选 Emby 媒体库，支持排序与条件筛选 |
| GET | `/api/v1/articles/emby-library/filter-options` | `API Key/JWT` | query:filter_option=tags<br>query:keyword<br>query:page=1（整数）<br>query:page_size=100（整数）<br>query:cursor | - | 查询媒体库筛选项，支持关键词、页码和游标 |
| GET | `/api/v1/articles/{tid}/emby-hls/asset` | `播放会话` | path:tid（整数）<br>query:sid*<br>query:asset*<br>query:emby_item_id | - | 按主清单返回的会话和资源标识读取子清单或分片 |
| GET | `/api/v1/articles/{tid}/emby-hls/master.m3u8` | `API Key/JWT` | path:tid（整数）<br>query:emby_item_id | - | 获取兼容播放的 HLS 主清单，含临时分片地址 |
| GET | `/api/v1/articles/{tid}/emby-meta` | `API Key/JWT` | path:tid（整数）<br>query:emby_item_id | - | 获取标题 `title`、演员 `actors` 和简介 `overview` |
| GET | `/api/v1/articles/{tid}/emby-stream` | `播放会话` | path:tid（整数）<br>query:emby_item_id<br>query:display_name | - | 获取视频流，支持字节范围和 STRM 重定向 |
| GET | `/api/v1/articles/{tid}/emby-stream/file/{display_name}` | `播放会话` | path:tid（整数）<br>path:display_name<br>query:emby_item_id | - | 按指定显示文件名取流，鉴权及响应同 `emby-stream` |
| GET | `/api/v1/articles/{tid}/emby-stream/link` | `API Key/JWT` | path:tid（整数）<br>query:emby_item_id<br>query:title | - | 生成短期播放地址 `data.url` 和到期时间 `expires_at` |

### 演员（33 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/actors` | `API Key/JWT` | query:keyword<br>query:page=1（整数）<br>query:page_size=0（整数）<br>query:missing_avatar=false（布尔）<br>query:sort=ordered | - | 查询 Emby 演员，可只看缺少头像的演员 |
| POST | `/api/v1/actors/bulk-delete` | `API Key/JWT` | - | [ActorBulkDeletePayload](#actorbulkdeletepayloadactorbulkdeletepayload) | 按 ID 和姓名批量删除 Emby 演员 |
| POST | `/api/v1/actors/missing-avatar/complete` | `API Key/JWT` | - | [ActorMissingAvatarCompletionPayload](#actormissingavatarcompletionpayloadactormissingavatarcompletionpayload) | 按选项为全部无头像演员后台补齐，返回 `started` 与 `total` |
| GET | `/api/v1/actors/duplicates` | `API Key/JWT` | - | - | 检查重名演员并列出待处理的分组 |
| POST | `/api/v1/actors/duplicates/bulk-resolve` | `API Key/JWT` | - | [ActorDuplicateBulkResolvePayload](#actorduplicatebulkresolvepayloadactorduplicatebulkresolvepayload) | 按给定的来源和目标批量合并重名演员 |
| POST | `/api/v1/actors/duplicates/cleanup-zero` | `API Key/JWT` | - | - | **已停用**。返回 `code=1`，不会执行清理。请从影片中移除演员信息 |
| GET | `/api/v1/actors/duplicates/progress` | `API Key/JWT` | - | - | 读取重名演员处理进度 |
| POST | `/api/v1/actors/duplicates/resolve` | `API Key/JWT` | - | [ActorDuplicateResolvePayload](#actorduplicateresolvepayloadactorduplicateresolvepayload) | 把一个分组中选定的演员合并到目标演员 |
| GET | `/api/v1/actors/library/count` | `API Key/JWT` | - | - | 获取所选媒体库去重后的演员总数 `data.total` |
| GET | `/api/v1/actors/emby-availability` | `API Key/JWT` | query:scope=internal | - | 检查 Emby 连接和可用操作，查看 `state` 与 `state_message` |
| GET | `/api/v1/actors/gfriends/image-proxy` | `公开` | query:url* | - | 读取 Gfriends 候选图片 |
| GET | `/api/v1/actors/gfriends/images` | `API Key/JWT` | query:name* | - | 按姓名搜索头像，返回带 `proxy_url` 的候选列表 |
| GET | `/api/v1/actors/jalbum/image-proxy` | `公开` | query:url* | - | 读取 Jalbum 写真图片 |
| GET | `/api/v1/actors/jalbum/photos` | `公开` | query:names<br>query:thumbnail_width=0（整数） | - | 按名字搜索写真，可指定缩略图宽度 |
| POST | `/api/v1/actors/rename-by-mapping-language` | `API Key/JWT` | - | [ActorLanguageRenamePayload](#actorlanguagerenamepayloadactorlanguagerenamepayload) | 启动按映射语言批量改名，可选择合并同名演员 |
| GET | `/api/v1/actors/rename-by-mapping-language/status` | `API Key/JWT` | - | - | 查询批量改名进度和结果 |
| GET | `/api/v1/actors/tmdb/image-proxy` | `公开` | query:file_path* | - | 按 TMDB 图片路径读取图片 |
| DELETE | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id | [ActorDeletePayload](#actordeletepayloadactordeletepayload) | 按 ID 和请求体中的姓名删除演员 |
| GET | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id<br>query:name | - | 查看 Emby 演员资料 |
| GET | `/api/v1/actors/{actor_id}/image` | `公开` | path:actor_id<br>query:tag<br>query:image_type=Primary<br>query:image_index（整数） | - | 按图片类型、序号及缓存标记读取演员图片 |
| POST | `/api/v1/actors/{actor_id}/image` | `API Key/JWT` | path:actor_id | [图片或表单](#文件上传) | 上传本地图片作为演员头像 |
| POST | `/api/v1/actors/{actor_id}/image/gfriends` | `API Key/JWT` | path:actor_id | [GfriendsImagePayload](#gfriendsimagepayloadgfriendsimagepayload) | 将选定的 Gfriends 图片写入 Emby |
| POST | `/api/v1/actors/{actor_id}/image/jalbum` | `API Key/JWT` | path:actor_id | [JalbumImagePayload](#jalbumimagepayloadjalbumimagepayload) | 将选定的 Jalbum 写真写入 Emby |
| POST | `/api/v1/actors/{actor_id}/image/tmdb` | `API Key/JWT` | path:actor_id | [TmdbImagePayload](#tmdbimagepayloadtmdbimagepayload) | 将选定的 TMDB 图片写入 Emby |
| PATCH | `/api/v1/actors/{actor_id}/name` | `API Key/JWT` | path:actor_id | [ActorRenamePayload](#actorrenamepayloadactorrenamepayload) | 核对原名后修改演员姓名 |
| PATCH | `/api/v1/actors/{actor_id}/overview` | `API Key/JWT` | path:actor_id | [ActorOverviewPayload](#actoroverviewpayloadactoroverviewpayload) | 更新演员简介 |
| POST | `/api/v1/actors/{actor_id}/rematch` | `API Key/JWT` | path:actor_id | [ActorRematchPayload](#actorrematchpayloadactorrematchpayload) | 重新匹配演员，按覆盖选项更新头像、TMDB ID 和简介 |
| PATCH | `/api/v1/actors/{actor_id}/tmdb-id` | `API Key/JWT` | path:actor_id | [ActorTmdbIdPayload](#actortmdbidpayloadactortmdbidpayload) | 修改演员的 TMDB 人物 ID |
| GET | `/api/v1/actors/{actor_id}/tmdb-profiles` | `API Key/JWT` | path:actor_id<br>query:tmdb_id | - | 读取 TMDB 人物的候选照片 |
| GET | `/api/v1/actors/{actor_id}/tmdb-suggestions` | `API Key/JWT` | path:actor_id<br>query:name | - | 按名字查找 TMDB 人物候选 |
| DELETE | `/api/v1/actors/custom-mappings` | `API Key` | - | - | 清空自定义演员映射，返回删除数量 |
| GET | `/api/v1/actors/custom-mappings` | `API Key` | - | - | 读取自定义演员映射 `records` 和 `total_count` |
| PUT | `/api/v1/actors/custom-mappings` | `API Key` | - | [ImportPayload](#自定义演员映射) | 按原名合并导入自定义演员映射，返回新增、修改和未变数量 |

`GET /api/v1/actors/library/count` 返回所选 Emby 媒体库的演员总数 `data.total`。跨库的同一人物只计算一次。Emby 连接或读取失败时返回错误，调用方应保留上次成功的统计。

### 配置与运行状态（33 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/v1/config/` | `JWT` | - | [JsonPayload](#jsonpayloadjsonpayload) | 保存指定配置项及其内容，替换前先读取现有配置 |
| GET | `/api/v1/config/afdian/top-sponsors` | `JWT` | - | - | 读取赞助者榜单 |
| POST | `/api/v1/config/downloader/115/network/test` | `JWT` | - | [One15NetworkTestPayload](#one15networktestpayloadone15networktestpayload) | 测试 115 远端连接及目录访问 |
| GET | `/api/v1/config/downloader/115/qr/devices` | `JWT` | - | - | 列出 115 扫码登录支持的设备类型 |
| GET | `/api/v1/config/downloader/115/qr/image` | `公开` | query:session_id* | - | 读取本次登录二维码图片，会话过期时返回 410 |
| GET | `/api/v1/config/downloader/115/qr/start` | `JWT` | query:device_type | - | 启动 115 扫码会话，返回会话标识 |
| GET | `/api/v1/config/downloader/115/qr/status` | `JWT` | query:session_id* | - | 轮询扫码状态和登录结果 |
| GET | `/api/v1/config/downloader/115/root-folders` | `API Key/JWT` | query:cid<br>query:network（整数）<br>query:remote_url<br>query:remote_api_key | - | 读取 115 目录及其子目录 |
| POST | `/api/v1/config/downloader/aria2/test` | `JWT` | - | [Aria2TestPayload](#aria2testpayloadaria2testpayload) | 测试 Aria2，返回版本、启用特性与默认目录 |
| GET | `/api/v1/config/downloader/directories` | `API Key/JWT` | query:downloader_id*<br>query:path | - | 按下载器 ID 浏览可选目录，留意 `manual_input` |
| POST | `/api/v1/config/downloader/openlist/test` | `JWT` | - | [OpenListTestPayload](#openlisttestpayloadopenlisttestpayload) | 测试 OpenList 连接与权限，返回可用工具 |
| GET | `/api/v1/config/emby/libraries` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - | 列出 Emby 媒体库，可使用待验证的连接参数 |
| GET | `/api/v1/config/emby/users` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - | 列出 Emby 用户，可使用待验证的连接参数 |
| POST | `/api/v1/config/frontend-upgrade/ack` | `JWT` | - | - | 确认已读升级提示 |
| POST | `/api/v1/config/frontend-upgrade/apply` | `JWT` | - | - | 立即请求应用内升级，服务可能重启 |
| POST | `/api/v1/config/frontend-upgrade/check` | `JWT` | - | - | 发起版本检查，查看可用更新及镜像要求 |
| GET | `/api/v1/config/github-cdn/options` | `JWT` | - | - | 读取可选的 GitHub 加速服务 |
| POST | `/api/v1/config/github-cdn/test` | `JWT` | - | - | 测试各加速服务并返回测速结果 |
| GET | `/api/v1/config/public/auth-ui` | `公开` | - | - | 获取登录页公开显示设置 |
| GET | `/api/v1/config/system-runtime-log` | `JWT` | query:lines=1000（整数） | - | 获取最近日志、实际行数、截断状态和更新时间 |
| GET | `/api/v1/config/system-runtime-log/stream` | `API Key/JWT` | query:lines=1000（整数） | - | 持续接收[运行日志事件](#运行日志流) |
| POST | `/api/v1/config/test-notification` | `JWT` | - | [TestNotificationPayload](#testnotificationpayloadtestnotificationpayload) | 通过指定渠道发送测试通知，可能发到实际收件人 |
| DELETE | `/api/v1/config/{key}` | `JWT` | path:key | - | 删除指定配置 |
| GET | `/api/v1/config/{key}` | `JWT` | path:key | - | 读取指定配置。升级状态用 `System.FrontendUpgradeState`，X1080X 登录状态用专用接口 |
| PATCH | `/api/v1/config/{key}` | `JWT` | path:key | JSON 对象 | 按字段更新指定配置，直接发送要修改的对象 |
| DELETE | `/api/v1/config/x1080x/auth` | `JWT` | - | - | 清除已保存的 X1080X 登录信息 |
| DELETE | `/api/v1/config/x1080x/auto-login` | `JWT` | - | - | 关闭自动登录并清除相应的保存凭据 |
| DELETE | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | - | 取消本次登录 |
| GET | `/api/v1/config/x1080x/auth` | `JWT` | - | - | 查询登录状态、是否需重新登录及自动登录状态 |
| GET | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | - | 读取登录会话状态和待填写的表单 |
| POST | `/api/v1/config/x1080x/auth` | `JWT` | - | [X1080XCookieImport](#x1080x-登录请求体) | 导入旧版站点 Cookie |
| POST | `/api/v1/config/x1080x/login` | `JWT` | - | [X1080XLoginStart](#x1080x-登录请求体) | 创建 X1080X 登录会话 |
| POST | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | [X1080XLoginSubmit](#x1080x-登录请求体) | 提交登录表单，按返回状态完成登录 |

配置 qBittorrent 时用 `Downloader.qbittorrent` 作为配置键。`payload` 中的 `url` 是 WebUI 地址。使用 `username` 和 `password` 登录，或提供下载器自己的 `api_key`。两种凭据同时存在时优先使用 `api_key`。调用 Avdb 的配置接口仍需登录 JWT。

连接测试使用请求体中的当前配置，不会保存下载器配置或创建下载任务。OpenList 返回可用 `tools`；Aria2 返回 `version`、`enabled_features` 和 `default_dir`。目录接口的 `downloader_id` 现支持 `openlist`、`aria2`：OpenList 返回已有子目录，Aria2 不提供目录列表、通过 `manual_input` 提示手动输入；已配置根目录存在时，路径限制在根目录及其子目录内。保存连接与目录使用 `POST /api/v1/config/`，配置键分别为 `Downloader.openlist`、`Downloader.aria2`，具体字段见 [下载工具](设置-下载工具)。

### 数据库与同步（31 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| DELETE | `/api/v1/database/actor` | `JWT` | - | - | 清空普通演员映射表 |
| GET | `/api/v1/database/actor/export` | `JWT` | query:format=avdb | - | 下载 `actor-mapping.xml`。仅支持 XML 导出，传 `json` 会返回 400 |
| POST | `/api/v1/database/actor/import` | `JWT` | - | [演员映射 XML 或页面 ID JSON 上传表单](#文件上传) | 含演员记录的 XML 会先清空演员表再导入。JSON 仅更新已有演员的页面 ID。详见[导入前注意事项](设置-数据库#覆盖导入演员映射表) |
| GET | `/api/v1/database/actor/mapping` | `API Key` | query:keyword<br>query:page=1（整数，≥1）<br>query:page_size=1000（整数，1–1000） | - | [分页读取本地演员映射](访问令牌#演员映射表接口)，支持名称、别名或 TMDB ID |
| GET | `/api/v1/database/actor/online/check` | `JWT` | - | - | 检查可用的在线演员映射更新 |
| POST | `/api/v1/database/actor/online/update` | `JWT` | - | - | 从在线来源更新演员映射 |
| DELETE | `/api/v1/database/articles` | `JWT` | - | - | 清空全部站点的资源库记录 |
| GET | `/api/v1/database/articles/export` | `JWT` | query:scope=all | - | 按指定范围下载资源 ZIP 包 |
| GET | `/api/v1/database/articles/online/check` | `JWT` | query:force=false（布尔）<br>query:repo_url | - | 检查资源包版本和可用更新 |
| POST | `/api/v1/database/articles/online/update` | `JWT` | query:force=false（布尔）<br>query:scope=all<br>query:websites<br>query:repo_url | - | 按范围启动在线更新，可用英文逗号分隔多个站点 |
| GET | `/api/v1/database/articles/online/update-status` | `JWT` | - | - | 查询资源包更新进度与结果 |
| POST | `/api/v1/database/articles/release/export` | `JWT` | query:scope=library（见发布范围） | - | 在本地导出指定范围的发布包 |
| POST | `/api/v1/database/articles/release/publish` | `JWT` | query:scope=library（见发布范围） | - | 导出并上传资源包到 GitHub Release |
| GET | `/api/v1/database/articles/release/status` | `JWT` | - | - | 读取资源包导出或发布任务状态 |
| DELETE | `/api/v1/database/articles/website/{website}` | `JWT` | path:website | - | 清空单个站点的资源库记录 |
| GET | `/api/v1/database/mode` | `JWT` | - | - | 查看当前数据库模式 |
| GET | `/api/v1/database/local-subtitles/scan-status` | `JWT` | - | - | 查询本地字幕扫描进度 |
| POST | `/api/v1/database/local-subtitles/scan` | `JWT` | - | [LocalSubtitleScanRequest](#localsubtitlescanrequestlocalsubtitlescanrequest) | 启动增量或完整字幕扫描 |
| POST | `/api/v1/database/number/refresh` | `JWT` | - | - | 启动资源番号重新识别任务 |
| GET | `/api/v1/database/number/refresh-status` | `JWT` | - | - | 获取番号刷新任务进度 |
| DELETE | `/api/v1/database/records/download-log` | `JWT` | - | - | 清空下载记录，会影响已下载标识 |
| DELETE | `/api/v1/database/records/task-log` | `JWT` | - | - | 清空任务日志 |
| GET | `/api/v1/database/settings/export` | `JWT` | - | - | 下载设置备份文件 |
| POST | `/api/v1/database/settings/import` | `JWT` | - | [设置备份上传表单](#文件上传) | 从设置备份恢复配置 |
| POST | `/api/v1/database/settings/reset-initial` | `JWT` | - | - | 清空配置、令牌、规则、日志、Emby 索引和统计历史，保留资源库与演员映射 |
| GET | `/api/v1/database/stats` | `JWT` | - | - | 读取数据库各项统计 |
| GET | `/api/v1/database/articles/release/schedule` | `JWT` | query:times*（可重复） | - | 按一组发布时间计算下次执行时间 |
| GET | `/api/v1/database/articles/release/schedule/{website}` | `JWT` | path:website（ltx / ltxjav） | - | 查询指定站点的已保存发布倒计时 |
| POST | `/api/v1/database/articles/ltx/update-now` | `JWT` | - | - | 立即执行 LTX 更新，成功启动后重置独立计时器 |
| POST | `/api/v1/database/articles/online/update-now` | `JWT` | - | - | 按已保存站点和演员映射选项立即更新 |
| DELETE | `/api/v1/database/actor/custom-mappings` | `JWT` | - | - | 从管理端清空自定义映射，返回删除数量 |

`GET /api/v1/database/local-subtitles/scan-status` 返回本地字幕扫描状态；`POST /api/v1/database/local-subtitles/scan` 启动手动扫描，`full=false` 为增量扫描，`full=true` 为完整扫描。同一时刻已有扫描运行时不会再启动另一轮。

### JavDB 在线资源与订阅（107 条）

本组接口均接受 Avdb `API Key/JWT`。标为「需 JavDB 登录」时，服务端还必须有有效的 JavDB 会话。其他在线请求也可能受到上游会员权限与访问限制。订阅记录的增删改可以只使用 Avdb 鉴权，影片与演员的立即检查及对应类型批量检查支持无登录本地匹配；其他聚合发现、综合检查、想看同步和依赖上游账户的收藏/播放操作仍需要 JavDB 登录。

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/javdb/account` | `API Key/JWT` | - | - | 读取 `logged_in`、`username`、`is_vip`、`vip_expired_at` |
| POST | `/api/v1/javdb/account/login/captcha` | `API Key/JWT` | - | - | 获取登录所需的 `captcha_key`、图片 `image` 和有效秒数 `expires_in` |
| POST | `/api/v1/javdb/account/login` | `API Key/JWT` | - | [JavdbLoginPayload](#javdbloginpayload) | 提交图形验证码和账号密码，保存加密会话 Token |
| POST | `/api/v1/javdb/account/login/authorization` | `API Key/JWT` | - | [JavdbAuthorizationLoginPayload](#javdbauthorizationloginpayload) | 验证并加密保存现有 Authorization 凭据，不创建新登录会话 |
| POST | `/api/v1/javdb/account/logout` | `API Key/JWT` | - | - | 清除保存的 JavDB 会话 |
| GET | `/api/v1/javdb/subscriptions` | `API Key/JWT` | query:page（整数，≥1）<br>query:page_size（整数，1–100）<br>query:sort_by=create_time<br>query:sort_order=desc<br>query:keyword | - | 影片订阅；关键词匹配番号、标题和已匹配资源名；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/actor-subscriptions` | `API Key/JWT` | query:page（整数，≥1）<br>query:page_size（整数，1–100）<br>query:keyword | - | 演员订阅；关键词匹配演员姓名或 ID；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/series-subscriptions` | `API Key/JWT` | query:page（整数，≥1）<br>query:page_size（整数，1–100） | - | 系列订阅；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/collection-subscriptions` | `API Key/JWT` | query:kind<br>query:page（整数，≥1）<br>query:page_size（整数，1–100） | - | 片商、清单、番号或导演聚合订阅；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/subscriptions/completed` | `API Key/JWT` | query:page（整数，≥1）<br>query:page_size（整数，1–100）<br>query:keyword | - | 已完成订阅；关键词匹配番号、标题和已匹配资源名 |
| POST | `/api/v1/javdb/subscriptions/completed/batch-delete` | `API Key/JWT` | - | [JavdbCompletedSubscriptionBatchDeleteForm](#javdbcompletedsubscriptionbatchdeleteform) | 删除所选完成归档；若父订阅仍在，后续检查可能重新发现影片 |
| GET | `/api/v1/javdb/subscriptions/blacklist` | `API Key/JWT` | query:page（整数，≥1）<br>query:page_size（整数，1–100） | - | 番号、类别与文件名黑名单 |
| POST | `/api/v1/javdb/subscriptions/blacklist` | `API Key/JWT` | - | [JavdbSubscriptionBlacklistForm](#javdbsubscriptionblacklistform) | 添加番号、类别或文件名黑名单 |
| POST | `/api/v1/javdb/subscriptions/blacklist/test` | `API Key/JWT` | - | [JavdbSubscriptionBlacklistTestForm](#javdbsubscriptionblacklisttestform) | 测试番号/类别/文件名黑名单；类别测试需 JavDB 登录 |
| PUT | `/api/v1/javdb/subscriptions/blacklist/{blacklist_id}` | `API Key/JWT` | path:blacklist_id（整数） | [JavdbSubscriptionBlacklistForm](#javdbsubscriptionblacklistform) | 更新番号、类别或文件名黑名单 |
| DELETE | `/api/v1/javdb/subscriptions/blacklist/{blacklist_id}` | `API Key/JWT` | path:blacklist_id（整数） | - | 删除番号、类别或文件名黑名单 |
| POST | `/api/v1/javdb/actor-subscriptions` | `API Key/JWT` | - | [JavdbActorSubscriptionForm](#javdbactorsubscriptionform) | 创建演员订阅 |
| POST | `/api/v1/javdb/series-subscriptions` | `API Key/JWT` | - | [JavdbSeriesSubscriptionForm](#javdbseriessubscriptionform) | 创建系列订阅 |
| POST | `/api/v1/javdb/collection-subscriptions` | `API Key/JWT` | - | [JavdbCollectionSubscriptionForm](#javdbcollectionsubscriptionform) | 创建片商、清单、番号或导演订阅 |
| PUT | `/api/v1/javdb/actor-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | [JavdbActorSubscriptionForm](#javdbactorsubscriptionform) | 更新演员订阅 |
| PUT | `/api/v1/javdb/series-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | [JavdbSeriesSubscriptionForm](#javdbseriessubscriptionform) | 更新系列订阅 |
| PUT | `/api/v1/javdb/collection-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | [JavdbCollectionSubscriptionForm](#javdbcollectionsubscriptionform) | 更新聚合订阅 |
| DELETE | `/api/v1/javdb/actor-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | - | 删除演员订阅 |
| DELETE | `/api/v1/javdb/series-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | - | 删除系列订阅 |
| DELETE | `/api/v1/javdb/collection-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | - | 删除聚合订阅 |
| POST | `/api/v1/javdb/actor-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id（整数） | - | 归档明确归属的影片，移除演员父订阅并停止发现 |
| POST | `/api/v1/javdb/series-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id（整数） | - | 归档明确归属的影片，移除系列父订阅并停止发现 |
| POST | `/api/v1/javdb/collection-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id（整数） | - | 归档明确归属的影片，移除片商/导演/清单/番号父订阅并停止发现 |
| POST | `/api/v1/javdb/actor-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id（整数） | - | 匿名发现演员作品并匹配本地资源；有效登录时可查询启用的在线来源 |
| POST | `/api/v1/javdb/series-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id（整数） | - | 立即检查系列订阅；需 JavDB 登录 |
| POST | `/api/v1/javdb/collection-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id（整数） | - | 立即检查片商、清单、番号或导演订阅；需 JavDB 登录 |
| GET | `/api/v1/javdb/subscriptions/default-rule` | `API Key/JWT` | - | - | 读取订阅默认资源规则 |
| PUT | `/api/v1/javdb/subscriptions/default-rule` | `API Key/JWT` | - | [JavdbSubscriptionDefaultRuleForm](#javdbsubscriptiondefaultruleform) | 保存订阅默认资源规则 |
| GET | `/api/v1/javdb/subscriptions/resource-priority` | `API Key/JWT` | - | - | 读取订阅资源来源优先级及独立开关；未配置时返回默认顺序、全部开启 |
| PUT | `/api/v1/javdb/subscriptions/resource-priority` | `API Key/JWT` | - | [JavdbSubscriptionResourcePriorityForm](#javdbsubscriptionresourcepriorityform) | 保存订阅资源来源优先级及独立开关 |
| GET | `/api/v1/javdb/subscriptions/ranking` | `API Key/JWT` | - | - | 读取排行榜自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/ranking` | `API Key/JWT` | - | [JavdbRankingSubscriptionForm](#javdbrankingsubscriptionform) | 保存排行榜自动订阅配置 |
| GET | `/api/v1/javdb/subscriptions/new-magnets` | `API Key/JWT` | - | - | 读取新种自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/new-magnets` | `API Key/JWT` | - | [JavdbNewMagnetsSubscriptionForm](#javdbnewmagnetssubscriptionform) | 保存新种自动订阅并重载计划 |
| GET | `/api/v1/javdb/subscriptions/top250` | `API Key/JWT` | - | - | 读取 TOP 250 自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/top250` | `API Key/JWT` | - | [JavdbTop250SubscriptionForm](#javdbtop250subscriptionform) | 保存 TOP 250 自动订阅配置 |
| POST | `/api/v1/javdb/subscriptions` | `API Key/JWT` | - | [JavdbSubscriptionForm](#javdbsubscriptionform) | 创建影片订阅 |
| POST | `/api/v1/javdb/subscriptions/share/export` | `API Key/JWT` | - | [JavdbSubscriptionShareOptions](#javdbsubscriptionshareoptions) | 导出 AVDBSHARE 分享码 |
| POST | `/api/v1/javdb/subscriptions/share/analyze` | `API Key/JWT` | - | [JavdbSubscriptionShareTextForm](#javdbsubscriptionsharetextform) | 分析 AVDBSHARE 或 DBO 分享码 |
| POST | `/api/v1/javdb/subscriptions/share/import` | `API Key/JWT` | - | [JavdbSubscriptionShareImportForm](#javdbsubscriptionsharetextform) | 预览后导入订阅分享码 |
| POST | `/api/v1/javdb/subscriptions/sync` | `API Key/JWT` | - | - | 同步 JavDB 想看；需 JavDB 登录 |
| POST | `/api/v1/javdb/subscriptions/check-all` | `API Key/JWT` | query:kind=movie | - | 检查指定类型全部订阅；movie/actor 支持无登录本地匹配，其他类型需要登录 |
| POST | `/api/v1/javdb/subscriptions/batch` | `API Key/JWT` | - | [JavdbSubscriptionBatchActionForm](#javdbsubscriptionbatchactionform) | 批量启用、暂停、删除影片/演员订阅；影片还支持标记完成 |
| POST | `/api/v1/javdb/subscriptions/check-tasks` | `API Key/JWT` | query:kind=movie<br>query:subscription_id（整数，≥1） | - | 启动后台订阅检查任务 |
| GET | `/api/v1/javdb/subscriptions/check-tasks` | `API Key/JWT` | - | - | 读取运行中的订阅检查任务及进度 |
| GET | `/api/v1/javdb/subscriptions/check-tasks/closed` | `API Key/JWT` | - | - | 读取已关闭的订阅检查任务面板状态 |
| DELETE | `/api/v1/javdb/subscriptions/check-tasks/closed` | `API Key/JWT` | - | - | 重新打开最近关闭的任务面板 |
| GET | `/api/v1/javdb/subscriptions/check-tasks/{task_id}` | `API Key/JWT` | path:task_id | - | 读取单个订阅检查任务 |
| POST | `/api/v1/javdb/subscriptions/check-tasks/{task_id}/close` | `API Key/JWT` | path:task_id | - | 关闭任务面板但不停止运行中的任务 |
| POST | `/api/v1/javdb/subscriptions/check-tasks/{task_id}/stop` | `API Key/JWT` | path:task_id | - | 协作式停止订阅检查任务 |
| PUT | `/api/v1/javdb/subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | [JavdbSubscriptionForm](#javdbsubscriptionform) | 更新影片订阅 |
| DELETE | `/api/v1/javdb/subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id（整数） | - | 删除影片订阅 |
| POST | `/api/v1/javdb/subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id（整数）<br>query:kind=movie | - | 立即检查影片订阅；支持无登录本地匹配 |
| GET | `/api/v1/javdb/search/actors/local` | `API Key/JWT` | query:q*（1–120 字符）<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50） | - | 在本地按演员姓名或别名查找已有页面 ID 的演员，无需 JavDB 登录 |
| GET | `/api/v1/javdb/search` | `API Key/JWT` | query:q*（1–120 字符）<br>query:type=movie<br>query:movie_type=all<br>query:movie_filter_by=all<br>query:movie_sort_by=relevance<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50） | - | 搜索影片、番号、演员、系列、片商、导演、清单或标签；影片/标签结果可用 `all`、`magnets`、`can_play`、`subtitle` 筛选，需 JavDB 登录 |
| GET | `/api/v1/javdb/tags` | `API Key/JWT` | query:type=all<br>query:include_main=false（布尔） | - | 读取在线标签，需 JavDB 登录 |
| GET | `/api/v1/javdb/actors` | `API Key/JWT` | query:type=0<br>query:page=1（整数，1–9999）<br>query:limit=50（整数，1–50） | - | 按有码、无码或欧美分类读取演员列表，有已保存会话时会一并使用 |
| GET | `/api/v1/javdb/actors/recommend` | `API Key/JWT` | - | - | 读取推荐、新人、月榜和 FANZA（DMM）演员，有已保存会话时会一并使用 |
| GET | `/api/v1/javdb/actors/{actor_id}` | `API Key/JWT` | path:actor_id | - | 演员详情与关联作品 |
| GET | `/api/v1/javdb/actors/{actor_id}/mapping-biography` | `API Key/JWT` | path:actor_id<br>query:names<br>query:tmdb_id | - | JavDB 演员缺少资料时，按演员映射名称/TMDB ID 读取补充简介 |
| GET | `/api/v1/javdb/series/{series_id}` | `API Key/JWT` | path:series_id | - | 系列详情与关联作品 |
| GET | `/api/v1/javdb/codes/{code_id}` | `API Key/JWT` | path:code_id | - | 番号详情 |
| GET | `/api/v1/javdb/makers/{maker_id}` | `API Key/JWT` | path:maker_id | - | 片商详情 |
| GET | `/api/v1/javdb/directors/{director_id}` | `API Key/JWT` | path:director_id | - | 导演详情与关联作品 |
| POST | `/api/v1/javdb/actors/{actor_id}/collection` | `API Key/JWT` | path:actor_id | [JavdbActorCollectionPayload](#javdb-收藏请求体) | 收藏或取消收藏演员；需 JavDB 登录 |
| POST | `/api/v1/javdb/codes/{code_id}/collection` | `API Key/JWT` | path:code_id | [JavdbCodeCollectionPayload](#javdb-收藏请求体) | 收藏或取消收藏番号；需 JavDB 登录 |
| POST | `/api/v1/javdb/makers/{maker_id}/collection` | `API Key/JWT` | path:maker_id | [JavdbMakerCollectionPayload](#javdb-收藏请求体) | 收藏或取消收藏片商；需 JavDB 登录 |
| POST | `/api/v1/javdb/series/{series_id}/collection` | `API Key/JWT` | path:series_id | [JavdbSeriesCollectionPayload](#javdb-收藏请求体) | 收藏或取消收藏系列；需 JavDB 登录 |
| POST | `/api/v1/javdb/directors/{director_id}/collection` | `API Key/JWT` | path:director_id | [JavdbDirectorCollectionPayload](#javdbdirectorcollectionpayload) | 收藏或取消收藏导演；需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/latest` | `API Key/JWT` | query:type=all<br>query:filter_by=all<br>query:sort_by=update<br>query:order_by=desc<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50） | - | 最新影片列表 |
| GET | `/api/v1/javdb/rankings` | `API Key/JWT` | query:type=0<br>query:period=daily | - | 日/周/月排行榜 |
| GET | `/api/v1/javdb/movies/tags` | `API Key/JWT` | query:tag_id（≤120 字符）<br>query:tag_ids（≤1024 字符）<br>query:main_filter=all（≤32 字符）<br>query:movie_filter_by=all（≤16 字符）<br>query:actor_id（≤120 字符）<br>query:list_id（≤120 字符）<br>query:code_id（≤120 字符）<br>query:series_id（≤120 字符）<br>query:series_type（≤1 字符）<br>query:maker_id（≤120 字符）<br>query:director_id（≤120 字符）<br>query:publisher_id（≤120 字符）<br>query:mcps（≤7 字符）<br>query:year（≤4 字符）<br>query:duration（≤8 字符）<br>query:month（≤2 字符）<br>query:type=all<br>query:sort_by=release（≤32 字符）<br>query:order_by=desc<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50） | - | 按分类/标签、演员、清单、导演等条件筛选影片；资源筛选可选 `all`、`magnets`、`can_play`、`subtitle`，排序可用 `release`、`score`、`hit`、`want_watch_count`、`watched_count` |
| GET | `/api/v1/javdb/rankings/playback` | `API Key/JWT` | query:filter_by=all<br>query:period=daily | - | 热播影片 |
| GET | `/api/v1/javdb/movies/recommend` | `API Key/JWT` | query:type<br>query:period<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50） | - | 分页读取推荐影片，`period` 可选 `daily`、`weekly`、`monthly` |
| GET | `/api/v1/javdb/reviews/hotly` | `API Key/JWT` | query:period=latest<br>query:page=1（整数，1–9999）<br>query:limit=50（整数，1–50） | - | 分页读取评论，`period` 可选 `latest`、`daily`、`weekly`、`monthly` |
| GET | `/api/v1/javdb/movies/top` | `API Key/JWT` | query:period<br>query:type=all<br>query:type_value（≤120 字符）<br>query:start_rank=1（整数，≥1）<br>query:ignore_watched=false（布尔）<br>query:page=1（整数，1–9999）<br>query:limit=50（整数，1–50） | - | TOP 250，需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/may-also-like` | `API Key/JWT` | query:movie_id*（1–120 字符） | - | 读取猜你喜欢，需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/{movie_id}/preview.m3u8` | `API Key/JWT` | path:movie_id | - | 获取预告片 HLS 播放清单 |
| GET | `/api/v1/javdb/movies/{movie_id}/play` | `API Key/JWT` | path:movie_id<br>query:source_id（整数，≥1） | - | 获取[正片播放地址](#javdb-正片播放)，需 JavDB 登录和上游权限 |
| GET | `/api/v1/javdb/playback/{handle}` | `API Key/JWT` | path:handle | - | 用临时地址获取 HLS 清单或分片，需 JavDB 登录。分片可带 `Range` 请求头 |
| GET | `/api/v1/javdb/preview/assets` | `API Key/JWT` | query:url*（10–4096 字符）<br>query:movie_id*（1–120 字符） | - | 读取预告片的子清单或分片 |
| POST | `/api/v1/javdb/movies/{movie_id}/review` | `API Key/JWT` | path:movie_id | [JavdbMovieReviewPayload](#javdbmoviereviewpayload) | 保存想看/看过、评分和评论；需 JavDB 登录 |
| DELETE | `/api/v1/javdb/movies/{movie_id}/review` | `API Key/JWT` | path:movie_id<br>query:review_id（≤120 字符） | - | 删除影片评论或观影状态；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_codes` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=48（整数，1–60） | - | 当前用户收藏的番号；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_actors` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=60（整数，1–60） | - | 当前用户收藏的演员；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_series` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=48（整数，1–48） | - | 当前用户收藏的系列；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_makers` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=48（整数，1–48） | - | 当前用户收藏的片商；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_directors` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=48（整数，1–48） | - | 当前用户收藏的导演；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_lists` | `API Key/JWT` | query:page=1（整数，1–9999）<br>query:limit=48（整数，1–48） | - | 当前用户收藏的清单；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/review_movies` | `API Key/JWT` | query:status=want_watch<br>query:type=0<br>query:sort_by=create<br>query:order_by=desc<br>query:star（≤8 字符）<br>query:page=1（整数，1–9999）<br>query:limit=48（整数，1–48） | - | 当前用户想看或看过的影片，可用 `star` 筛选评分，需 JavDB 登录 |
| GET | `/api/v1/javdb/users/recent_viewed` | `API Key/JWT` | - | - | 当前用户最近浏览；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/{user_id}/reviews` | `API Key/JWT` | path:user_id<br>query:page=1（整数，1–9999）<br>query:limit=24（整数，1–50）<br>query:sort_by=latest | - | 读取指定 JavDB 用户的评论；可选 JavDB 会话 |
| GET | `/api/v1/javdb/lists/simple` | `API Key/JWT` | query:movie_id（1–120 字符） | - | 读取可加入的清单；需 JavDB 登录 |
| GET | `/api/v1/javdb/lists/related` | `API Key/JWT` | query:movie_id*（1–120 字符）<br>query:page=1（整数，1–9999）<br>query:limit=15（整数，1–15） | - | 读取影片相关清单 |
| GET | `/api/v1/javdb/lists/{list_id}` | `API Key/JWT` | path:list_id | - | 读取清单详情；需 JavDB 登录 |
| POST | `/api/v1/javdb/lists/{list_id}/collection` | `API Key/JWT` | path:list_id | [JavdbListCollectionPayload](#javdblistcollectionpayload) | 收藏或取消收藏清单；需 JavDB 登录 |
| POST | `/api/v1/javdb/lists/{list_id}/movie` | `API Key/JWT` | path:list_id | [JavdbListMovieActionPayload](#javdblistmovieactionpayload) | 添加或移除清单影片；需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/{movie_id}` | `API Key/JWT` | path:movie_id<br>query:from_rankings=false（布尔）<br>query:fresh_score=false（布尔） | - | 影片详情需 JavDB 登录，`fresh_score=true` 请求时跳过部分详情缓存/回退 |
| GET | `/api/v1/javdb/movies/{movie_id}/magnets` | `API Key/JWT` | path:movie_id<br>query:number（≤120 字符） | - | 读取在线磁链；可选 JavDB 会话 |
| POST | `/api/v1/javdb/movies/{movie_id}/comment-resources/sync` | `API Key/JWT` | path:movie_id | - | 提取评论区磁力/ED2K 资源 |
| GET | `/api/v1/javdb/movies/{movie_id}/comment-resources` | `API Key/JWT` | path:movie_id | - | 读取已提取的评论区资源 |
| GET | `/api/v1/javdb/movies/{movie_id}/reviews` | `API Key/JWT` | path:movie_id<br>query:page=1（整数，1–9999）<br>query:limit=15（整数，1–50） | - | 读取影片评论与相关清单 |

订阅列表接口的 `page`、`page_size` 均为可选，`page` 从 1 开始、`page_size` 范围为 1–100；不传分页参数时保留旧版数组响应，传入后返回 `items/page/page_size/total/total_pages/has_next` 等分页信息。影片订阅列表可用 `sort_by`、`sort_order` 选择排序。评论区资源提取通常先调用 `sync`，再读取对应的 GET 接口。

`GET /api/v1/javdb/movies/{movie_id}` 缺少简介时可返回顶层 `summary_fallback_pending=true`，表示已安排后台 Javtxt 查询；后续读取可获得补充简介，不再等待外站完成才返回基本详情。没有匹配、查询失败或未安排补充时不伪造简介。

`GET /api/v1/javdb/movies/{movie_id}/magnets` 仍保留磁力专用契约，不因本地 LTX 包含 ED2K 就将其塞入磁力响应。在线界面的磁力/ED2K 合并还读取 `GET /api/v1/articles/torrents?keyword=番号`，按完整番号及协议/hash 去重；自动订阅则直接读取包含两种协议的本地候选。

### TG 监控（32 条）

本组全部要求 **JWT**，不能仅使用访问令牌；监控个人账号的登录会话与 Telegram Bot Token 独立。`page` 从 1 开始，`page_size` 默认 20、范围 1–100。界面操作和安全边界见 [TG 监控](TG监控)。

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/telegram-monitor` | `JWT` | - | - | 登录、启用、连接、限流状态及会话、下载器选项；不返回 API Hash 或授权会话 |
| PUT | `/api/v1/telegram-monitor/account` | `JWT` | - | [AccountSettings](#tg-监控请求体) | 保存应用凭据、手机号及结果通知开关 |
| PATCH | `/api/v1/telegram-monitor/enabled` | `JWT` | - | [MonitorSwitch](#tg-监控请求体) | 监控总开关，开启前必须已登录 |
| POST | `/api/v1/telegram-monitor/login/code` | `JWT` | - | [AccountSettings](#tg-监控请求体)（可省略） | 请求验证码，返回 request_id |
| POST | `/api/v1/telegram-monitor/login/verify` | `JWT` | - | [LoginCode](#tg-监控请求体) | 提交验证码或两步验证密码 |
| POST | `/api/v1/telegram-monitor/logout` | `JWT` | - | [LogoutOptions](#tg-监控请求体)（可省略） | 撤销授权并移除会话规则，按选项保留历史与去重 |
| POST | `/api/v1/telegram-monitor/logout/force` | `JWT` | - | [LogoutOptions](#tg-监控请求体)（可省略） | 强制断开并清除本地账号和规则，按选项保留历史与去重；不撤销远端授权 |
| GET | `/api/v1/telegram-monitor/dialogs` | `JWT` | - | - | 读取当前账号可访问会话 |
| PUT | `/api/v1/telegram-monitor/channels` | `JWT` | - | [ChannelRule](#channelrule) | 创建或更新会话规则 |
| DELETE | `/api/v1/telegram-monitor/channels/{channel_id}` | `JWT` | path:channel_id（整数） | - | 移除规则并跳过关联待处理工作 |
| GET | `/api/v1/telegram-monitor/records` | `JWT` | query:page=1（整数，≥1）<br>query:page_size=20（整数，1–100） | - | 下载处理记录 |
| DELETE | `/api/v1/telegram-monitor/records` | `JWT` | - | - | 清空全部可见处理历史，不取消后台任务 |
| POST | `/api/v1/telegram-monitor/records/{resource_id}/retry` | `JWT` | path:resource_id（整数） | - | 仅重试明确失败的下载提交 |
| GET | `/api/v1/telegram-monitor/resolutions` | `JWT` | query:page=1（整数，≥1）<br>query:page_size=20（整数，1–100）<br>query:status=all（all / issues / failed / uncertain / timeout / active / resolved / skipped） | - | 取链记录与各状态数量 |
| POST | `/api/v1/telegram-monitor/resolutions/retry` | `JWT` | - | [ResolutionBatchRetry](#tg-监控请求体) | 按异常、失败、待核实或超时筛选跨页重新取链 |
| DELETE | `/api/v1/telegram-monitor/resolutions` | `JWT` | - | - | 清空全部可见取链历史 |
| POST | `/api/v1/telegram-monitor/resolutions/{job_id}/retry` | `JWT` | path:job_id（整数） | [ResolutionRetry](#tg-监控请求体)（可省略） | 单条重新取链，保留已取得链接 |
| POST | `/api/v1/telegram-monitor/resolutions/{job_id}/dismiss` | `JWT` | path:job_id（整数） | - | 人工结束待核实请求，允许后续请求继续 |
| GET | `/api/v1/telegram-monitor/forwards` | `JWT` | query:page=1（整数，≥1）<br>query:page_size=20（整数，1–100） | - | 发布记录 |
| DELETE | `/api/v1/telegram-monitor/forwards` | `JWT` | - | - | 清空全部可见发布历史，不删除目标消息 |
| POST | `/api/v1/telegram-monitor/forwards/{job_id}/retry` | `JWT` | path:job_id（整数） | - | 重试一条发布 |
| POST | `/api/v1/telegram-monitor/forwards/republish` | `JWT` | - | [RepublishForwards](#tg-监控请求体) | 按当前规则将已发布记录重新发送为新消息，保留旧消息 |
| POST | `/api/v1/telegram-monitor/channels/{channel_id}/export` | `JWT` | path:channel_id（整数） | [LtxExportConfirmation](#tg-监控请求体) | 将该会话已提取链接排队写入本地 LTX |
| GET | `/api/v1/telegram-monitor/channels/{channel_id}/export-issues` | `JWT` | path:channel_id（整数）<br>query:page=1（整数，≥1）<br>query:page_size=20（整数，1–100） | - | 未精确匹配的单条导出资源 |
| POST | `/api/v1/telegram-monitor/channels/{channel_id}/export-issues` | `JWT` | path:channel_id（整数） | [LtxResourceReview](#tg-监控请求体) | 修正番号并导出，或删除并排除 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/auto-export` | `JWT` | path:channel_id（整数） | [LtxAutoExport](#tg-监控请求体) | 开关后续资源自动导出 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/ltx-source` | `JWT` | path:channel_id（整数） | [LtxAutoExport](#tg-监控请求体) | 确认/关闭 Jasna LTX 来源；关闭时同时关闭自动导出 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/resource-source` | `JWT` | path:channel_id（整数） | [ResourceSource](#tg-监控请求体) | 确认 none / ltx / ltxjav 来源，单会话只选一个 |
| PATCH | `/api/v1/telegram-monitor/preferences` | `JWT` | - | [MonitorPreferences](#tg-监控请求体) | 独立保存通知及提取失败重试次数 |
| POST | `/api/v1/telegram-monitor/login/cancel` | `JWT` | - | [LoginRequest](#tg-监控请求体) | 取消当前登录请求 |
| POST | `/api/v1/telegram-monitor/login/qr` | `JWT` | - | [AccountSettings](#tg-监控请求体) | 开始扫码登录 |
| POST | `/api/v1/telegram-monitor/login/qr/status` | `JWT` | - | [LoginRequest](#tg-监控请求体) | 读取扫码状态；按响应继续两步验证 |

普通退出与强制退出都接受可选的 `LogoutOptions`；传 `{}` 或省略对象中的字段时，默认保留取链、发布、处理三类记录及对应去重信息，字段须为 JSON 布尔值。普通退出省略整个请求体也会保留；强制退出省略整个请求体时保留旧版全部清理语义，需要保留历史的客户端应明确发送 `{}` 或三项 `true`。强制退出可在限流或常规注销无法完成时使用，会取消旧账号工作并清除 API ID、API Hash、手机号、授权会话和规则；保留已导出资源、下载器任务和目标消息。取消保留处理记录时也会清除关联 TG 下载日志。退出时保留历史不会恢复已取消的待处理任务；强制退出后的 Telegram 服务端会话需另到设备管理撤销。账号重置期间的旧请求返回“原 TG 账号操作已取消，请重新登录”，调用方不应重放旧账号的写请求。

状态响应的会话对象新增 `source_pending`、`source_completed`、`source_failed`、`source_error`，用于单独报告原消息补全；跳过或失败不等同于 LTX 导出或目标发布失败。`GET .../export-issues` 返回的 `record_notices`、`record_notice_total` 说明无可逐条操作链接的历史警告，区别于 `items/total` 的真正待修正资源；不要仅依靠提示文字构造导出写入。

### R18 数据库与 OTA（9 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/r18/dump/status` | `JWT` | - | - | 获取本地 R18 版本、行数和当前任务 |
| POST | `/api/v1/r18/dump/import` | `JWT` | - | - | 检查并按需启动在线全量导入 |
| POST | `/api/v1/r18/dump/import-manual` | `JWT` | - | [R18 全量数据库上传表单](#文件上传) | 上传压缩数据库并启动导入 |
| GET | `/api/v1/r18/update-source` | `JWT` | - | - | 获取当前增量更新源状态 |
| POST | `/api/v1/r18/update-source/check` | `JWT` | - | - | 检查可用增量链，留意基线是否就绪 |
| POST | `/api/v1/r18/update-source/apply` | `JWT` | - | - | 校验更新源并启动增量导入 |
| POST | `/api/v1/r18/dump/clear` | `JWT` | - | - | 清空 R18 数据库，检查 `data.cleared` |
| POST | `/api/v1/r18/ota/export` | `JWT` | - | - | 导出 R18 OTA 包 |
| POST | `/api/v1/r18/ota/publish` | `JWT` | - | - | 发布 R18 OTA 包 |

### 任务计划（11 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/tasks/` | `JWT` | - | - | 列出已配置的任务计划 |
| POST | `/api/v1/tasks/` | `JWT` | - | [TaskForm](#taskformtaskform) | 新建任务计划并返回保存后的任务 |
| PUT | `/api/v1/tasks/` | `JWT` | - | [TaskForm](#taskformtaskform) | 按请求体中的 `id` 更新计划并返回任务 |
| GET | `/api/v1/tasks/funcs` | `JWT` | - | - | 获取可选任务函数和参数 |
| POST | `/api/v1/tasks/log/search` | `JWT` | - | [TaskLogFilter](#tasklogfiltertasklogfilter) | 筛选执行日志，返回 `total` 和 `items` |
| DELETE | `/api/v1/tasks/log/{log_id}` | `JWT` | path:log_id（整数） | - | 删除指定执行日志 |
| GET | `/api/v1/tasks/run/{task_id}` | `JWT` | path:task_id（整数） | - | 立即启动该任务 |
| GET | `/api/v1/tasks/running` | `JWT` | - | - | 列出正在运行的任务 ID |
| GET | `/api/v1/tasks/sections` | `JWT` | - | - | 读取任务可选站点版块 |
| GET | `/api/v1/tasks/stop/{task_id}` | `JWT` | path:task_id（整数） | - | 请求停止任务，可通过 `running` 核对是否结束 |
| DELETE | `/api/v1/tasks/{task_id}` | `JWT` | path:task_id（整数） | - | 删除该任务计划 |

### 下载规则（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/rules/` | `JWT` | - | - | 列出下载规则 |
| POST | `/api/v1/rules/` | `JWT` | - | [RuleForm](#ruleformruleform) | 新增下载规则并返回保存的规则 |
| PUT | `/api/v1/rules/` | `JWT` | - | [RuleForm](#ruleformruleform) | 按请求体中的 `id` 修改规则 |
| DELETE | `/api/v1/rules/{rule_id}` | `JWT` | path:rule_id | - | 删除指定规则 |

### 下载记录（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/v1/download-log/search` | `JWT` | - | [DownloadLogFilter](#downloadlogfilterdownloadlogfilter) | 分页查询下载记录，返回 `items`、`total`、`hasMore` 等 |
| GET | `/api/v1/download-log/options` | `JWT` | - | - | 列出资源类型、来源和提交状态的可选值 |
| GET | `/api/v1/download-log/state` | `JWT` | - | - | 返回已接受的提交总数 `download_count` 及分版块统计 `section_count` |
| POST | `/api/v1/download-log/{log_id}/retry` | `JWT` | path:log_id（整数） | - | 重新提交明确失败的记录，返回 `id`、`status`、`status_label` |

### 统计（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/stats` | `API Key/JWT` | - | - | 直接返回版本、资源数、订阅数与历史统计 |

### 图片代理（9 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/img-proxy/` | `公开` | query:url*<br>query:referer<br>query:mode<br>query:w（整数）<br>query:q（整数）<br>query:fmt<br>query:cover_all=false（布尔）<br>query:javdb_image_policy | - | 代理图片，按参数调整封面尺寸、质量或格式 |
| GET | `/api/v1/img-proxy/bing-wallpaper` | `公开` | - | - | 获取 Bing 壁纸地址、原始地址和版权信息 |
| POST | `/api/v1/img-proxy/cache/clear` | `公开` | - | - | 清空图片代理缓存 |
| GET | `/api/v1/img-proxy/cache/items` | `公开` | query:min_bytes=0（整数）<br>query:limit=100（整数） | - | 按最小字节数和数量上限列出缓存 |
| GET | `/api/v1/img-proxy/cache/stats` | `公开` | - | - | 查看缓存统计 |
| GET | `/api/v1/img-proxy/telegram/{cache_key}` | `公开` | path:cache_key | - | 读取已缓存的 Telegram 图片 |
| GET | `/api/v1/img-proxy/cache/{cache_key}` | `公开` | path:cache_key | - | 按缓存键读取图片 |
| GET | `/api/v1/img-proxy/login-posters` | `公开` | - | - | 列出登录页海报 |
| GET | `/api/v1/img-proxy/login-posters/{poster_key}` | `公开` | path:poster_key | - | 读取登录页指定海报图片 |

### Emby 导航（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/emby/link` | `API Key/JWT` | query:target* | - | 根据请求来源生成 Emby 导航地址，返回 302 |

### Webhook（13 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/webhook/emby` | `Webhook` | - | [JSON 事件对象](#回调鉴权) | 接收 Emby 媒体新增或删除事件，检查 `code` 和 `msg` |
| GET | `/api/webhook/emby-count` | `API Key/JWT` | - | - | 直接返回选定用户的媒体库统计 `count`，读取异常时也可能为 0 |
| POST | `/api/webhook/emby/actress-completion/cancel` | `API Key/JWT` | - | - | 请求取消正在进行的演员信息补齐 |
| POST | `/api/webhook/emby/actress-completion/preview` | `API Key/JWT` | - | - | 预览演员资料补齐范围 |
| POST | `/api/webhook/emby/actress-completion/start` | `API Key/JWT` | - | - | 启动演员资料补齐，需要启用对应功能并配置 TMDB |
| GET | `/api/webhook/emby/actress-completion/status` | `API Key/JWT` | - | - | 读取演员资料补齐进度及结果 |
| POST | `/api/webhook/emby/match` | `API Key/JWT` | query:mode=full | - | 比对已同步媒体与资源，可传 `full` 或 `incremental` |
| GET | `/api/webhook/emby/nfo-director-cleanup/directories` | `API Key/JWT` | query:path | - | 浏览可选的 NFO 目录 |
| POST | `/api/webhook/emby/nfo-director-cleanup/start` | `API Key/JWT` | - | [NfoDirectorCleanupStartPayload](#nfodirectorcleanupstartpayloadnfodirectorcleanupstartpayload)（可省略） | 启动导演标签清理，直接修改 NFO 时需指定目录 |
| GET | `/api/webhook/emby/nfo-director-cleanup/status` | `API Key/JWT` | - | - | 读取导演标签清理进度及结果 |
| POST | `/api/webhook/emby/refresh` | `API Key/JWT` | - | - | 从 Emby 同步媒体并启动全量匹配 |
| GET | `/api/webhook/emby/refresh-status` | `API Key/JWT` | - | - | 获取媒体同步与匹配进度 |
| POST | `/api/webhook/telegram` | `Webhook` | - | [JSON 事件对象](#回调鉴权) | 接收 Telegram Update 对象，停用或轮询模式下会忽略回调 |

### 图片响应头

以下六个图片路径还支持 `HEAD`，可以查询状态码、内容类型等响应头。请求参数与同路径的 `GET` 相同，不返回图片正文。

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 用途与结果 |
| --- | --- | --- | --- | --- | --- |
| HEAD | `/api/v1/actors/{actor_id}/image` | `公开` | path:actor_id<br>query:tag<br>query:image_type=Primary<br>query:image_index（整数） | - | 只返回演员图片的响应头 |
| HEAD | `/api/v1/articles/javdb-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:position=0（整数） | - | 只返回JavDB 剧照的响应头 |
| HEAD | `/api/v1/articles/r18-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:kind=gallery<br>query:position=0（整数）<br>query:high_resolution=false（布尔） | - | 只返回R18 主图的响应头 |
| HEAD | `/api/v1/articles/r18-gallery/still` | `API Key/JWT` | query:number*<br>query:source_url* | - | 只返回R18 剧照的响应头 |
| HEAD | `/api/v1/articles/{tid}/cover` | `API Key/JWT` | path:tid（整数） | - | 只返回资源封面的响应头 |
| HEAD | `/api/v1/articles/{tid}/image` | `API Key/JWT` | path:tid（整数）<br>query:source_url*<br>query:role=preview<br>query:position=0（整数） | - | 只返回资源图片的响应头 |

## 请求体模型速查

按目录中的模型名查找 JSON、表单和文件字段。「必填」表示请求校验要求，部分操作还需要满足表格下方的业务条件。可选字段可省略，只有类型允许 `null` 时才传 `null`。

### ActorBulkDeleteItem（嵌套项）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `id` | string | 是 | |
| `name` | string | 是 | |

### ActorDuplicateBulkResolveItem（嵌套项）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `mapping_id` | integer | 是 | |
| `source_names` | string[] | 是 | |
| `source_ids` | string[] | 否 | `[]` |
| `target_name` | string | 是 | |
| `target_id` | string | 否 | |

### ActorBulkDeletePayload（`ActorBulkDeletePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `actors` | ActorBulkDeleteItem[] | 是 | |

### ActorMissingAvatarCompletionPayload（`ActorMissingAvatarCompletionPayload`）

用于启动无头像演员后台补全；接口会先取得当前全部无头像演员快照，不受网页当前分页限制。必须至少选择头像、TMDB ID 或简介中的一项；选择补全头像时至少提供一个头像源。

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `fetch_avatar` | boolean | 否 | `true` |
| `update_tmdb_id` | boolean | 否 | `true` |
| `fetch_bio` | boolean | 否 | `true` |
| `avatar_sources` | string[]，值为 `tmdb` 或 `gfriends` | 否 | `["tmdb","gfriends"]` |

### ActorDeletePayload（`ActorDeletePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `name` | string | 是 | |

### ActorDuplicateBulkResolvePayload（`ActorDuplicateBulkResolvePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `items` | ActorDuplicateBulkResolveItem[] | 是 | |

### ActorDuplicateResolvePayload（`ActorDuplicateResolvePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `mapping_id` | integer | 是 | |
| `source_names` | string[] | 是 | |
| `source_ids` | string[] | 否 | `[]` |
| `target_name` | string | 是 | |
| `target_id` | string | 否 | |

### ActorLanguageRenamePayload（`ActorLanguageRenamePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `language` | string | 是 | |
| `merge_duplicates` | boolean | 否 | `false` |

### ActorOverviewPayload（`ActorOverviewPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `overview` | string | 是 | |

### ActorRematchPayload（`ActorRematchPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `name` | string | 否 | |
| `overwrite_avatar` | boolean | 否 | `true` |
| `overwrite_tmdb_id` | boolean | 否 | `true` |
| `overwrite_bio` | boolean | 否 | `true` |
| `avatar_sources` | string[] | 否 | `["tmdb","gfriends"]` |

### ActorRenamePayload（`ActorRenamePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `old_name` | string | 是 | |
| `new_name` | string | 是 | |

### ActorTmdbIdPayload（`ActorTmdbIdPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `name` | string | 是 | |
| `tmdb_id` | string | 是 | |

### ArticleQuery（`ArticleQuery`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `page` | integer | 否 | `1` |
| `page_size` | integer | 否 | `10` |
| `keyword` | string \| null | 否 | |
| `website` | string \| null | 否 | |
| `section` | string \| null | 否 | |
| `category` | string \| null | 否 | |
| `in_stock` | boolean \| null | 否 | |
| `emby_in_library` | boolean \| null | 否 | |
| `emby_library_id` | string \| null | 否 | |
| `include_r18_high_res_cover` | boolean \| null | 否 | `false` |
| `date_range` | object \| null | 否 | |
| `number` | string \| null | 否 | |
| `search_mode` | `number`、`keyword` 或 null | 否 | |
| `include_resource_groups` | boolean | 否 | `false` |

`in_stock` 按当前链接的资源哈希是否出现在下载器已接受的提交记录中筛选。`emby_in_library` 按已同步的 Emby 媒体是否含有相同完整番号筛选。两个字段均可传 `true`、`false` 或留空。按入库或未入库筛选时，可同时传 `emby_library_id` 限定媒体库。示例见[资源库](资源库#已下载与已入库标识)。

### ArticleLibraryStatusQuery（`ArticleLibraryStatusQuery`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `numbers` | string[] | 否 | `[]` |

一次最多提交 100 个番号。`matched_numbers` 列出已入库番号，`matched_items` 包含命中的 Emby 条目、详情链接和 `library_names` 媒体库名列表。`magnet_counts` 按完整番号统计去重后的磁力与 ED2K 链接数，`local_subtitle_matches` 返回本地字幕匹配结果。要查看具体资源的下载状态，请使用资源搜索接口。

### LocalSubtitleScanRequest（`LocalSubtitleScanRequest`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `full` | boolean | 否 | `false` |

手动启动字幕扫描时使用；`false` 为增量扫描，`true` 为完整扫描。

### 管理员关闭两步验证表单（`Body_disable_2fa_by_admin_api_v1_users_2fa_disable_admin_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string | 否 | |
| `admin_token` | string | 是 | |

### Passkey 关闭两步验证表单（`Body_disable_2fa_by_passkey_finish_api_v1_users_2fa_disable_passkey_finish_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `state_token` | string | 是 | |
| `credential` | string | 是 | |

### 演员映射 XML 或页面 ID JSON 上传表单（`Body_import_actor_mapping_api_v1_database_actor_import_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | 文件 | 是 | |

### 设置备份上传表单（`Body_import_all_settings_api_v1_database_settings_import_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | 文件 | 是 | |

### 资源文件上传表单（`Body_import_excel_api_v1_articles_import_excel_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | 文件 | 是 | |

### 二次验证表单（`Body_login_2fa_api_v1_users_login_2fa_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `otp_token` | string | 是 | |
| `otp_code` | string | 是 | |
| `recovery_code` | string | 否 | |

### 登录表单（`Body_login_api_v1_users_login_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string | 否 | |
| `password` | string | 是 | |

### Passkey 可用性表单（`Body_login_passkey_available_api_v1_users_login_passkey_available_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string | 否 | |

### Passkey 登录开始表单（`Body_login_passkey_begin_api_v1_users_login_passkey_begin_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string | 否 | |

### Passkey 登录完成表单（`Body_login_passkey_finish_api_v1_users_login_passkey_finish_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `state_token` | string | 是 | |
| `credential` | string | 是 | |

### 恢复码表单（`Body_regenerate_2fa_recovery_codes_api_v1_users_2fa_recovery_codes_regen_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `password` | string | 是 | |

### Passkey 注册开始表单（`Body_register_passkey_begin_api_v1_users_passkeys_register_begin_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `password` | string | 是 | |

### Passkey 注册完成表单（`Body_register_passkey_finish_api_v1_users_passkeys_register_finish_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `state_token` | string | 是 | |
| `credential` | string | 是 | |
| `name` | string | 否 | |

### 两步验证设置表单（`Body_setup_2fa_api_v1_users_2fa_setup_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `password` | string | 是 | |
| `reset_existing` | boolean | 否 | `false` |

### 用户头像上传表单（`Body_upload_user_avatar_api_v1_users_avatar_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `avatar` | 文件 | 是 | |

### DownloadLogFilter（`DownloadLogFilter`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `page` | integer，≥1 | 否 | `1` |
| `page_size` | integer，1–100 | 否 | `20` |
| `start_date` | date \| null | 否 | `null` |
| `end_date` | date \| null | 否 | `null` |
| `keyword` | string \| null | 否 | `null` |
| `resource_types` | string[] | 否 | `[]` |
| `downloader` | string \| null | 否 | `null` |
| `source` | string \| null | 否 | `null` |
| `status` | string \| null | 否 | `null` |
| `save_path` | string \| null | 否 | 兼容旧客户端 |
| `website` | string \| null | 否 | |
| `section` | string \| null | 否 | |

### GfriendsImagePayload（`GfriendsImagePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `url` | string | 是 | |

### JalbumImagePayload（`JalbumImagePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `url` | string | 是 | |

使用 Jalbum 索引支持的受信任 Raw 原图或可归一化的 CDN 地址，服务端校验地址和图片后写入指定 Emby Person 的 `Primary`。需要有效的 Emby 配置；无效地址、下载或上传失败时保留原头像。成功响应的 `data.updated` 表示已完成写入，具体入口见 [演员管理](演员管理#从演员写真更换头像)。

### JsonPayload（`JsonPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `key` | string | 是 | |
| `payload` | object[] \| object | 是 | |

### MagnetBatchQuery（`MagnetBatchQuery`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `tids` | integer[] | 是 | |
| `include_resource_groups` | boolean | 否 | `false`，开启时扩展为同组有效链接。 |

### NfoDirectorCleanupStartPayload（`NfoDirectorCleanupStartPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `mode` | string | 否 | `emby_api` |
| `directory` | string | 否 | |

### One15NetworkTestPayload（`One15NetworkTestPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `remote_url` | string | 是 | |
| `api_key` | string | 是 | |
| `cid` | string \| null | 否 | `0` |

### OpenListTestPayload（`OpenListTestPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `url` | string | 是 | |
| `token` | string | 否 | `""` |
| `username` | string | 否 | `""` |
| `password` | string | 否 | `""` |
| `path` | string | 否 | `/` |

Token 非空时优先使用，否则需要用户名和密码。`path` 是读取可用离线工具时使用的 OpenList 挂载路径；测试会校验认证与添加离线任务权限。

### Aria2TestPayload（`Aria2TestPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `url` | string | 是 | |
| `secret` | string | 否 | `""` |
| `username` | string | 否 | `""` |
| `password` | string | 否 | `""` |

`url` 为 HTTP(S) JSON-RPC 地址；`secret` 对应 RPC Secret，用户名和密码用于可选 HTTP 认证。Aria2 不接受 ED2K 下载链接。

### RawManualDownloadPayload（`RawManualDownloadPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `magnet` | string | 是 | |
| `downloader` | string | 否 | `115` |
| `save_path` | string | 是 | |
| `tid` | integer \| null | 否 | `null` |
| `movie_id` | string \| null | 否 | `null` |
| `number` | string \| null | 否 | `null` |
| `title` | string \| null | 否 | `null` |
| `resource_name` | string \| null | 否 | `null` |
| `source_name` | string \| null | 否 | `null` |
| `size_mb` | number \| null | 否 | `null` |
| `preview_images` | string[] \| string \| null | 否 | `null` |
| `detail_url` | string \| null | 否 | `null` |
| `actors` | (string \| object)[] \| null | 否 | `null` |
| `publish_date` | string \| null | 否 | `null` |
| `website` | string \| null | 否 | |
| `section` | string \| null | 否 | |
| `resource_origins` | object[] \| null | 否 | |

`magnet` 字段也接受 ED2K 链接；影片/资源详情用于丰富手动下载记录。`actors` 可用于解析保存路径中的 `{actor}` / `{actors}`；对象姓名按 `name_zht`、`name`、`other_name` 顺序选取，开启仅显示女演员时只采用 `gender=0` 的对象。目录含演员字段但没有可用演员且提供 `movie_id` 时，会尝试使用已保存的 JavDB 会话补充影片演员；没有演员则跳过独立的演员目录层级，不改用其他下载器或根目录。详见 [动态保存目录](设置-下载工具#动态保存目录)。

`publish_date` 用于日期目录，可传可解析日期；存在有效 `tid` 时优先使用资源已保存的日期和站点/版块/分类。在线影片缺少日期而目录需要时可查询 JavDB 发行日期，仍缺失才回退当前日期；LTX 空分类使用其版块名。排除资源不会作为有效目录元数据来源。

### RuleForm（`RuleForm`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `id` | integer \| null | 否 | |
| `section` | string | 是 | |
| `category` | string | 是 | |
| `website` | string | 否 | `ALL` |
| `regex` | string \| null | 否 | |
| `downloader` | string | 是 | |
| `save_path` | string | 是 | |

### TaskForm（`TaskForm`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `id` | integer \| null | 否 | |
| `task_name` | string | 是 | |
| `task_func` | string | 是 | |
| `task_args` | string \| null | 否 | |
| `task_cron` | string | 是 | |
| `thread_count` | integer | 否 | `5` |
| `enable` | boolean | 否 | `false` |

`task_args` 是 JSON 对象的字符串。色花堂与 X1080X 的增量、按页采集函数（`sync_sht_by_tid`、`sync_sht_by_max_page`、`sync_x1080_by_tid`、`sync_x1080_by_max_page`）支持 `send_notification` 布尔字段，例如 `"{\"send_notification\":false}"`；省略时默认为 `true`，设置 `false` 后关闭该任务的采集结果汇总通知，任务记录仍正常生成。

X1080X 增量/按页任务支持 `page_mode: "archiver" | "normal"`，省略为 `archiver`；失败重试 `retry_failed_tid_list` 在网站为 X1080X 时也支持该字段。`vip` 默认 `false`。非 VIP 的 `normal` 使用六小时访问窗口，保存时要求 Cron 最大重复间隔（包括跨日）不超过五小时；`vip=true` 时按实际账号权限采集，不采用六小时窗口及五小时间隔上限。普通最小间隔限制仍适用，非 VIP 普通网页后台使用 UTC。导出的普通网页失败重试 JSON 保留该方式和原版块分组，过期资源只计跳过。升级到 Go 新版前请查看[站点移除说明](任务计划#x1080x-移除说明)。

### 订阅调度配置（`SubscriptionConfig`）

通过 `POST /api/v1/config/` 使用 `key: "SubscriptionConfig"` 保存到 JSON 配置，需 JWT；在现有配置中维护以下字段，不要用仅含两个字段的对象覆盖其余订阅设置：

| 字段 | 类型 | 默认值与作用 |
| --- | --- | --- |
| `schedule_mode` | `daily \| cron` | `daily`；普通每日时间/间隔或 Cron 高级模式 |
| `cron_expressions` | string[] | `[]`；Cron 模式至少一条有效五段表达式，去重后按服务器调度时区执行 |

Cron 模式忽略 `daily_check_times` 和 `interval_minutes`，排行榜、TOP 250 与新种共用表达式，想看同步仍使用 `sync_times`；定期检查总开关仍有效。星期数字为 APScheduler 的 `0=周一` 到 `6=周日`，推荐 `mon`–`sun`。保存后重载后台计划，普通模式与 Cron 切换保留各自设置，见 [检查计划](设置-规则#检查计划)。

### TaskLogFilter（`TaskLogFilter`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `page` | integer | 是 | |
| `page_size` | integer | 是 | |
| `task_func` | string \| null | 否 | |

### TestNotificationPayload（`TestNotificationPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `key` | string | 是 | |
| `template_key` | string | 是 | |
| `payload` | object | 是 | |
| `sample_number` | string \| null | 否 | null |

### TmdbImagePayload（`TmdbImagePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file_path` | string | 是 | |

### JavDB 请求体模型

以下模型用于 [JavDB 在线资源与订阅](#javdb-在线资源与订阅107-条) 接口。没有特别说明时，JSON 使用 `application/json`；字段名和枚举值与当前后端保持一致。

#### JavdbLoginPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string，1–120 字符 | 是 | |
| `password` | string，1–512 字符 | 是 | |
| `captcha_key` | string，最多 512 字符 | 登录时必填 | `""` |
| `captcha` | string，最多 32 字符 | 登录时必填 | `""` |

1. Avdb 首次启动会自动注册 JavDB App 设备。此前使用网页登录的用户需重新登录一次。
2. 发送无请求体的 `POST /api/v1/javdb/account/login/captcha`。将 `data.image` 作为 `data:` URL 显示，保留原始 `data.captcha_key`，有效秒数为 `data.expires_in`。
3. 在同一实例上用 `POST /api/v1/javdb/account/login` 提交四个字段。验证码两项在模型中默认空字符串，实际登录会拒绝空值。若过期或更换服务地址，请重新取码。
4. 登录后用 `GET /api/v1/javdb/account` 查看 `data.logged_in`。切换账号验证失败时会保留原账号。登录错误也可能以 HTTP 200 和非零 `code` 返回，请先读取 `message`。

#### JavdbAuthorizationLoginPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `authorization` | string，1–4096 字符 | 是 | |

`authorization` 可填写 Bearer Token、完整的单行 `Authorization` 请求头或原始 Token。服务端先验证现有凭据，再加密保存；凭据无效时不会替换已保存的登录信息。

#### JavdbMovieReviewPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `status` | `want_watch \| watched` | 是 | |
| `score` | integer，0–10 | 否 | `0` |
| `content` | string，最长 5000 字符 | 否 | `""` |

#### JavdbListMovieActionPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `movie_id` | string | 是 | |
| `action` | `add \| remove` | 是 | |

#### JavdbListCollectionPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `action` | `collect \| uncollect` | 是 | |

#### JavDB 收藏请求体

`JavdbActorCollectionPayload`、`JavdbCodeCollectionPayload`、`JavdbMakerCollectionPayload` 和 `JavdbSeriesCollectionPayload` 的结构相同：

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `action` | `collect \| uncollect` | 是 | |

#### JavdbSubscriptionRuleForm（公共订阅字段）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `mode` | `strict \| priority \| wash \| pre_download` | 否 | `strict` |
| `quality` | `any \| hd \| uhd` | 否 | `hd` |
| `require_cnsub` | boolean | 否 | `true` |
| `uncensored_mode` | `force \| allow \| forbid \| ltx_only \| null` | 否 | `null`（服务端按“禁止破解”处理） |
| `require_uncensored` | boolean | 否 | `false`（兼容旧客户端） |
| `auto_complete_if_in_library` | boolean | 否 | `false`，开启后在配置的自动完成媒体库中检查入库状态。 |
| `prefer_ltx` | boolean | 否 | `false`，合格候选中的 LTX 破解优先；`ltx_only` 时归一为 `false` |
| `sites` | string[] | 否 | `["javdb","sehuatang","x1080x","ltx","ltxjav"]`；明确空数组表示不选任何站点 |
| `link_type` | `all \| magnet \| ed2k` | 否 | `all` |
| `min_size_mb` | number，≥0 | 否 | `0` |
| `max_size_mb` | number，≥0 | 否 | `0` |
| `max_files` | integer，≥0 | 否 | `0` |
| `discovery_start_date` | date \| null | 否 | `null` |
| `resource_start_date` | date \| null | 否 | `null` |
| `start_date` | date \| null | 否 | 兼容旧客户端；新请求使用上面两个字段 |
| `expire_days` | integer，≥0 | 否 | `0` |

`0` 表示对应条件不限制。`uncensored_mode` 分别表示强制破解、允许破解、禁止破解和只限 LTX；旧客户端只发送 `require_uncensored` 时仍会兼容转换。`JavdbSubscriptionForm`、`JavdbSubscriptionDefaultRuleForm`、`JavdbActorSubscriptionForm`、`JavdbSeriesSubscriptionForm` 和 `JavdbCollectionSubscriptionForm` 都继承这组公共字段。

`prefer_ltx` 独立于四种下载模式及破解匹配字段，先遵守当前模式筛选，再把本地 LTX破解版块或明确 LTX/JASNA 名称标记的候选提到普通资源前，可跨越来源顺序；不绕过关闭来源、黑名单、链接类型或下载历史。LTX 被识别为破解证据，严格/洗版的 `uncensored_mode=forbid` 仍会排除。字段随默认规则、父子同步、完成快照和分享保留，未配置默认为关闭。`uncensored_mode=ltx_only` 在所有模式（包括预下载）都要求 LTX 版块或名称明确带 LTX/JASNA 标记，没有时等待，不回退普通资源；同时关闭并隐藏冗余 `prefer_ltx`。站点与来源开关仍先行过滤。完整行为见[订阅规则](订阅规则#ltx-破解优先)。

#### JavdbSubscriptionForm

除公共订阅字段外还有：

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `movie_id` | string | 是 | |
| `number` | string | 是 | |
| `title` | string | 否 | `""` |
| `cover_url` | string | 否 | `""` |
| `release_date` | date 或 null | 否 | `null`，影片发行日。 |
| `downloader` | string | 否 | `""`，为空时继承全局订阅下载器 |
| `save_path` | string | 否 | `""`，为空时继承全局订阅保存目录 |
| `active` | boolean | 否 | `true` |

#### JavdbSubscriptionDefaultRuleForm

包含 [公共订阅字段](#javdbsubscriptionruleform公共订阅字段)、默认下载目标和 `sync_existing`，用于保存影片、演员、系列和聚合订阅的默认规则。没有单条自定义目标的订阅继承默认下载器和目录。

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `downloader` | string | 否 | `""` |
| `save_path` | string | 否 | `""` |
| `save_path_label` | string | 否 | `""` |
| `sync_existing` | boolean | 否 | `false`；为 `true` 时同步未完成的现有订阅 |
| `auto_complete_library_ids` | string[]，最多 200 项 | 否 | `[]`；空数组不触发已入库自动完成 |

`auto_complete_library_ids` 单独控制“已入库自动完成”的媒体库范围，应填写 Emby 配置已选择的媒体库 ID；旧版已保存配置缺少此字段时，首次读取沿用 Emby 已选择媒体库，明确保存 `[]` 则不自动完成。不改变资源库展示范围，也不会重新打开已完成订阅。

#### JavdbSubscriptionResourcePriorityForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `sources` | `resource_library \| online \| comment` 数组，恰好 3 项且不可重复 | 是 | 默认 `resource_library, online, comment` |
| `enabled_sources` | object \| null；键为上述来源，值必须为 JSON boolean | 否 | `null`，保存时保留已有开关 |

数组顺序即默认优先顺序，必须且只能包含三种来源各一次。`resource_library` 表示 AVdb 本地资源库磁力或 ED2K，`online` 表示 JavDB 影片页磁力，`comment` 表示 JavDB 评论区磁力或 ED2K 资源。`prefer_ltx=true` 的合格 LTX 候选可优先于普通资源，但不恢复已关闭来源。

读取时返回 `sources` 和包含三种来源的 `enabled_sources`，首次配置默认全部 `true`。更新可只提供某个来源的开关，例如 `{"sources":["resource_library","online","comment"],"enabled_sources":{"comment":false}}`；其他来源保留已有值。只保存 `sources` 不会重置开关，关闭的来源不再参与订阅资源读取和匹配。

#### JavdbRankingSubscriptionForm

继承下方自动发现配置的 `download_targets`；TOP 250 和新种配置同样支持。

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `enabled` | boolean | 否 | `false` |
| `periods` | `daily[] \| weekly[] \| monthly[]`，最多 3 项 | 否 | `["daily"]` |
| `content_types` | `string[]`，值为 `0`、`1`、`2` 或 `3`，最多 4 项 | 否 | `["0","1","2","3"]` |
| `max_rank` | integer，1–50 | 否 | `50` |
| `download_targets` | JavdbCategoryDownloadTarget[]，最多 4 项 | 否 | `[]` |

#### JavdbTop250SubscriptionForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `enabled` | boolean | 否 | `false` |
| `filter` | string | 否 | `all` |
| `ignore_watched` | boolean | 否 | `false` |
| `max_rank` | integer，1–250 | 否 | `250` |
| `download_targets` | JavdbCategoryDownloadTarget[]，最多 4 项 | 否 | `[]` |

#### JavdbActorSubscriptionForm

除公共订阅字段外还有：

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `actor_id` | string | 是 | |
| `actor_name` | string | 否 | `""` |
| `avatar_url` | string | 否 | `""` |
| `include_category_ids` | string[]，最多 5 项 | 否 | `[]` |
| `include_category_names` | string[]，最多 5 项 | 否 | `[]` |
| `exclude_category_ids` | string[]，最多 5 项 | 否 | `[]` |
| `exclude_category_names` | string[]，最多 5 项 | 否 | `[]` |
| `downloader` | string | 否 | `""`，为空时继承全局订阅下载器 |
| `save_path` | string | 否 | `""`，为空时继承全局订阅保存目录 |
| `active` | boolean | 否 | `true` |

#### JavdbSeriesSubscriptionForm

除公共订阅字段外还有：

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `series_id` | string | 是 | |
| `series_type` | string | 是 | |
| `series_name` | string | 否 | `""` |
| `downloader` | string | 否 | `""`，为空时继承全局订阅下载器 |
| `save_path` | string | 否 | `""`，为空时继承全局订阅保存目录 |
| `active` | boolean | 否 | `true` |

#### JavdbCollectionSubscriptionForm

用于片商、清单、番号和导演四类聚合订阅；除下列字段外，继承 [公共订阅字段](#javdbsubscriptionruleform公共订阅字段)。

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `kind` | `maker \| list \| code \| director` | 是 | |
| `entity_id` | string | 是 | |
| `entity_name` | string | 否 | `""` |
| `avatar_url` | string | 否 | `""` |
| `downloader` | string | 否 | `""`，为空时继承全局订阅下载器 |
| `save_path` | string | 否 | `""`，为空时继承全局订阅保存目录 |
| `active` | boolean | 否 | `true` |

#### JavdbSubscriptionBlacklistForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `type` | `number \| category \| filename` | 否 | `number` |
| `numbers` | string，最长 32000 字符 | 是 | |
| `reason` | string | 否 | `""` |

`type=number` 时，`numbers` 可以包含一个或多个待加入黑名单的番号；`type=category` 时，该字段承载类别匹配规则；`type=filename` 时，每行一条资源名称规则，保留内部空格、逗号等字符，每条最多 2000 字符。文件名不含 `*` 时按忽略大小写的完整名称精确匹配，`*` 匹配任意长度内容，`?` 按字面匹配，规则不能只填写 `*`。命中只排除对应订阅候选，不暂停整部影片；具体范围见 [订阅规则](订阅规则#文件名规则)。

#### JavdbSubscriptionBlacklistTestForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `type` | `number \| category \| filename` | 否 | `number` |
| `numbers` | string，最长 32000 字符 | 是 | |
| `category_keywords` | string，最长 32000 字符 | 否 | `""` |

`type=filename` 时，`numbers` 每行填写一个待测试资源名称，一次最多 100 项，使用已保存的文件名规则，返回 `matched` 和 `matched_patterns`；不保存测试内容，也不请求 JavDB 详情。`category_keywords` 只用于类别规则测试。

#### JavdbSubscriptionShareOptions

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `include_video` | boolean | 否 | `true` |
| `include_actor` | boolean | 否 | `true` |
| `include_series_sub_types` | string[]，最多 7 项 | 否 | `["0","1","2","3"]` |
| `include_collection_kinds` | `maker \| list \| code \| director` 数组，最多 4 项 | 否 | `["maker","list","code","director"]` |
| `include_blacklist_types` | `number \| category \| filename` 数组，最多 3 项 | 否 | `["number","category","filename"]` |
| `include_ranking` | boolean | 否 | `true` |
| `include_top250` | boolean | 否 | `true` |
| `include_new_magnets` | boolean | 否 | `true` |
| `include_want_watch` | boolean | 否 | `true` |

系列子类型 `0/1/2/3` 分别对应系列、片商、发行商、导演；与聚合订阅 `include_collection_kinds` 分开选择。数组传 `[]` 可排除对应范围，自动订阅字段设 `false` 可排除对应配置。导出包含已暂停订阅及规则，不包含成功归档、登录凭据或下载器连接配置。

#### JavdbSubscriptionShareTextForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `share_text` | string，最长 8 MiB | 是 | |

`JavdbSubscriptionShareImportForm` 同时包含 `JavdbSubscriptionShareTextForm` 和 `JavdbSubscriptionShareOptions` 的字段；分析接口只需要 `share_text`，导入接口还可以选择导入范围。

分析返回各类数量和 `new`、`exists_local`、`invalid`、`duplicates` 统计；导入跳过本地已有订阅、黑名单规则及自动订阅配置。想看自动订阅仅导入来源开关与同步时间，保留接收端其余调度设置；新导入自动订阅配置后，定时器会重新加载，并仍遵守接收端定期检查总开关与依赖登录的操作限制。

#### JavdbSubscriptionBatchActionForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `kind` | `movie \| actor` | 否 | `movie` |
| `action` | `delete \| complete \| enable \| pause` | 是 | |
| `ids` | integer[]，至少 1 项，无 100 项上限 | 是 | |

`kind=movie` 支持删除、标记完成、启用和暂停；`kind=actor` 支持删除、启用和暂停。删除演员订阅会级联删除其明确拥有的影片子订阅，删除影片订阅会按订阅规则加入例外黑名单。

#### JavdbCompletedSubscriptionBatchDeleteForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `ids` | integer[]，至少 1 项，无 100 项上限 | 是 | |

删除的是已完成归档，而不是活动订阅；响应中的 `requested`、`deleted` 和 `missing_ids` 分别表示请求数量、实际删除数量及已不存在的 ID。后续父订阅检查可能重新创建影片订阅。

上述两种批量 ID 都会去重；服务端分块加载，支持超过 100 项，列表分页的 `page_size` 上限仍保持 100。

#### 聚合订阅手动完成

三个 `POST .../{subscription_id}/complete` 接口无请求体，响应 `data.completed_movies` 表示归档的明确归属影片数，可能为 `0`；同时移除父订阅并停止发现新影片。暂停的归属影片也会归档，手动创建或其他父订阅拥有的影片不处理。父订阅不存在或正在检查时返回业务错误；不会提交新下载、删除媒体文件或自动应用编辑窗口中的未保存修改。见 [订阅规则](订阅规则#八父订阅暂停与删除)。

#### JavdbDirectorCollectionPayload

结构与其他 JavDB 收藏请求体相同：`action` 必填，取值为 `collect` 或 `uncollect`。

#### JavdbNewMagnetsSubscriptionForm

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `enabled` | boolean | 否 | `false` |
| `content_types` | (`0` \| `1` \| `2` \| `3`)[]，1–4 项 | 否 | `["0","1","2","3"]`，分别为有码、无码、欧美、FC2 |
| `download_targets` | JavdbCategoryDownloadTarget[]，最多 4 项 | 否 | `[]` |

保存后重载新种定时计划；新种发现仍需有效 JavDB 会话，已有影片订阅检查遵循本地匹配回退规则。只接收上游带新种标记的影片，使用默认资源规则，跳过已有订阅与归档；普通模式使用每日时间或 `03:00`，Cron 模式共用表达式。分享选项 `include_new_magnets` 默认为 `true`，用于导出新种自动订阅配置。

### 自动发现类订阅分类下载目标

`JavdbRankingSubscriptionForm`、`JavdbTop250SubscriptionForm` 和 `JavdbNewMagnetsSubscriptionForm` 共同继承 `JavdbAutomaticSubscriptionForm.download_targets`。每项 `JavdbCategoryDownloadTarget` 如下：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `content_type` | `0 \| 1 \| 2 \| 3` | 是 | 有码、无码、欧美、FC2；同一配置不能重复 |
| `downloader` | string，1–120 字符 | 是 | 接收实例已配置的下载工具 |
| `save_path` | string，1–2048 字符 | 是 | 有效已配置目录或允许的子目录 |

目标类型必须在当前发现配置所选的内容类型内；TOP 250 单一 `filter` 只允许对应类型。空数组或没有覆盖的类型继承默认目标；服务端未配置覆盖时可能省略响应中的 `download_targets`，与旧配置兼容。

分类按影片 `video_type`，缺失时回退当前列表类型，仍未知则继承默认，不按番号或破解属性猜测。目标只写入此后新发现的影片，不更新已有影片订阅；保存时校验工具和路径，工具后续失效时跳过失败影片并继续其他发现。分享保留分类目标但不包含工具连接凭据，接收端不能校验目标时该自动配置计为无效。操作步骤见[分类下载目录](设置-规则#分类下载目录)。

### TG 监控请求体

本组为 `application/json`，省略可选字段时按模型默认值处理；更新会话规则应提交希望保留的完整规则，不是仅改一个字段的补丁。

| 模型 | 字段与约束 |
| --- | --- |
| `AccountSettings` | `api_id` 必填，1–2147483647；`api_hash` 默认空、最多 128 字符，首次保存需要有效 32 位十六进制 Hash；`phone` 可选，手机号登录时提供，5–64 字符，`+` 国际区号；`notify`、`bot_max_auto_retries` 可选，省略时保留已保存偏好；重试次数 0–20，默认 2 |
| `MonitorPreferences` | `notify` 必填 boolean；`bot_max_auto_retries` 必填整数，0–20 |
| `LoginRequest` | `request_id` 必填，1–128 字符，用于扫码状态或取消登录 |
| `ResourceSource` | `site` 取 `none`、`ltx` 或 `ltxjav`。启用来源须传 `confirmed=true`。选择 `ltxjav` 会同时启用此会话的 LTXJAV 解析 |
| `LogoutOptions` | `keep_resolutions=true`、`keep_forwards=true`、`keep_records=true`；均为严格 JSON boolean，分别保留取链、发布、处理记录及对应去重信息 |
| `MonitorSwitch` | `enabled` 必填 boolean |
| `LoginCode` | `request_id` 必填，1–128 字符，来自验证码或扫码请求；`code` 默认空、最多 32 字符；`password` 默认空、最多 256 字符；两步验证时按响应继续提交同一 request_id |
| `RepublishForwards` / `ResolutionRetry` | `request_id` 必填 UUID；单条取链重试允许省略整个请求体，批量重试和重新发布应保留同一逻辑请求 UUID，避免重复排队 |
| `ResolutionBatchRetry` | 继承 `ResolutionRetry`，`status=issues`，可选 `issues`、`failed`、`uncertain`、`timeout` |
| `LtxExportConfirmation` | `confirmed=false`；导出前必须显式确认来源 |
| `LtxAutoExport` | 继承 `LtxExportConfirmation`，`enabled` 必填 boolean；用于来源确认和自动导出开关 |
| `LtxResourceReview` | `message_id` 必填正整数；`fingerprint` 必填 1–128 字符；`action` 必填 `export` 或 `delete`；`number` 默认空、最多 128 字符，`title` 默认空、最多 255 字符；导出需要有效完整番号和可用标题，频道标题缺失时由此字段补充，不要求 JavDB 精确匹配；图片按当前补全规则兜底 |

#### ChannelRule

| 字段 | 类型 | 默认值与说明 |
| --- | --- | --- |
| `channel_id` | integer，必填且非 0 | 当前账号可访问的来源会话 |
| `enabled` | boolean | `true` |
| `magnet_downloader` / `ed2k_downloader` | string，各最多 120 字符 | `""`；使用状态接口返回的下载器 ID，空为不提交该协议下载 |
| `magnet_path` / `ed2k_path` | string，各最多 2048 字符 | `""`；未指定时沿用下载器已配置首个目录或默认目录 |
| `include_keywords` / `exclude_keywords` | string，各最多 4000 字符 | `""`；逗号/换行分词，包含任一、排除优先 |
| `format_filename` | boolean | `false`；只格式化资源显示名 |
| `filename_suffix` | string，最多 64 字符 | `""`；仅文字、数字、下划线、连字符，必要时自动补 `_` |
| `resolution_delay_mode` | `none` / `fixed` / `random` | `none` |
| `resolution_delay_seconds` | integer，1–86400 | `30`，固定延迟秒数 |
| `resolution_delay_min_seconds` / `resolution_delay_max_seconds` | integer，各 1–86400 | `30` / `60`；随机下限不得大于上限 |
| `ltxjav_support` | boolean 或 null | 新会话默认关闭。更新时省略或传 `null` 保留原值。切换解析格式后如果与已选资源站点不符，需重新确认资源站点并开启自动导出。 |
| `resolve_telegraph` | boolean | `true` |
| `resolve_bots` | boolean | `false` |
| `bot_usernames` | string，最多 2000 字符 | `""`；机器人用户名，去除 `@`、去重并转小写，必须为有效 bot 用户名；`resolve_bots=true` 时必须显式填写非空用户名 |
| `forward_to` | integer 或 null | `null`；非 0，不能是自身或形成转发循环，频道需要发送权限 |
| `start_date` | date 或 null | `null`；按指定时区的当天零点建立起点，空时新增或重新启用单个规则从最新消息开始 |
| `start_timezone` | string，最多 64 字符 | `UTC`，需有效 IANA 时区 |

取链 GET 筛选 `status` 为 `all`、`issues`、`failed`、`uncertain`、`timeout`、`active`、`resolved`、`skipped`。三个记录 DELETE 接口清空全部分页的可见历史，返回 `data.cleared`，不删除目标消息、下载任务或已导出资源；取链/处理去重保留，发布记录清空后重新收集可能再次发送旧资源，执行前核对目标会话。`uncertain` 下载不能调用明确失败重试接口，应先核实下载器。

### LTX 资源包与排除

LTX 和 LTXJAV 分别提供全量包和最近 30 天包。常规自动更新可选 `sehuatang`、`x1080x`、`ltxjav`。LTX 保留独立的自动更新周期。

`GET /api/v1/database/articles/export` 的 `scope`、资源库在线更新与清理的站点参数支持 `ltx`、`ltxjav`，最近 30 天更新范围包括对应站点。`DELETE /api/v1/articles/{tid}/curated` 接受 LTX 和 LTXJAV 资源，原 `/{tid}/ltx` 为兼容入口，成功返回 `data.tid` 与 `data.rejected=true`；它不删除媒体文件。全量/最近 30 天包携带排除标记，导入旧包不能解除本地已保存的排除状态。

手动导出 LTXJAV 使用 `GET /api/v1/database/articles/export?scope=ltxjav`。导入使用 `POST /api/v1/articles/import/excel?scope=ltxjav`，文件放在 `file` 表单字段。此范围会检查包内网站和版块是否都是 LTXJAV。清理该站点使用 `DELETE /api/v1/database/articles/website/ltxjav`。[LTXJAV 会话](TG监控#ltxjav-会话)

### 下载记录重提与资源发布范围

`POST /api/v1/download-log/{log_id}/retry` 无请求体、需要 JWT。只接受 `failed` 记录；按保存的原始链接、下载器及目录重提并更新原记录。成功返回 `submitted`，明确拒绝为 `failed`，连接异常为 `uncertain`，响应含 `id/status/status_label`；`uncertain` 不可直接重试。历史链接无法可靠恢复或缺少目标时返回业务错误。

发布的 `scope` 可选 `all/library/enabled/ltx/sehuatang/x1080x/ltxjav`，默认 `library` 保留兼容调用；当前网页总按钮显式传 `enabled`，只为已保存参与全量发布的站点导出或发布全量包。其他范围默认发布最近 30 天包：`all` 为四站点，`library` 为除 LTX 外的站点，单站点为对应范围。导出只写本地发布包，发布会重新导出并上传 GitHub Release；已有其他包保留。

`GET .../release/schedule` 用重复查询参数传多个时间，如 `?times=04:00&times=16:00`，返回服务器时间、调度时区和每项 `next_run_at`；只计算时间，不保存计划。`GET .../release/schedule/{website}` 仅允许 `ltx/ltxjav`，读取已保存周期的倒计时。实际保存配置见 [数据库](设置-数据库#资源库发布)。

### 自定义演员映射

`GET/PUT/DELETE /api/v1/actors/custom-mappings` 仅接受 `X-API-Key`；网页清理入口 `DELETE /api/v1/database/actor/custom-mappings` 需要 JWT。读取返回 `total_count/records`，清理返回 `deleted_count/total_count`，只处理自定义导入表。

PUT 请求模型 `ImportPayload`：`version` 默认为 `1` 且只能为 `1`；`records` 必填，最多 10000 项。每项 `MappingRecord` 的 `original_name`、`custom_name` 必填，1–200 字符；`aliases` 默认空数组，最多 256 项，每项 1–200 字符；禁止额外字段、空白名称、逗号及控制字符。

按原名合并更新，未提交记录保留；同一自定义名对应多个原演员时 HTTP `409` 并整批回滚，非法名称 HTTP `422`。成功返回 `received_count/created_count/updated_count/unchanged_count/total_count`。导入不直接改 Emby 人物或媒体文件。

~~~json
{"version":1,"records":[{"original_name":"原演员名","custom_name":"自定义显示名","aliases":["原别名"]}]}
~~~

### X1080X 登录请求体

| 模型 | 字段与约束 |
| --- | --- |
| `X1080XLoginStart` | `domain` 可选、最多 2000 字符；使用任务保存的域名 |
| `X1080XLoginSubmit` | `values` 必填，字符串值对象，按登录状态返回的 `fields` 提交；`auto_login=false`，开启后登录成功才加密保存用户名密码 |
| `X1080XCookieImport` | `domain` 可选；`cookie` 必填、最多 1000000 字符，仅适用旧版站点 |

登录会话用 `session_id` 继续读取、提交或取消。新版站点依赖 TRAWL 原浏览器验证，重启后需重新验证或按自动登录设置恢复；关闭自动登录删除保存的账号密码。接口均需 JWT，不会把密码作为状态字段返回。

### 文件上传

| 接口 | 表单字段 | 限制 |
| --- | --- | --- |
| `POST /api/v1/articles/import/excel` | `file` | 文件名必须以 `.xlsx`、`.csv`、`.xls` 或 `.zip` 结尾。 |
| `POST /api/v1/database/actor/import` | `file` | 完整演员映射 XML 或演员页面 ID JSON。 |
| `POST /api/v1/r18/dump/import-manual` | `file` | R18 全量数据库，扩展名为 `.sql.gz` 或 `.gz`。 |
| `POST /api/v1/database/settings/import` | `file` | 仅支持 JSON 或 ZIP 设置备份。 |
| `POST /api/v1/users/avatar` | `avatar` | 当前登录用户头像。 |
| `POST /api/v1/actors/{actor_id}/image` | `file` 或原始图片请求体 | JPG、PNG、WEBP、GIF、AVIF 等可识别图片，最大 20 MB。 |

## 重点接口用法

### 演员名称搜索头像

~~~http
GET /api/v1/actors/gfriends/images?name=演员名称
X-API-Key: YOUR_AVDB_API_TOKEN
~~~

返回 `data.items` 中的 `proxy_url` 是 AVDB 图片代理地址。它不需要 Emby Person ID，也不会把图片写入 Emby；如果需要把候选头像写入 Emby，才调用演员目录中的 `POST /api/v1/actors/{actor_id}/image/gfriends`。

### Emby STRM 原片大小接口

`POST /Plugins/AvdbMagicTools/Items/StrmOriginalSizes` 属于 **Emby 插件**，不在本页 AVDB `/api/` 数量内。使用 Emby 管理员 API 密钥，一次最多提交 500 个 `ItemIds`，按条目返回 `ok`、`unknown`、`not_strm` 或 `not_found`，有效项含独立版本的原片字节数和可用 NFO 番号。AVDB 当前按完整番号判断入库，普通影片与 STRM 使用同一规则。调用原片大小接口的条件及返回值见[Emby 插件](Emby插件#strm-原片大小接口)。

### 演员映射表同步

~~~http
GET /api/v1/database/actor/mapping?page=1&page_size=1000&keyword=Abigail
X-API-Key: YOUR_AVDB_API_TOKEN
~~~

该接口只返回 Avdb 本地映射表，不返回 Emby 实时演员；`keyword` 是名称、别名或 TMDB ID 的完整字段匹配，不是包含式模糊搜索。完整示例和字段说明见 [访问令牌](访问令牌)。

### 在线演员映射简介回退

~~~http
GET /api/v1/javdb/actors/{actor_id}/mapping-biography?names=演员名称,别名&tmdb_id=12345
X-API-Key: YOUR_AVDB_API_TOKEN
~~~

该接口只读取 Avdb 本地演员映射表中的可用简介，供 JavDB 演员详情在上游缺少出生地或其他资料时补充展示。`actor_id` 是 JavDB 演员详情 ID，不是 Avdb 映射表的整数 `id`；`names` 是逗号分隔的已知演员名称，`tmdb_id` 可选。接口不会修改 Emby 或映射表。

### 无头像演员一键补全

~~~http
POST /api/v1/actors/missing-avatar/complete
Authorization: Bearer YOUR_AVDB_JWT
Content-Type: application/json

{
  "fetch_avatar": true,
  "update_tmdb_id": true,
  "fetch_bio": true,
  "avatar_sources": ["tmdb", "gfriends"]
}
~~~

接口需要已启用 Emby 演员信息补齐和有效 TMDB API Key。成功后返回后台任务快照；任务会处理启动时取得的全部无头像演员，不会因为网页当前页变化而改变目标范围。

### 按番号查本地资源

~~~bash
curl -fsSG "$AVDB_BASE_URL/api/v1/articles/torrents" \
  -H "X-API-Key: $AVDB_API_TOKEN" \
  --data-urlencode 'num=ABP-001'
~~~

`num` 按番号检索。要在番号和标题中做包含匹配，改传 `keyword`。两者都省略时返回 422，同时传入时优先使用 `num`。该接口不分页，建议使用明确的查询词。

成功时 `data` 为数组，无匹配时为空数组。每项的 `id` 对应资源接口中的 `tid`，`number` 为番号，`website`、`section` 为来源和版块，`size_bytes` 为文件大小，`download_url` 为原始下载链接，`preview_image` 为预览图。此查询不会提交下载。

### 资源搜索

需要按站点、下载状态或入库情况筛选时，使用登录 JWT 发送 JSON。下面的请求每页返回 20 条，按 `data.hasMore` 判断是否继续翻页。

~~~bash
curl -X POST "$AVDB_BASE_URL/api/v1/articles/search" \
  -H "Authorization: Bearer $AVDB_JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "page": 1,
    "page_size": 20,
    "keyword": "ABP-001",
    "website": "",
    "section": "",
    "category": "",
    "in_stock": null,
    "emby_in_library": null,
    "emby_library_id": null,
    "search_mode": "number",
    "include_r18_high_res_cover": false,
    "date_range": null,
    "number": ""
  }'
~~~

### JavDB 搜索与订阅

~~~bash
curl -G "$AVDB_BASE_URL/api/v1/javdb/search" \
  -H "X-API-Key: $AVDB_API_TOKEN" \
  --data-urlencode "q=ABP-001" \
  --data-urlencode "type=movie" \
  --data-urlencode "movie_type=all" \
  --data-urlencode "page=1" \
  --data-urlencode "limit=24"
~~~

搜索、详情、磁链和预告片接口由 AVDB 服务端按 [设置：个人](设置-个人) 中保存的 JavDB API 地址请求；如果接口需要登录，服务端还会携带已保存的 JavDB 会话。外部程序只需要发送自己的 Avdb `X-API-Key` 或 JWT，不要发送 JavDB 密码、会话 Token 或 Emby API Key。

订阅分享建议先调用 `POST /api/v1/javdb/subscriptions/share/analyze`，确认返回的数量和重复项后，再调用 `POST /api/v1/javdb/subscriptions/share/import`。`POST /api/v1/javdb/movies/{movie_id}/comment-resources/sync` 用于启动评论区资源提取，之后通过同一影片的 `GET .../comment-resources` 读取提取结果。

### 手动提交磁链

以下是会向下载器提交任务的写入示例。请替换为自己的有效链接和已配置的 115 目录 CID。路径中的 `manul` 是实际拼写。

~~~bash
curl -X POST "$AVDB_BASE_URL/api/v1/articles/download/raw/manul" \
  -H "X-API-Key: $AVDB_API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "magnet": "magnet:?xt=urn:btih:...",
    "downloader": "115",
    "save_path": "YOUR_115_DIRECTORY_CID"
  }'
~~~

### JavDB 正片播放

1. 调用 `GET /api/v1/javdb/movies/{movie_id}/play`，可选的 `source_id` 为正整数。服务端需保存有效 JavDB 账号，能否播放取决于该账号的上游权限。
2. 取返回的播放 URL。以 `/api/v1/javdb/playback/` 开头的地址属于当前实例，按返回值原样使用。主清单地址有效期最长 15 分钟，子资源地址最长 8 小时。重启、切换账号或镜像地址及上游失效都可能使其提前过期。
3. 请求 Avdb 本机清单和分片都要带访问令牌或 JWT。相对路径按当前清单地址解析。分片支持单个字节范围，例如 `Range: bytes=0-65535`。仅向 Avdb 发送凭据，外部 CDN 地址不要附加任何 Avdb 请求头。
4. 地址过期返回 404 时重新获取播放地址。预告片通过 `preview.m3u8` 和 `preview/assets` 读取，使用各自返回的清单与子链接。

### Emby 播放

以 `/api/v1/articles/{tid}` 或 `/api/v1/articles/emby-items/{emby_item_id}` 为前缀，按来源选用其中之一。两组接口的凭据规则相同。

| 方式 | 操作与响应 |
| --- | --- |
| 读取详情 | `emby-items/{emby_item_id}/detail` 会校验访问令牌或 JWT。`emby-meta` 用于读取标题、演员与简介。 |
| 原始视频 | 带访问令牌或 JWT 请求 `GET …/emby-stream/link`，取得 `data.url` 和 `data.expires_at`。播放器可直接使用返回的 `sid` 链接。直接请求 `…/emby-stream` 也可带访问令牌或 JWT。兼容带 `tid`、`sig`、`exp` 的有效签名请求。 |
| 兼容播放 | 视频流可带 `mode=compatible`。HLS 播放先带访问令牌或 JWT 请求 `GET …/emby-hls/master.m3u8`，再按清单中的 `sid` 与 `asset` 获取子清单或分片。兼容播放可传 `play_session_id` 标识同一会话。 |
| 续播与错误 | 流与分片可带 `Range` 请求头，按实际返回的 200 或 206 读取。STRM 原始播放可能返回 307。播放会话闲置超过 30 分钟会失效，收到 401 时重新获取播放链接或主清单。 |

### 运行日志流

单次读取 `GET /api/v1/config/system-runtime-log` 需要 JWT。持续订阅 `GET /api/v1/config/system-runtime-log/stream` 时，访问令牌和 JWT 均可。两者都可用 `lines` 指定最近的日志行数，默认 1000。

SSE 的每个 `data:` 是 JSON 对象。`type=snapshot` 时用 `content` 替换显示内容，`lines` 表示实际行数，`truncated` 表示是否截断。`type=heartbeat` 只用于保活，`type=error` 时查看 `message`。反向代理应避免缓冲此连接，分享日志前请移除凭据。

### 回调鉴权

- Emby 将事件发送到 `POST /api/webhook/emby`。请求体为 JSON 事件对象。可通过 `X-Emby-Webhook-Secret` 或 `X-Webhook-Secret` 传递配置的密钥，也接受有效的 Avdb 访问令牌或登录 JWT。密钥与局域网例外设置见 [Emby 的 Webhook 安全设置](设置-Emby#webhook-安全设置)。
- 将 Telegram Update 作为 JSON 对象发送至 `POST /api/webhook/telegram`。启用 Webhook 模式并配置 `webhook_secret` 后，必须发送匹配的 `X-Telegram-Bot-Api-Secret-Token`，否则返回 401。关闭功能或使用轮询时，回调会被忽略。
- 其它 `/api/webhook/emby/...` 控制接口均标为 `API Key/JWT`，包括刷新、匹配、演员资料补齐和导演 NFO 清理。

## 安全与限制

- 访问令牌是完整的 Avdb API 凭证，没有按接口细分的权限范围；为每个外部程序创建独立令牌，泄露后立即删除并重新创建。
- 不要把 `X-API-Key` 放入前端公开 JavaScript、图片 URL、书签或第三方日志系统。
- `公开` 只表示当前 FastAPI 路由没有 Avdb 鉴权依赖，不表示适合直接暴露到互联网；图片缓存清理、文件流、Webhook 等接口应通过反向代理和网络策略限制。
- 演员接口中的 `actor_id` 在 Emby 实时演员接口中表示 Emby Person ID；演员映射表的 `id` 是 Avdb 本地映射记录 ID，不能跨实例混用。
- 资源、演员、Emby 媒体库和播放接口的可用性取决于当前配置、Emby 地址、媒体库、上游权限和网络连通性。
- 变更接口的成功响应只表示 Avdb 接受了操作；涉及 Emby 人物或媒体关系的自动化程序应重新读取目标数据确认实际结果。

## 升级后核对接口

升级后若接口变化，请检查实例的 `/openapi.json`、访问令牌页面的动态开放接口列表和本页。

[← 返回首页](Home) · [访问令牌](访问令牌) · [设置 → Emby](设置-Emby)
