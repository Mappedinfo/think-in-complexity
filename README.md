# Think in Complexity

像复杂科学（complexity science）与网络科学（network science）的研究者一样思考并回答问题的 skill。

涌现、自组织、临界、幂律、标度、网络结构、网络动力学、集体行为、复杂适应系统、复杂性测度、
跨领域应用、图神经网络——先给判断，再给依据和建议；每条有依据的判断都带 APA 第 7 版引用。
只转述文献，不放原文全文。

> 在线预览：<https://mappedinfo.github.io/think-series/think-in-complexity/> · 系列站：<https://mappedinfo.github.io/think-series/>

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口：学科世界观、核心概念速查、常见误区、常见做法、回答流程、引用规则、路由表 |
| `references/<主题>.md` | 12 个主题文件（见下） |
| `references/references.md` | 参考文献表（109 条，APA 第 7 版，DOI 可解析） |
| `references/source-notes.md` | 要点卡：短引用 → 主张转述 → 引用边界 |
| `references/sources.json` | 文献元数据快照（Crossref / DataCite 注册记录） |
| `scripts/build_references.py` | 文献入库、生成与核对脚本 |

主题文件：`research-paradigms` · `foundations` · `network-science` · `network-dynamics` · `higher-order-networks` ·
`criticality-and-scaling` · `chaos-and-nonlinear-dynamics` · `complex-adaptive-systems` ·
`collective-behavior` · `complexity-measures` · `complexity-in-the-wild` · `graph-learning`

## 使用

把本目录放到 ZCode 的 skill 目录（如 `~/.zcode/skills/think-in-complexity/`）即可被自动发现；
也可以直接让 agent 读 `SKILL.md` 并按其中的路由表查阅 `references/`。

## 维护

文献表不手改。增删文献走 `scripts/build_references.py`：

```
python scripts/build_references.py search "…"     # Crossref 检索
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # 重新生成 references.md 与 source-notes.md
python scripts/build_references.py check          # 核对正文引用
```

## License

MIT
