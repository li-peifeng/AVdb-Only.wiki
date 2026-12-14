# Magic Tools 插件接口参考

以下接口由 **Emby 服务器**上的 Magic Tools `2026.12.12.236` 提供。使用部署实例的 Emby 地址和该服务器认可的身份。Avdb 服务地址与 API Key、NGi 专用联动密钥均在插件设置中单独配置。[插件设置](Emby插件#第一次配置) · [Avdb 应用 API](API接口)

## 网页和客户端

| 方法 | 路径 | 权限与返回 |
| --- | --- | --- |
| GET | `/Plugins/AvdbMagicTools/Client/Config` | 登录 Emby。返回插件版本、客户端协议版本、当前账户可用的功能及显示参数。 |
| GET | `/Plugins/AvdbMagicTools/Client/Script` | 登录 Emby。为使用此入口的客户端提供网页脚本。 |
| GET | `/magictools/static/magic-tools.js` | 公开静态脚本。用户登录后，脚本用当前 Emby 身份读取功能配置。 |
| GET | `/Plugins/AvdbMagicTools/Client/ActorStills` | 登录 Emby。用查询参数 `Name` 指定演员完整姓名，返回匹配名、来源及写真列表。 |
| GET | `/magictools/resource/actor-still` | 网页图片资源。使用写真列表生成的地址，插件校验图源并通过 Emby 同源地址提供图片。 |
| GET | `/Plugins/AvdbMagicTools/Client/ActorStillsImage` | 已部署的旧客户端使用的写真图片入口，沿用相同来源校验。 |
| GET | `/Plugins/AvdbMagicTools/Items/{ItemId}/ExtraFanart` | 登录 Emby。核对项目可见性和插件媒体库范围，返回附加背景图索引和图片标记。开启相应图片功能时，访问可触发后台补图，`Pending` 表示仍在处理。 |
| GET | `/Plugins/AvdbMagicTools/Items/{ItemId}/JavdbRating` | 登录 Emby。可为当前用户可见的视频启动评分同步，返回 `Number`、`CommunityRating`、`Pending`、`Updated` 和 `Reason`。 |

网页遇到 `Pending` 时会再次检查结果。`JavdbRating` 若返回 `feature_disabled`，检查「主题 & UI → 启用 JavDB 评分同步」。`provider_number_missing` 表示作品番号无法确认，`avdb_not_configured` 表示缺少有效的 Avdb 服务连接。

## 管理员联动

| 方法 | 路径 | 输入与用途 |
| --- | --- | --- |
| POST | `/Plugins/AvdbMagicTools/Items/AdditionalParts/Ids` | 提供至少一个有效媒体库 ID 的 `LibraryIds`，可加正整数 `PersonIds`。返回该范围内附加分段去重后的数字 `ItemIds`。 |
| POST | `/Plugins/AvdbMagicTools/Items/StrmOriginalSizes` | `ItemIds` 接受 1–500 个数字 ID 或 GUID。返回各项目可验证的原片大小和状态。 |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/NgiScrape` | 传 Emby 视频项目 ID。服务器解析主视频及已登记分段、映射路径后提交 NGi。读取 `Accepted`、`Message` 判断受理结果。 |
| POST | `/Plugins/AvdbMagicTools/Items/{ItemId}/TransferPerson` | 提供 `SourcePersonIds` 和 `TargetPersonId`，在指定作品中转移同名人物的出演关联。查看 `Changed`、`Verified` 及写回后的关联状态。 |
| POST | `/Plugins/AvdbMagicTools/Items/{ItemId}/TransferActorAlias` | 转移不同艺名时提供 `SourceNames`、`TargetPersonId`、`TargetName` 和 `ExpectedCredits`。操作前核对原署名，完成后复核其他演员、角色及目标署名。 |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/DeletePerson` | 仅接受一个实际的 Emby 人物项目，成功后移除人物记录。媒体源文件保留。 |
| GET | `/Plugins/AvdbMagicTools/Items/{Id}/DeepDelete` | 「深度删除」已开启并设置允许目录时，预览要删除的文件。返回 `Files` 和该清单的 `Revision`。 |
| POST | `/Plugins/AvdbMagicTools/Items/{Id}/DeepDelete` | 管理员核对并确认预览清单后提交其 `Revision`。响应的 `DeletedFiles` 和 `Message` 说明已完成的操作或中止原因。 |

### STRM 结果怎么读

相同项目 ID 会合并。每个作品的 `FileSizes` 使用字节，多个版本分别取值、去重并从小到大排序。如果要查一组分段，使用对应分段各自的项目 ID。NFO 中可确认唯一番号时才填入 `Number`。找不到有效大小时查看 `Status`。Avdb 的入库标记使用媒体库内番号。[原片校验及状态表](Emby插件#strm-原片大小接口)

### 处理写入结果

如需仅凭番号获取影片资料，请直接向 NGi 的网页端口发送 `POST /api/integrations/metadata/scrape`，使用 NGi 单独生成的番号刮削密钥。插件的 `NgiScrape` 接口接收 Emby 项目 ID，用于提交文件任务。[NGi 番号刮削 API（PRO）](https://github.com/li-peifeng/NGi/wiki/番号刮削API)

NGi 返回已受理后，可到 NGi 的手动任务和刮削记录查看完成情况。连接超时或返回值无法确认时，先查已创建的任务。演员合并遇到署名变化时，回到演员管理重新检测，读取最新人物和作品后再操作。深度删除清单发生变化时需重新预览并确认，再核对实际删除结果。[NGi 刮削联动](Emby插件#ngi-刮削联动) · [演员管理](演员管理) · [深度删除](Emby插件#深度删除)
