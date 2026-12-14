# Folder Overview — BSc Physics Foundation（物理學士基礎階段總覽）

本文件是香港科技大學（HKUST）物理學士課程第一階段的資料夾總覽，涵蓋 1000 至 2000 級別的基礎科目，大部分安排在大學一年級與二年級修讀。它的目的不是取代任何一科的正式課程大綱，而是幫助自學者看清整個地圖：哪些科目是為非主修學生而設的通識入口，哪些是主修生必須打穩的普通物理序列，哪些則是通往現代物理與數學方法的橋樑。看清地圖之後，讀者便能按自己的背景選擇起點，避免在已經掌握的內容上重複用力，也避免跳過日後不可或缺的地基。

This document is a folder overview for Phase 1 of the BSc Physics programme at the Hong Kong University of Science and Technology (HKUST), covering 1000- to 2000-level foundation courses, most of them taken in Years 1 and 2. Its purpose is not to replace the official syllabus of any single course, but to help self-learners see the whole map: which courses are general-education entry points for non-majors, which form the general physics sequence that majors must master, and which act as bridges toward modern physics and mathematical methods. With the map in view, readers can choose a starting point that matches their background, avoid repeating material they already command, and avoid skipping foundations that later courses will assume.

基礎階段的核心張力，在於廣度與嚴謹之間的平衡。一方面，物理學的語言——力、能量、場、波、量子——必須先以直觀的方式建立，學生才有興趣與信心走下去；另一方面，若只停留在定性描述，日後面對電動力學、量子力學與統計力學時，便會發現自己缺少微積分、向量分析與線性代數等工具。因此本資料夾的科目由淺入深排列：先以代數為本的入門課建立圖像，再以微積分為本的普通物理建立定量能力，最後以現代物理把相對論與量子概念的種子種下。

The central tension of the foundation phase is the balance between breadth and rigour. On one hand, the language of physics — force, energy, fields, waves and quanta — must first be built intuitively, or students will lack the interest and confidence to continue; on the other hand, purely qualitative description leaves them without the tools of calculus, vector analysis and linear algebra that electrodynamics, quantum mechanics and statistical mechanics will later demand. The courses in this folder are therefore arranged from shallow to deep: algebra-based introductions build the picture, calculus-based general physics builds quantitative power, and modern physics plants the seeds of relativity and quantum ideas.

原文特別指出，若自學者已有扎實的物理背景，未必需要逐一修讀全部基礎科目；物理主修的真正起點是二年級的 PHYS 2124 數學方法 I。這個判斷值得認真對待，但也要小心詮釋：它說的是「不必重讀已懂的」，而不是「可以跳過未懂的」。電磁學的場概念、現代物理的量子直觀、以及實驗課培養的誤差意識，都是日後課程默默假設的前提；若這些環節有缺口，進階科目會以倍增的難度把缺口暴露出來。

The original notes make a pointed claim: self-learners with a strong physics background may not need to study every foundation course, because the core physics major really starts with PHYS 2124 Mathematical Methods I in Year 2. That judgement deserves to be taken seriously, but also interpreted carefully: it means "do not reread what you already understand", not "skip what you do not understand". The field concept from electromagnetism, quantum intuition from modern physics, and the error awareness cultivated in laboratory courses are all silently assumed by later subjects; any gap in them will be exposed, at multiplied difficulty, by advanced courses.

因此本總覽建議的自學優先次序與原文一致：先鞏固 PHYS 1114 普通物理 II 的電磁學基礎，再修 PHYS 2022 現代物理以建立相對論與量子力學的入門圖像，然後進入 PHYS 2124 數學方法 I 作為主修的正式起點；其餘 1000 級別科目則作為參考材料，按興趣與需要選讀。以下各節將以雙語概念表、心智模型、根本分歧、深度問題與詳解的方式，把這張地圖逐層拆解，讓讀者既能導航，也能理解每個選擇背後的理由。

The self-study priority recommended here therefore follows the original: first consolidate the electromagnetism foundation of PHYS 1114 General Physics II, then take PHYS 2022 Modern Physics for an introductory picture of relativity and quantum mechanics, and then enter PHYS 2124 Mathematical Methods I as the formal start of the major; the remaining 1000-level courses serve as reference material to be read selectively according to interest and need. The sections below unpack this map layer by layer through a bilingual concept table, mental models, fundamental disagreements, deep questions and detailed solutions, so that readers can both navigate the folder and understand the reasoning behind each choice.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 在基礎階段的角色 / Role in the foundation phase |
|---|---|---|
| 力 | Force | 描述物體之間相互作用的起點，牛頓力學的核心量 |
| 質量 | Mass | 慣性的量度，也是引力耦合的強度 |
| 動量 | Momentum | 守恆量，碰撞與火箭問題的主角 |
| 能量 | Energy | 跨越力學、熱學、電磁學與量子的統一貨幣 |
| 功 | Work | 力沿位移的累積，連接力與能量 |
| 功率 | Power | 能量傳輸的速率 |
| 角動量 | Angular momentum | 轉動對稱性對應的守恆量 |
| 轉矩 | Torque | 使角動量改變的量 |
| 簡諧運動 | Simple harmonic motion | 振動、波與量子諧振子的共同原型 |
| 波 | Wave | 能量與訊息傳播而介質不整體移動的模式 |
| 疊加原理 | Superposition principle | 線性系統中波與場相加的規則 |
| 干涉 | Interference | 波相位差造成的增強與抵消 |
| 繞射 | Diffraction | 波繞過障礙或穿過狹縫時的擴散 |
| 電場 | Electric field | 電荷在空間中建立的影響分布 |
| 磁場 | Magnetic field | 運動電荷與電流建立的場 |
| 電勢 | Electric potential | 單位電荷的電勢能，標量場 |
| 電容 | Capacitance | 儲存電荷與電場能量的能力 |
| 電感 | Inductance | 儲存磁場能量並抵抗電流變化的能力 |
| 電磁感應 | Electromagnetic induction | 磁通量變化產生電動勢的現象 |
| 麥克斯韋方程組 | Maxwell's equations | 統一電與磁並預言電磁波的方程組 |
| 光速 | Speed of light | 真空中的不變速度，相對論的基石 |
| 折射率 | Refractive index | 光在介質中減慢的程度 |
| 溫度 | Temperature | 微觀動能分布的宏觀指標 |
| 熵 | Entropy | 微觀狀態數目的量度，熱力學第二定律核心 |
| 理想氣體 | Ideal gas | 連接宏觀狀態方程與微觀運動的模型 |
| 光子 | Photon | 電磁場的量子，能量與頻率成正比 |
| 波粒二象性 | Wave-particle duality | 微觀客體同時呈現波與粒子特徵 |
| 不確定性原理 | Uncertainty principle | 共軛量同時確定程度的根本限制 |
| 波函數 | Wave function | 量子態的數學表示，模方給出機率密度 |
| 能階 | Energy level | 束縛系統只允許的離散能量值 |
| 狹義相對論 | Special relativity | 高速運動下時間與空間的重新理解 |
| 時間膨脹 | Time dilation | 運動時鐘走得較慢的效應 |
| 長度收縮 | Length contraction | 運動物體沿運動方向縮短的效應 |
| 微積分 | Calculus | 描述變化率與累積量的數學語言 |
| 向量分析 | Vector analysis | 處理場的散度、旋度與梯度的工具 |
| 線性代數 | Linear algebra | 處理向量空間與矩陣，量子力學的語言 |
| 誤差分析 | Error analysis | 量化測量不確定度的實驗基本功 |
| 量綱分析 | Dimensional analysis | 檢查方程一致性與估算量級的方法 |
| 守恆律 | Conservation law | 對稱性在動力學中的表現 |
| 模型 | Model | 對現實的簡化表示，須知其適用範圍 |

## 科目地圖 Course Map

| 類別 Category | 科目代碼 Code | 科目名稱 Course title |
|---|---|---|
| 非主修物理 1000 級 | PHYS 1001 | Physics and the Modern Society |
| 非主修物理 1000 級 | PHYS 1002 | Introduction to Astrophysics and Astronomy |
| 非主修物理 1000 級 | PHYS 1003 | Energy and Related Environmental Issues |
| 非主修物理 1000 級 | PHYS 1007 | Quantum Information for Everyone |
| 普通物理序列 1000 級 | PHYS 1101 | Introductory Physics（代數為本 algebra-based） |
| 普通物理序列 1000 級 | PHYS 1111 | General Physics I |
| 普通物理序列 1000 級 | PHYS 1112 | General Physics I with Calculus |
| 普通物理序列 1000 級 | PHYS 1113 | Laboratory for General Physics I |
| 普通物理序列 1000 級 | PHYS 1114 | General Physics II |
| 普通物理序列 1000 級 | PHYS 1115 | Laboratory for General Physics II |
| 普通物理序列 1000 級 | PHYS 1312 | Honors General Physics I |
| 普通物理序列 1000 級 | PHYS 1314 | Honors General Physics II |
| 專門基礎 2000 級 | PHYS 2010 | Introductory Biological Physics |
| 專門基礎 2000 級 | PHYS 2022 | Modern Physics |
| 專門基礎 2000 級 | PHYS 2023 | Modern Physics Laboratory |
| 主修起點（原文指出） | PHYS 2124 | Mathematical Methods I |

上表完整保留原文列出的十五門基礎科目與其分類，並把原文在自學建議中提到的 PHYS 2124 一併標示，方便讀者看見「基礎」與「主修核心」之間的交界。需要注意的是，科目名稱與開設安排會隨學年調整；原文註明最後更新於 2026 年 6 月 7 日，並與 HKUST 課程目錄對齊。讀者若要按正式學位要求選科，仍應查閱當年度的官方目錄，而本總覽的價值在於提供學習次序與概念依賴關係的判斷框架。

The table above preserves in full the fifteen foundation courses listed in the original, together with their categories, and marks PHYS 2124, which the original mentions in its self-study advice, so that readers can see the boundary between "foundation" and "core major". Course titles and offerings change from year to year; the original notes a last update of 7 June 2026, aligned with the HKUST course catalog. Readers choosing courses for formal degree requirements should still consult the official catalog for the current year, while the value of this overview lies in providing a framework for judging study order and conceptual dependencies.

三個類別對應三種不同的學習者。非主修科目（PHYS 1001、1002、1003、1007）以議題為中心，分別從現代社會、天文學、能源環境與量子資訊的角度展示物理的影響，數學要求較低，適合培養科學素養。普通物理序列則以學科結構為中心，從力學走到電磁學與光學，是主修生的地基工程。2000 級的專門基礎開始分流：生物物理把物理方法帶進生命系統，現代物理則打開二十世紀物理的大門。

The three categories correspond to three different kinds of learner. The non-major courses (PHYS 1001, 1002, 1003 and 1007) are organised around themes, presenting the impact of physics through modern society, astronomy, energy and the environment, and quantum information, with modest mathematical demands suited to scientific literacy. The general physics sequence is organised around disciplinary structure, moving from mechanics to electromagnetism and optics, and forms the foundation engineering of the major. The 2000-level specialised foundations begin to branch: biological physics carries physical methods into living systems, while modern physics opens the door to twentieth-century physics.

```mermaid
flowchart TD
    A[入學背景 Entry background] --> B{數學準備 Math readiness}
    B -->|代數為主 Algebra-based| C[PHYS 1101 Introductory Physics]
    B -->|微積分就緒 Calculus-ready| D[PHYS 1112 General Physics I with Calculus]
    B -->|背景強 Strong background| E[PHYS 1312 Honors General Physics I]
    C --> D
    D --> F[PHYS 1114 General Physics II]
    E --> G[PHYS 1314 Honors General Physics II]
    G --> F
    F --> H[PHYS 2022 Modern Physics]
    H --> I[PHYS 2124 Mathematical Methods I]
    I --> J[主修核心 Core major courses]
```

上圖把普通物理序列的依賴關係畫成流程：數學準備決定入口，力學先行，電磁學隨後，現代物理收束基礎階段，數學方法則開啟主修核心。榮譽序列（PHYS 1312 與 1314）與常規序列平行，內容深度與節奏要求更高，適合背景較強的學生。實驗科目 PHYS 1113 與 1115 不是附屬品，而是與講授課平行的另一條學習線，培養量測、作圖與誤差判斷的能力。

The diagram above draws the dependencies of the general physics sequence as a flow: mathematical readiness determines the entry point, mechanics comes first, electromagnetism follows, modern physics closes the foundation phase, and mathematical methods opens the core major. The honors sequence (PHYS 1312 and 1314) runs parallel to the regular sequence with greater depth and pace, suited to students with stronger backgrounds. The laboratory courses PHYS 1113 and 1115 are not accessories but a parallel line of learning alongside the lectures, cultivating measurement, graphing and error judgement.

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：地基先於樓層——依賴關係決定次序

第一個心智模型是把基礎課程看成建築的地基工程：每一門課都為後續課程承重，次序不是行政安排，而是概念依賴的必然結果。力學中的向量、微積分與守恆律，是電磁學中場與通量概念的前提；電磁學中的波與疊加，是光學與現代物理中光子概念的前提；現代物理中的能階與波函數，又是量子力學正式課程的前提。跳過任何一層，樓層並非不能建，而是會在看不見的地方產生裂縫，維修成本遠高於當初打地基的成本。

The first mental model treats foundation courses as the foundation engineering of a building: each course bears load for those that follow, and the order is not an administrative arrangement but a consequence of conceptual dependency. Vectors, calculus and conservation laws in mechanics are prerequisites for fields and flux in electromagnetism; waves and superposition in electromagnetism are prerequisites for photons in optics and modern physics; energy levels and wave functions in modern physics are prerequisites for the formal quantum mechanics course. Skip any layer and the upper floors can still be built, but cracks form in invisible places, and repair costs far more than laying the foundation would have.

這個模型的實用推論是診斷先於進度。當自學者在 PHYS 2022 的光電效應或康普頓散射卡住時，問題往往不在現代物理本身，而在更早的能量守恆、動量守恆或波的相位概念不牢。正確的反應不是反覆重讀同一頁，而是沿依賴鏈回溯，找到第一個真正不懂的環節並修補它。地基模型因此把「學得慢」重新定義為「定位準」：花在回溯上的時間，是為後續所有課程同時投資。

The practical corollary of this model is that diagnosis precedes progress. When a self-learner stalls on the photoelectric effect or Compton scattering in PHYS 2022, the problem usually lies not in modern physics itself but in earlier, shaky notions of energy conservation, momentum conservation or wave phase. The right response is not to reread the same page repeatedly, but to trace back along the dependency chain, find the first link that is genuinely not understood, and repair it. The foundation model thus redefines "learning slowly" as "locating precisely": time spent tracing back is an investment in every later course at once.

### 心智模型二：守恆量是跨科目的統一貨幣

第二個心智模型把能量、動量與角動量看成在整個基礎階段流通的統一貨幣。力學用能量守恆解斜面與彈簧，熱學用能量守恆的第一定律記帳，電磁學用電場與磁場的能量密度記帳，現代物理用光子能量與電子動能記帳。表面上科目各異，底層卻是同一套會計原則：先界定系統，再盤點流入、流出與儲存，方程式自然浮現。掌握這套記帳法，學生面對新題目時的第一反應便從「用哪條公式」升級為「系統與守恆量是什麼」。

The second mental model treats energy, momentum and angular momentum as a unified currency circulating through the whole foundation phase. Mechanics uses energy conservation for inclines and springs, thermodynamics keeps accounts with the first law, electromagnetism accounts with the energy densities of electric and magnetic fields, and modern physics balances photon energy against electron kinetic energy. The subjects look different on the surface, but underneath lies one accounting principle: define the system first, then inventory inflow, outflow and storage, and the equations emerge naturally. Mastering this bookkeeping upgrades the student's first response to a new problem from "which formula applies" to "what is the system and what is conserved".

守恆模型的深層理由來自對稱性：時間平移對稱給出能量守恆，空間平移對稱給出動量守恆，轉動對稱給出角動量守恆。基礎階段未必證明這條諾特定理，但先建立「守恆不是巧合，而是自然律結構」的直覺，日後學習拉格朗日力學與量子力學時便會豁然開朗。反過來說，當某個守恆量看似不守恆時，物理學家的第一反應是尋找漏記的攜帶者——中微子的發現正是這種思維的經典勝利。

The deeper reason behind the conservation model is symmetry: time-translation symmetry yields energy conservation, space-translation symmetry yields momentum conservation, and rotational symmetry yields angular momentum conservation. The foundation phase may not prove Noether's theorem, but building the intuition that "conservation is not coincidence but the structure of natural law" pays off when Lagrangian mechanics and quantum mechanics arrive. Conversely, when a conserved quantity appears not to be conserved, the physicist's first move is to look for the unrecorded carrier — the discovery of the neutrino is the classic triumph of exactly this way of thinking.

### 心智模型三：場是實體，不是計算技巧

第三個心智模型要求學生把電場與磁場當作真實存在於空間中的實體，而非計算力的數學捷徑。PHYS 1114 的核心轉變正在於此：兩個電荷之間的超距作用，被重新描述為電荷先在空間中建立場，場再對其他電荷施力。這個看似迂迴的描述換來了巨大的回報——場攜帶能量與動量，場的擾動以光速傳播，電磁波因此成為可獨立存在的物理客體，光也因此被理解為電磁波的一種。

The third mental model asks students to treat electric and magnetic fields as real entities existing in space, not as mathematical shortcuts for computing forces. This is precisely the central transformation of PHYS 1114: action at a distance between two charges is redescribed as a charge first establishing a field in space, and the field then exerting force on other charges. This seemingly roundabout description buys an enormous return — fields carry energy and momentum, disturbances of the field propagate at the speed of light, electromagnetic waves become independently existing physical objects, and light is understood as one kind of electromagnetic wave.

場模型也解釋了為何原文把 PHYS 1114 列為自學第一優先。沒有場的概念，電動力學的偏微分方程只是符號遊戲；有了場的概念，麥克斯韋方程組每一項都有物理圖像：電荷是電場的源，電流與變化的電場是磁場的源，變化的磁場產生電場。學生若能在基礎階段把「源—場—力」的鏈條內化，進階課程的難度便會從概念層面降回技術層面，而技術是可以靠練習解決的。

The field model also explains why the original lists PHYS 1114 as the first self-study priority. Without the field concept, the partial differential equations of electrodynamics are a symbol game; with it, every term of Maxwell's equations has a physical picture: charges are sources of the electric field, currents and changing electric fields are sources of the magnetic field, and changing magnetic fields produce electric fields. If students internalise the "source–field–force" chain during the foundation phase, advanced courses drop from conceptual difficulty to technical difficulty, and technique can be solved by practice.

### 心智模型四：模型有適用範圍，近似是美德

第四個心智模型是把每一條物理定律看成附帶適用範圍說明的模型，而非無條件的真理。牛頓力學在低速、弱引力下極其精確，在接近光速時讓位於狹義相對論，在原子尺度讓位於量子力學；理想氣體定律在低壓高溫下成立，在高密度下需要修正；幾何光學是波長遠小於孔徑時的近似。基礎階段同時教牛頓力學與現代物理，正是要讓學生親眼看見舊模型如何被新模型包容而非推翻——相對論在低速極限下回到牛頓，量子力學在大量子數極限下回到經典。

The fourth mental model treats every physical law as a model carrying a statement of its domain of validity, not as unconditional truth. Newtonian mechanics is extremely accurate at low speeds and weak gravity, yields to special relativity near the speed of light, and yields to quantum mechanics at atomic scales; the ideal gas law holds at low pressure and high temperature and needs correction at high density; geometrical optics is the approximation when wavelength is far smaller than apertures. Teaching Newtonian mechanics and modern physics in the same foundation phase lets students see with their own eyes how old models are encompassed rather than refuted by new ones — relativity returns to Newton in the low-speed limit, and quantum mechanics returns to the classical world at large quantum numbers.

這個模型對自學者尤其重要，因為它把「近似」從偷懶的藉口提升為專業判斷。做題時先估算量級、判斷哪些效應可忽略、事後檢查結果是否自洽，這套流程正是物理學家日常工作的縮影。原文強調「識 derive 唔識 memorize」——懂得推導而不靠死記——其背後正是模型思維：記住模型的前提與邊界，公式便可隨時重建；只記公式，則在題目稍作變化時束手無策。

This model matters especially for self-learners because it elevates "approximation" from an excuse for laziness to professional judgement. Estimating orders of magnitude before calculating, deciding which effects can be neglected, and checking afterwards whether the result is self-consistent — this workflow is a miniature of the physicist's daily work. The original emphasises knowing how to derive rather than memorising, and behind that lies exactly model thinking: remember a model's premises and boundaries and its formulas can be rebuilt at any time; memorise formulas alone and a slightly changed problem leaves you helpless.

### 心智模型五：實驗與理論是同一枚硬幣

第五個心智模型把實驗課（PHYS 1113、1115、2023）與講授課看成同一枚硬幣的兩面。理論給出預言的數字，實驗給出測量的數字，兩者之間的差距——連同誤差棒——才是科學判斷的所在。基礎階段的實驗看似簡單：量測重力加速度、驗證歐姆定律、測量光電效應的截止電壓。但正是這些簡單實驗訓練了最難自學的能力：判斷數據是否可信、系統誤差藏在哪裏、結論的信心程度有多大。

The fifth mental model treats laboratory courses (PHYS 1113, 1115 and 2023) and lecture courses as two sides of one coin. Theory supplies predicted numbers, experiment supplies measured numbers, and the gap between them — together with error bars — is where scientific judgement lives. Foundation experiments look simple: measuring gravitational acceleration, verifying Ohm's law, measuring the stopping potential in the photoelectric effect. Yet these simple experiments train the hardest ability to self-teach: judging whether data can be trusted, where systematic error hides, and how much confidence a conclusion deserves.

自學者常因條件所限跳過實驗，原文的課程表卻把三門實驗課與講授課並列，這本身就是一種表態。即使無法進入實驗室，自學者也可用公開數據集、模擬工具與誤差傳播練習來部分替代，關鍵是保留「預言—測量—比較」的完整迴路。缺少這一環的物理學習，容易退化為數學練習；保留這一環，才是科學訓練。

Self-learners often skip laboratories for practical reasons, yet the original course list places three laboratory courses alongside the lectures, which is itself a statement. Even without access to a laboratory, self-learners can partially substitute public datasets, simulation tools and error-propagation exercises; the key is to preserve the complete "predict–measure–compare" loop. Physics study without this loop easily degenerates into mathematics practice; with it, it remains scientific training.

```mermaid
mindmap
  root((基礎階段 Foundation))
    依賴次序 Dependencies
      力學 Mechanics
      電磁學 Electromagnetism
      現代物理 Modern physics
    守恆貨幣 Conservation
      能量 Energy
      動量 Momentum
      角動量 Angular momentum
    場 Field
      電場 Electric
      磁場 Magnetic
      電磁波 EM waves
    模型範圍 Model domains
      牛頓極限 Newtonian limit
      相對論 Relativity
      量子 Quantum
    實驗迴路 Lab loop
      預言 Predict
      測量 Measure
      誤差 Errors
```

上圖以心智圖形式彙總五個心智模型，方便讀者在進入任何一門基礎科目之前快速自檢：我知道這科在依賴鏈的哪一環嗎？我能用守恆量記帳嗎？我把場當實體嗎？我知道模型的邊界嗎？我有實驗迴路嗎？五個問題若有任何一個答不出來，那正是下一步學習的入口。

The diagram above summarises the five mental models as a mind map, letting readers quickly self-check before entering any foundation course: do I know where this course sits in the dependency chain? Can I keep accounts with conserved quantities? Do I treat fields as real? Do I know the model's boundaries? Do I have an experimental loop? If any of the five questions cannot be answered, that is exactly the entry point for the next step of study.

## 關鍵方程與常數 Key Equations and Constants

基礎階段最值得反覆回望的方程並不多，但每一條都標誌着一次概念革命。牛頓第二定律把力定義為動量的變化率，在質量恆定時化為熟悉的力等於質量乘加速度；普朗克關係把光的能量與頻率連起來，是量子概念的誕生證明；愛因斯坦的質能關係則宣佈質量與能量是同一實體的兩種量度。把這三條方程並排閱讀，等於把十七世紀、二十世紀初的兩次革命壓縮在一頁之內。

The equations most worth revisiting in the foundation phase are few, but each marks a conceptual revolution. Newton's second law defines force as the rate of change of momentum, reducing to the familiar force-equals-mass-times-acceleration when mass is constant; the Planck relation ties the energy of light to its frequency and is the birth certificate of the quantum concept; Einstein's mass-energy relation declares mass and energy to be two measures of one entity. Reading these three equations side by side compresses the revolutions of the seventeenth and early twentieth centuries onto a single page.

$$\vec{F} = \frac{d\vec{p}}{dt} = m\vec{a} \quad (\text{Newton, 1687})$$

$$E = h\nu = \frac{hc}{\lambda} \quad (\text{Planck, 1901; Einstein, 1905})$$

$$E^2 = (pc)^2 + (mc^2)^2 \quad (\text{Einstein, 1905})$$

常數方面，原文列出的數值大致正確，本版按現行國際單位制修訂：普朗克常數自 2019 年單位制改革後為定義值，約化普朗克常數與真空光速亦相應確定。記住這些常數的量級，比記住全部位數更重要：普朗克常數之小，解釋了為何日常世界看不見量子效應；光速之大，解釋了為何相對論效應在日常速度下可以忽略。量級感正是心智模型四所說的專業判斷的原料。

For constants, the values listed in the original are broadly correct, and this edition revises them to the current SI: the Planck constant has been a defined exact value since the 2019 redefinition of units, and the reduced Planck constant and the speed of light in vacuum are fixed accordingly. Remembering the orders of magnitude matters more than remembering every digit: the smallness of the Planck constant explains why quantum effects are invisible in daily life, and the largeness of the speed of light explains why relativistic effects are negligible at everyday speeds. This sense of scale is the raw material of the professional judgement described in the fourth mental model.

$$h = 6.62607015 \times 10^{-34}\,\text{J·s} \quad (\text{exact, SI 2019})$$

$$\hbar = \frac{h}{2\pi} \approx 1.055 \times 10^{-34}\,\text{J·s}$$

$$c = 299\,792\,458\,\text{m/s} \quad (\text{exact, SI})$$

電磁學的總結是麥克斯韋方程組的積分形式，它把 PHYS 1114 的全部內容壓縮成四條陳述：電荷產生電場、磁單極不存在、變化的磁場產生電場、電流與變化的電場產生磁場。基礎階段要求學生能用高斯定律與安培定律處理對稱問題，並理解法拉第定律的感應電動勢；微分形式的完整處理留待電動力學課程。先以積分形式建立圖像，再以微分形式追求嚴謹，是整個學士課程反覆出現的教學節奏。

The summary of electromagnetism is Maxwell's equations in integral form, compressing all of PHYS 1114 into four statements: charges produce electric fields, magnetic monopoles do not exist, changing magnetic fields produce electric fields, and currents plus changing electric fields produce magnetic fields. The foundation phase expects students to handle symmetric problems with Gauss's law and Ampère's law and to understand induced electromotive force through Faraday's law; the full differential treatment waits for electrodynamics. Building the picture in integral form first and pursuing rigour in differential form later is a teaching rhythm that recurs throughout the bachelor's programme.

$$\oint \vec{E} \cdot d\vec{A} = \frac{Q_{\text{enc}}}{\varepsilon_0}, \qquad \oint \vec{B} \cdot d\vec{A} = 0$$

$$\oint \vec{E} \cdot d\vec{l} = -\frac{d\Phi_B}{dt}, \qquad \oint \vec{B} \cdot d\vec{l} = \mu_0 I_{\text{enc}} + \mu_0\varepsilon_0\frac{d\Phi_E}{dt}$$

```mermaid
sequenceDiagram
    participant S as 學生 Student
    participant T as 理論 Theory
    participant L as 實驗室 Laboratory
    S->>T: 建立模型 Build model
    T-->>S: 預言數值 Predicted value
    S->>L: 設計測量 Design measurement
    L-->>S: 數據與誤差 Data with errors
    S->>S: 比較與判斷 Compare and judge
    S->>T: 修訂模型 Revise model
```

上圖以時序圖呈現心智模型五的實驗迴路：學生在理論與實驗室之間往返，判斷發生在比較的一刻。這個迴路在基礎階段以簡單實驗練習，在研究階段以未知問題重演，形式不變，難度升級。理解這一點，學生便不會把實驗課看成講授課的附庸。

The sequence diagram above presents the experimental loop of the fifth mental model: the student moves back and forth between theory and laboratory, and judgement happens at the moment of comparison. This loop is practised with simple experiments in the foundation phase and replayed with unknown problems at research level; the form is unchanged while the difficulty rises. Understanding this, students will not regard laboratory courses as appendages of the lectures.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：線性進程還是螺旋進程

第一個根本分歧關乎學習的形狀。線性派主張科目應一次學完、層層遞進：力學學透才碰電磁學，電磁學學透才碰現代物理，理由是依賴關係不容打亂，未懂前置概念而硬闖後續內容，只會製造似懂非懂的假象。螺旋派則主張同一概念應在不同深度反覆重訪：先在通識課遇見量子概念的圖像，再在現代物理做定量計算，最後在量子力學做形式化處理，每次重訪都因新工具而看見新層次。兩派最強的論證分別來自依賴鏈的邏輯與認知科學的證據：前者指出缺口會複利放大，後者指出間隔重訪顯著提升長期記憶與遷移能力。

The first fundamental disagreement concerns the shape of learning. The linear camp holds that subjects should be completed once, layer by layer: master mechanics before touching electromagnetism, master electromagnetism before modern physics, because dependencies must not be scrambled and forcing later material without prerequisites only manufactures an illusion of understanding. The spiral camp holds that the same concept should be revisited at increasing depth: meet the quantum idea pictorially in a general course, compute with it quantitatively in modern physics, and formalise it in quantum mechanics, seeing a new layer each time thanks to new tools. Their strongest arguments come respectively from the logic of dependency chains and from evidence in cognitive science: the former notes that gaps compound, the latter that spaced revisiting markedly improves long-term retention and transfer.

本資料夾的實際安排其實是兩派的混合：科目編號呈線性遞進，但概念本身螺旋重訪——能量在力學、熱學、電磁學、現代物理中出現四次，每次都更抽象。對自學者的建議因此是：進度按線性走，理解按螺旋長；第一次遇見某概念時以「能用」為目標，不必追求一次通透，但要預留重訪的節點，並在重訪時主動比較新舊理解的差異。

The actual arrangement of this folder is in fact a hybrid of the two camps: course numbers progress linearly, but concepts revisit in a spiral — energy appears in mechanics, thermodynamics, electromagnetism and modern physics, more abstract each time. The advice for self-learners is therefore: let progress move linearly and understanding grow spirally; on first meeting a concept, aim to be able to use it rather than to see through it completely, but schedule revisits, and on each revisit actively compare the new understanding with the old.

### 根本分歧二：廣度優先還是深度優先

第二個根本分歧關乎有限時間的分配。廣度派認為基礎階段應先掃描全景：天文、能源、生物物理、量子資訊都應沾邊，理由是學生需要先知道物理學的版圖，才能明智地選擇專攻方向，而且跨領域的類比常是創意的來源。深度派認為基礎階段的任務是把少數核心工具練到自動化：微積分、向量、守恆律、場，理由是沒有深度的廣度只是觀光，日後任何專攻方向都要回來補地基，總成本更高。兩派最強的論證分別訴諸選擇的資訊價值與技能的複利效應，兩者都真實存在，取捨取決於學習者的階段與目標。

The second fundamental disagreement concerns the allocation of finite time. The breadth camp holds that the foundation phase should first scan the panorama — astronomy, energy, biological physics and quantum information all deserve a taste — because students need to know the map of physics before choosing a specialisation wisely, and cross-domain analogies are often the source of creativity. The depth camp holds that the task of the foundation phase is to automate a few core tools — calculus, vectors, conservation laws and fields — because breadth without depth is tourism, and every later specialisation will have to return and repair the foundation at higher total cost. Their strongest arguments appeal respectively to the information value of choice and to the compound interest of skill; both are real, and the trade-off depends on the learner's stage and goals.

原文的自學建議明顯偏向深度派：優先 PHYS 1114、2022 與 2124，其餘 1000 級科目作參考。這個立場對已有背景、目標明確的自學者合理；但對尚未決定方向的本科生，非主修科目提供的版圖感同樣有價值。判斷的關鍵是誠實評估自己的起點：若核心工具尚未自動化，廣度是奢侈；若核心工具已穩固，廣度是投資。

The original self-study advice clearly leans toward the depth camp: prioritise PHYS 1114, 2022 and 2124, and treat the other 1000-level courses as reference. That stance is reasonable for self-learners with existing background and clear goals; but for undergraduates who have not yet chosen a direction, the sense of the map provided by non-major courses is equally valuable. The key to judging is an honest assessment of one's starting point: if core tools are not yet automatic, breadth is a luxury; if they are solid, breadth is an investment.

### 根本分歧三：標準路徑還是個人化路徑

第三個根本分歧關乎課程設計的哲學。標準派主張所有主修生走同一條經過驗證的路徑：相同的科目、相同的次序、相同的考核，理由是標準化保證了質素下限、方便銜接進階課程，也使學位證書對外有可解讀的含義。個人化派主張路徑應按背景與目標裁剪：已有微積分基礎者跳過代數版入門課，對生物有興趣者早修生物物理，理由是統一路徑對兩端學生都不公平——強者被拖慢，弱者被拋下。兩派最強的論證分別來自制度的可信度與學習的效率，同樣難以駁倒。

The third fundamental disagreement concerns the philosophy of curriculum design. The standard camp holds that all majors should walk one validated path — the same courses, the same order, the same assessment — because standardisation guarantees a quality floor, eases articulation into advanced courses, and gives the degree certificate an interpretable meaning to outsiders. The personalisation camp holds that paths should be tailored to background and goals — those with calculus skip the algebra-based introduction, those interested in biology take biological physics early — because a uniform path is unfair to students at both ends: the strong are held back and the weak are left behind. Their strongest arguments come respectively from institutional credibility and learning efficiency, and both are hard to refute.

本資料夾的結構同時容納兩派：普通物理序列與榮譽序列並行，是標準路徑內部的分層；非主修科目與專門基礎的存在，則為個人化預留了空間。自學者不受學位制度約束，個人化的自由最大，但也失去了標準路徑的外部檢驗，因此更需要以習題、實驗數據與公開考試題目自我考核，代替制度提供的質素保證。

The structure of this folder accommodates both camps: the general and honors sequences running in parallel are stratification within the standard path, while the existence of non-major courses and specialised foundations reserves space for personalisation. Self-learners are unconstrained by degree systems and enjoy maximum freedom to personalise, but they also lose the external verification of the standard path, and so must substitute self-assessment through problems, experimental data and public examination questions for the quality assurance the institution would have provided.

```mermaid
flowchart LR
    subgraph 線性 Linear
        A1[力學] --> A2[電磁學] --> A3[現代物理]
    end
    subgraph 螺旋 Spiral
        B1[量子圖像] --> B2[量子計算] --> B3[量子形式]
        B3 -.重訪 revisit.-> B1
    end
    A3 --> C[數學方法 PHYS 2124]
    B3 --> C
```

上圖把分歧一的兩種學習形狀並排：左邊是不可逆的線性鏈，右邊是帶重訪迴路的螺旋，兩者最終都匯入數學方法。圖的用意是提醒讀者，分歧的焦點不是終點，而是路徑的形狀；選擇形狀時應考慮自己的記憶特性與時間結構，而非盲從任何一派的口號。

The diagram above places the two learning shapes of the first disagreement side by side: an irreversible linear chain on the left, a spiral with a revisiting loop on the right, both finally converging on mathematical methods. Its point is to remind readers that the disagreement is about the shape of the path, not the destination; choosing a shape should weigh one's own memory characteristics and time structure rather than blindly following either camp's slogans.

## 十個深度問題 Ten Deep Questions

### 深度問題 1：為何力學必須排在電磁學之前？

這個問題表面問次序，實際問依賴關係的本質：電磁學究竟借用了力學的哪些工具——向量、微積分、能量與動量守恆、簡諧運動——以至於次序顛倒便寸步難行？回答時應逐項列出借用清單，並指出哪些是數學工具、哪些是物理概念。

On the surface this question asks about order; in substance it asks about the nature of dependency: which tools does electromagnetism borrow from mechanics — vectors, calculus, energy and momentum conservation, simple harmonic motion — such that reversing the order would make progress impossible? A good answer lists the borrowings item by item and separates mathematical tools from physical concepts.

### 深度問題 2：守恆律為何比運動方程更根本？

牛頓第二定律能解的題目，守恆律往往也能解，而且更快；但守恆律在相對論與量子力學中依然成立，牛頓方程卻要改寫。這個問題要求讀者思考：一個原理的「根本」程度，是否由它跨越理論革命的存活能力來衡量？

Problems solvable by Newton's second law are often solvable faster by conservation laws; but conservation laws survive into relativity and quantum mechanics while Newton's equation must be rewritten. This question asks readers to consider whether the fundamentality of a principle is measured by its ability to survive theoretical revolutions.

### 深度問題 3：場是真實存在還是計算虛構？

若電場只是計算力的中介，為何電磁波能在真空中攜帶能量傳播、被天線接收、推動太陽帆？這個問題迫使讀者面對物理學中「存在」的判準：能攜帶能量與動量、能獨立傳播的東西，還需要什麼資格才算真實？

If the electric field were merely an intermediary for computing forces, why can electromagnetic waves carry energy through vacuum, be received by antennas and push solar sails? This question forces readers to confront the criterion for existence in physics: what further credentials does something need to count as real, beyond carrying energy and momentum and propagating independently?

### 深度問題 4：現代物理為何放在基礎階段而非進階階段？

相對論與量子概念如此反直觀，為何不等數學工具齊備後才學，反而在二年級的 PHYS 2022 便引入？這個問題涉及教學時機的判斷：先有圖像後有形式，還是先有形式後有圖像，哪一種更能避免錯誤直覺的固化？

Relativity and quantum concepts are so counterintuitive — why introduce them in Year 2 PHYS 2022 rather than waiting until mathematical tools are complete? This question concerns the timing of teaching: picture before formalism or formalism before picture, and which better prevents false intuition from hardening.

### 深度問題 5：實驗課在自學路徑中可以被替代嗎？

若自學者無法進入實驗室，模擬與公開數據能替代多少？哪些能力——接線、排障、判斷儀器是否說謊——是螢幕前學不到的？這個問題要求讀者誠實劃出替代的邊界，而非假裝邊界不存在。

If a self-learner cannot enter a laboratory, how much can simulations and public data replace? Which abilities — wiring, troubleshooting, judging whether an instrument is lying — cannot be learned in front of a screen? This question asks readers to draw the boundary of substitution honestly rather than pretending it does not exist.

### 深度問題 6：榮譽序列與常規序列的差別是深度還是速度？

PHYS 1312 與 1314 相對常規序列，究竟是同一內容講得更快，還是加入了更深的推導與更難的問題？這個問題關係到選課決策：背景強的學生需要的是加速，還是挑戰？兩者對學習效果的影響並不相同。

Relative to the regular sequence, do PHYS 1312 and 1314 cover the same content faster, or add deeper derivations and harder problems? This question bears on course choice: do strong students need acceleration or challenge? The two have different effects on learning outcomes.

### 深度問題 7：非主修科目對主修生有價值嗎？

PHYS 1002 天文學或 PHYS 1003 能源環境看似與主修核心無關，但版圖感、跨領域類比與社會脈絡是否值得主修生花時間？這個問題是分歧二在個人層面的重演，答案取決於學生核心工具的自動化程度。

PHYS 1002 astronomy or PHYS 1003 energy and environment may look unrelated to the core major, but are a sense of the map, cross-domain analogies and social context worth a major's time? This question replays the second disagreement at the personal level, and the answer depends on how automatic the student's core tools already are.

### 深度問題 8：數學方法為何被稱為主修的真正起點？

原文稱 PHYS 2124 是主修真正開始之處，這個說法貶低了基礎科目，還是準確描述了從「解題」到「建模」的轉變？這個問題要求讀者界定「主修」一詞：是知識的集合，還是方法的掌握？

The original calls PHYS 2124 the place where the major really begins; does that belittle the foundation courses, or accurately describe the transition from solving problems to building models? This question asks readers to define what a major is: a collection of knowledge, or mastery of method?

### 深度問題 9：量級估算為何是物理學家的核心技能？

在計算機隨手可得的時代，為何還要練習心算估算？費米問題的價值不在答案，而在於把未知量拆解為可估計的因子。這個問題要求讀者區分「算得準」與「知道答案應該多大」兩種能力，並說明後者如何防止數量級錯誤。

In an age of ubiquitous computers, why practise mental estimation? The value of Fermi problems lies not in the answer but in decomposing unknowns into estimable factors. This question asks readers to distinguish computing accurately from knowing how large an answer should be, and to explain how the latter prevents order-of-magnitude errors.

### 深度問題 10：基礎階段結束的標誌是什麼？

修完科目清單是否等於完成基礎？還是要以能力為準：能獨立建模、能判斷模型邊界、能設計測量並分析誤差？這個問題把總覽的討論收束為一個可操作的自我檢驗標準，供自學者判斷何時進入主修核心。

Does finishing the course list equal completing the foundation, or should the criterion be capability: modelling independently, judging model boundaries, designing measurements and analysing errors? This question gathers the overview's discussion into an operational self-test by which self-learners can judge when to enter the core major.

```mermaid
graph TD
    Q1[深度問題 1 次序] --> Q8[深度問題 8 起點]
    Q2[深度問題 2 守恆] --> Q3[深度問題 3 場]
    Q4[深度問題 4 時機] --> Q10[深度問題 10 標誌]
    Q5[深度問題 5 實驗替代] --> Q10
    Q6[深度問題 6 榮譽序列] --> Q7[深度問題 7 非主修價值]
    Q9[深度問題 9 估算] --> Q10
    Q8 --> Q10
```

上圖顯示十個深度問題並非孤立清單，而是互相牽連的網絡，最終匯聚到第十題的完成標準。讀者若能逐題寫下自己的答案並互相對照一致性，便完成了基礎階段最重要的一次自我考核——考的不是記憶，而是判斷。

The diagram above shows that the ten deep questions are not an isolated list but an interconnected network converging on the completion criterion of the tenth. Readers who can write their own answers to each and check them for mutual consistency will have completed the most important self-examination of the foundation phase — one that tests judgement, not memory.

## 五個深度探討 Five Deep Dives

### Deep Dive 1：從超距作用到場——一次概念遷移的解剖

牛頓本人對超距作用深感不安，他在書信中明言，物體隔空作用而不經媒介，是荒謬的。然而萬有引力定律的成功使物理學家容忍了這個荒謬近兩百年。法拉第以力線圖像挑戰它，麥克斯韋把力線數學化為場方程，赫茲以實驗證實電磁波存在，愛因斯坦再把場的概念推及引力本身。這條歷史線索說明，基礎階段教場的概念，不只是教一個工具，而是讓學生重演一次科學概念遷移的完整過程：舊圖像的成功、新圖像的提出、數學化、實驗裁決。

Newton himself was deeply uneasy about action at a distance, writing that bodies acting across empty space without mediation was absurd. Yet the success of universal gravitation made physicists tolerate the absurdity for nearly two centuries. Faraday challenged it with lines of force, Maxwell mathematised the lines into field equations, Hertz confirmed electromagnetic waves experimentally, and Einstein extended the field concept to gravity itself. This historical thread shows that teaching the field concept in the foundation phase is not merely teaching a tool, but letting students replay a complete scientific concept migration: the success of the old picture, the proposal of the new, mathematisation, and experimental verdict.

對自學者的啟示是，概念遷移需要時間與掙扎，這正是正常的學習曲線而非個人缺陷。當學生覺得場的概念「不自然」時，他們正站在法拉第同代人的位置；歷史告訴我們，不自然感會隨使用而消退，而新圖像的預言力——電磁波、光速的推導——是最終的說服者。教學上先講歷史掙扎再講方程，往往比直接給方程更能建立持久理解。

The lesson for self-learners is that concept migration takes time and struggle, and that this is the normal learning curve rather than a personal defect. When students find the field concept unnatural, they stand where Faraday's contemporaries stood; history tells us the unnaturalness fades with use, and the predictive power of the new picture — electromagnetic waves, the derivation of the speed of light — is the final persuader. Teaching the historical struggle before the equations often builds more durable understanding than presenting the equations directly.

### Deep Dive 2：光電效應——一個實驗如何撬動一門學科

光電效應在 PHYS 2022 中佔據核心位置，因為它以最簡單的裝置展示了經典物理的失敗與量子假設的勝利。經典波動理論預言，光越強，逸出電子的動能越大，且弱光需要累積時間；實驗卻顯示，電子動能只取決於光的頻率，低於截止頻率再強的光也打不出電子，且逸出幾乎瞬時發生。愛因斯坦 1905 年以光量子假設一舉解釋全部特徵，並因此獲得諾貝爾物理學獎——獎勵的不是相對論，而是這個效應。

The photoelectric effect occupies a central place in PHYS 2022 because it displays, with the simplest apparatus, the failure of classical physics and the victory of the quantum hypothesis. Classical wave theory predicts that stronger light ejects more energetic electrons and that weak light needs accumulation time; experiment shows instead that electron energy depends only on frequency, that below a cutoff frequency no intensity ejects electrons, and that emission is nearly instantaneous. Einstein's light-quantum hypothesis of 1905 explained all features at once and earned him the Nobel Prize in Physics — awarded not for relativity, but for this effect.

這個案例同時是實驗迴路的教材：密立根花了十年精密測量光電效應，本意是推翻光量子假設，結果數據完美支持愛因斯坦方程，斜率給出的正是普朗克常數。科學判斷的公正性在此展現無遺——實驗者的意圖與數據的結論可以相反，而誠實的測量終將裁決。自學者在 PHYS 2023 現代物理實驗中重做這個測量時，量到的不只是一個常數，而是一種科學品格。

This case is also a textbook of the experimental loop: Millikan spent a decade precisely measuring the photoelectric effect intending to refute the light-quantum hypothesis, and the data instead supported Einstein's equation perfectly, with the slope yielding exactly the Planck constant. The impartiality of scientific judgement is on full display — the experimenter's intention and the data's conclusion can be opposite, and honest measurement eventually decides. When self-learners redo this measurement in PHYS 2023 Modern Physics Laboratory, they measure not only a constant but a scientific character.

### Deep Dive 3：生物物理——物理方法走出物理系

PHYS 2010 生物物理入門代表基礎階段的一個重要訊號：物理學的方法論可以遷移到生命系統。細胞內的擴散、分子馬達的步進、膜電位的離子流、蛋白質摺疊的能量景觀，都可用統計力學與連續介質力學的語言描述，但必須面對活系統的特殊性——遠離平衡、主動耗能、尺度介於分子與宏觀之間。這個科目因此既是應用展示，也是方法論訓練：當模型的前提改變時，物理學家如何調整工具。

PHYS 2010 Introductory Biological Physics represents an important signal in the foundation phase: the methodology of physics can migrate into living systems. Diffusion inside cells, the stepping of molecular motors, ionic currents across membranes and the energy landscapes of protein folding can all be described in the language of statistical mechanics and continuum mechanics, but must face the peculiarities of living systems — far from equilibrium, actively dissipating energy, at scales between molecular and macroscopic. The course is therefore both an application showcase and methodological training: how physicists adjust their tools when a model's premises change.

對考慮跨領域發展的學生，生物物理是低成本的試探：它在基礎階段便暴露學生於真實的跨學科問題，讓他們判斷自己是否享受「物理不夠純、生物不夠深」的邊界地帶。許多研究前沿正位於這種邊界，而基礎階段的任務之一，正是讓學生在投入專攻之前先看見邊界的存在。

For students considering interdisciplinary paths, biological physics is a low-cost probe: it exposes them during the foundation phase to genuine cross-disciplinary problems and lets them judge whether they enjoy the borderland that is neither pure physics nor deep biology. Many research frontiers lie on exactly such borders, and one task of the foundation phase is to let students see the borders exist before committing to a specialisation.

### Deep Dive 4：量子資訊通識——前沿概念的下放

PHYS 1007 為所有人而設的量子資訊，代表另一種課程設計趨勢：把研究前沿的概念以通識形式下放到一年級。量子位元、疊加、糾纏、量子密碼與量子計算的加速原理，都可以在不要求完整量子力學形式主義的情況下，以線性代數的初步語言與圖像講清核心思想。這種下放的風險是製造「聽過名詞等於懂」的錯覺，收益則是及早點燃興趣並建立正確的詞彙地圖。

PHYS 1007 Quantum Information for Everyone represents another curriculum trend: bringing research-frontier concepts down to the first year in general-education form. Qubits, superposition, entanglement, quantum cryptography and the speedup principles of quantum computing can all have their core ideas explained with elementary linear algebra and pictures, without demanding the full formalism of quantum mechanics. The risk of this descent is manufacturing the illusion that having heard the terms equals understanding; the benefit is igniting interest early and building a correct vocabulary map.

判斷這類課程成敗的標準，是學生離開時能否區分「我聽過」與「我能算」。好的通識前沿課會刻意標示簡化的位置，告訴學生哪些結論在完整理論中需要修正，從而把好奇心導向後續的正式課程。對自學者而言，這類科目適合用作版圖掃描與動機燃料，但不應替代 PHYS 2022 的定量訓練。

The criterion for such courses is whether students leave able to distinguish "I have heard of it" from "I can compute with it". Good frontier general-education courses deliberately mark where simplifications occur and tell students which conclusions need correction in the full theory, thereby channelling curiosity toward later formal courses. For self-learners, such subjects suit map-scanning and motivation fuel, but should not replace the quantitative training of PHYS 2022.

### Deep Dive 5：數學的角色——從工具到語言

基礎階段對數學的要求逐步升級：代數版入門課只需代數與三角，微積分版普通物理要求微分與積分，數學方法則系統教授複變函數、傅立葉分析、偏微分方程與特殊函數。這個升級背後是數學角色的轉變——起初數學是計算工具，後來成為描述物理的語言本身：場用向量分析說話，波用傅立葉語言說話，量子態用線性代數說話。學生若只把數學當工具，便會在語言轉換處處處卡住。

Mathematical demands escalate through the foundation phase: the algebra-based introduction needs only algebra and trigonometry, calculus-based general physics requires differentiation and integration, and mathematical methods systematically teaches complex variables, Fourier analysis, partial differential equations and special functions. Behind this escalation is a change in the role of mathematics — first a computational tool, later the very language in which physics is spoken: fields speak vector analysis, waves speak Fourier, quantum states speak linear algebra. Students who treat mathematics only as a tool will stall at every language change.

原文把 PHYS 2124 稱為主修真正起點，核心原因正在於此：數學方法課是學生第一次以語言學習者的身份系統學數學，而非在物理課中零星借用。對自學者的實用建議是，不要等到數學方法才補數學；在普通物理階段便同步練習微積分的物理應用，讓工具先熟練，語言學習時便能專注於結構而非運算。

This is the core reason the original calls PHYS 2124 the true start of the major: mathematical methods is the first time students systematically learn mathematics as language learners, rather than borrowing fragments inside physics courses. The practical advice for self-learners is not to wait until mathematical methods to repair mathematics; practise the physical applications of calculus alongside general physics, so that the tools are already fluent and language learning can focus on structure rather than computation.

```mermaid
stateDiagram-v2
    [*] --> 圖像理解 Pictorial
    圖像理解 Pictorial --> 定量計算 Quantitative: 普通物理 General physics
    定量計算 Quantitative --> 形式化 Formal: 數學方法 Math methods
    形式化 Formal --> 建模研究 Modelling: 主修核心 Core major
    定量計算 Quantitative --> 圖像理解 Pictorial: 重訪螺旋 Spiral revisit
    建模研究 Modelling --> [*]
```

上圖以狀態圖呈現理解深度的遷移：圖像、定量、形式化、建模四個狀態依次遞進，但定量與圖像之間保留重訪的回路。基礎階段的全部科目，說到底都是在推動學生沿這條狀態鏈前進，同時不丟失圖像直覺。

The state diagram above presents the migration of understanding depth: pictorial, quantitative, formal and modelling states advance in sequence, while a revisiting loop remains between quantitative and pictorial. All foundation courses, in the end, push students along this state chain without losing pictorial intuition.

## 十個詳解 Ten Detailed Solutions

### 詳解 1：力學先於電磁學的依賴清單

電磁學借用力學的清單至少包括五項：向量運算用於場的疊加與分解；微積分用於通量與環流的積分；能量守恆用於電勢與電路的記帳；動量概念用於輻射壓與電磁場動量；簡諧運動用於交流電路與電磁波的振盪圖像。其中數學工具佔兩項，物理概念佔三項，說明次序的理由不只是數學先行，更是物理圖像的繼承。次序顛倒並非邏輯上不可能——歷史上電磁學確實部分獨立發展——但教學上會迫使學生同時學工具與新概念，認知負荷倍增。

The list of what electromagnetism borrows from mechanics includes at least five items: vector operations for superposing and resolving fields; calculus for flux and circulation integrals; energy conservation for accounting in potentials and circuits; the momentum concept for radiation pressure and field momentum; and simple harmonic motion for the oscillation picture in AC circuits and electromagnetic waves. Mathematical tools account for two items and physical concepts for three, showing that the ordering rationale is not merely mathematics first but inheritance of physical pictures. Reversing the order is not logically impossible — historically electromagnetism partly developed independently — but pedagogically it forces students to learn tools and new concepts simultaneously, doubling cognitive load.

### 詳解 2：守恆律跨越革命的存活

守恆律比運動方程更根本，證據在於三次理論更替中它的存活紀錄。從牛頓到狹義相對論，能量與動量守恆保留下來，只是定義要修正為相對論形式；從經典到量子力學，守恆律以算符對易的形式保留；甚至在粒子物理中，當能量守恆看似被貝他衰變違反時，物理學家寧願假設新粒子中微子，也不放棄守恆。諾特定理給出深層解釋：守恆律對應時空對稱性，而對稱性比具體的動力學方程更接近自然律的結構層。

Conservation laws are more fundamental than equations of motion, as shown by their survival record across three theoretical replacements. From Newton to special relativity, energy and momentum conservation survive with definitions revised to relativistic form; from classical to quantum mechanics, they survive as operator commutation relations; and in particle physics, when energy conservation appeared violated by beta decay, physicists preferred to postulate a new particle, the neutrino, rather than abandon conservation. Noether's theorem gives the deep explanation: conservation laws correspond to spacetime symmetries, and symmetry lies closer to the structural layer of natural law than any specific dynamical equation.

### 詳解 3：場的實在性判準

場算不算真實存在，現代物理的回答是肯定的，判準有三：場攜帶能量與動量，可由輻射壓與坡印廷向量測量；場以有限速度傳播擾動，電磁波從發射到接收的時間延遲可測；場有獨立的自由度，空無一物的空間中仍可存在電磁波與量子真空漲落。滿足這三點的東西，若仍稱之為計算虛構，便需要解釋虛構如何推動太陽帆。基礎階段要求學生接受這個結論，並理解它如何為日後量子場論的「粒子是場的激發」埋下伏筆。

Whether fields really exist receives an affirmative answer in modern physics, on three criteria: fields carry energy and momentum, measurable through radiation pressure and the Poynting vector; fields propagate disturbances at finite speed, with measurable delay between emission and reception of electromagnetic waves; and fields possess independent degrees of freedom, since electromagnetic waves and quantum vacuum fluctuations can exist in otherwise empty space. Anything satisfying these three points, if still called a computational fiction, would need to explain how a fiction pushes a solar sail. The foundation phase asks students to accept this conclusion and see how it foreshadows quantum field theory's dictum that particles are excitations of fields.

### 詳解 4：現代物理的教學時機

現代物理放在二年級，是圖像先行策略的體現。相對論與量子概念違反日常直覺，若等到形式主義齊備才接觸，學生會把錯誤直覺固化多年，且在電磁學等課程中反覆被光速不變、光子能量等概念絆倒。先在 PHYS 2022 建立定量圖像——能算時間膨脹、能算光電效應、能算氫原子能階——日後量子力學與相對論課程便是在已有圖像上加形式，而非同時建圖像與形式。代價是某些結論只能先接受後證明，但這正是螺旋進程的設計：第一次重訪時補上證明。

Placing modern physics in Year 2 embodies a picture-first strategy. Relativity and quantum concepts violate everyday intuition; if contact waits until formalism is complete, false intuition hardens for years, and concepts such as the invariance of light speed and photon energy trip students repeatedly in courses like electromagnetism. Building a quantitative picture first in PHYS 2022 — computing time dilation, the photoelectric effect and hydrogen energy levels — means later quantum mechanics and relativity courses add formalism onto an existing picture rather than building both at once. The cost is that some conclusions must be accepted before they are proved, but that is exactly the design of the spiral process: the proof arrives on the first revisit.

### 詳解 5：實驗替代的邊界

實驗替代的邊界可以這樣劃：數據分析、誤差傳播、作圖與擬合、實驗設計的邏輯，這些可用公開數據與模擬充分訓練；儀器操作、接線排障、判斷接觸不良與接地迴路、對異常讀數的嗅覺，這些必須在真實硬件前培養。自學者的務實方案是三層替代：先用模擬建立預期，再用公開數據練習分析，最後以低成本器材——手機感測器、簡易電路套件——做真實測量。手機的加速度計、磁力計與光感測器，足以支撐力學與電磁學的多數基礎實驗。

The boundary of laboratory substitution can be drawn as follows: data analysis, error propagation, graphing and fitting, and the logic of experimental design can be fully trained with public data and simulations; instrument operation, wiring and troubleshooting, judging poor contacts and ground loops, and a nose for anomalous readings must be cultivated in front of real hardware. A pragmatic self-study scheme has three layers: use simulations to build expectations, use public data to practise analysis, and finally make real measurements with low-cost equipment — phone sensors and simple circuit kits. A phone's accelerometer, magnetometer and light sensor suffice for most foundation experiments in mechanics and electromagnetism.

### 詳解 6：榮譽序列的深度與速度

榮譽序列的設計意圖通常是深度而非單純加速：同樣的力學與電磁學主題，加入更完整的推導、更少跳步、更難的習題，並提前引入拉格朗日力學或相對論的視角。判斷自己是否適合榮譽序列，標準不是「學得快不快」，而是「是否享受推導本身」：若學生對每條公式都想問為什麼，榮譽序列的深度是滋養；若學生只想盡快通過，深度會變成負擔。自學者可自由混合兩條序列的教材，取榮譽版的推導配常規版的習題量。

The design intent of an honors sequence is usually depth rather than mere acceleration: the same mechanics and electromagnetism topics with more complete derivations, fewer skipped steps, harder problems, and early glimpses of Lagrangian mechanics or relativity. The criterion for suitability is not how fast one learns but whether one enjoys derivation itself: if a student wants to ask why about every formula, honors depth is nourishment; if a student only wants to pass quickly, depth becomes burden. Self-learners can freely mix materials from both sequences, taking honors derivations with regular problem volume.

### 詳解 7：非主修科目對主修生的價值

非主修科目對主修生的價值取決於時機。核心工具未自動化時，時間應優先投入普通物理與數學，此時通識科目是機會成本；核心工具穩固後，天文學提供的宇宙尺度感、能源科目提供的社會脈絡、生物物理提供的跨界視角，都會反哺主修學習，成為選擇研究方向的資訊。一個實用的判準是：若學生能在普通物理考試中穩定取得高分且習題做得輕鬆，便有餘裕投資廣度；若仍在及格邊緣掙扎，廣度應暫緩。

The value of non-major courses to majors depends on timing. Before core tools are automatic, time should go first to general physics and mathematics, and general-education courses carry opportunity cost; once core tools are solid, the cosmic sense of scale from astronomy, the social context from energy courses and the cross-boundary perspective from biological physics all feed back into major study as information for choosing research directions. A practical criterion: students who score consistently high in general physics and find problems easy have margin to invest in breadth; those still struggling near the pass line should defer breadth.

### 詳解 8：「主修真正起點」的含義

稱 PHYS 2124 為主修真正起點，貶低的不是基礎科目的價值，而是標誌學習模式的轉變。基礎階段的典型任務是解有標準答案的問題：給定模型，算出結果。數學方法之後的任務逐漸變成建模：面對未簡化的現象，選擇變量、寫下方程式、判斷近似、分析解的行為。這個轉變需要數學語言的系統掌握，因此以數學方法為界是合理的。基礎科目提供的圖像與守恆直覺，在建模階段不但不失效，反而是判斷模型是否合理的依據。

Calling PHYS 2124 the true start of the major does not belittle the foundation courses; it marks a change in learning mode. The typical foundation task is solving problems with standard answers: given a model, compute the result. After mathematical methods, the task gradually becomes modelling: facing unsimplified phenomena, choosing variables, writing equations, judging approximations and analysing the behaviour of solutions. This transition requires systematic command of mathematical language, so drawing the line at mathematical methods is reasonable. The pictures and conservation intuition from foundation courses do not expire at the modelling stage; they become the basis for judging whether a model is sensible.

### 詳解 9：量級估算的訓練價值

量級估算訓練的是把未知拆解為已知因子的能力。以估算教室空氣分子數目為例：體積約一百立方米，每摩爾氣體約佔二十四公升，阿伏伽德羅常數約六乘十的二十三次方，三者相乘即得約十的二十七次方量級。整個過程不需要精確數據，需要的是因子分解與單位意識。這種能力在研究中用於快速判斷實驗可行性，在日常中用於識破數量級錯誤的宣稱。計算機算得準，但不會告訴你答案應該多大；後者正是估算訓練的目標。

Order-of-magnitude estimation trains the ability to decompose the unknown into known factors. Estimating the number of air molecules in a classroom, for example: volume about one hundred cubic metres, one mole of gas occupying about twenty-four litres, Avogadro's constant about six times ten to the twenty-third — multiplying gives roughly ten to the twenty-seventh. The process needs no precise data, only factorisation and unit awareness. This ability judges experimental feasibility quickly in research and exposes order-of-magnitude errors in everyday claims. Computers compute accurately but do not tell you how large an answer should be; the latter is exactly what estimation training targets.

### 詳解 10：基礎階段完成的操作標準

基礎階段完成的操作標準可定為五項能力，缺一不可：第一，能對力學與電磁學問題獨立建模並寫出方程式；第二，能用守恆量檢查結果的合理性；第三，能陳述所用模型的適用範圍與近似條件；第四，能設計簡單測量並完成誤差分析；第五，能定量處理相對論與量子入門問題，如時間膨脹、光電效應與氫原子能階。五項皆備者，進入 PHYS 2124 與主修核心將水到渠成；缺任何一項，都應先回補再前進，因為主修課程假設這五項同時在場。

The operational criterion for completing the foundation phase can be set as five indispensable capabilities: first, modelling mechanics and electromagnetism problems independently and writing their equations; second, checking results for reasonableness with conserved quantities; third, stating the domain and approximation conditions of models used; fourth, designing simple measurements and completing error analysis; fifth, handling introductory relativity and quantum problems quantitatively, such as time dilation, the photoelectric effect and hydrogen energy levels. Those possessing all five will enter PHYS 2124 and the core major smoothly; anyone missing one should repair it before advancing, because core courses assume all five are present simultaneously.

```mermaid
gantt
    title 基礎階段自學節奏 Foundation self-study rhythm
    dateFormat YYYY-MM-DD
    section 力學 Mechanics
    PHYS 1112 與實驗 :a1, 2026-01-01, 90d
    section 電磁學 Electromagnetism
    PHYS 1114 與實驗 :a2, after a1, 90d
    section 現代物理 Modern
    PHYS 2022 與實驗 :a3, after a2, 75d
    section 數學方法 Methods
    PHYS 2124 :a4, after a3, 90d
```

上圖以甘特圖示範一種自學節奏：力學、電磁學、現代物理、數學方法依次推進，每段約三個月，實驗與講授同步。節奏的具體長度因人而異，關鍵是次序與同步性——實驗不落後於理論太遠，數學練習不中斷。原文提到跟隨此路徑約十二至十八個月可達學士程度，這個估計對全職自學者大致合理，兼職者應按比例延長並以能力標準而非日曆判斷進度。

The Gantt chart above illustrates one self-study rhythm: mechanics, electromagnetism, modern physics and mathematical methods advancing in sequence, about three months each, with laboratories synchronised to lectures. Exact durations vary by person; the keys are order and synchrony — laboratories not lagging far behind theory, and mathematics practice never interrupted. The original mentions reaching bachelor's level in about twelve to eighteen months along this path, a reasonable estimate for full-time self-learners; part-time learners should scale it proportionally and judge progress by capability criteria rather than the calendar.

## 如何使用本資料夾 How to Use This Folder

使用本資料夾的方法可以歸納為四步。第一步是定位：對照科目地圖與自己的背景，判斷入口在代數版、微積分版還是榮譽序列。第二步是推進：按依賴次序逐科學習，每科完成後以深度問題自我考核。第三步是重訪：每完成一科，回頭用新工具重看舊概念，執行螺旋進程。第四步是檢驗：以詳解十的五項能力標準判斷是否完成基礎，達標後進入數學方法與主修核心。

Using this folder can be summarised in four steps. The first is locating: compare the course map with your own background and judge whether the entry point is the algebra-based, calculus-based or honors sequence. The second is advancing: study course by course in dependency order, self-examining with the deep questions after each. The third is revisiting: after each course, look back at old concepts with new tools, executing the spiral process. The fourth is verifying: judge foundation completion by the five capability criteria of the tenth detailed solution, and upon meeting them enter mathematical methods and the core major.

每個科目檔案遵循統一的格式：核心心智模型、根本分歧、深度問題、深度探討與詳解，並以雙語對照呈現。這種統一性本身是學習工具——讀者熟悉格式後，便能把注意力全部放在內容差異上，比較不同科目如何處理同一概念。原文同時提到跨資料夾的資源、作品集項目與進度追蹤，讀者應把基礎階段的習題解答與實驗報告保存下來，它們既是進度證據，也是日後申請研究機會時的作品材料。

Each course file follows a uniform format: core mental models, fundamental disagreements, deep questions, deep dives and detailed solutions, presented bilingually. This uniformity is itself a learning tool — once readers know the format, they can devote full attention to content differences and compare how different courses handle the same concept. The original also mentions cross-folder resources, portfolio projects and progress tracking; readers should preserve foundation-phase problem solutions and laboratory reports, as they are both evidence of progress and material for future research applications.

```mermaid
pie title 基礎階段時間分配建議 Suggested foundation time allocation
    "力學 Mechanics" : 25
    "電磁學 Electromagnetism" : 30
    "現代物理 Modern physics" : 20
    "實驗 Laboratories" : 15
    "數學練習 Mathematics practice" : 10
```

上圖的圓餅圖給出一個時間分配的起點建議：電磁學比重最高，因為它既是原文的第一優先，也是進階課程最常假設的地基；實驗佔一成半，體現心智模型五的立場；數學練習獨立成項，提醒讀者不要等到數學方法才補數學。比例應按個人診斷調整，診斷的方法是做歷屆題目並記錄錯誤類型。

The pie chart above gives a starting suggestion for time allocation: electromagnetism carries the largest share because it is both the original's first priority and the foundation most often assumed by advanced courses; laboratories take fifteen percent, embodying the stance of the fifth mental model; mathematics practice is its own item, reminding readers not to wait until mathematical methods to repair mathematics. Proportions should be adjusted by personal diagnosis, performed by working past papers and recording error types.

## 總結 Summary

本總覽把十五門基礎科目整理為一張可導航的地圖：非主修科目提供版圖，普通物理序列打地基，專門基礎開始分流，數學方法開啟主修核心。五個心智模型——依賴次序、守恆貨幣、場的實在、模型邊界、實驗迴路——是穿越這張地圖的羅盤；三個根本分歧提醒讀者路徑形狀、廣深取捨與標準化程度都沒有唯一答案，只有適合自己起點的答案；十個深度問題與詳解則把判斷標準具體化。

This overview organises fifteen foundation courses into a navigable map: non-major courses provide the panorama, the general physics sequence lays the foundation, specialised foundations begin to branch, and mathematical methods opens the core major. The five mental models — dependency order, conservation currency, the reality of fields, model boundaries and the experimental loop — are the compass for crossing this map; the three fundamental disagreements remind readers that path shape, breadth-depth trade-offs and degree of standardisation have no single answer, only answers fitting one's starting point; and the ten deep questions with their detailed solutions make the judgement criteria concrete.

原文最後更新於 2026 年 6 月 7 日並與 HKUST 課程目錄對齊；本版保留其全部科目事實與自學優先次序，修訂常數至現行國際單位制，並以雙語對照的完整論述取代原有的綱要式筆記。讀者若只記住一句話，應記住原文的學習哲學：懂得推導而不靠死記，理解每個方程背後的物理直覺、每條理論背後的實驗證據、每個方法背後的限制與範圍。

The original was last updated on 7 June 2026 and aligned with the HKUST course catalog; this edition preserves all its course facts and self-study priorities, revises constants to the current SI, and replaces the original outline-style notes with complete bilingual exposition. If readers remember only one sentence, it should be the original's learning philosophy: know how to derive rather than memorising, and understand the physical intuition behind every equation, the experimental evidence behind every theory, and the limitations and scope behind every method.

## References

- Newton (1687). Isaac Newton, *Philosophiæ Naturalis Principia Mathematica*. London: Royal Society.
- Planck (1901). Max Planck, "Ueber das Gesetz der Energieverteilung im Normalspectrum." *Annalen der Physik* 4: 553–563.
- Einstein (1905). Albert Einstein, "Über einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt." *Annalen der Physik* 17: 132–148.
- Bohr (1913). Niels Bohr, "On the Constitution of Atoms and Molecules." *Philosophical Magazine* 26: 1–25.
- Feynman (1963). Richard P. Feynman, Robert B. Leighton & Matthew Sands, *The Feynman Lectures on Physics*, Vol. I. Reading, MA: Addison-Wesley.
- Hake (1998). Richard R. Hake, "Interactive-engagement versus traditional methods: A six-thousand-student survey of mechanics test data for introductory physics courses." *American Journal of Physics* 66: 64–74.
- Mazur (1997). Eric Mazur, *Peer Instruction: A User's Manual*. Upper Saddle River, NJ: Prentice Hall.
- Griffiths (2017). David J. Griffiths, *Introduction to Electrodynamics*, 4th edition. Cambridge: Cambridge University Press.
- Knight (2017). Randall D. Knight, *Physics for Scientists and Engineers: A Strategic Approach*, 4th edition. Boston: Pearson.
- Serway (2019). Raymond A. Serway & John W. Jewett, *Physics for Scientists and Engineers with Modern Physics*, 10th edition. Boston: Cengage.
- Young (2020). Hugh D. Young & Roger A. Freedman, *University Physics with Modern Physics*, 15th edition. Harlow: Pearson.

