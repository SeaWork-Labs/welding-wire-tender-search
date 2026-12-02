# 运行与验收说明

## 实际入口与前提
- 本包为独立 Skill，不是插件或专家；目标平台需要支持技能加载、Python 3 标准库脚本执行、HTTPS联网和安全凭据配置。这些前提未在 SkillHub/WorkBuddy 实机确认。
- 在 Skill 根目录执行 `python scripts/query_bid.py --help`。只有获用户授权时才发出真实请求；制作本包不读取真实密钥、不消耗API额度。
- 已核实定义来自 [bbiao-api-contract-v1.112.md](bbiao-api-contract-v1.112.md)，来源文件版本与SHA256已复核；它不保证线上当前版本、账户权限和响应口径。
- `BBIAO_API_KEY` 从进程环境读取；`BBIAO_SERVER_URL` 默认 `https://gate.gov-bid.com`。自定义HTTPS域名必须经用户确认并用 `--allow-server-host` 放行。禁止重定向传播密钥。
- `--dry-run` 只输出请求计划，不读取密钥、不联网；计划不是查询结果。

## 输入输出与预算
| 模式 | 入口参数 | 本地执行边界 |
| --- | --- | --- |
| 快速列表 | `query`，默认每页10条 | 默认1页、请求预算2次；不自动读详情或附件 |
| 样本取数 | `analysis --max-pages 5` | 默认近6个日历月、最多5页、请求预算5次 |
| 明确全量 | `query --all --max-pages 5` | 必须用户明确要求；默认5页批次，截断不称全量 |
| 主动续页 | `query --page` 配合原日期与条件 | 仅目标页，沿用原页大小，不从首页重查 |
| 单条正文 | `detail --id` 配合 `--publish-time` | 必须来自实际记录；不自动关联更正或下载附件 |

`--start-date` 与 `--end-date` 同时指定；`--classes` 使用已核实中文类别和英文逗号，`--keyword` 使用空格AND或竖线OR。`--max-pages`、`--max-requests`、`--page-size` 范围1—20。默认网络超时20秒/次，可在1—120秒调整；只读网络临时失败最多补试一次，鉴权、权限、限流/额度、参数及业务失败停止。

输出JSON包括 `filters`、`pages`、`records`、`raw_count`、`record_count`、`duplicates_removed`、`has_next`、`next_page`、`manual_continuation_available`、`continuation_verified`、`acquisition_complete`、`warnings`、`requests_attempted`、`query_executed` 和 `error`。组件输出为候选，焊丝品类、阶段与用户条件由技能根据证据判断；`record_count` 不是筛选后商机总数。

## 续页、失败与验收边界
用户明确下一页且上页有效、可信 `has_next=true` 时，沿用原条件并使用实际 `next_page`。`--previous-records-json` 仅用于本地跨页去重，不发给业务API。按ID和发布时间组合去重；部分重复不补页，全页重复、页码错误、无效结构或业务失败停止。页大小回显异常但关键数据有效时保留本页；`continuation_verified=false` 只暂停自动批量和完整性认定。

普通用户优先收到原因、是否已发请求及可行下一步。无匹配仅指实际已查范围；`query_executed=false` 不能写暂无商机；HTTP成功不等于业务成功。额度不足保留有效结果并提示正规充值，不自动购买。

## 制作验收记录（2026-11-06）
| 层级 | 状态与边界 |
| --- | --- |
| 本地来源与接口契约 | 已复核用户文档v1.112及SHA256，核对Agent列表与详情入口；不等于线上最新或实测成功 |
| 元数据与结构 | 源目录专项检查已通过；英文展示名26字符、标识26字符，中英文各3条示例且跨文件一致 |
| 通用校验 | 原文件保留SeaWork必填扩展字段；通用白名单不支持这些字段，因此原文件未通过通用校验 |
| 隔离模拟 | 29项焊丝专用本地测试通过，覆盖默认词、不预设型号、用户型号、类别、首页不补页、续页去重、回显异常、末页/重复/错误停止、有限全量、部分分析、缺密钥及各类失败与脱敏；模拟不替代真实查询 |
| 包内引用与图标 | 6处本地Markdown引用通过；JPG/PNG均768×1024且小于5MB，三个图标与指定共享资源字节一致；旧焊材模板残留检查通过 |
| 离线入口 | 查询和分析dry-run通过，业务请求均为0次 |
| ZIP内容 | ZIP根目录直接包含9个实际文件，无同名嵌套目录；源文件与包内内容逐文件一致，解压后查询、分析和详情dry-run均为0次业务请求 |
| D盘同步 | 源目录、填写卡、ZIP及三个图标同步后执行逐文件字节一致性检查 |
| 平台与真实查询 | SkillHub/WorkBuddy上传、安装、脚本执行、缺密钥引导及真实API查询均未验证；制作阶段未读取真实凭据，业务请求为0次 |

测试与制作报告不是平台运行结果。本技能没有在目标平台安装，也不写入本机技能注册目录。
