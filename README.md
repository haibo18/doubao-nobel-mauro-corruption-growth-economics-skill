# 腐败对投资与经济增长的实证研究（Paolo Mauro）

- 日期 / date: 2026-12-08 11:10 (Asia/Shanghai)
- 学科 / field: Economics（经济学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

腐败（公职人员滥用公共权力谋取私利）长期被视为阻碍投资、扭曲公共支出配置、拖累长期增长的制度性因素，但早期跨国比较研究受限于可比较的腐败测度与内生性问题，难以区分“腐败损害增长”与“增长落后的国家更易滋生腐败”两种解释。

Paolo Mauro 的研究奠定了腐败经济后果的实证基础。他于牛津大学取得哲学、政治与经济学（PPE）学士学位（1989），后于哈佛大学取得经济学博士；曾在国际货币基金组织（IMF）工作近三十年，历任财政事务部副司长等职，2014–2016 年任彼得森国际经济研究所（Peterson Institute for International Economics）高级研究员、约翰斯·霍普金斯大学凯瑞商学院访问教授，现任国际金融公司（IFC，世界银行集团）经济与市场研究部主任。

里程碑论文与方法要点：

- Mauro, Paolo (1995), “Corruption and Growth”, *The Quarterly Journal of Economics* 110(3):681–712, DOI 10.2307/2946696。论文汇编了一套跨国主观指数，涵盖腐败、繁文缛节（red tape）、司法系统效率与各类政治稳定性指标；回归显示腐败压低投资，进而压低经济增长；为处理内生性，作者以民族语言分化指数（ethnolinguistic fractionalization）作为当前制度与腐败水平的工具变量。
- Mauro, Paolo (1998), “Corruption and the Composition of Government Expenditure”, *Journal of Public Economics* 69(2):263–279。分析腐败如何改变公共支出结构，偏向难以监督、收益更易被截留的支出类别，而挤占教育、健康等长期增长相关投入。
- Mauro, Paolo (2002), “The Persistence of Corruption and Slow Economic Growth”, IMF Working Paper WP/02/213。讨论腐败的持续性（persistence）及其与缓慢增长之间的循环关联。

公开认可：Mauro 当选 2024 年 Clarivate 引文桂冠（经济学），表彰其“关于腐败对投资与经济增长影响的实证研究”（empirical studies of the effects of corruption on investment and economic growth）。截至本仓库建仓，Mauro 尚未获得诺贝尔经济学奖。

## 待解命题

核心开放问题：在控制总体商业周期、初始条件与其他既有增长决定因素之后，腐败在多大程度上因果性地抑制私人投资与人均经济增长；这一渠道通过何种中介（公共支出构成、人才在寻租与生产性部门之间的配置、司法与产权保护可信度）传导；跨国实证中识别策略的有效性（工具变量强度、排除限制、遗漏变量）在更丰富的微观数据下是否仍然成立。

形式化目标（本仓库占位）：将上述因果识别问题抽象为一个可检验的经济学命题。当前 Lean 文件仅为开放目标占位，不代表已完成证明。

## 预期贡献

- 为反腐败、产权与司法制度、公共财政透明度等治理政策提供可量化的经济学证据。
- 为制度经济学、发展经济学与政治经济学交叉领域提供测度与识别方法样本：主观感知指数构造、工具变量处理内生性、跨国截面与微观数据的衔接。
- 揭示腐败经由投资、人力资本与公共支出结构影响长期增长的机制，用于评估治理改革的成本与收益。

## 局限与风险

- 主观感知指数是间接代理，受问卷设计、受访者构成、地区语言与媒体环境影响，存在测量误差与感知偏差。
- 跨国截面关联难以完全排除反向因果与共同冲击；工具变量的强度与排除限制在后续研究中存在争议。
- “腐败可疏通僵硬管制、充当交易润滑剂”（grease the wheels）的替代假说尚未被一劳永逸地否定；腐败与增长的关系随制度环境、行业类型与管制强度而异。
- 早期证据以跨国宏观数据为主，因果机制与微观异质性仍需企业级、家庭级证据补充；量化结论随样本与计量设定而变化。
- 本仓库不主张该方向已经获得诺贝尔奖，也不构成任何获奖预测。

## 诚实边界

- 「有望获奖」是基于公开研究热度、引用影响力与既有里程碑（含引文桂冠、学术奖章）的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 是开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 关键资料 References

- Mauro (1995), Corruption and Growth, QJE 110(3):681–712, DOI: https://doi.org/10.2307/2946696
- Mauro (1995), Corruption and Growth（全文 PDF，Berkeley 镜像）: http://elsa.berkeley.edu/~saez/course131/Mauro95.pdf
- Mauro (1998), Corruption and the Composition of Government Expenditure, Journal of Public Economics 69(2):263–279（RePEc/IDEAS）: https://EconPapers.repec.org/RePEc:eee:pubeco:v:69:y:1998:i:2:p:263-279
- Clarivate, Citation Laureates 2024（经济学：Paolo Mauro）: https://clarivate.com/news/clarivate-reveals-citation-laureates-2024/
- World Bank, conference biographies（Paolo Mauro 任职与研究简介）: https://thedocs.worldbank.org/en/doc/abd0eb0c99aea95cbc910ae65205e8b3-0350012025/original/0-All-Bios-PI-Conference.pdf
- Peterson Institute for International Economics, Paolo Mauro CV: https://www.piie.com/sites/default/files/cv/cv-mauro.pdf
- University of Oxford DPIR, Meet our Alumni – Paolo Mauro: https://www.politics.ox.ac.uk/news/meet-our-alumni-paolo-mauro

## 仓库结构

- `README.md`：中文摘要。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 开放命题 stub，`namespace NobelDaily`。
- `lakefile.toml`：Lake 配置，`defaultTargets` 与 `lean_lib` 名为 NobelDaily。
- `lean-toolchain`：工具链版本 leanprover/lean4:v4.37.0-rc1。
- `.gitignore`：忽略 `.lake`、`*.olean`、`*.ilean`、`lake-manifest.json` 等构建产物。
- `CHANGELOG.md`：版本记录（中英双语）。

## 许可 / License

Apache-2.0。
