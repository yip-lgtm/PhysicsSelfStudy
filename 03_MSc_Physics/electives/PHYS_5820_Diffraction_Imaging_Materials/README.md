# PHYS 5820 Diffraction and Imaging of Materials 材料繞射與成像
> **HKUST PHYS_5820_Diffraction_Imaging_Materials | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 課程定位 Course Positioning

材料物理的核心問題是：原子如何排列、缺陷如何分佈、界面與奈米結構長什麼樣子？繞射（diffraction）與成像（imaging）是回答這些問題的兩隻眼睛。繞射用波與週期結構的干涉，把實空間的晶格翻譯成倒空間（reciprocal space）的圖案，給出晶格常數、對稱性、織構、應變與晶粒尺寸的統計平均資訊；成像則直接把局部結構放大呈現，看見位錯、晶界、析出相與表面形貌。原文保留的三個關鍵詞是 XRD（X 光繞射）、TEM（穿透式電子顯微鏡）與 Spectroscopy（光譜學），正好對應「平均結構、局部結構、化學與電子結構」的互補三角。

Diffraction and imaging are complementary ways of seeing matter. Diffraction averages over enormous numbers of unit cells and returns precise statistical structure: lattice parameters to five decimal places, phase fractions, texture, residual stress. Imaging sacrifices that averaging to show where things are: this dislocation, that grain boundary, the precipitate that nucleated at the interface. A materials physicist who can only do one of the two is half-blind; this course trains both, plus the spectroscopy that identifies what the imaged feature is made of.

探測波的選擇決定了能看見什麼。X 光波長約 0.1 奈米，與原子間距同量級，穿透力強，適合體相平均；電子波長更短且與物質作用強，適合薄樣品的局部繞射與原子級成像，但多重散射使定量分析複雜；中子與原子核及磁矩作用，能分辨輕元素與磁結構，卻需要反應爐或散裂源。理解每種探針的散射機制、穿透深度與損傷效應，是選擇表徵方法的起點，也是本課程反覆練習的判斷。

The choice of probe is a physics decision. X-rays scatter from electron density, electrons from electrostatic potential, neutrons from nuclei and magnetic moments. The same crystal therefore presents three different faces, and combining probes resolves ambiguities that no single measurement can — hydrogen positions from neutrons, heavy-atom framework from X-rays, local defects from electron microscopy.

## 問題 1：5 個核心心智模型 Core Mental Models

### 核心心智模型 1：倒空間是實空間的傅立葉像 Reciprocal Space Is the Fourier Image

繞射圖案本質上是散射密度分佈的傅立葉變換。實空間中週期越大的結構，在倒空間中圖案越密；晶格的平移對稱性把連續的傅立葉變換壓縮成離散的布拉格峰。專家看見繞射圖時，腦中自動做逆變換：峰的位置給晶格幾何，峰的強度給基元內原子位置，峰的寬度給相干長度與微應變，峰的缺席給對稱性約束。Laue 1912 用 X 光照射硫酸銅晶體得到斑點圖，證明了 X 光的波動性與晶體的週期性，倒空間思維自此成為材料科學的母語。

Every diffraction pattern is a Fourier transform made visible. Peak positions encode lattice geometry, intensities encode the basis, widths encode coherence length and strain, and systematic absences encode symmetry. Fluency in moving between real and reciprocal space is the course's central skill.

### 核心心智模型 2：相位問題 Phase Problem

探測器記錄的是強度，即振幅的平方，相位資訊遺失。沒有相位就無法直接逆傅立葉變換得到電子密度，這是晶體學的相位問題。解決方法包括 Patterson 1934 的帕特森函數（用強度做傅立葉變換得到原子間向量圖）、重原子法、直接法利用強度間的統計關係推相位，以及近年用迭代演算法的相位重建（phase retrieval）。理解相位問題，才能理解為什麼結構解析是推斷而非拍照，也才能判斷一個已發表結構的可信度。

Detectors measure intensity, not phase, so structure determination is inference, not photography. Patterson maps, heavy-atom methods, direct methods, and iterative phase retrieval are different strategies for recovering what the detector threw away. Judging a published structure means asking how its phases were obtained and validated.

### 核心心智模型 3：平均與局部互補 Average versus Local Structure

XRD 給的是億萬個晶胞的平均，TEM 給的是幾十奈米區域的局部圖像。平均結構可能掩蓋局部偏離：平均上是立方對稱的材料，局部可能有極性奈米區；平均晶格常數相同，缺陷分佈卻天差地遠。專家會交叉驗證：繞射說是單相，成像卻看見第二相析出，說明第二相含量低於繞射偵測限（約百分之一量級）但對性質可能至關重要。反之，成像看見的奇特結構若在繞射中毫無痕跡，要懷疑它是制樣假象（artefact）。

Bulk-average and local probes must agree, and when they do not, the disagreement itself is the discovery — a minority phase, local disorder, or a preparation artefact. Cross-checking XRD against TEM and spectroscopy is routine professional scepticism.

### 核心心智模型 4：解析度與對比的權衡 Resolution and Contrast Trade-off

成像品質由解析度（能分辨多近的兩點）與對比（特徵與背景的差異）共同決定，兩者常互相牽制。提高電子顯微鏡加速電壓縮短波長、改善解析度，卻增加敲出損傷（knock-on damage）；縮小物鏡光圈提高對比，卻因繞射效應降低解析度。Abbe 1873 的成像理論指出，顯微鏡解析度受限於收集繞射級次的能力：光圈截斷高角散射，等於丟掉高空間頻率資訊。專家調儀器時心中有這條權衡曲線，知道每個旋鈕在交換什麼。

Resolution without contrast is invisible detail; contrast without resolution is a blob. Aperture size, accelerating voltage, defocus, and dose all trade one against the other, and skilled operation means choosing the operating point for the question at hand.

### 核心心智模型 5：制樣即測量的一半 Sample Preparation Is Half the Measurement

TEM 樣品要薄到電子能穿透（通常小於 100 奈米），離子研磨、聚焦離子束（FIB）切割都會引入非晶層、注入離子與應力鬆弛；XRD 粉末樣品的擇優取向（preferred orientation）會扭曲峰強度比；拋光引入的表面應變層會污染殘餘應力測量。專家對「看見的結構是材料本來的，還是制樣造成的」保持警覺，並用改變制樣方法、比較不同厚度、或用非破壞性方法交叉檢查來排除假象。

Half of microscopy is specimen preparation, and preparation creates artefacts: amorphous layers from ion milling, gallium implantation from FIB, texture from pressed powders. The expert question is always whether the feature was in the material or was put there by the preparation.

## 關鍵方程 Key Equations

布拉格定律是繞射的起點，相鄰晶面反射波的光程差為波長整數倍時建設性干涉（Bragg 1913）：

$$ 2d\sin\theta = n\lambda \quad \text{(Bragg law, Bragg 1913)} $$

立方晶系晶面間距與密勒指數的關係把峰位置翻譯成晶格常數：

$$ d_{hkl} = \frac{a}{\sqrt{h^2+k^2+l^2}} \quad \text{(cubic d-spacing)} $$

結構因子決定哪些峰出現、強度多大，基元內原子的相位差在此匯總：

$$ F_{hkl} = \sum_j f_j \exp\left[2\pi i (hx_j + ky_j + lz_j)\right] \quad \text{(structure factor)} $$

德拜—瓦勒因子描述熱振動對高角峰強度的衰減（Debye 1913）：

$$ I = I_0 \exp\left(-2B\frac{\sin^2\theta}{\lambda^2}\right), \quad B = 8\pi^2\langle u^2\rangle \quad \text{(Debye-Waller factor)} $$

謝樂公式由峰寬估計晶粒尺寸，寬化還包含儀器與應變貢獻須先扣除（Scherrer 1918）：

$$ D = \frac{K\lambda}{\beta\cos\theta} \quad \text{(Scherrer equation, Scherrer 1918)} $$

阿貝解析度極限給出光學與電子成像的分辨下限（Abbe 1873）：

$$ \delta = \frac{0.61\lambda}{\mathrm{NA}} \quad \text{(Abbe resolution limit)} $$

電子波長需相對論修正，300 kV 電子的波長約 1.97 皮米，遠小於原子間距，解析度實際受透鏡像差限制而非波長：

$$ \lambda = \frac{h}{\sqrt{2m_0 eV\left(1 + \frac{eV}{2m_0c^2}\right)}} \quad \text{(relativistic electron wavelength)} $$

原文列出的常數在此同樣適用：$h = 6.626 \times 10^{-34}\,\text{J·s}$，$\hbar = 1.054 \times 10^{-34}\,\text{J·s}$，$c = 2.998 \times 10^8\,\text{m/s}$；Cu Kα X 光波長 0.15406 奈米是實驗室 XRD 的工作波長，記住它能快速估計峰位：晶面間距 0.2 奈米的峰出現在 $2\theta \approx 45.3^\circ$。

## 問題 2：3 個根本分歧 Fundamental Disagreements

### 根本分歧 1：運動學 vs 動力學散射 Kinematic versus Dynamic Scattering

運動學近似假設每個光子或電子只散射一次，強度正比於結構因子平方，XRD 分析大多在此框架內成立。電子與物質作用強，在 TEM 樣品中多次散射（動力學散射）不可忽略，強度隨厚度的振盪（Pendellösung）與禁戒反射的出現都是其標誌。分歧的實務後果是：電子繞射圖適合定晶格與取向，卻難以直接定量原子位置；近年進動電子繞射（precession electron diffraction）與三維電子繞射試圖把動力學效應平均掉，向運動學極限靠攏。Cowley 1957 與後續的動力學理論工作為定量電子顯微學奠基，爭論焦點在於模型需要多精確才足以支撐結構宣稱。

Kinematic theory suffices for most X-ray work; electrons scatter too strongly and demand dynamical theory. Whether precession and 3D electron diffraction truly restore kinematic intensities remains actively debated, with direct consequences for structure solution from nanocrystals.

### 根本分歧 2：平均結構 vs 局部結構的本體論 Average versus Local Structure

傳統晶體學以平均週期結構為材料的「真實結構」，無序被當作擾動。總散射與對分佈函數（pair distribution function, PDF）陣營主張，許多功能材料——鐵電體、電池電極、非晶與奈米材料——的性質由局部偏離決定，平均結構反而是誤導的簡化。兩方最強論點分別是：平均結構有嚴格的對稱性語言與成熟的精修工具；局部結構才與功能性質因果相連。實務上兩者並用：Rietveld 1969 的全譜精修給平均結構，PDF 給原子對距離分佈，TEM 給空間分佈，三者拼出完整圖像。

Is the average crystal structure the material, or a convenient fiction? Functional properties often live in local deviations that Bragg analysis averages away. The modern consensus uses Rietveld refinement, PDF analysis, and imaging together rather than choosing one ontology.

### 根本分歧 3：輻射損傷與原位觀測的真實性 Beam Damage and In-situ Realism

電子束與 X 光都會損傷樣品：輻解（radiolysis）打斷化學鍵、敲出原子、加熱與充電。原位（in-situ）加熱、通電、充放電觀測宣稱看見真實工作狀態，批評者指出束流本身改變了化學與動力學，觀察到的可能是束流驅動的假象。低劑量成像與直接電子探測器大幅降低所需劑量，冷凍電鏡（cryo-EM）正是靠此突破生物大分子結構；但「劑量低到不影響」需要逐系統證明，不能假設。Crewe 1970 發展的掃描穿透式電子顯微鏡（STEM）與環形暗場成像提高了訊號效率，劑量效率至今仍是方法學前沿。

The beam is both probe and perturbation. In-situ observations must prove the beam is not driving the phenomenon, through dose-series controls and beam-blanked comparisons. Dose efficiency, not just resolution, is the frontier metric.

## 問題 3：深度理解 10 問 Ten Questions for Deep Understanding

1. 為什麼粉末 XRD 圖案是一維的，而單晶繞射是三維倒晶格的截面？Why is a powder pattern one-dimensional while single-crystal diffraction samples a 3D reciprocal lattice?
2. 系統消光如何由結構因子推出？面心立方為何只出現 h,k,l 全奇或全偶的峰？How do systematic absences follow from the structure factor, e.g. fcc selection rules?
3. 峰寬同時包含晶粒尺寸、微應變與儀器寬化，如何用 Williamson-Hall 圖分離？How does a Williamson-Hall plot separate size and strain broadening?
4. TEM 明場與暗場像的對比來源有何不同？位錯為何在某些衍射向量下不可見？What creates bright- and dark-field contrast, and why do dislocations vanish for certain g vectors?
5. 電子繞射圖中禁戒斑點出現，可能是動力學散射還是新相？如何判別？Are forbidden electron-diffraction spots dynamical scattering or a new phase, and how do you tell?
6. Rietveld 精修的 R 因子很低是否保證結構正確？哪些錯誤模型也能給低 R？Does a low Rietveld R-factor guarantee a correct structure?
7. 為什麼中子繞射能定氫位置而 X 光困難？兩者的散射因子隨角度變化有何不同？Why can neutrons locate hydrogen where X-rays struggle?
8. STEM 高角環形暗場（HAADF）像的強度約正比於原子序平方，這如何用於成分判讀？How does Z-contrast in HAADF-STEM identify atomic columns?
9. 擇優取向如何扭曲粉末峰強度？用什麼制樣或模型修正？How does preferred orientation distort powder intensities, and how is it corrected?
10. 你的樣品在電子束下每秒接受多少劑量？如何證明觀察到的變化不是束流造成的？What dose does your specimen receive, and how do you prove the beam is not causing the change?


## Deep Dive 1：X 光繞射基礎 X-ray Diffraction Foundations

實驗室 XRD 的典型配置是 Cu 靶 X 光管、布拉格—布倫塔諾（Bragg-Brentano）聚焦幾何與一維或二維探測器。粉末樣品中無數隨機取向的晶粒，總有晶粒滿足每個晶面族的布拉格條件，於是三維倒晶格被壓縮成強度對 $2\theta$ 的一維譜。峰位給晶面間距，經指標化（indexing）定出晶胞與對稱性；峰強給結構因子與相含量；峰寬給晶粒尺寸與微應變。定性相鑑定靠與資料庫（ICDD PDF 卡）比對峰位與相對強度，定量相分析則用 Rietveld 全譜精修或參考強度比法。

儀器寬化必須先用標準樣品（如 LaB6 或矽粉）量測並扣除，否則謝樂公式會低估晶粒尺寸。樣品位移、透明度與零點偏移會系統性移動峰位，精確晶格常數測量要用內標或外標校正，並在高角區取峰，因為 $\Delta d/d = -\cot\theta\,\Delta\theta$，高角時同樣的角度誤差造成的間距誤差小得多。薄膜樣品用掠入射（grazing incidence）提高表面靈敏度，殘餘應力用 $\sin^2\psi$ 法由峰位隨傾角的變化求得。

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Indexing | 指標化 | Assigning hkl to each peak | 為每峰指定密勒指數 |
| Rietveld refinement | 全譜精修 | Fitting whole pattern with a model | 用結構模型擬合全譜 |
| Preferred orientation | 擇優取向 | Non-random crystallite alignment | 晶粒非隨機排列 |
| Grazing incidence | 掠入射 | Surface-sensitive geometry | 表面靈敏的幾何配置 |

晶格常數誤差傳播說明為何高角峰更值錢：

$$ \frac{\Delta d}{d} = -\cot\theta \, \Delta\theta \quad \text{(peak-position error propagation)} $$

```mermaid
graph TD
    A[粉末樣品 Powder sample] --> B[XRD 掃描 Scan]
    B --> C[峰位指標化 Index peaks]
    C --> D[相鑑定 Phase identification]
    D --> E[Rietveld 精修 Refinement]
    E --> F{殘差可接受? Residuals acceptable?}
    F -->|否 No| G[檢查織構與第二相 Texture or second phase]
    G --> E
    F -->|是 Yes| H[晶格常數與相含量 Lattice and phase fractions]
```

## Deep Dive 2：電子顯微鏡與電子繞射 Electron Microscopy and Diffraction

TEM 把加速至 200–300 kV 的電子束穿過薄樣品，物鏡同時形成像與繞射圖，兩者由中間鏡選擇投影到螢幕。選區電子繞射（SAED）用光圈選定微米級區域，得到該晶粒的倒晶格截面，斑點間距與夾角定出晶帶軸與取向；菊池線（Kikuchi lines）則給出精確取向與應變資訊。高分辨 TEM（HRTEM）的晶格條紋像是多束干涉的結果，條紋間距對應晶面間距，但對比隨離焦與厚度劇烈變化，解讀必須與影像模擬對照，不能把條紋直接當原子位置。

STEM 把電子束聚焦成原子尺度探針逐點掃描，環形暗場探測器收集高角散射電子形成 Z 對比像，原子柱亮度約隨原子序平方增加，重原子柱一目了然。配合電子能量損失譜（EELS）與能量色散 X 光譜（EDS），同一個掃描同時給結構、成分與化合價資訊。球差校正器把探針縮小到 0.1 奈米以下，使單原子成像與定位成為常規，但劑量與損傷隨之成為主要限制。Williams 2009 的教科書系統整理了這些方法的物理與實務，是本課程的主要參考。

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Selected-area diffraction | 選區繞射 | Diffraction from a chosen region | 選定區域的繞射圖 |
| Lattice fringes | 晶格條紋 | Interference image of crystal planes | 晶面干涉形成的條紋像 |
| Z-contrast | 原子序對比 | Intensity scaling with atomic number | 強度隨原子序增加 |
| Spherical aberration | 球面像差 | Lens focusing error vs angle | 透鏡隨角度的聚焦誤差 |

位錯不可見判準是衍射對比分析的核心工具，用兩個不同衍射向量即可定出柏格斯向量：

$$ \mathbf{g} \cdot \mathbf{b} = 0 \quad \text{(dislocation invisibility criterion)} $$

```mermaid
graph TD
    A[薄樣品 Thin specimen] --> B[TEM 成像 Imaging]
    A --> C[選區繞射 SAED]
    B --> D[明場與暗場 Bright and dark field]
    C --> E[取向與晶帶軸 Orientation]
    D --> F[缺陷分析 Defect analysis]
    E --> F
    F --> G[與 XRD 平均結構對照 Compare with XRD average]
```

## Deep Dive 3：光譜學的互補角色 Spectroscopy as Complement

繞射與成像告訴我們原子在哪裡，光譜學告訴我們原子是什麼、處於什麼化學與電子狀態。EDS 量測特徵 X 光能量定元素種類與含量，空間解析度在 STEM 中可達原子級；EELS 量測電子損失的能量，近邊結構（ELNES）反映化合價與配位，低損失區給電漿子與帶隙資訊。X 光光電子能譜（XPS）量測表面幾奈米的化學位移，拉曼光譜以聲子模式指紋辨識相與應變，X 光吸收譜（XAS）的精細結構給局部配位環境——即使樣品非晶也能用，正好補繞射之短。

選擇光譜方法時要考慮探測深度、空間解析度與定量可靠性：EDS 定量受吸收與螢光修正影響，輕元素困難；EELS 對輕元素靈敏但需要薄樣品與多重散射去除；XPS 表面靈敏意味著污染層會主導訊號。專家把光譜結果與結構模型放在一起自洽檢查：繞射說是某相，成分與化合價就必須與該相的化學計量相容，否則模型有誤。

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| EDS | 能量色散譜 | Characteristic X-ray energies | 特徵 X 光能量定元素 |
| EELS | 電子能量損失譜 | Energy lost by transmitted electrons | 穿透電子損失的能量 |
| XPS | 光電子能譜 | Surface chemical shifts | 表面化學位移 |
| Raman spectroscopy | 拉曼光譜 | Phonon-mode fingerprint | 聲子模式指紋 |

莫斯利定律把特徵 X 光頻率與原子序連起來，是 EDS 元素鑑定的物理基礎（Moseley 1913）：

$$ \sqrt{\nu} \propto (Z - 1) \quad \text{(Moseley law, Moseley 1913)} $$

```mermaid
graph TD
    A[未知特徵 Unknown feature] --> B[成像定位 Locate by imaging]
    B --> C[EDS 成分 Composition]
    B --> D[EELS 化合價 Valence]
    C --> E{與結構模型相容? Consistent with model?}
    D --> E
    E -->|否 No| F[修正相鑑定 Revise phase ID]
    E -->|是 Yes| G[完整表徵 Complete characterisation]
```

## Deep Dive 4：先進方法與同步輻射 Advanced Methods and Synchrotrons

同步輻射光源提供高亮度、可調波長的 X 光，開啟實驗室光源做不到的測量：高解析粉末繞射分辨近重疊峰、異常散射利用吸收邊附近散射因子變化分辨相鄰元素、總散射 PDF 分析局部結構、X 光成像與斷層掃描（tomography）非破壞地看三維內部結構、以及毫秒級時間分辨的原位反應追蹤。中子源則提供磁結構與輕元素位置的獨特資訊。這些大科學裝置的機時需要提案競爭，寫好科學問題與可行性估計本身就是研究訓練的一部分。

相干繞射成像（coherent diffractive imaging, CDI）與疊層成像（ptychography）把相位重建演算法推向極限，不用透鏡也能得到奈米解析度的像，避免了透鏡像差與效率限制；X 光自由電子雷射（XFEL）的超短脈衝甚至能在樣品被輻射摧毀前完成繞射測量（diffraction before destruction），使單顆病毒與奈米晶的結構解析成為可能。方法學的前沿共同主題是：用演算法與劑量效率換取過去被硬體限制的資訊。

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Anomalous scattering | 異常散射 | Contrast near absorption edges | 吸收邊附近的對比變化 |
| Pair distribution function | 對分佈函數 | Atom-pair distance histogram | 原子對距離分佈 |
| Ptychography | 疊層成像 | Scanning coherent diffraction | 掃描式相干繞射成像 |
| Tomography | 斷層掃描 | 3D reconstruction from projections | 由投影重建三維結構 |

PDF 是總散射結構因子的傅立葉變換，峰位即原子對距離：

$$ G(r) = \frac{2}{\pi}\int_0^{\infty} Q\,[S(Q)-1]\sin(Qr)\,dQ \quad \text{(pair distribution function)} $$

```mermaid
graph TD
    A[科學問題 Science question] --> B{實驗室光源足夠? Lab source enough?}
    B -->|是 Yes| C[實驗室 XRD 與 TEM]
    B -->|否 No| D[同步輻射或中子提案 Beamtime proposal]
    D --> E[高解析或原位測量 Advanced measurement]
    C --> F[結構模型 Structural model]
    E --> F
```

## Deep Dive 5：表徵策略與常見陷阱 Characterisation Strategy and Pitfalls

完整的表徵策略從問題倒推：要定相含量用 XRD 定量分析，要看缺陷分佈用 TEM，要定界面化學用 STEM-EDS/EELS，要測殘餘應力用 XRD 的 $\sin^2\psi$ 法或中子繞射，要追蹤反應過程用原位方法。順序上先非破壞後破壞、先平均後局部、先低倍後高倍，避免在還沒看全景時就鑽進局部細節，也避免制樣破壞了後續測量需要的狀態。每一步都要問：這個測量的偵測限是多少？陰性結果排除了什麼？

常見陷阱包括：把 Kβ 峰或鎢污染峰誤認為新相、把擇優取向造成的強度異常誤判為結構變化、把 FIB 非晶層誤認為界面相、把電子束還原的金屬顆粒誤認為析出相、以及用謝樂公式時忘記扣除儀器寬化與應變寬化。防禦方法是對照實驗與多方法交叉驗證，這正是核心心智模型三與五的實務化。Guinier 1939 發展的小角 X 光散射（SAXS）提醒我們，奈米尺度結構在小角度留下訊號，漏看小角區等於漏掉一整個尺度的資訊。

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Detection limit | 偵測限 | Smallest detectable amount | 可偵測的最小含量 |
| Artefact | 假象 | Feature created by measurement | 測量造成的假特徵 |
| Small-angle scattering | 小角散射 | Nanometre-scale structure signal | 奈米尺度結構訊號 |
| Cross-validation | 交叉驗證 | Independent methods agreeing | 獨立方法互相印證 |

小角散射的散射向量與尺度關係說明角度與長度的倒數對應：

$$ q = \frac{4\pi\sin\theta}{\lambda}, \quad L \sim \frac{2\pi}{q} \quad \text{(scattering vector and length scale)} $$

```mermaid
graph TD
    A[問題定義 Define question] --> B[非破壞平均測量 Non-destructive average]
    B --> C[局部成像 Local imaging]
    C --> D[成分與化合價 Chemistry]
    D --> E{三者自洽? Mutually consistent?}
    E -->|否 No| F[查假象與偵測限 Artefacts and limits]
    F --> B
    E -->|是 Yes| G[結論與不確定度 Conclusion with uncertainty]
```


## 詳解與自測 Worked Solutions

### 詳解 1：粉末圖案為何一維 Why Powder Patterns Are 1D

粉末中晶粒取向隨機分佈，每個晶面族的倒晶格點被旋轉平均成球殼，探測器只記錄散射角大小，於是三維資訊壓縮成強度對 $2\theta$ 的一維譜。代價是峰重疊與取向資訊喪失，收益是統計平均與制樣簡單。單晶繞射保留三維倒晶格，資訊完整但需要合適單晶。理解這個壓縮過程，就能理解粉末指標化的困難：重疊峰要靠全譜擬合分解，低對稱晶系峰密如林，指標化需要系統搜尋演算法。

Random orientations average the 3D reciprocal lattice into shells; the detector records only scattering angle. Powder diffraction trades information for statistics and simplicity.

### 詳解 2：系統消光與結構因子 Systematic Absences

面心立方基元原子位於 (0,0,0)、(0,½,½)、(½,0,½)、(½,½,0)，結構因子 $F = f[1 + e^{\pi i(k+l)} + e^{\pi i(h+l)} + e^{\pi i(h+k)}]$。當 h,k,l 全奇或全偶時各指數項皆為 +1，$F = 4f$；混合奇偶時正負相消，$F = 0$，峰系統性缺席。消光規律因此是晶格中心化與滑移面、螺旋軸等對稱元素的指紋，指標化後先看消光定空間群，再談原子位置。體心立方的條件則是 h+k+l 為偶數，同理可推。

Selection rules are fingerprints of centring and symmetry elements. Deriving fcc absences from the structure factor shows why missing peaks carry as much information as present ones.

### 詳解 3：Williamson-Hall 分離尺寸與應變 Size-Strain Separation

尺寸寬化 $\beta_D = K\lambda/(D\cos\theta)$ 隨 $1/\cos\theta$ 變化，應變寬化 $\beta_\varepsilon = 4\varepsilon\tan\theta$ 隨 $\tan\theta$ 變化，角度依賴不同。把 $\beta\cos\theta$ 對 $\sin\theta$ 作圖，截距給尺寸、斜率給微應變，前提是先扣除儀器寬化且寬化近似可加（或用平方和，視峰形而定）。若數據點散亂不成直線，說明寬化有各向異性——不同晶向的晶粒尺寸或應變不同——需要更進階的各向異性模型而非硬套直線。

Size and strain broadening have different angular dependence; the Williamson-Hall plot separates them by intercept and slope, after instrumental broadening is removed.

### 詳解 4：明暗場對比與位錯不可見 Bright/Dark Field and Invisibility

明場像用直射束成像，滿足布拉格條件的區域因繞射掉強度而變暗；暗場像選一支繞射束成像，只有對該反射有貢獻的區域發亮，適合看特定取向晶粒或析出相。位錯的應變場使周圍晶面彎曲，局部滿足布拉格條件而產生對比；當衍射向量 $\mathbf{g}$ 與柏格斯向量 $\mathbf{b}$ 垂直（$\mathbf{g}\cdot\mathbf{b}=0$）且為螺位錯時對比消失。用兩個不同的 $\mathbf{g}$ 觀察同一位錯的出現與消失，即可解出 $\mathbf{b}$ 的方向，這是缺陷分析的標準流程。

Dark-field imaging selects one diffracted beam to light up specific grains or precipitates. The $\mathbf{g}\cdot\mathbf{b}=0$ invisibility criterion, applied with two reflections, determines the Burgers vector.

### 詳解 5：禁戒斑點的判別 Forbidden Spots

電子多次散射可使兩個允許反射的向量和落在禁戒位置，產生禁戒斑點，傾斜樣品改變激發條件時其強度劇烈變化；真正的新相斑點則隨傾斜按自身倒晶格規律移動，且常伴隨成像上的對應區域。判別方法包括傾斜系列、進動繞射抑制動力學效應、以及暗場像看禁戒斑點來自哪個區域。若禁戒斑點的暗場像點亮整個晶粒，多半是動力學效應；若只點亮局部析出相，則支持新相解釋。

Forbidden spots from double diffraction change violently on tilting; spots from a real second phase follow their own reciprocal lattice and light up a localised region in dark field.

### 詳解 6：R 因子低不等於結構對 Low R-factor Pitfalls

R 因子衡量計算譜與觀測譜的吻合度，背景、峰形與織構參數都能壓低 R 而不改善結構；錯誤的原子佔據率可與熱參數互相補償給出同樣好的擬合。判斷結構可信度要看：化學合理性（鍵長、鍵角、價態平衡）、參數誤差與相關性、殘差圖是否有系統結構、以及與成分分析等獨立證據是否相容。Rietveld 1969 的方法本身中立，濫用來自把擬合優度當真理指標。報告精修時應同時給出 $R_{wp}$、$R_{exp}$ 與擬合優度 $\chi^2$，並附殘差圖。

Profile parameters can absorb structural errors and still yield low R-factors. Chemical plausibility, parameter correlations, residual structure, and independent composition data decide credibility.

### 詳解 7：中子與 X 光的散射差異 Neutron versus X-ray Scattering

X 光散射因子約正比於原子序且隨角度衰減（電子雲有大小），氫只有一個電子，訊號淹沒在重原子旁。中子散射長度與原子序無單調關係，氫（負散射長度）與氘對比強烈，且原子核近乎點散射，散射長度不隨角度衰減，高角數據同樣可用。代價是中子源通量低、需要大樣品與長測量時間。磁結構方面，中子磁矩與樣品磁矩作用，磁峰直接給出磁有序，這是 X 光難以替代的。

X-ray form factors scale with atomic number and fall with angle; neutron scattering lengths do not, making hydrogen visible and magnetic structures accessible, at the cost of flux and sample size.

### 詳解 8：HAADF Z 對比判讀 Z-contrast Interpretation

高角環形暗場收集盧瑟福散射電子，強度約正比於 $Z^{1.7\text{–}2}$，重原子柱明顯亮於輕原子柱，適合看界面偏析、單原子催化劑與異質結構的原子排布。定量判讀要考慮厚度效應與通道效應（channeling），強度模擬對照不可或缺。輕元素柱（如氧）在重元素基體中幾乎不可見，需要環形明場（ABF）或積分差分相位對比（iDPC）補足。Crewe 1970 的 STEM 概念加上球差校正，使 Z 對比成為原子級表徵的日常工具。

HAADF intensity scales roughly as $Z^2$, spotlighting heavy atomic columns. Thickness and channeling effects demand simulation-backed interpretation, and light columns need complementary ABF or iDPC imaging.

### 詳解 9：擇優取向的修正 Preferred Orientation Correction

壓片制樣的片狀或針狀晶粒會擇優排列，使某些峰強異常增強、其他減弱，定量相分析與結構精修隨之偏倚。制樣對策包括側裝、噴霧乾燥造粒、毛細管透射幾何與樣品旋轉；模型對策是在精修中加入 March-Dollase 或球諧函數織構模型。但模型修正不能挽救極端織構，且織構參數與結構參數相關會放大誤差。判斷織構存在的方法是比較不同制樣方式的相對強度，或做極圖（pole figure）測量——若材料本身是織構材料（如軋製板材），織構就是要測的量而非要消除的誤差。

Preferred orientation distorts intensities and biases quantitative analysis. Fix it by preparation where possible, model it where necessary, and measure it directly when texture is the property of interest.

### 詳解 10：劑量與束流假象 Dose and Beam Artefacts

先估計劑量率：束流電流、探針尺寸與掃描時間給出每平方埃的電子數，與材料已知損傷閾值比較。證明觀察非束流造成的對照包括：劑量系列（降低劑量看效應是否消失或減慢）、束流遮斷對照（只在記錄時照射）、改變電壓分辨輻解與敲出機制、以及與非束流方法（如 XRD、光學）交叉驗證。原位實驗報告必須寫明劑量率，否則結果無法評估。低劑量技術與直接電子探測器把可用劑量壓低一至兩個數量級，是近年方法學進步的核心。

Report the dose rate, run dose-series and beam-blanked controls, and cross-check with a non-beam method. An in-situ observation without dose accounting cannot be evaluated.

## 參考文獻 References

| Scholar | Year | Contribution to this course |
|---|---|---|
| Abbe 1873 | 1873 | Imaging theory and resolution limit |
| Laue 1912 | 1912 | X-ray diffraction by crystals |
| Bragg 1913 | 1913 | Bragg law and crystal structure determination |
| Debye 1913 | 1913 | Thermal vibration effect on diffraction intensity |
| Moseley 1913 | 1913 | Characteristic X-ray law for element identification |
| Scherrer 1918 | 1918 | Peak broadening and crystallite size |
| Patterson 1934 | 1934 | Patterson function for phase problem |
| Guinier 1939 | 1939 | Small-angle X-ray scattering |
| Cowley 1957 | 1957 | Dynamical electron diffraction theory |
| Rietveld 1969 | 1969 | Whole-pattern profile refinement |
| Crewe 1970 | 1970 | Scanning transmission electron microscopy |
| Williams 2009 | 2009 | Transmission electron microscopy textbook synthesis |

## 深度總結 Deep Insights Summary

1. **倒空間思維** — 峰位、強度、寬度、消光分別編碼幾何、基元、相干長度與對稱性。Positions, intensities, widths, and absences encode geometry, basis, coherence, and symmetry.
2. **相位問題** — 結構是推斷而非拍照，可信度取決於相位來源與驗證。Structure is inference; ask how phases were obtained.
3. **平均與局部** — XRD、TEM、光譜交叉驗證，不一致之處常是發現所在。Disagreement between probes is often the discovery.
4. **制樣即測量** — 假象防禦與對照實驗是表徵工作的核心紀律。Artefact defence is core discipline.
5. **劑量效率** — 現代方法學前沿是用更少劑量換更多資訊。The frontier is information per unit dose.

**自學建議 Study advice**：先用已知樣品（如矽粉、鋁箔）把 XRD 指標化與 TEM 選區繞射各做一遍完整流程，再碰未知樣品；每張繞射圖都親手量測斑點間距與夾角並與計算對照；精修軟體的每個參數都要知道物理意義才釋放擬合；表徵報告寫明偵測限與劑量。工具方面熟悉 GSAS-II 或 FullProf 做精修、DigitalMicrograph 或 ImageJ 處理影像、Python 做數據分析與模擬對照。
