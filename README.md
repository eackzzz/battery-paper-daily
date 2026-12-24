# 钠电正极文献日报

每天自动抓取 **arXiv 预印本** 与 **Crossref 期刊** 上钠离子电池**正极材料**的新文献。

**重点推送聚阴离子路线**（NaFePO₄ / Na₃V₂(PO4)₃ / NFPP / NASICON），其次是层状氧化物、普鲁士蓝。硬碳负极、固态电解质等非正极方向已过滤。

期刊文献只保留电池方向主流顶刊（24 个刊，白名单见 `config.json`，可自行增删）；arXiv 是预印本，不做期刊过滤。

**最近更新**：2026-12-24 03:06 UTC　·　**今日新增**：3 篇　·　**累计收录**：66 篇

---

## 今日新增

- **[Electronic-Structure Reconfiguration Suppresses Jahn–Teller Distortion in Voltage-Stable Sodium-Ion Battery Cathodes](https://doi.org/10.1021/acsnano.6c17961)**  
  <sub>2026-12-23 · ACS Nano · Jiaqi Wang、Weiqi Song、Junhua Zhou 等（期刊期次 2026-12-23）</sub>  
  > Mn-based layered oxides are candidate cathode materials for sodium-ion batteries, but their practical energy output remains limited by voltage decay associated with Jahn–Teller-active Mn3+. The resulting asymmetric Mn–O electron localizatio…

- **[Adaptive Proton‐Blocking Sodium Layers Enable Air‐Stable Sodium‐Ion Cathodes](https://doi.org/10.1002/anie.6595575)**  
  <sub>2026-12-23 · Angewandte Chemie International Edition · Huachao Yang、Chenran Miao、Xiaowei Liu 等（期刊期次 2026-12-23）</sub>  
  > The intrinsic air instability of layered oxide cathodes remains a critical barrier to the practical advancement of high‐energy‐density sodium‐ion batteries. Existing strategies mainly focus on moisture shielding or mitigating subsequent Na…

- **[Gradient Oxygen Vacancies Enabling Ultra-high Rate Performance in O3-type Sodium-ion Layered Oxide Cathodes](https://doi.org/10.1016/j.ensm.2026.105757)**  
  <sub>2026-12-23 · Energy Storage Materials · Zongchang Li、Junhao Zhu、Xiaonan Zhang 等</sub>  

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
