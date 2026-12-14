# PHYS 1003 — Energy & Environmental Issues 能量與環境議題

> Phase 1 BSc Foundation | HKUST PHYS 1003 | Energy systems, climate physics, sustainability

本課程把能量看成一條由來源、轉換、輸送、儲存到最終服務的物理鏈，而不是一堆孤立的技術名詞。學生要學會追蹤焦耳去了哪裏、熵在哪裏產生、碳在哪裏累積，以及任何方案在數量級上是否真的能回應問題。所有涉及市場與全球統計的數字在本文都附年份與來源，或明確標示為示意估算，避免把會隨年份改變的價格誤當成物理常數。

This course treats energy as a physical chain running from source through conversion, transport and storage to final services, rather than as a pile of isolated technology names. Students learn to trace where joules go, where entropy is produced, where carbon accumulates, and whether any proposal can plausibly answer the problem at order-of-magnitude scale. Every market or global statistic below carries a year and source, or is explicitly labelled an illustrative estimate, so that prices which change with time are never mistaken for physical constants.

物理學在這裏的貢獻不是替政策下結論，而是劃出不可逾越的邊界：熱機效率有卡諾上限，風力機有貝茲上限，光伏單結有肖克利—奎瑟上限，大氣輻射有能量守恆的約束。邊界之內，經濟、地理、制度與價值判斷決定我們選哪一條路；邊界之外，再好的口號也不能讓方案成立。分辨這兩層，是本課最重要的思維習慣。

The contribution of physics here is not to dictate policy conclusions but to draw boundaries that cannot be crossed: heat engines face the Carnot limit, wind turbines the Betz limit, single-junction photovoltaics the Shockley–Queisser limit, and atmospheric radiation the constraint of energy conservation. Inside those boundaries, economics, geography, institutions and values decide which path we take; outside them, no slogan can make a proposal work. Distinguishing these two layers is the most important habit of mind in this course.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文 | English | 物理意義 Physical meaning | 單位或標誌 Unit / marker |
|---|---|---|---|
| 一次能源 | Primary energy | 未經轉換的能源形態 | EJ yr⁻¹ |
| 最終能源 | Final energy | 送到用戶的能源 | kWh, GJ |
| 有用能／㶲 | Exergy | 理想情況下可做的最大功 | J |
| 卡諾效率 | Carnot efficiency | 熱機效率的熱力學上限 | 無量綱 dimensionless |
| 容量因子 | Capacity factor | 實際發電量除以滿載發電量 | % |
| 平準化度電成本 | LCOE | 全壽命成本除以全壽命電量 | USD kWh⁻¹ |
| 輻射強迫 | Radiative forcing | 淨輻射通量的改變 | W m⁻² |
| 氣候敏感度 | Climate sensitivity (ECS) | 二氧化碳加倍後的平衡升溫 | K |
| 全球增溫潛勢 | Global warming potential | 相對二氧化碳的積分強迫 | 無量綱 dimensionless |
| 貝茲極限 | Betz limit | 風力機功率係數上限 16/27 | 59.3% |
| 肖克利—奎瑟極限 | Shockley–Queisser limit | 單結光伏效率上限 | 約 33% |
| 往返效率 | Round-trip efficiency | 儲能放出除以充入的能量 | % |
| 能量密度 | Energy density | 每公斤或每升儲存的能量 | Wh kg⁻¹, MJ L⁻¹ |
| 碳預算 | Carbon budget | 某升溫上限容許的累積排放 | GtCO₂ |
| 碳捕集與封存 | Carbon capture and storage | 捕集二氧化碳並地質封存 | MtCO₂ yr⁻¹ |
| 直接空氣捕集 | Direct air capture | 從空氣中分離二氧化碳 | USD tCO₂⁻¹ |
| 電解水 | Water electrolysis | 用電把水分解成氫和氧 | kWh kg⁻¹ H₂ |
| 熱泵性能係數 | Coefficient of performance | 搬運的熱除以輸入的功 | 無量綱 dimensionless |
| 反照率 | Albedo | 反射的短波輻射比例 | 無量綱 dimensionless |
| 溫室效應 | Greenhouse effect | 大氣吸收長波輻射造成的增溫 | 約 33 K |
| 抽水蓄能 | Pumped hydro storage | 用高低水庫儲存位能 | GWh |
| 電網慣量 | Grid inertia | 旋轉機械抵抗頻率變化的能力 | s |
| 外部性 | Externality | 未計入價格的社會成本 | USD tCO₂⁻¹ |
| 公地悲劇 | Tragedy of the commons | 共享資源被過度使用的困局 | — |
| 能源回報率 | Energy return on investment | 產出能量除以投入能量 | 無量綱 dimensionless |
| 學習曲線 | Learning curve | 累積產量翻倍時成本下降比例 | % per doubling |

## 五個核心心智模型 Five Mental Models

### 心智模型一：能量品質比數量重要 Mental Model 1: Quality over Quantity

熱力學第一定律說能量守恆，第二定律卻說做功能力會在不可逆過程中不斷降級。一焦耳高溫熱、一焦耳電、一焦耳接近環境溫度的廢熱，在數量上相等，在價值上完全不同：電可以幾乎全部變成功，低溫廢熱卻大部分只能散失。㶲正是量度這種品質的量，任何能源分析若只數焦耳而不問溫度與形式，就會系統性地高估廢熱回收、低估電力節約。

The first law says energy is conserved, but the second law says the capacity to do work is degraded in every irreversible process. A joule of high-temperature heat, a joule of electricity and a joule of waste heat near ambient temperature are equal in quantity and utterly different in value: electricity can be converted almost entirely into work, whereas low-grade heat mostly dissipates. Exergy measures exactly this quality, and any energy analysis that counts joules without asking about temperature and form will systematically overvalue waste-heat recovery and undervalue electricity saving.

卡諾效率把這個道理寫成公式：熱機在高溫熱源與低溫冷源之間工作，效率上限只由兩個絕對溫度決定。燃煤電廠蒸汽溫度受材料限制，實際效率約三至四成並非工程師不努力，而是熱力學天花板加上摩擦、傳熱溫差等不可逆損失共同作用的結果。相反，電動機把電變成功不受卡諾限制，效率可超過九成，這正是電氣化在終端用能佔優的物理根源。

The Carnot efficiency writes this idea as a formula: for a heat engine working between a hot source and a cold sink, the efficiency ceiling depends only on the two absolute temperatures. Steam temperatures in coal plants are limited by materials, and real efficiencies of roughly thirty to forty percent reflect not lazy engineering but the thermodynamic ceiling combined with friction and finite temperature differences in heat transfer. An electric motor, by contrast, converts electricity to work without a Carnot limit and can exceed ninety percent efficiency, which is the physical root of electrification's advantage at the point of end use.

$$ \eta_{\mathrm{Carnot}} = 1 - \frac{T_C}{T_H} $$

### 心智模型二：先算數量級，再談方案 Mental Model 2: Orders of Magnitude First

全球能源系統的規模大得反直覺：依國際能源署《世界能源展望》近年版本，全球一次能源供應約為每年六百艾焦耳量級，化石燃料仍佔八成左右。任何聲稱能「解決」能源問題的技術，都必須先回答它每年能提供多少艾焦耳、需要多少材料與土地、部署速度是否跟得上。數量級估算不能取代詳細設計，但它能在五分鐘內淘汰物理上不可能的提案。

The scale of the global energy system defies intuition: according to recent editions of the IEA World Energy Outlook, global primary energy supply is of order six hundred exajoules per year, with fossil fuels still supplying roughly eighty percent. Any technology claiming to "solve" the energy problem must first answer how many exajoules per year it can deliver, how much material and land it needs, and whether its deployment rate can keep up. Order-of-magnitude estimation cannot replace detailed design, but it can eliminate physically impossible proposals within five minutes.

同樣的紀律適用於個人尺度：一個家庭每年用電約一萬度是示意量級，屋頂光伏每年每千瓦約產一千至一千五百度電，兩者一除便知需要數千瓦裝機。把每個主張換算成焦耳、瓦特與年，再檢查單位是否配平，是物理學家面對能源辯論時最可靠的防身工具。數字若沒有年份與來源，就只能當示意，不能當證據。

The same discipline applies at household scale: a home using roughly ten thousand kilowatt-hours per year is an illustrative magnitude, rooftop photovoltaics yield roughly one thousand to fifteen hundred kilowatt-hours per kilowatt per year, and dividing one by the other shows that several kilowatts of capacity are needed. Converting every claim into joules, watts and years, then checking that the units balance, is the physicist's most reliable defence in energy debates. A number without a year and source is an illustration, not evidence.

### 心智模型三：間歇性是系統問題，不是面板問題 Mental Model 3: Intermittency Is a System Problem

太陽能的容量因子約一至兩成半、陸上風電約兩成半至四成半，這些是地點與天氣決定的示意範圍，不是設備故障。真正的挑戰在於供需在每一秒都要平衡：電網頻率的微小偏差，就是發電與負荷不匹配的即時信號。因此高比例可再生能源需要的不是「更好的面板」，而是儲能、輸電、需求響應、地理分散與可調度電源組成的系統組合。

Capacity factors of roughly ten to twenty-five percent for solar and twenty-five to forty-five percent for onshore wind are illustrative ranges set by location and weather, not equipment failures. The real challenge is that supply and demand must balance every second: small deviations in grid frequency are the instantaneous signal of mismatch between generation and load. A high share of renewables therefore needs not "better panels" but a system portfolio of storage, transmission, demand response, geographic diversity and dispatchable generation.

儲能的物理分工按時間尺度展開：電池擅長分鐘至數小時，抽水蓄能擅長數小時至一天，氫與其他化學燃料才可能跨越數週的季節缺口。把不同時間尺度的問題混為一談，是能源討論最常見的錯誤之一。問「儲能夠不夠」之前，必須先問「要填補的是哪一段時長、多大的功率缺口」。

Storage divides by timescale: batteries excel from minutes to a few hours, pumped hydro from hours to a day, and hydrogen or other chemical fuels are the candidates for seasonal gaps lasting weeks. Conflating problems of different timescales is one of the commonest errors in energy discussion. Before asking whether storage is "enough", one must ask which duration and how large a power gap it has to fill.

```mermaid
flowchart LR
    A[Primary sources 一次能源] --> B[Conversion 轉換]
    B --> C[Electricity grid 電網]
    B --> D[Heat 熱]
    B --> E[Transport 交通]
    C --> F[Storage 儲能]
    F --> C
    C --> G[End-use services 終端服務]
    D --> G
    E --> G
    B -.->|CO2 emissions 排放| H[Atmosphere 大氣]
    H -.->|Radiative forcing 強迫| I[Climate 氣候]
```

### 心智模型四：氣候是應用物理 Mental Model 4: Climate Is Applied Physics

地球的能量平衡由入射太陽輻射、反照率與向外長波輻射三者決定，溫室氣體改變的是大氣對長波輻射的不透明度。二氧化碳濃度由工業化前約二百八十 ppm 上升至二零二三年約四百二十 ppm（世界氣象組織溫室氣體公報的量級），輻射強迫隨濃度對數增長，這些都可由輻射傳輸物理直接計算，而非統計外推。

Earth's energy balance is set by incoming solar radiation, albedo and outgoing longwave radiation, and greenhouse gases change the atmosphere's opacity to that longwave radiation. Carbon dioxide has risen from about 280 ppm before industrialisation to about 420 ppm in 2023, the magnitude reported in the WMO Greenhouse Gas Bulletin, and radiative forcing grows logarithmically with concentration; all of this follows from radiative-transfer physics rather than statistical extrapolation.

反饋決定最終升溫：水蒸氣反饋放大初始增溫，冰雪反照率反饋在極地放大，雲反饋最不確定。政府間氣候變化專門委員會第六次評估報告給出的平衡氣候敏感度可能範圍約為二點五至四攝氏度每二氧化碳加倍，最佳估計約三度。理解不確定性的來源——主要是雲過程——比記住一個數字重要得多。

Feedbacks decide the final warming: water-vapour feedback amplifies the initial warming, ice–albedo feedback amplifies it further in polar regions, and cloud feedback is the most uncertain. The IPCC Sixth Assessment Report gives a likely range for equilibrium climate sensitivity of about 2.5 to 4 °C per doubling of carbon dioxide, with a best estimate near 3 °C. Understanding where the uncertainty comes from — mainly cloud processes — matters far more than memorising a single number.

$$ \Delta F = 5.35\,\ln\!\left(\frac{C}{C_0}\right)\ \mathrm{W\,m^{-2}} $$

### 心智模型五：外部性與公地悲劇 Mental Model 5: Externalities and the Commons

大氣是典型的共享資源：任何人排放二氧化碳，成本由全球與未來世代承擔，收益卻歸排放者。哈丁在一九六八年提出的公地悲劇框架解釋了為何自願節制難以奏效，而奧斯特羅姆的研究則顯示社群在適當制度下可以治理共享資源。物理學給出碳預算的總量，制度設計決定這份預算如何分配、由誰付費。

The atmosphere is a classic shared resource: whoever emits carbon dioxide keeps the benefit while the cost falls on the whole world and on future generations. Hardin's 1968 tragedy-of-the-commons framework explains why voluntary restraint struggles, while Ostrom's work shows that communities can govern shared resources under suitable institutions. Physics sets the total carbon budget; institutional design decides how that budget is allocated and who pays.

碳定價、法規標準與公共投資是三類主要工具，各有物理與經濟上的適用範圍。價格工具讓市場尋找最便宜的減排路徑，標準工具保證特定技術門檻，公共投資處理電網等市場不願獨自承擔的基礎設施。判斷一項政策時，要同時問它改變了哪個物理流量、激勵了誰、以及泄漏到其他地區或時段的排放有多少。

Carbon pricing, regulatory standards and public investment are the three main instrument families, each with its own physical and economic domain of applicability. Price instruments let markets find the cheapest abatement path, standards guarantee specific technology thresholds, and public investment handles infrastructure such as grids that markets will not fund alone. Judging a policy means asking simultaneously which physical flow it changes, whom it incentivises, and how much emission leaks to other regions or times.

```mermaid
mindmap
  root((Energy and Environment))
    Sources
      Fossil fuels
      Nuclear fission
      Solar and wind
      Hydro and geothermal
    Limits
      Carnot
      Betz
      Shockley Queisser
      Carbon budget
    System
      Grid balance
      Storage timescales
      Electrification
    Climate
      Radiative forcing
      Feedbacks
      Sensitivity
    Institutions
      Carbon pricing
      Standards
      Commons governance
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：核電是必需支柱還是不可接受的風險 Fundamental Disagreement 1: Nuclear Power

支持核電的最強論證建立在能量密度與可調度性上：鈾裂變每公斤釋放的能量約為煤的數百萬倍，一座千兆瓦級反應堆全年穩定供電，佔地遠小於同等年發電量的風光電站，且運行排放接近零。依政府間氣候變化專門委員會與國際能源署的多數淨零路徑，核電在深度脫碳情景中通常保留一席之地，因為它能在無風無光的冬季夜晚提供不依賴天氣的電力。法國長期以核電為主的電力結構，其人均電力排放遠低於以煤為主的國家，這是可查證的歷史紀錄而非模型假設。

The strongest pro-nuclear argument rests on energy density and dispatchability: fission releases millions of times more energy per kilogram than coal, a gigawatt-scale reactor supplies power steadily all year on far less land than wind or solar plant of equal annual output, and operational emissions are near zero. In most IPCC and IEA net-zero pathways nuclear retains a role in deep-decarbonisation scenarios because it provides weather-independent power on calm winter nights. France's long-standing nuclear-heavy electricity mix, with per-capita power-sector emissions far below coal-heavy countries, is a verifiable historical record rather than a modelling assumption.

反對核電的最強論證則指向風險的尾部與時間尺度：嚴重事故概率低但後果跨越國界與世代，乏燃料中的長壽命核素要求地質處置庫在萬年尺度上保持隔離，這超出了任何人類制度曾被驗證的壽命。同時，新建核電在多數西方國家的工期與造價紀錄不佳，機會成本真實存在：同一筆資金投入風光加儲能，可能更快減排。德國在福島事故後加速棄核，是價值判斷凌駕於平均死亡率統計的典型案例。

The strongest anti-nuclear argument points to tail risk and timescale: severe accidents are improbable but their consequences cross borders and generations, and long-lived nuclides in spent fuel require geological repositories to isolate them for tens of thousands of years, beyond the verified lifetime of any human institution. Meanwhile new nuclear build in most Western countries has a poor record on schedule and cost, so the opportunity cost is real: the same money in renewables plus storage may cut emissions faster. Germany's accelerated phase-out after Fukushima is the classic case of value judgement overriding average mortality statistics.

裁決的關鍵在於分清三個不同的問題：單位電量的平均死亡率統計上核電與風電同屬最低之列，遠低於煤電，這是多項同行評審彙編的一致結論；但平均值不能回答社會願意承擔何種尾部風險，也不能回答本地造價與工期是否可控。把「核電安全嗎」拆成「平均風險、尾部風險、成本與速度」三問，爭論才會從立場對撞變成可檢驗的主張。原文中若干具體死亡數字來源不明，本文不予沿用。

Adjudication requires separating three different questions: per unit of electricity, average mortality statistics consistently place nuclear and wind among the lowest, far below coal, in peer-reviewed compilations; but averages cannot answer what tail risk a society will accept, nor whether local cost and schedule are controllable. Splitting "is nuclear safe?" into average risk, tail risk, and cost-and-speed turns a clash of positions into testable claims. Several specific mortality figures in the source file lacked provenance and are not repeated here.

### 根本分歧二：碳捕集延續化石時代還是不可或缺的橋樑 Fundamental Disagreement 2: Carbon Capture

支持碳捕集與封存的最強論證是：水泥、鋼鐵、化工等行業的工藝排放難以靠電氣化消除，某些地區的電網也需要可調度的低碳電源作後備，而地質封存的理論容量達數千吉噸量級。國際能源署淨零路徑中，碳捕集在二零五零年承擔的減排量為數吉噸每年量級，移除它會令整體成本顯著上升。對已建成的工業設施而言，加裝捕集可能是唯一能在十年內大幅減排的選項。

The strongest case for carbon capture and storage is that process emissions from cement, steel and chemicals cannot be removed by electrification alone, some grids need dispatchable low-carbon backup, and theoretical geological storage capacity is of order thousands of gigatonnes. In IEA net-zero pathways, capture handles several gigatonnes per year by 2050, and removing it raises total system cost substantially. For existing industrial plant, retrofitting capture may be the only option that cuts emissions deeply within a decade.

反對者的最強論證是歷史紀錄與能量代價：碳捕集項目數十年來屢屢延期、超支，實際捕集量遠低於設計值，且捕集本身消耗大量能量，降低電廠淨效率約一至兩成（示意量級）。更深層的批評是鎖定效應——捕集承諾被用來延續化石開採，而每一吉噸靠捕集避免的排放，成本通常高於靠風光替代避免的同一吉噸。若資金有限，應先投向已證實可規模化的選項。

The strongest opposing argument is the historical record and the energy penalty: capture projects have repeatedly run late and over budget for decades, actual captured volumes fall well short of design values, and capture itself consumes large amounts of energy, cutting net plant efficiency by roughly ten to twenty percentage points as an illustrative magnitude. The deeper criticism is lock-in — capture promises are used to prolong fossil extraction, while each gigatonne avoided by capture typically costs more than the same gigatonne avoided by wind and solar substitution. With limited funds, proven scalable options should come first.

兩邊其實同意物理事實，分歧在部署速度與制度可信度：捕集的熱力學下限遠低於現行工藝能耗，理論上仍有改進空間，但「理論上可行」與「按時按預算建成」是兩回事。合理的裁決方式是分行業看：對工藝排放，捕集近乎無可替代；對電力部門，它必須與風光加儲能的實測成本正面競爭，而非靠情景假設勝出。

Both sides actually agree on the physics; they differ on deployment speed and institutional credibility. The thermodynamic minimum work of separation lies far below current process energy use, so improvement is possible in principle, but "possible in principle" and "built on time and budget" are different claims. A sensible adjudication is sector by sector: for process emissions capture is nearly irreplaceable, while in electricity it must compete head-on with the measured cost of renewables plus storage rather than winning by scenario assumption.

### 根本分歧三：太陽輻射管理是救生索還是道德風險 Fundamental Disagreement 3: Solar Radiation Management

支持研究太陽輻射管理的最強論證是速度與成本的物理不對稱：把少量氣溶膠送入平流層，理論上可在數月內抵消相當一部分增溫，年度成本估計遠低於全球減排總成本（各研究估計差異很大，屬未定論數字）。若氣候系統出現臨界點逼近的證據，擁有一項已研究清楚的應急選項，比臨時 improvisation 更負責任；研究本身不等於部署。

The strongest argument for researching solar radiation management is the physical asymmetry of speed and cost: injecting modest amounts of aerosol into the stratosphere could in theory offset a substantial fraction of warming within months, at estimated annual costs far below total global abatement cost, though published estimates vary widely and remain unsettled. If evidence emerged that a climate tipping point was imminent, having a well-studied emergency option would be more responsible than improvising; research itself is not deployment.

反對者的最強論證是它只遮掩溫度而不處理病因：大氣二氧化碳繼續累積，海洋酸化照常進行，一旦部署中斷，累積的強迫會在數年內迅速兌現為「終止衝擊」。區域降雨格局的改變可能讓某些地區受害，而誰有權調節全球恆溫器並無合法治理框架。更根本的是道德風險：廉價的遮陽承諾會削弱減排的政治意志，把問題推給下一代。

The strongest opposing argument is that it masks temperature without treating the cause: atmospheric carbon dioxide keeps accumulating, ocean acidification proceeds unchanged, and if deployment stopped, the accumulated forcing would be realised within years as a termination shock. Shifts in regional rainfall could harm some regions, and no legitimate governance framework decides who may adjust the planetary thermostat. Most fundamentally there is moral hazard: a cheap sunshade promise weakens political will to cut emissions and bequeaths the problem to the next generation.

與二氧化碳移除相比，兩者處於完全不同的物理位置：移除直接降低濃度與酸化，但速度慢、能耗高；輻射管理快而便宜，卻製造新的依賴。本文的立場是把三者排序——減排為主、移除為輔、輻射管理只作受嚴格治理的研究對象——並指出任何把輻射管理當作減排替代品的主張，都混淆了溫度症狀與碳存量病因。

Compared with carbon dioxide removal, the two occupy entirely different physical positions: removal directly lowers concentration and acidification but is slow and energy-hungry; radiation management is fast and cheap but creates a new dependency. This text ranks them as mitigation first, removal as a complement, and radiation management only as a strictly governed research topic, and notes that any claim treating radiation management as a substitute for emission cuts confuses the temperature symptom with the carbon-stock cause.

```mermaid
stateDiagram-v2
    [*] --> FossilDominant
    FossilDominant --> Transition: renewables cheaper
    Transition --> HighRenewables: storage and grid built
    HighRenewables --> NetZero: firm low carbon added
    Transition --> LockIn: capture promises delay cuts
    LockIn --> Transition: policy correction
    NetZero --> [*]
```

## 十個深度問題 Ten Deep Questions

1. **全球增溫潛勢如何由積分定義，甲烷的數值為何隨時間尺度改變？** 甲烷在大氣中約十二年量級被氧化，二氧化碳的擾動卻有長尾，因此一百年尺度的潛勢約為二十八至三十六（政府間氣候變化專門委員會評估的量級，視是否計入反饋），二十年尺度則高得多。選擇時間尺度本身是價值判斷，不是物理常數。

1. **How is global warming potential defined as an integral, and why does methane's value depend on the time horizon?** Methane is oxidised in the atmosphere on a timescale of about twelve years, whereas a carbon dioxide perturbation has a long tail, so the hundred-year potential is roughly twenty-eight to thirty-six in IPCC assessment magnitudes depending on feedbacks included, and the twenty-year value is far higher. Choosing the horizon is itself a value judgement, not a physical constant.

2. **地球能量平衡如何給出二百五十五開爾文的有效輻射溫度，溫室效應又如何把它推到二百八十八開爾文？** 入射太陽輻射除以四、扣去反照率後約為每平方米二百四十瓦，史蒂芬—波爾茲曼定律隨即給出輻射溫度；大氣對長波的不透明度使地表必須更暖才能把同樣能量送出太空，差值約三十三開爾文即天然溫室效應。

2. **How does Earth's energy balance yield an effective radiating temperature of 255 K, and how does the greenhouse effect raise the surface to 288 K?** Incoming solar radiation divided by four and reduced by albedo is about 240 watts per square metre, and the Stefan–Boltzmann law then gives the radiating temperature; atmospheric opacity to longwave radiation forces the surface to be warmer to export the same energy to space, and the roughly 33 K difference is the natural greenhouse effect.

3. **鋰離子電池為何主導電動車與短時儲能，它的物理上限在哪裏？** 鋰是最輕的金屬、電極電位高，電芯能量密度達每公斤二百至三百瓦時量級（示意範圍），加上製造學習曲線令成本在二零一零年代大幅下降。其上限來自電極材料的理論容量與安全性，固態電解質與新化學體系試圖突破的正是這兩點。

3. **Why do lithium-ion batteries dominate electric vehicles and short-duration storage, and where are their physical limits?** Lithium is the lightest metal with a high electrode potential, giving cell energy densities of order two hundred to three hundred watt-hours per kilogram as an illustrative range, and manufacturing learning curves cut costs steeply during the 2010s. The limits come from theoretical electrode capacity and safety, exactly what solid-state electrolytes and new chemistries try to overcome.

4. **抽水蓄能為何仍是全球最大的儲能形式，它的擴張受甚麼約束？** 水的位能密度雖低，但水庫體積可以巨大，全球抽水蓄能裝機約一百六十吉瓦量級、儲能量佔電網儲能絕大部分（國際可再生能源署統計量級）。約束在於合適地形、生態影響與建設周期，而非物理原理本身。

4. **Why is pumped hydro still the largest form of storage worldwide, and what constrains its expansion?** The potential-energy density of water is low, but reservoir volumes can be enormous; global pumped-hydro capacity is of order 160 gigawatts and holds the great majority of grid storage energy in IRENA statistics. The constraints are suitable terrain, ecological impact and construction time, not the underlying physics.

5. **貝茲極限十六分之二十七如何由動量理論導出，現代風力機為何只能達到三成半至四成半？** 空氣必須保留足夠動能離開風輪，否則後續空氣無法流入，優化誘導因子得到上限；葉尖損失、阻力、尾流與控制策略再把實際功率係數壓低。推導詳見詳解部分，這是少數能完整手算的能源上限。

5. **How is the Betz limit of 16/27 derived from momentum theory, and why do modern turbines reach only thirty-five to forty-five percent?** Air must retain enough kinetic energy to leave the rotor, otherwise following air cannot enter, and optimising the induction factor gives the ceiling; tip losses, drag, wakes and control strategy then reduce the practical power coefficient further. The full derivation appears in the solutions, and it is one of the few energy limits that can be computed completely by hand.

6. **乏燃料處置為何是跨世代問題，不同核素的時間尺度如何分工？** 碘-131 半衰期約八天，銫-137 約三十年，鈈-239 約二萬四千年（核數據表數值），熱量與放射性隨時間由不同核素主導。地質處置庫的多重屏障設計，正是針對這條由短到長的時間鏈逐段設防。

6. **Why is spent-fuel disposal an intergenerational problem, and how do different nuclides divide the timescales?** Iodine-131 has a half-life of about eight days, caesium-137 about thirty years and plutonium-239 about twenty-four thousand years in nuclear data tables, so heat and radioactivity are dominated by different nuclides at different times. The multi-barrier design of geological repositories defends segment by segment along this chain from short to long timescales.

7. **代表性濃度路徑與共享社會經濟路徑有甚麼分別，情景不是預測這句話意味甚麼？** 前者按二一零零年的輻射強迫命名，後者描述社會經濟敘事，兩者組合構成評估情景。情景是「若…則…」的條件陳述，用來比較政策選擇，而非對未來的概率預言；把高排放情景當作最可能未來是常見誤讀。

7. **What distinguishes representative concentration pathways from shared socioeconomic pathways, and what does it mean that scenarios are not predictions?** The former are named by radiative forcing in 2100, the latter describe socioeconomic narratives, and their combination forms assessment scenarios. A scenario is a conditional "if–then" statement for comparing policy choices, not a probabilistic prophecy; treating a high-emission scenario as the most likely future is a common misreading.

8. **氫為何更像能量載體而非能源來源，它的體積能量密度帶來甚麼後果？** 地球上幾乎沒有可開採的游離氫，必須用電解或重整把能量先存進去，往返效率因此天然低於直接用電。氫每公斤能量高、每升能量低，壓縮至七百巴或液化至約二十開爾文都要付出可觀能耗，這決定了它適合的場景是工業原料與長時儲能，而非普遍燃料。

8. **Why is hydrogen an energy carrier rather than an energy source, and what follows from its volumetric energy density?** There is almost no mineable free hydrogen on Earth, so energy must first be stored into it by electrolysis or reforming, making round-trip efficiency inherently lower than direct electrification. Hydrogen is energy-rich per kilogram but poor per litre, and compression to 700 bar or liquefaction near 20 K costs substantial energy, which confines its best roles to industrial feedstock and long-duration storage rather than universal fuel.

9. **屋頂光伏的年發電量如何估算，面積、朝向與遮陰各佔甚麼角色？** 年發電量等於裝機千瓦數乘以當地等效滿發小時，後者由緯度、氣候與傾角決定。面積決定可裝多少千瓦，朝向與傾角修正每千瓦產量，遮陰則可能以非線性方式拖低整串組件，三者不可混為一談。

9. **How is annual rooftop photovoltaic yield estimated, and what roles do area, orientation and shading play?** Annual yield equals installed kilowatts multiplied by local equivalent full-sun hours, which depend on latitude, climate and tilt. Area sets how many kilowatts fit, orientation and tilt correct the yield per kilowatt, and shading can drag down a whole string nonlinearly; the three must not be conflated.

10. **直接空氣捕集為何昂貴，它的最低能耗由甚麼決定？** 空氣中二氧化碳濃度僅約萬分之四，分離功的熱力學下限隨稀釋程度對數上升，實際工藝能耗再高出數倍。成本因此由能耗、吸附劑壽命與設備利用率共同決定，任何報價都必須註明年份與邊界條件，否則無法比較。

10. **Why is direct air capture expensive, and what sets its minimum energy demand?** Carbon dioxide is only about four parts in ten thousand of air, the thermodynamic minimum work of separation rises logarithmically with dilution, and real process energy use is several times higher still. Cost is therefore set jointly by energy demand, sorbent lifetime and plant utilisation, and any quoted price must state its year and boundary conditions or it cannot be compared.

```mermaid
sequenceDiagram
    participant Sun as Solar input
    participant Earth as Earth surface
    participant Atm as Atmosphere
    participant Space as Space
    Sun->>Earth: shortwave about 240 W per m2 absorbed
    Earth->>Atm: longwave emission
    Atm->>Earth: back radiation
    Atm->>Space: outgoing longwave
    Note over Earth,Space: balance sets surface temperature
```


## Deep Dive 1：能源來源與儲量 Deep Dive 1: Sources and Reserves

化石燃料是古代光合作用把太陽能以化學鍵形式封存、再經地質過程濃縮的結果，煤、石油、天然氣的能量密度約為每公斤二十四至五十四兆焦（燃料熱值表的量級，視品級而定）。鈾裂變則完全不同：每公斤鈾-235 完全裂變釋放約八乘十的十三次方焦耳，比化學燃料高約七個數量級。這條數量級鴻溝解釋了為何核燃料運輸量極小、而化石燃料供應鏈卻佔據全球航運的巨大份額。

Fossil fuels are ancient photosynthesis stored as chemical bonds and concentrated by geological processes, with energy densities of roughly twenty-four to fifty-four megajoules per kilogram for coal, oil and gas in fuel heating-value tables depending on grade. Uranium fission is entirely different: complete fission of one kilogram of uranium-235 releases about eight times ten to the thirteenth joules, some seven orders of magnitude above chemical fuels. This gulf explains why nuclear fuel shipments are tiny while fossil supply chains occupy a huge share of global shipping.

儲量與產量之比常被誤讀為「還能用多少年」，其實它只是已探明儲量除以當年產量的會計比率，價格與技術改變時儲量定義隨之改變。石油的該比率數十年來大致維持在數十年量級，並非因為地底在補充，而是勘探與開採技術不斷把資源轉化為儲量。真正的約束往往不是地質枯竭，而是碳預算先於儲量耗盡——可燃的碳遠多於大氣能承受的量。

The reserves-to-production ratio is often misread as "years remaining", but it is merely proved reserves divided by current production, and the definition of reserves shifts with price and technology. For oil this ratio has stayed in the decades range for decades, not because the Earth refills but because exploration and extraction technology keep converting resources into reserves. The binding constraint is usually not geological exhaustion but the carbon budget running out first — there is far more burnable carbon than the atmosphere can accept.

可再生資源的邏輯相反：太陽輻射到達地球的功率約十七萬太瓦量級，人類一次能源功率約二十太瓦量級，資源總量不是問題，問題在於功率密度低、時間分佈不均。風能是太陽輻射驅動的大氣動能，水力是水循環的位能，地熱是地球內部熱流與放射性衰變熱。理解每種資源的能量來源鏈，才能判斷它的上限、波動性與地理分佈。

Renewable resources invert the logic: solar radiation arrives at Earth at a power of order one hundred and seventy thousand terawatts while human primary energy use is of order twenty terawatts, so total resource is not the problem; low power density and uneven timing are. Wind is atmospheric kinetic energy driven by solar heating, hydropower is potential energy from the water cycle, and geothermal is Earth's internal heat flow plus radiogenic decay heat. Understanding each resource's energy chain is what lets one judge its ceiling, variability and geography.

$$ P_{\mathrm{wind}} = \tfrac{1}{2}\rho A v^3 C_p, \qquad P_{\mathrm{hydro}} = \eta \rho g Q H $$

## Deep Dive 2：氣候物理 Deep Dive 2: Climate Physics

溫室效應的微觀基礎是分子振動光譜：二氧化碳、水蒸氣、甲烷等三原子或多原子分子能吸收特定波段的紅外輻射，氧與氮等雙原子同核分子則幾乎透明。吸收使大氣在紅外波段變得不透明，向太空輻射的有效高度上升到更冷的氣層，於是地表必須增溫以恢復能量平衡。阿倫尼烏斯在一八九六年已估算二氧化碳加倍的增溫量級，現代輻射傳輸計算與衛星光譜觀測把這條鏈逐環驗證。

The microscopic basis of the greenhouse effect is molecular vibrational spectroscopy: carbon dioxide, water vapour, methane and other triatomic or polyatomic molecules absorb infrared radiation in specific bands, while homonuclear diatomic oxygen and nitrogen are nearly transparent. Absorption makes the atmosphere opaque in the infrared, raising the effective emission height to colder layers, so the surface must warm to restore energy balance. Arrhenius estimated the warming from doubled carbon dioxide as early as 1896, and modern radiative-transfer calculations with satellite spectra verify each link of this chain.

反饋把初始強迫放大或抑制：增溫使大氣能容納更多水蒸氣，而水蒸氣本身是強溫室氣體，形成正反饋；冰雪融化降低反照率，同樣放大增溫；雲既反射短波又吸收長波，淨效應取決於雲高與雲型，是敏感度不確定性的主要來源。普朗克反饋則是穩定的負反饋——溫度越高輻射越強——它保證系統不會失控至無窮，決定的是平衡點位置而非是否存在。

Feedbacks amplify or damp the initial forcing: warming lets air hold more water vapour, itself a strong greenhouse gas, forming a positive feedback; melting ice and snow lower albedo and likewise amplify warming; clouds both reflect shortwave and absorb longwave radiation, with the net effect depending on cloud height and type, making them the main source of sensitivity uncertainty. The Planck feedback is the stabilising negative feedback — hotter bodies radiate more — which guarantees the system does not run away to infinity and determines where the equilibrium sits rather than whether one exists.

觀測證據多線並行：地表溫度紀錄、衛星測量的對流層增溫與平流層冷卻、海洋熱含量上升、海平面上升與冰蓋質量損失，彼此獨立卻指向同一能量累積故事。海洋吸收了絕大部分多餘熱量，因此大氣溫度只是能量不平衡的冰山一角。評估氣候主張時，應檢查它能否同時解釋這幾條獨立證據鏈，而非只挑一條。

Observational evidence runs on parallel lines: surface temperature records, satellite-measured tropospheric warming with stratospheric cooling, rising ocean heat content, sea-level rise and ice-sheet mass loss are independent yet point to the same energy-accumulation story. The oceans absorb the great majority of excess heat, so atmospheric temperature is only the tip of the energy-imbalance iceberg. Assessing a climate claim means checking whether it can explain all these independent evidence chains at once, not just a chosen one.

$$ \sigma T_e^4 = \frac{(1-\alpha)S_0}{4}, \qquad \Delta T = \lambda\,\Delta F $$

## Deep Dive 3：可再生能源技術 Deep Dive 3: Renewable Technology

光伏電池把光子能量直接轉成電壓：能量高於帶隙的光子產生電子—電洞對，低於帶隙的光子穿透而過，高出帶隙的部分多以熱形式損失，肖克利與奎瑟在一九六一年由此導出單結效率上限約三成三。商用矽組件效率約兩成至兩成半（近年產業報告量級），鈣鈦礦—矽疊層實驗室效率已超過三成，逼近的是材料與界面工程的極限而非物理上限本身。

A photovoltaic cell converts photon energy directly into voltage: photons above the band gap create electron–hole pairs, photons below it pass through, and excess energy above the gap is mostly lost as heat, from which Shockley and Queisser derived a single-junction efficiency ceiling of about thirty-three percent in 1961. Commercial silicon modules run at roughly twenty to twenty-five percent in recent industry reports, and perovskite–silicon tandems have exceeded thirty percent in the laboratory, approaching limits of materials and interface engineering rather than the physical ceiling itself.

風力機的設計圍繞功率曲線展開：切入風速約每秒三米，額定風速約每秒十一至十四米，切出風速約每秒二十五米（典型機型示意值）。功率與風速立方成正比，意味著選址的平均風速差一成、年發電量可差約三成，因此風資源評估的誤差直接變成財務誤差。大型化提高掃風面積與塔高，把風輪送入更強更穩的風層，是成本下降的物理主線。

Wind turbine design revolves around the power curve: cut-in near three metres per second, rated wind near eleven to fourteen, and cut-out near twenty-five, as illustrative values for typical machines. Because power scales with the cube of wind speed, a ten percent difference in mean site wind speed changes annual yield by roughly thirty percent, so errors in wind-resource assessment become financial errors directly. Scaling up rotor area and tower height lifts the rotor into stronger, steadier wind, and this is the physical main line of cost reduction.

水力與地熱提供可再生能源中的「穩重派」：水庫水電可調度但受水文與生態約束，川流式水電波動較大；地熱發電容量因子高，但高溫資源地理集中，增強型地熱試圖以工程手段造出熱儲層。把四種技術放在同一張表比較時，必須同時列出容量因子、功率密度、可調度性與地理約束，單比平準化成本會誤導系統規劃。

Hydro and geothermal are the steady members of the renewable family: reservoir hydro is dispatchable but constrained by hydrology and ecology, run-of-river hydro fluctuates more, and geothermal generation has a high capacity factor but high-temperature resources are geographically concentrated, with enhanced geothermal systems trying to engineer reservoirs where nature did not. Comparing the four technologies in one table requires listing capacity factor, power density, dispatchability and geographic constraints together; comparing levelised cost alone misleads system planning.

```mermaid
pie title Illustrative capacity factor ranges
    "Solar PV midpoint" : 17
    "Onshore wind midpoint" : 35
    "Offshore wind midpoint" : 47
    "Hydro midpoint" : 45
    "Geothermal midpoint" : 80
```

## Deep Dive 4：儲能與電網 Deep Dive 4: Storage and the Grid

電網的本質是即時平衡的機器：傳統同步發電機的旋轉慣量在擾動初期自動釋放或吸收動能，給控制系統爭取秒級反應時間。風光逆變器本身不提供這種慣量，於是高比例可再生電網需要構網型逆變器、同步調相機或快速電池響應來替代。頻率、電壓、短路容量這些看不見的量，與發電量同等重要。

A grid is at heart an instant-balancing machine: the rotating inertia of conventional synchronous generators automatically releases or absorbs kinetic energy in the first moments of a disturbance, buying the control system seconds to respond. Wind and solar inverters provide no such inertia by themselves, so high-renewable grids need grid-forming inverters, synchronous condensers or fast battery response as substitutes. Invisible quantities — frequency, voltage, short-circuit capacity — matter as much as generated energy.

電池的物理由電化學決定：電壓來自電極電位差，容量來自可嵌入的鋰離子數量，衰減來自界面副反應與材料結構變化。鋰離子往返效率約八成半至九成半（示意範圍），適合日內移峰；液流電池把能量存在外部電解液中，功率與能量可獨立擴展，適合更長時長；氫儲能往返效率只有約三至四成（電解加燃料電池或發電的示意量級），卻能跨季儲存。選儲能先選時間尺度，再選化學體系。

Battery physics is electrochemistry: voltage comes from electrode potential difference, capacity from the number of lithium ions that can be intercalated, and degradation from interfacial side reactions and structural change in materials. Lithium-ion round-trip efficiency of roughly eighty-five to ninety-five percent as an illustrative range suits within-day peak shifting; flow batteries store energy in external electrolyte so power and energy scale independently, suiting longer durations; hydrogen storage returns only about thirty to forty percent round trip in illustrative electrolysis-plus-generation figures, yet can store across seasons. Choose the timescale first, then the chemistry.

需求側同樣是資源：電動車充電、熱泵、工業負荷與建築熱慣量都能在小時尺度上移峰，成本往往低於新增儲能。電氣化把交通與供暖的負荷搬進電力系統，既增加總用電量，也擴大可調度的柔性負荷池。系統規劃的藝術，在於把發電、儲能、輸電與需求柔性放在同一優化問題中，而非逐項競標。

The demand side is also a resource: electric-vehicle charging, heat pumps, industrial loads and building thermal inertia can all shift peaks on hourly timescales, often more cheaply than new storage. Electrification moves transport and heating loads into the power system, simultaneously raising total electricity demand and enlarging the pool of flexible load. The art of system planning is to place generation, storage, transmission and demand flexibility in a single optimisation problem rather than tendering them item by item.

```mermaid
gantt
    title Storage timescales
    dateFormat X
    axisFormat %s
    section Minutes
    Flywheel and supercapacitor : 0, 1
    section Hours
    Lithium ion battery : 1, 3
    Pumped hydro : 2, 4
    section Days to seasons
    Hydrogen and fuels : 4, 6
```

## Deep Dive 5：碳管理與淨零 Deep Dive 5: Carbon Management and Net Zero

碳預算把溫度目標翻譯成累積排放上限：政府間氣候變化專門委員會第六次評估報告估計，自二零二零年起把升溫控制在一點五度（五成機會）的剩餘預算約為五百吉噸二氧化碳量級，具體數字隨機率與非二氧化碳強迫假設而變。全球年排放約四十吉噸二氧化碳當量量級（全球碳計劃近年量級），兩者相除即得時間窗口的數量級。這種除法簡單，卻是理解緊迫性最誠實的方式。

The carbon budget translates a temperature target into a cumulative emission ceiling: the IPCC Sixth Assessment Report estimates the remaining budget from 2020 for limiting warming to 1.5 °C with fifty percent likelihood at of order five hundred gigatonnes of carbon dioxide, with the exact figure depending on likelihood and non-carbon-dioxide forcing assumptions. Global annual emissions are of order forty gigatonnes of carbon-dioxide equivalent in recent Global Carbon Project magnitudes, and dividing one by the other gives the timescale of the window. The division is simple, but it is the most honest way to grasp the urgency.

捕集技術按二氧化碳濃度分工：煙氣中濃度約一成，捕集相對容易；空氣中濃度約萬分之四，直接空氣捕集能耗與成本高出一個數量級以上。封存端則要回答注入速率、羽流遷移、井筒完整性與長期監測四個問題，鹹水層與枯竭油氣田是主要候選。把捕集量報成「裝機容量」而非實際注入量，是評估項目時要防範的話術。

Capture technologies divide by carbon dioxide concentration: flue gas is roughly ten percent carbon dioxide and comparatively easy to treat, while air is about four parts in ten thousand, making direct air capture more than an order of magnitude costlier in energy and money. On the storage side, injection rate, plume migration, well integrity and long-term monitoring must all be answered, with saline aquifers and depleted oil and gas fields as the main candidates. Reporting captured amounts as nameplate capacity rather than actually injected volume is a rhetorical trick to guard against when assessing projects.

淨零不是單一技術的勝利，而是組合的算術：效率減少需求，電氣化把終端搬到可脫碳的電力，風光水核提供低碳電量，氫與捕集處理難減排部門，移除抵消殘餘排放。每一環的物理上限與部署速度不同，短板決定整體進度。學習本課的最終產出，應是能對任何淨零主張逐環追問：量有多大、速度多快、代價由誰承擔、證據在哪裏。

Net zero is not the victory of a single technology but the arithmetic of a portfolio: efficiency cuts demand, electrification moves end uses onto decarbonisable electricity, wind, solar, hydro and nuclear supply low-carbon power, hydrogen and capture handle hard-to-abate sectors, and removal offsets residual emissions. Each link has different physical limits and deployment speeds, and the weakest link sets the overall pace. The final product of this course should be the ability to interrogate any net-zero claim link by link: how large, how fast, who pays, and where is the evidence.

$$ \mathrm{LCOE} = \frac{\sum_t (C_t + O_t)/(1+r)^t}{\sum_t E_t/(1+r)^t} $$


## 十道詳解 Ten Worked Solutions

### 詳解 1：地球有效輻射溫度 Solution 1: Effective Radiating Temperature

取太陽常數每平方米一千三百六十一瓦、行星反照率零點三零（示意標準值），全球平均吸收通量等於太陽常數乘以一減反照率再除以四，約每平方米二百三十八瓦。令史蒂芬—波爾茲曼輻射等於此通量，解得有效溫度約二百五十五開爾文。地表平均約二百八十八開爾文，差值約三十三開爾文，即天然溫室效應的量級；注意這是全球平均的能量平衡論證，不描述任何單一地點的天氣。

Taking the solar constant as 1361 watts per square metre and planetary albedo as 0.30 as standard illustrative values, globally averaged absorbed flux equals the solar constant times one minus albedo divided by four, about 238 watts per square metre. Setting Stefan–Boltzmann emission equal to this flux gives an effective temperature near 255 K. The surface averages about 288 K, and the roughly 33 K difference is the magnitude of the natural greenhouse effect; note this is a global-mean energy-balance argument, not a description of weather at any single place.

$$ T_e = \left[\frac{(1-\alpha)S_0}{4\sigma}\right]^{1/4} \approx 255\ \mathrm{K} $$

### 詳解 2：二氧化碳加倍的輻射強迫 Solution 2: Forcing from Doubled CO2

用對數公式，濃度加倍時強迫等於五點三五乘以二的自然對數，約每平方米三點七瓦。再取氣候敏感度參數約每瓦每平方米零點八開爾文（示意中值），平衡升溫約三開爾文，與評估報告的最佳估計一致。對數形式意味著每一倍增帶來相同強迫增量，也意味著減排的邊際氣候收益隨濃度上升而遞減——但損害函數的非線性可能反向作用，兩者不可混淆。

With the logarithmic formula, doubling concentration gives forcing equal to 5.35 times the natural logarithm of two, about 3.7 watts per square metre. Taking a climate sensitivity parameter of about 0.8 K per watt per square metre as an illustrative central value, equilibrium warming is about 3 K, consistent with assessment best estimates. The logarithmic form means each doubling adds the same forcing increment and the marginal climate benefit of cuts falls as concentration rises — though nonlinear damage functions may act the other way, and the two must not be confused.

$$ \Delta F_{2\times} = 5.35\ln 2 \approx 3.7\ \mathrm{W\,m^{-2}}, \qquad \Delta T \approx 0.8 \times 3.7 \approx 3.0\ \mathrm{K} $$

### 詳解 3：卡諾上限與真實電廠 Solution 3: Carnot Limit and a Real Plant

設蒸汽高溫端八百五十開爾文、冷凝端三百開爾文，卡諾效率等於一減三百除以八百五十，約六成五。真實燃煤電廠效率約三成半至四成五（視機組與年份的示意範圍），差距來自傳熱溫差、汽輪機不可逆性、廠用電與排煙損失。提高蒸汽參數是逼近上限的主線，但材料蠕變與腐蝕決定能走多遠；聯合循環燃氣電廠因燃氣輪機入口溫度更高，效率可達六成量級。

With a hot end at 850 K and condenser at 300 K, Carnot efficiency equals one minus 300 over 850, about sixty-five percent. Real coal plants achieve roughly thirty-five to forty-five percent as an illustrative range depending on unit and year, the gap coming from heat-transfer temperature differences, turbine irreversibility, auxiliary loads and stack losses. Raising steam parameters is the main route toward the ceiling, but material creep and corrosion decide how far it goes; combined-cycle gas plants, with higher turbine inlet temperatures, reach efficiencies of order sixty percent.

### 詳解 4：貝茲極限推導 Solution 4: Deriving the Betz Limit

設上游風速為 v、風輪處風速為 v 乘以一減 a、遠下游為 v 乘以一減二 a，其中 a 為誘導因子。質量流量乘以單位質量動能損失給出功率正比於 a 乘以一減 a 的平方，對 a 求導令其為零得 a 等於三分之一，代回得功率係數上限十六分之二十七，約五成九三。物理直覺是：把風完全停住雖提取全部動能，卻堵死了後續空氣的通道。

Let upstream wind speed be v, speed at the rotor v times one minus a, and far downstream v times one minus two a, where a is the induction factor. Mass flow times kinetic-energy loss per unit mass gives power proportional to a times the square of one minus a; differentiating and setting to zero gives a equal to one third, and substituting back yields the power-coefficient ceiling of 16/27, about 59.3 percent. The physical intuition is that stopping the wind completely would extract all kinetic energy but block the passage for following air.

$$ C_p = 4a(1-a)^2, \qquad \frac{dC_p}{da}=0 \Rightarrow a=\tfrac{1}{3}, \qquad C_{p,\max}=\frac{16}{27}\approx 0.593 $$

### 詳解 5：風力機年發電量估算 Solution 5: Annual Wind Yield

一台三兆瓦陸上風力機、容量因子三成（示意值），年發電量等於三兆瓦乘以八千七百六十小時再乘以零點三，約七千九百兆瓦時。若平均風速由每秒七米升至每秒八米，功率立方律給出約五成的增幅上限，但額定功率封頂會削去一部分。這個例子顯示容量因子是把天氣、機型與選址壓縮成一個數字的便捷標籤，引用時必須交代地點與年份。

A three-megawatt onshore turbine at a thirty percent capacity factor as an illustrative value generates three megawatts times 8760 hours times 0.3 per year, about 7900 megawatt-hours. If mean wind speed rises from seven to eight metres per second, the cubic law implies an upper-bound gain near fifty percent, though the rated-power cap trims part of it. The example shows capacity factor is a convenient label compressing weather, machine and site into one number, and quoting it requires stating place and year.

### 詳解 6：屋頂光伏面積與產量 Solution 6: Rooftop Solar Area and Yield

組件效率兩成、標準輻照每平方米一千瓦，則每平方米峰值功率約二百瓦，五千瓦系統需約二十五平方米組件面積，連同間距與通道，屋頂需求約三十至四十平方米（示意估算）。若當地等效滿發小時每年一千二百小時，年發電量約六千度。原文以每日五小時日照估算九千餘度，對應的是日照資源較佳地區；把假設寫明，結論才可移植。

At twenty percent module efficiency and standard irradiance of one kilowatt per square metre, peak power is about two hundred watts per square metre, so a five-kilowatt system needs about twenty-five square metres of modules and, with spacing and access, roughly thirty to forty square metres of roof as an illustrative estimate. At twelve hundred equivalent full-sun hours per year, annual yield is about six thousand kilowatt-hours. The source file's estimate above nine thousand assumed five sun-hours daily, corresponding to a sunnier region; stating assumptions is what makes a conclusion portable.

### 詳解 7：熱泵的性能係數 Solution 7: Heat-Pump Performance

熱泵把熱從室外搬進室內，性能係數等於供熱量除以輸入功，理想上限由卡諾循環反向給出：室內三百開爾文、室外二百七十開爾文時上限為三百除以三十，等於十。實際空氣源熱泵季節性能係數約三至四（示意範圍），仍意味著一單位電帶來三至四單位熱，遠勝電阻加熱的一比一。溫差越大性能越差，這是寒冷地區設計的關鍵約束。

A heat pump moves heat from outdoors to indoors, its coefficient of performance is heat delivered divided by work input, and the ideal ceiling comes from the reversed Carnot cycle: with indoors at 300 K and outdoors at 270 K the ceiling is 300 divided by 30, equal to ten. Real air-source heat pumps achieve seasonal coefficients of roughly three to four as an illustrative range, still meaning one unit of electricity delivers three to four units of heat, far beating resistive heating's one-to-one. Larger temperature lift means worse performance, the key design constraint in cold regions.

$$ \mathrm{COP}_{\max} = \frac{T_H}{T_H - T_C} = \frac{300}{300-270} = 10 $$

### 詳解 8：電動車與燃油車的能量鏈 Solution 8: Electric versus Combustion Drivetrains

從油井到車輪，燃油車要經過開採、煉製、運輸與內燃機約兩成半至三成的效率（示意量級），最終約一成半的原始能量變成車輪功。電動車鏈條中，發電、輸配電、充電與電動機各環節效率相乘，即使電力來自燃氣聯合循環，整體也通常高於燃油車；若電力來自風光，排放優勢更懸殊。比較時必須統一邊界，否則就是拿油箱對電廠的不公平對比。

Well-to-wheel, a combustion car passes through extraction, refining, transport and an engine of roughly twenty-five to thirty percent efficiency as an illustrative magnitude, ending with about fifteen percent of primary energy as work at the wheels. In the electric chain, generation, transmission, charging and motor efficiencies multiply, and even with combined-cycle gas electricity the total usually beats the combustion car; with wind and solar electricity the emissions advantage widens further. Comparisons must use a common boundary, otherwise they unfairly pit a fuel tank against a power station.

### 詳解 9：氫的電解能耗 Solution 9: Electrolysis Energy for Hydrogen

水的分解焓決定下限：每公斤氫的低位熱值約三十三點三度電，實際電解槽耗電約五十度電每公斤（示意量級，視技術與負荷而定），效率約六成半。再經壓縮、運輸與燃料電池發電，往返只剩約三成。因此氫的合理定位是「難以直接電氣化之處的載體」——煉鋼還原劑、化工原料、長時儲能——而非與電池正面競爭的普遍燃料；原文若干儲存能耗數字單位含糊，本文不予沿用。

The enthalpy of water splitting sets the floor: one kilogram of hydrogen has a lower heating value of about 33.3 kilowatt-hours, while real electrolysers consume about fifty kilowatt-hours per kilogram as an illustrative magnitude depending on technology and load, an efficiency near sixty-five percent. After compression, transport and fuel-cell generation, only about thirty percent survives the round trip. Hydrogen's sensible role is therefore carrier where direct electrification is hard — steel reductant, chemical feedstock, long-duration storage — not universal fuel competing head-on with batteries; several storage-energy figures in the source file had unclear units and are not repeated here.

### 詳解 10：碳預算的時間窗口 Solution 10: The Carbon-Budget Window

取剩餘預算五百吉噸、年排放四十吉噸（兩者皆為評估與統計的量級值，年份與機率條件見深探五），直線耗盡時間約十二年半。但排放路徑不會在耗盡日垂直歸零，現實含義是：達峰與下降的斜率必須使累積排放曲線下面積不超過預算，拖延一年就要求其後下降更陡。預算算術把「最終要減多少」轉化為「現在就要以多快速度減」，這是它作為政策工具的價值。

Taking a remaining budget of five hundred gigatonnes and annual emissions of forty gigatonnes, both order-of-magnitude assessment and statistics values whose year and likelihood conditions are given in Deep Dive 5, straight-line exhaustion takes about twelve and a half years. Real emission paths will not drop vertically to zero on that date; the practical meaning is that the peak and decline slope must keep the area under the cumulative curve within budget, and each year of delay demands a steeper later decline. Budget arithmetic converts "how much must eventually be cut" into "how fast must cuts start now", which is its value as a policy tool.

$$ t \approx \frac{B}{\dot{E}} = \frac{500\ \mathrm{GtCO_2}}{40\ \mathrm{GtCO_2\,yr^{-1}}} \approx 12.5\ \mathrm{yr} $$

```mermaid
flowchart TD
    A[Efficiency first 效率優先] --> B[Electrify end uses 電氣化]
    B --> C[Clean electricity 清潔電力]
    C --> D[Wind and solar 風光]
    C --> E[Hydro nuclear geothermal 水核地熱]
    B --> F[Hydrogen for hard sectors 氫處理難減排]
    F --> G[Capture and removal 捕集與移除]
    D --> H[Net zero 淨零]
    E --> H
    G --> H
```

## 總結與自學建議 Summary and Study Guidance

本課的五個心智模型最終匯成一條檢查清單：先問能量品質與熱力學上限，再算數量級，再看系統的時間尺度匹配，再核對氣候物理的證據鏈，最後追問制度與分配。任何能源主張若在其中一環含糊其辭，就值得追問到底。把這套檢查用在新聞、招股書與政策文件上，是這門課能帶走的最耐用技能。

The five mental models converge into one checklist: ask first about energy quality and thermodynamic ceilings, then compute orders of magnitude, then check timescale matching in the system, then verify the climate-physics evidence chain, and finally interrogate institutions and distribution. Any energy claim that is vague at one of these links deserves to be pressed. Applying this check to news, prospectuses and policy documents is the most durable skill this course can give.

自學時建議三線並行：用斯米爾的能源史建立長時段直覺，用政府間氣候變化專門委員會與國際能源署的最新報告校準數字與年份，用手算練習——貝茲極限、輻射平衡、碳預算、屋頂光伏——把公式變成肌肉記憶。每讀到一個新數字，就在筆記旁寫下年份、來源與邊界條件；這個習慣本身，就是科學素養與宣傳話術的分界線。

For self-study, run three lines in parallel: build long-timescale intuition from Smil's energy history, calibrate numbers and years against the latest IPCC and IEA reports, and turn formulas into muscle memory with hand calculations — the Betz limit, radiative balance, the carbon budget, rooftop solar. Beside every new number in your notes, write its year, source and boundary conditions; that habit itself is the dividing line between scientific literacy and promotional rhetoric.

## References

- Arrhenius (1896). On the influence of carbonic acid in the air upon the temperature of the ground. Philosophical Magazine.
- Betz (1920). Das Maximum der theoretisch möglichen Ausnutzung des Windes durch Windmotoren. Zeitschrift für das gesamte Turbinenwesen.
- Carnot (1824). Réflexions sur la puissance motrice du feu. Bachelier.
- Hardin (1968). The tragedy of the commons. Science.
- Ostrom (1990). Governing the Commons. Cambridge University Press.
- Shockley and Queisser (1961). Detailed balance limit of efficiency of p-n junction solar cells. Journal of Applied Physics.
- Smil (2017). Energy and Civilization: A History. MIT Press.
- IPCC (2023). Climate Change 2023: Synthesis Report. Intergovernmental Panel on Climate Change.
- IEA (2024). World Energy Outlook 2024. International Energy Agency.
