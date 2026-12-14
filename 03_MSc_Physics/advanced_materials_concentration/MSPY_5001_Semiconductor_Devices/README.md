# MSPY 5001 — Semiconductor Devices 半導體器件

> HKUST MSPY 5001 | MSc Physics, Advanced Materials | Electronic and Optoelectronic Devices

半導體器件物理嘅核心，係用能帶、費米能級同靜電勢去解釋載子點樣被產生、注入、漂移、擴散同複合，再將呢啲微觀過程連接到二極管、電晶體同光電器件嘅端子電流—電壓特性。本章由矽嘅摻雜同載子輸運出發，經 p–n 結、BJT 同 MOSFET，去到異質結構、LED、激光二極管、光探測器、太陽能電池同製程可靠性；每個模型都要講清楚適用條件，因為理想方程一旦離開低注入、長溝道或熱平衡等假設，結論就會系統性偏離。

The core of semiconductor device physics is to use energy bands, the Fermi level and electrostatic potential to explain how carriers are generated, injected, drift, diffuse and recombine, and then to connect those microscopic processes to the terminal current–voltage characteristics of diodes, transistors and optoelectronic devices. This chapter moves from doping and carrier transport in silicon through the p–n junction, the BJT and the MOSFET to heterostructures, LEDs, laser diodes, photodetectors, solar cells and process reliability. Every model must state its conditions of validity, because once an ideal equation leaves assumptions such as low injection, a long channel or thermal equilibrium, its conclusions deviate systematically.

學習器件唔可以只背公式，必須同時追蹤三本帳：電荷帳決定泊松方程同耗盡寬度，能量帳決定能帶彎曲同勢壘高度，粒子帳決定連續性方程同複合率。當三本帳一致，內建電勢、閾值電壓、亞閾值擺幅同光電流增益先至唔係孤立數字，而係同一套自洽物理喺唔同邊界條件下嘅結果；當三本帳不一致，通常即係漏咗界面電荷、串聯電阻、陷阱輔助複合或者自熱效應。

Studying devices cannot mean memorising formulae alone; three ledgers must be tracked at once. The charge ledger fixes Poisson's equation and the depletion width, the energy ledger fixes band bending and barrier heights, and the particle ledger fixes the continuity equation and recombination rates. When the three agree, built-in potential, threshold voltage, subthreshold swing and photocurrent gain are not isolated numbers but results of one self-consistent physics under different boundary conditions. When they disagree, interface charge, series resistance, trap-assisted recombination or self-heating has usually been omitted.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 定義要點 Definition |
|---|---|---|
| 能帶隙 | Bandgap $E_g$ | 導帶底與價帶頂能量差，決定本徵載子與吸收邊 |
| 本徵載子濃度 | Intrinsic carrier concentration $n_i$ | 熱平衡下 $n=p=n_i$，隨溫度近似指數上升 |
| 費米能級 | Fermi level $E_F$ | 熱平衡化學勢，決定佔據與摻雜型別 |
| 準費米能級 | Quasi-Fermi level | 非平衡時電子與空穴各自嘅化學勢 |
| 施主／受主 | Donor / acceptor | 提供電子／空穴嘅替位雜質能級 |
| 摻雜 | Doping $N_D,N_A$ | 以雜質控制多數載子濃度與電阻率 |
| 遷移率 | Mobility $\mu$ | 低電場下漂移速度與電場之比 |
| 擴散係數 | Diffusion coefficient $D$ | 濃度梯度驅動通量，愛因斯坦關係連繫 $\mu$ |
| 漂移電流 | Drift current | 電場驅動，$J=q n\mu E$ 形式 |
| 擴散電流 | Diffusion current | 濃度梯度驅動，$J=qD\,dn/dx$ 形式 |
| 耗盡區 | Depletion region | 可動載子被掃走、留下離子化雜質電荷 |
| 內建電勢 | Built-in potential $V_{bi}$ | 熱平衡 p–n 結兩側費米能級對齊所需電勢差 |
| 少數載子注入 | Minority-carrier injection | 正偏降低勢壘，多數載子跨結成為少數載子 |
| 飽和電流 | Saturation current $I_S$ | 理想二極管反向擴散電流尺度 |
| 理想因子 | Ideality factor $n_{id}$ | 區分擴散電流與耗盡區複合電流 |
| 雪崩擊穿 | Avalanche breakdown | 碰撞離化倍增形成正反饋 |
| 齊納擊穿 | Zener breakdown | 高摻雜窄耗盡區中帶間隧穿 |
| 閾值電壓 | Threshold voltage $V_T$ | 強反型開始、溝道電荷快速增加嘅柵壓尺度 |
| 亞閾值擺幅 | Subthreshold swing | 電流升一數量級所需柵壓，室溫下限約 60 mV/dec |
| 跨導 | Transconductance $g_m$ | $\partial I_D/\partial V_{GS}$，放大能力尺度 |
| 短溝道效應 | Short-channel effects | 漏極電場侵入溝道，削弱柵極控制 |
| 漏致勢壘降低 | DIBL | 漏壓升高令閾值下降與關態漏電上升 |
| 異質結 | Heterojunction | 兩種半導體界面，能帶偏移形成勢阱或勢壘 |
| 量子阱 | Quantum well | 奈米尺度 confinement 令能級離散化 |
| 二維電子氣 | Two-dimensional electron gas | 界面三角阱中高遷移率電子層 |
| 內部量子效率 | Internal quantum efficiency | 輻射複合佔總複合比例 |
| 效率下降 | Efficiency droop | 高電流密度下 LED 效率下降 |
| 受激發射 | Stimulated emission | 光子誘發同相位同方向輻射，激光基礎 |
| 響應度 | Responsivity | 光探測器每瓦入射光產生電流 |
| 填充因子 | Fill factor | 太陽能電池最大功率相對 $V_{oc}I_{sc}$ 比例 |
| 等效氧化層厚度 | Equivalent oxide thickness | 高介電常數柵介質換算成 SiO$_2$ 厚度 |
| 熱載子退化 | Hot-carrier degradation | 高能載子注入氧化層或產生界面態 |
| 電遷移 | Electromigration | 電流推動金屬原子遷移形成空洞或小丘 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：能帶對齊決定勢壘 Mental Model 1: Band Alignment Sets Barriers

第一個心智模型係能帶對齊：兩種材料或兩個摻雜區接觸後，熱平衡要求費米能級拉平，差額就變成能帶彎曲、耗盡電荷同內建電場。Sze 與 Ng (2007) 將呢個觀點貫穿肖特基接觸、p–n 結同 MOS 結構；電子親和勢 $\chi$、功函數 $\phi_M$ 同帶隙 $E_g$ 唔係材料標籤，而係預測勢壘高度、載子注入方向同光吸收邊嘅邊界條件。理解器件先畫平衡能帶圖，再加偏壓睇準費米能級點樣分裂，往往比直接套電流公式更可靠。

The first mental model is band alignment: after two materials or two doped regions make contact, thermal equilibrium requires a common Fermi level, and the difference becomes band bending, depletion charge and a built-in field. Sze and Ng (2007) carry this viewpoint through Schottky contacts, p–n junctions and MOS structures; electron affinity $\chi$, work function $\phi_M$ and bandgap $E_g$ are not material labels but boundary conditions predicting barrier height, injection direction and the optical absorption edge. Drawing the equilibrium band diagram first and then splitting the quasi-Fermi levels under bias is usually more reliable than inserting numbers into a current formula immediately.

### 心智模型二：柵極電場控制電荷 Mental Model 2: Gate Fields Control Charge

第二個心智模型係場效應控制：MOSFET 嘅柵極本身理想上唔取直流電流，而係以電容方式感應溝道電荷，近似 $Q_{inv}\approx -C_{ox}(V_{GS}-V_T)$（符號視定義），再由源漏電場令電荷流動。Kahng 與 Atalla (1960) 嘅 MOS 器件同後來嘅比例縮小理論說明，器件縮小嘅本質係令柵極電容相對漏極與襯底寄生耦合愈來愈佔優勢；一旦溝道太短，漏極開始分享控制權，閾值就隨漏壓漂移，關態漏電亦急升。

The second mental model is field-effect control: an ideal MOSFET gate draws no direct current but capacitively induces channel charge, approximately $Q_{inv}\approx -C_{ox}(V_{GS}-V_T)$ depending on sign convention, which the source–drain field then moves. The MOS device of Kahng and Atalla (1960) and later scaling theory show that shrinking a device means making gate capacitance dominate over parasitic drain and substrate coupling. Once the channel is too short, the drain shares control, threshold drifts with drain bias, and off-state leakage rises sharply.

### 心智模型三：注入與複合決定二極管電流 Mental Model 3: Injection and Recombination Set Diode Current

第三個心智模型係少數載子注入：正偏 p–n 結降低勢壘，多數載子跨過結後成為對面嘅少數載子，靠擴散行走一個擴散長度再複合，Shockley (1949) 嘅理想二極管方程正係呢個圖像嘅定量版本。指數因子來自玻爾茲曼統計下勢壘降低 $qV$ 後可跨越載子比例，飽和電流則由少數載子平衡濃度、擴散係數同壽命決定；所以二極管電流唔係「電場拉住載子衝過耗盡區」，而係邊界濃度被偏壓抬高後嘅擴散結果。

The third mental model is minority-carrier injection: forward bias lowers the p–n barrier, majority carriers cross and become minority carriers on the other side, then diffuse about a diffusion length before recombining, and the ideal diode equation of Shockley (1949) is the quantitative form of this picture. The exponential comes from the Boltzmann fraction able to surmount a barrier lowered by $qV$, while saturation current is set by equilibrium minority concentration, diffusivity and lifetime. Diode current is therefore not mainly a field dragging carriers across the depletion region, but diffusion following a bias-raised boundary concentration.

### 心智模型四：量子限制重新設計能帶 Mental Model 4: Confinement Redesigns Bands

第四個心智模型係量子限制同能帶工程：當層厚接近電子德布羅意波長，能級由連續帶邊變成離散子帶，有效帶隙增大，態密度亦由三維嘅平方根形狀變成二維階梯形狀。Dingle 等人 (1974) 喺量子阱中觀察到呢啲離散光學躍遷，之後異質結激光器、HEMT 同量子阱紅外探測器都利用組分同厚度去設計勢阱深度、載子波函數重疊同發射波長；材料參數由「大自然畀咩」變成「工程師可以調咩」。

The fourth mental model is quantum confinement and band engineering: when a layer approaches the electron de Broglie wavelength, levels change from a continuous band edge to discrete subbands, the effective gap widens, and the density of states changes from a three-dimensional square-root form to a two-dimensional staircase. Dingle and co-workers (1974) observed these discrete optical transitions in quantum wells, and heterostructure lasers, HEMTs and quantum-well infrared detectors later used composition and thickness to design well depth, wavefunction overlap and emission wavelength. Material parameters changed from what nature gives to what engineers can tune.

### 心智模型五：縮放係靜電、功耗與製造嘅共同約束 Mental Model 5: Scaling Couples Electrostatics, Power and Manufacturing

第五個心智模型係縮放約束：Dennard 等人 (1974) 嘅定電場縮放假設尺寸同電壓同步縮小，令電場不變、延遲下降而功耗密度大致守恆；但閾值唔可以跟住無限降，因為亞閾值電流受 $k_BT/q$ 控制，柵氧化層亦唔可以薄到直接隧穿主導。Moore (1965) 描述嘅電晶體密度趨勢因此唔係物理定律，而係架構、材料、光刻同經濟共同維持嘅工程軌跡，FinFET 同全環柵正係為咗喺電壓縮放停滯後繼續守住靜電控制。

The fifth mental model is the scaling constraint: the constant-field scaling of Dennard and co-workers (1974) shrank dimensions and voltage together, keeping fields fixed, reducing delay and roughly preserving power density. Threshold cannot fall indefinitely, however, because subthreshold current is governed by $k_BT/q$, and gate oxide cannot thin until direct tunnelling dominates. The transistor-density trend described by Moore (1965) is therefore not a physical law but an engineering trajectory maintained jointly by architecture, materials, lithography and economics, with FinFET and gate-all-around devices preserving electrostatic control after voltage scaling stalled.

```mermaid
flowchart TD
    A[Materials and doping] --> B[Band alignment]
    B --> C[Depletion and barriers]
    C --> D[Injection or gate control]
    D --> E[Drift diffusion recombination]
    E --> F[Terminal I-V and optics]
    F --> G[Reliability and scaling limits]
    G --> A
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：FinFET 對全環柵納米片 Fundamental Disagreement 1: FinFET versus Gate-All-Around Nanosheets

支持延續 FinFET 嘅最強論證係製造成熟度：三面柵極已經大幅改善短溝道效應，鰭片高度同間距有成熟工藝窗口，寄生電容、接觸電阻同良率都已被量產數據校準。對好多產品而言，真正瓶頸未必係溝道靜電，而係互連延遲、供電網絡同散熱；貿然換架構會引入納米片釋放、內間隔層同源漏外延嘅新缺陷模式，性能收益可能被製程變異食掉。

The strongest argument for extending the FinFET is manufacturing maturity: three-sided gate control already suppresses short-channel effects greatly, fin height and pitch have mature process windows, and parasitic capacitance, contact resistance and yield are calibrated by production data. For many products the real bottleneck may be interconnect delay, power delivery and heat removal rather than channel electrostatics. Changing architecture introduces new defect modes in nanosheet release, inner spacers and source–drain epitaxy, and process variation could consume the performance gain.

支持全環柵納米片嘅最強論證係靜電完整性同寬度可調性：柵極包圍溝道四面，漏極電場更難侵入勢壘，片寬可以按驅動電流與漏電需求分檔，同一工藝可服務高效能同低功耗器件。當溝道長度繼續縮短，FinFET 鰭片底部弱控制區同鰭寬量子限制會愈來愈明顯，全環柵唔係為咗追逐節點名稱，而係為咗喺更低電壓下仍維持可接受嘅亞閾值擺幅同 DIBL。

The strongest argument for gate-all-around nanosheets is electrostatic completeness plus width tunability: the gate surrounds the channel, the drain field finds it harder to invade the barrier, and sheet width can be chosen by drive-current and leakage requirements so one process serves both high-performance and low-power devices. As channel length shrinks further, the weakly controlled fin bottom and width quantisation in a FinFET become more important. Gate-all-around is therefore not about chasing a node name, but about retaining acceptable subthreshold swing and DIBL at lower voltage.

### 根本分歧二：矽溝道對 III–V 溝道 Fundamental Disagreement 2: Silicon versus III–V Channels

支持矽溝道嘅最強論證係系統整合：矽有穩定氧化物、高品質界面、成熟摻雜與接觸工藝，而且同 CMOS 邏輯、記憶體同先進封裝完全相容。電子遷移率約 $1400\ \mathrm{cm^2/V\cdot s}$ 雖然唔係最高，但喺短溝道入面速度飽和、注入速度、串聯電阻同自熱往往比低場遷移率更重要；一個遷移率十倍嘅溝道，如果接觸電阻同界面陷阱失控，端子電流未必贏。

The strongest argument for a silicon channel is system integration: silicon has a stable oxide, high-quality interfaces, mature doping and contact processes, and full compatibility with CMOS logic, memory and advanced packaging. Its electron mobility of about $1400\ \mathrm{cm^2/V\cdot s}$ is not the highest, but in a short channel, velocity saturation, injection velocity, series resistance and self-heating often matter more than low-field mobility. A channel with ten times the mobility need not win at the terminals if contact resistance and interface traps are uncontrolled.

支持 InGaAs 等 III–V 溝道嘅最強論證係輸運餘量：高電子遷移率同低有效質量有利低電壓下嘅注入與跨導，異質整合亦可以將光源、探測器同高速電晶體放喺同一平台。代價係窄帶隙帶嚟嘅帶間隧穿漏電、氧化層界面態、熱預算同晶格失配缺陷；所以爭議唔係邊種材料「物理上更好」，而係邊種材料喺目標電壓、漏電規格同製造成本下淨收益最大。

The strongest argument for III–V channels such as InGaAs is transport headroom: high electron mobility and low effective mass favour injection and transconductance at low voltage, while heterogeneous integration can place sources, detectors and high-speed transistors on one platform. The costs are band-to-band tunnelling leakage from a narrow gap, oxide interface states, thermal budget and lattice-mismatch defects. The dispute is therefore not which material is physically better in isolation, but which gives the largest net benefit at the target voltage, leakage specification and manufacturing cost.

### 根本分歧三：LED 對激光二極管照明 Fundamental Disagreement 3: LED versus Laser-Diode Lighting

支持 LED 嘅最強論證係光學簡單同安全餘量：自發輻射光譜較寬、相干性低，擴散器容易做均勻照明，驅動電流同熱設計亦成熟。GaN LED 嘅主要弱點係高電流密度下效率 droop 同藍光加螢光粉方案嘅光譜限制，但喺一般照明亮度下，系統效率、成本同壽命通常已經足夠，唔需要承擔激光嘅眼安全、散斑同精密光學對準成本。

The strongest argument for the LED is optical simplicity and safety margin: spontaneous emission has a broader spectrum and low coherence, diffusers easily produce uniform illumination, and current drive and thermal design are mature. The main weaknesses of GaN LEDs are efficiency droop at high current density and spectral limits of blue-plus-phosphor schemes, but at ordinary lighting brightness, system efficiency, cost and lifetime are usually sufficient without laser eye-safety, speckle and precision-alignment costs.

支持激光二極管嘅最強論證係亮度同高注入效率潛力：受激輻射令光集中喺細小發光面同窄光譜，適合投影、車燈遠光、光纖照明同需要高光通量密度嘅場景，而且越過閾值後斜率效率可以避開 LED 嘅部分 droop 機制。反方指出散斑、螢光粉熱淬滅、封裝安全聯鎖同成本會侵蝕優勢；因此兩者更可能按光學擴展量分工，而唔係一方全面取代另一方。

The strongest argument for the laser diode is brightness and potential high-injection efficiency: stimulated emission concentrates light in a small emitting area and narrow spectrum, suiting projection, automotive high beams, fibre lighting and scenes needing high luminous flux density, while slope efficiency above threshold can avoid part of the LED droop mechanism. Critics reply that speckle, phosphor thermal quenching, package safety interlocks and cost erode the advantage. The two are therefore more likely to divide applications by optical etendue than for one to replace the other everywhere.

## 十個深度問題 Ten Deep Questions

1. 給定 $N_A$、$N_D$ 同 $n_i$，點樣由費米能級對齊推導內建電勢，並判斷耗盡區主要伸入邊一側？
   Given $N_A$, $N_D$ and $n_i$, how is built-in potential derived from Fermi-level alignment, and how does one decide which side hosts most of the depletion region?
2. 為何室溫 MOSFET 亞閾值擺幅有約 $60\ \mathrm{mV/dec}$ 下限，呢個下限同玻爾茲曼尾巴有咩關係？
   Why does a room-temperature MOSFET have a subthreshold-swing limit near $60\ \mathrm{mV/dec}$, and how is that limit tied to the Boltzmann tail?
3. 異質結能帶偏移用電子親和勢差估算時，界面偶極同應變會點樣令 Anderson 規則失效？
   When heterojunction band offsets are estimated from electron-affinity differences, how do interface dipoles and strain make Anderson's rule fail?
4. 雪崩擊穿同齊納擊穿點樣由摻雜、耗盡寬度同溫度係數區分？
   How are avalanche and Zener breakdown distinguished by doping, depletion width and temperature coefficient?
5. 高介電常數柵介質點樣喺保持電容嘅同時降低直接隧穿，代價又係咩？
   How does a high-permittivity gate dielectric reduce direct tunnelling while preserving capacitance, and what is the cost?
6. BJT 電流增益 $\beta$ 點解同時受發射效率、基區傳輸因子同基區寬度調制限制？
   Why is BJT current gain $\beta$ limited jointly by emitter efficiency, base transport factor and base-width modulation?
7. LED 效率 droop 嘅 Auger 複合、載子泄漏同極化場解釋，各自有咩可證偽預測？
   What falsifiable predictions distinguish Auger recombination, carrier leakage and polarisation-field explanations of LED efficiency droop?
8. 激光閾值點解要求粒子數反轉同光學反饋同時成立，透明載子濃度扮演咩角色？
   Why does laser threshold require both population inversion and optical feedback, and what role does transparency carrier density play?
9. 定電場縮放失效後，點解功耗密度上升而唔係單純延遲變差？
   After constant-field scaling failed, why did power density rise rather than delay alone worsening?
10. FinFET 同全環柵點樣定量改善 DIBL，改善又喺邊啲寄生參數上付出代價？
    How do FinFET and gate-all-around structures quantitatively improve DIBL, and which parasitic parameters pay for that improvement?

```mermaid
sequenceDiagram
    participant G as Gate
    participant C as Channel
    participant D as Drain
    G->>C: Raise surface potential
    C->>C: Inversion charge forms
    D->>C: Drain field lowers barrier
    C-->>G: Threshold appears shifted
    Note over C,D: Short channel means shared control
```


## Deep Dive 1：摻雜、載子輸運與複合 Doping, Transport and Recombination

矽室溫帶隙約 $1.12\ \mathrm{eV}$，本徵載子濃度約 $1.0\times10^{10}\ \mathrm{cm^{-3}}$；鍺、GaAs、InP 嘅帶隙分別約 $0.66$、$1.42$、$1.35\ \mathrm{eV}$，本徵濃度同電子遷移率差異巨大，反映帶隙、有效質量同散射機制共同作用。摻雜 $N_D=10^{16}\ \mathrm{cm^{-3}}$ 嘅 n 型矽，若遷移率約 $1200\ \mathrm{cm^2/V\cdot s}$，電阻率 $\rho=1/(qn\mu)$ 約 $0.52\ \Omega\cdot\mathrm{cm}$；摻雜再高，離子化雜質散射令遷移率下降，電阻率唔會按濃度反比無限改善。

Silicon has a room-temperature bandgap near $1.12\ \mathrm{eV}$ and intrinsic carrier concentration near $1.0\times10^{10}\ \mathrm{cm^{-3}}$; germanium, GaAs and InP have gaps near $0.66$, $1.42$ and $1.35\ \mathrm{eV}$, with very different intrinsic concentrations and electron mobilities reflecting bandgap, effective mass and scattering together. For n-type silicon doped at $N_D=10^{16}\ \mathrm{cm^{-3}}$ with mobility near $1200\ \mathrm{cm^2/V\cdot s}$, resistivity $\rho=1/(qn\mu)$ is about $0.52\ \Omega\cdot\mathrm{cm}$. At still higher doping, ionised-impurity scattering lowers mobility, so resistivity does not improve indefinitely in inverse proportion to concentration.

漂移同擴散唔係兩種互相競爭嘅「力」，而係同一載子分布喺電場同濃度梯度下嘅兩種通量記帳；熱平衡時兩者喺 p–n 結內恰好抵消，先至有零淨電流但非零內建電場。愛因斯坦關係 $D/\mu=k_BT/q$ 將隨機熱運動同場驅動響應連起，室溫下電子 $\mu_n=1400$ 對應 $D_n\approx36\ \mathrm{cm^2/s}$，空穴 $\mu_p=450$ 對應 $D_p\approx12\ \mathrm{cm^2/s}$；高電場下速度飽和，低場遷移率模型必須讓位畀速度—電場曲線。

Drift and diffusion are not competing forces but two flux accounts for the same carrier distribution under an electric field and a concentration gradient; in thermal equilibrium inside a p–n junction they cancel exactly, giving zero net current with a nonzero built-in field. The Einstein relation $D/\mu=k_BT/q$ links random thermal motion to field-driven response: at room temperature $\mu_n=1400$ gives $D_n\approx36\ \mathrm{cm^2/s}$ and $\mu_p=450$ gives $D_p\approx12\ \mathrm{cm^2/s}$. At high field, velocity saturates and the low-field mobility model must yield to a velocity–field curve.

$$J_n = q n \mu_n E + q D_n \frac{dn}{dx}, \qquad J_p = q p \mu_p E - q D_p \frac{dp}{dx}$$

複合決定少數載子壽命同擴散長度 $L=\sqrt{D\tau}$：直接帶隙材料輻射複合快，適合發光；矽係間接帶隙，輻射複合需要聲子參與而較慢，缺陷輔助 Shockley–Read–Hall 複合往往主導壽命。呢個差異解釋點解矽係優秀電子同光伏材料但差勁發光材料，亦提醒設計者：同一個「壽命」參數喺太陽能電池要長、喺高速開關二極管可能要短，器件目標決定材料缺陷係敵人定工具。

Recombination sets minority-carrier lifetime and diffusion length $L=\sqrt{D\tau}$: direct-gap materials recombine radiatively and quickly, suiting light emission, whereas silicon is indirect, radiative recombination needs phonon participation and is slow, and defect-assisted Shockley–Read–Hall recombination often dominates lifetime. This explains why silicon is an excellent electronic and photovoltaic material but a poor light emitter. It also warns designers that the same lifetime parameter should be long in a solar cell yet may need to be short in a fast switching diode; the device goal decides whether a defect is enemy or tool.

| 材料 Material | $E_g$ (eV) | $n_i$ (cm$^{-3}$) | $\mu_e$ (cm$^2$/V·s) | 主要角色 Main role |
|---|---:|---:|---:|---|
| Si | 1.12 | $1.0\times10^{10}$ | 1400 | CMOS、光伏 |
| Ge | 0.66 | $2.4\times10^{13}$ | 3900 | 紅外、高速異質結 |
| GaAs | 1.42 | $1.8\times10^6$ | 8500 | 激光、HEMT |
| InP | 1.35 | $1.3\times10^7$ | 5400 | 光通信激光與探測 |
| GaN | 3.4 | 極低 very low | 約 1000 量級 | 藍光 LED、功率器件 |

## Deep Dive 2：p–n 結、二極管與擊穿 The p–n Junction, Diodes and Breakdown

p–n 結形成時，電子由 n 區擴散到 p 區、空穴反向擴散，留下離子化施主同受主，耗盡區電場阻止進一步淨擴散直至費米能級拉平。內建電勢由兩側摻雜同本徵濃度決定，耗盡寬度主要伸入輕摻雜一側，因為兩側耗盡電荷量必須相等；結電容 $C_j=\epsilon_s A/W$ 隨反偏增大而下降，呢個電壓可調電容正係變容二極管同射頻調諧嘅基礎。

When a p–n junction forms, electrons diffuse from n to p and holes diffuse the opposite way, leaving ionised donors and acceptors whose depletion field stops further net diffusion until the Fermi level is flat. Built-in potential is set by doping on both sides and intrinsic concentration, while depletion width extends mainly into the lightly doped side because depletion charge magnitudes must match. Junction capacitance $C_j=\epsilon_s A/W$ falls as reverse bias grows, and this voltage-tunable capacitance underlies varactor diodes and radio-frequency tuning.

$$V_{bi}=\frac{k_BT}{q}\ln\frac{N_A N_D}{n_i^2}, \qquad W=\sqrt{\frac{2\epsilon_s(V_{bi}-V)}{q}\left(\frac{1}{N_A}+\frac{1}{N_D}\right)}$$

理想二極管方程假設低注入、耗盡區複合可忽略、準中性區電場細同接觸理想；真實器件喺低正偏可能由耗盡區複合令理想因子接近 2，高正偏則受高注入同串聯電阻限制而偏離指數。反向電流亦唔係真正恆定飽和，產生電流、表面漏電同邊緣擊穿都會令佢隨反偏上升；讀 I–V 曲線時要分段問邊個機制主導，而唔係用一條方程硬套全範圍。

The ideal diode equation assumes low injection, negligible depletion-region recombination, small fields in quasi-neutral regions and ideal contacts. A real device at low forward bias may show an ideality factor near two from depletion-region recombination, while high forward bias departs from exponential behaviour through high injection and series resistance. Reverse current is not truly constant either: generation current, surface leakage and edge breakdown make it rise with reverse bias. Reading an I–V curve means asking segment by segment which mechanism dominates, not forcing one equation over the whole range.

$$I=I_S\left[\exp\left(\frac{qV}{n_{id}k_BT}\right)-1\right], \qquad I_S=qA\left(\frac{D_p}{L_p}\frac{n_i^2}{N_D}+\frac{D_n}{L_n}\frac{n_i^2}{N_A}\right)$$

擊穿有兩條物理路線：輕至中度摻雜、耗盡區較寬時，載子喺高場中加速並碰撞離化，雪崩倍增形成正反饋，擊穿電壓溫度係數通常為正；重摻雜、耗盡區極窄時，價帶電子直接隧穿到導帶，齊納擊穿溫度係數通常為負。兩者都唔必然係破壞性，前提係電流同功耗受外部電路限制；齊納穩壓、雪崩光電二極管同瞬態抑制器正係將「擊穿」由故障改寫成工作模式。

Breakdown follows two physical routes. With light to moderate doping and a wider depletion region, carriers accelerate in high field and impact-ionise, so avalanche multiplication forms positive feedback and breakdown voltage usually has a positive temperature coefficient. With heavy doping and a very narrow depletion region, valence electrons tunnel directly to the conduction band, and Zener breakdown usually has a negative temperature coefficient. Neither is necessarily destructive if external circuitry limits current and power; Zener regulation, avalanche photodiodes and transient suppressors rewrite breakdown from failure into an operating mode.

```mermaid
flowchart LR
    A[Forward bias] --> B[Barrier lowered]
    B --> C[Minority injection]
    C --> D[Diffusion and recombination]
    D --> E[Exponential current]
    F[Reverse bias] --> G[Barrier raised]
    G --> H[Generation leakage]
    H --> I{High field}
    I --> J[Avalanche multiplication]
    I --> K[Band to band tunnelling]
```


## Deep Dive 3：MOS 電容、BJT 與 MOSFET MOS Capacitors, BJTs and MOSFETs

MOS 結構嘅能帶圖隨柵壓由累積、耗盡去到反型：p 型襯底加正柵壓先排斥空穴形成耗盡層，表面勢達到約 $2\phi_F$ 時電子濃度追上體內空穴濃度，強反型溝道形成。閾值電壓包含平帶電壓、表面勢同耗盡電荷三部分，所以功函數工程、氧化層電荷同襯底摻雜都可以調閾值，但每一種調法都會同時影響遷移率、漏電或製程變異，冇免費參數。

The MOS band diagram moves through accumulation, depletion and inversion with gate voltage: positive gate bias on a p-type substrate first repels holes into a depletion layer, and when surface potential reaches about $2\phi_F$ the electron concentration catches the bulk hole concentration and a strong-inversion channel forms. Threshold voltage contains flat-band voltage, surface potential and depletion charge, so work-function engineering, oxide charge and substrate doping can all tune it, but each method also affects mobility, leakage or process variation. There is no free parameter.

$$V_T=V_{FB}+2\phi_F+\frac{\sqrt{2\epsilon_s q N_A(2\phi_F)}}{C_{ox}}, \qquad \phi_F=\frac{k_BT}{q}\ln\frac{N_A}{n_i}$$

長溝道 MOSFET 線性區電流隨漏壓上升，飽和區溝道喺漏端夾斷，電流主要由柵過驅動電壓平方決定；但短溝道器件速度飽和同源端注入限制令電流更接近線性依賴過驅動，溝道長度調制亦令輸出電阻有限。亞閾值區電流由擴散主導並隨柵壓指數上升，擺幅下限來自玻爾茲曼統計，電容分壓 $1+C_d/C_{ox}$ 令真實器件高於 $60\ \mathrm{mV/dec}$；隧穿場效應電晶體試圖繞過呢個下限，但開態電流長期受隧穿概率限制。

In a long-channel MOSFET, linear-region current rises with drain voltage and saturation occurs when the channel pinches off near the drain, with current governed mainly by the square of gate overdrive. In short-channel devices, velocity saturation and source injection make current closer to linear in overdrive, and channel-length modulation keeps output resistance finite. Subthreshold current is diffusion-dominated and exponential in gate voltage; its swing floor comes from Boltzmann statistics, while capacitive division $1+C_d/C_{ox}$ pushes real devices above $60\ \mathrm{mV/dec}$. Tunnelling field-effect transistors try to bypass that floor, but on-current remains limited by tunnelling probability.

$$I_{D,\mathrm{sat}}=\frac{\mu_n C_{ox}}{2}\frac{W}{L}(V_{GS}-V_T)^2(1+\lambda V_{DS}), \qquad S=\frac{k_BT}{q}\ln 10\left(1+\frac{C_d}{C_{ox}}\right)$$

BJT 用基極少數載子注入控制集電極電流：發射極重摻雜提高注入效率，薄基區令大部分注入載子未複合就被集電結掃走，電流增益 $\beta=I_C/I_B$ 可達百量級，跨導 $g_m=I_C/V_T$ 亦通常高於同電流 MOSFET。代價係基極直流電流、少數載子儲存時間同集電結電容限制開關與高頻表現；異質結雙極電晶體用寬帶隙發射極壓低反向注入，令基區可以重摻雜降電阻，係能帶工程直接買到電路性能嘅例子。

A BJT uses minority-carrier injection from the base to control collector current: heavy emitter doping raises injection efficiency and a thin base lets most injected carriers reach the collector junction before recombining, giving current gain $\beta=I_C/I_B$ of order one hundred and transconductance $g_m=I_C/V_T$ usually above a MOSFET at the same current. The costs are direct base current, minority-carrier storage time and collector capacitance limiting switching and high-frequency response. A heterojunction bipolar transistor uses a wide-gap emitter to suppress back-injection so the base can be heavily doped for low resistance, a direct case of band engineering buying circuit performance.

```mermaid
stateDiagram-v2
    [*] --> Accumulation
    Accumulation --> Depletion: Gate bias rises
    Depletion --> WeakInversion: Surface potential grows
    WeakInversion --> StrongInversion: Near two phi F
    StrongInversion --> Saturation: Drain pinch off
    Saturation --> WeakInversion: Gate bias falls
```

## Deep Dive 4：異質結構、量子阱與 HEMT Heterostructures, Quantum Wells and HEMTs

異質結設計先問能帶偏移點分配：I 型嵌套結構同時困住電子同空穴，適合激光同 LED 有源區；II 型錯位結構將電子同空穴分開，適合探測同光伏電荷分離但輻射複合較弱；III 型破隙結構導帶同價帶重疊，適合帶間隧穿器件。Anderson 規則用電子親和勢差作第一估算，但界面偶極、化學鍵同應變可以移動偏移幾十至幾百毫電子伏，精密設計必須用實驗或第一性原理校準。

Heterojunction design first asks how band offsets are partitioned: type-I nested alignment confines both electrons and holes, suiting laser and LED active regions; type-II staggered alignment separates electrons and holes, suiting detection and photovoltaic charge separation but weakening radiative recombination; type-III broken-gap alignment overlaps conduction and valence bands, suiting interband tunnelling devices. Anderson's rule gives a first estimate from electron-affinity differences, but interface dipoles, chemical bonding and strain can shift offsets by tens to hundreds of millielectronvolts, so precision design needs experimental or first-principles calibration.

量子阱光學躍遷能量係阱材料帶隙加電子同空穴限制能，唔係再加導帶偏移同價帶偏移；偏移決定阱深同束縛態是否存在，限制能決定束縛態喺阱內嘅位置，兩者唔可以重複計。GaAs 阱寬由 $10\ \mathrm{nm}$ 縮到 $8\ \mathrm{nm}$，無限阱近似電子基態由約 $56\ \mathrm{meV}$ 升到約 $88\ \mathrm{meV}$，有限阱深會令實際值較低；發射波長因此可由外延厚度連續調校，呢個係半導體激光器波長工程嘅核心。

Quantum-well optical transition energy is the well-material bandgap plus electron and hole confinement energies, not plus conduction- and valence-band offsets again. Offsets set well depth and whether bound states exist; confinement energies set where those bound states sit inside the well, and the two must not be double-counted. Narrowing a GaAs well from $10\ \mathrm{nm}$ to $8\ \mathrm{nm}$ raises the infinite-well electron ground state from about $56\ \mathrm{meV}$ to about $88\ \mathrm{meV}$, with finite well depth lowering the real value. Emission wavelength can therefore be tuned continuously by epitaxial thickness, the heart of semiconductor-laser wavelength engineering.

$$E_{n}\approx\frac{\hbar^2\pi^2 n^2}{2m^*L_w^2}, \qquad h\nu\approx E_{g,\mathrm{well}}+E_{e,1}+E_{h,1}-E_{\mathrm{exciton}}$$

HEMT 將施主放喺寬帶隙 AlGaAs，電子轉移到未摻雜 GaAs 或 InGaAs 溝道形成二維電子氣，載子同離子化雜質空間分離，低溫遷移率可達 $10^6$ 至 $10^7\ \mathrm{cm^2/V\cdot s}$ 量級，室溫亦保持高速低噪聲優勢。代價係柵極肖特基漏電、陷阱引起電流崩塌同功率密度下自熱；GaN HEMT 用極化電荷代替摻雜產生二維電子氣，配合高擊穿電場成為射頻功率同電力電子重要平台。

A HEMT places donors in wide-gap AlGaAs while electrons transfer into an undoped GaAs or InGaAs channel to form a two-dimensional electron gas; carriers are spatially separated from ionised impurities, low-temperature mobility can reach the $10^6$ to $10^7\ \mathrm{cm^2/V\cdot s}$ range, and room-temperature speed and low-noise advantages remain. Costs include Schottky-gate leakage, trap-induced current collapse and self-heating at high power density. GaN HEMTs use polarisation charge rather than doping to create the electron gas and, with a high breakdown field, form an important platform for radio-frequency power and power electronics.

```mermaid
mindmap
  root((Heterostructures))
    Type I nested
      Quantum well laser
      LED active region
    Type II staggered
      Photodetector
      Charge separation
    Type III broken gap
      Esaki diode
      Tunnelling FET
    Modulation doping
      HEMT channel
      Two dimensional electron gas
```

## Deep Dive 5：光電器件、製造與可靠性 Optoelectronics, Fabrication and Reliability

LED 內部量子效率可用 ABC 模型理解：缺陷輔助複合約正比 $An$，輻射複合約正比 $Bn^2$，Auger 複合約正比 $Cn^3$，所以效率係 $Bn^2/(An+Bn^2+Cn^3)$，低注入被缺陷食掉、高注入被 Auger 同泄漏食掉，中間先有峰值。InGaN LED 仲有極化場造成量子限制斯塔克效應，電子空穴波函數分離降低輻射率；緩解 droop 嘅方法包括較大有源體積降低載子密度、電子阻擋層、半極性襯底同改善缺陷密度，但每種方法都會牽動電壓、光譜或成本。

LED internal quantum efficiency can be understood with the ABC model: defect-assisted recombination scales roughly as $An$, radiative recombination as $Bn^2$ and Auger recombination as $Cn^3$, so efficiency is $Bn^2/(An+Bn^2+Cn^3)$. Low injection is consumed by defects, high injection by Auger processes and leakage, and only the middle has a peak. InGaN LEDs also suffer polarisation fields and the quantum-confined Stark effect, separating electron and hole wavefunctions and lowering radiative rate. Droop mitigation includes larger active volume to reduce carrier density, electron-blocking layers, semipolar substrates and lower defect density, each affecting voltage, spectrum or cost.

激光二極管同 LED 嘅分界唔係亮度，而係受激輻射同光學反饋：注入令準費米能級分裂超過光子能量形成增益，腔面反射或光柵提供反饋，模態增益等於內部損耗加鏡面損耗時達到閾值。閾值以下主要係自發輻射，閾值以上輸出斜率急升、光譜收窄、相干性增強；溫度升高令增益峰移位同非輻射複合增加，閾值電流近似指數上升，係光通信激光器需要溫度控制或波長鎖定嘅原因。

The boundary between a laser diode and an LED is not brightness but stimulated emission with optical feedback: injection splits quasi-Fermi levels by more than the photon energy to create gain, facets or gratings provide feedback, and threshold occurs when modal gain equals internal plus mirror loss. Below threshold emission is mainly spontaneous; above it output slope rises sharply, spectrum narrows and coherence grows. Rising temperature shifts the gain peak and increases nonradiative recombination, so threshold current rises roughly exponentially, which is why telecom lasers need temperature control or wavelength locking.

$$g_{th}=\alpha_i+\frac{1}{2L}\ln\frac{1}{R_1R_2}, \qquad \eta_{IQE}=\frac{Bn^2}{An+Bn^2+Cn^3}$$

光探測器同太陽能電池係同一 p–n 結物理嘅反向使用：光子產生電子空穴對，耗盡區電場或擴散將載子收集，響應度受吸收係數、反射、載子收集效率同增益共同限制。PIN 二極管用厚本徵區擴大吸收與漂移收集，雪崩光電二極管用碰撞離化換取增益但付出過剩噪聲，太陽能電池則要同時最大化短路電流、開路電壓同填充因子；Shockley 與 Queisser (1961) 嘅單結詳細平衡上限約三分之一，提醒效率提升必須處理帶隙以下透射同帶隙以上熱化兩種損失。

Photodetectors and solar cells use the same p–n physics in reverse: photons create electron–hole pairs and depletion field or diffusion collects them, with responsivity limited jointly by absorption coefficient, reflection, collection efficiency and gain. A PIN diode uses a thick intrinsic region to enlarge absorption and drift collection, an avalanche photodiode trades impact-ionisation gain for excess noise, and a solar cell must maximise short-circuit current, open-circuit voltage and fill factor together. The single-junction detailed-balance limit of Shockley and Queisser (1961), about one third, reminds designers that efficiency gains must address both sub-bandgap transmission and above-bandgap thermalisation losses.

製造將器件物理變成統計問題：光刻定義幾何，離子注入與退火定義摻雜，沉積與蝕刻定義薄膜和接觸，化學機械拋光令多層互連可以堆疊；每一道工序嘅溫度預算、污染同對準誤差都會改寫閾值、漏電同壽命分布。可靠性機制包括熱載子注入、負偏壓溫度不穩定性、介電層經時擊穿同電遷移，佢哋共同特點係加速試驗外推必須先確認失效機制冇變，否則 Arrhenius 或電壓加速因子只係將錯誤模型放大。

Fabrication turns device physics into a statistical problem: lithography defines geometry, implantation and annealing define doping, deposition and etching define films and contacts, and chemical-mechanical polishing lets multilayer interconnects stack. Thermal budget, contamination and alignment error in every step rewrite distributions of threshold, leakage and lifetime. Reliability mechanisms include hot-carrier injection, negative-bias temperature instability, time-dependent dielectric breakdown and electromigration. Their common lesson is that accelerated-test extrapolation must first confirm the failure mechanism has not changed, otherwise an Arrhenius or voltage acceleration factor merely amplifies a wrong model.

```mermaid
flowchart TD
    A[Photon absorption] --> B{Electron hole pair}
    B --> C[LED emission path]
    B --> D[Laser gain path]
    B --> E[Photocurrent path]
    B --> F[Solar power path]
    C --> G[Spontaneous recombination]
    D --> H[Stimulated emission]
    E --> I[Drift collection]
    F --> J[Maximum power point]
```


## 十道詳解 Ten Detailed Solutions

### 詳解 1：內建電勢與耗盡寬度 Built-in Potential and Depletion Width

矽 p–n 結取 $N_A=10^{16}\ \mathrm{cm^{-3}}$、$N_D=10^{18}\ \mathrm{cm^{-3}}$、$n_i=10^{10}\ \mathrm{cm^{-3}}$、$V_T=0.02585\ \mathrm{V}$，內建電勢 $V_{bi}=0.02585\ln(10^{34}/10^{20})=0.02585\ln(10^{14})\approx0.83\ \mathrm{V}$。零偏耗盡寬度 $W=\sqrt{(2\epsilon_sV_{bi}/q)(1/N_A+1/N_D)}$，代入 $\epsilon_s=11.7\epsilon_0$ 得約 $0.33\ \mu\mathrm{m}$，其中 p 側約佔 $99\%$，因為電荷相等要求 $N_Ax_p=N_Dx_n$；若兩側都係 $10^{18}$，$V_{bi}$ 約 $0.95\ \mathrm{V}$ 而唔係 $0.75\ \mathrm{V}$。

For a silicon p–n junction with $N_A=10^{16}\ \mathrm{cm^{-3}}$, $N_D=10^{18}\ \mathrm{cm^{-3}}$, $n_i=10^{10}\ \mathrm{cm^{-3}}$ and $V_T=0.02585\ \mathrm{V}$, built-in potential is $V_{bi}=0.02585\ln(10^{34}/10^{20})=0.02585\ln(10^{14})\approx0.83\ \mathrm{V}$. Zero-bias depletion width $W=\sqrt{(2\epsilon_sV_{bi}/q)(1/N_A+1/N_D)}$ with $\epsilon_s=11.7\epsilon_0$ is about $0.33\ \mu\mathrm{m}$, with roughly $99\%$ on the p side because charge equality requires $N_Ax_p=N_Dx_n$. If both sides were $10^{18}$, $V_{bi}$ would be about $0.95\ \mathrm{V}$, not $0.75\ \mathrm{V}$.

### 詳解 2：二極管電流與溫度 Diode Current and Temperature

理想二極管正偏 $0.60\ \mathrm{V}$ 時指數因子 $\exp(0.60/0.02585)\approx1.2\times10^{10}$，所以即使 $I_S=10^{-14}\ \mathrm{A}$，電流亦約 $1.2\times10^{-4}\ \mathrm{A}$；電壓每增加約 $60\ \mathrm{mV}$，理想電流約升十倍。溫度上升令 $n_i^2$ 急升，$I_S$ 隨之大增，同一電流所需正偏電壓下降，矽二極管常見約 $-2\ \mathrm{mV/K}$ 量級；用固定電壓驅動並聯二極管會造成電流搶奪，實際電路要用電流源、串聯電阻或熱耦合均流。

At $0.60\ \mathrm{V}$ forward bias an ideal diode has exponential factor $\exp(0.60/0.02585)\approx1.2\times10^{10}$, so even with $I_S=10^{-14}\ \mathrm{A}$ the current is about $1.2\times10^{-4}\ \mathrm{A}$; each additional $60\ \mathrm{mV}$ raises ideal current roughly tenfold. Rising temperature sharply increases $n_i^2$ and therefore $I_S$, so the forward voltage for a fixed current falls, commonly by order $-2\ \mathrm{mV/K}$ for silicon. Driving parallel diodes at fixed voltage invites current hogging, so real circuits use current sources, series resistance or thermal coupling for sharing.

### 詳解 3：MOSFET 閾值電壓 MOSFET Threshold Voltage

NMOS 取 $N_A=10^{18}\ \mathrm{cm^{-3}}$、$t_{ox}=3\ \mathrm{nm}$ SiO$_2$、$V_{FB}=-0.90\ \mathrm{V}$，先計 $C_{ox}=3.9\epsilon_0/t_{ox}\approx1.15\times10^{-6}\ \mathrm{F/cm^2}=11.5\ \mathrm{fF/\mu m^2}$，再計 $\phi_F=0.02585\ln(10^8)\approx0.48\ \mathrm{V}$。耗盡電荷項 $\sqrt{2\epsilon_sqN_A(2\phi_F)}/C_{ox}\approx0.49\ \mathrm{V}$，所以 $V_T\approx-0.90+0.95+0.49=0.54\ \mathrm{V}$；漏計耗盡電荷會嚴重低估閾值，呢個係初學者最常見錯誤之一。

For an NMOS device with $N_A=10^{18}\ \mathrm{cm^{-3}}$, $t_{ox}=3\ \mathrm{nm}$ of SiO$_2$ and $V_{FB}=-0.90\ \mathrm{V}$, first $C_{ox}=3.9\epsilon_0/t_{ox}\approx1.15\times10^{-6}\ \mathrm{F/cm^2}=11.5\ \mathrm{fF/\mu m^2}$, and $\phi_F=0.02585\ln(10^8)\approx0.48\ \mathrm{V}$. The depletion-charge term $\sqrt{2\epsilon_sqN_A(2\phi_F)}/C_{ox}$ is about $0.49\ \mathrm{V}$, giving $V_T\approx-0.90+0.95+0.49=0.54\ \mathrm{V}$. Omitting depletion charge badly underestimates threshold and is one of the most common beginner errors.

### 詳解 4：MOSFET 飽和電流與跨導 Saturation Current and Transconductance

長溝道 NMOS 取 $\mu_n=400\ \mathrm{cm^2/V\cdot s}$、$C_{ox}=1.15\times10^{-6}\ \mathrm{F/cm^2}$、$W/L=10$、過驅動 $V_{GS}-V_T=0.50\ \mathrm{V}$，飽和電流 $I_D=(\mu_nC_{ox}/2)(W/L)(0.50)^2\approx0.58\ \mathrm{mA}$。跨導 $g_m=\mu_nC_{ox}(W/L)(V_{GS}-V_T)\approx2.3\ \mathrm{mS}$，即 $g_m/I_D\approx4\ \mathrm{V^{-1}}$；亞閾值區 $g_m/I_D$ 可接近 $1/(nV_T)$ 約 $30\ \mathrm{V^{-1}}$ 量級，所以低功耗模擬電路鍾意弱反型，但速度同匹配要付出代價。

For a long-channel NMOS device with $\mu_n=400\ \mathrm{cm^2/V\cdot s}$, $C_{ox}=1.15\times10^{-6}\ \mathrm{F/cm^2}$, $W/L=10$ and overdrive $V_{GS}-V_T=0.50\ \mathrm{V}$, saturation current is $I_D=(\mu_nC_{ox}/2)(W/L)(0.50)^2\approx0.58\ \mathrm{mA}$. Transconductance $g_m=\mu_nC_{ox}(W/L)(V_{GS}-V_T)$ is about $2.3\ \mathrm{mS}$, so $g_m/I_D\approx4\ \mathrm{V^{-1}}$. In subthreshold $g_m/I_D$ can approach $1/(nV_T)$, of order $30\ \mathrm{V^{-1}}$, which is why low-power analogue circuits favour weak inversion while paying in speed and matching.

### 詳解 5：亞閾值擺幅下限 Subthreshold Swing Limit

亞閾值電流正比表面勢嘅玻爾茲曼因子 $\exp(q\psi_s/k_BT)$，柵壓經電容分壓控制表面勢，$\Delta\psi_s/\Delta V_{GS}=C_{ox}/(C_{ox}+C_d)$。理想 $C_d\ll C_{ox}$ 時，電流升十倍需要 $\Delta V_{GS}=V_T\ln10\approx59.5\ \mathrm{mV}$，即約 $60\ \mathrm{mV/dec}$；若 $C_d/C_{ox}=0.2$，擺幅約 $71\ \mathrm{mV/dec}$。呢個下限唔係工藝唔夠好，而係熱載子分布尾巴嘅統計結果，降低溫度或改用隧穿、負電容等非玻爾茲曼開關先可以繞過。

Subthreshold current is proportional to the Boltzmann factor $\exp(q\psi_s/k_BT)$ of surface potential, while gate voltage controls surface potential through capacitive division, $\Delta\psi_s/\Delta V_{GS}=C_{ox}/(C_{ox}+C_d)$. Ideally, with $C_d\ll C_{ox}$, a tenfold current rise needs $\Delta V_{GS}=V_T\ln10\approx59.5\ \mathrm{mV}$, about $60\ \mathrm{mV/dec}$; if $C_d/C_{ox}=0.2$, swing is about $71\ \mathrm{mV/dec}$. This floor is not poor processing but the statistical tail of thermal carriers; lower temperature or non-Boltzmann switches such as tunnelling or negative-capacitance devices are needed to bypass it.


### 詳解 6：量子阱躍遷波長 Quantum-Well Transition Wavelength

Al$_{0.3}$Ga$_{0.7}$As 帶隙用 $E_g(x)\approx1.424+1.247x$ 估算約 $1.80\ \mathrm{eV}$，相對 GaAs 差約 $0.37\ \mathrm{eV}$，若導帶偏移佔約六成，阱深約 $0.22$ 至 $0.25\ \mathrm{eV}$，足夠束縛基態。$8\ \mathrm{nm}$ GaAs 無限阱電子基態約 $88\ \mathrm{meV}$，重空穴有效質量約 $0.5m_0$ 時限制能約 $12\ \mathrm{meV}$，躍遷約 $1.424+0.088+0.012=1.524\ \mathrm{eV}$，波長約 $814\ \mathrm{nm}$；有限阱深同激子束縛會令實際波長略長，唔應再加能帶偏移。

The Al$_{0.3}$Ga$_{0.7}$As gap estimated by $E_g(x)\approx1.424+1.247x$ is about $1.80\ \mathrm{eV}$, roughly $0.37\ \mathrm{eV}$ above GaAs; if the conduction band takes about sixty percent, well depth is around $0.22$ to $0.25\ \mathrm{eV}$, enough to bind the ground state. An $8\ \mathrm{nm}$ GaAs infinite well gives an electron ground state near $88\ \mathrm{meV}$, and a heavy hole with effective mass near $0.5m_0$ adds about $12\ \mathrm{meV}$, so transition energy is about $1.424+0.088+0.012=1.524\ \mathrm{eV}$, or $814\ \mathrm{nm}$. Finite well depth and exciton binding make the real wavelength slightly longer, and band offsets must not be added again.

### 詳解 7：雪崩擊穿電場 Avalanche Breakdown Field

單邊突變結取輕摻雜 $N=10^{15}\ \mathrm{cm^{-3}}$、反偏擊穿電壓約 $100\ \mathrm{V}$，耗盡寬度 $W=\sqrt{2\epsilon_s(V_{bi}+V_R)/(qN)}$ 約 $11\ \mu\mathrm{m}$，三角形電場峰值 $E_{max}\approx2(V_{bi}+V_R)/W$ 約 $1.8\times10^5\ \mathrm{V/cm}$，平均電場約一半。呢個數量級同矽碰撞離化顯著增強嘅電場一致；若誤用 $E=V/W$ 當峰值，會低估約兩倍。真正擊穿判據係離化積分 $\int\alpha\,dx=1$，唔係單點電場達到某個魔法數字。

For a one-sided abrupt junction with light doping $N=10^{15}\ \mathrm{cm^{-3}}$ and reverse breakdown near $100\ \mathrm{V}$, depletion width $W=\sqrt{2\epsilon_s(V_{bi}+V_R)/(qN)}$ is about $11\ \mu\mathrm{m}$, and the triangular-field peak $E_{max}\approx2(V_{bi}+V_R)/W$ is about $1.8\times10^5\ \mathrm{V/cm}$, roughly twice the average field. This order of magnitude matches where silicon impact ionisation becomes strong; using $E=V/W$ as the peak underestimates it by about a factor of two. The real criterion is the ionisation integral $\int\alpha\,dx=1$, not a single point reaching a magic field.

### 詳解 8：太陽能電池填充因子 Solar-Cell Fill Factor

矽太陽能電池取 $V_{oc}=0.70\ \mathrm{V}$，歸一化電壓 $v_{oc}=V_{oc}/V_T\approx27.1$，理想二極管近似填充因子 $FF\approx[v_{oc}-\ln(v_{oc}+0.72)]/(v_{oc}+1)\approx0.85$。若 $J_{sc}=40\ \mathrm{mA/cm^2}$，最大功率密度約 $0.70\times40\times0.85\approx23.8\ \mathrm{mW/cm^2}$，喺 $100\ \mathrm{mW/cm^2}$ 入射下效率約 $23.8\%$；串聯電阻、並聯漏電、反射同複合會再壓低真實值，所以報告效率必須同時畀 $J_{sc}$、$V_{oc}$、$FF$ 先可以診斷損失來源。

For a silicon solar cell with $V_{oc}=0.70\ \mathrm{V}$, normalised voltage $v_{oc}=V_{oc}/V_T$ is about $27.1$, and the ideal-diode approximation gives fill factor $FF\approx[v_{oc}-\ln(v_{oc}+0.72)]/(v_{oc}+1)\approx0.85$. With $J_{sc}=40\ \mathrm{mA/cm^2}$, maximum power density is about $0.70\times40\times0.85\approx23.8\ \mathrm{mW/cm^2}$, or $23.8\%$ efficiency under $100\ \mathrm{mW/cm^2}$ illumination. Series resistance, shunt leakage, reflection and recombination reduce the real value further, so efficiency reports must include $J_{sc}$, $V_{oc}$ and $FF$ together to diagnose loss sources.

### 詳解 9：雪崩光電二極管增益與噪聲 APD Gain and Noise

經驗倍增公式 $M=1/[1-(V/V_{BR})^n]$ 取 $V=0.9V_{BR}$、$n=4$，得 $M=1/(1-0.6561)\approx2.9$；電壓推到 $0.99V_{BR}$ 時公式畀 $M\approx26$，但暗電流、過剩噪聲同局部微等離子體擊穿會先失控。增益唔係免費靈敏度：訊號同散粒噪聲一齊倍增，過剩噪聲因子隨 $M$ 上升，最佳工作點要由接收機噪聲、帶寬同誤碼率共同決定，而唔係將偏壓推到最高。

The empirical multiplication formula $M=1/[1-(V/V_{BR})^n]$ with $V=0.9V_{BR}$ and $n=4$ gives $M=1/(1-0.6561)\approx2.9$; pushing to $0.99V_{BR}$ gives $M\approx26$ from the formula, but dark current, excess noise and local microplasma breakdown lose control first. Gain is not free sensitivity: signal and shot noise multiply together and excess-noise factor rises with $M$. The optimum bias is set jointly by receiver noise, bandwidth and bit-error rate, not by pushing voltage as high as possible.

### 詳解 10：BJT 增益與基區寬度 BJT Gain and Base Width

BJT 基區傳輸因子近似 $1-W_B^2/(2L_n^2)$，若基區寬 $W_B=0.10\ \mu\mathrm{m}$、電子擴散長度 $L_n=2.0\ \mu\mathrm{m}$，傳輸損失約 $0.00125$，即大部分注入電子到達集電極；發射效率若為 $0.99$，總 $\alpha\approx0.989$，$\beta=\alpha/(1-\alpha)\approx90$。呢個計算顯示 $\beta$ 對 $\alpha$ 接近 1 極敏感，基區變薄提高增益同速度，但穿通、基區電阻同 Early 效應會限制；工程設計唔會單獨最大化 $\beta$。

The BJT base transport factor is approximately $1-W_B^2/(2L_n^2)$; with base width $W_B=0.10\ \mu\mathrm{m}$ and electron diffusion length $L_n=2.0\ \mu\mathrm{m}$, transport loss is about $0.00125$, so most injected electrons reach the collector. With emitter efficiency $0.99$, total $\alpha\approx0.989$ and $\beta=\alpha/(1-\alpha)\approx90$. This shows how sensitive $\beta$ is as $\alpha$ approaches one: a thinner base raises gain and speed, but punch-through, base resistance and the Early effect set limits, so engineering design never maximises $\beta$ alone.

```mermaid
flowchart TD
    A[Design target] --> B[Choose material and gap]
    B --> C[Set doping and geometry]
    C --> D[Draw band diagram]
    D --> E[Solve charge and transport]
    E --> F[Check I-V optics and noise]
    F --> G[Check process and reliability]
    G -->|Fail| C
    G -->|Pass| H[Prototype and measure]
```

## 總結 Synthesis

半導體器件嘅統一圖像係：材料同摻雜設定能帶與載子庫存，界面同柵極設定勢壘與電荷，偏壓令準費米能級分裂並驅動注入、漂移、擴散或隧穿，複合與損耗決定效率上限，製造變異與可靠性決定實驗室性能有幾多可以變成產品。無論係二極管整流、MOSFET 開關、BJT 放大、LED 發光定太陽能電池發電，分析次序都一樣：先畫能帶，再寫電荷與粒子守恆，最後先至比較端子曲線。

The unifying picture of semiconductor devices is this: material and doping set bands and carrier inventory, interfaces and gates set barriers and charge, bias splits quasi-Fermi levels and drives injection, drift, diffusion or tunnelling, recombination and loss set efficiency limits, and manufacturing variation plus reliability decide how much laboratory performance becomes a product. Whether the task is diode rectification, MOSFET switching, BJT amplification, LED emission or solar generation, the analysis order is the same: draw the bands first, write charge and particle conservation next, and only then compare terminal curves.

自學練習應該刻意跨越器件邊界：用同一組 $N_A$、$N_D$ 計內建電勢、結電容同擊穿，再用同一塊 MOS 電容參數計閾值、亞閾值擺幅同飽和電流，最後將量子阱厚度改 $2\ \mathrm{nm}$ 預測發射波長移動。當數字之間互相咬合，公式就由考試記憶變成設計直覺；當數字唔咬合，要追問邊個假設先失效，而唔係隨意加修正因子掩蓋物理。

Self-study practice should deliberately cross device boundaries: use one pair of $N_A$ and $N_D$ values to calculate built-in potential, junction capacitance and breakdown, use one MOS capacitor parameter set for threshold, subthreshold swing and saturation current, then change quantum-well thickness by $2\ \mathrm{nm}$ and predict the emission-wavelength shift. When numbers interlock, formulae turn from examination memory into design intuition. When they do not, ask which assumption failed first rather than adding an arbitrary correction factor to hide the physics.

## 製程與可靠性對照 Fabrication and Reliability Map

製造步驟唔係器件物理之後嘅附錄，而係決定摻雜剖面、界面品質同幾何尺寸嘅邊界條件本身；同一條閾值公式，喺唔同熱預算同污染水平下會畀出完全唔同嘅分布。下表將主要工序連到佢控制嘅物理量同典型失效模式，讀者設計器件時應同時問「呢個參數由邊道工序決定」同「呢道工序嘅變異會點樣傳播到端子特性」。

Fabrication steps are not an appendix after device physics but the boundary conditions that set doping profiles, interface quality and geometry; the same threshold formula gives entirely different distributions under different thermal budgets and contamination levels. The table below links major process steps to the physical quantity they control and their typical failure mode. When designing a device, ask both which step sets a parameter and how that step's variation propagates to terminal characteristics.

| 工序 Process | 控制物理量 Controlled quantity | 典型風險 Typical risk |
|---|---|---|
| 晶圓生長 Crystal growth | 缺陷密度、氧含量 | 位錯、滑移線 |
| 外延 Epitaxy | 層厚、組分、異質界面 | 晶格失配、界面粗糙 |
| 光刻 Lithography | 溝道長度、對準 | 線寬變異、套刻誤差 |
| 離子注入 Implantation | 摻雜劑量與深度 | 晶格損傷、溝道效應 |
| 退火 Annealing | 雜質激活、擴散 | 摻雜剖面展寬 |
| 氧化／沉積 Oxidation and deposition | 柵介質厚度與介電常數 | 固定電荷、針孔 |
| 蝕刻 Etching | 鰭片／納米片形貌 | 側壁損傷、負載效應 |
| 金屬化 Metallisation | 接觸電阻、互連電阻 | 電遷移、應力空洞 |
| 化學機械拋光 CMP | 平坦度、多層堆疊 | 凹陷、侵蝕 |
| 封裝 Packaging | 熱阻、寄生電感 | 自熱、濕氣侵入 |
| 測試與老化 Test and burn-in | 篩選早期失效 | 過度應力損傷好器件 |

可靠性分析要先分清三種時間尺度：瞬時擊穿由單次過壓或靜電放電決定，早期失效多由製程缺陷決定，磨損失效先至由熱載子、介電層退化同電遷移等累積機制決定。加速試驗用高溫、高壓或高電流壓縮時間，但加速因子只喺失效機制同使用條件相同時先有效；將電壓推到另一種擊穿模式再外推壽命，係可靠性工程最危險嘅錯誤之一。

Reliability analysis must first separate three time scales: instantaneous breakdown is set by a single overvoltage or electrostatic discharge, early failures mostly by process defects, and wear-out failures by cumulative mechanisms such as hot carriers, dielectric degradation and electromigration. Accelerated tests compress time with high temperature, voltage or current, but an acceleration factor is valid only when the failure mechanism matches use conditions. Pushing voltage into a different breakdown mode and then extrapolating lifetime is one of the most dangerous errors in reliability engineering.

## 自學檢查清單 Study Checklist

1. 能否徒手畫出熱平衡、正偏、反偏三種 p–n 結能帶圖，並標出準費米能級？
   Can you sketch p–n band diagrams at equilibrium, forward bias and reverse bias, marking quasi-Fermi levels?
2. 能否由摻雜估算電阻率、內建電勢、耗盡寬度同結電容嘅數量級？
   Can you estimate resistivity, built-in potential, depletion width and junction capacitance from doping?
3. 能否解釋 MOSFET 四個工作區嘅電流機制，而唔係只背公式？
   Can you explain the current mechanism in each MOSFET operating region rather than reciting formulae?
4. 能否由能帶偏移判斷異質結類型，並預測載子被困定被分開？
   Can you classify a heterojunction from band offsets and predict carrier confinement or separation?
5. 能否用 ABC 模型解釋 LED 效率峰值同 droop 嘅位置？
   Can you use the ABC model to explain the LED efficiency peak and the position of droop?
6. 能否區分雪崩擊穿、齊納擊穿同介電層擊穿嘅物理同溫度係數？
   Can you distinguish avalanche, Zener and dielectric breakdown by physics and temperature coefficient?
7. 能否將一個端子特性異常追溯到界面電荷、串聯電阻或自熱？
   Can you trace a terminal-characteristic anomaly back to interface charge, series resistance or self-heating?
8. 能否講出每條理想方程嘅假設，同邊個假設喺真實器件先失效？
   Can you state each ideal equation's assumptions and which one fails first in a real device?

## References

- Shockley, W. (1949). The theory of p-n junctions in semiconductors and p-n junction transistors. *Bell System Technical Journal*, 28(3), 435–489.
- Moore, G. E. (1965). Cramming more components onto integrated circuits. *Electronics*, 38(8), 114–117.
- Kahng, D., & Atalla, M. M. (1960). Silicon-silicon dioxide field induced surface devices. *IRE-AIEE Solid-State Device Research Conference*, Pittsburgh, PA.
- Shockley, W., & Queisser, H. J. (1961). Detailed balance limit of efficiency of p-n junction solar cells. *Journal of Applied Physics*, 32(3), 510–519.
- Dennard, R. H., Gaensslen, F. H., Yu, H.-N., Rideout, V. L., Bassous, E., & LeBlanc, A. R. (1974). Design of ion-implanted MOSFETs with very small physical dimensions. *IEEE Journal of Solid-State Circuits*, 9(5), 256–268.
- Dingle, R., Wiegmann, W., & Henry, C. H. (1974). Quantum states of confined carriers in very thin Al$_x$Ga$_{1-x}$As-GaAs-Al$_x$Ga$_{1-x}$As heterostructures. *Physical Review Letters*, 33(14), 827–830.
- Sze, S. M., & Ng, K. K. (2007). *Physics of Semiconductor Devices* (3rd ed.). Wiley.
- Pierret, R. F. (1996). *Semiconductor Device Fundamentals*. Addison-Wesley.
- Streetman, B. G., & Banerjee, S. (2015). *Solid State Electronic Devices* (7th ed.). Pearson.
- Saleh, B. E. A., & Teich, M. C. (2019). *Fundamentals of Photonics* (3rd ed.). Wiley.
