# Magic Tools 插件接口参考

本页列出 **Magic Tools `2026.12.23.237`** 在 **Emby 服务器**上提供的 16 个主要接口，以及 1 条供旧版客户端使用的刮削兼容路径。Avdb 应用接口见 [Avdb API](API接口)，直接向 Yori 提交任务或查询番号见 [Yori API](https://github.com/li-peifeng/Yori/wiki/API接口)。

[网页和客户端](#网页和客户端) · [管理员联动](#管理员联动) · [Yori 刮削](#yori-刮削请求与结果) · [STRM 示例](#strm-结果怎么读) · [人物转移](#人物转移请求体) · [删除与提交结果](#处理写入结果)

## 调用约定

- 表中路径接在 **Emby API 基础地址**后。如果部署使用 `/emby` 或反向代理前缀，把它保留在基础地址中。请勿追加 Emby Web 的 `/web/index.html`。
- 标注「登录」的接口使用当前 Emby 会话，例如请求头 `X-Emby-Token: <Emby 用户令牌>`。管理员接口需有 Emby 管理权限。插件访问 Avdb 或 Yori 所需的密钥在 [插件设置](Emby插件#第一次配置) 中填写，无需由客户端转发。
- 将 `{Id}` 或 `{ItemId}` 整段替换为对应 Emby 项目的数字 ID 或 GUID。人物转移请求体内的人物 ID 必须是正整数。提交 JSON 时设置 `Content-Type: application/json`，查询字符串中的姓名、路径应进行 URL 编码。

例如，设置环境变量 `EMBY_BASE_URL` 和 `EMBY_TOKEN` 后，可先读取当前用户的功能配置。

```bash
curl -fsS -H "X-Emby-Token: $EMBY_TOKEN" \
  "${EMBY_BASE_URL%/}/Plugins/AvdbMagicTools/Client/Config"
```

检查 `PluginVersion` 确认 Emby 实际加载的版本。`Enabled: true` 仅表示插件已加载。自 `2026.12.23.237` 起，当前用户为管理员且已启用「使用 Yori 刮削」菜单时，`Features.YoriScrape` 为 `true`。此查询不会连接 Yori 或检验密钥。

## 网页和客户端

| 方法 | 路径 | 权限及输入 | 返回与用途 |
| --- | --- | --- | --- |
| GET | `/Plugins/AvdbMagicTools/Client/Config` | 登录，无参数 | JSON 含 `Enabled`、`PluginVersion`、`ClientApiVersion`、`MinLoaderVersion`，以及当前账户的功能开关 `Features` 和显示设置 `Settings`。 |
| GET | `/Plugins/AvdbMagicTools/Client/Script` | 登录，无参数 | 兼容旧客户端的功能脚本，类型为 `application/javascript`。 |
| GET | `/magictools/static/magic-tools.js` | 公开，无参数 | 当前网页的完整静态脚本，类型为 `application/javascript`。脚本在用户登录后读取功能配置。 |
| GET | `/Plugins/AvdbMagicTools/Client/ActorStills` | 登录，查询参数 `Name` 必填，使用 Emby 人物的完整姓名 | `MatchedName` 为命中名，`Source` 为来源或状态，`Items[]` 含 `Thumbnail`、`Original` 和可为空的 `Width`、`Height`。 |
| GET | `/magictools/resource/actor-still` | 公开，查询参数 `Path` 必填，使用写真列表生成的地址 | 插件校验图源并返回图片文件。直接使用上一步的 `Thumbnail` 或 `Original` 即可，地址中已包含编码后的 `Path`。 |
| GET | `/Plugins/AvdbMagicTools/Client/ActorStillsImage` | 公开，查询参数 `Path` 必填 | 旧客户端兼容入口，执行相同的图源校验并返回图片文件。 |
| GET | `/Plugins/AvdbMagicTools/Items/{ItemId}/ExtraFanart` | 登录，路径填可见的媒体项目 ID | 返回 `ItemId`、`Images[]` 中的 `ImageIndex` 和 `ImageTag`，以及 `Pending`。开启补图后，读取可能触发后台写入图片。 |
| GET | `/Plugins/AvdbMagicTools/Items/{ItemId}/JavdbRating` | 登录，路径填可见的视频项目 ID | 可启动评分同步，返回 `ItemId`、`Number`、`CommunityRating`、`Pending`、`Updated` 和 `Reason`。 |

- 写真列表为空时检查 `Source`。`invalid-request` 表示缺少姓名，`disabled` 表示 Avdb 地址未配置或无效，`empty` 表示未找到可用图片，`error` 表示取图索引失败。
- 读取剧照时，项目不存在或当前用户不可见均可能显示找不到项目。剧照功能关闭、媒体库未选中或项目不是视频时，`Images` 可能为空。
- `Pending` 为真时可稍后再查。`Updated` 为真时可刷新 Emby 详情。评分为空时保留原显示值。若 `Reason` 为 `feature_disabled`，检查「主题 & UI → 启用 JavDB 评分同步」。`provider_number_missing` 表示作品番号无法确认，`avdb_not_configured` 表示缺少有效的 Avdb 服务连接。

## 管理员联动

下表 8 个接口均需 Emby 管理员权限。路径参数以外的字段放在 JSON 请求体中。

| 方法 | 路径 | 输入 | 返回与用途 |
| --- | --- | --- | --- |
| POST | `/Plugins/AvdbMagicTools/Items/AdditionalParts/Ids` | `LibraryIds` 为至少含一个有效媒体库 ID 的字符串数组，可填数字 ID 或 GUID。`PersonIds` 为可选的正整数数组 | 返回附加分段去重后的数字 `ItemIds`。`PersonIds` 省略或为空时扫描所选媒体库全部附加分段。 |
| POST | `/Plugins/AvdbMagicTools/Items/StrmOriginalSizes` | `ItemIds` 为 1–500 个数字 ID 或 GUID 构成的字符串数组 | 返回 `Version` 和逐项大小、番号及状态 `Items`。[结果说明](#strm-结果怎么读) |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/YoriScrape` | 路径填单个 Emby 视频 ID，无需请求体 | 服务器解析主视频及已登记分段、映射路径后提交 Yori。读取 `Accepted`、`Message` 判断受理结果。 |
| POST | `/Plugins/AvdbMagicTools/Items/{ItemId}/TransferPerson` | 路径填作品 ID。必填 `SourcePersonIds` 和 `TargetPersonId` | 转移同名人物关联，返回 `Changed`、`Verified` 及写回后的关联状态。[请求示例](#人物转移请求体) |
| POST | `/Plugins/AvdbMagicTools/Items/{ItemId}/TransferActorAlias` | 路径填作品 ID。必填 `SourceNames`、`TargetPersonId`、`TargetName` 和 `ExpectedCredits` | 核对原署名后转移不同艺名，返回字段与 `TransferPerson` 相同。[请求示例](#人物转移请求体) |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/DeletePerson` | 路径填单个 Emby 人物 ID，无需请求体 | 删除指定人物记录，成功时无响应正文，保留媒体源文件。 |
| GET | `/Plugins/AvdbMagicTools/Items/{Id}/DeepDelete` | 路径填允许删除的 STRM 或软链接视频 ID | 预览待删除文件列表 `Files` 和对应的 `Revision`。须已启用深度删除且原片位于允许目录内。 |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/DeepDelete` | 同一视频 ID，并提交已确认预览的 `Revision` 字符串 | **实际删除文件**。读取 `DeletedFiles` 和 `Message` 确认已删除文件及中止原因。 |

### Yori 刮削请求与结果

| 调用方向 | 接口 | 身份与请求数据 |
| --- | --- | --- |
| 客户端 → Emby | `POST /Plugins/AvdbMagicTools/Items/{Id}/YoriScrape` | 使用 Emby 管理员令牌，路径中填一个视频项目 ID。无需请求体或 Yori 密钥。 |
| Emby 插件 → Yori 网页服务 | `POST /api/integrations/emby/scrape` | 插件自动使用配置的 Yori 密钥发送 Bearer 请求。单文件提交 `path`，同一影片的多个分集一起提交 `paths`。 |

使用插件时，客户端只需发起第一行的请求。Emby Web 多选不同影片会按项目 ID 分别调用，最多同时提交 3 项。自行调用第二行接口时，请按 [Yori 联动 API](https://github.com/li-peifeng/Yori/wiki/Emby与Magic-Tools联动刮削#9-专用提交-api) 配置权限和路径。

Yori 返回 HTTP `202` 且响应中 `accepted` 为 `true` 时，插件才向客户端返回 `Accepted: true`。这表示已创建手动任务。若 `Accepted` 为 `false`，先查看 `Message`。连接超时或返回内容无效时，先查 Yori 手动任务，再决定是否重试。

**旧客户端兼容**　`POST /Plugins/AvdbMagicTools/Items/{Id}/NgiScrape` 仍由相同的管理员接口处理。新客户端使用 `YoriScrape`，不要向两条路径重复提交。

### STRM 结果怎么读

用管理员身份查询两个项目时，请将示例 ID 换为目标 Emby 服务器中的项目 ID。

```bash
curl -fsS -H "X-Emby-Token: $EMBY_TOKEN" -H 'Content-Type: application/json' \
  --data '{"ItemIds":["123","456"]}' \
  "${EMBY_BASE_URL%/}/Plugins/AvdbMagicTools/Items/StrmOriginalSizes"
```

返回 `Version: 1` 和 `Items`。相同项目 ID 会合并。用 `ItemId` 对照输入，`FileSizes` 使用字节，多个版本分别取值、去重并从小到大排序。如果要查一组分段，使用对应分段各自的项目 ID。NFO 中可确认唯一番号时才填入 `Number`。找不到有效大小时查看 `Status`。Avdb 的入库标记使用媒体库内番号。[原片校验及状态表](Emby插件#strm-原片大小接口)

### 人物转移请求体

以下 ID 和姓名仅示意数据结构。两个接口都会写入作品署名，请先核对作品、全部来源人物及要保留的目标人物。至少需要一个来源，目标 ID 不能出现在来源中。

同名人物使用 `TransferPerson`，`SourcePersonIds` 为正整数数组。

```json
{"SourcePersonIds":[101,102],"TargetPersonId":103}
```

不同艺名使用 `TransferActorAlias`。`SourceNames` 按来源人物 ID 对应当前姓名，`TargetName` 填目标人物当前姓名。`ExpectedCredits` 提交该作品操作前的完整署名列表，含每项的 ID、姓名、类型和角色。下例假设该片原有一位演员和一位导演。

```json
{
  "SourceNames": {"101": "旧艺名"},
  "TargetPersonId": 103,
  "TargetName": "新艺名",
  "ExpectedCredits": [
    {"Id": 101, "Name": "旧艺名", "Type": "Actor", "Role": ""},
    {"Id": 202, "Name": "导演甲", "Type": "Director", "Role": ""}
  ]
}
```

结果中 `ItemId`、`SourcePersonIds`、`TargetPersonId` 标明操作范围，`SourcePersonName` 和 `TargetPersonName` 分别为首个来源和目标的姓名。`SourceRelationsBefore` 和 `TargetRelationsBefore` 是操作前的关联数。`Changed` 表示是否改动，`Verified` 表示是否已复核，`SourcePresentAfter` 和 `TargetPresentAfter` 表示写回后对应关联是否仍存在。遇到署名变化时，请回到[演员管理](演员管理)重新检测后再操作。

### 处理写入结果

- **Yori 刮削**　根据[受理结果](#yori-刮削请求与结果)在 Yori 的「手动任务」和「刮削记录」中查看进度。需要排查地址、授权或路径映射时，见 [Yori 刮削联动](Emby插件#yori-刮削联动)。
- **仅凭番号查询**　向 Yori 网页端口发送 `POST /api/integrations/metadata/scrape`，使用有「番号刮削」权限的 Yori API Key 或已有的番号专用密钥。[Yori 番号刮削 API（PRO）](https://github.com/li-peifeng/Yori/wiki/番号刮削API)
- **深度删除**　先用 GET 预览并逐个确认文件，再用 POST 提交同一项目的 `Revision`。清单变化时需重新预览。执行中止时可能已有文件被删除，请核对 `DeletedFiles`、`Message` 和 Emby 日志，避免直接重复提交。[深度删除](Emby插件#深度删除)
