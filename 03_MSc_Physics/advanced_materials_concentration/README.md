# Folder Overview — Advanced Materials Physics and Technology

> **MSc Physics · Hong Kong University of Science and Technology (HKUST)**
> **進階材料物理與技術濃度 · 中英雙語自學導覽**

本資料夾組織 HKUST MSc Physics 的 Advanced Materials Physics and Technology concentration 自學路徑。官方課程綱要列出三門指定課程：MSPY 5001、MSPY 5210、MSPY 5220，各 3 學分，共 9 學分。[1] 本 README 是資料夾導覽，不取代正式課程大綱、考核安排或最新選課規則。

This folder organizes the self-study path for HKUST's MSc Physics Advanced Materials Physics and Technology concentration. The official curriculum lists MSPY 5001, MSPY 5210, and MSPY 5220 as the three concentration courses, each worth 3 credits, for 9 credits total.[1] This README is a navigation guide, not a replacement for syllabi, assessments, or current registration rules.

## 濃度範圍與課程連結

三門課形成材料、量測與器件之間的學習鏈。MSPY 5210 從力學、光學、熱學、電學及化學性質出發。MSPY 5220 教授如何以結構、形貌及光譜方法取得材料證據。MSPY 5001 把半導體性質連到接面、接觸、光電元件和製程。以下順序是依課程描述提出的自學安排，不代表官方先修次序。[2]

Together, the courses connect materials, measurements, and devices. MSPY 5210 surveys mechanical, optical, thermal, electrical, and chemical properties. MSPY 5220 develops methods for measuring structure, morphology, and spectroscopic response. MSPY 5001 connects semiconductor properties to junctions, contacts, optoelectronic devices, and fabrication. The order below is a suggested study sequence inferred from descriptions, not an official prerequisite sequence.[2]

| 資料夾 | 課程 | 導覽問題 | 課程檔案 |
|---|---|---|---|
| `MSPY_5210_Physical_Properties_Materials/` | MSPY 5210 — Physical Properties of Materials | 性質如何由組成、結構、缺陷及溫度共同決定？ | [自學檔](./MSPY_5210_Physical_Properties_Materials/README.md) |
| `MSPY_5220_Experimental_Material_Char/` | MSPY 5220 — Experimental Techniques for Material Characterization | 哪種量測能回答特定材料問題？ | [自學檔](./MSPY_5220_Experimental_Material_Char/README.md) |
| `MSPY_5001_Semiconductor_Devices/` | MSPY 5001 — Semiconductor Devices and Processing | 能帶與製程如何轉化為器件性能？ | [自學檔](./MSPY_5001_Semiconductor_Devices/README.md) |

HKUST 課程目錄列出 MSPY 5001 的主題包括 p–n 接面、金屬—半導體接觸、MIS 電容、電晶體、光子器件及製程原理。[3] MSPY 5210 涵蓋材料機械、電學與光學性質、器件材料選擇、性能限制和耐久性。[3] MSPY 5220 涵蓋塊材、薄膜、微／奈米結構表徵，並要求理解方法原理、規劃實驗及評估應用可行性。[3]

The HKUST catalog lists p–n junctions, metal–semiconductor contacts, MIS capacitors, transistors, photonic devices, and processing principles for MSPY 5001.[3] MSPY 5210 connects mechanical, electrical, and optical properties to device material choice, performance limits, and durability.[3] MSPY 5220 covers characterization of bulk crystals, films, and micro- or nanostructures, including method principles, experiment planning, and feasibility assessment.[3]

## 建議的自學路徑 / Suggested study route

1. **先建立材料語言。** 從 MSPY 5210 開始，定義應力、應變、電導率、熱導率、折射率及吸收係數。對每項性質，記下方向、溫度、頻率、幾何及缺陷可能造成的依賴。
2. **再問如何取得證據。** 用 MSPY 5220 將問題轉成可觀測量。XRD 峰位約束晶面間距；SEM/TEM 提供形貌或局部結構資訊；AFM 探測探針—表面作用；XPS/UPS 及光譜方法提供化學態或能量轉移資訊。每種方法都有取樣深度、解析度、製樣及模型限制。[3]
3. **最後連到器件。** 用 MSPY 5001 從載子濃度、能帶偏移和界面條件推導器件響應，再把製程看成設定幾何、摻雜、缺陷與界面的操作。[2][3]
4. **回到證據交叉核對。** 器件訊號改變時，分辨能帶、接觸電阻、載子密度、缺陷、尺寸或溫度等可能機制，然後選擇能區分這些機制的量測。

1. **Establish material variables.** Start with MSPY 5210. Define stress, strain, conductivity, thermal conductivity, refractive index, and absorption coefficient. Record dependencies on orientation, temperature, frequency, geometry, and defects.
2. **Ask how a claim can be measured.** Use MSPY 5220 to turn a question into observables. XRD peak positions constrain interplanar spacing; SEM/TEM reveal morphology or local structure; AFM probes tip–surface interactions; XPS/UPS and optical spectroscopy provide chemical-state or transition evidence. Each method has limits in sampling depth, resolution, preparation, and assumptions.[3]
3. **Connect properties to devices.** Use MSPY 5001 to relate carrier density, band offsets, and interfaces to device response. Treat processing as operations that set geometry, doping, defects, and interfaces.[2][3]
4. **Cross-check the evidence.** When a device signal changes, separate possible causes such as band alignment, contact resistance, carrier density, defects, dimensions, and temperature. Choose measurements that distinguish them.

## 問題 1：五個核心心智模型 / Five core mental models

### M1 — 結構與成分設定允許的電子態

週期晶格中的電子態可寫成 Bloch 形式：

$$\psi_{n\mathbf{k}}(\mathbf{r})=e^{i\mathbf{k}\cdot\mathbf{r}}u_{n\mathbf{k}}(\mathbf{r}),\qquad u_{n\mathbf{k}}(\mathbf{r}+\mathbf{R})=u_{n\mathbf{k}}(\mathbf{r}).$$

能帶色散與填充共同決定載子響應。Felix Bloch 於 1928 年發表晶格電子理論；真實器件仍受缺陷、界面、溫度及幾何影響。[4] 因此材料名稱不足以預測器件行為，晶相、組成及摻雜也要明確。

Periodic order permits Bloch-form electronic states. Band dispersion and occupation shape carrier response. Felix Bloch published his crystal-electron theory in 1928; devices also depend on defects, interfaces, temperature, and geometry.[4] A material label alone cannot predict behavior; phase, composition, and doping matter.

### M2 — 性質是可量測的響應

線性介電響應可寫為 $\mathbf{P}=\epsilon_0\chi_e\mathbf{E}$；小應變彈性響應為 $\sigma_{ij}=C_{ijkl}\epsilon_{kl}$。兩者都把施加的場或變形連到可量測響應，並明示方向、頻率、溫度或應變範圍。比較材料須控制條件，否則「高導電」或「堅硬」不是可重現的定量結論。

Linear dielectric response may be written $\mathbf{P}=\epsilon_0\chi_e\mathbf{E}$, while small-strain elasticity is $\sigma_{ij}=C_{ijkl}\epsilon_{kl}$. Both connect an applied field or deformation to an observable response and expose dependencies on direction, frequency, temperature, or strain. Compare matched conditions; “conductive” and “hard” alone are not reproducible quantitative claims.

### M3 — 缺陷與界面重新分配載子

非簡併、熱平衡半導體滿足 $np=n_i^2$。摻雜改變施主、受主及費米能階；異質界面的能帶偏移再改變載子分布。William Shockley 等人於 1949 年建立接面整流理論，說明內部位障如何控制電流。[5] 分析器件時先畫能帶和電荷，再套理想方程。

For a non-degenerate semiconductor at thermal equilibrium, $np=n_i^2$. Doping changes donor and acceptor populations and the Fermi level; heterointerface offsets redistribute carriers further. William Shockley and collaborators developed junction rectification theory in 1949, showing how an internal barrier controls current.[5] Draw bands and charge before applying an ideal equation.

### M4 — 量測是探針與樣品的交互作用

X 射線繞射條件為 $n\lambda=2d\sin\theta$。Bragg 父子於 1913 年把繞射角連到晶面間距。[6] 峰位、峰寬、強度和背景分別受到晶格常數、晶域尺寸／應變、結構因子、取向、吸收及儀器函數影響。觀測值需透過模型反演，不能直接等同材料性質。

The X-ray diffraction condition is $n\lambda=2d\sin\theta$. In 1913, the Braggs related diffraction angles to interplanar spacing.[6] Peak position, width, intensity, and background depend on lattice spacing, domain size or strain, structure factors, texture, absorption, and instrument response. Observations require model-based interpretation.

### M5 — 製程、結構、性質與性能構成閉環

HKUST 課程目錄列出 MBE、MOCVD、PVD、CVD、微影、蝕刻、熱氧化、離子佈植及薄膜沉積等 MSPY 5001 主題。[2][3] 每個製程可能改變成分、厚度、缺陷或界面。Peter Debye 於 1912 年用聲子頻譜模型解釋固體低溫熱容的 $T^3$ 行為，展示熱響應如何提供微觀結構線索。[7] 設計閉環為製程變因 → 結構與物性 → 量測 → 器件表現 → 製程回饋。

The HKUST catalog lists MBE, MOCVD, PVD, CVD, lithography, etching, thermal oxidation, ion implantation, and film deposition among MSPY 5001 topics.[2][3] Each step can alter composition, thickness, defects, or interfaces. In 1912, Peter Debye used a phonon-spectrum model to explain the low-temperature $T^3$ heat capacity of solids, showing how thermal response can reveal microscopic structure.[7] The design loop is process variable → structure and properties → measurement → device performance → process feedback.

## 問題 2：三個根本分歧 / Three productive disagreements

### DG1 — 單一性能指標，還是多目標材料選擇？

**立場 A：** 先最大化目標器件量，例如遷移率、吸收或導熱率。單一指標便於快速篩選，但可能忽略可靠度、界面品質及製程相容性。

**Position A:** Maximize the target device metric, such as mobility, absorption, or thermal conductivity. A single metric enables fast screening but may ignore reliability, interface quality, and process compatibility.

**立場 B：** 同時考慮性能、穩定性、可製造性及成本。Ashby 於 1992 年描述以材料選擇圖系統化比較設計限制中的性能指標。[8] 核心張力是探索速度與系統層面可行性。

**Position B:** Consider performance, stability, manufacturability, and cost together. Ashby described systematic materials-selection charts in 1992 for comparing performance indices within design constraints.[8] The tension is screening speed versus system feasibility.

**裁決方法：** 先從應用定義限制，再報告 Pareto trade-off。高電導材料若不耐熱或難以形成低阻接觸，未必是較佳器件選擇。這與 MSPY 5210 的材料性質及器件材料選擇目標相符。[3]

**How to decide:** Define application constraints, then report the Pareto trade-off. A highly conductive material may be a poor device choice if it is thermally unstable or forms a high-resistance contact. This matches MSPY 5210's focus on properties and device material choice.[3]

### DG2 — 單一高解析方法，還是多方法交叉驗證？

**立場 A：** 以對目標訊號最敏感的方法為主，例如 TEM 解析局部原子結構。解析度高，但視野小、製樣可能具破壞性，局部區域也未必代表整體。

**Position A:** Use the method most sensitive to the target signal, such as TEM for local atomic structure. Resolution is high, but the field of view is small, preparation may be destructive, and the sampled region may not represent the whole specimen.

**立場 B：** 用互補方法交叉驗證，例如 XRD 取得平均晶相訊息、SEM/TEM 查看形貌、XPS 判斷表面化學態。這降低單一模型造成的歧義，但增加時間、樣品差異及跨尺度配準問題。

**Position B:** Cross-check with complementary methods: XRD for average phase information, SEM/TEM for morphology, and XPS for surface chemistry. This reduces single-model ambiguity but adds time, sample variation, and cross-scale registration challenges.

**裁決方法：** 依競爭假說設計量測，不按儀器清單蒐集數據。若兩假說預測相同 XRD 峰位，XRD 無法區分它們；須加入對表面或局部化學敏感的觀測量。MSPY 5220 包含實驗設計與可行性評估。[3]

**How to decide:** Design measurements around competing hypotheses, not instrument lists. If both hypotheses predict the same XRD peak positions, XRD cannot distinguish them; add an observable sensitive to surface or local chemistry. MSPY 5220 includes experiment planning and feasibility assessment.[3]

### DG3 — 理想能帶模型，還是含缺陷與接觸的真實器件？

**立場 A：** 先採用理想能帶與一維漂移—擴散模型。Shockley 1949 年的接面理論清楚導出二極管指數關係，可作基準。[5]

**Position A:** Begin with ideal bands and one-dimensional drift–diffusion. Shockley's 1949 junction theory derives the diode exponential relation and provides a baseline.[5]

**立場 B：** 納入界面態、復合、串聯電阻、非均勻摻雜及製程損傷。理想模型可能把接觸限制誤判為體材料輸運，也可能高估器件效率。

**Position B:** Include interface states, recombination, series resistance, nonuniform doping, and process damage. An ideal model may misidentify contact limitation as bulk transport and overestimate efficiency.

**裁決方法：** 從簡單模型起步，逐項加入實驗可識別的機制。若擬合參數互相補償，可增添溫度依賴 I–V、四點探針或光電子能譜。目標是參數可識別，而不只是曲線吻合。

**How to decide:** Start simple and add mechanisms that experiments can identify. If fitted parameters compensate for each other, add temperature-dependent I–V, four-point-probe, or photoelectron measurements. Seek identifiable parameters, not just a curve fit.

## 問題 3：十個深度問題 / Ten probing questions

### Q1 — 由繞射峰位反推晶格尺度

**問題 / Question:** 粉末 XRD 在 $2\theta=40.0^\circ$ 出現一階峰，使用 Cu K$\alpha$ 波長 $\lambda=0.15406$ nm。求晶面間距 $d$，並說明單峰為何不能唯一指定物相。

**解答 / Answer:** $\theta=20.0^\circ$，$d=\lambda/(2\sin\theta)\approx0.225$ nm。多個物相可有相近晶面間距，因此單一峰不足以定相。比較多個峰位、相對強度及系統消光，並檢查儀器校正與樣品位移。[6]

The Bragg angle is $20.0^\circ$, giving $d\approx0.225$ nm. Multiple phases can have similar spacings, so one peak is insufficient. Compare several positions, relative intensities, and systematic absences, and check instrument calibration and sample displacement.[6]

### Q2 — 電導率改變源自載子密度還是遷移率？

**問題 / Question:** 單次量測得 $\sigma=1.0\times10^5$ S m$^{-1}$。怎樣分辨變化來自 $n$ 或 $\mu$？

**解答 / Answer:** 單一數值只給乘積 $\sigma=qn\mu$。在單一主導載子模型下，Hall 係數可估計 $n$，再以 $\mu=\sigma/(qn)$ 求遷移率。多載子、各向異性或界面通道會破壞簡化假設。記錄幾何、溫度與接觸方式。

One value gives only $\sigma=qn\mu$. With one dominant carrier, the Hall coefficient can estimate $n$, then $\mu=\sigma/(qn)$. Multiple carriers, anisotropy, or interface channels break the simple model. Record geometry, temperature, and contact method.

### Q3 — Debye 模型如何導出低溫三次方律？

**問題 / Question:** 聲子態密度如何導致 $C_V\propto T^3$？

**解答 / Answer:** 三維線性色散 $\omega=v_s k$ 給出 $g(\omega)\propto\omega^2$。當 $T\ll\theta_D$，主要佔據 $\hbar\omega\lesssim k_BT$ 的低頻模式。對聲子能量積分並對溫度微分後得到 $C_V\propto T^3$。這是 Debye 1912 模型的低溫極限，不適用於所有溫度。[7]

Three-dimensional linear dispersion, $\omega=v_s k$, gives $g(\omega)\propto\omega^2$. At $T\ll\theta_D$, low-frequency modes with $\hbar\omega\lesssim k_BT$ dominate. Integrating their energy and differentiating yields $C_V\propto T^3$. This is the low-temperature limit of Debye's 1912 model, not a law for all temperatures.[7]

### Q4 — 峰寬增加是否表示晶粒縮小？

**問題 / Question:** XRD 峰半高寬增加，能否直接推論晶粒縮小？

**解答 / Answer:** 不能只看觀測峰寬。儀器展寬、有限晶域、微應變和重疊峰都會展寬。Scherrer 式 $D=K\lambda/(\beta\cos\theta)$ 假設已處理儀器貢獻，且有限晶域主導峰寬。若微應變明顯，須用多峰線形分析分離效應，並報告假設。

Observed width alone is insufficient. Instrument response, finite domains, microstrain, and overlap all broaden peaks. The Scherrer equation assumes instrumental broadening has been treated and finite domains dominate. For appreciable strain, separate effects with multi-peak analysis and state assumptions.

### Q5 — XPS 與 EDS 氧含量不一致代表甚麼？

**問題 / Question:** XPS 顯示氧含量高於 EDS，是否其中一種方法錯誤？

**解答 / Answer:** 不必然。XPS 因光電子非彈性平均自由程而偏重表面，EDS 的交互作用體積通常較大。表面氧化、吸附水、污染、粗糙度或靈敏因子可造成差異。比較取樣深度與樣品歷史，再以角解析或深度剖析測試表面梯度。濺射也可能改變化學態。

Not necessarily. XPS is surface sensitive because of photoelectron inelastic mean free paths; EDS usually samples a larger volume. Oxide, adsorbed water, contamination, roughness, or sensitivity factors can explain differences. Compare sampling depth and history, then test a surface gradient; sputtering can alter chemical states.

### Q6 — 複折射率如何決定吸收？

**問題 / Question:** 為何 $\tilde n=n+i\kappa$ 的虛部與吸收係數相關？

**解答 / Answer:** 介質內電場相位因子含 $\exp(i\tilde n\omega z/c)$。虛部使振幅按 $\exp(-\kappa\omega z/c)$ 衰減。強度是振幅平方，因此 $I(z)=I_0e^{-\alpha z}$，且 $\alpha=2\kappa\omega/c=4\pi\kappa/\lambda_0$。薄膜分析還須處理反射和干涉。

The field factor contains $\exp(i\tilde n\omega z/c)$. The imaginary part attenuates amplitude as $\exp(-\kappa\omega z/c)$. Since intensity is amplitude squared, $I(z)=I_0e^{-\alpha z}$ and $\alpha=2\kappa\omega/c=4\pi\kappa/\lambda_0$. Thin-film analysis also includes reflection and interference.

### Q7 — 為何彈性性質需要張量？

**問題 / Question:** 若晶體不同方向的模數不同，使用單一 $E$ 會有甚麼問題？

**解答 / Answer:** 各向異性彈性律為 $\sigma_{ij}=C_{ijkl}\epsilon_{kl}$，剛度張量耦合載荷與應變方向。楊氏模數只在指定晶向和邊界條件下有意義。立方晶體也可有三個獨立彈性常數。記錄晶向、樣品座標和測試幾何，才可比較數值。

Anisotropic elasticity is $\sigma_{ij}=C_{ijkl}\epsilon_{kl}$; stiffness couples loading and strain directions. Young's modulus is meaningful only for a specified orientation and boundary condition. Even cubic crystals can have three independent elastic constants. Record orientation, coordinates, and test geometry.

### Q8 — XRD 和 TEM 顯示不同結構時怎麼辦？

**問題 / Question:** XRD 顯示單一主相，但 TEM 局部影像見到第二相，如何判讀？

**解答 / Answer:** 兩者取樣體積和敏感度不同。少量或奈米第二相可能低於 XRD 檢出能力；TEM 雖能解析局部，觀察區未必代表整體。確認取樣位置，再以多區域統計、選區繞射或化學映射檢驗。單張影像不能證明整體含量。

They sample different volumes and contrasts. A small or nanoscale phase may fall below XRD detection; TEM resolves local structure but the region may not represent the specimen. Check sampling and use multiple regions, diffraction, or chemical mapping. One image cannot establish bulk abundance.

### Q9 — 接面電流的指數項從何而來？

**問題 / Question:** 理想二極管式 $I=I_S[\exp(qV/k_BT)-1]$ 的指數項有何物理來源？

**解答 / Answer:** 正向偏壓降低勢壘，增加少數載子注入。熱平衡載子遵循 Boltzmann 權重，勢壘改變 $qV$ 使注入比例約乘 $\exp(qV/k_BT)$。Shockley 1949 理論依賴低注入、耗盡區外準中性區等假設。[5] 高注入、串聯電阻、隧穿或耗盡區復合會改變理想斜率。

Forward bias lowers the barrier and increases minority-carrier injection. Boltzmann statistics make a barrier change $qV$ multiply injection approximately by $\exp(qV/k_BT)$. Shockley's theory assumes low injection and quasi-neutral regions outside depletion.[5] High injection, series resistance, tunneling, or depletion-region recombination change the ideal slope.

### Q10 — 如何驗證製程改良機制？

**問題 / Question:** 氧化退火後漏電降低，怎樣分辨界面缺陷減少與介質變厚？

**解答 / Answer:** 列出兩種機制各自的預測。量厚度或電容測試幾何變化；以頻率依賴 C–V、界面態指標或光電子能譜檢查界面；再比較匹配器件的溫度依賴 I–V。若只看漏電，厚度和缺陷效應無法識別。這結合 MSPY 5001 製程主題和 MSPY 5220 實驗規劃目標。[2][3]

List predictions for both mechanisms. Measure thickness or capacitance to test geometry; use frequency-dependent C–V, interface-state indicators, or photoelectron spectroscopy to probe the interface; then compare temperature-dependent I–V in matched devices. Leakage alone cannot identify thickness and defect effects. This joins MSPY 5001 processing to MSPY 5220 experiment planning.[2][3]

## 深入 1：從週期結構到能帶 / Deep dive 1 — Periodic structure to bands

孤立原子具有離散能級。晶體中的軌域重疊與週期勢場使能級展寬為允許能帶，帶隙是沒有延展本徵態的能量區間。Bloch 定理給出週期勢場中的波函數形式，群速度由 $v_n(\mathbf{k})=\hbar^{-1}\nabla_{\mathbf{k}}E_n(\mathbf{k})$ 決定。[4]

An isolated atom has discrete levels. Orbital overlap and periodic potential broaden levels into allowed bands separated by gaps without extended eigenstates. Bloch's theorem specifies the wavefunction; group velocity is $v_n(\mathbf{k})=\hbar^{-1}\nabla_{\mathbf{k}}E_n(\mathbf{k})$.[4]

能帶極值附近的拋物線近似定義有效質量 $m^*=\hbar^2/(d^2E/dk^2)$。有效質量是特定能帶及方向的曲率參數，不是自由電子質量的普遍替代品。異質結構帶階也會受界面偶極、應變及化學鍵影響，電子親和能規則只適合作初步估計。

Near a band extremum, the parabolic approximation defines $m^*=\hbar^2/(d^2E/dk^2)$. Effective mass is a curvature parameter for a particular band and direction, not a universal replacement for free-electron mass. Heterostructure offsets also depend on interface dipoles, strain, and bonding; electron-affinity rules are only first estimates.

**練習 / Exercise:** 為 MSPY 5001 的 p–n 接面和金屬接觸各畫能帶、電荷及電流方向，並區分熱平衡與外加偏壓。

**Exercise:** Draw bands, charge, and current direction for the p–n junction and metal contact in MSPY 5001, distinguishing equilibrium from applied bias.

## 深入 2：物性、張量與尺度 / Deep dive 2 — Properties, tensors, and scale

物性通常依賴狀態變數。電導率可能受溫度、頻率、磁場與晶向影響；彈性常數依賴對稱性；熱導率包含聲子、電子及界面熱阻。報告應交代相態、尺寸、方向、溫度與方法，否則數值未必可比較。

Properties depend on state variables. Conductivity may depend on temperature, frequency, magnetic field, and orientation; elastic constants depend on symmetry; thermal conductivity includes phonons, electrons, and interface resistance. Report phase, dimensions, orientation, temperature, and method before comparing values.

Debye 模型低溫極限為 $C_V=(12\pi^4/5)Nk_B(T/\theta_D)^3$，高溫極限趨近 $3Nk_B$。[7] 動力論近似 $\kappa\approx Cv\ell/3$ 把體積熱容、載熱速度和平均自由程連起來。它有助辨認散射機制；各向異性和複雜頻譜則需更完整模型。

The Debye low-temperature limit is $C_V=(12\pi^4/5)Nk_B(T/\theta_D)^3$; at high temperature it approaches $3Nk_B$.[7] The kinetic approximation $\kappa\approx Cv\ell/3$ links volumetric heat capacity, carrier speed, and mean free path. It helps identify scattering, while anisotropy and complex spectra need fuller models.

**練習 / Exercise:** 同溫比較兩種材料的電導與熱導，列出可同時影響輸運的散射源，並指出如何分離電子與晶格熱傳輸。

**Exercise:** Compare electrical and thermal transport in two materials at equal temperature. List shared scattering sources and specify how to separate electronic and lattice heat transport.

## 深入 3：繞射幾何轉成結構資訊 / Deep dive 3 — Diffraction geometry to structure

相鄰晶面散射波的路徑差為 $2d\sin\theta$。路徑差為整數波長時，得到 $n\lambda=2d\sin\theta$。測得 $2\theta$ 可求 $d$，但晶格常數還需晶系及反射指標 $(hkl)$。Bragg 1913 年的工作建立 X 射線晶體結構分析。[6]

The path difference from adjacent planes is $2d\sin\theta$. Integer wavelengths give $n\lambda=2d\sin\theta$. Measured $2\theta$ yields $d$, but lattice constants also require crystal system and indices $(hkl)$. The Braggs' 1913 work established X-ray crystal analysis.[6]

峰位偏移可來自晶格變化、樣品位移或儀器零點；峰寬可來自晶域尺寸、微應變和儀器響應；強度則與結構因子、佔位和取向相關。可靠判讀應先校正標準品，再以多個反射檢驗模型。

Peak shifts can reflect lattice change, sample displacement, or instrument offset. Width reflects domains, strain, and instrument response; intensity depends on structure factors, occupancy, and texture. Calibrate with a standard and test the model against multiple reflections.

**練習 / Exercise:** 由三個峰計算 $d$ 值，檢查晶格常數是否一致，並解釋偏差來源。

**Exercise:** Calculate $d$ from three peaks, check consistency of the inferred lattice parameter, and explain possible deviations.

## 深入 4：顯微與光譜互補 / Deep dive 4 — Complementary microscopy and spectroscopy

SEM 以掃描電子交互作用產生表面形貌或成分對比；TEM 讓電子穿過薄樣品，以影像、繞射或譜學探測局部結構。AFM 量測探針—表面作用，可測絕緣表面；STM 仰賴隧穿電流，須有導電路徑。不同方法的影像對比不代表同一物理量。

SEM uses scanned-electron interactions to form morphology or compositional contrast. TEM transmits electrons through a thin specimen and probes local structure by imaging, diffraction, or spectroscopy. AFM measures tip–surface forces and can examine insulators; STM relies on tunneling current and a conducting path. Their image contrasts are not the same physical quantity.

XPS 束縛能為 $E_B=h\nu-E_K-\phi_{analyzer}$。XPS/UPS 對表面敏感；拉曼光譜量測振動能量位移；光致發光觀察激發後輻射復合。多方法比較須保持樣品狀態，因空氣暴露或束流損傷會改變表面。

XPS binding energy is $E_B=h\nu-E_K-\phi_{analyzer}$. XPS/UPS are surface sensitive; Raman measures vibrational shifts; photoluminescence observes radiative recombination. Preserve specimen conditions because air exposure or beam damage can alter the surface.

**練習 / Exercise:** 為氧化物薄膜選三種方法，分別測晶相、形貌／厚度及化學態，並寫出各自可觀測量和一項限制。

**Exercise:** Select three methods for an oxide film to measure phase, morphology or thickness, and chemical state. State each observable and one limitation.

## 深入 5：製程—結構—性質—性能閉環 / Deep dive 5 — Process–structure–property–performance

HKUST 對 MSPY 5001 的描述把半導體電子、輸運和光學性質連到器件性能，並列 MBE、MOCVD、PVD、CVD、微影、蝕刻、氧化、離子佈植及薄膜沉積。[2] 選用何種流程取決於基板、化學相容性、熱預算與目標界面，不代表所有材料都會經過每個步驟。

HKUST describes MSPY 5001 as linking electronic, transport, and optical properties to device performance, and lists MBE, MOCVD, PVD, CVD, lithography, etching, oxidation, implantation, and film deposition.[2] Process choice depends on substrate, chemical compatibility, thermal budget, and target interface; not every material uses every step.

對每個製程變因建立可測因果鏈。例如退火溫度改變缺陷濃度，缺陷影響復合壽命，再影響光電流。鏈上每個箭頭都要有可否證預測。只觀察器件電流不足以保證機制判斷正確。

Build a testable causal chain for each process variable. Annealing temperature may change defect density, which changes recombination lifetime and then photocurrent. Each link needs a falsifiable prediction. Device current alone cannot validate the proposed mechanism.

**練習 / Exercise:** 選一項製程，畫出參數 → 結構量 → 材料性質 → 器件指標，並為每個連結指定量測。

**Exercise:** Choose a process and map parameter → structural quantity → material property → device metric, assigning a measurement to every link.

## 問題 4：五個深度探究的使用方法

上述五節分別處理能帶、材料物性、繞射、顯微／光譜及製程閉環。每節都有雙語說明與可操作練習。記錄推導、原始數據、單位、假設和不確定度；遇到不一致時先檢查模型假設。

The five dives address bands, material properties, diffraction, microscopy and spectroscopy, and the process loop. Each contains bilingual explanation and a practical exercise. Record derivations, raw data, units, assumptions, and uncertainty. Revisit model assumptions when results disagree.

## 問題 5：十個自測解答 / Ten self-test solutions

### 1. Bragg 幾何計算
**題目 / Problem:** $\lambda=0.15406$ nm、$2\theta=40.0^\circ$，一階繞射，求 $d$。
**解 / Solution:** $\theta=20.0^\circ$。$d=\lambda/(2\sin\theta)=0.15406/[2\sin20^\circ]\approx0.225$ nm。單位為長度。把 $2\theta$ 誤當 $\theta$ 代入會造成系統誤差。

### 2. 單一載子電導率
**題目 / Problem:** $n=2.0\times10^{21}$ m$^{-3}$，$\mu=0.020$ m$^2$ V$^{-1}$ s$^{-1}$，求 $\sigma$。
**解 / Solution:** $\sigma=qn\mu$。取 $q=1.602\times10^{-19}$ C，得到 $6.41$ S m$^{-1}$。假設載子均勻且遷移率不隨場變化；多載子系統須加總各通道。

### 3. Beer–Lambert 衰減
**題目 / Problem:** $\alpha=2.0\times10^5$ m$^{-1}$，厚度 $t=100$ nm，忽略反射，求透射比例。
**解 / Solution:** $I/I_0=e^{-\alpha t}$。$t=1.0\times10^{-7}$ m，故 $\alpha t=0.020$，透射約 $0.980$。這不含反射、多重反射或散射。

### 4. 串聯電阻
**題目 / Problem:** 端電壓 $0.50$ V、電流 $10$ mA、串聯電阻 $5\ \Omega$，求器件電壓。
**解 / Solution:** 電阻壓降 $IR_s=0.010\times5=0.050$ V。器件電壓 $V_d=0.50-0.050=0.450$ V。理想二極管方程應使用接面電壓而非端電壓。

### 5. 熱膨脹
**題目 / Problem:** $L=10$ mm、線膨脹係數 $8.0\times10^{-6}$ K$^{-1}$、升溫 $50$ K，求 $\Delta L$。
**解 / Solution:** $\Delta L=\alpha_L L\Delta T$。$L=0.010$ m，得 $4.0\times10^{-6}$ m，即 $4.0\ \mu$m。假設係數近似常數且樣品可自由膨脹。

### 6. Debye 熱容比例
**題目 / Problem:** 在 $T\ll\theta_D$ 區域，溫度加倍，晶格熱容約變幾倍？
**解 / Solution:** 低溫律為 $C_V\propto T^3$，故 $C_V(2T)/C_V(T)=8$。接近 Debye 溫度時不可用純三次方律外推。[7]

### 7. 彈性應力
**題目 / Problem:** $\epsilon=5.0\times10^{-4}$，$E=100$ GPa，求線彈性應力。
**解 / Solution:** $\sigma=E\epsilon=(1.0\times10^{11})(5.0\times10^{-4})=5.0\times10^7$ Pa，即 $50$ MPa。確認應變在線性區，且模數適用於該晶向。

### 8. 薄膜吸收係數
**題目 / Problem:** 忽略反射，厚度 $200$ nm 的膜透射率 $0.50$，求 $\alpha$。
**解 / Solution:** $T=e^{-\alpha t}$，所以 $\alpha=-\ln(T)/t$。取 $t=2.0\times10^{-7}$ m，得 $3.47\times10^6$ m$^{-1}$。未校正反射與干涉時屬表觀吸收係數。

### 9. 片電阻
**題目 / Problem:** $\rho=2.0\times10^{-6}\ \Omega$m，厚度 $100$ nm，求片電阻。
**解 / Solution:** $R_s=\rho/t$。$t=1.0\times10^{-7}$ m，故 $R_s=20\ \Omega/\square$。四點探針降低接觸電阻影響，但仍須處理幾何與厚度均勻性。

### 10. 光電子訊號衰減
**題目 / Problem:** 有效衰減長度 $\lambda_e=2.0$ nm，$z=4.0$ nm 時 $I(z)=I_0e^{-z/\lambda_e}$，求相對訊號。
**解 / Solution:** $I/I_0=e^{-4/2}=e^{-2}\approx0.135$。實際資訊深度依電子能量、材料及幾何而變，不能把此長度當通用常數。

每題先寫模型假設，再代數字並檢查量綱。數值正確但假設不適用，仍不是完整答案。實際樣品還要檢查多相、各向異性、接觸、表面污染及儀器校正。

For every problem, state model assumptions before substituting values and check dimensions. A correct number from an invalid model is incomplete. Real samples also require checks for multiple phases, anisotropy, contacts, surface contamination, and calibration.

## 問題 6：五個資料夾專屬 Mermaid 圖 / Five folder-specific Mermaid diagrams

### 圖 1：材料、量測與器件的課程鏈
```mermaid
graph LR
    P[Process: MBE, MOCVD, PVD, CVD] --> S[Structure and interfaces]
    S --> M[MSPY 5210: material properties]
    M --> C[MSPY 5220: characterization]
    C --> D[MSPY 5001: semiconductor devices]
    D --> F[Device performance]
    F -->|measurement feedback| P
```

### 圖 2：樣品由製程走到模型修正
```mermaid
stateDiagram-v2
    [*] --> AsProcessed
    AsProcessed --> Characterized: XRD / SEM / AFM / XPS
    Characterized --> Fabricated: lithography / etch / deposition
    Fabricated --> Biased: apply V and measure I
    Biased --> Analyzed: compare model and data
    Analyzed --> AsProcessed: revise process hypothesis
```

### 圖 3：按材料問題選擇量測
```mermaid
flowchart TD
    Q[State the materials question] --> R{Target observable?}
    R -->|Crystal phase or spacing| X[XRD: peak positions and intensities]
    R -->|Surface or internal morphology| E{Need surface or transmission view?}
    E -->|Surface| SEM[SEM: surface interaction contrast]
    E -->|Thin internal region| TEM[TEM: image, diffraction, or spectroscopy]
    R -->|Surface chemical state| XP[XPS or UPS: photoelectron energy]
    R -->|Vibrational modes| RA[Raman: frequency shift]
    X --> V[Check depth, resolution, and assumptions]
    SEM --> V
    TEM --> V
    XP --> V
    RA --> V
```

### 圖 4：課程實體及可觀測屬性
```mermaid
classDiagram
    class Material {
      +composition
      +crystalStructure
      +defectDensity
      +temperature_K
    }
    class Semiconductor {
      +bandGap_eV
      +carrierDensity_m3
      +mobility_m2_Vs
    }
    class CharacterizationMethod {
      +samplingDepth_m
      +resolution_m
      +observable
    }
    class ProcessStep {
      +temperature_K
      +depositionOrEtch
      +changesInterface
    }
    class Device {
      +geometry_m
      +current_A
      +voltage_V
      +performanceMetric
    }
    Material <|-- Semiconductor
    ProcessStep --> Material : changes structure
    CharacterizationMethod --> Material : measures evidence
    Semiconductor --> Device : supplies transport properties
    CharacterizationMethod --> Device : verifies performance
```

### 圖 5：XRD 實驗與 Bragg 分析序列
```mermaid
sequenceDiagram
    participant S as Sample
    participant X as X-ray source
    participant G as Goniometer
    participant D as Detector
    participant A as Analysis
    X->>S: illuminate with wavelength lambda (m)
    G->>S: set incidence angle theta (rad)
    S-->>D: diffracted intensity at 2theta
    D->>A: calibrated counts versus angle
    A->>A: fit peak position and background
    A->>A: calculate d = n lambda / (2 sin theta)
    A-->>S: report phase and uncertainty for cross-check
```

## 參考資料 / References

[1]: https://msphy.hkust.edu.hk/program-curriculum "HKUST MSc Physics Program Curriculum"
[2]: https://msphy.hkust.edu.hk/courses-offering "HKUST MSc Physics Courses Offering"
[3]: https://prog-crs.hkust.edu.hk/pgcourse/2025-26/MSPY "HKUST Postgraduate Course Catalog for MSPY 2025-26"
[4]: https://royalsocietypublishing.org/doi/10.1098/rspa.1931.0019 "Bloch Electron Theory in Periodic Potentials"
[5]: https://doi.org/10.1103/PhysRev.78.339 "Shockley, The Theory of p-n Junctions in Semiconductors"
[6]: https://doi.org/10.1098/rspa.1913.0040 "Bragg, The Diffraction of Short Electromagnetic Waves by a Crystal"
[7]: https://doi.org/10.1002/andp.19123441404 "Debye, Zur Theorie der spezifischen Wärmen"
[8]: https://doi.org/10.1002/adem.19920040104 "Ashby, Materials Selection in Mechanical Design"
[9]: https://ocw.mit.edu/courses/3-091-introduction-to-solid-state-chemistry-fall-2018/resources/lecture-15/ "MIT OpenCourseWare Lecture 15: Semiconductors"
