# 游戏玩法仓库（每日合成归档）

> 纪律声明：本仓库内所有玩法均为**假想新玩法原型**，非榜单在库游戏；评分含预测项，灰盒与 IAA 指标均为预测，验证前不作为结论。

## 这是什么

`game-play-designer` 流水线每日 06:00 产出的新游戏玩法原型设计文档，按**产出日期**归档。
每篇含十节：抽签记录 / 组合构成 / 原型卡 / 玩法详述 / 七规则检查 / 兼容性四问 /
IAA 系统选型与数值配置 / 七维度加权评分 / 风险与砍项 / 验证路径。

## 目录规则

```
YYYY-MM-DD/
  random-combo-<NN>-<拼音slug>.md   # 当天生成的玩法完整文档（同日可多篇）
INDEX.md                            # 按日期正序的全局索引（含组合键/题材/社交/加权总分）
README.md
```

- 日期取自 Skill 登记表 `combo-rules.md` 第八节的产出日期，与文档内种子日期一致。
- 编号 NN 为 `docs/` 下最大编号 +1；#22 有两篇同号历史遗留，均保留。
- 全文不改动，仅按日期分目录；真实游戏比对素材唯一来源为 `docs/play-breakdown-matrix.md`。

## 复现 / 更新

```bash
python scripts/build-github-archive.py --build
python scripts/build-github-archive.py --push --repo <owner>/<repo> --token <PAT>
```

数据源：玩法拆解矩阵 + 组合创新方法论 v1.1 + IAA 系统选型表；**不联网编造游戏数据**。
