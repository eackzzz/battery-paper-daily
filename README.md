# 钠电正极文献日报

每天自动抓取 **arXiv 预印本** 与 **Crossref 期刊** 上钠离子电池**正极材料**的新文献。

**重点推送聚阴离子路线**（NaFePO₄ / Na₃V₂(PO4)₃ / NFPP / NASICON），其次是层状氧化物、普鲁士蓝。硬碳负极、固态电解质等非正极方向已过滤。

期刊文献只保留电池方向主流顶刊（24 个刊，白名单见 `config.json`，可自行增删）；arXiv 是预印本，不做期刊过滤。

**最近更新**：2026-12-17 03:08 UTC　·　**今日新增**：2 篇　·　**累计收录**：57 篇

---

## 今日新增

- **[Na Vacancies and \[FeO 6 \] Pillars Synergistically Boost Sodium Storage in Iron‐Rich Nonstoichiometric Na 4‐2x Fe 3+x (PO 4 ) 2 P 2 O 7 Cathode](https://doi.org/10.1002/adfm.79745)**  
  <sub>2026-12-16 · Advanced Functional Materials · Weichen Xu、Haijun Xia、Hao Wu 等（期刊期次 2026-12-16）</sub>  
  > Iron‐based mixed phosphate Na 4 Fe 3 (PO 4 ) 2 P 2 O 7 is a promising cathode material for sodium‐ion batteries owing to its low cost and excellent structural stability. Nevertheless, its application is constrained by the formation of inact…

- **[Application‐Oriented Discovery of Prussian Blue Analogue Catalysts for Urea Electrolysis via Multi‐Task Learning and Pareto Screening](https://doi.org/10.1002/anie.1619045)**  
  <sub>2026-12-16 · Angewandte Chemie International Edition · Hou‐Wei Zeng、Tian‐Wei Hua、Liang Li 等（期刊期次 2026-12-16）</sub>  
  > Urea electrolysis can reduce the anodic energy demand for hydrogen production, yet catalyst discovery has largely been formulated as a single‐objective search for high urea oxidation reaction (UOR) activity. This overlooks the coupled natur…

---

<details>
<summary>使用说明（点开）</summary>

**改关键词**：编辑 `config.json` 里的 `arxiv_queries` 和 `crossref_queries`，提交后第二天生效。

**改期刊白名单**：`config.json` 里的 `crossref_journal_whitelist`，一行一个刊名（IF 每年会浮动，自行增删）。

**马上跑一次**：仓库页 → Actions → 左侧「钠电正极文献日报」→ 右侧 Run workflow。

**改时间**：`.github/workflows/daily.yml` 里的 `cron: "0 23 * * *"` 是 UTC，23:00 UTC = 北京时间次日 07:00。想改北京时间 08:00 就写 `0 0 * * *`。

**往期存档**：`digest/` 目录，一天一个 md 文件。

**去重**：`data/papers.json` 记录所有见过的文献，同一篇不会重复出现。换方向后想重新来过，就把这个文件内容改成 `{"papers": {}}`。

**为什么某天没有新文献**：顶刊 + 正极两个条件叠加后，一天一两条是正常频率。arXiv 周末不更新，Crossref 也有淡季。连续三天为空才需要检查配置。

</details>
