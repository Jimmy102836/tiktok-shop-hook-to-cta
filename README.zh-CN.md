# TikTok Shop Hook to CTA

把 TikTok Shop 商品链接整理成从 Hook 到 CTA 的完整带货脚本。

这个 skill 会先读取商品页，区分页面事实、推断和未知信息，再判断目标买家、购买阻力、价值、可见证明和当前 offer，最后生成一个主版本和两个可测试的挑战版本。

## 联系方式

- 微信：`580024`
- WhatsApp：[`+1 212 321 0967`](https://wa.me/12123210967)

## 安装

```bash
npx skills@latest add Jimmy102836/tiktok-shop-hook-to-cta
```

安装后使用 `$tiktok-shop-hook-to-cta`，然后提供 TikTok Shop 商品链接。美国商品页通常生成英文口播，分析说明跟随用户语言。

## Skill 会产出什么

- 商品证据卡，记录价格、变体、运费、优惠、评分、销量和页面属性
- 评价与异议地图，区分买家语言、推断和未知信息
- 转化简报，说明目标买家、购买时刻、期望结果、阻力和可见证明
- 角度评分，选择主角度和备用角度
- 一个 control script 和两个 challenger
- 完整分镜表，包含口播、字幕、声音、剪辑和每个节拍的用途
- Offer、声明安全、紧迫性和测试检查

每个生成的 Markdown 脚本都使用以下标签。

| 标签 | 含义 | 你要做什么 |
| --- | --- | --- |
| `[INPUT]` | 商品页事实或用户提供的证据 | 发布前核对 |
| `[DECISION]` | 买家、角度、价值或阻力判断 | 理解策略 |
| `[SCRIPT]` | 创作者口播 | 自然录制 |
| `[SHOT]` | 镜头、道具、字幕、声音和剪辑指示 | 按行拍摄和剪辑 |
| `[OFFER]` | 价格、运费、优惠、紧迫性和 CTA 检查 | 重新核对实时页面 |
| `[INTERNAL]` | 声称风险或证据缺口 | 留给制作审核 |
| `[TEST]` | 版本变化和成功指标 | 运行下一轮测试 |

每个主要区块都包含 `Purpose / 用途` 和 `Use / 使用方法`，让创作者知道这一部分需要验证、录音、拍摄还是测试。

## Hook 系统

版本 `0.7.0` 加入了三层 Hook 的视觉打断、情绪声音、字幕角色和买家筛选检查。

- Call-out，直接筛选目标买家
- Reverse，反转买家熟悉的判断
- Villain versus hero，先提出需要解决的选择问题，再给出判断标准
- Price anchor，先用可核对的价格建立参照
- Process，用步骤或检查顺序制造信息缺口
- Perspective，提供一个新的判断角度

这个 skill 把 Hook 当成买家筛选器。前三秒同时考虑口播、字幕和画面动作。静音播放时也要成立，三层信息要互相补充，避免重复同一句话。视觉层优先使用移动、反应、不寻常物体、对比或可验证动作。口播和声音传递情绪并打开一个问题。字幕只承担上下文、买家利益或真实社会证明中的一个角色。播放量只代表触达，商品点击率、加购率和成交率用于判断是否吸引了正确买家。

## 版本记录

当前版本 `0.10.0`。body 围绕一个实验、争论或悬念推进，CTA 接着剧情说，拍摄人员只看第一部分的拍摄稿。顾虑多的商品可以写 60 到 90 秒的问答长版。新版样例见 [examples/ceelike-toothpaste.md](examples/ceelike-toothpaste.md)。

每个版本改了什么，见 [CHANGELOG.md](CHANGELOG.md) 和 [Releases](https://github.com/Jimmy102836/tiktok-shop-hook-to-cta/releases)。

## 关键参考文件

- [员工使用说明书 Markdown](docs/tiktok-shop-hook-to-cta-员工使用说明书.md)，适合拍摄、剪辑、审核和发布人员
- [员工使用说明书 Word](docs/tiktok-shop-hook-to-cta-员工使用说明书.docx)
- [员工使用说明书 PDF](docs/tiktok-shop-hook-to-cta-员工使用说明书.pdf)

- `SKILL.md` 是 Codex 入口指令
- `references/full-script-template.md` 是完整输出模板
- `references/conversion-engine.md` 负责证据、角度评分和转化流程
- `references/value-and-friction.md` 负责 benefit、value、运费和购买阻力
- `references/creative-diversity.md` 负责创意机制和 Hook 变化
- `references/claim-safety.md` 负责健康、美容、食品和敏感声称
- `references/nick-g-1572-video-analysis.md` 记录 Hook、Story、Proof、CTA、内容形式和赢家复制
- `references/nick-g-2176-hook-analysis.md` 记录六种 Hook、买家筛选逻辑和拍摄规则
- `references/benjamin-jordan-hook-analysis.md` 记录三层 Hook、视觉打断、情绪声音、字幕角色和买家筛选检查
- `references/cj-weber-1000-video-analysis.md` 记录对比演示、爆后跟进、好坏爆款判断和类目打法
- `references/objection-chain-skit-analysis.md` 记录双人问答、顾虑链、下单演示和逐句拆稿

## 设计边界

- 商品链接用于建立测试假设，不代表收入保证。
- 页面属性不会被改写成未经证明的治疗或普遍结果承诺。
- 不编造评价、库存、优惠、临床结果或买家痛点。
- 健康、牙科、食品和美容商品始终遵守现有证据边界。

## 许可证

MIT
