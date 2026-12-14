# API 接口

> 接口目录已按公开版本 **20261214-0056** 核对，共 359 个 HTTP 方法与路径组合，另有 6 个图片 `HEAD` 接口。部署实例的参数可在 `/openapi.json` 查询。[公开发布说明](https://github.com/li-peifeng/Avdb-OTA/releases/tag/20261214-0056)
>
> 要查看访问令牌允许调用的接口，打开侧边栏「访问令牌 → 目前开放接口」。本页同时列出网页登录和服务回调使用的接口。[访问令牌](访问令牌) · [Magic Tools 的 Emby 接口](Magic-Tools-接口参考)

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
| `API Key` | `X-API-Key: YOUR_API_TOKEN` | 只接受访问令牌；普通演员映射读取及自定义演员映射读写接口使用此模式。 |
| `JWT` | `Authorization: Bearer YOUR_JWT` | 必须先登录取得 JWT；不能只发送 `X-API-Key`。 |
| `Webhook` | 由对应服务验证回调 | Emby 和 Telegram 分别使用各自的回调设置。见本页[回调鉴权](#webhook)。 |
| `公开` | 不要求 Avdb 鉴权 | 路由本身没有 Avdb 鉴权依赖；反向代理、网络边界或 Webhook 自身仍可能有额外保护。 |

`API Key/JWT` 当前也兼容 `?api_key=`、`?access_token=` 等查询参数，但 URL 会进入代理、浏览器和访问日志，外部程序应使用 Header。

访问令牌不是 Emby API Key。AVDB 服务端使用自己的配置访问 Emby、TMDB、Gfriends 或 Jalbum；外部程序不要发送这些上游凭证。

调用 JavDB 路由时，先按表内标记向 Avdb 鉴权。在线搜索 `/api/v1/javdb/search`、标签和影片详情还要求「设置 → 个人 → 在线账户」有有效的 JavDB 登录。使用本地演员搜索 `/api/v1/javdb/search/actors/local`、匹配已有影片订阅的本地资源，以及从公开演员作品列表发现番号时，可以不登录 JavDB。个人收藏、想看/看过、TOP 250 订阅检查和受限的在线资源依赖 JavDB 登录。[在线资源与账户要求](在线资源)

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

在 Avdb 的 侧边栏的「访问令牌」 创建令牌后，可以直接调用演员头像搜索：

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
- 目录分别列出路径参数和查询参数。路径参数都必填，查询参数名后的 `*` 表示必填。

## 接口目录

下表按当前 FastAPI 路由声明与注册关系核对，包含未加入 OpenAPI 的导航路由。`Path/Query` 中的 `path:` 是路径参数，`query:` 是查询参数；等号后是当前默认值，未写默认值表示空字符串、空值或由服务逻辑处理。

### 用户与登录（22 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/users/` | `JWT` | - | - |
| POST | `/api/v1/users/` | `公开` | query:username*<br>query:password* | - |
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
| DELETE | `/api/v1/users/reset` | `公开` | query:token* | - |
| GET | `/api/v1/users/reset-token` | `公开` | - | - |

### 访问令牌（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/tokens/` | `JWT` | - | - |
| POST | `/api/v1/tokens/` | `JWT` | query:key* | - |
| GET | `/api/v1/tokens/open-apis` | `JWT` | - | - |
| DELETE | `/api/v1/tokens/{token_id}` | `JWT` | path:token_id | - |

### 资源与下载（27 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/articles/categories` | `JWT` | - | - |
| GET | `/api/v1/articles/download` | `JWT` | query:tid* | - |
| GET | `/api/v1/articles/download/batch` | `JWT` | query:tids*<br>query:include_resource_groups=false | - |
| GET | `/api/v1/articles/download/batch/tasks` | `API Key/JWT` | - | - |
| GET | `/api/v1/articles/download/manul` | `API Key/JWT` | query:tid*<br>query:downloader*<br>query:save_path* | - |
| GET | `/api/v1/articles/download/manul/batch` | `API Key/JWT` | query:tids*<br>query:downloader*<br>query:save_path*<br>query:include_resource_groups=false | - |
| POST | `/api/v1/articles/download/link` | `JWT` | - | ArticleLinkDownload<br><small>tid, link, downloader, save_path</small> |
| POST | `/api/v1/articles/download/raw/manul` | `API Key/JWT` | - | RawManualDownloadPayload<br><small>magnet, downloader, save_path；可选影片/资源详情</small> |
| POST | `/api/v1/articles/import/excel` | `JWT` | query:scope | 资源文件上传表单<br><small>file</small> |
| POST | `/api/v1/articles/magnets` | `JWT` | - | MagnetBatchQuery<br><small>tids, include_resource_groups=false</small> |
| POST | `/api/v1/articles/search` | `JWT` | - | ArticleQuery<br><small>page, page_size, keyword, website, section, category, in_stock, emby_in_library, emby_library_id, include_r18_high_res_cover, date_range, number, search_mode, include_resource_groups=false</small> |
| POST | `/api/v1/articles/library-status` | `JWT` | - | ArticleLibraryStatusQuery<br><small>numbers（最多 100 个）</small> |
| GET | `/api/v1/articles/torrents` | `API Key/JWT` | query:keyword 或 query:num（按番号查询） | - |
| GET | `/api/v1/articles/r18-gallery` | `API Key/JWT` | query:number*<br>query:existing_stills=0<br>query:include_primary=false<br>query:high_resolution=false | - |
| GET | `/api/v1/articles/r18-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:kind=gallery<br>query:position=0<br>query:high_resolution=false | - |
| GET | `/api/v1/articles/r18-gallery/still` | `API Key/JWT` | query:number*<br>query:source_url* | - |
| GET | `/api/v1/articles/javdb-gallery` | `API Key/JWT` | query:number*<br>query:existing_stills=0<br>query:force=false | - |
| GET | `/api/v1/articles/javdb-rating` | `API Key/JWT` | query:number* | - |
| GET | `/api/v1/articles/javdb-gallery/image` | `API Key/JWT` | query:number*<br>query:source_url*<br>query:position=0 | - |
| POST | `/api/v1/articles/r18-image-cache/clear` | `API Key/JWT` | - | - |
| GET | `/api/v1/articles/r18-image-cache/stats` | `API Key/JWT` | - | - |
| GET | `/api/v1/articles/{tid}/cover` | `API Key/JWT` | path:tid | - |
| GET | `/api/v1/articles/{tid}/image` | `API Key/JWT` | path:tid<br>query:source_url*<br>query:role=preview<br>query:position=0 | - |
| GET | `/api/v1/articles/{tid}/images` | `JWT` | path:tid | - |
| GET | `/api/v1/articles/{tid}/javdb-images` | `JWT` | path:tid | - |
| DELETE | `/api/v1/articles/{tid}/ltx` | `JWT` | path:tid<br>query:include_resource_groups=false | - |
| DELETE | `/api/v1/articles/{tid}/curated` | `JWT` | path:tid<br>query:include_resource_groups=false | - |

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

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/detail` | `公开` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/asset` | `公开` | path:emby_item_id<br>query:sid*<br>query:asset*<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-hls/master.m3u8` | `公开` | path:emby_item_id<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-meta` | `API Key/JWT` | path:emby_item_id<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream` | `公开` | path:emby_item_id<br>query:tid<br>query:display_name | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/file/{display_name}` | `公开` | path:emby_item_id<br>path:display_name<br>query:tid | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/emby-stream/link` | `API Key/JWT` | path:emby_item_id<br>query:tid<br>query:title | - |
| DELETE | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - |
| POST | `/api/v1/articles/emby-items/{emby_item_id}/favorite` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-items/{emby_item_id}/user-state` | `API Key/JWT` | path:emby_item_id | - |
| GET | `/api/v1/articles/emby-library` | `API Key/JWT` | query:page=1<br>query:page_size=36<br>query:sort_by=date_created<br>query:sort_order=desc<br>query:keyword<br>query:tag<br>query:actor<br>query:year<br>query:genre<br>query:media_format<br>query:resolution<br>query:filter_option=none | - |
| GET | `/api/v1/articles/emby-library/filter-options` | `API Key/JWT` | query:filter_option=tags<br>query:keyword<br>query:page=1<br>query:page_size=100<br>query:cursor | - |
| GET | `/api/v1/articles/{tid}/emby-hls/asset` | `公开` | path:tid<br>query:sid*<br>query:asset*<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-hls/master.m3u8` | `公开` | path:tid<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-meta` | `API Key/JWT` | path:tid<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-stream` | `公开` | path:tid<br>query:emby_item_id<br>query:display_name | - |
| GET | `/api/v1/articles/{tid}/emby-stream/file/{display_name}` | `公开` | path:tid<br>path:display_name<br>query:emby_item_id | - |
| GET | `/api/v1/articles/{tid}/emby-stream/link` | `API Key/JWT` | path:tid<br>query:emby_item_id<br>query:title | - |

### 演员（33 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/actors` | `API Key/JWT` | query:keyword<br>query:page=1<br>query:page_size=0<br>query:missing_avatar=false<br>query:sort=ordered | - |
| POST | `/api/v1/actors/bulk-delete` | `API Key/JWT` | - | ActorBulkDeletePayload<br><small>actors</small> |
| POST | `/api/v1/actors/missing-avatar/complete` | `API Key/JWT` | - | ActorMissingAvatarCompletionPayload<br><small>fetch_avatar, update_tmdb_id, fetch_bio, avatar_sources</small> |
| GET | `/api/v1/actors/duplicates` | `API Key/JWT` | - | - |
| POST | `/api/v1/actors/duplicates/bulk-resolve` | `API Key/JWT` | - | ActorDuplicateBulkResolvePayload<br><small>items</small> |
| POST | `/api/v1/actors/duplicates/cleanup-zero` | `API Key/JWT` | - | - |
| GET | `/api/v1/actors/duplicates/progress` | `API Key/JWT` | - | - |
| POST | `/api/v1/actors/duplicates/resolve` | `API Key/JWT` | - | ActorDuplicateResolvePayload<br><small>mapping_id, source_names, source_ids, target_name, target_id</small> |
| GET | `/api/v1/actors/library/count` | `API Key/JWT` | - | - |
| GET | `/api/v1/actors/emby-availability` | `API Key/JWT` | query:scope=internal | - |
| GET | `/api/v1/actors/gfriends/image-proxy` | `公开` | query:url* | - |
| GET | `/api/v1/actors/gfriends/images` | `API Key/JWT` | query:name* | - |
| GET | `/api/v1/actors/jalbum/image-proxy` | `公开` | query:url* | - |
| GET | `/api/v1/actors/jalbum/photos` | `公开` | query:names<br>query:thumbnail_width=0 | - |
| POST | `/api/v1/actors/rename-by-mapping-language` | `API Key/JWT` | - | ActorLanguageRenamePayload<br><small>language, merge_duplicates</small> |
| GET | `/api/v1/actors/rename-by-mapping-language/status` | `API Key/JWT` | - | - |
| GET | `/api/v1/actors/tmdb/image-proxy` | `公开` | query:file_path* | - |
| DELETE | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id | ActorDeletePayload<br><small>name</small> |
| GET | `/api/v1/actors/{actor_id}` | `API Key/JWT` | path:actor_id<br>query:name | - |
| GET | `/api/v1/actors/{actor_id}/image` | `公开` | path:actor_id<br>query:tag<br>query:image_type=Primary<br>query:image_index | - |
| POST | `/api/v1/actors/{actor_id}/image` | `API Key/JWT` | path:actor_id | multipart/file 或原始 image/* |
| POST | `/api/v1/actors/{actor_id}/image/gfriends` | `API Key/JWT` | path:actor_id | GfriendsImagePayload<br><small>url</small> |
| POST | `/api/v1/actors/{actor_id}/image/jalbum` | `API Key/JWT` | path:actor_id | JalbumImagePayload<br><small>url</small> |
| POST | `/api/v1/actors/{actor_id}/image/tmdb` | `API Key/JWT` | path:actor_id | TmdbImagePayload<br><small>file_path</small> |
| PATCH | `/api/v1/actors/{actor_id}/name` | `API Key/JWT` | path:actor_id | ActorRenamePayload<br><small>old_name, new_name</small> |
| PATCH | `/api/v1/actors/{actor_id}/overview` | `API Key/JWT` | path:actor_id | ActorOverviewPayload<br><small>overview</small> |
| POST | `/api/v1/actors/{actor_id}/rematch` | `API Key/JWT` | path:actor_id | ActorRematchPayload<br><small>name, overwrite_avatar, overwrite_tmdb_id, overwrite_bio, avatar_sources</small> |
| PATCH | `/api/v1/actors/{actor_id}/tmdb-id` | `API Key/JWT` | path:actor_id | ActorTmdbIdPayload<br><small>name, tmdb_id</small> |
| GET | `/api/v1/actors/{actor_id}/tmdb-profiles` | `API Key/JWT` | path:actor_id<br>query:tmdb_id | - |
| GET | `/api/v1/actors/{actor_id}/tmdb-suggestions` | `API Key/JWT` | path:actor_id<br>query:name | - |
| DELETE | `/api/v1/actors/custom-mappings` | `API Key` | - | - |
| GET | `/api/v1/actors/custom-mappings` | `API Key` | - | - |
| PUT | `/api/v1/actors/custom-mappings` | `API Key` | - | ImportPayload |

`GET /api/v1/actors/library/count` 返回所选 Emby 媒体库的演员总数 `data.total`。跨库的同一人物只计算一次。Emby 连接或读取失败时返回错误，调用方应保留上次成功的统计。

### 配置与运行状态（33 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/config/` | `JWT` | - | JsonPayload<br><small>key, payload</small> |
| GET | `/api/v1/config/afdian/top-sponsors` | `JWT` | - | - |
| POST | `/api/v1/config/downloader/115/network/test` | `JWT` | - | One15NetworkTestPayload<br><small>remote_url, api_key, cid</small> |
| GET | `/api/v1/config/downloader/115/qr/devices` | `JWT` | - | - |
| GET | `/api/v1/config/downloader/115/qr/image` | `公开` | query:session_id* | - |
| GET | `/api/v1/config/downloader/115/qr/start` | `JWT` | query:device_type | - |
| GET | `/api/v1/config/downloader/115/qr/status` | `JWT` | query:session_id* | - |
| GET | `/api/v1/config/downloader/115/root-folders` | `API Key/JWT` | query:cid<br>query:network<br>query:remote_url<br>query:remote_api_key | - |
| POST | `/api/v1/config/downloader/aria2/test` | `JWT` | - | Aria2TestPayload<br><small>url, secret, username, password</small> |
| GET | `/api/v1/config/downloader/directories` | `API Key/JWT` | query:downloader_id*<br>query:path | - |
| POST | `/api/v1/config/downloader/openlist/test` | `JWT` | - | OpenListTestPayload<br><small>url, token, username, password, path</small> |
| GET | `/api/v1/config/emby/libraries` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - |
| GET | `/api/v1/config/emby/users` | `JWT` | query:url<br>query:public_url<br>query:internal_url<br>query:api_key | - |
| POST | `/api/v1/config/frontend-upgrade/ack` | `JWT` | - | - |
| POST | `/api/v1/config/frontend-upgrade/apply` | `JWT` | - | - |
| POST | `/api/v1/config/frontend-upgrade/check` | `JWT` | - | - |
| GET | `/api/v1/config/github-cdn/options` | `JWT` | - | - |
| POST | `/api/v1/config/github-cdn/test` | `JWT` | - | - |
| GET | `/api/v1/config/public/auth-ui` | `公开` | - | - |
| GET | `/api/v1/config/system-runtime-log` | `JWT` | query:lines=1000 | - |
| GET | `/api/v1/config/system-runtime-log/stream` | `API Key/JWT` | query:lines=1000 | - |
| POST | `/api/v1/config/test-notification` | `JWT` | - | TestNotificationPayload<br><small>key, template_key, payload</small> |
| DELETE | `/api/v1/config/{key}` | `JWT` | path:key | - |
| GET | `/api/v1/config/{key}` | `JWT` | path:key | - |
| PATCH | `/api/v1/config/{key}` | `JWT` | path:key | JSON object |
| DELETE | `/api/v1/config/x1080x/auth` | `JWT` | - | - |
| DELETE | `/api/v1/config/x1080x/auto-login` | `JWT` | - | - |
| DELETE | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | - |
| GET | `/api/v1/config/x1080x/auth` | `JWT` | - | - |
| GET | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | - |
| POST | `/api/v1/config/x1080x/auth` | `JWT` | - | X1080XCookieImport |
| POST | `/api/v1/config/x1080x/login` | `JWT` | - | X1080XLoginStart |
| POST | `/api/v1/config/x1080x/login/{session_id}` | `JWT` | path:session_id | X1080XLoginSubmit |

连接测试使用请求体中的当前配置，不会保存下载器配置或创建下载任务。OpenList 返回可用 `tools`；Aria2 返回 `version`、`enabled_features` 和 `default_dir`。目录接口的 `downloader_id` 现支持 `openlist`、`aria2`：OpenList 返回已有子目录，Aria2 不提供目录列表、通过 `manual_input` 提示手动输入；已配置根目录存在时，路径限制在根目录及其子目录内。保存连接与目录使用 `POST /api/v1/config/`，配置键分别为 `Downloader.openlist`、`Downloader.aria2`，具体字段见 [下载工具](设置-下载工具)。

### 数据库与同步（31 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| DELETE | `/api/v1/database/actor` | `JWT` | - | - |
| GET | `/api/v1/database/actor/export` | `JWT` | query:format=avdb（完整 XML）或 json（页面 ID） | - |
| POST | `/api/v1/database/actor/import` | `JWT` | - | 演员映射 XML 或页面 ID JSON 上传表单<br><small>file</small> |
| GET | `/api/v1/database/actor/mapping` | `API Key` | query:keyword<br>query:page=1<br>query:page_size=1000 | - |
| GET | `/api/v1/database/actor/online/check` | `JWT` | - | - |
| POST | `/api/v1/database/actor/online/update` | `JWT` | - | - |
| DELETE | `/api/v1/database/articles` | `JWT` | - | - |
| GET | `/api/v1/database/articles/export` | `JWT` | query:scope=all | - |
| GET | `/api/v1/database/articles/online/check` | `JWT` | query:force=false<br>query:repo_url | - |
| POST | `/api/v1/database/articles/online/update` | `JWT` | query:force=false<br>query:scope=all<br>query:websites<br>query:repo_url | - |
| GET | `/api/v1/database/articles/online/update-status` | `JWT` | - | - |
| POST | `/api/v1/database/articles/release/export` | `JWT` | query:scope=library | - |
| POST | `/api/v1/database/articles/release/publish` | `JWT` | query:scope=library | - |
| GET | `/api/v1/database/articles/release/status` | `JWT` | - | - |
| DELETE | `/api/v1/database/articles/website/{website}` | `JWT` | path:website | - |
| GET | `/api/v1/database/mode` | `JWT` | - | - |
| GET | `/api/v1/database/local-subtitles/scan-status` | `JWT` | - | - |
| POST | `/api/v1/database/local-subtitles/scan` | `JWT` | - | LocalSubtitleScanRequest<br><small>full=false</small> |
| POST | `/api/v1/database/number/refresh` | `JWT` | - | - |
| GET | `/api/v1/database/number/refresh-status` | `JWT` | - | - |
| DELETE | `/api/v1/database/records/download-log` | `JWT` | - | - |
| DELETE | `/api/v1/database/records/task-log` | `JWT` | - | - |
| GET | `/api/v1/database/settings/export` | `JWT` | - | - |
| POST | `/api/v1/database/settings/import` | `JWT` | - | 设置备份上传表单<br><small>file</small> |
| POST | `/api/v1/database/settings/reset-initial` | `JWT` | - | - |
| GET | `/api/v1/database/stats` | `JWT` | - | - |
| GET | `/api/v1/database/articles/release/schedule` | `JWT` | query:times* | - |
| GET | `/api/v1/database/articles/release/schedule/{website}` | `JWT` | path:website | - |
| POST | `/api/v1/database/articles/ltx/update-now` | `JWT` | - | - |
| POST | `/api/v1/database/articles/online/update-now` | `JWT` | - | - |
| DELETE | `/api/v1/database/actor/custom-mappings` | `JWT` | - | - |

`GET /api/v1/database/local-subtitles/scan-status` 返回本地字幕扫描状态；`POST /api/v1/database/local-subtitles/scan` 启动手动扫描，`full=false` 为增量扫描，`full=true` 为完整扫描。同一时刻已有扫描运行时不会再启动另一轮。

### JavDB 在线资源与订阅（106 条）

本组接口均接受 Avdb `API Key/JWT`。`浏览`表示可以在没有已保存 JavDB 会话时读取公开内容；`需 JavDB 登录`表示还必须在服务端保存有效的 JavDB 会话。订阅记录的增删改可以只使用 Avdb 鉴权，影片与演员的立即检查及对应类型批量检查支持无登录本地匹配；其他聚合发现、综合检查、想看同步和依赖上游账户的收藏/播放操作仍需要 JavDB 登录。

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 说明 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/javdb/account` | `API Key/JWT` | - | - | 读取服务端保存的 JavDB 登录状态 |
| POST | `/api/v1/javdb/account/login/captcha` | `API Key/JWT` | - | - | 获取登录所需的 `captcha_key`、图片 `image` 和有效秒数 `expires_in` |
| POST | `/api/v1/javdb/account/login` | `API Key/JWT` | - | JavdbLoginPayload<br><small>username, password, captcha_key, captcha</small> | 提交图形验证码和账号密码，保存加密会话 Token |
| POST | `/api/v1/javdb/account/login/authorization` | `API Key/JWT` | - | JavdbAuthorizationLoginPayload<br><small>authorization</small> | 验证并加密保存现有 Authorization 凭据，不创建新登录会话 |
| POST | `/api/v1/javdb/account/logout` | `API Key/JWT` | - | - | 清除保存的 JavDB 会话 |
| GET | `/api/v1/javdb/subscriptions` | `API Key/JWT` | query:page<br>query:page_size<br>query:sort_by=create_time<br>query:sort_order=desc<br>query:keyword | - | 影片订阅；关键词匹配番号、标题和已匹配资源名；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/actor-subscriptions` | `API Key/JWT` | query:page<br>query:page_size<br>query:keyword | - | 演员订阅；关键词匹配演员姓名或 ID；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/series-subscriptions` | `API Key/JWT` | query:page<br>query:page_size | - | 系列订阅；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/collection-subscriptions` | `API Key/JWT` | query:kind<br>query:page<br>query:page_size | - | 片商、清单、番号或导演聚合订阅；不带分页参数时保持数组兼容 |
| GET | `/api/v1/javdb/subscriptions/completed` | `API Key/JWT` | query:page<br>query:page_size<br>query:keyword | - | 已完成订阅；关键词匹配番号、标题和已匹配资源名 |
| POST | `/api/v1/javdb/subscriptions/completed/batch-delete` | `API Key/JWT` | - | JavdbCompletedSubscriptionBatchDeleteForm<br><small>ids（至少 1 项，无 100 项上限）</small> | 删除所选完成归档；若父订阅仍在，后续检查可能重新发现影片 |
| GET | `/api/v1/javdb/subscriptions/blacklist` | `API Key/JWT` | query:page<br>query:page_size | - | 番号、类别与文件名黑名单 |
| POST | `/api/v1/javdb/subscriptions/blacklist` | `API Key/JWT` | - | JavdbSubscriptionBlacklistForm<br><small>type, numbers, reason</small> | 添加番号、类别或文件名黑名单 |
| POST | `/api/v1/javdb/subscriptions/blacklist/test` | `API Key/JWT` | - | JavdbSubscriptionBlacklistTestForm<br><small>type, numbers, category_keywords</small> | 测试番号/类别/文件名黑名单；类别测试需 JavDB 登录 |
| PUT | `/api/v1/javdb/subscriptions/blacklist/{blacklist_id}` | `API Key/JWT` | path:blacklist_id | JavdbSubscriptionBlacklistForm<br><small>type, numbers, reason</small> | 更新番号、类别或文件名黑名单 |
| DELETE | `/api/v1/javdb/subscriptions/blacklist/{blacklist_id}` | `API Key/JWT` | path:blacklist_id | - | 删除番号、类别或文件名黑名单 |
| POST | `/api/v1/javdb/actor-subscriptions` | `API Key/JWT` | - | JavdbActorSubscriptionForm | 创建演员订阅 |
| POST | `/api/v1/javdb/series-subscriptions` | `API Key/JWT` | - | JavdbSeriesSubscriptionForm | 创建系列订阅 |
| POST | `/api/v1/javdb/collection-subscriptions` | `API Key/JWT` | - | JavdbCollectionSubscriptionForm | 创建片商、清单、番号或导演订阅 |
| PUT | `/api/v1/javdb/actor-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | JavdbActorSubscriptionForm | 更新演员订阅 |
| PUT | `/api/v1/javdb/series-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | JavdbSeriesSubscriptionForm | 更新系列订阅 |
| PUT | `/api/v1/javdb/collection-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | JavdbCollectionSubscriptionForm | 更新聚合订阅 |
| DELETE | `/api/v1/javdb/actor-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | - | 删除演员订阅 |
| DELETE | `/api/v1/javdb/series-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | - | 删除系列订阅 |
| DELETE | `/api/v1/javdb/collection-subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | - | 删除聚合订阅 |
| POST | `/api/v1/javdb/actor-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id | - | 归档明确归属的影片，移除演员父订阅并停止发现 |
| POST | `/api/v1/javdb/series-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id | - | 归档明确归属的影片，移除系列父订阅并停止发现 |
| POST | `/api/v1/javdb/collection-subscriptions/{subscription_id}/complete` | `API Key/JWT` | path:subscription_id | - | 归档明确归属的影片，移除片商/导演/清单/番号父订阅并停止发现 |
| POST | `/api/v1/javdb/actor-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id | - | 匿名发现演员作品并匹配本地资源；有效登录时可查询启用的在线来源 |
| POST | `/api/v1/javdb/series-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id | - | 立即检查系列订阅；需 JavDB 登录 |
| POST | `/api/v1/javdb/collection-subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id | - | 立即检查片商、清单、番号或导演订阅；需 JavDB 登录 |
| GET | `/api/v1/javdb/subscriptions/default-rule` | `API Key/JWT` | - | - | 读取订阅默认资源规则 |
| PUT | `/api/v1/javdb/subscriptions/default-rule` | `API Key/JWT` | - | JavdbSubscriptionDefaultRuleForm | 保存订阅默认资源规则 |
| GET | `/api/v1/javdb/subscriptions/resource-priority` | `API Key/JWT` | - | - | 读取订阅资源来源优先级及独立开关；未配置时返回默认顺序、全部开启 |
| PUT | `/api/v1/javdb/subscriptions/resource-priority` | `API Key/JWT` | - | JavdbSubscriptionResourcePriorityForm | 保存订阅资源来源优先级及独立开关 |
| GET | `/api/v1/javdb/subscriptions/ranking` | `API Key/JWT` | - | - | 读取排行榜自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/ranking` | `API Key/JWT` | - | JavdbRankingSubscriptionForm | 保存排行榜自动订阅配置 |
| GET | `/api/v1/javdb/subscriptions/new-magnets` | `API Key/JWT` | - | - | 读取新种自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/new-magnets` | `API Key/JWT` | - | JavdbNewMagnetsSubscriptionForm | 保存新种自动订阅并重载计划 |
| GET | `/api/v1/javdb/subscriptions/top250` | `API Key/JWT` | - | - | 读取 TOP 250 自动订阅配置 |
| PUT | `/api/v1/javdb/subscriptions/top250` | `API Key/JWT` | - | JavdbTop250SubscriptionForm | 保存 TOP 250 自动订阅配置 |
| POST | `/api/v1/javdb/subscriptions` | `API Key/JWT` | - | JavdbSubscriptionForm | 创建影片订阅 |
| POST | `/api/v1/javdb/subscriptions/share/export` | `API Key/JWT` | - | JavdbSubscriptionShareOptions | 导出 AVDBSHARE 分享码 |
| POST | `/api/v1/javdb/subscriptions/share/analyze` | `API Key/JWT` | - | JavdbSubscriptionShareTextForm | 分析 AVDBSHARE 或 DBO 分享码 |
| POST | `/api/v1/javdb/subscriptions/share/import` | `API Key/JWT` | - | JavdbSubscriptionShareImportForm | 预览后导入订阅分享码 |
| POST | `/api/v1/javdb/subscriptions/sync` | `API Key/JWT` | - | - | 同步 JavDB 想看；需 JavDB 登录 |
| POST | `/api/v1/javdb/subscriptions/check-all` | `API Key/JWT` | query:kind=movie | - | 检查指定类型全部订阅；movie/actor 支持无登录本地匹配，其他类型需要登录 |
| POST | `/api/v1/javdb/subscriptions/batch` | `API Key/JWT` | - | JavdbSubscriptionBatchActionForm<br><small>kind, action, ids</small> | 批量启用、暂停、删除影片/演员订阅；影片还支持标记完成 |
| POST | `/api/v1/javdb/subscriptions/check-tasks` | `API Key/JWT` | query:kind=movie<br>query:subscription_id | - | 启动后台订阅检查任务 |
| GET | `/api/v1/javdb/subscriptions/check-tasks` | `API Key/JWT` | - | - | 读取运行中的订阅检查任务及进度 |
| GET | `/api/v1/javdb/subscriptions/check-tasks/closed` | `API Key/JWT` | - | - | 读取已关闭的订阅检查任务面板状态 |
| DELETE | `/api/v1/javdb/subscriptions/check-tasks/closed` | `API Key/JWT` | - | - | 重新打开最近关闭的任务面板 |
| GET | `/api/v1/javdb/subscriptions/check-tasks/{task_id}` | `API Key/JWT` | path:task_id | - | 读取单个订阅检查任务 |
| POST | `/api/v1/javdb/subscriptions/check-tasks/{task_id}/close` | `API Key/JWT` | path:task_id | - | 关闭任务面板但不停止运行中的任务 |
| POST | `/api/v1/javdb/subscriptions/check-tasks/{task_id}/stop` | `API Key/JWT` | path:task_id | - | 协作式停止订阅检查任务 |
| PUT | `/api/v1/javdb/subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | JavdbSubscriptionForm | 更新影片订阅 |
| DELETE | `/api/v1/javdb/subscriptions/{subscription_id}` | `API Key/JWT` | path:subscription_id | - | 删除影片订阅 |
| POST | `/api/v1/javdb/subscriptions/{subscription_id}/check` | `API Key/JWT` | path:subscription_id | - | 立即检查影片订阅；支持无登录本地匹配 |
| GET | `/api/v1/javdb/search/actors/local` | `API Key/JWT` | query:q*<br>query:page=1<br>query:limit=24 | - | 在本地按演员姓名或别名查找已有页面 ID 的演员，无需 JavDB 登录 |
| GET | `/api/v1/javdb/search` | `API Key/JWT` | query:q*<br>query:type=movie<br>query:movie_type=all<br>query:movie_filter_by=all<br>query:movie_sort_by=relevance<br>query:page=1<br>query:limit=24 | - | 搜索影片、番号、演员、系列、片商、导演、清单或标签；影片/标签结果可用 `all`、`magnets`、`can_play`、`subtitle` 筛选，需 JavDB 登录 |
| GET | `/api/v1/javdb/tags` | `API Key/JWT` | query:type=all<br>query:include_main=false | - | 读取在线标签 |
| GET | `/api/v1/javdb/actors` | `API Key/JWT` | query:type=0<br>query:page=1<br>query:limit=50 | - | 按有码、无码或欧美分类读取演员列表；需 JavDB 登录 |
| GET | `/api/v1/javdb/actors/recommend` | `API Key/JWT` | - | - | 读取推荐、新人、月榜和 FANZA(DMM) 演员；需 JavDB 登录 |
| GET | `/api/v1/javdb/actors/{actor_id}` | `API Key/JWT` | path:actor_id | - | 演员详情与关联作品 |
| GET | `/api/v1/javdb/actors/{actor_id}/mapping-biography` | `API Key/JWT` | path:actor_id<br>query:names<br>query:tmdb_id | - | JavDB 演员缺少资料时，按演员映射名称/TMDB ID 读取补充简介 |
| GET | `/api/v1/javdb/series/{series_id}` | `API Key/JWT` | path:series_id | - | 系列详情与关联作品 |
| GET | `/api/v1/javdb/codes/{code_id}` | `API Key/JWT` | path:code_id | - | 番号详情 |
| GET | `/api/v1/javdb/makers/{maker_id}` | `API Key/JWT` | path:maker_id | - | 片商详情 |
| GET | `/api/v1/javdb/directors/{director_id}` | `API Key/JWT` | path:director_id | - | 导演详情与关联作品 |
| POST | `/api/v1/javdb/actors/{actor_id}/collection` | `API Key/JWT` | path:actor_id | JavdbActorCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏演员；需 JavDB 登录 |
| POST | `/api/v1/javdb/codes/{code_id}/collection` | `API Key/JWT` | path:code_id | JavdbCodeCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏番号；需 JavDB 登录 |
| POST | `/api/v1/javdb/makers/{maker_id}/collection` | `API Key/JWT` | path:maker_id | JavdbMakerCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏片商；需 JavDB 登录 |
| POST | `/api/v1/javdb/series/{series_id}/collection` | `API Key/JWT` | path:series_id | JavdbSeriesCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏系列；需 JavDB 登录 |
| POST | `/api/v1/javdb/directors/{director_id}/collection` | `API Key/JWT` | path:director_id | JavdbDirectorCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏导演；需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/latest` | `API Key/JWT` | query:type=all<br>query:filter_by=all<br>query:sort_by=update<br>query:order_by=desc<br>query:page=1<br>query:limit=24 | - | 最新影片列表 |
| GET | `/api/v1/javdb/rankings` | `API Key/JWT` | query:type=0<br>query:period=daily | - | 日/周/月排行榜 |
| GET | `/api/v1/javdb/movies/tags` | `API Key/JWT` | query:tag_id<br>query:tag_ids<br>query:main_filter=all<br>query:movie_filter_by=all<br>query:actor_id<br>query:list_id<br>query:code_id<br>query:series_id<br>query:series_type<br>query:maker_id<br>query:director_id<br>query:publisher_id<br>query:mcps<br>query:year<br>query:duration<br>query:month<br>query:type=all<br>query:sort_by=release<br>query:order_by=desc<br>query:page=1<br>query:limit=24 | - | 按分类/标签、演员、清单、导演等条件筛选影片；资源筛选可选 `all`、`magnets`、`can_play`、`subtitle`，排序可用 `release`、`score`、`hit`、`want_watch_count`、`watched_count` |
| GET | `/api/v1/javdb/rankings/playback` | `API Key/JWT` | query:filter_by=all<br>query:period=daily | - | 热播影片 |
| GET | `/api/v1/javdb/movies/recommend` | `API Key/JWT` | query:type<br>query:period | - | 推荐影片 |
| GET | `/api/v1/javdb/reviews/hotly` | `API Key/JWT` | query:period=daily | - | 热门评论/评测 |
| GET | `/api/v1/javdb/movies/top` | `API Key/JWT` | query:period<br>query:type=all<br>query:type_value<br>query:start_rank=1<br>query:ignore_watched=false<br>query:page=1<br>query:limit=50 | - | TOP 250；账户筛选需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/may-also-like` | `API Key/JWT` | query:movie_id* | - | 读取猜你喜欢，需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/{movie_id}/preview.m3u8` | `API Key/JWT` | path:movie_id | - | 获取预告片 HLS 播放清单 |
| GET | `/api/v1/javdb/movies/{movie_id}/play` | `API Key/JWT` | path:movie_id<br>query:source_id | - | 正片播放；需 JavDB 登录和上游权限 |
| GET | `/api/v1/javdb/preview/assets` | `API Key/JWT` | query:url*<br>query:movie_id* | - | 代理预览资源 |
| POST | `/api/v1/javdb/movies/{movie_id}/review` | `API Key/JWT` | path:movie_id | JavdbMovieReviewPayload<br><small>status, score, content</small> | 保存想看/看过、评分和评论；需 JavDB 登录 |
| DELETE | `/api/v1/javdb/movies/{movie_id}/review` | `API Key/JWT` | path:movie_id<br>query:review_id | - | 删除影片评论或观影状态；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_codes` | `API Key/JWT` | query:page=1<br>query:limit=48 | - | 当前用户收藏的番号；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_actors` | `API Key/JWT` | query:page=1<br>query:limit=60 | - | 当前用户收藏的演员；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_series` | `API Key/JWT` | query:page=1<br>query:limit=48 | - | 当前用户收藏的系列；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_makers` | `API Key/JWT` | query:page=1<br>query:limit=48 | - | 当前用户收藏的片商；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_directors` | `API Key/JWT` | query:page=1<br>query:limit=48 | - | 当前用户收藏的导演；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/collected_lists` | `API Key/JWT` | query:page=1<br>query:limit=48 | - | 当前用户收藏的清单；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/review_movies` | `API Key/JWT` | query:status=want_watch<br>query:type=0<br>query:sort_by=create<br>query:order_by=desc<br>query:page=1<br>query:limit=48 | - | 当前用户想看/看过列表；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/recent_viewed` | `API Key/JWT` | - | - | 当前用户最近浏览；需 JavDB 登录 |
| GET | `/api/v1/javdb/users/{user_id}/reviews` | `API Key/JWT` | path:user_id<br>query:page=1<br>query:limit=24<br>query:sort_by=latest | - | 读取指定 JavDB 用户的评论；可选 JavDB 会话 |
| GET | `/api/v1/javdb/lists/simple` | `API Key/JWT` | query:movie_id | - | 读取可加入的清单；需 JavDB 登录 |
| GET | `/api/v1/javdb/lists/related` | `API Key/JWT` | query:movie_id*<br>query:page=1<br>query:limit=15 | - | 读取影片相关清单 |
| GET | `/api/v1/javdb/lists/{list_id}` | `API Key/JWT` | path:list_id | - | 读取清单详情；需 JavDB 登录 |
| POST | `/api/v1/javdb/lists/{list_id}/collection` | `API Key/JWT` | path:list_id | JavdbListCollectionPayload<br><small>action=collect/uncollect</small> | 收藏或取消收藏清单；需 JavDB 登录 |
| POST | `/api/v1/javdb/lists/{list_id}/movie` | `API Key/JWT` | path:list_id | JavdbListMovieActionPayload<br><small>movie_id, action=add/remove</small> | 添加或移除清单影片；需 JavDB 登录 |
| GET | `/api/v1/javdb/movies/{movie_id}` | `API Key/JWT` | path:movie_id<br>query:from_rankings=false<br>query:fresh_score=false | - | 影片详情需 JavDB 登录，`fresh_score=true` 请求时跳过部分详情缓存/回退 |
| GET | `/api/v1/javdb/movies/{movie_id}/magnets` | `API Key/JWT` | path:movie_id<br>query:number | - | 读取在线磁链；可选 JavDB 会话 |
| POST | `/api/v1/javdb/movies/{movie_id}/comment-resources/sync` | `API Key/JWT` | path:movie_id | - | 提取评论区磁力/ED2K 资源 |
| GET | `/api/v1/javdb/movies/{movie_id}/comment-resources` | `API Key/JWT` | path:movie_id | - | 读取已提取的评论区资源 |
| GET | `/api/v1/javdb/movies/{movie_id}/reviews` | `API Key/JWT` | path:movie_id<br>query:page=1<br>query:limit=15 | - | 读取影片评论与相关清单 |

订阅列表接口的 `page`、`page_size` 均为可选，`page` 从 1 开始、`page_size` 范围为 1–100；不传分页参数时保留旧版数组响应，传入后返回 `items/page/page_size/total/total_pages/has_next` 等分页信息。影片订阅列表可用 `sort_by`、`sort_order` 选择排序。评论区资源提取通常先调用 `sync`，再读取对应的 GET 接口。

`GET /api/v1/javdb/movies/{movie_id}` 缺少简介时可返回顶层 `summary_fallback_pending=true`，表示已安排后台 Javtxt 查询；后续读取可获得补充简介，不再等待外站完成才返回基本详情。没有匹配、查询失败或未安排补充时不伪造简介。

`GET /api/v1/javdb/movies/{movie_id}/magnets` 仍保留磁力专用契约，不因本地 LTX 包含 ED2K 就将其塞入磁力响应。在线界面的磁力/ED2K 合并还读取 `GET /api/v1/articles/torrents?keyword=番号`，按完整番号及协议/hash 去重；自动订阅则直接读取包含两种协议的本地候选。

### TG 监控（32 条）

本组全部要求 **JWT**，不能仅使用访问令牌；监控个人账号的登录会话与 Telegram Bot Token 独立。`page` 从 1 开始，`page_size` 默认 20、范围 1–100。界面操作和安全边界见 [TG 监控](TG监控)。

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 | 说明 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/telegram-monitor` | `JWT` | - | - | 登录、启用、连接、限流状态及会话、下载器选项；不返回 API Hash 或授权会话 |
| PUT | `/api/v1/telegram-monitor/account` | `JWT` | - | AccountSettings | 保存应用凭据、手机号及结果通知开关 |
| PATCH | `/api/v1/telegram-monitor/enabled` | `JWT` | - | MonitorSwitch | 监控总开关，开启前必须已登录 |
| POST | `/api/v1/telegram-monitor/login/code` | `JWT` | - | AccountSettings（可选） | 请求验证码，返回 request_id |
| POST | `/api/v1/telegram-monitor/login/verify` | `JWT` | - | LoginCode | 提交验证码或两步验证密码 |
| POST | `/api/v1/telegram-monitor/logout` | `JWT` | - | LogoutOptions（可选） | 撤销授权并移除会话规则，按选项保留历史与去重 |
| POST | `/api/v1/telegram-monitor/logout/force` | `JWT` | - | LogoutOptions（可选） | 强制断开并清除本地账号和规则，按选项保留历史与去重；不撤销远端授权 |
| GET | `/api/v1/telegram-monitor/dialogs` | `JWT` | - | - | 读取当前账号可访问会话 |
| PUT | `/api/v1/telegram-monitor/channels` | `JWT` | - | ChannelRule | 创建或更新会话规则 |
| DELETE | `/api/v1/telegram-monitor/channels/{channel_id}` | `JWT` | path:channel_id | - | 移除规则并跳过关联待处理工作 |
| GET | `/api/v1/telegram-monitor/records` | `JWT` | query:page=1<br>query:page_size=20 | - | 下载处理记录 |
| DELETE | `/api/v1/telegram-monitor/records` | `JWT` | - | - | 清空全部可见处理历史，不取消后台任务 |
| POST | `/api/v1/telegram-monitor/records/{resource_id}/retry` | `JWT` | path:resource_id | - | 仅重试明确失败的下载提交 |
| GET | `/api/v1/telegram-monitor/resolutions` | `JWT` | query:page=1<br>query:page_size=20<br>query:status=all | - | 取链记录与各状态数量 |
| POST | `/api/v1/telegram-monitor/resolutions/retry` | `JWT` | - | ResolutionBatchRetry | 按异常、失败、待核实或超时筛选跨页重新取链 |
| DELETE | `/api/v1/telegram-monitor/resolutions` | `JWT` | - | - | 清空全部可见取链历史 |
| POST | `/api/v1/telegram-monitor/resolutions/{job_id}/retry` | `JWT` | path:job_id | ResolutionRetry，可省略 | 单条重新取链，保留已取得链接 |
| POST | `/api/v1/telegram-monitor/resolutions/{job_id}/dismiss` | `JWT` | path:job_id | - | 人工结束待核实请求，允许后续请求继续 |
| GET | `/api/v1/telegram-monitor/forwards` | `JWT` | query:page=1<br>query:page_size=20 | - | 发布记录 |
| DELETE | `/api/v1/telegram-monitor/forwards` | `JWT` | - | - | 清空全部可见发布历史，不删除目标消息 |
| POST | `/api/v1/telegram-monitor/forwards/{job_id}/retry` | `JWT` | path:job_id | - | 重试一条发布 |
| POST | `/api/v1/telegram-monitor/forwards/republish` | `JWT` | - | RepublishForwards | 按当前规则将已发布记录重新发送为新消息，保留旧消息 |
| POST | `/api/v1/telegram-monitor/channels/{channel_id}/export` | `JWT` | path:channel_id | LtxExportConfirmation | 将该会话已提取链接排队写入本地 LTX |
| GET | `/api/v1/telegram-monitor/channels/{channel_id}/export-issues` | `JWT` | path:channel_id<br>query:page=1<br>query:page_size=20 | - | 未精确匹配的单条导出资源 |
| POST | `/api/v1/telegram-monitor/channels/{channel_id}/export-issues` | `JWT` | path:channel_id | LtxResourceReview | 修正番号并导出，或删除并排除 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/auto-export` | `JWT` | path:channel_id | LtxAutoExport | 开关后续资源自动导出 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/ltx-source` | `JWT` | path:channel_id | LtxAutoExport | 确认/关闭 Jasna LTX 来源；关闭时同时关闭自动导出 |
| PATCH | `/api/v1/telegram-monitor/channels/{channel_id}/resource-source` | `JWT` | path:channel_id | ResourceSource | 确认 none / ltx / ltxjav 来源，单会话只选一个 |
| PATCH | `/api/v1/telegram-monitor/preferences` | `JWT` | - | MonitorPreferences | 独立保存通知及提取失败重试次数 |
| POST | `/api/v1/telegram-monitor/login/cancel` | `JWT` | - | LoginRequest | 取消当前登录请求 |
| POST | `/api/v1/telegram-monitor/login/qr` | `JWT` | - | AccountSettings | 开始扫码登录 |
| POST | `/api/v1/telegram-monitor/login/qr/status` | `JWT` | - | LoginRequest | 读取扫码状态；按响应继续两步验证 |

普通退出与强制退出都接受可选的 `LogoutOptions`；传 `{}` 或省略对象中的字段时，默认保留取链、发布、处理三类记录及对应去重信息，字段须为 JSON 布尔值。普通退出省略整个请求体也会保留；强制退出省略整个请求体时保留旧版全部清理语义，需要保留历史的客户端应明确发送 `{}` 或三项 `true`。强制退出可在限流或常规注销无法完成时使用，会取消旧账号工作并清除 API ID、API Hash、手机号、授权会话和规则；保留已导出资源、下载器任务和目标消息。取消保留处理记录时也会清除关联 TG 下载日志。退出时保留历史不会恢复已取消的待处理任务；强制退出后的 Telegram 服务端会话需另到设备管理撤销。账号重置期间的旧请求返回“原 TG 账号操作已取消，请重新登录”，调用方不应重放旧账号的写请求。

状态响应的会话对象新增 `source_pending`、`source_completed`、`source_failed`、`source_error`，用于单独报告原消息补全；跳过或失败不等同于 LTX 导出或目标发布失败。`GET .../export-issues` 返回的 `record_notices`、`record_notice_total` 说明无可逐条操作链接的历史警告，区别于 `items/total` 的真正待修正资源；不要仅依靠提示文字构造导出写入。

### R18 数据库与 OTA（9 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/r18/dump/status` | `JWT` | - | - |
| POST | `/api/v1/r18/dump/import` | `JWT` | - | - |
| POST | `/api/v1/r18/dump/import-manual` | `JWT` | - | R18 全量数据库上传表单<br><small>file: `.sql.gz` 或 `.gz`</small> |
| GET | `/api/v1/r18/update-source` | `JWT` | - | - |
| POST | `/api/v1/r18/update-source/check` | `JWT` | - | - |
| POST | `/api/v1/r18/update-source/apply` | `JWT` | - | - |
| POST | `/api/v1/r18/dump/clear` | `JWT` | - | - |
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

### 下载记录（4 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/download-log/search` | `JWT` | - | DownloadLogFilter<br><small>page, page_size, start_date, end_date, keyword, resource_types, downloader, source, website, section, status</small> |
| GET | `/api/v1/download-log/options` | `JWT` | - | - |
| GET | `/api/v1/download-log/state` | `JWT` | - | - |
| POST | `/api/v1/download-log/{log_id}/retry` | `JWT` | path:log_id | - |

### 统计（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/stats` | `API Key/JWT` | - | - |

### 图片代理（9 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/img-proxy/` | `公开` | query:url*<br>query:referer<br>query:mode<br>query:w<br>query:q<br>query:fmt<br>query:cover_all=false<br>query:javdb_image_policy | - |
| GET | `/api/v1/img-proxy/bing-wallpaper` | `公开` | - | - |
| POST | `/api/v1/img-proxy/cache/clear` | `公开` | - | - |
| GET | `/api/v1/img-proxy/cache/items` | `公开` | query:min_bytes=0<br>query:limit=100 | - |
| GET | `/api/v1/img-proxy/cache/stats` | `公开` | - | - |
| GET | `/api/v1/img-proxy/telegram/{cache_key}` | `公开` | path:cache_key | - |
| GET | `/api/v1/img-proxy/cache/{cache_key}` | `公开` | path:cache_key | - |
| GET | `/api/v1/img-proxy/login-posters` | `公开` | - | - |
| GET | `/api/v1/img-proxy/login-posters/{poster_key}` | `公开` | path:poster_key | - |

### Emby 导航（1 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/emby/link` | `API Key/JWT` | query:target* | - |

### Webhook（13 条）

| 方法 | 路径 | 鉴权 | Path/Query | 请求体 |
| --- | --- | --- | --- | --- |
| POST | `/api/webhook/emby` | `Webhook` | - | Emby 事件数据 |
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
| POST | `/api/webhook/telegram` | `Webhook` | - | Telegram 更新数据 |

### 图片响应头

以下六个图片路径还支持 `HEAD`，可以查询状态码、内容类型等响应头。同一路径的鉴权及查询参数见对应的 `GET` 行。

| 方法 | 路径 | 鉴权 |
| --- | --- | --- |
| HEAD | `/api/v1/actors/{actor_id}/image` | `公开` |
| HEAD | `/api/v1/articles/javdb-gallery/image` | `API Key/JWT` |
| HEAD | `/api/v1/articles/r18-gallery/image` | `API Key/JWT` |
| HEAD | `/api/v1/articles/r18-gallery/still` | `API Key/JWT` |
| HEAD | `/api/v1/articles/{tid}/cover` | `API Key/JWT` |
| HEAD | `/api/v1/articles/{tid}/image` | `API Key/JWT` |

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

### ActorMissingAvatarCompletionPayload（`ActorMissingAvatarCompletionPayload`）

用于启动无头像演员后台补全；接口会先取得当前全部无头像演员快照，不受网页当前分页限制。必须至少选择头像、TMDB ID 或简介中的一项；选择补全头像时至少提供一个头像源。

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `fetch_avatar` | boolean | 否 | `true` |
| `update_tmdb_id` | boolean | 否 | `true` |
| `fetch_bio` | boolean | 否 | `true` |
| `avatar_sources` | string[]，值为 `tmdb` 或 `gfriends` | 否 | |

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

X1080X 增量/按页任务支持 `page_mode: "archiver" | "normal"`，省略为 `archiver`；失败重试 `retry_failed_tid_list` 在网站为 X1080X 时也支持该字段。`vip` 默认 `false`。非 VIP 的 `normal` 使用六小时访问窗口，保存时要求 Cron 最大重复间隔（包括跨日）不超过五小时；`vip=true` 时按实际账号权限采集，不采用六小时窗口及五小时间隔上限。普通最小间隔限制仍适用，非 VIP 普通网页后台使用 UTC。导出的普通网页失败重试 JSON 保留该方式和原版块分组，过期资源只计跳过。参数及边界见 [任务计划](任务计划#x1080x-抓取方式)。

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

以下模型用于 [JavDB 在线资源与订阅](#javdb-在线资源与订阅106-条) 接口。没有特别说明时，JSON 使用 `application/json`；字段名和枚举值与当前后端保持一致。

#### JavdbLoginPayload

| 字段 | 类型 | 必填 | 默认值 |
| --- | --- | --- | --- |
| `username` | string | 是 | |
| `password` | string | 是 | |
| `captcha_key` | string | 是 | |
| `captcha` | string | 是 | |

先调用 `/api/v1/javdb/account/login/captcha` 获取 `captcha_key` 和图片，填写图片中的验证码后提交登录。图片为 `data:` URL。验证码无效或过期时，需要重新获取验证码再提交。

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

- Emby 将事件发送到 `POST /api/webhook/emby`。服务端校验配置的 Webhook 密钥，也接受有效的 Avdb API Key 或登录 JWT。密钥与局域网例外设置见 [Emby 的 Webhook 安全设置](设置-Emby#webhook-安全设置)。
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

升级后若接口变化，请检查实例的 `/openapi.json`、访问令牌页面的动态开放接口列表和本页。

[← 返回首页](Home) · [访问令牌](访问令牌) · [设置 → Emby](设置-Emby)
