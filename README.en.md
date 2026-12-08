# Empirical Economics of Corruption, Investment and Growth (Paolo Mauro)

- Date: 2026-12-08 11:10 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Corruption — the abuse of public office for private gain — has long been viewed as an institutional factor that discourages investment, distorts the allocation of public spending and drags down long-run growth. Early cross-country comparisons were limited by comparable measures of corruption and by endogeneity problems, making it hard to separate "corruption harms growth" from "countries with weaker growth are more likely to develop corruption".

The work of Paolo Mauro established the empirical basis for the economic consequences of corruption. He holds a BA in Philosophy, Politics and Economics from the University of Oxford (1989) and a PhD in economics from Harvard University. He spent nearly thirty years at the International Monetary Fund (IMF), including as Deputy Director in the Fiscal Affairs Department; was a Senior Fellow at the Peterson Institute for International Economics and Visiting Professor at the Johns Hopkins University Carey Business School in 2014–2016; and is currently Director of the Economic and Market Research Department at the International Finance Corporation (IFC), part of the World Bank Group.

Milestone papers and methodological points:

- Mauro, Paolo (1995), "Corruption and Growth", The Quarterly Journal of Economics 110(3):681–712, DOI 10.2307/2946696. The paper assembled a new set of cross-country subjective indices covering corruption, red tape, efficiency of the judicial system and various measures of political stability. Regressions show that corruption lowers investment and thereby lowers economic growth. To address endogeneity, the author uses the ethnolinguistic fractionalization index as an instrument for current institutions and corruption levels.
- Mauro, Paolo (1998), "Corruption and the Composition of Government Expenditure", Journal of Public Economics 69(2):263–279. It analyses how corruption tilts the structure of public spending toward categories that are harder to monitor and whose benefits are easier to divert, crowding out long-run growth-related inputs such as education and health.
- Mauro, Paolo (2002), "The Persistence of Corruption and Slow Economic Growth", IMF Working Paper WP/02/213. It discusses the persistence of corruption and its circular link with slow growth.

Public recognition: Mauro was named a 2024 Clarivate Citation Laureate in Economics, "for empirical studies of the effects of corruption on investment and economic growth". As of this repository's creation, Mauro has not yet received the Sveriges Riksbank Prize in Economic Sciences in Memory of Alfred Nobel.

## Proposition

The core open question: after controlling for the aggregate business cycle, initial conditions and other established growth determinants, to what extent does corruption causally depress private investment and per-capita economic growth; through which mediators does this channel operate (composition of public spending, allocation of talent between rent-seeking and productive sectors, credibility of the judiciary and property-rights protection); and does the identification strategy used in cross-country work — instrument strength, exclusion restrictions, omitted variables — still hold under richer microdata.

Formal target (placeholder in this repository): the causal-identification question is abstracted into a testable economic proposition. The Lean file is only an open-goal placeholder and does not represent a completed proof.

## Expected Contribution

- Provide quantifiable economic evidence for governance policy on anti-corruption, property rights and judicial institutions, and fiscal transparency.
- Offer a methodological sample at the intersection of institutional, development and political economics: construction of subjective perception indices, instrumental-variable treatment of endogeneity, and bridging cross-country macro data with micro data.
- Clarify the mechanisms through which corruption affects long-run growth via investment, human capital and public-spending composition, to assess the costs and benefits of governance reform.

## Limits and Risks

- Subjective perception indices are indirect proxies affected by questionnaire design, respondent composition, regional language and media environment, carrying measurement error and perception bias.
- Cross-country correlations cannot fully rule out reverse causation and common shocks; the strength and exclusion restrictions of the instruments remain disputed in later research.
- The alternative "grease the wheels" hypothesis that corruption can lubricate rigid regulation has not been settled once and for all; the corruption–growth relationship varies with institutional environment, industry type and regulation intensity.
- Early evidence relies mainly on cross-country macro data; causal mechanisms and micro heterogeneity still require firm- and household-level evidence, and quantitative conclusions vary with sample and econometric specification.
- This repository does not claim the direction has already won a Nobel Prize, nor does it constitute any prize prediction.

## Honesty Boundary

- "Nobel-worthy" here is a selection judgement based on public research visibility, citation impact and established milestones (including Citation Laureates and academic medals); it is not a prize prediction and does not represent original research output.
- The cloud runtime has no Lean toolchain or Mathlib cache; passing lake build is not guaranteed. The sorry in Topic.lean is an open goal and does not mean a proof has been completed.
- This repository does not store or commit any credentials, tokens or passwords.

## References

- Mauro (1995), Corruption and Growth, QJE 110(3):681–712, DOI: https://doi.org/10.2307/2946696
- Mauro (1995), Corruption and Growth (full-text PDF, Berkeley mirror): http://elsa.berkeley.edu/~saez/course131/Mauro95.pdf
- Mauro (1998), Corruption and the Composition of Government Expenditure, Journal of Public Economics 69(2):263–279 (RePEc/IDEAS): https://EconPapers.repec.org/RePEc:eee:pubeco:v:69:y:1998:i:2:p:263-279
- Clarivate, Citation Laureates 2024 (Economics: Paolo Mauro): https://clarivate.com/news/clarivate-reveals-citation-laureates-2024/
- World Bank, conference biographies (Paolo Mauro affiliation and research): https://thedocs.worldbank.org/en/doc/abd0eb0c99aea95cbc910ae65205e8b3-0350012025/original/0-All-Bios-PI-Conference.pdf
- Peterson Institute for International Economics, Paolo Mauro CV: https://www.piie.com/sites/default/files/cv/cv-mauro.pdf
- University of Oxford DPIR, Meet our Alumni – Paolo Mauro: https://www.politics.ox.ac.uk/news/meet-our-alumni-paolo-mauro

## Repository Structure

- README.md: Chinese summary.
- README.en.md: English summary, section-by-section aligned with the Chinese version.
- Topic.lean: Lean 4 open-proposition stub under namespace NobelDaily.
- lakefile.toml: Lake configuration; defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores build artifacts such as .lake, *.olean, *.ilean and lake-manifest.json.
- CHANGELOG.md: bilingual version record.

## License

Apache-2.0.
