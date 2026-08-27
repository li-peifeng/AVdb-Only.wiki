# API 接口

> 本页记录当前 Avdb 后端实际注册的外部 HTTP API，按当前代码盘点于 **2026-08-27**。本次共盘点 **183 条 `/api/` 路由**，包括鉴权接口、公开图片/播放接口、Webhook，以及一个为网页内部导航保留但不出现在 OpenAPI 文档中的重定向接口。
>
> 详细页面入口：**控制中心 → API 接口**。令牌创建和安全管理见 [访问令牌](访问令牌)。

## 快速入口

- FastAPI 文档：`/docs`
- OpenAPI JSON：`/openapi.json`
- ReDoc：`/redoc`
- 动态查看可使用 Avdb 访问令牌调用的接口：`GET /api/v1/tokens/open-apis`（该接口本身需要 JWT）

`/openapi.json` 是当前应用自动生成的接口描述；`GET /api/v1/emby/link` 使用 `include_in_schema=False`，因此只在本页的完整目录中列出。

## 调用约定

### 基础地址

以下示例中的 `AVDB_BASE_URL` 是 Avdb 对外可访问的地址，例如 `https://avdb.example.com` 或 `http://192.168.1.20:8000`。如果反向代理使用了路径前缀，需要把路径前缀包含在基础地址中。

### 鉴权标记

| 标记 | 调用方式 | 说明 |
| --- | --- | --- |
| `API Key/JWT` | `X-API-Key: YOUR_API_TOKEN` 或 `Authorization: Bearer YOUR_JWT` | 当前路由接受 Avdb 访问令牌或登录 JWT。优先使用 Header，不要把令牌放在 URL。 |
| `API Key` | `X-API-Key: YOUR_API_TOKEN` | 只接受访问令牌；当前演员映射只读接口使用此模式。 |
| `JWT` | `Authorization: Bearer YOUR_JWT` | 必须先登录取得 JWT；不能只发送 `X-API-Key`。 |
| `公开` | 不要求 Avdb 鉴权 | 路由本身没有 Avdb 鉴权依赖；反向代理、网络边界或 Webhook 自身仍可能有额外保护。 |

`API Key/JWT` 当前也兼容 `?api_key=`、`?access_token=` 等查询参数，但 URL 会进入代理、浏览器和访问日志，外部程序应使用 Header。

访问令牌不是 Emby API Key。AVDB 服务端使用自己的配置访问 Emby、TMDB、Gfriends 或 Jalbum；外部程序不要发送这些上游凭证。

### 登录取得 JWT

登录接口使用 `application/x-www-form-urlencoded`，不是 JSON：

~~~bash
curl -X POST "$AVDB_BASE_URL/api/v1/users/login" \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'username=YOUR_USERNAME' \
  --data-urlencode 'password=YOUR_PASSWORD'
~~~

成功响应中的 `data.access_token` 用于：

~~~http
Authorization: Bearer YOUR_JWT
~~~

如果账号开启两步验证，先使用登录返回的 `data.otp_token` 调用 `POST /api/v1/users/login/2fa`，表单字段为 `otp_token`、`otp_code`，也可以提供 `recovery_code`。

### API Key 调用示例

在 Avdb 的 **控制中心 → 访问令牌** 创建令牌后，可以直接调用演员头像搜索：

~~~bash
curl -G "$AVDB_BASE_URL/api/v1/actors/gfriends/images" \
  -H 'X-API-Key: YOUR_AVDB_API_TOKEN' \
  --data-urlencode 'name=演员名称'
~~~

### R18 数据库调用

R18 数据库与 OTA 接口均要求 JWT。先调用 `GET /api/v1/r18/dump/status` 查看本地版本、行数和当前任务，再调用 `POST /api/v1/r18/update-source/check` 检查增量源；返回可用增量链条后调用 `POST /api/v1/r18/update-source/apply` 重新校验并启动下载、校验和导入。若返回 `baseline_pending`，应等待增量基线就绪后再检查。全量在线导入使用 `POST /api/v1/r18/dump/import`。本地 `.sql.gz` 或 `.gz` 文件通过 multipart 上传到 `POST /api/v1/r18/dump/import-manual` 的 `file` 字段。

`POST /api/v1/r18/ota/export` 和 `POST /api/v1/r18/ota/publish` 分别启动 R18 OTA 包导出与发布任务。服务端在成功导入后才替换本地可用数据，异常文件不会覆盖上一份有效数据库。

### 通用响应与错误

多数业务接口返回：

~~~json
{
  "code": 0,
  "message": "操作成功",
  "data": {}
}
~~~

图片、文件、HLS、SSE、302 重定向和部分 Webhook 会直接返回文件、流、重定向或自定义 JSON，不一定带 `code/message/data`。常见 HTTP 状态包括：`401` 鉴权失败、`403` 禁止操作、`404` 资源不存在、`422` 参数或请求体校验失败、`503` 上游 Emby/服务不可用。

### 请求体格式

- Pydantic 请求模型默认使用 `application/json`。
- 登录、两步验证和 Passkey 接口使用 `application/x-www-form-urlencoded`。
- 文件上传接口使用 `multipart/form-data`。
- 演员本地头像上传还接受原始 `image/*` 或 `application/octet-stream` 请求体，单文件最大 20 MB。
- 查询参数和路径参数统一在下面的目录中标出；带 `*` 表示必填。

## 接口目录

下表是从当前 FastAPI 应用实际注册路由生成的完整目录。`Path/Query` 中的 `path:` 是路径参数，`query:` 是查询参数；等号后是当前默认值，未写默认值表示空字符串、空值或由服务逻辑处理。

### 用户与登录（22 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/users/` | `JWT` | - | - |
| POST | `/api/v1/users/` | `公开` | query:username<br>query:password | - |
| PUT | `/api/v1/users/` | `JWT` | query:username<br>query:current_password<br>query:new_password<br>query:two_factor_enabled<br>query:two_factor_secret<br>query:two_factor_code | - |
| POST | `/api/v1/users/2fa/disable/admin` | `公开` | - | 管理员关闭两步验证表单<br><small>username, admin_token</small> |
| POST | `/api/v1/users/2fa/disable/passkey/begin` | `JWT` | - | - |
| POST | `/api/v1/users/2fa/disable/passkey/finish` | `JWT` | - | Passkey 关闭两步验证表单<br><small>state_token, credential</small> |
| POST | `/api/v1/users/2fa/recovery-codes/regen` | `JWT` | - | 恢复码表单<br><small>password</small> |
| POST | `/api/v1/users/2fa/setup` | `JWT` | - | 两步验证设置表单<br><small>password, reset_existing</small> |
| GET | `/api/v1/users/avatar` | `公开` | - | - |
| POST | `/api/v1/users/avatar` | `JWT` | - | 用户头像上传表单<br><small>avatar</small> |
| GET | `/api/v1/users/initialized` | `公开` | - | - |
| POST | `/api/v1/users/login` | `公开` | - | 登录表单<br><small>username, password</small> |
| POST | `/api/v1/users/login/2fa` | `公开` | - | 二次验证表单<br><small>otp_token, otp_code, recovery_code</small> |
| POST | `/api/v1/users/login/passkey/available` | `公开` | - | Passkey 可用性表单<br><small>username</small> |
| POST | `/api/v1/users/login/passkey/begin` | `公开` | - | Passkey 登录开始表单<br><small>username</small> |
| POST | `/api/v1/users/login/passkey/finish` | `公开` | - | Passkey 登录完成表单<br><small>state_token, credential</small> |
| GET | `/api/v1/users/passkeys` | `JWT` | - | - |
| POST | `/api/v1/users/passkeys/register/begin` | `JWT` | - | Passkey 注册开始表单<br><small>password</small> |
| POST | `/api/v1/users/passkeys/register/finish` | `JWT` | - | Passkey 注册完成表单<br><small>state_token, credential, name</small> |
| DELETE | `/api/v1/users/passkeys/{credential_id}` | `JWT` | path:credential_id | - |
| DELETE | `/api/v1/users/reset` | `公开` | query:token | - |
| GET | `/api/v1/users/reset-token` | `公开` | - | - |

### 访问令牌（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/tokens/` | `JWT` | - | - |
| POST | `/api/v1/tokens/` | `JWT` | query:key | - |
| GET | `/api/v1/tokens/open-apis` | `JWT` | - | - |
| DELETE | `/api/v1/tokens/{token_id}` | `JWT` | path:token_id | - |

### 资源与下载（16 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/articles/categories` | `JWT` | - | - |
| GET | `/api/v1/articles/download` | `JWT` | query:tid | - |
| GET | `/api/v1/articles/download/batch` | `JWT` | query:tids | - |
| GET | `/api/v1/articles/download/manul` | `API Key/JWT` | query:tid<br>query:downloader<br>query:save_path | - |
| GET | `/api/v1/articles/download/manul/batch` | `API Key/JWT` | query:tids<br>query:downloader<br>query:save_path | - |
| POST | `/api/v1/articles/download/raw/manul` | `API Key/JWT` | - | RawManualDownloadPayload<br><small>magnet, downloader, save_path</small> |
| POST | `/api/v1/articles/import/excel` | `JWT` | - | 资源文件上传表单<br><small>file</small> |
| POST | `/api/v1/articles/magnets` | `JWT` | - | MagnetBatchQuery<br><small>tids</small> |
| POST | `/api/v1/articles/search` | `JWT` | - | ArticleQuery<br><small>page, page_size, keyword, website, section, category, in_stock, emby_in_library, emby_deleted, date_range, number</small> |
| GET | `/api/v1/articles/torrents` | `API Key/JWT` | query:keyword | - |
| GET | `/api/v1/articles/r18-gallery` | `API Key/JWT` | query:number<br>query:existing_stills=0<br>query:include_primary=false<br>query:high_resolution=false | - |
| GET | `/api/v1/articles/r18-gallery/image` | `API Key/JWT` | query:number<br>query:source_url<br>query:kind=gallery<br>query:position=0<br>query:high_resolution=false | - |
| POST | `/api/v1/articles/r18-image-cache/clear` | `API Key/JWT` | - | - |
| GET | `/api/v1/articles/r18-image-cache/stats` | `API Key/JWT` | - | - |
| GET | `/api/v1/articles/{tid}/image` | `API Key/JWT` | path:tid<br>query:source_url<br>query:role=preview<br>query:position=0 | - |
| GET | `/api/v1/articles/{tid}/images` | `JWT` | path:tid | - |

### Emby 媒体与播放（19 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/detail` | `公开` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/asset` | `公开` | path:emby_item_id<br>query:sid<br>query:asset<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/master.m3u8` | `公开` | path:emby_item_id<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-meta` | `API Key/JWT` | path:emby_item_id<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream` | `公开` | path:emby_item_id<br>query:tid<br>query:display_name | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/file/{display_name}` | `公开` | path:emby_item_id<br>path:display_name<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/link` | `API Key/JWT` | path:emby_item_id<br>query:tid<br>query:title | - |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - |
| POST | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/user-state` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-library` | `API Key/JWT` | query:page=1<br>query:page_size=36<br>query:sort_by=date_created<br>query:sort_order=desc<br>query:keyword<br>query:tag<br>query:actor<br>query:year<br>query:media_format<br>query:resolution<br>query:filter_option=none | - |
| GET | `/api/v1/articles/emby-library/filter-options` | `API Key/JWT` | query:filter_option=tags<br>query:keyword<br>query:page=1<br>query:page_size=100<br>query:cursor | - |
| GET | `/api/v1/articles/{tid}/emby-hls/asset` | `公开` | path:tid<br>query:sid<br>query:asset<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-hls/master.m3u8` | `公开` | path:tid<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-meta` | `API Key/JWT` | path:tid<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-stream` | `公开` | path:tid<br>query:emby_item_id<br>query:display_name | - |
| GET | `/api/v1/articles/{tid}/emby-stream/file/{display_name}` | `公开` | path:tid<br>path:display_name<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-stream/link` | `API Key/JWT` | path:tid<br>query:emby_item_id<br>query:title | - |

### 演员（27 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/actors` | `API Key/JWT` | query:keyword<br>query:page=1<br>query:page_size=0<br>query:missing_avatar=false<br>query:sort=ordered | - |
| POST | `/api/v1/actors/bulk-delete` | `API Key/JWT` | - | ActorBulkDeletePayload<br><small>actors</small> |
| GET | `/api/v1/actors/duplicates` | `API Key/JWT` | - | - |
| POST | `/api/v1/actors/duplicates/bulk-resolve` | `API Key/JWT` | - | ActorDuplicateBulkResolvePayload<br><small>items</small> |
| POST | `/api/v1/actors/duplicates/cleanup-zero` | `API Key/JWT` | - | - |
| GET | `/api/v1/actors/duplicates/progress` | `API Key/JWT` | - | - |
| POST | `/api/v1/actors/duplicates/resolve` | `API Key/JWT` | - | ActorDuplicateResolvePayload<br><small>mapping_id, source_names, source_ids, target_name, target_id</small> |
| GET | `/api/v1/actors/emby-availability` | `API Key/JWT` | query:scope=internal | - |
| GET | `/api/v1/actors/gfriends/image-proxy` | `公开` | query:url | - |
| GET | `/api/v1/actors/gfriends/images` | `API Key/JWT` | query:name | - |
| GET | `/api/v1/actors/jalbum/image-proxy` | `公开` | query:url | - |
| GET | `/api/v1/actors/jalbum/photos` | `公开` | query:names<br>query:thumbnail_width=0 | - |
| POST | `/api/v1/actors/rename-by-mapping-language` | `API Key/JWT` | - | ActorLanguageRenamePayload<br><small>language, merge_duplicates</small> |
| GET | `/api/v1/actors/rename-by-mapping-language/status` | `API Key/JWT` | - | - |
| GET | `/api/v1/actors/tmdb/image-proxy` | `公开` | query:file_path | - |
| DELETE | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id | ActorDeletePayload<br><small>name</small> |
| GET | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id<br>query:name | - |
| GET | `/api/v1/actors/{actor_id}/image` | `公开` | path:actor_id<br>query:tag<br>query:image_type=Primary<br>query:image_index | - |
| POST | `/api/v1/actors/{actor_id}/image` | `API Key/JWT` | path:actor_id | multipart/file 或原始 image/* |
| POST | `/api/v1/actors/{actor_id}/image/gfriends` | `API Key/JWT` | path:actor_id | GfriendsImagePayload<br><small>url</small> |
| POST | `/api/v1/actors/{actor_id}/image/tmdb` | `API Key/JWT` | path:actor_id | TmdbImagePayload<br><small>file_path</small> |
| PATCH | `/api/v1/actors/{actor_id}/name` | `API Key/JWT` | path:actor_id | ActorRenamePayload<br><small>old_name, new_name</small> |
| PATCH | `/api/v1/actors/{actor_id}/overview` | `API Key/JWT` | path:actor_id | ActorOverviewPayload<br><small>overview</small> |
| POST | `/api/v1/actors/{actor_id}/rematch` | `API Key/JWT` | path:actor_id | ActorRematchPayload<br><small>name, overwrite_avatar, overwrite_tmdb_id, overwrite_bio, avatar_sources</small> |
| PATCH | `/api/v1/actors/{actor_id}/tmdb-id` | `API Key/JWT` | path:actor_id | ActorTmdbIdPayload<br><small>name, tmdb_id</small> |
| GET | `/api/v1/actors/{actor_id}/tmdb-profiles` | `API Key/JWT` | path:actor_id<br>query:tmdb_id | - |
| GET | `/api/v1/actors/{actor_id}/tmdb-suggestions` | `API Key/JWT` | path:actor_id<br>query:name | - |

### 配置与运行状态（22 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/config/` | `JWT` | - | JsonPayload<br><small>key, payload</small> |
| GET | `/api/v1/config/afdian/top-sponsors` | `JWT` | - | - |
| POST | `/api/v1/config/downloader/115/network/test` | `JWT` | - | One15NetworkTestPayload<br><small>remote_url, api_key, cid</small> |
| GET | `/api/v1/config/downloader/115/qr/devices` | `JWT` | - | - |
| GET | `/api/v1/config/downloader/115/qr/image` | `公开` | query:session_id | - |
| GET | `/api/v1/config/downloader/115/qr/start` | `JWT` | query:device_type | - |
| GET | `/api/v1/config/downloader/115/qr/status` | `JWT` | query:session_id | - |
| GET | `/api/v1/config/downloader/115/root-folders` | `API Key/JWT` | query:cid<br>query:network<br>query:remote_url<br>query:remote_api_key | - |
| GET | `/api/v1/config/emby/libraries` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - |
| GET | `/api/v1/config/emby/users` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - |
| POST | `/api/v1/config/frontend-upgrade/ack` | `JWT` | - | - |
| POST | `/api/v1/config/frontend-upgrade/apply` | `JWT` | - | - |
| POST | `/api/v1/config/frontend-upgrade/check` | `JWT` | - | - |
| GET | `/api/v1/config/github-cdn/options` | `JWT` | - | - |
| POST | `/api/v1/config/github-cdn/test` | `JWT` | - | - |
| GET | `/api/v1/config/public/auth-ui` | `公开` | - | - |
| GET | `/api/v1/config/system-runtime-log` | `JWT` | query:lines=0 | - |
| GET | `/api/v1/config/system-runtime-log/stream` | `API Key/JWT` | query:lines=0 | - |
| POST | `/api/v1/config/test-notification` | `JWT` | - | TestNotificationPayload<br><small>key, template_key, payload</small> |
| DELETE | `/api/v1/config/{key}` | `JWT` | path:key | - |
| GET | `/api/v1/config/{key}` | `JWT` | path:key | - |
| PATCH | `/api/v1/config/{key}` | `JWT` | path:key | JSON object |

### 数据库与同步（25 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| DELETE | `/api/v1/database/actor` | `JWT` | - | - |
| GET | `/api/v1/database/actor/export` | `JWT` | query:format=avdb | - |
| POST | `/api/v1/database/actor/export/mdc-ng/write` | `JWT` | - | - |
| POST | `/api/v1/database/actor/import` | `JWT` | - | 演员映射 XML 上传表单<br><small>file</small> |
| GET | `/api/v1/database/actor/mapping` | `API Key` | query:keyword<br>query:page=1<br>query:page_size=1000 | - |
| GET | `/api/v1/database/actor/online/check` | `JWT` | - | - |
| POST | `/api/v1/database/actor/online/update` | `JWT` | - | - |
| DELETE | `/api/v1/database/articles` | `JWT` | - | - |
| GET | `/api/v1/database/articles/export` | `JWT` | query:scope=all | - |
| GET | `/api/v1/database/articles/online/check` | `JWT` | query:force=false<br>query:repo_url | - |
| POST | `/api/v1/database/articles/online/update` | `JWT` | query:force=false<br>query:scope=all<br>query:repo_url | - |
| GET | `/api/v1/database/articles/online/update-status` | `JWT` | - | - |
| POST | `/api/v1/database/articles/release/export` | `JWT` | - | - |
| POST | `/api/v1/database/articles/release/publish` | `JWT` | - | - |
| GET | `/api/v1/database/articles/release/status` | `JWT` | - | - |
| DELETE | `/api/v1/database/articles/website/{website}` | `JWT` | path:website | - |
| GET | `/api/v1/database/mode` | `JWT` | - | - |
| POST | `/api/v1/database/number/refresh` | `JWT` | - | - |
| GET | `/api/v1/database/number/refresh-status` | `JWT` | - | - |
| DELETE | `/api/v1/database/records/download-log` | `JWT` | - | - |
| DELETE | `/api/v1/database/records/task-log` | `JWT` | - | - |
| GET | `/api/v1/database/settings/export` | `JWT` | - | - |
| POST | `/api/v1/database/settings/import` | `JWT` | - | 设置备份上传表单<br><small>file</small> |
| POST | `/api/v1/database/settings/reset-initial` | `JWT` | - | - |
| GET | `/api/v1/database/stats` | `JWT` | - | - |

### R18 数据库与 OTA（8 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/r18/dump/status` | `JWT` | - | - |
| POST | `/api/v1/r18/dump/import` | `JWT` | - | - |
| POST | `/api/v1/r18/dump/import-manual` | `JWT` | - | R18 全量数据库上传表单<br><small>file: `.sql.gz` 或 `.gz`</small> |
| GET | `/api/v1/r18/update-source` | `JWT` | - | - |
| POST | `/api/v1/r18/update-source/check` | `JWT` | - | - |
| POST | `/api/v1/r18/update-source/apply` | `JWT` | - | - |
| POST | `/api/v1/r18/ota/export` | `JWT` | - | - |
| POST | `/api/v1/r18/ota/publish` | `JWT` | - | - |

### 任务计划（11 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/tasks/` | `JWT` | - | - |
| POST | `/api/v1/tasks/` | `JWT` | - | TaskForm<br><small>id, task_name, task_func, task_args, task_cron, thread_count, enable</small> |
| PUT | `/api/v1/tasks/` | `JWT` | - | TaskForm<br><small>id, task_name, task_func, task_args, task_cron, thread_count, enable</small> |
| GET | `/api/v1/tasks/funcs` | `JWT` | - | - |
| POST | `/api/v1/tasks/log/search` | `JWT` | - | TaskLogFilter<br><small>page, page_size, task_func</small> |
| DELETE | `/api/v1/tasks/log/{log_id}` | `JWT` | path:log_id | - |
| GET | `/api/v1/tasks/run/{task_id}` | `JWT` | path:task_id | - |
| GET | `/api/v1/tasks/running` | `JWT` | - | - |
| GET | `/api/v1/tasks/sections` | `JWT` | - | - |
| GET | `/api/v1/tasks/stop/{task_id}` | `JWT` | path:task_id | - |
| DELETE | `/api/v1/tasks/{task_id}` | `JWT` | path:task_id | - |

### 下载规则（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/rules/` | `JWT` | - | - |
| POST | `/api/v1/rules/` | `JWT` | - | RuleForm<br><small>id, section, category, website, regex, downloader, save_path</small> |
| PUT | `/api/v1/rules/` | `JWT` | - | RuleForm<br><small>id, section, category, website, regex, downloader, save_path</small> |
| DELETE | `/api/v1/rules/{rule_id}` | `JWT` | path:rule_id | - |

### 下载记录（2 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/download-log/search` | `JWT` | - | DownloadLogFilter<br><small>page, page_size, downloader, save_path</small> |
| GET | `/api/v1/download-log/state` | `JWT` | - | - |

### 统计（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/stats` | `API Key/JWT` | - | - |

### 图片代理（8 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/img-proxy/` | `公开` | query:url<br>query:referer<br>query:mode<br>query:w<br>query:q<br>query:fmt<br>query:cover_all=false | - |
| GET | `/api/v1/img-proxy/bing-wallpaper` | `公开` | - | - |
| POST | `/api/v1/img-proxy/cache/clear` | `公开` | - | - |
| GET | `/api/v1/img-proxy/cache/items` | `公开` | query:min_bytes=0<br>query:limit=100 | - |
| GET | `/api/v1/img-proxy/cache/stats` | `公开` | - | - |
| GET | `/api/v1/img-proxy/cache/{cache_key}` | `公开` | path:cache_key | - |
| GET | `/api/v1/img-proxy/login-posters` | `公开` | - | - |
| GET | `/api/v1/img-proxy/login-posters/{poster_key}` | `公开` | path:poster_key | - |

### Emby 导航（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/emby/link` | `API Key/JWT` | query:target | - |

### Webhook（13 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/webhook/emby` | `公开` | - | - |
| GET | `/api/webhook/emby-count` | `API Key/JWT` | - | - |
| POST | `/api/webhook/emby/actress-completion/cancel` | `API Key/JWT` | - | - |
| POST | `/api/webhook/emby/actress-completion/preview` | `API Key/JWT` | - | - |
| POST | `/api/webhook/emby/actress-completion/start` | `API Key/JWT` | - | - |
| GET | `/api/webhook/emby/actress-completion/status` | `API Key/JWT` | - | - |
| POST | `/api/webhook/emby/match` | `API Key/JWT` | query:mode=full | - |
| GET | `/api/webhook/emby/nfo-director-cleanup/directories` | `API Key/JWT` | query:path | - |
| POST | `/api/webhook/emby/nfo-director-cleanup/start` | `API Key/JWT` | - | NfoDirectorCleanupStartPayload<br><small>mode, directory</small> |
| GET | `/api/webhook/emby/nfo-director-cleanup/status` | `API Key/JWT` | - | - |
| POST | `/api/webhook/emby/refresh` | `API Key/JWT` | - | - |
| GET | `/api/webhook/emby/refresh-status` | `API Key/JWT` | - | - |
| POST | `/api/webhook/telegram` | `公开` | - | - |

## 请求体模型速查

下面列出目录中使用的主要 JSON、表单和文件请求体。字段没有标注默认值时为必填；字段名与当前 API 保持一致。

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
| `source_ids` | string[] | 否 | |
| `target_name` | string | 是 | |
| `target_id` | string | 否 | |

### ActorBulkDeletePayload（`ActorBulkDeletePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `actors` | ActorBulkDeleteItem[] | 是 | |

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
| `source_ids` | string[] | 否 | |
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
| `avatar_sources` | string[] | 否 | `['tmdb','gfriends']` |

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
| `emby_deleted` | boolean \| null | 否 | |
| `date_range` | object \| null | 否 | |
| `number` | string \| null | 否 | |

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

### 演员映射 XML 上传表单（`Body_import_actor_mapping_api_v1_database_actor_import_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | string | 是 | |

### 设置备份上传表单（`Body_import_all_settings_api_v1_database_settings_import_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | string | 是 | |

### 资源文件上传表单（`Body_import_excel_api_v1_articles_import_excel_post`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `file` | string | 是 | |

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
| `avatar` | string | 是 | |

### DownloadLogFilter（`DownloadLogFilter`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `page` | integer | 是 | |
| `page_size` | integer | 是 | |
| `downloader` | string \| null | 否 | |
| `save_path` | string \| null | 否 | |

### GfriendsImagePayload（`GfriendsImagePayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `url` | string | 是 | |

### JsonPayload（`JsonPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `key` | string | 是 | |
| `payload` | object[] \| object | 是 | |

### MagnetBatchQuery（`MagnetBatchQuery`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `tids` | integer[] | 是 | |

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

### RawManualDownloadPayload（`RawManualDownloadPayload`）

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `magnet` | string | 是 | |
| `downloader` | string | 否 | `115` |
| `save_path` | string | 是 | |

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

### 文件上传

| 接口 | 表单字段 | 限制 |
| --- | --- | --- |
| `POST /api/v1/articles/import/excel` | `file` | 文件名必须以 `.xlsx`、`.csv`、`.xls` 或 `.zip` 结尾。 |
| `POST /api/v1/database/actor/import` | `file` | 演员映射 XML 文件。 |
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

### 演员映射表同步

~~~http
GET /api/v1/database/actor/mapping?page=1&page_size=1000&keyword=Abigail
X-API-Key: YOUR_AVDB_API_TOKEN
~~~

该接口只返回 Avdb 本地映射表，不返回 Emby 实时演员；`keyword` 是名称、别名或 TMDB ID 的完整字段匹配，不是包含式模糊搜索。完整示例和字段说明见 [访问令牌](访问令牌)。

### 资源搜索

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
    "emby_deleted": null,
    "date_range": null,
    "number": ""
  }'
~~~

### 手动提交磁链

~~~bash
curl -X POST "$AVDB_BASE_URL/api/v1/articles/download/raw/manul" \
  -H "X-API-Key: $AVDB_API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "magnet": "magnet:?xt=urn:btih:...",
    "downloader": "115",
    "save_path": "/影视/AV视频"
  }'
~~~

### Emby 播放

播放链路依赖 Avdb 已配置的 Emby。受保护的 `.../emby-stream/link` 先返回短期播放会话 URL；随后使用返回的 URL 访问公开的流、文件或 HLS 路由。不要把 Emby API Key 拼进外部 URL。

### Webhook

- `POST /api/webhook/emby`：供 Emby 事件回调使用，路由不使用 Avdb `X-API-Key`；请只把地址配置到可信 Emby，并通过网络边界保护。
- `POST /api/webhook/telegram`：路由不使用 Avdb `X-API-Key`；如果 Telegram 配置了 `webhook_secret`，必须发送 `X-Telegram-Bot-Api-Secret-Token`，否则返回 `401`。
- 其它 `/api/webhook/emby/...` 控制接口均标为 `API Key/JWT`，包括刷新、匹配、演员资料补齐和导演 NFO 清理。

## 安全与限制

- 访问令牌是完整的 Avdb API 凭证，没有按接口细分的权限范围；为每个外部程序创建独立令牌，泄露后立即删除并重新创建。
- 不要把 `X-API-Key` 放入前端公开 JavaScript、图片 URL、书签或第三方日志系统。
- `公开` 只表示当前 FastAPI 路由没有 Avdb 鉴权依赖，不表示适合直接暴露到互联网；图片缓存清理、文件流、Webhook 等接口应通过反向代理和网络策略限制。
- 演员接口中的 `actor_id` 在 Emby 实时演员接口中表示 Emby Person ID；演员映射表的 `id` 是 Avdb 本地映射记录 ID，不能跨实例混用。
- 资源、演员、Emby 媒体库和播放接口的可用性取决于当前配置、Emby 地址、媒体库、上游权限和网络连通性。
- 变更接口的成功响应只表示 Avdb 接受了操作；涉及 Emby 人物或媒体关系的自动化程序应重新读取目标数据确认实际结果。

## 与代码的对应关系

本页目录来源于 Avdb 当前应用的实际路由注册；核心入口是 `app/api/application.py`，分组路由位于 `app/api/v1/` 和 `app/api/webhook/`。升级后若接口变化，应同时检查 `/openapi.json`、访问令牌页面的动态开放接口列表和本页。

[← 返回首页](Home) · [访问令牌](访问令牌) · [设置 → Emby](设置-Emby)
