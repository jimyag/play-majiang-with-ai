# Play Mahjong With AI

这是一个用来陪你打南昌麻将的 skill 项目。

当前项目已经提供一个可直接使用的 skill：

- `play-nanchang-mahjong`

它可以在聊天里主持一整场南昌麻将，固定四人桌，你坐 `A` 位，另外三家由 agent 托管，并且在对局过程中维护隐藏手牌、牌张数量、回合流程和基础计分。

## 这个项目能做什么

目前支持：

- 开一整场南昌麻将
- 你固定坐庄开第一盘
- 另外三家由 AI 托管
- 信息隔离，不公开另外三家的手牌
- 维护 136 张牌闭合，每种牌 4 张
- 支持上精、下精
- 支持摸牌、打牌、吃、碰、杠、胡、荒庄、多盘轮庄
- 支持基础分累计

## 项目结构

- [README.md](./README.md)
  项目入口说明
- [skills/play-nanchang-mahjong/SKILL.md](./skills/play-nanchang-mahjong/SKILL.md)
  主 skill 文件
- [skills/play-nanchang-mahjong/references/nanchang-mahjong-rules.md](./skills/play-nanchang-mahjong/references/nanchang-mahjong-rules.md)
  南昌麻将规则参考
- [skills/play-nanchang-mahjong/references/opening-session-example.md](./skills/play-nanchang-mahjong/references/opening-session-example.md)
  开局与播报示例
- [skills/play-nanchang-mahjong/references/state-template.md](./skills/play-nanchang-mahjong/references/state-template.md)
  私有状态模板
- [.agents/skills](./.agents/skills)
  项目内软链接，指向仓库里的 `skills`

## 怎么使用

在支持 skills 的 agent 环境里，直接让 agent 陪你打南昌麻将即可。

如果你是通过 `skills` 工具安装，可以直接执行：

```bash
npx skills add jimyag/play-majiang-with-ai --skill play-nanchang-mahjong
```

典型触发方式：

- `开一局南昌麻将`
- `陪我打一局南昌麻将`
- `开始游戏`

skill 被触发后，会按固定格式展示公开桌面，包括：

- 当前盘号
- 当前庄家
- 轮到谁
- 上精
- 下精
- 你的手牌
- 四家明牌区
- 四家弃牌区
- 当前比分
- 你现在可选的合法动作

## 对局时可用指令

常用指令包括：

- `开始游戏`
- `开始下一盘`
- `打 <牌>`
- `摸牌后打 <牌>`
- `吃 <牌> 组成 <组合>`
- `碰 <牌>`
- `杠 <牌>`
- `补杠 <牌>`
- `暗杠 <牌>`
- `胡`
- `过`
- `看牌`
- `看比分`
- `看规则`
- `结束游戏`

示例：

```text
开始游戏
打 9筒
过
碰 东
胡
结束游戏
```

## 当前规则范围

这个项目当前按“能稳定陪打一整场”为目标，先实现牌局正确和基础分，不追求完整 QQ 规则表记分。

当前支持：

- 固定四人桌
- 用户固定坐 `A`
- 第一盘用户坐庄
- 多盘连续进行
- 庄家 14 张，闲家 13 张
- 上精、下精展示
- 上精作为万能牌参与胡牌判断
- 下精只展示和记录，不参与万能替代
- 只能吃上家的牌
- 合法吃碰杠胡
- 七对、十三烂、普通胡
- 杠开、抢杠、天胡、地胡、精吊记录
- 荒庄
- `弃先胡后`

## 当前计分范围

当前只计算基础分：

- 自摸：胡家 `+3`，其余三家各 `-1`
- 点炮：胡家 `+1`，放炮家 `-1`
- 荒庄：四家 `0`

这些事件会记录，但暂时不计入总分：

- 上精/下精奖励
- 霸王精
- 冲关
- 杠分
- 庄家翻倍
- 德国
- 德中德

## 已知限制

当前版本的重点是“牌局正确、对局能跑通、公开信息稳定”。

所以有这些边界：

- 复杂奖励分还没接入总分
- 规则以当前仓库中的 skill 文档为准，不追求覆盖所有地方变体
- 这是 skill 项目，不是独立可执行程序
- 实战判定依赖 skill 中的动作校验和胡牌校验规则，后续仍可以继续收紧

## 建议的使用方式

第一次使用时，建议按这个顺序：

1. 让 agent `开始游戏`
2. 看一眼公开桌面里是否展示了上精、下精和你的手牌
3. 直接用短指令出牌，比如 `打 9筒`
4. 如果你怀疑某一步规则不对，直接指出，skill 会按项目里的规则文件继续收敛

如果你要看更具体的对局格式，可以直接看：

- [opening-session-example.md](./skills/play-nanchang-mahjong/references/opening-session-example.md)
