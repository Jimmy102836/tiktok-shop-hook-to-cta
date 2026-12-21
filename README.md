# TikTok Shop Hook to CTA

把一个 TikTok Shop 商品链接整理成可以拍摄、可以检查、可以测试的带货脚本。

这个 skill 会先读取商品页证据，再判断买家、购买阻力、可展示的证明和当前 offer，最后输出完整的 Hook-to-CTA package。它适合需要从商品链接快速开始的 TikTok Shop 商品视频，也适合在已有播放、点击、加购和成交数据后做下一轮测试。

## 这个 skill 会产出什么

- 商品证据卡，记录价格、变体、运费、优惠、评分、销量和页面卖点
- 评价与异议地图，区分买家原话、推断和未知信息
- 转化简报，说明目标买家、购买时刻、购买理由、阻力和可见证明
- 角度评分，选择主角度和备用角度
- 一个 control script 和两个 challenger
- 从 0 秒到 CTA 的拍摄表、字幕、声音、剪辑和节奏指示
- offer、claim、紧迫性和测试指标检查

链接可以帮助建立高概率假设和第一轮测试。最终结果还会受到流量、受众、佣金、库存、商品页和执行质量影响。

## 在 Codex 中使用

可以用 skills.sh 安装这个仓库

```bash
npx skills@latest add Jimmy102836/tiktok-shop-hook-to-cta
```

安装后使用 `$tiktok-shop-hook-to-cta`，然后提供 TikTok Shop 商品链接。美国商品页默认生成英文口播，分析说明跟随用户的语言。

你也可以补充以下信息来提高脚本针对性

- 目标视频时长
- 主要受众或使用场景
- 是否需要露脸、配音或纯产品画面
- 佣金、库存或活动限制
- 已有的留存、点击、加购和成交数据

## 如何阅读生成的 Markdown 脚本

每个主要区块都必须包含 `Purpose / 用途` 和 `Use / 使用方法`。这些说明告诉你这个区块解决什么问题，以及你应该验证、拍摄、录音还是测试什么。

| 标签 | 作用 | 你要做什么 |
| --- | --- | --- |
| `[INPUT]` | 商品页事实、评价语言和用户提供的证据 | 发布前核对商品页 |
| `[DECISION]` | 买家、角度、价值和购买阻力判断 | 理解脚本为什么这样安排 |
| `[SCRIPT]` | 创作者要说的口播 | 自然录制，不把表格标签读出来 |
| `[SHOT]` | 镜头、道具、字幕、声音和剪辑指示 | 按行拍摄和剪辑 |
| `[OFFER]` | 价格、运费、优惠券、紧迫性和 CTA 检查 | 发布前重新确认实时信息 |
| `[INTERNAL]` | 声称风险、证据缺口和内部审核 | 留给制作或审核人员，不要直接读出 |
| `[TEST]` | 版本差异和成功指标 | 运行下一轮测试并比较数据 |

## 关键文件

- `SKILL.md` 是 Codex 的入口指令
- `references/full-script-template.md` 是带区块用途说明的完整输出模板
- `references/conversion-engine.md` 负责证据、角度评分和转化流程
- `references/value-and-friction.md` 负责 benefit、value、运费和购买阻力
- `references/creative-diversity.md` 负责不同创意机制和 hook 变化
- `references/claim-safety.md` 负责健康、美容、食品和敏感声称
- `references/nick-g-1572-video-analysis.md` 记录三层 Hook、五种内容形式和赢家放大方法
- `references/nick-g-2176-hook-analysis.md` 记录六种 Hook 类型、买家筛选逻辑、静音检查和三层不复读规则
- `examples/ceelike-toothpaste.md` 展示一份带标签的完整样例

## 设计边界

- 不把商品链接当成赚钱保证
- 不把页面属性直接写成未经证明的效果承诺
- 不编造评价、库存、优惠、临床结果或买家痛点
- 不用重复的价格开场代替创意 hook
- 不把内部审核提醒混进创作者口播

## 版本

当前版本是 `0.6.0`。这次更新增加了六种 Hook 机制、买家筛选原则、静音成立检查和三层不复读规则，让 Hook 更有差异，也让创作者、剪辑师和审核人员可以快速分清每段内容的工作。
