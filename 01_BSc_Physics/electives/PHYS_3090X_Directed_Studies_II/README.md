# PHYS 3090X — Directed Studies II（Advanced Research 高階研究）

> Phase 2 BSc Elective｜HKUST PHYS 3090X｜Advanced research methodology and independent investigation
> Bilingual 深度自學檔案・中英對照

## 課程定位 Course Positioning

中文：PHYS 3090X 不是一門再多教一章物理公式的課，而是一門教你如何自己提出問題、設計方法、判斷證據強弱、寫成論文並接受同儕質疑的課。到了這個階段，學生面對的困難通常不再是「不懂微積分」或「不會解薛定諤方程」，而是面對一片沒有標準答案的文獻與數據時，不知道哪一個問題值得花半年、哪一種方法能真正分辨兩個競爭解釋、以及結果不如預期時應該堅持、轉向還是承認零結果。Directed Studies II 的核心訓練，正是把這種不確定性變成可以管理、可以記錄、可以審查的研究流程。

English: PHYS 3090X is not another course that adds one more chapter of formulae. It teaches how to pose your own question, design a method, judge the strength of evidence, write the result as a paper, and survive peer scrutiny. At this stage the difficulty is rarely calculus or the Schrödinger equation; it is facing literature and data with no answer key and deciding which question deserves six months, which method can actually separate two competing explanations, and whether an unexpected result means persist, pivot, or honestly report a null result.

中文：本檔案保留原課程的五個心智模型、三個根本分歧、十個深度問題、五個深入主題與十個自測題，並把每一個判斷都落到具體物理例子上：白矮星初始—最終質量關係、Gaia DR3 樣本、ATLAS 希格斯搜尋、LSND 與 MiniBooNE 的衝突、XENON1T 的零結果、LIGO 的千人合作等。讀完之後，你應該能獨立寫出一份十頁研究計劃，包含文獻缺口、方法論證、統計功效分析、時間表與開放科學安排，並且能向審稿人逐點回應而不防禦、不含糊。

English: This file keeps the original five mental models, three fundamental divergences, ten deep questions, five deep dives, and ten self-tests, grounding every judgement in concrete physics: the white-dwarf initial–final mass relation, the Gaia DR3 sample, the ATLAS Higgs search, the LSND–MiniBooNE conflict, the XENON1T null result, and the thousand-author LIGO collaboration. Afterwards you should be able to write a ten-page research proposal with a literature gap, methodological justification, power analysis, timeline, and open-science plan, and to answer reviewers point by point without defensiveness or vagueness.

## 核心心智模型 Core Mental Models

### 核心心智模型 1：獨立研究沒有標準答案 Independent Research Is Open-Ended

中文：第一個模型是：獨立研究本質上是開放式的，沒有預先印好的答案。Medawar 1979 在《Advice to a Young Scientist》中提醒年輕科學家，研究不是把已知步驟執行得更整齊，而是面對一個連「問題問得對不對」都未確定的局面，靠反覆的假設—檢驗循環逐步收窄可能性。課堂習題的價值在於訓練工具，研究問題的價值在於它可能被自然界否決；如果一個計劃無論數據如何都能「成功」，它多半不是在檢驗假設，而是在裝飾結論。

English: The first model: independent research is open-ended, with no printed answer key. Medawar 1979, in *Advice to a Young Scientist*, warns that research is not executing known steps more neatly; even whether the question is well posed is uncertain, and progress comes from repeated hypothesis–test cycles that narrow the possibilities. Exercises train tools; a research question earns its value because nature may reject it. If a plan "succeeds" whatever the data say, it is probably decorating a conclusion rather than testing a hypothesis.

中文：實務含義是，你必須在計劃中預先寫明「什麼結果會讓我放棄或修改假設」。例如研究白矮星初始—最終質量關係時，若階層貝葉斯模型顯示散佈主要來自選擇效應而非金屬豐度，就應該把結論改為方法學結論，而不是硬湊一個物理故事。把失敗條件寫在前面，不是悲觀，而是讓每一次迭代都產生資訊：假設被否決時，你同時學到參數空間哪一部分被排除、下一步該量測什麼。

English: Practically, state in advance what result would make you abandon or revise the hypothesis. If a hierarchical Bayesian model of the white-dwarf initial–final mass relation shows the scatter is driven by selection effects rather than metallicity, the honest conclusion becomes methodological, not a forced physical story. Writing failure conditions first is not pessimism; it makes every iteration informative, because a rejected hypothesis also tells you which part of parameter space is excluded and what to measure next.

### 核心心智模型 2：批判性文獻整合 Critical Literature Synthesis

中文：第二個模型是批判性文獻整合：讀文獻不是收集引用，而是重建一個領域如何走到今天、哪些結果互相衝突、衝突來自物理還是來自系統誤差。Pickering 1992 在《Scientific Practices》中強調科學實踐包含儀器、模型與社會組織的互相調整；因此兩篇論文結論不同，可能不是誰對誰錯，而是樣本選擇、校準方法或先驗假設不同。整合的產出應該是一張缺口地圖：已知什麼、爭議什麼、從未量測什麼。

English: The second model is critical literature synthesis: reading is not collecting citations but reconstructing how a field arrived here, which results conflict, and whether the conflict is physical or systematic. Pickering 1992, in *Scientific Practices*, stresses that instruments, models, and social organisation adjust to one another, so two papers may differ not because one is wrong but because samples, calibrations, or priors differ. The output should be a gap map: what is known, what is disputed, and what has never been measured.

中文：好的整合會逐篇記錄四件事：樣本如何選、關鍵系統誤差如何估計、結論對假設多敏感、作者沒有做什麼。當你把十篇論文排成表格，缺口往往自己浮現——例如所有白矮星質量關係研究都忽略選擇效應，或所有光譜分類神經網絡都在同一批 SDSS 數據上驗證。缺口不是「沒人做過」這麼簡單，而是「沒人做過，而且做完會改變別人如何使用這批結果」。

English: Good synthesis records four things per paper: how the sample was selected, how the dominant systematic was estimated, how sensitive the conclusion is to assumptions, and what the authors did not do. Tabulate ten papers and the gap often appears by itself — every white-dwarf mass-relation study ignoring selection effects, or every spectral-classification network validated on the same SDSS data. A gap is not merely "nobody did it"; it is "nobody did it, and doing it changes how others use these results."

### 核心心智模型 3：方法論選擇決定研究品質 Methodology Selection Determines Quality

中文：第三個模型是：方法論選擇往往比努力程度更決定研究品質。Stokes 1990 在《Pasteur's Quadrant》中把研究分成追求基本理解、追求應用、以及兩者兼具的巴斯德象限；選錯象限，問題與方法就會錯配。理論推導、實驗量測與數值模擬不是高下之分，而是各自能回答的問題不同：模擬能探索參數空間卻不能證明自然如此，實驗能裁決卻受系統誤差限制，理論能給出機制卻可能與可觀測量脫節。

English: The third model: methodology choice often determines quality more than effort does. Stokes 1990, in *Pasteur's Quadrant*, separates research seeking fundamental understanding, research seeking application, and Pasteur's quadrant doing both; choosing the wrong quadrant mismatches question and method. Theory, experiment, and computation are not ranked; they answer different questions. Simulation explores parameter space but cannot prove nature agrees, experiment adjudicates but is limited by systematics, and theory supplies mechanism but may detach from observables.

中文：因此計劃書中每一個方法都要回答「為什麼是這個方法、它能分辨哪兩個解釋、它的失敗模式是什麼」。用階層貝葉斯模型而不是簡單線性回歸，理由是每顆白矮星的量測誤差不同且族群散佈本身是待估參數；用變換器架構而不是卷積網絡處理光譜，理由必須是長程波長相關性，而不只是「比較新」。方法論證寫不出來，通常代表問題還沒想清楚。

English: So every method in a proposal must answer: why this method, which two explanations can it separate, and how does it fail? A hierarchical Bayesian model beats simple linear regression because each white dwarf has different measurement error and the population scatter is itself a parameter. A transformer beats a convolutional network for spectra only if long-range wavelength correlations matter, not merely because it is newer. If you cannot write the methodological justification, the question is probably not yet clear.

### 核心心智模型 4：同儕審查驗證知識 Peer Review Validates Knowledge

中文：第四個模型是：知識不是作者宣稱的，而是經過同儕審查與可重現性檢驗後才成立的。Merton 1942 提出的 CUDOS 規範——公有性、普遍性、無私利性、有組織的懷疑——至今仍是審查制度的倫理底座：主張按證據評判，不按作者地位；數據與方法應公開到足以讓別人重做。審稿人挑剔統計方法或選擇效應，不是個人恩怨，而是制度在替未來的讀者把關。

English: The fourth model: knowledge is not what an author declares; it stands after peer review and reproducibility checks. The CUDOS norms of Merton 1942 — communism, universalism, disinterestedness, organised scepticism — remain the ethical base of review: claims are judged by evidence, not status, and data and methods should be open enough for others to redo the work. A reviewer attacking your statistics or selection effects is not a personal enemy; the system is guarding future readers.

中文：把審查內化為自我檢查清單，研究品質會立刻提升：我的先驗合理嗎、敏感度分析做了嗎、圖表能否獨立被讀懂、結論是否超出數據支持範圍。當你預先用審稿人的眼睛讀自己的草稿，許多「審稿意見」會在投稿前就被自己解決。剩下真正尖銳的意見，往往指出你盲點所在——這正是審查最有價值的地方。

English: Internalise review as a self-checklist and quality rises immediately: are priors defensible, is sensitivity analysis done, can figures be read standalone, do conclusions exceed the data? Reading your draft through a reviewer's eyes resolves many comments before submission. The genuinely sharp comments that remain usually mark your blind spots — exactly where review is most valuable.

### 核心心智模型 5：溝通決定影響力 Communication Drives Impact

中文：第五個模型是：溝通決定影響力。Nosek 2015 在《Science》推動開放研究，指出預註冊、開放數據與開放程式碼不只提高可信度，也提高被引用與被重用的機會；原檔案引用的數字是開放分享的研究引用率高約百分之十七。一篇沒人讀得懂、數據拿不到、程式碼跑不起來的論文，即使結論正確，對領域的實際貢獻也接近零。寫作、演講與合作不是研究完成後的裝飾，而是研究本身的一部分。

English: The fifth model: communication drives impact. Nosek 2015, writing in *Science*, argued that preregistration, open data, and open code raise not only credibility but also citation and reuse; the original file cites roughly seventeen percent more citations for openly shared research. A paper nobody can read, whose data cannot be obtained and code cannot run, contributes almost nothing even if its conclusion is correct. Writing, talks, and collaboration are not decoration after research; they are part of research.

中文：溝通的紀律包括：摘要用五段式把故事壓縮到二百五十字、圖表標題自成結論、演講按聽眾層級調整深度、合作開始前就談好作者順序與數據協議。這些看似行政的細節，決定你的工作是被同行使用，還是被同行跳過。影響力不是自我宣傳，而是降低別人正確使用你結果的成本。

English: Communication discipline means a five-part abstract compressing the story into 250 words, figure titles that state conclusions, talks pitched to the audience level, and authorship and data agreements settled before collaboration begins. These apparently administrative details decide whether peers use your work or skip it. Impact is not self-promotion; it is lowering the cost for others to use your results correctly.

## 根本分歧 Fundamental Divergences

### 根本分歧 1：預註冊對探索性研究 Preregistration versus Exploratory Research

中文：第一個根本分歧是可重現性危機下的路線之爭：預註冊要求先寫下假設與分析計劃再看數據，以時間戳防止 p 值操弄與事後假設；探索性研究則主張許多發現來自意外，過早鎖定計劃會扼殺發現。原檔案引用的 Nature 2016 調查顯示，超過一半研究者曾無法重現別人的工作。兩派其實同意目標是可信知識，分歧在於：探索的自由應該在什麼時點、以什麼標籤進入正式記錄。

English: The first divergence is the reproducibility-crisis route dispute: preregistration fixes hypothesis and analysis plan before seeing data, using a timestamp to prevent p-hacking and hypothesizing after results; exploratory research replies that many discoveries are accidental and locking plans too early kills discovery. The Nature 2016 survey cited in the original found over half of researchers had failed to reproduce another scientist's work. Both camps want trustworthy knowledge; they disagree on when, and under what label, exploratory freedom enters the formal record.

中文：成熟的做法是分工而非選邊：探索階段自由挖掘，但結論標明為事後生成；確認階段用新數據或留出樣本、按預註冊計劃檢驗。物理學的大型合作如 ATLAS 在解盲前凍結選擇條件，正是同一精神：先在盲區調好方法，再打開信號區。把探索寫成確認，是誠信問題；把確認做成探索，是效率問題；兩者都要避免。

English: The mature practice is division of labour, not choosing sides: explore freely, but label conclusions as post hoc; then confirm on new data or a hold-out sample under a preregistered plan. Large collaborations such as ATLAS freeze selections before unblinding for the same reason: tune the method in the blind region, then open the signal region. Dressing exploration as confirmation is an integrity failure; doing confirmation as exploration is an efficiency failure. Avoid both.

### 根本分歧 2：封閉數據對開放科學 Closed Data versus Open Science

中文：第二個分歧是開放程度。封閉派的理由並非全無道理：競爭優勢、商業機密、專利保護，以及某些探測器數據確實涉及專有技術，不能無條件公開。開放派則指出 arXiv、GitHub、Zenodo 已組成完整的開放堆疊，程式碼與數據開放能加速驗證與再利用，引用率也更高。分歧的核心不是「開放好不好」，而是「哪一層、在什麼時間、以什麼授權開放」。

English: The second divergence concerns openness. The closed camp is not baseless: competitive advantage, trade secrets, patent protection, and genuinely proprietary detector data cannot always be released unconditionally. The open camp replies that arXiv, GitHub, and Zenodo already form a complete open stack, and open code and data accelerate verification, reuse, and citation. The real question is not whether openness is good, but which layer opens, when, and under what licence.

中文：實務上可分三層：方法與程式碼幾乎總應開放，因為它們決定結論能否被檢查；處理後數據應附 DOI 開放，讓別人能重做圖表；原始數據可有禁運期或申請制，但必須寫明條件與期限。把「不能全部公開」當成「什麼都不公開」的理由，是把合理的限制擴張成不合理的豁免。計劃書中寫清三層安排，審查者通常會接受。

English: In practice, separate three layers: methods and code should almost always be open because they determine whether conclusions can be checked; processed data should be open with a DOI so figures can be remade; raw data may have an embargo or application process, but conditions and deadlines must be stated. Turning "cannot release everything" into "release nothing" inflates a legitimate restriction into an illegitimate exemption. Reviewers usually accept a clearly written three-layer plan.

### 根本分歧 3：深度專精對跨領域廣度 Depth versus Breadth

中文：第三個分歧是研究者形態：深度派主張在單一領域達到博士級專精，否則無法判斷前沿問題的真偽；廣度派指出氣候、量子計算、生物物理等大問題天然跨界，單一學科工具不足。原檔案提出 T 型研究者作為折衷：一條深的主幹，加上能與多個領域對話的橫槓。分歧的實質是時間分配——每個人每週的學習時數有限，深與廣必然互相排擠。

English: The third divergence is researcher shape: the depth camp argues for doctoral-level mastery of one field, without which frontier claims cannot be judged; the breadth camp notes that climate, quantum computing, and biophysics are inherently cross-disciplinary and single-discipline tools are insufficient. The original file proposes the T-shaped researcher: one deep stem plus a crossbar for conversing with many fields. The substance is time allocation — weekly learning hours are finite, so depth and breadth genuinely compete.

中文：判斷標準是你的問題需要什麼。若問題是白矮星質量關係的系統誤差，你需要的是恆星演化與貝葉斯統計的深度；若問題是把機器學習用於引力波搜尋，你需要廣度來與訊號處理、廣義相對論與計算團隊合作。先選問題，再決定形態；不要為了看起來全面而稀釋主幹，也不要用專精當藉口拒絕學習相鄰工具。

English: Let your question decide. White-dwarf mass-relation systematics demand depth in stellar evolution and Bayesian statistics; machine learning for gravitational-wave searches demands breadth to work with signal processing, general relativity, and computing teams. Choose the question first, then the shape. Do not dilute the stem to look comprehensive, and do not use specialisation as an excuse to refuse neighbouring tools.

## 深度理解 Deep Understanding：十個問題

中文：以下十問是本課的深度理解清單，每題都要求把抽象原則落到可操作的判斷，並在後面的詳解中逐題給出完整回答。先自己寫下答案再對照詳解，效果遠勝直接閱讀。

English: The ten questions below are the deep-understanding checklist. Each demands turning an abstract principle into an operational judgement, and the worked solutions later answer them one by one. Write your own answer before reading the solution; it works far better than reading directly.

1. 給定研究問題，如何判斷它是否「好」？用 FINER 加可處理性分析檢驗六個月內資源是否足夠。Given a research problem, how do you judge whether it is a good question, using FINER plus tractability within six months of resources?
2. 為什麼零結果也是有價值的貢獻？以 XENON1T 零結果限制 WIMP 截面為例。Why are negative results valuable contributions, as when the XENON1T null result constrains the WIMP cross-section?
3. 兩篇論文結論衝突時如何裁決？討論統合分析、異質性檢驗與系統性回顧。How do you resolve conflicting papers using meta-analysis, heterogeneity tests, and systematic review?
4. 為什麼研究倫理不只是文書工作？討論 IRB、IACUC 與倫理失守如何毀掉職業生涯。Why is research ethics not mere paperwork, covering IRB, IACUC, and career-ending lapses?
5. 給定初步數據，如何決定下一步？討論序貫分析與適應性設計，Pocock 1977。Given preliminary data, how do you decide next steps via sequential analysis and adaptive design?
6. 如何寫出能「賣」出工作的摘要？用五段式結構加真實物理例子。How do you write an abstract that sells the work, using the five-part structure?
7. 為什麼六個月對研究計劃通常不夠？拆解試點、主體、分析、寫作的真實時間。Why is six months usually insufficient, breaking down pilot, main, analysis, and writing time?
8. 給定基金申請，如何論證方法？討論 NIH 與 NSF 的評審準則。How do you justify methodology in a grant proposal under NIH and NSF criteria?
9. 統計功效如何影響研究設計？推導樣本數公式並給物理例子。How does statistical power shape design? Derive the sample-size relation with a physics example.
10. 為什麼研究職業需要「耐心的耐心」？拆解博士、博士後、教職的十年時間線。Why does a research career need patience, across the decade-long PhD, postdoc, and faculty timeline?


## 深入主題 Deep Dives 1–5

### Deep Dive 1：文獻綜述 Literature Review and Synthesis

中文：文獻綜述的目標不是證明你讀過很多論文，而是把一個領域壓縮成一張可以行動的地圖：問題如何被定義、方法如何演進、結果在哪裏一致、在哪裏衝突、衝突的來源是樣本、儀器、校準、先驗還是真正的物理差異。Page 2021 等人更新的 PRISMA 2020 聲明要求系統性回顧報告搜尋策略、篩選流程、納入與排除理由，原因是「我搜尋過文獻」這句話本身不可審查；只有把數據庫、關鍵詞、日期範圍與篩選人數寫出來，別人才能判斷你有沒有系統性漏掉反面證據。物理學雖不完全照搬醫學的 PRISMA 流程，但同一紀律適用於任何聲稱「文獻一致顯示」或「無人研究過」的句子。

English: A literature review does not prove you read many papers; it compresses a field into an actionable map: how the problem was defined, how methods evolved, where results agree, where they conflict, and whether conflict comes from samples, instruments, calibration, priors, or genuine physics. The PRISMA 2020 statement updated by Page 2021 requires systematic reviews to report search strategy, screening flow, and inclusion reasons, because "I searched the literature" is unauditable. Only databases, keywords, date ranges, and screening counts let others judge whether contrary evidence was systematically missed. Physics need not copy medical PRISMA wholesale, but the same discipline governs any claim that "the literature consistently shows" or "nobody has studied" something.

中文：操作上分四步。第一步定義問題與邊界：例如「Gaia DR3 白矮星樣本中，初始—最終質量關係的散佈有多少來自金屬豐度、多少來自選擇效應」，邊界包括年代、樣本來源與量測方法。第二步多渠道搜尋：關鍵詞搜尋之外，用 Wohlin 2014 討論的滾雪球法追蹤引用與被引文獻，因為關鍵詞會漏掉用不同術語描述同一現象的論文。第三步逐篇抽取結構化欄位：樣本大小、選擇函數、系統誤差處理、關鍵假設、主要結果與不確定度。第四步綜述而非羅列：按爭議軸線組織段落，每段先給判斷、再給證據、最後指出缺口。

English: Operationally there are four steps. First, define the question and boundaries, for example how much scatter in the white-dwarf initial–final mass relation in Gaia DR3 comes from metallicity versus selection effects, including era, sample source, and measurement method. Second, search through multiple channels: beyond keywords, use the snowballing approach discussed by Wohlin 2014, following references and citations, because keywords miss papers using different terminology for the same phenomenon. Third, extract structured fields per paper: sample size, selection function, systematics treatment, key assumptions, headline result, and uncertainty. Fourth, synthesise rather than list: organise paragraphs by axes of dispute, each giving judgement first, evidence second, gap last.

中文：判斷綜述品質有三個快速檢驗。其一，讀者能否由你的表格重建每篇論文為何得到不同結論；其二，你的缺口陳述是否具體到可以轉化成研究問題，例如「所有研究都用同一校準」比「研究不足」有用得多；其三，你是否公平呈現與自己假設相反的最強證據。只引用支持自己的文獻，在審稿人眼中不是綜述，而是宣傳。把反面證據寫得比對手還清楚，反而顯示你理解問題的難度，也讓你的方法選擇顯得是針對真實困難而設計。

English: Three quick tests judge synthesis quality. Can the reader reconstruct from your table why each paper reached a different conclusion? Is your gap statement specific enough to become a research question — "every study uses the same calibration" beats "research is insufficient"? Do you present the strongest evidence against your own hypothesis fairly? Citing only supportive literature reads to reviewers as advertising, not synthesis. Stating opposing evidence more clearly than opponents do shows you understand the difficulty and makes your method look designed for a real problem.

| 欄位 Field | 要記錄甚麼 What to record | 為何重要 Why it matters |
|---|---|---|
| 樣本 Sample | 來源、大小、選擇條件 | 判斷選擇效應與外推範圍 |
| 方法 Method | 模型、校準、先驗 | 判斷結論對假設的敏感度 |
| 系統誤差 Systematics | 主導誤差與估計方式 | 判斷衝突是否來自儀器 |
| 結果 Result | 數值、不確定度、顯著性 | 判斷效應量而非只看 p 值 |
| 未做之事 Omissions | 作者承認與未承認的限制 | 定位真正的研究缺口 |

```mermaid
graph TD
    A[Define question 定義問題] --> B[Search databases 數據庫搜尋]
    B --> C[Snowball citations 滾雪球追蹤引用]
    C --> D[Screen and record reasons 篩選並記錄理由]
    D --> E[Extract structured fields 抽取結構化欄位]
    E --> F[Map agreements and conflicts 繪製一致與衝突]
    F --> G[State actionable gap 陳述可行動缺口]
```

### Deep Dive 2：研究設計 Research Design

中文：研究設計是把問題翻譯成證據的工程。Campbell 1963 與 Stanley 1963 的經典框架把設計分成實驗、準實驗與非實驗，並用內部效度與外部效度評估設計：內部效度問「觀察到的差異是否真的由你聲稱的原因造成」，外部效度問「結論能否推廣到你聲稱的族群」。物理學中隨機對照實驗不總是可行——你不能隨機分配恆星的金屬豐度——但對照、盲法、校準樣本與負控制的思想完全適用：ATLAS 搜尋新粒子時用控制區估計背景、用盲法凍結選擇條件，正是為了保護內部效度。

English: Research design is the engineering that translates a question into evidence. The classic framework of Campbell 1963 and Stanley 1963 divides designs into experimental, quasi-experimental, and non-experimental, judging them by internal validity — did the claimed cause really produce the difference — and external validity — does the conclusion generalise to the claimed population? Randomised trials are not always possible in physics; you cannot randomise stellar metallicity. But controls, blinding, calibration samples, and negative controls apply directly: ATLAS estimates backgrounds in control regions and freezes selections blinded precisely to protect internal validity.

中文：Pearl 2009 的因果圖語言補上另一層紀律：把變量畫成節點、因果關係畫成箭頭，混雜因子、中介變量與碰撞因子一目了然，哪些變量該控制、哪些控制了反而引入偏差，可以由圖的結構判定，而不是靠直覺。設計階段最常見的致命錯誤有三種：一是問題與方法錯配，例如用相關分析回答因果問題；二是沒有預先定義主要終點，事後在多個結果中挑最顯著的報告；三是樣本量由方便決定而非功效分析決定，結果得到無法分辨假設的模糊數據。

English: The causal-graph language of Pearl 2009 adds another discipline: variables become nodes, causal relations arrows, and confounders, mediators, and colliders become visible; which variables to control, and which controls induce bias, follows from graph structure rather than intuition. Three fatal design errors recur: mismatch between question and method, such as answering a causal question with correlation; no pre-defined primary endpoint, so the most significant of many outcomes is reported afterwards; and sample size set by convenience rather than power analysis, yielding data too ambiguous to separate hypotheses.

中文：好的設計文件應該在收集數據前回答六件事：主要假設與競爭假設各是甚麼、甚麼觀測量能分辨它們、樣本如何選且選擇函數如何建模、主導系統誤差是甚麼並如何用控制樣本約束、分析計劃與停止規則是甚麼、若結果為零或與預期相反將如何詮釋。把這六件事寫成一頁設計摘要，請同行在你投入半年之前挑刺，成本遠低於事後補救。設計不是官僚程序，而是把最貴的錯誤提前到最便宜的階段發現。

English: A good design document answers six things before data collection: the main and competing hypotheses; which observable separates them; how the sample is selected and its selection function modelled; the dominant systematic and how control samples constrain it; the analysis plan and stopping rule; and how a null or contrary result will be interpreted. Write these as a one-page design summary and invite peers to attack it before you invest six months; the cost is far below post hoc repair. Design is not bureaucracy; it moves the most expensive mistakes to the cheapest stage.

```mermaid
graph TD
    A[Hypotheses 競爭假設] --> B[Observable 分辨觀測量]
    B --> C[Sample and selection 樣本與選擇函數]
    C --> D[Controls and blinding 對照與盲法]
    D --> E[Power analysis 功效分析]
    E --> F[Preregistered analysis 預註冊分析]
    F --> G[Interpretation rules 詮釋規則]
```

### Deep Dive 3：數據分析與可重現性 Data Analysis and Reproducibility

中文：數據分析的第一原則是：分析選擇本身是研究結果的一部分，必須可審查。Simmons 2011、Nelson 2011 與 Simonsohn 2011 指出，研究者的自由度——何時停止收集數據、排除哪些異常值、報告哪些子群——足以把假陽性率從名義上的百分之五推高到遠超百分之五，即使每一步看似合理。Open Science Collaboration 2015 嘗試重現一百項心理學研究，成功率遠低於原始顯著率，震撼了整個科學界；物理學有更強的儀器校準與盲法傳統，但面對大數據、機器學習與多重比較時，同樣的自由度問題以新形式出現。

English: The first principle of analysis: analytic choices are part of the result and must be auditable. Simmons 2011, Nelson 2011, and Simonsohn 2011 showed that researcher degrees of freedom — when to stop collecting, which outliers to exclude, which subgroups to report — can push false-positive rates far above the nominal five percent even when each step looks reasonable. The Open Science Collaboration 2015 replication of one hundred psychology studies succeeded far less often than original significance implied, shaking science broadly. Physics has stronger calibration and blinding traditions, but big data, machine learning, and multiple comparisons reintroduce the same degrees of freedom in new forms.

中文：可重現性的實務堆疊包括：版本控制的程式碼、固定隨機種子與軟件版本、由原始數據到圖表的一鍵流水線、數據字典與處理日誌、以及把探索性分析與確認性分析明確分開。Benjamini 1995 與 Hochberg 1995 的錯誤發現率控制提醒我們，當同時檢驗許多假設時，逐個使用百分之五門檻會製造大量假發現；天文巡天中同時搜尋上萬個像素的源、基因組學中同時檢驗上萬個位點，都必須做多重比較修正。報告結果時，效應量與置信區間比單獨的 p 值包含更多資訊：p 值只說「與零假設多不相容」，效應量才說「效應有多大、是否值得在意」。

English: The practical reproducibility stack includes version-controlled code, fixed random seeds and software versions, a one-command pipeline from raw data to figures, a data dictionary and processing log, and a clear separation of exploratory from confirmatory analysis. The false-discovery-rate control of Benjamini 1995 and Hochberg 1995 warns that testing many hypotheses at five percent each manufactures false discoveries; astronomical surveys searching ten thousand pixels and genomics testing ten thousand loci both need multiple-comparison correction. Report effect sizes with confidence intervals, not p-values alone: a p-value says how incompatible data are with the null, while effect size says how large the effect is and whether it matters.

中文：敏感度分析是分析誠信的試金石：換一個合理先驗、換一組選擇條件、排除最有影響力的子樣本，結論是否仍然成立？若結論只在某個狹窄的分析選擇下成立，它就是脆弱的，應該如實報告脆弱性，而不是把那個選擇包裝成唯一正確。穩健的結論經得起合理的擾動；脆弱的結論需要更多數據或更保守的措辭。把敏感度分析寫進論文主文而非藏在附錄，是成熟研究者的標誌。

English: Sensitivity analysis is the touchstone of analytic honesty: change a reasonable prior, change selection cuts, drop the most influential subsample — does the conclusion survive? If it holds only under one narrow analytic choice, it is fragile and should be reported as fragile, not packaged as uniquely correct. Robust conclusions withstand reasonable perturbations; fragile ones need more data or more conservative wording. Putting sensitivity analysis in the main text rather than hiding it in an appendix marks a mature researcher.

```mermaid
graph TD
    A[Raw data 原始數據] --> B[Versioned pipeline 版本化流水線]
    B --> C[Exploratory analysis 探索分析]
    B --> D[Confirmatory analysis 確認分析]
    C --> E[Label as post hoc 標明事後生成]
    D --> F[Preregistered tests 預註冊檢驗]
    E --> G[Effect size and interval 效應量與區間]
    F --> G
    G --> H[Sensitivity analysis 敏感度分析]
```

### Deep Dive 4：學術寫作 Academic Writing

中文：學術寫作的本質是降低讀者理解你證據的成本。Gopen 1990 與 Swan 1990 在《The Science of Scientific Writing》中指出，讀者對句子的期待——已知資訊在前、新資訊在後、主語位置放主題、句末位置放強調點——若被違反，即使內容正確也會顯得晦澀。IMRaD 結構（引言、方法、結果、討論）之所以成為標準，不是因為編輯喜歡格式，而是因為它對應讀者的四個問題：為何做、如何做、發現甚麼、意味著甚麼。每一節只回答自己的問題，論文就清晰；把詮釋混進結果、把方法細節塞進引言，讀者便要自己重組邏輯。

English: Academic writing lowers the reader's cost of understanding your evidence. Gopen 1990 and Swan 1990, in *The Science of Scientific Writing*, showed that violating reader expectations — old information before new, topic in subject position, emphasis at sentence end — makes even correct content feel obscure. The IMRaD structure became standard not because editors love format but because it answers four reader questions: why, how, what was found, and what it means. Each section answering only its own question yields clarity; mixing interpretation into results or methods into the introduction forces readers to rebuild the logic themselves.

中文：寫作流程上，先寫圖表與圖注，再寫結果段落圍繞圖表，然後寫方法使結果可重現，最後寫引言與討論把故事框起來，摘要永遠最後寫。圖表標題應陳述結論而非只描述內容：「金屬豐度解釋三成散佈」比「散佈圖」有用。段落層面，每段第一句給判斷、其後給證據、末句給過渡；句子層面，一句一個主張，刪去不承擔資訊的詞。Day 1979 的寫作指南至今仍適用：科學論文不是文學表演，清晰本身就是美德。

English: In workflow, write figures and captions first, then results paragraphs around them, then methods sufficient for reproduction, then introduction and discussion to frame the story, and the abstract last. Figure titles should state conclusions, not merely describe content: "Metallicity explains thirty percent of the scatter" beats "Scatter plot". At paragraph level, first sentence judgement, then evidence, then transition; at sentence level, one claim per sentence, deleting words carrying no information. The guidance of Day 1979 still holds: a scientific paper is not literary performance; clarity itself is the virtue.

中文：修改是寫作的主體而非收尾。第一稿求完整，第二稿求結構——段落順序是否符合論證邏輯，第三稿求句子——主語是否明確、指代是否含糊，第四稿求數字一致——正文、圖表、摘要中的同一數字是否相同。請同行讀草稿時給出具體任務：「請指出哪一段你讀了兩遍」比「請給意見」有用。寫作能力是研究者最可遷移的技能：計劃書、論文、基金申請、審稿回覆、演講稿，全部建立在同一套清晰表達的紀律之上。

English: Revision is the main body of writing, not the cleanup. Draft one for completeness, draft two for structure — does paragraph order follow argument logic — draft three for sentences — clear subjects, unambiguous references — draft four for numerical consistency across text, figures, and abstract. Give peer readers a concrete task: "mark any paragraph you read twice" beats "please comment". Writing is the most transferable research skill: proposals, papers, grants, reviewer responses, and talks all rest on the same discipline of clear expression.

```mermaid
graph TD
    A[Figures and captions 圖表與圖注] --> B[Results 結果]
    B --> C[Methods 方法]
    C --> D[Introduction 引言]
    D --> E[Discussion 討論]
    E --> F[Abstract last 摘要最後]
    F --> G[Revise structure 修結構]
    G --> H[Revise sentences 修句子]
    H --> I[Check numbers 核數字]
```

### Deep Dive 5：同儕審查與發表 Peer Review and Publication

中文：同儕審查是科學的質量控制系統，其倫理底座是 Merton 1942 的有組織懷疑：主張在被接受前必須經受同行檢驗。Bornmann 2011 的回顧顯示，審查能篩除明顯錯誤與過度宣稱，但一致性有限、也可能保守地壓制新穎想法；因此審查是必要但不完美的過濾器，預印本、開放審查與發表後評論是對它的補充而非替代。理解審查的不完美，幫助作者把「被拒」詮釋為資訊而非判決：拒稿意見中關於方法漏洞的部分通常值得認真對待，關於品味的部分則可選擇性接受。

English: Peer review is science's quality-control system, ethically grounded in the organised scepticism of Merton 1942: claims must survive peer scrutiny before acceptance. The review by Bornmann 2011 shows refereeing filters clear errors and overclaiming but with limited consistency and possible conservatism toward novelty; it is a necessary but imperfect filter, complemented rather than replaced by preprints, open review, and post-publication commentary. Understanding its imperfection helps authors read rejection as information, not verdict: comments about methodological holes usually deserve serious attention, comments about taste can be accepted selectively.

中文：投稿策略包括選刊匹配：期刊的讀者群、審查速度、開放取用政策與費用，應該與論文的受眾和時間需求匹配，而不是盲目追求影響因子。回覆審稿意見的紀律是逐點回應：引用原意見、說明修改位置、若不同意則給證據而非情緒；禮貌而堅定，不防禦、不含糊、不偷偷改動未被指出的結論。發表後的工作同樣重要：數據與程式碼附 DOI 存檔、勘誤及時發布、被質疑時公開回應，這些決定論文的長期可信度。

English: Submission strategy means journal matching: readership, review speed, open-access policy, and fees should fit the paper's audience and timing rather than chasing impact factor blindly. Responding to reviewers requires point-by-point discipline: quote the comment, state where the change was made, and if disagreeing, give evidence rather than emotion — polite, firm, neither defensive nor vague, and never silently altering unflagged conclusions. Post-publication work matters equally: archive data and code with DOIs, publish corrections promptly, and answer challenges publicly; these determine long-term credibility.

中文：研究誠信是發表的底線：不捏造、不篡改、不剽竊，作者資格按實質貢獻而非地位，利益衝突如實申報，同一工作不重複投稿。這些規則看似消極，實則保護作者自己：一次誠信事故足以終結職業生涯，而誠信記錄是學術共同體中唯一不可速成的資產。當規則邊界模糊時，選擇更透明的做法並記錄理由；透明幾乎永遠是正確答案。

English: Research integrity is the floor of publication: no fabrication, falsification, or plagiarism; authorship by substantive contribution, not status; conflicts of interest declared; no duplicate submission of the same work. These rules look negative but protect the author: one integrity incident can end a career, and an integrity record is the one academic asset that cannot be built quickly. When boundaries are ambiguous, choose the more transparent option and record the reason; transparency is almost always the right answer.

```mermaid
graph TD
    A[Manuscript 稿件] --> B[Journal matching 選刊匹配]
    B --> C[Peer review 同儕審查]
    C --> D{Decision 決定}
    D -->|Revise 修改| E[Point-by-point response 逐點回覆]
    E --> C
    D -->|Accept 接受| F[Publish with DOI 發表]
    D -->|Reject 拒絕| G[Revise and resubmit 修改再投]
    F --> H[Archive data and code 存檔數據程式碼]
```

## 形式化模型 Formal Models：功效、效應量與貝葉斯更新

中文：以下四個模型是本課的定量骨架。第一，統計功效與樣本數。檢驗零假設時，第一類錯誤率 $\alpha$ 是零假設為真卻拒絕它的機率，第二類錯誤率 $\beta$ 是效應存在卻未能拒絕零假設的機率，功效定義為 $1-\beta$。Cohen 1988 系統化了功效分析：給定效應量、顯著水準與期望功效，所需樣本數被決定；反過來，給定樣本數，能偵測的最小效應也被決定。設計階段先算功效，等於在花錢收集數據之前先知道這批數據能回答多小的問題。

English: Four models form the quantitative skeleton. First, statistical power and sample size. The Type I error rate $\alpha$ is rejecting a true null; the Type II rate $\beta$ is failing to reject when an effect exists; power is $1-\beta$. Cohen 1988 systematised power analysis: given effect size, significance level, and desired power, required sample size is determined; conversely, given sample size, the smallest detectable effect is determined. Computing power at design stage means knowing, before spending on data, how small a question the data can answer.

$$1-\beta = P(\text{reject }H_0 \mid H_1\ \text{true}), \qquad n \approx \frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2}{d^2}$$

中文：上式是兩組比較、每組樣本數 $n$ 的正態近似，其中 $d$ 是標準化效應量，$z$ 是標準正態分位數。取 $\alpha=0.05$（雙側 $z_{0.975}=1.96$）、功效 $0.80$（$z_{0.80}=0.84$），分子為 $2(1.96+0.84)^2=15.68$。若 $d=0.5$（中效應），每組需 $15.68/0.25\approx63$ 個樣本；若 $d=0.2$（小效應），每組需 $15.68/0.04=392$ 個。效應量減半，樣本數變四倍——這是功效分析最重要的一課：偵測小效應的成本按效應平方的倒數增長，預算有限時必須誠實面對能偵測甚麼、不能偵測甚麼。

English: The formula is the normal approximation for per-group sample size $n$ in a two-group comparison, with standardised effect $d$ and normal quantiles $z$. With $\alpha=0.05$ two-sided ($z_{0.975}=1.96$) and power $0.80$ ($z_{0.80}=0.84$), the numerator is $2(1.96+0.84)^2=15.68$. For $d=0.5$ (medium), each group needs $15.68/0.25\approx63$; for $d=0.2$ (small), $15.68/0.04=392$. Halving the effect quadruples the sample: detecting small effects costs inversely with the square of effect size, and limited budgets must honestly face what can and cannot be detected.

中文：第二，效應量。Cohen 1988 定義的 $d$ 是兩組均值差除以合併標準差，把效應放在與量測單位無關的尺度上，使不同研究可以比較與統合。物理學中對應概念是信號相對背景漲落的倍數：粒子物理的發現門檻五個標準差，本質上是要求效應量大到假陽性機率約三百五十萬分之一。報告效應量時必須同時報告不確定度，因為小樣本的效應量估計本身噪聲很大，顯著的小樣本結果往往高估真效應，這就是所謂贏家詛咒。

English: Second, effect size. The $d$ of Cohen 1988 divides the mean difference by pooled standard deviation, placing effects on a unit-free scale so studies can be compared and pooled. The physics analogue is signal relative to background fluctuation: the five-standard-deviation discovery threshold in particle physics demands an effect so large that false positives occur about once in three and a half million. Always report uncertainty with effect size, because small-sample estimates are noisy and significant small-sample results tend to overestimate the true effect — the winner's curse.

$$d = \frac{\bar{x}_1-\bar{x}_2}{s_{\text{pooled}}}, \qquad s_{\text{pooled}} = \sqrt{\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}}$$

中文：第三，貝葉斯更新。貝葉斯定理把證據如何改變信念寫成精確規則：後驗正比於似然乘先驗。兩個競爭模型的比較由貝葉斯因子給出，即兩模型邊際似然之比；Jeffreys 1961 的尺度把貝葉斯因子大於十視為強證據、大於一百視為決定性證據。貝葉斯框架的優勢是直接回答研究者真正想問的問題——給定數據，假設有多可信——代價是必須明確寫出先驗，並檢驗結論對先驗的敏感度。

English: Third, Bayesian updating. Bayes' theorem states exactly how evidence changes belief: posterior proportional to likelihood times prior. Comparing two models uses the Bayes factor, the ratio of marginal likelihoods; the scale of Jeffreys 1961 treats factors above ten as strong evidence and above one hundred as decisive. The Bayesian advantage is answering the question researchers actually ask — given the data, how credible is the hypothesis — at the cost of stating priors explicitly and testing sensitivity to them.

$$P(H\mid D) = \frac{P(D\mid H)\,P(H)}{P(D)}, \qquad B_{12} = \frac{P(D\mid H_1)}{P(D\mid H_2)}, \qquad \frac{P(H_1\mid D)}{P(H_2\mid D)} = B_{12}\,\frac{P(H_1)}{P(H_2)}$$

中文：數值例子：某新粒子搜尋的先驗賠率取一比九十九，即先驗機率百分之一；數據給出貝葉斯因子五十，則後驗賠率為五十比九十九，後驗機率約百分之三十四。證據雖強，先驗太低，結論仍未過半——這正是「非凡主張需要非凡證據」的定量版本，也是為何單一實驗的異常通常需要獨立重現才被接受。第四，多重比較與錯誤發現率：同時檢驗 $m$ 個假設時，Benjamini 1995 與 Hochberg 1995 程序把 p 值排序，拒絕所有滿足下式的假設，從而把假發現比例控制在 $q$ 以內。

English: Numerical example: prior odds of one to ninety-nine for a new particle, a one percent prior probability; data give a Bayes factor of fifty, so posterior odds are fifty to ninety-nine, about thirty-four percent. Strong evidence with a low prior still falls short of even odds — the quantitative form of "extraordinary claims require extraordinary evidence", and why single-experiment anomalies need independent replication. Fourth, multiple comparisons: testing $m$ hypotheses, the procedure of Benjamini 1995 and Hochberg 1995 sorts p-values and rejects those satisfying the inequality below, controlling the false-discovery proportion at $q$.

$$p_{(i)} \le \frac{i}{m}\,q \qquad (i=1,\dots,m)$$

```mermaid
graph TD
    A[Prior belief 先驗信念] --> B[Likelihood from data 數據似然]
    B --> C[Posterior belief 後驗信念]
    C --> D{Strong enough? 證據足夠?}
    D -->|Yes 是| E[Publish claim 發表主張]
    D -->|No 否| F[Collect more data 收集更多數據]
    F --> B
```

## 十條編號詳解 Worked Solutions 1–10

### 詳解 1：判斷研究問題是否「好」——FINER 與可處理性

中文：情境：你有六個月，想研究「機器學習能否改善引力波搜尋靈敏度」。FINER 準則源自 Hulley 等人的臨床研究設計傳統，要求問題可行、有趣、新穎、合倫理、相關。逐項檢驗：可行性——是否有公開數據（如 LIGO 開放數據）、計算資源與導師專長；有趣——答案是否改變你或領域的下一步；新穎——文獻綜述是否顯示已有同等研究；倫理——數據授權與署名安排是否清楚；相關——結果是否連接到探測器靈敏度或天體物理產出。再加可處理性拆解：把六個月分成文獻與試點一個月、主體實驗三個月、分析一個月、寫作一個月，任何一環節需要的新技能超過兩週學習量，範圍就要縮小。

English: Scenario: six months to study whether machine learning improves gravitational-wave search sensitivity. FINER, from the clinical-design tradition of Hulley and colleagues, requires a question to be Feasible, Interesting, Novel, Ethical, and Relevant. Check each: feasibility — open data such as LIGO releases, computing, supervisor expertise; interest — would the answer change next steps; novelty — does synthesis show equivalent work exists; ethics — data licences and authorship clear; relevance — does the result connect to detector sensitivity or astrophysical yield? Add tractability: split six months into one month literature and pilot, three months main experiment, one month analysis, one month writing; any component needing more than two weeks of new-skill learning forces scope reduction.

中文：把問題改寫成可證偽形式：「在固定假警報率下，卷積網絡對雙中子星合併信號的偵測效率是否比匹配濾波高至少百分之五」——有比較對象、有量化門檻、有失敗條件。好問題的標誌不是宏大，而是六個月後無論結果正負，你都能寫出一句有資訊量的結論。

English: Rewrite falsifiably: at fixed false-alarm rate, does a convolutional network detect binary neutron-star mergers at least five percent more efficiently than matched filtering — with comparator, quantitative threshold, and failure condition. A good question is not grand; it guarantees that after six months, positive or negative, you can write one informative conclusion sentence.

### 詳解 2：零結果的價值——XENON1T 與 WIMP 截面限制

中文：情境：暗物質直接探測實驗運行數年，沒有看到超出背景的事件，學生覺得「甚麼都沒發現」。事實上零結果給出參數空間的排除邊界：XENON1T 合作組 2018 年發表的結果把自旋無關 WIMP—核子散射截面限制推到約 $10^{-46}$ 平方厘米量級（WIMP 質量約 30 GeV/$c^2$ 附近），排除了此前仍被允許的一大片模型空間。後續理論與實驗設計都以這條邊界為起點，零結果因此是可引用的定量貢獻，而非失敗記錄。

English: Scenario: a dark-matter direct-detection experiment runs for years, sees no events above background, and the student feels nothing was found. In fact a null result draws an exclusion boundary in parameter space: the XENON1T collaboration in 2018 pushed spin-independent WIMP–nucleon cross-section limits to roughly $10^{-46}$ square centimetres near WIMP mass 30 GeV/$c^2$, excluding a large region of previously allowed models. Later theory and experiment design start from that boundary, making the null result a citable quantitative contribution, not a failure record.

中文：零結果有價值的三個條件：靈敏度事先量化（功效或預期限制曲線）、背景模型可信（控制區驗證）、結果完整報告（包括不顯著的通道）。出版偏倚——只發表正結果——會扭曲整個領域的證據圖像，這正是預註冊與結果無關的發表模式試圖修正的問題。寫零結果論文時，主圖是限制曲線與既有邊界的比較，討論重點是哪些模型被排除、下一步靈敏度需要提高多少。

English: Three conditions make null results valuable: sensitivity quantified in advance via power or expected-limit curves; a credible background model validated in control regions; and complete reporting including non-significant channels. Publication bias — publishing only positives — distorts a field's evidence picture, which preregistration and results-blind publication try to fix. In a null-result paper, the main figure compares the limit curve with existing boundaries, and discussion focuses on which models are excluded and how much sensitivity must improve next.

### 詳解 3：裁決衝突論文——統合分析與異質性

中文：情境：LSND 實驗報告中微子振盪異常，MiniBooNE 結果部分支持、部分矛盾，學生問「到底信誰」。裁決步驟：先系統性收集所有相關研究並抽取效應量與不確定度；再做統合分析把效應量加權合併，權重通常取方差倒數；同時用異質性檢驗判斷各研究間的差異是否超出抽樣噪聲——Cochran 1954 的 Q 統計量與 Higgins 2003 等人的 $I^2$ 指標是標準工具。若異質性高，合併平均數本身意義有限，應改用隨機效應模型並追查異質性來源：能量範圍、探測器技術、背景估計方法。

English: Scenario: LSND reported a neutrino-oscillation anomaly, MiniBooNE partly supports and partly contradicts, and the student asks whom to believe. Adjudication steps: systematically collect all relevant studies and extract effect sizes with uncertainties; meta-analyse by inverse-variance weighting; test heterogeneity — whether between-study differences exceed sampling noise — using the Q statistic of Cochran 1954 and the $I^2$ index of Higgins 2003 and colleagues. High heterogeneity makes the pooled mean itself questionable; switch to random-effects models and hunt the heterogeneity source: energy range, detector technology, background estimation.

$$Q = \sum_i w_i\left(\hat{\theta}_i-\hat{\theta}\right)^2, \qquad I^2 = \max\left(0,\frac{Q-(k-1)}{Q}\right)\times100\%$$

中文：$I^2$ 接近零表示差異主要來自抽樣噪聲，接近百分之百表示真實效應因研究而異。最終裁決往往不是選邊，而是結論「現有證據不一致，關鍵在於某個系統誤差，下一代實驗需要針對它設計」——這本身就是有價值的研究結論，也直接生成下一個研究問題。

English: $I^2$ near zero means differences are mostly sampling noise; near one hundred percent means true effects genuinely vary across studies. Final adjudication is often not choosing a side but concluding that evidence is inconsistent, a particular systematic is the crux, and the next experiment must target it — itself a valuable conclusion that directly generates the next research question.

### 詳解 4：研究倫理不是文書——IRB、IACUC 與職業風險

中文：情境：學生覺得倫理審查只是填表。事實上倫理制度保護三方：受試者與動物、研究者本人、以及證據的可信度。涉及人類受試者的研究需經機構審查委員會（IRB）批准，核心是知情同意、風險最小化與隱私保護；涉及動物的研究需經 IACUC 審查，遵循替代、減少、優化三原則。物理學雖少涉及人類受試者，但數據誠信、作者資格、利益衝突與雙重用途知識（例如可被武器化的研究）同樣屬於倫理範圍。

English: Scenario: a student treats ethics review as form-filling. In fact ethics systems protect three parties: subjects and animals, the researcher, and the credibility of evidence. Human-subjects research needs Institutional Review Board approval centred on informed consent, risk minimisation, and privacy; animal research needs IACUC review under replacement, reduction, and refinement. Physics rarely involves human subjects, but data integrity, authorship, conflicts of interest, and dual-use knowledge — research that could be weaponised — are equally ethical territory.

中文：倫理失守的代價不對稱：捏造數據、剽竊、未申報利益衝突一旦查實，論文撤稿、基金追回、職位喪失，且記錄跟隨終身。相反，事前諮詢倫理委員會、記錄決策理由、主動申報衝突，成本極低。倫理不是研究的外部約束，而是研究者保護自己職業資產的內部紀律；把倫理問題當設計問題在計劃階段解決，永遠比事後辯護便宜。

English: Ethics failures have asymmetric costs: fabrication, plagiarism, or undeclared conflicts, once confirmed, mean retractions, revoked funding, lost positions, and a permanent record. Consulting ethics boards in advance, documenting decisions, and declaring conflicts costs almost nothing. Ethics is not an external constraint on research but internal discipline protecting the researcher's career assets; solving ethical questions at design stage is always cheaper than defending them afterwards.

### 詳解 5：初步數據後的下一步——序貫分析與適應性設計

中文：情境：試點數據顯示效應比預期小，你想「再多收集一點數據看看」。未經計劃的反覆查看會膨脹第一類錯誤：每多看一次並在顯著時停止，假陽性機率就上升。Pocock 1977 的序貫設計給出解法：預先定好查看時點與每次的顯著門檻，使總錯誤率保持在名義水平；O'Brien 1979 與 Fleming 1979 的邊界則在早期要求極強證據、後期接近常規門檻，更適合多數實驗。

English: Scenario: pilot data show a smaller effect than expected and you want to collect a bit more and look again. Unplanned repeated peeking inflates Type I error: each extra look with stopping when significant raises false-positive probability. The sequential design of Pocock 1977 pre-specifies look times and per-look thresholds so total error stays nominal; the boundaries of O'Brien 1979 and Fleming 1979 demand very strong evidence early and approach conventional thresholds later, suiting most experiments.

中文：適應性設計進一步允許按預先寫明的規則調整樣本量、劑量或子群，但規則必須在看數據前寫明並在分析時校正。實務決策框架：先問初步效應的置信區間是否仍包含有意義的效應量；若區間已排除有意義效應，停止並報告零結果；若區間太寬，按功效公式計算追加樣本並預註冊序貫計劃；若效應方向與假設相反，先檢查系統誤差再考慮新假設，且新假設需要新數據確認。

English: Adaptive designs further allow pre-written rules to adjust sample size, dose, or subgroups, but rules must be written before seeing data and corrected for in analysis. Practical framework: does the pilot confidence interval still contain a meaningful effect? If it excludes meaningful effects, stop and report the null. If too wide, compute additional sample from the power formula and preregister a sequential plan. If the effect points opposite to hypothesis, check systematics first; any new hypothesis needs new data for confirmation.

### 詳解 6：寫能「賣」出工作的摘要——五段式結構

中文：情境：論文完成，摘要寫成方法流水帳。五段式摘要每段一句至兩句：背景與缺口、問題與方法、主要結果（帶數字）、詮釋、意義與下一步。以白矮星研究為例：「初始—最終質量關係的散佈來源未明（背景）。我們用階層貝葉斯模型分析 Gaia DR3 的一千二百顆白矮星，顯式建模選擇效應（方法）。金屬豐度解釋約三成散佈，選擇效應解釋約四成（結果）。此前文獻高估了金屬豐度作用（詮釋）。恆星演化模型應把選擇函數納入比較流程（意義）。」

English: Scenario: the paper is done but the abstract reads as a methods diary. The five-part abstract uses one or two sentences each: background and gap; question and method; main result with numbers; interpretation; significance and next step. White-dwarf example: the source of scatter in the initial–final mass relation is unresolved (background). We analysed 1,200 Gaia DR3 white dwarfs with a hierarchical Bayesian model explicitly modelling selection effects (method). Metallicity explains about thirty percent of scatter, selection about forty percent (result). Prior literature overestimated the metallicity role (interpretation). Stellar-evolution comparisons should include selection functions (significance).

中文：檢驗標準：只讀摘要的同行能否回答「做了甚麼、發現甚麼、為何重要」；數字是否與正文一致；有沒有未經正文支持的宣稱。摘要是論文被引用與否的第一道門，值得投入與一節正文相當的修改時間。

English: Test: can a peer reading only the abstract answer what was done, what was found, and why it matters; do numbers match the text; are there claims the text does not support? The abstract is the first gate to citation and deserves revision time equal to a full section.

### 詳解 7：為何六個月通常不夠——真實時間拆解

中文：情境：計劃書寫「六個月完成數據收集、分析與寫作」，導師搖頭。真實拆解通常是：文獻與試點佔六分之一到四分之一，因為試點必然暴露儀器、數據格式或假設問題；主體工作佔三分之一到二分之一；分析與敏感度檢驗佔四分之一，因為第一版結果幾乎總需要追查異常；寫作與修改佔六分之一到四分之一，因為圖表、回覆意見與數字核對不能壓縮。此外還要預留緩衝應對設備故障、數據延遲與合作者排期——Hofstadter 定律提醒我們，事情總比預期久，即使把這條定律算進去也一樣。

English: Scenario: a proposal promises data collection, analysis, and writing in six months; the supervisor shakes her head. Realistic breakdown: literature and pilot take a sixth to a quarter, because pilots inevitably expose instrument, data-format, or assumption problems; main work a third to a half; analysis and sensitivity checks a quarter, because first results almost always need anomaly investigation; writing and revision a sixth to a quarter, because figures, responses, and number-checking cannot be compressed. Add buffer for equipment failure, data delays, and collaborator schedules — Hofstadter's law warns things take longer than expected even accounting for the law.

中文：應對方法不是加班，而是縮小範圍與平行化：試點期間就寫方法節、分析流水線在主體數據到達前用模擬數據建好、圖表模板預先定稿。計劃書中給出含緩衝的時間表與里程碑檢查點，審查者會視為成熟而非保守。

English: The remedy is not overtime but scope reduction and parallelisation: write methods during the pilot, build the analysis pipeline on simulated data before main data arrive, finalise figure templates early. A timeline with buffer and milestone checkpoints reads to reviewers as maturity, not conservatism.

### 詳解 8：基金申請的方法論證——NIH 與 NSF 準則

中文：情境：申請書把方法寫成設備清單。NIH 評審準則強調意義、創新、方法嚴謹性與研究者與環境匹配；NSF 強調智識價值與更廣影響。兩者共同要求方法論證回答：為何此方法能回答此問題、替代方法為何不足、主導風險是甚麼、備選方案是甚麼、初步數據是否證明可行性。把功效分析、系統誤差預算與里程碑寫進申請，等於向評審證明你已想過失敗模式。

English: Scenario: a proposal writes methods as an equipment list. NIH criteria emphasise significance, innovation, methodological rigour, and investigator–environment fit; NSF emphasises intellectual merit and broader impacts. Both demand methodological justification answering: why this method answers this question, why alternatives fall short, what the dominant risks are, what the fallback plans are, and whether preliminary data prove feasibility. Including power analysis, a systematics budget, and milestones proves to reviewers that you have thought through failure modes.

中文：常見扣分點：問題重要但方法只能給出相關性證據；樣本量無功效依據；時間表無緩衝；創新宣稱與文獻綜述矛盾。寫申請時假設評審只讀摘要、圖表與每節第一段——把最強論證放在這些位置，細節留給附錄式段落。基金寫作本質上是把研究設計翻譯成評審的評分語言。

English: Common deductions: an important question whose method yields only correlational evidence; sample size without power justification; timelines without buffer; innovation claims contradicting the literature review. Assume reviewers read the abstract, figures, and first paragraph of each section; place the strongest arguments there and details later. Grant writing translates research design into the reviewers' scoring language.

### 詳解 9：統計功效如何影響設計——樣本數推導與物理例子

中文：情境：你想比較兩種光譜分類算法的準確率，預期差異五個百分點，手頭有一百個標記光譜。先把差異轉成效應量：若每組準確率標準差約十個百分點，$d=0.5$；由形式化模型公式，每組需約六十三個樣本，現有樣本若能均分則勉強足夠。若真實差異只有兩個百分點，$d=0.2$，每組需三百九十二個，現有數據的功效遠低於八成，結果大概率模糊——此時正確決策是擴大標記集、改用配對設計降低方差，或誠實把研究定位為試點。

English: Scenario: comparing two spectral-classification algorithms, expected accuracy difference five percentage points, one hundred labelled spectra available. Convert to effect size: if per-group standard deviation is about ten points, $d=0.5$; the formal-model formula requires about sixty-three per group, so current data barely suffice if split evenly. If the true difference is only two points, $d=0.2$, each group needs 392, power falls far below eighty percent, and results will likely be ambiguous — correct decisions are enlarging the labelled set, using a paired design to cut variance, or honestly framing the study as a pilot.

中文：功效不足的危害不只是「不顯著」：低功效研究即使得到顯著結果，效應量也系統性高估，後續重現往往失敗。設計時報告功效曲線而非單點數字，讓讀者看到在不同真效應下研究能分辨甚麼，是透明設計的標誌。物理學中對應做法是報告預期限制曲線與發現靈敏度，原理完全相同。

English: Low power harms beyond non-significance: significant results from low-power studies systematically overestimate effects and often fail to replicate. Reporting a power curve rather than a single number, showing what the study can resolve at different true effects, marks transparent design. Physics does the same with expected-limit curves and discovery sensitivity; the principle is identical.

### 詳解 10：研究職業的耐心——十年時間線

中文：情境：本科生問研究職業是否值得。典型時間線：博士四至六年，期間從執行他人問題過渡到提出自己的問題；博士後一至兩段、每段兩至三年，建立獨立研究方向與合作網絡；教職或研究職位後，前五年建立實驗室或團隊、爭取基金、指導學生。十年尺度上，單篇論文的成敗被平均掉，真正累積的是判斷力、聲譽與合作關係——這正是「耐心的耐心」含義：既要忍受單個項目數月無進展，也要忍受職業回報以年計的延遲。

English: Scenario: an undergraduate asks whether a research career is worth it. Typical timeline: a PhD of four to six years, transitioning from executing others' questions to posing your own; one or two postdocs of two to three years each, building an independent direction and network; then faculty or research posts, with the first five years building a group, winning funding, and mentoring students. On a decade scale, single papers average out; what accumulates is judgement, reputation, and collaborations — the meaning of patience about patience: tolerating months without progress on one project and years of delayed career returns.

中文：應對策略是把長期目標拆成可檢驗的短期里程碑：每學期一項技能、每年一篇投稿或等值產出、每個項目預先定義停止與轉向條件。同時保持可遷移技能——數據分析、寫作、項目管理——使職業選擇保持開放。耐心不是被動等待，而是在不確定回報下持續做正確的日常工作，並定期用證據校準方向。

English: Strategy: decompose long goals into checkable short milestones — one skill per term, one submission or equivalent output per year, pre-defined stop and pivot conditions per project — while maintaining transferable skills in data analysis, writing, and project management so options stay open. Patience is not passive waiting; it is doing the right daily work under uncertain returns and recalibrating direction with evidence at regular intervals.

## 結語 Conclusion

中文：PHYS 3090X 的全部訓練可以壓縮成一句話：把不確定性變成可管理的流程。問題用 FINER 檢驗，文獻用缺口地圖綜述，設計用對照、盲法與功效保護，分析用預註冊與敏感度分析約束，寫作用五段式摘要與 IMRaD 傳播，發表用逐點回覆與開放存檔完成。掌握這套流程，你面對的就不再是一片無標準答案的混沌，而是一系列可以逐個回答、逐個審查的具體問題。

English: All of PHYS 3090X compresses into one sentence: turn uncertainty into a manageable process. Test questions with FINER, synthesise literature into gap maps, protect design with controls, blinding, and power, constrain analysis with preregistration and sensitivity checks, communicate through five-part abstracts and IMRaD, and publish with point-by-point responses and open archiving. With this process, you no longer face chaos without an answer key, but a series of concrete questions that can be answered and audited one by one.
