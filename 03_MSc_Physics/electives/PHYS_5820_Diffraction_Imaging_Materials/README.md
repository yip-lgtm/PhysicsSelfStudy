# PHYS 5820 Diffraction and Imaging of Materials 材料繞射與成像
> **HKUST PHYS_5820_Diffraction_Imaging_Materials | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 課程定位 Course Positioning

材料物理的核心問題是：原子如何排列、缺陷如何分佈、界面與奈米結構長什麼樣子？繞射（diffraction）與成像（imaging）是回答這些問題的兩隻眼睛。繞射用波與週期結構的干涉，把實空間的晶格翻譯成倒空間（reciprocal space）的圖案，給出晶格常數、對稱性、織構、應變與晶粒尺寸的統計平均資訊；成像則直接把局部結構放大呈現，看見位錯、晶界、析出相與表面形貌。原文保留的三個關鍵詞是 XRD（X 光繞射）、TEM（穿透式電子顯微鏡）與 Spectroscopy（光譜學），正好對應「平均結構、局部結構、化學與電子結構」的互補三角。

The core question of materials physics is: how are atoms arranged, how are defects distributed, and what do interfaces and nanostructures look like? Diffraction and imaging are the two eyes for answering these questions. Diffraction uses the interference of waves with periodic structures to translate the lattice in real space into a pattern in reciprocal space, giving statistically averaged information on lattice constants, symmetry, texture, strain and grain size; imaging, by contrast, directly presents local structure magnified, revealing dislocations, grain boundaries, precipitates and surface morphology. The three key terms retained from the original text are XRD (X-ray diffraction), TEM (transmission electron microscopy) and Spectroscopy, corresponding exactly to the complementary triangle of “average structure, local structure, and chemical and electronic structure”.

探測波的選擇決定了能看見什麼。X 光波長約 0.1 奈米，與原子間距同量級，穿透力強，適合體相平均；電子波長更短且與物質作用強，適合薄樣品的局部繞射與原子級成像，但多重散射使定量分析複雜；中子與原子核及磁矩作用，能分辨輕元素與磁結構，卻需要反應爐或散裂源。理解每種探針的散射機制、穿透深度與損傷效應，是選擇表徵方法的起點，也是本課程反覆練習的判斷。

The choice of probe wave determines what can be seen. The X-ray wavelength is about 0.1 nanometres, of the same order as interatomic spacing; X-rays penetrate strongly and are suited to bulk averaging. The electron wavelength is even shorter and electrons interact strongly with matter, suiting them to local diffraction and atomic-level imaging of thin specimens, but multiple scattering makes quantitative analysis complicated. Neutrons interact with atomic nuclei and magnetic moments and can distinguish light elements and magnetic structures, but require a reactor or spallation source. Understanding each probe's scattering mechanism, penetration depth and damage effects is the starting point for choosing a characterisation method, and is also the judgement practised repeatedly in this course.

## 問題 1：5 個核心心智模型 Core Mental Models

### 核心心智模型 1：倒空間是實空間的傅立葉像 Reciprocal Space Is the Fourier Image

繞射圖案本質上是散射密度分佈的傅立葉變換。實空間中週期越大的結構，在倒空間中圖案越密；晶格的平移對稱性把連續的傅立葉變換壓縮成離散的布拉格峰。專家看見繞射圖時，腦中自動做逆變換：峰的位置給晶格幾何，峰的強度給基元內原子位置，峰的寬度給相干長度與微應變，峰的缺席給對稱性約束。Laue 1912 用 X 光照射硫酸銅晶體得到斑點圖，證明了 X 光的波動性與晶體的週期性，倒空間思維自此成為材料科學的母語。

A diffraction pattern is in essence the Fourier transform of the scattering-density distribution. The larger the period of a structure in real space, the denser its pattern in reciprocal space; the translational symmetry of the lattice compresses the continuous Fourier transform into discrete Bragg peaks. When experts see a diffraction pattern, they automatically perform the inverse transform in their heads: peak positions give lattice geometry, peak intensities give the atomic positions within the basis, peak widths give coherence length and microstrain, and the absence of peaks gives symmetry constraints. Laue 1912 used X-rays to irradiate a copper sulfate crystal and obtained a spot pattern, proving both the wave nature of X-rays and the periodicity of crystals; reciprocal-space thinking has since become the mother tongue of materials science.

### 核心心智模型 2：相位問題 Phase Problem

探測器記錄的是強度，即振幅的平方，相位資訊遺失。沒有相位就無法直接逆傅立葉變換得到電子密度，這是晶體學的相位問題。解決方法包括 Patterson 1934 的帕特森函數（用強度做傅立葉變換得到原子間向量圖）、重原子法、直接法利用強度間的統計關係推相位，以及近年用迭代演算法的相位重建（phase retrieval）。理解相位問題，才能理解為什麼結構解析是推斷而非拍照，也才能判斷一個已發表結構的可信度。

What the detector records is intensity, that is, the square of the amplitude; phase information is lost. Without phases one cannot directly inverse-Fourier-transform to obtain the electron density; this is the phase problem in crystallography. Solutions include Patterson 1934's Patterson function (Fourier-transforming the intensities to obtain a map of interatomic vectors), heavy-atom methods, direct methods that use statistical relations among intensities to infer phases, and in recent years phase retrieval using iterative algorithms. Only by understanding the phase problem can one understand why structure determination is inference rather than photography, and judge the credibility of a published structure.

### 核心心智模型 3：平均與局部互補 Average versus Local Structure

XRD 給的是億萬個晶胞的平均，TEM 給的是幾十奈米區域的局部圖像。平均結構可能掩蓋局部偏離：平均上是立方對稱的材料，局部可能有極性奈米區；平均晶格常數相同，缺陷分佈卻天差地遠。專家會交叉驗證：繞射說是單相，成像卻看見第二相析出，說明第二相含量低於繞射偵測限（約百分之一量級）但對性質可能至關重要。反之，成像看見的奇特結構若在繞射中毫無痕跡，要懷疑它是制樣假象（artefact）。

XRD gives the average over hundreds of millions of unit cells, while TEM gives a local image of a region tens of nanometres across. The average structure may conceal local deviations: a material that is cubic on average may locally contain polar nanoregions; average lattice constants may be identical while defect distributions differ enormously. Experts cross-check: if diffraction says single-phase but imaging sees a second-phase precipitate, that means the second phase is below the diffraction detection limit (of the order of one percent) yet may be crucial to the properties. Conversely, if a strange structure seen in imaging leaves no trace in diffraction, one should suspect it is a specimen-preparation artefact.

### 核心心智模型 4：解析度與對比的權衡 Resolution and Contrast Trade-off

成像品質由解析度（能分辨多近的兩點）與對比（特徵與背景的差異）共同決定，兩者常互相牽制。提高電子顯微鏡加速電壓縮短波長、改善解析度，卻增加敲出損傷（knock-on damage）；縮小物鏡光圈提高對比，卻因繞射效應降低解析度。Abbe 1873 的成像理論指出，顯微鏡解析度受限於收集繞射級次的能力：光圈截斷高角散射，等於丟掉高空間頻率資訊。專家調儀器時心中有這條權衡曲線，知道每個旋鈕在交換什麼。

Imaging quality is determined jointly by resolution (how close two points can be and still be distinguished) and contrast (the difference between a feature and the background), and the two often constrain each other. Raising the accelerating voltage of an electron microscope shortens the wavelength and improves resolution, but increases knock-on damage; reducing the objective aperture raises contrast, but lowers resolution through diffraction effects. Abbe 1873's imaging theory points out that microscope resolution is limited by the ability to collect diffraction orders: an aperture truncating high-angle scattering is equivalent to discarding high-spatial-frequency information. When experts adjust an instrument they hold this trade-off curve in mind and know what each knob is exchanging.

### 核心心智模型 5：制樣即測量的一半 Sample Preparation Is Half the Measurement

TEM 樣品要薄到電子能穿透（通常小於 100 奈米），離子研磨、聚焦離子束（FIB）切割都會引入非晶層、注入離子與應力鬆弛；XRD 粉末樣品的擇優取向（preferred orientation）會扭曲峰強度比；拋光引入的表面應變層會污染殘餘應力測量。專家對「看見的結構是材料本來的，還是制樣造成的」保持警覺，並用改變制樣方法、比較不同厚度、或用非破壞性方法交叉檢查來排除假象。

A TEM specimen must be thin enough for electrons to pass through (usually less than 100 nanometres), and ion milling and focused-ion-beam (FIB) cutting both introduce amorphous layers, implanted ions and stress relaxation; preferred orientation in an XRD powder specimen distorts peak-intensity ratios; and the surface strained layer introduced by polishing contaminates residual-stress measurements. Experts stay alert to “whether the structure seen is the material's own or was created by specimen preparation”, and exclude artefacts by changing the preparation method, comparing different thicknesses, or cross-checking with non-destructive methods.

## 關鍵方程 Key Equations

布拉格定律是繞射的起點，相鄰晶面反射波的光程差為波長整數倍時建設性干涉（Bragg 1913）：

Bragg's law is the starting point of diffraction: constructive interference occurs when the path difference between waves reflected from adjacent crystal planes is an integer multiple of the wavelength (Bragg 1913):

$$ 2d\sin\theta = n\lambda \quad \text{(Bragg law, Bragg 1913)} $$

立方晶系晶面間距與密勒指數的關係把峰位置翻譯成晶格常數：

The relation between interplanar spacing and Miller indices in the cubic system translates peak positions into the lattice constant:

$$ d_{hkl} = \frac{a}{\sqrt{h^2+k^2+l^2}} \quad \text{(cubic d-spacing)} $$

結構因子決定哪些峰出現、強度多大，基元內原子的相位差在此匯總：

The structure factor determines which peaks appear and how strong they are; the phase differences of the atoms within the basis are summed here:

$$ F_{hkl} = \sum_j f_j \exp\left[2\pi i (hx_j + ky_j + lz_j)\right] \quad \text{(structure factor)} $$

德拜—瓦勒因子描述熱振動對高角峰強度的衰減（Debye 1913）：

The Debye–Waller factor describes the attenuation of high-angle peak intensities by thermal vibration (Debye 1913):

$$ I = I_0 \exp\left(-2B\frac{\sin^2\theta}{\lambda^2}\right), \quad B = 8\pi^2\langle u^2\rangle \quad \text{(Debye-Waller factor)} $$

謝樂公式由峰寬估計晶粒尺寸，寬化還包含儀器與應變貢獻須先扣除（Scherrer 1918）：

The Scherrer formula estimates crystallite size from peak width; the broadening also contains instrumental and strain contributions, which must first be subtracted (Scherrer 1918):

$$ D = \frac{K\lambda}{\beta\cos\theta} \quad \text{(Scherrer equation, Scherrer 1918)} $$

阿貝解析度極限給出光學與電子成像的分辨下限（Abbe 1873）：

The Abbe resolution limit gives the lower bound on resolution for optical and electron imaging (Abbe 1873):

$$ \delta = \frac{0.61\lambda}{\mathrm{NA}} \quad \text{(Abbe resolution limit)} $$

電子波長需相對論修正，300 kV 電子的波長約 1.97 皮米，遠小於原子間距，解析度實際受透鏡像差限制而非波長：

The electron wavelength requires a relativistic correction; the wavelength of 300 kV electrons is about 1.97 picometres, far smaller than interatomic spacing, so resolution is in practice limited by lens aberrations rather than wavelength:

$$ \lambda = \frac{h}{\sqrt{2m_0 eV\left(1 + \frac{eV}{2m_0c^2}\right)}} \quad \text{(relativistic electron wavelength)} $$

原文列出的常數在此同樣適用：$h = 6.626 \times 10^{-34}\,\text{J·s}$，$\hbar = 1.054 \times 10^{-34}\,\text{J·s}$，$c = 2.998 \times 10^8\,\text{m/s}$；Cu Kα X 光波長 0.15406 奈米是實驗室 XRD 的工作波長，記住它能快速估計峰位：晶面間距 0.2 奈米的峰出現在 $2\theta \approx 45.3^\circ$。

The constants listed in the original text apply here as well: $h = 6.626 \times 10^{-34}\,\text{J·s}$, $\hbar = 1.054 \times 10^{-34}\,\text{J·s}$, $c = 2.998 \times 10^8\,\text{m/s}$; the Cu Kα X-ray wavelength of 0.15406 nanometres is the working wavelength of laboratory XRD, and remembering it allows quick estimation of peak positions: a peak with interplanar spacing 0.2 nanometres appears at $2\theta \approx 45.3^\circ$.

## 問題 2：3 個根本分歧 Fundamental Disagreements

### 根本分歧 1：運動學 vs 動力學散射 Kinematic versus Dynamic Scattering

運動學近似假設每個光子或電子只散射一次，強度正比於結構因子平方，XRD 分析大多在此框架內成立。電子與物質作用強，在 TEM 樣品中多次散射（動力學散射）不可忽略，強度隨厚度的振盪（Pendellösung）與禁戒反射的出現都是其標誌。分歧的實務後果是：電子繞射圖適合定晶格與取向，卻難以直接定量原子位置；近年進動電子繞射（precession electron diffraction）與三維電子繞射試圖把動力學效應平均掉，向運動學極限靠攏。Cowley 1957 與後續的動力學理論工作為定量電子顯微學奠基，爭論焦點在於模型需要多精確才足以支撐結構宣稱。

The kinematic approximation assumes each photon or electron scatters only once, with intensity proportional to the square of the structure factor, and most XRD analysis holds within this framework. Electrons interact strongly with matter, so multiple scattering (dynamical scattering) in a TEM specimen cannot be ignored; intensity oscillations with thickness (Pendellösung) and the appearance of forbidden reflections are its signatures. The practical consequence of the disagreement is that electron diffraction patterns are well suited to determining lattice and orientation, yet it is hard to determine atomic positions quantitatively directly from them; in recent years precession electron diffraction and three-dimensional electron diffraction have tried to average out dynamical effects and move towards the kinematic limit. Cowley 1957 and subsequent work on dynamical theory laid the foundations for quantitative electron microscopy, and the focus of debate is how precise a model must be to support a structural claim.

### 根本分歧 2：平均結構 vs 局部結構的本體論 Average versus Local Structure

傳統晶體學以平均週期結構為材料的「真實結構」，無序被當作擾動。總散射與對分佈函數（pair distribution function, PDF）陣營主張，許多功能材料——鐵電體、電池電極、非晶與奈米材料——的性質由局部偏離決定，平均結構反而是誤導的簡化。兩方最強論點分別是：平均結構有嚴格的對稱性語言與成熟的精修工具；局部結構才與功能性質因果相連。實務上兩者並用：Rietveld 1969 的全譜精修給平均結構，PDF 給原子對距離分佈，TEM 給空間分佈，三者拼出完整圖像。

Traditional crystallography treats the average periodic structure as the material's “real structure”, with disorder regarded as a perturbation. The total-scattering and pair distribution function (PDF) camp argues that the properties of many functional materials — ferroelectrics, battery electrodes, amorphous and nanomaterials — are determined by local deviations, and that the average structure is instead a misleading simplification. The strongest arguments of the two sides are respectively: the average structure has a rigorous language of symmetry and mature refinement tools; and local structure is what is causally connected to functional properties. In practice the two are used together: Rietveld 1969's whole-pattern refinement gives the average structure, PDF gives the distribution of atom-pair distances, and TEM gives the spatial distribution; the three together assemble the complete picture.

### 根本分歧 3：輻射損傷與原位觀測的真實性 Beam Damage and In-situ Realism

電子束與 X 光都會損傷樣品：輻解（radiolysis）打斷化學鍵、敲出原子、加熱與充電。原位（in-situ）加熱、通電、充放電觀測宣稱看見真實工作狀態，批評者指出束流本身改變了化學與動力學，觀察到的可能是束流驅動的假象。低劑量成像與直接電子探測器大幅降低所需劑量，冷凍電鏡（cryo-EM）正是靠此突破生物大分子結構；但「劑量低到不影響」需要逐系統證明，不能假設。Crewe 1970 發展的掃描穿透式電子顯微鏡（STEM）與環形暗場成像提高了訊號效率，劑量效率至今仍是方法學前沿。

Both electron beams and X-rays damage specimens: radiolysis breaks chemical bonds, atoms are knocked out, and there is heating and charging. In-situ heating, electrical biasing, and charge–discharge observations claim to see the real working state, but critics point out that the beam itself changes the chemistry and kinetics, so what is observed may be a beam-driven artefact. Low-dose imaging and direct electron detectors greatly reduce the required dose, and cryo-EM relied on exactly this to break through on biological macromolecular structures; but “a dose low enough to have no effect” must be proved system by system and cannot be assumed. Crewe 1970's development of the scanning transmission electron microscope (STEM) and annular dark-field imaging improved signal efficiency, and dose efficiency remains a methodological frontier to this day.

## 問題 3：深度理解 10 問 Ten Questions for Deep Understanding

1. 為什麼粉末 XRD 圖案是一維的，而單晶繞射是三維倒晶格的截面？Why is a powder XRD pattern one-dimensional, while single-crystal diffraction is a section through the three-dimensional reciprocal lattice?
2. 系統消光如何由結構因子推出？面心立方為何只出現 h,k,l 全奇或全偶的峰？How are systematic absences derived from the structure factor? Why do face-centred cubic crystals show only peaks for which h, k, l are all odd or all even?
3. 峰寬同時包含晶粒尺寸、微應變與儀器寬化，如何用 Williamson-Hall 圖分離？Peak width contains crystallite size, microstrain and instrumental broadening at the same time; how does a Williamson–Hall plot separate them?
4. TEM 明場與暗場像的對比來源有何不同？位錯為何在某些衍射向量下不可見？How do the sources of contrast in TEM bright-field and dark-field images differ? Why are dislocations invisible under certain diffraction vectors?
5. 電子繞射圖中禁戒斑點出現，可能是動力學散射還是新相？如何判別？When forbidden spots appear in an electron diffraction pattern, could they be dynamical scattering or a new phase? How can one tell?
6. Rietveld 精修的 R 因子很低是否保證結構正確？哪些錯誤模型也能給低 R？Does a low R factor in Rietveld refinement guarantee that the structure is correct? Which incorrect models can also give a low R?
7. 為什麼中子繞射能定氫位置而 X 光困難？兩者的散射因子隨角度變化有何不同？Why can neutron diffraction determine hydrogen positions while X-rays find it difficult? How do the two kinds of scattering factor differ in their variation with angle?
8. STEM 高角環形暗場（HAADF）像的強度約正比於原子序平方，這如何用於成分判讀？The intensity of a STEM high-angle annular dark-field (HAADF) image is approximately proportional to the square of the atomic number; how is this used to interpret composition?
9. 擇優取向如何扭曲粉末峰強度？用什麼制樣或模型修正？How does preferred orientation distort powder peak intensities? What specimen-preparation or modelling corrections are used?
10. 你的樣品在電子束下每秒接受多少劑量？如何證明觀察到的變化不是束流造成的？How much dose does your specimen receive per second under the electron beam? How do you prove that the observed change was not caused by the beam?


## Deep Dive 1：X 光繞射基礎 X-ray Diffraction Foundations

實驗室 XRD 的典型配置是 Cu 靶 X 光管、布拉格—布倫塔諾（Bragg-Brentano）聚焦幾何與一維或二維探測器。粉末樣品中無數隨機取向的晶粒，總有晶粒滿足每個晶面族的布拉格條件，於是三維倒晶格被壓縮成強度對 $2\theta$ 的一維譜。峰位給晶面間距，經指標化（indexing）定出晶胞與對稱性；峰強給結構因子與相含量；峰寬給晶粒尺寸與微應變。定性相鑑定靠與資料庫（ICDD PDF 卡）比對峰位與相對強度，定量相分析則用 Rietveld 全譜精修或參考強度比法。

The typical configuration of laboratory XRD is a Cu-target X-ray tube, Bragg–Brentano focusing geometry, and a one- or two-dimensional detector. Among the countless randomly oriented crystallites in a powder specimen, there are always crystallites satisfying the Bragg condition for each family of crystal planes, so the three-dimensional reciprocal lattice is compressed into a one-dimensional spectrum of intensity versus $2\theta$. Peak positions give interplanar spacings and, through indexing, determine the unit cell and symmetry; peak intensities give structure factors and phase contents; peak widths give crystallite size and microstrain. Qualitative phase identification relies on comparing peak positions and relative intensities with a database (ICDD PDF cards), while quantitative phase analysis uses Rietveld whole-pattern refinement or the reference-intensity-ratio method.

儀器寬化必須先用標準樣品（如 LaB6 或矽粉）量測並扣除，否則謝樂公式會低估晶粒尺寸。樣品位移、透明度與零點偏移會系統性移動峰位，精確晶格常數測量要用內標或外標校正，並在高角區取峰，因為 $\Delta d/d = -\cot\theta\,\Delta\theta$，高角時同樣的角度誤差造成的間距誤差小得多。薄膜樣品用掠入射（grazing incidence）提高表面靈敏度，殘餘應力用 $\sin^2\psi$ 法由峰位隨傾角的變化求得。

Instrumental broadening must first be measured with a standard specimen (such as LaB6 or silicon powder) and subtracted, otherwise the Scherrer formula will underestimate crystallite size. Specimen displacement, transparency and zero shift systematically move peak positions; precise lattice-constant measurements require internal- or external-standard correction and should take peaks in the high-angle region, because $\Delta d/d = -\cot\theta\,\Delta\theta$, so at high angles the same angular error causes a much smaller spacing error. Thin-film specimens use grazing incidence to increase surface sensitivity, and residual stress is obtained by the $\sin^2\psi$ method from the variation of peak position with tilt angle.

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Indexing | 指標化 | Assigning hkl to each peak | 為每峰指定密勒指數 |
| Rietveld refinement | 全譜精修 | Fitting whole pattern with a model | 用結構模型擬合全譜 |
| Preferred orientation | 擇優取向 | Non-random crystallite alignment | 晶粒非隨機排列 |
| Grazing incidence | 掠入射 | Surface-sensitive geometry | 表面靈敏的幾何配置 |

晶格常數誤差傳播說明為何高角峰更值錢：

Error propagation for the lattice constant explains why high-angle peaks are more valuable:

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

TEM passes an electron beam accelerated to 200–300 kV through a thin specimen; the objective lens forms both an image and a diffraction pattern, and the intermediate lens selects which of the two is projected onto the screen. Selected-area electron diffraction (SAED) uses an aperture to select a micrometre-scale region and obtains that crystallite's reciprocal-lattice section, with spot spacings and angles determining the zone axis and orientation; Kikuchi lines give precise orientation and strain information. The lattice-fringe image in high-resolution TEM (HRTEM) is the result of multi-beam interference: fringe spacing corresponds to interplanar spacing, but contrast changes drastically with defocus and thickness, so interpretation must be compared with image simulation and fringes cannot be taken directly as atomic positions.

STEM 把電子束聚焦成原子尺度探針逐點掃描，環形暗場探測器收集高角散射電子形成 Z 對比像，原子柱亮度約隨原子序平方增加，重原子柱一目了然。配合電子能量損失譜（EELS）與能量色散 X 光譜（EDS），同一個掃描同時給結構、成分與化合價資訊。球差校正器把探針縮小到 0.1 奈米以下，使單原子成像與定位成為常規，但劑量與損傷隨之成為主要限制。Williams 2009 的教科書系統整理了這些方法的物理與實務，是本課程的主要參考。

STEM focuses the electron beam into an atomic-scale probe and scans point by point; an annular dark-field detector collects high-angle scattered electrons to form a Z-contrast image, in which atomic-column brightness increases roughly as the square of the atomic number, so heavy-atom columns are obvious at a glance. Combined with electron energy-loss spectroscopy (EELS) and energy-dispersive X-ray spectroscopy (EDS), the same scan simultaneously gives structural, compositional and valence information. Spherical-aberration correctors shrink the probe to below 0.1 nanometres, making single-atom imaging and positioning routine, but dose and damage then become the main limitations. Williams 2009's textbook systematically organises the physics and practice of these methods and is this course's main reference.

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Selected-area diffraction | 選區繞射 | Diffraction from a chosen region | 選定區域的繞射圖 |
| Lattice fringes | 晶格條紋 | Interference image of crystal planes | 晶面干涉形成的條紋像 |
| Z-contrast | 原子序對比 | Intensity scaling with atomic number | 強度隨原子序增加 |
| Spherical aberration | 球面像差 | Lens focusing error vs angle | 透鏡隨角度的聚焦誤差 |

位錯不可見判準是衍射對比分析的核心工具，用兩個不同衍射向量即可定出柏格斯向量：

The dislocation invisibility criterion is a core tool of diffraction-contrast analysis; using two different diffraction vectors one can determine the Burgers vector:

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

Diffraction and imaging tell us where atoms are; spectroscopy tells us what the atoms are and what chemical and electronic state they are in. EDS measures characteristic X-ray energies to determine element types and contents, with spatial resolution in STEM reaching the atomic level; EELS measures the energy lost by electrons, with the near-edge structure (ELNES) reflecting valence and coordination and the low-loss region giving plasmon and band-gap information. X-ray photoelectron spectroscopy (XPS) measures chemical shifts in the surface few nanometres, Raman spectroscopy identifies phases and strain by phonon-mode fingerprints, and the fine structure of X-ray absorption spectroscopy (XAS) gives the local coordination environment — usable even when the specimen is amorphous, exactly compensating for diffraction's shortcomings.

選擇光譜方法時要考慮探測深度、空間解析度與定量可靠性：EDS 定量受吸收與螢光修正影響，輕元素困難；EELS 對輕元素靈敏但需要薄樣品與多重散射去除；XPS 表面靈敏意味著污染層會主導訊號。專家把光譜結果與結構模型放在一起自洽檢查：繞射說是某相，成分與化合價就必須與該相的化學計量相容，否則模型有誤。

When choosing a spectroscopic method one must consider probe depth, spatial resolution and quantitative reliability: EDS quantification is affected by absorption and fluorescence corrections and light elements are difficult; EELS is sensitive to light elements but requires thin specimens and removal of multiple scattering; and the surface sensitivity of XPS means the contamination layer will dominate the signal. Experts put spectroscopy results together with the structural model for a self-consistency check: if diffraction says a certain phase, the composition and valence must be compatible with that phase's stoichiometry, otherwise the model is wrong.

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| EDS | 能量色散譜 | Characteristic X-ray energies | 特徵 X 光能量定元素 |
| EELS | 電子能量損失譜 | Energy lost by transmitted electrons | 穿透電子損失的能量 |
| XPS | 光電子能譜 | Surface chemical shifts | 表面化學位移 |
| Raman spectroscopy | 拉曼光譜 | Phonon-mode fingerprint | 聲子模式指紋 |

莫斯利定律把特徵 X 光頻率與原子序連起來，是 EDS 元素鑑定的物理基礎（Moseley 1913）：

Moseley's law connects characteristic X-ray frequency with atomic number and is the physical basis of element identification by EDS (Moseley 1913):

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

Synchrotron radiation sources provide high-brightness, wavelength-tunable X-rays, opening measurements that laboratory sources cannot do: high-resolution powder diffraction resolving nearly overlapping peaks, anomalous scattering using the change in scattering factor near an absorption edge to distinguish neighbouring elements, total-scattering PDF analysis of local structure, X-ray imaging and tomography looking non-destructively at three-dimensional internal structure, and millisecond time-resolved tracking of in-situ reactions. Neutron sources in turn provide unique information on magnetic structures and light-element positions. Beamtime at these large scientific facilities requires competitive proposals, and writing a good scientific question and feasibility estimate is itself part of research training.

相干繞射成像（coherent diffractive imaging, CDI）與疊層成像（ptychography）把相位重建演算法推向極限，不用透鏡也能得到奈米解析度的像，避免了透鏡像差與效率限制；X 光自由電子雷射（XFEL）的超短脈衝甚至能在樣品被輻射摧毀前完成繞射測量（diffraction before destruction），使單顆病毒與奈米晶的結構解析成為可能。方法學的前沿共同主題是：用演算法與劑量效率換取過去被硬體限制的資訊。

Coherent diffractive imaging (CDI) and ptychography push phase-retrieval algorithms to the limit: images at nanometre resolution can be obtained without lenses, avoiding lens aberrations and efficiency limits; the ultrashort pulses of X-ray free-electron lasers (XFELs) can even complete a diffraction measurement before the specimen is destroyed by radiation (diffraction before destruction), making structure determination of single viruses and nanocrystals possible. The common theme at the methodological frontier is using algorithms and dose efficiency in exchange for information previously limited by hardware.

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Anomalous scattering | 異常散射 | Contrast near absorption edges | 吸收邊附近的對比變化 |
| Pair distribution function | 對分佈函數 | Atom-pair distance histogram | 原子對距離分佈 |
| Ptychography | 疊層成像 | Scanning coherent diffraction | 掃描式相干繞射成像 |
| Tomography | 斷層掃描 | 3D reconstruction from projections | 由投影重建三維結構 |

PDF 是總散射結構因子的傅立葉變換，峰位即原子對距離：

The PDF is the Fourier transform of the total-scattering structure factor, and its peak positions are atom-pair distances:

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

A complete characterisation strategy works backwards from the question: to determine phase contents use quantitative XRD analysis, to see defect distributions use TEM, to determine interface chemistry use STEM-EDS/EELS, to measure residual stress use the XRD $\sin^2\psi$ method or neutron diffraction, and to track a reaction process use in-situ methods. In sequence, do non-destructive before destructive, average before local, and low magnification before high magnification, avoiding diving into local detail before seeing the whole picture and avoiding specimen preparation destroying the state needed for later measurements. At every step ask: what is this measurement's detection limit? What does a negative result exclude?

常見陷阱包括：把 Kβ 峰或鎢污染峰誤認為新相、把擇優取向造成的強度異常誤判為結構變化、把 FIB 非晶層誤認為界面相、把電子束還原的金屬顆粒誤認為析出相、以及用謝樂公式時忘記扣除儀器寬化與應變寬化。防禦方法是對照實驗與多方法交叉驗證，這正是核心心智模型三與五的實務化。Guinier 1939 發展的小角 X 光散射（SAXS）提醒我們，奈米尺度結構在小角度留下訊號，漏看小角區等於漏掉一整個尺度的資訊。

Common pitfalls include mistaking Kβ peaks or tungsten-contamination peaks for a new phase, misjudging intensity anomalies caused by preferred orientation as structural changes, mistaking the FIB amorphous layer for an interface phase, mistaking metal particles reduced by the electron beam for precipitates, and forgetting to subtract instrumental and strain broadening when using the Scherrer formula. The defence is control experiments and multi-method cross-validation, which is exactly the practical implementation of core mental models three and five. Guinier 1939's development of small-angle X-ray scattering (SAXS) reminds us that nanometre-scale structure leaves signals at small angles, and overlooking the small-angle region is equivalent to overlooking an entire scale of information.

| English | 中英對照 | Physical meaning | 物理意義 |
|---|---|---|---|
| Detection limit | 偵測限 | Smallest detectable amount | 可偵測的最小含量 |
| Artefact | 假象 | Feature created by measurement | 測量造成的假特徵 |
| Small-angle scattering | 小角散射 | Nanometre-scale structure signal | 奈米尺度結構訊號 |
| Cross-validation | 交叉驗證 | Independent methods agreeing | 獨立方法互相印證 |

小角散射的散射向量與尺度關係說明角度與長度的倒數對應：

The relation between the scattering vector and length scale in small-angle scattering shows the reciprocal correspondence between angle and length:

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

In a powder, crystallite orientations are randomly distributed, and the reciprocal-lattice points of each family of crystal planes are rotationally averaged into spherical shells; the detector records only the magnitude of the scattering angle, so three-dimensional information is compressed into a one-dimensional spectrum of intensity versus $2\theta$. The cost is peak overlap and loss of orientation information; the benefit is statistical averaging and simple specimen preparation. Single-crystal diffraction retains the three-dimensional reciprocal lattice, with complete information but requiring a suitable single crystal. Understanding this compression process makes it possible to understand the difficulty of powder indexing: overlapping peaks must be decomposed by whole-pattern fitting, peaks in low-symmetry crystal systems are dense as a forest, and indexing requires systematic search algorithms.

### 詳解 2：系統消光與結構因子 Systematic Absences

面心立方基元原子位於 (0,0,0)、(0,½,½)、(½,0,½)、(½,½,0)，結構因子 $F = f[1 + e^{\pi i(k+l)} + e^{\pi i(h+l)} + e^{\pi i(h+k)}]$。當 h,k,l 全奇或全偶時各指數項皆為 +1，$F = 4f$；混合奇偶時正負相消，$F = 0$，峰系統性缺席。消光規律因此是晶格中心化與滑移面、螺旋軸等對稱元素的指紋，指標化後先看消光定空間群，再談原子位置。體心立方的條件則是 h+k+l 為偶數，同理可推。

The basis atoms of face-centred cubic lie at (0,0,0), (0,½,½), (½,0,½) and (½,½,0), and the structure factor is $F = f[1 + e^{\pi i(k+l)} + e^{\pi i(h+l)} + e^{\pi i(h+k)}]$. When h, k, l are all odd or all even, every exponential term is +1 and $F = 4f$; when odd and even are mixed, positive and negative terms cancel, $F = 0$, and the peak is systematically absent. Extinction rules are therefore fingerprints of lattice centring and symmetry elements such as glide planes and screw axes: after indexing, first look at the extinctions to determine the space group, then discuss atomic positions. The condition for body-centred cubic is that h+k+l is even, which can be derived in the same way.

### 詳解 3：Williamson-Hall 分離尺寸與應變 Size-Strain Separation

尺寸寬化 $\beta_D = K\lambda/(D\cos\theta)$ 隨 $1/\cos\theta$ 變化，應變寬化 $\beta_\varepsilon = 4\varepsilon\tan\theta$ 隨 $\tan\theta$ 變化，角度依賴不同。把 $\beta\cos\theta$ 對 $\sin\theta$ 作圖，截距給尺寸、斜率給微應變，前提是先扣除儀器寬化且寬化近似可加（或用平方和，視峰形而定）。若數據點散亂不成直線，說明寬化有各向異性——不同晶向的晶粒尺寸或應變不同——需要更進階的各向異性模型而非硬套直線。

Size broadening $\beta_D = K\lambda/(D\cos\theta)$ varies as $1/\cos\theta$, while strain broadening $\beta_\varepsilon = 4\varepsilon\tan\theta$ varies as $\tan\theta$; their angular dependences differ. Plotting $\beta\cos\theta$ against $\sin\theta$, the intercept gives size and the slope gives microstrain, provided instrumental broadening is first subtracted and the broadenings are approximately additive (or added in quadrature, depending on peak shape). If the data points scatter and do not form a straight line, that indicates the broadening is anisotropic \u2014 crystallite size or strain differs along different crystal directions \u2014 and a more advanced anisotropic model is needed rather than forcing a straight line.

### 詳解 4：明暗場對比與位錯不可見 Bright/Dark Field and Invisibility

明場像用直射束成像，滿足布拉格條件的區域因繞射掉強度而變暗；暗場像選一支繞射束成像，只有對該反射有貢獻的區域發亮，適合看特定取向晶粒或析出相。位錯的應變場使周圍晶面彎曲，局部滿足布拉格條件而產生對比；當衍射向量 $\mathbf{g}$ 與柏格斯向量 $\mathbf{b}$ 垂直（$\mathbf{g}\cdot\mathbf{b}=0$）且為螺位錯時對比消失。用兩個不同的 $\mathbf{g}$ 觀察同一位錯的出現與消失，即可解出 $\mathbf{b}$ 的方向，這是缺陷分析的標準流程。

A bright-field image uses the direct beam for imaging, and regions satisfying the Bragg condition darken because intensity is diffracted away; a dark-field image selects one diffracted beam for imaging, and only regions contributing to that reflection light up, making it suited to seeing grains of a specific orientation or precipitates. The strain field of a dislocation bends the surrounding crystal planes, locally satisfying the Bragg condition and producing contrast; when the diffraction vector $\mathbf{g}$ is perpendicular to the Burgers vector $\mathbf{b}$ ($\mathbf{g}\cdot\mathbf{b}=0$) and the dislocation is a screw dislocation, the contrast disappears. Observing the appearance and disappearance of the same dislocation with two different $\mathbf{g}$ vectors allows the direction of $\mathbf{b}$ to be solved for; this is the standard procedure in defect analysis.

### 詳解 5：禁戒斑點的判別 Forbidden Spots

電子多次散射可使兩個允許反射的向量和落在禁戒位置，產生禁戒斑點，傾斜樣品改變激發條件時其強度劇烈變化；真正的新相斑點則隨傾斜按自身倒晶格規律移動，且常伴隨成像上的對應區域。判別方法包括傾斜系列、進動繞射抑制動力學效應、以及暗場像看禁戒斑點來自哪個區域。若禁戒斑點的暗場像點亮整個晶粒，多半是動力學效應；若只點亮局部析出相，則支持新相解釋。

Multiple scattering of electrons can make the vector sum of two allowed reflections fall at a forbidden position, producing forbidden spots whose intensity changes drastically when the specimen is tilted and excitation conditions change; spots from a genuine new phase, by contrast, move on tilting according to their own reciprocal-lattice rules and are often accompanied by a corresponding region in imaging. Discrimination methods include tilt series, precession diffraction to suppress dynamical effects, and dark-field imaging to see which region the forbidden spots come from. If a dark-field image formed with a forbidden spot lights up the whole crystallite, it is most likely a dynamical effect; if it lights up only a local precipitate, that supports the new-phase interpretation.

### 詳解 6：R 因子低不等於結構對 Low R-factor Pitfalls

R 因子衡量計算譜與觀測譜的吻合度，背景、峰形與織構參數都能壓低 R 而不改善結構；錯誤的原子佔據率可與熱參數互相補償給出同樣好的擬合。判斷結構可信度要看：化學合理性（鍵長、鍵角、價態平衡）、參數誤差與相關性、殘差圖是否有系統結構、以及與成分分析等獨立證據是否相容。Rietveld 1969 的方法本身中立，濫用來自把擬合優度當真理指標。報告精修時應同時給出 $R_{wp}$、$R_{exp}$ 與擬合優度 $\chi^2$，並附殘差圖。

The R factor measures how well the calculated pattern matches the observed pattern, and background, peak-shape and texture parameters can all lower R without improving the structure; incorrect atomic occupancies can compensate with thermal parameters to give an equally good fit. Judging a structure's credibility requires looking at chemical plausibility (bond lengths, bond angles, valence balance), parameter errors and correlations, whether the residual plot has systematic structure, and whether it is compatible with independent evidence such as composition analysis. Rietveld 1969's method itself is neutral; misuse comes from treating goodness of fit as an indicator of truth. When reporting a refinement one should give $R_{wp}$, $R_{exp}$ and the goodness of fit $\chi^2$ together, and attach a residual plot.

### 詳解 7：中子與 X 光的散射差異 Neutron versus X-ray Scattering

X 光散射因子約正比於原子序且隨角度衰減（電子雲有大小），氫只有一個電子，訊號淹沒在重原子旁。中子散射長度與原子序無單調關係，氫（負散射長度）與氘對比強烈，且原子核近乎點散射，散射長度不隨角度衰減，高角數據同樣可用。代價是中子源通量低、需要大樣品與長測量時間。磁結構方面，中子磁矩與樣品磁矩作用，磁峰直接給出磁有序，這是 X 光難以替代的。

The X-ray scattering factor is roughly proportional to atomic number and decays with angle (the electron cloud has finite size); hydrogen has only one electron, so its signal is drowned out beside heavy atoms. Neutron scattering lengths have no monotonic relation to atomic number, hydrogen (with a negative scattering length) contrasts strongly with deuterium, and nuclei are nearly point scatterers, so scattering lengths do not decay with angle and high-angle data are equally usable. The cost is that neutron sources have low flux and require large specimens and long measurement times. For magnetic structures, the neutron magnetic moment interacts with the specimen's magnetic moments and magnetic peaks directly give the magnetic order, which X-rays can hardly replace.

### 詳解 8：HAADF Z 對比判讀 Z-contrast Interpretation

高角環形暗場收集盧瑟福散射電子，強度約正比於 $Z^{1.7\text{–}2}$，重原子柱明顯亮於輕原子柱，適合看界面偏析、單原子催化劑與異質結構的原子排布。定量判讀要考慮厚度效應與通道效應（channeling），強度模擬對照不可或缺。輕元素柱（如氧）在重元素基體中幾乎不可見，需要環形明場（ABF）或積分差分相位對比（iDPC）補足。Crewe 1970 的 STEM 概念加上球差校正，使 Z 對比成為原子級表徵的日常工具。

High-angle annular dark-field imaging collects Rutherford-scattered electrons, with intensity roughly proportional to $Z^{1.7\text{–}2}$; heavy-atom columns are clearly brighter than light-atom columns, suiting it to seeing interface segregation, single-atom catalysts and the atomic arrangement of heterostructures. Quantitative interpretation must consider thickness effects and channeling effects, and comparison with intensity simulations is indispensable. Light-element columns (such as oxygen) are almost invisible in a heavy-element matrix and need annular bright-field (ABF) or integrated differential phase contrast (iDPC) imaging to supplement. Crewe 1970's STEM concept, together with spherical-aberration correction, has made Z-contrast a routine tool of atomic-level characterisation.

### 詳解 9：擇優取向的修正 Preferred Orientation Correction

壓片制樣的片狀或針狀晶粒會擇優排列，使某些峰強異常增強、其他減弱，定量相分析與結構精修隨之偏倚。制樣對策包括側裝、噴霧乾燥造粒、毛細管透射幾何與樣品旋轉；模型對策是在精修中加入 March-Dollase 或球諧函數織構模型。但模型修正不能挽救極端織構，且織構參數與結構參數相關會放大誤差。判斷織構存在的方法是比較不同制樣方式的相對強度，或做極圖（pole figure）測量——若材料本身是織構材料（如軋製板材），織構就是要測的量而非要消除的誤差。

Platy or needle-like crystallites in a pressed-pellet specimen align preferentially, making some peak intensities abnormally enhanced and others weakened, so quantitative phase analysis and structure refinement are biased in turn. Specimen-preparation countermeasures include side loading, spray-drying granulation, capillary transmission geometry and specimen rotation; modelling countermeasures are to add a March–Dollase or spherical-harmonic texture model to the refinement. But model correction cannot rescue extreme texture, and correlation between texture parameters and structural parameters amplifies errors. Ways to judge whether texture is present are to compare relative intensities from different preparation methods or to make a pole-figure measurement — if the material itself is a textured material (such as rolled sheet), texture is the quantity to be measured rather than an error to be eliminated.

### 詳解 10：劑量與束流假象 Dose and Beam Artefacts

先估計劑量率：束流電流、探針尺寸與掃描時間給出每平方埃的電子數，與材料已知損傷閾值比較。證明觀察非束流造成的對照包括：劑量系列（降低劑量看效應是否消失或減慢）、束流遮斷對照（只在記錄時照射）、改變電壓分辨輻解與敲出機制、以及與非束流方法（如 XRD、光學）交叉驗證。原位實驗報告必須寫明劑量率，否則結果無法評估。低劑量技術與直接電子探測器把可用劑量壓低一至兩個數量級，是近年方法學進步的核心。

First estimate the dose rate: beam current, probe size and scan time give the number of electrons per square ångström, to be compared with the material's known damage threshold. Controls proving that an observation was not caused by the beam include a dose series (lowering the dose to see whether the effect disappears or slows), beam-blanked controls (irradiating only while recording), changing the voltage to distinguish radiolysis and knock-on mechanisms, and cross-validation with non-beam methods (such as XRD and optical methods). Reports of in-situ experiments must state the dose rate, otherwise the results cannot be evaluated. Low-dose techniques and direct electron detectors have pressed the usable dose down by one to two orders of magnitude, which is the core of recent methodological progress.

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

1. **倒空間思維** — 峰位、強度、寬度、消光分別編碼幾何、基元、相干長度與對稱性。 Peak positions, intensities, widths and extinctions respectively encode geometry, the basis, coherence length and symmetry.
2. **相位問題** — 結構是推斷而非拍照，可信度取決於相位來源與驗證。 Structure is inference rather than photography; credibility depends on the source of the phases and their validation.
3. **平均與局部** — XRD、TEM、光譜交叉驗證，不一致之處常是發現所在。 XRD, TEM and spectroscopy cross-validate one another; where they disagree is often where the discovery lies.
4. **制樣即測量** — 假象防禦與對照實驗是表徵工作的核心紀律。 Artefact defence and control experiments are the core discipline of characterisation work.
5. **劑量效率** — 現代方法學前沿是用更少劑量換更多資訊。 The frontier of modern methodology is exchanging less dose for more information.

**自學建議 Study advice**：先用已知樣品（如矽粉、鋁箔）把 XRD 指標化與 TEM 選區繞射各做一遍完整流程，再碰未知樣品；每張繞射圖都親手量測斑點間距與夾角並與計算對照；精修軟體的每個參數都要知道物理意義才釋放擬合；表徵報告寫明偵測限與劑量。工具方面熟悉 GSAS-II 或 FullProf 做精修、DigitalMicrograph 或 ImageJ 處理影像、Python 做數據分析與模擬對照。

Study advice: first use known specimens (such as silicon powder and aluminium foil) to carry out the complete procedures of XRD indexing and TEM selected-area diffraction once each, and only then tackle unknown specimens; for every diffraction pattern, measure spot spacings and angles by hand and compare them with calculations; release a refinement parameter for fitting only when you know the physical meaning of every parameter in the refinement software; and state detection limits and dose in characterisation reports. For tools, become familiar with GSAS-II or FullProf for refinement, DigitalMicrograph or ImageJ for image processing, and Python for data analysis and simulation comparison.
