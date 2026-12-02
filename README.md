# 钠电正极文献日报

每天自动抓取 **arXiv 预印本** 与 **Crossref 期刊** 上钠离子电池**正极材料**的新文献。

**重点推送聚阴离子路线**（NaFePO₄ / Na₃V₂(PO4)₃ / NFPP / NASICON），其次是层状氧化物、普鲁士蓝。硬碳负极、固态电解质等非正极方向已过滤。

期刊文献只保留电池方向主流顶刊（24 个刊，白名单见 `config.json`，可自行增删）；arXiv 是预印本，不做期刊过滤。

**最近更新**：2026-12-02 18:05 UTC　·　**今日新增**：3 篇　·　**累计收录**：46 篇

---

## 今日新增

- **[Unlocking Bond‐Order Stabilization for High‐Performance Wide‐Voltage NASICON Cathodes](https://doi.org/10.1002/aenm.71904)**  
  <sub>2026-12-02 · Advanced Energy Materials · Wei‐Jun Jiang、Zi‐Mei Long、Chen Dai 等（期刊期次 2026-12-01）</sub>  
  > Wide‐voltage operation of NASICON‐type Na 3 V 2 (PO 4 ) 3 cathodes is challenged by multielectron‐redox‐induced [VO 6 ] octahedral distortion, triggering abrupt phase transitions and severe mechanical degradation. Herein, we propose a bond‐…

- **[Application-oriented sodium-ion battery cathodes: performance boundaries and prospects for multi-cathode synergy](https://doi.org/10.1016/j.jechem.2026.09.090)**  
  <sub>2026-12-02 · Journal of Energy Chemistry · Qingfeng Liu、Qiugu He、Zitong Fei 等</sub>  

- **[Advancing Anode‐Free Lithium and Sodium Metal Batteries Through Inventory Management and Cathode Chemistry Innovation](https://doi.org/10.1002/adma.75853)**  
  <sub>2026-12-01 · Advanced Materials · Siyuan Li、Weihua Jin、Shanshan Tang 等（期刊期次 2026-12-01）</sub>  
  > Anode‐free lithium (Li) and sodium (Na) metal batteries offer a promising route to high‐energy‐density energy storage by eliminating excess metal or other active materials from the anode. Their practical deployment, however, is constrained…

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
