# MSPY 5220 — Experimental Material Characterization 實驗材料表徵

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English | 核心量／判據 Core quantity |
|---|---|---|
| 布拉格衍射 | Bragg diffraction | $n\lambda=2d\sin\theta$ |
| 晶面間距 | Interplanar spacing | $d_{hkl}$ |
| 倒易晶格 | Reciprocal lattice | $\mathbf{G}_{hkl}$ |
| 結構因子 | Structure factor | $F_{hkl}=\sum_j f_j e^{2\pi i(hx_j+ky_j+lz_j)}$ |
| 粉末衍射 | Powder XRD | $\theta$–$2\theta$ scan |
| 掠入射衍射 | Grazing-incidence XRD | fixed small $\omega$ |
| 里特沃爾德精修 | Rietveld refinement | full-profile least squares |
| 謝樂公式 | Scherrer equation | $D=K\lambda/(\beta\cos\theta)$ |
| 微應變展寬 | Microstrain broadening | $\beta\propto\tan\theta$ |
| 威廉森–霍爾圖 | Williamson–Hall plot | size vs strain separation |
| 織構 | Texture | preferred orientation |
| 掃描電鏡 | SEM | secondary / backscattered electrons |
| 透射電鏡 | TEM | transmitted electrons |
| 掃描透射電鏡 | STEM | focused probe raster |
| 高角環形暗場 | HAADF-STEM | intensity roughly $\propto Z^{1.6-2}$ |
| 選區電子衍射 | SAED | aperture-selected diffraction |
| 高分辨透射電鏡 | HRTEM | phase-contrast lattice fringes |
| 能量色散譜 | EDX / EDS | characteristic X-rays |
| 電子能量損失譜 | EELS | inelastic energy loss |
| 聚焦離子束 | FIB | Ga$^+$ milling, implantation risk |
| 原子力顯微鏡 | AFM | cantilever force / deflection |
| 掃描隧穿顯微鏡 | STM | $I\propto e^{-2\kappa z}$ |
| 力–距離曲線 | Force–distance curve | adhesion, modulus models |
| 光電子能譜 | XPS | $E_B=h\nu-E_K-\phi_{\rm spec}$ |
| 化學位移 | Chemical shift | oxidation / bonding state |
| 振起衛星峰 | Shake-up satellite | final-state excitation |
| 非彈性平均自由程 | IMFP | escape depth $\sim3\lambda$ |
| 角分辨 XPS | ARXPS | take-off-angle depth profiling |
| 拉曼散射 | Raman scattering | Stokes / anti-Stokes shift |
| 紅外吸收 | FTIR | dipole-active vibrations |
| 選擇定則 | Selection rules | $\Delta\alpha\neq0$ vs $\Delta\mu\neq0$ |
| 表面增強拉曼 | SERS | plasmonic hot spots |
| 針尖增強拉曼 | TERS | near-field optical antenna |
| 二次離子質譜 | SIMS | sputtered secondary ions |
| 熱重分析 | TGA | mass vs temperature |
| 差示掃描量熱 | DSC | heat flow, $T_g$, melting |
| 四探針法 | Four-point probe | sheet resistance |
| 霍爾效應 | Hall effect | carrier type and density |
| 樣品偽影 | Artifact | charging, drift, beam damage |
| 偵測限 | Detection limit | signal vs background noise |
| 解析度 | Resolution | Rayleigh / information limit |

## 課程定位 Course Orientation

材料表徵不是把樣品放進儀器後讀出一個「答案」，而是設計一條可追溯的證據鏈：探針與材料發生甚麼相互作用、訊號經過哪些幾何與探測器效應、以及同一結論能否被另一種物理機制獨立驗證。X 射線衍射擅長平均晶體結構，電子顯微鏡擅長局域形貌與原子排列，光電子能譜擅長表面化學，拉曼與紅外光譜擅長鍵結振動，原子力顯微鏡擅長表面力與地形；任何單一技術都同時有盲點，專業判斷正是在盲點之間安排互補測量。

Material characterization is not putting a specimen into an instrument and reading off an answer; it is designing a traceable chain of evidence: how the probe interacts with the material, what geometry and detector effects shape the signal, and whether another physical mechanism can independently test the same conclusion. X-ray diffraction excels at average crystal structure, electron microscopy at local morphology and atomic arrangement, photoelectron spectroscopy at surface chemistry, Raman and infrared spectroscopy at bond vibrations, and atomic force microscopy at surface forces and topography; every single technique has blind spots, and professional judgement means arranging complementary measurements across those blind spots.

本課的核心訓練是把「峰位、強度、寬度、形貌、對比」翻譯回物理量，並同時交代不確定度與偽影來源。峰位通常給出晶格、鍵能或振動頻率，強度受結構因子、取向、吸收與探測效率調制，寬度混合了儀器、晶粒尺寸、應變與壽命效應；若不先拆解這些貢獻，精確到小數點後三位的數字只會製造虛假信心。以下各節因此反覆追問同一問題：這個訊號還可以由甚麼其他原因造成，而我用甚麼對照實驗排除它？

The core training in this course is translating peak position, intensity, width, morphology, and contrast back into physical quantities while stating uncertainty and artifact sources. Peak position usually gives lattice spacing, binding energy, or vibrational frequency; intensity is modulated by structure factor, orientation, absorption, and detector efficiency; width mixes instrument, crystallite size, strain, and lifetime effects. Without separating those contributions first, numbers quoted to three decimal places only manufacture false confidence. Every section below therefore asks the same question repeatedly: what else could cause this signal, and what control experiment excludes that alternative?

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：衍射是倒易空間的取樣 Mental Model 1: Diffraction Samples Reciprocal Space

衍射圖案不是晶體的照片，而是散射振幅在倒易空間中的取樣；布拉格定律描述相鄰晶面反射波的相位條件，勞厄條件 $\Delta\mathbf{k}=\mathbf{G}_{hkl}$ 則把同一件事寫成動量守恆。峰位決定晶面間距與晶格參數，系統消光透露平移對稱性與空間群線索，峰強則由結構因子、多重性、洛倫茲–偏振因子、吸收與織構共同決定。理解這一點後，粉末圖中某峰「不見了」便不自動等於該相不存在，也可能只是取向使該晶面族沒有進入衍射幾何。

A diffraction pattern is not a photograph of a crystal but a sampling of scattering amplitude in reciprocal space; Bragg's law states the phase condition for waves reflected from adjacent planes, while the Laue condition $\Delta\mathbf{k}=\mathbf{G}_{hkl}$ expresses the same physics as momentum conservation. Peak positions determine spacings and lattice parameters, systematic absences reveal clues about translational symmetry and space group, and intensities are jointly set by structure factor, multiplicity, Lorentz-polarization factors, absorption, and texture. Once this is understood, a missing powder peak no longer automatically means the phase is absent; orientation may simply have kept that family of planes out of the diffraction geometry.

### 心智模型二：解析度由波長、孔徑與像差共同決定 Mental Model 2: Resolution Is Set by Wavelength, Aperture, and Aberrations

電子波長在 300 kV 時約為 0.00197 nm，即約 1.97 pm，遠小於原子間距，但透射電鏡的實際解析度長期受球差與色差限制，而非波長本身。提高電壓縮短波長並增加穿透力，卻也提高敲出損傷與電離損傷的風險；降低電壓保護脆弱樣品，卻犧牲解析度與訊噪比。掃描電鏡使用較低電壓不是因為「不需要解析度」，而是因為表面二次電子產額、作用體積與充電控制在低電壓下更有利於表面形貌。

The electron wavelength at 300 kV is about 1.97 pm, far smaller than atomic spacings, yet transmission electron microscope resolution was long limited by spherical and chromatic aberration rather than by wavelength itself. Raising voltage shortens wavelength and increases penetration but also raises knock-on and ionization damage risk; lowering voltage protects fragile specimens at the cost of resolution and signal-to-noise ratio. Scanning electron microscopes use lower voltage not because resolution is unneeded, but because secondary-electron yield, interaction volume, and charging control favour surface morphology at lower beam energy.

### 心智模型三：每種光譜都是能量帳本 Mental Model 3: Every Spectrum Is an Energy Ledger

光譜學的共同骨架是能量守恆加選擇定則：XPS 測量光子把芯電子打出後剩下的動能，拉曼測量光子與振動交換能量後的頻移，紅外測量偶極振動直接吸收的光子，EELS 測量入射電子損失的能量。峰位因此對應能級差，峰形記錄壽命、無序與多重激發，峰強則受躍遷矩陣元與佔據數控制。把光譜讀成帳本，便能預測衛星峰、邊緣精細結構與斯托克斯／反斯托克斯不對稱，而不是把每個小峰都誤認為新元素。

The shared skeleton of spectroscopy is energy conservation plus selection rules: XPS measures the kinetic energy left after a photon ejects a core electron, Raman measures the frequency shift after a photon exchanges energy with a vibration, infrared measures photons absorbed directly by dipole-active vibrations, and EELS measures energy lost by the incident electron. Peak position therefore maps to level spacing, peak shape records lifetime, disorder, and multiple excitations, and intensity is governed by transition matrix elements and occupation. Reading a spectrum as a ledger lets one predict satellites, edge fine structure, and Stokes/anti-Stokes asymmetry instead of mistaking every small peak for a new element.

### 心智模型四：表面靈敏度等於逃逸深度問題 Mental Model 4: Surface Sensitivity Is an Escape-Depth Problem

XPS、俄歇電子能譜與 SIMS 之所以表面靈敏，不是因為入射探針只打表面，而是因為出射粒子在固體內強烈散射，只有近表面產生的訊號能不損失特徵能量地逃出。XPS 的資訊深度約為非彈性平均自由程的三倍，典型為數納米；改變出射角可調節有效深度，形成角分辨 XPS。反之，X 射線與高能電子穿透深得多，適合體相平均；選技術前先問「我要的訊號來自多深」，往往比先問解析度更重要。

XPS, Auger electron spectroscopy, and SIMS are surface sensitive not because the incident probe strikes only the surface, but because outgoing particles scatter strongly inside the solid, so only signal generated near the surface escapes without losing its characteristic energy. The XPS information depth is roughly three inelastic mean free paths, typically a few nanometres, and varying the take-off angle tunes the effective depth in angle-resolved XPS. X-rays and high-energy electrons penetrate far deeper and suit bulk averaging; asking how deep the wanted signal comes from is often more important than asking about resolution first.

### 心智模型五：偽影是未被建模的物理 Mental Model 5: Artifacts Are Unmodelled Physics

充電、漂移、束損傷、污染碳、離子束植入、針尖卷積與基線選擇都不是「儀器不乖」，而是真實物理過程在圖像或光譜中留下的簽名。絕緣樣品在 SEM 中變亮閃爍，是表面電位改變二次電子收集；AFM 中所有顆粒看起來同寬，可能是針尖形狀被反覆描摹；XPS 中碳峰無處不在，多半是空氣暴露形成的污染層。高手與新手的差別不在於誰的圖更漂亮，而在於誰能設計電壓、劑量、角度、時間序列等對照，證明特徵隨樣品而非隨測量條件變化。

Charging, drift, beam damage, adventitious carbon, ion implantation, tip convolution, and baseline choice are not the instrument misbehaving; they are real physical processes leaving signatures in an image or spectrum. An insulating specimen flashing bright in the SEM reflects surface potential altering secondary-electron collection; every AFM particle looking the same width may mean the tip shape is being traced repeatedly; a carbon peak everywhere in XPS is usually a contamination layer from air exposure. Experts differ from beginners not in prettier images but in designing voltage, dose, angle, and time-series controls proving a feature follows the specimen rather than the measurement conditions.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：局域原子真相還是統計平均真相 Fundamental Disagreement 1: Local Atomic Truth versus Statistical Average Truth

主張局域成像優先的一方最強論證是：材料失效、催化與界面傳輸往往由少數缺陷、晶界或第二相顆粒決定，平均結構再精確也看不見那個真正控制性能的位置。HAADF-STEM 能逐列分辨重原子，EELS 能在同一位置給出價態，於是「哪個原子在哪裡、處於甚麼化學態」成為可直接檢驗的命題；若只做粉末衍射，稀有但關鍵的局域結構會被主相訊號淹沒。

The strongest argument for local imaging first is that failure, catalysis, and interfacial transport are often controlled by a minority of defects, grain boundaries, or second-phase particles, and a precise average structure cannot see the site that actually controls performance. HAADF-STEM resolves heavy-atom columns one by one and EELS can report valence at the same location, making which atom sits where in what chemical state a directly testable proposition; powder diffraction alone would let rare but decisive local structure be swamped by the majority phase.

主張統計平均優先的一方最強論證是：局域圖像的取樣體積極小，操作者很容易挑選「好看」的區域，把偶然缺陷誤報為材料本徵性質。衍射、熱分析與電學測量平均了巨量晶粒或整個器件，給出的相分數、晶格參數與電阻率才可與宏觀性能定量對照；沒有取樣統計，原子級清晰度反而放大抽樣偏差。成熟做法不是二選一，而是用平均技術定量、用局域技術定位機制，並報告觀察了多少區域。

The strongest argument for statistical averaging first is that local images sample a tiny volume and operators easily select attractive regions, misreporting accidental defects as intrinsic properties. Diffraction, thermal analysis, and electrical measurement average over enormous numbers of grains or a whole device, yielding phase fractions, lattice parameters, and resistivity that can be compared quantitatively with macroscopic performance; without sampling statistics, atomic clarity amplifies selection bias. Mature practice is not choosing one side but quantifying with averaging techniques, locating mechanisms with local techniques, and reporting how many regions were observed.

### 根本分歧二：破壞性製備換取資訊是否值得 Fundamental Disagreement 2: Is Destructive Preparation Worth the Information

支持積極製備的一方指出，許多問題在原始形態下根本無法測量：塊體不透電子，必須減薄到百納米以下；表面被污染層覆蓋，必須濺射或原位解理才能看見本徵化學。聚焦離子束能把特定晶界精確切到電子透明，截面拋光能暴露埋藏界面，這些破壞換來的是其他方法無法提供的空間對應關係。只要記錄製備參數並做對照，製備效應本身可以被表徵和扣除。

Supporters of aggressive preparation note that many questions are simply unmeasurable in the original form: bulk material is opaque to electrons and must be thinned below about a hundred nanometres, and surfaces covered by contamination require sputtering or in-situ cleavage to reveal intrinsic chemistry. Focused ion beams cut a specific grain boundary to electron transparency and cross-section polishing exposes buried interfaces, exchanging destruction for spatial correspondence no other method provides. Provided preparation parameters are recorded and controls are run, preparation effects themselves can be characterized and subtracted.

反對的一方最強論證是：製備改變的正是要測的量。鎵離子植入與非晶化層會改變化學與應變，氬濺射會還原氧化物並優先移除輕元素，電子束會還原、加熱甚至鑽孔，乾燥會使軟物質與水凝膠塌陷。若結論依賴價態、含水結構或原始應力，破壞性路線可能製造出自洽但錯誤的故事。因此低劑量、冷凍、低電壓、非破壞先行與製備梯度對照不是保守，而是證據完整性的一部分。

The strongest opposing argument is that preparation changes exactly the quantity being measured. Gallium implantation and amorphized layers alter chemistry and strain, argon sputtering reduces oxides and preferentially removes light elements, electron beams reduce, heat, and even drill specimens, and drying collapses soft matter and hydrogels. If a conclusion depends on valence, hydrated structure, or original stress, a destructive route can manufacture a self-consistent but false story. Low dose, cryogenic conditions, low voltage, non-destructive measurements first, and preparation-gradient controls are therefore not conservatism but part of evidentiary completeness.

### 根本分歧三：全自動擬合還是物理約束的專家判斷 Fundamental Disagreement 3: Automated Fitting versus Physics-Constrained Expert Judgement

支持自動化的一方強調可重現性與規模：Rietveld 精修、XPS 峰擬合與拉曼基線處理若全靠手感，不同操作者會得到不同相分數與化學態比例，審稿人無從追溯。固定流程、公開參數與不確定度傳播使結果可審計，也使高通量材料篩選成為可能。當模型空間被物理約束清楚定義時，演算法比疲倦的人眼更一致地探索參數空間。

Supporters of automation stress reproducibility and scale: if Rietveld refinement, XPS peak fitting, and Raman baseline treatment depend entirely on feel, different operators obtain different phase fractions and chemical-state ratios that reviewers cannot trace. Fixed pipelines, disclosed parameters, and uncertainty propagation make results auditable and enable high-throughput materials screening. When the model space is clearly defined by physical constraints, algorithms explore parameter space more consistently than a tired human eye.

支持專家判斷的一方指出，自動擬合最危險之處是它總能給出一個數字：錯誤的相模型、任意的峰數與不合理的背景組合也能得到看似不錯的殘差。專家知道哪些衛星峰必須成對出現、哪些自旋–軌道雙峰面積比受物理固定、哪些峰寬不可能小於儀器寬度，並能從殘差形狀看出模型缺了甚麼。分歧的出路是把專家約束寫進自動流程，並保留殘差圖與替代模型比較，而不是在黑箱與手感之間二選一。

Supporters of expert judgement point out that automated fitting is most dangerous because it always returns a number: a wrong phase model, arbitrary peak count, and unreasonable background can still yield respectable residuals. Experts know which satellites must appear in pairs, which spin-orbit doublet area ratios are fixed by physics, and which widths cannot fall below instrumental width, and they read residual shapes to see what the model lacks. The resolution is encoding expert constraints into automated pipelines while retaining residual plots and alternative-model comparisons, rather than choosing between black box and intuition.

## 十個深度問題 Ten Deep Questions

1. 由相鄰晶面路徑差推導布拉格定律，並說明為何粉末圖峰位給晶格、峰寬卻不能直接等同粒徑。Derive Bragg's law from the path difference between adjacent planes and explain why powder peak positions give the lattice while widths do not directly equal particle size.
2. 為何 TEM 常用 200–300 kV 而 SEM 常用 1–30 kV？從波長、作用體積、二次電子產額與損傷四方面回答。Why does TEM commonly use 200–300 kV while SEM uses 1–30 kV? Answer through wavelength, interaction volume, secondary-electron yield, and damage.
3. 推導 AFM 懸臂共振頻率，並解釋品質因子如何影響力靈敏度與響應速度的取捨。Derive the AFM cantilever resonance frequency and explain how quality factor trades force sensitivity against response speed.
4. XPS 振起衛星峰為何出現在主峰的高結合能側？用初態與終態效應解釋化學位移。Why do XPS shake-up satellites appear on the high-binding-energy side of the main peak? Explain chemical shifts through initial- and final-state effects.
5. 由玻爾茲曼佔據推導拉曼斯托克斯／反斯托克斯比，並指出用它測溫時的雷射加熱陷阱。Derive the Raman Stokes/anti-Stokes ratio from Boltzmann occupation and identify the laser-heating trap in Raman thermometry.
6. 為何 EELS 通常比 EDX 更適合輕元素與價態分析，而 EDX 在重元素定量上仍有優勢？Why is EELS usually better for light elements and valence while EDX retains advantages for heavy-element quantification?
7. 如何用威廉森–霍爾法分離尺寸與微應變展寬，前提假設在何時失效？How does the Williamson–Hall method separate size and microstrain broadening, and when do its assumptions fail?
8. SIMS 為何可達 ppb 甚至更低偵測限，卻受基體效應困擾而難以絕對定量？Why can SIMS reach ppb or lower detection limits yet struggle with absolute quantification because of matrix effects?
9. 低能電子衍射斑點如何對應表面二維倒易晶格，重構又如何產生分數級斑點？How do LEED spots map to the two-dimensional surface reciprocal lattice, and how does reconstruction produce fractional-order spots?
10. TERS 如何突破遠場光學衍射極限，其解析度與增強因子分別受甚麼限制？How does TERS break the far-field diffraction limit, and what limits its resolution and enhancement factor respectively?


## Deep Dive 1：X 射線衍射——峰位、峰強與峰寬 Deep Dive 1: X-Ray Diffraction

X 射線波長與原子間距同量級，銅 Kα 線波長為 1.5406 Å，常用粉末衍射掃描 $2\theta$ 約 10° 至 80°。相鄰晶面反射波的路徑差為 $2d\sin\theta$，當它等於波長整數倍時建設性干涉，得到布拉格定律；實驗上通常把一級衍射吸收進晶面指數，因此直接用 $n=1$ 與相應的 $(hkl)$ 標定。峰位精度受樣品位移、透明度、零點誤差與 Kα1/Kα2 雙線影響，宣稱晶格參數變化前必須先用標準樣校正幾何。

X-ray wavelengths are comparable to atomic spacings; copper Kα radiation has wavelength 1.5406 Å and powder scans commonly cover $2\theta$ from about 10° to 80°. The path difference between waves reflected from adjacent planes is $2d\sin\theta$, and constructive interference when it equals an integer number of wavelengths gives Bragg's law; in practice first order is absorbed into the Miller indices, so $n=1$ is used with the corresponding $(hkl)$ label. Peak-position accuracy is affected by specimen displacement, transparency, zero error, and the Kα1/Kα2 doublet, so geometry must be calibrated with a standard before claiming lattice-parameter changes.

$$n\lambda = 2d_{hkl}\sin\theta$$

立方晶系滿足 $1/d^2=(h^2+k^2+l^2)/a^2$，面心立方只允許 $h,k,l$ 全奇或全偶的反射，體心立方要求 $h+k+l$ 為偶數，這些系統消光來自晶胞內原子的相位相消。Rietveld 精修把整個圖譜建模為背景、峰形、晶格、原子位置、佔據率與織構的函數並做最小二乘擬合，其力量在於同時使用所有峰，其風險在於錯誤模型也能收斂；報告時應同時給出殘差圖、加權因子與替代相模型的比較，而非只報一個擬合優度數字。

Cubic crystals obey $1/d^2=(h^2+k^2+l^2)/a^2$; face-centred cubic allows only reflections with $h,k,l$ all odd or all even, while body-centred cubic requires $h+k+l$ even, these systematic absences arising from phase cancellation among atoms in the cell. Rietveld refinement models the whole pattern as a function of background, peak shape, lattice, atomic positions, occupancies, and texture and fits by least squares; its strength is using all peaks simultaneously and its risk is that a wrong model can still converge. Reports should include the residual plot, weighted factors, and comparison with alternative phase models rather than a single goodness-of-fit number.

峰寬包含儀器展寬、晶粒尺寸展寬與微應變展寬，謝樂公式只在扣除儀器寬度、且應變可忽略時才給出相干衍射域尺寸，該尺寸一般小於或等於顆粒尺寸，因為一個顆粒可含多個晶疇。尺寸展寬隨 $1/\cos\theta$ 變化，應變展寬隨 $\tan\theta$ 變化，威廉森–霍爾圖正是利用這種角度依賴把兩者分開；各向異性尺寸或應變會使數據點系統性偏離直線，此時強行線性擬合會給出誤導性的平均值。

Peak width contains instrumental broadening, crystallite-size broadening, and microstrain broadening; the Scherrer equation gives the coherent diffraction domain size only after instrumental width is removed and when strain is negligible, and that size is generally less than or equal to particle size because one particle may contain several domains. Size broadening varies as $1/\cos\theta$ while strain broadening varies as $\tan\theta$, and the Williamson–Hall plot exploits exactly this angular dependence to separate them; anisotropic size or strain makes points deviate systematically from a straight line, and forcing a linear fit then yields a misleading average.

$$D = \frac{K\lambda}{\beta\cos\theta}, \qquad \beta\cos\theta = \frac{K\lambda}{D} + 4\varepsilon\sin\theta$$

薄膜與表面問題常用掠入射幾何固定小入射角以限制穿透深度，織構問題則需要極圖或二維探測器而非單一 $\theta$–$2\theta$ 掃描，因為後者只取樣與樣品表面平行的晶面。應變測量利用峰位移動 $\varepsilon=\Delta d/d$，但溫度膨脹、成分變化與殘餘應力都能移動峰位，必須用溫度控制、成分分析或 $\sin^2\psi$ 法區分。衍射的正確讀法永遠是：先問幾何取樣了哪些晶粒，再問峰形被甚麼展寬，最後才談相與晶格。

Thin-film and surface problems often use grazing-incidence geometry at a fixed small angle to limit penetration depth, while texture problems need pole figures or two-dimensional detectors rather than a single $\theta$–$2\theta$ scan, because the latter samples only planes parallel to the specimen surface. Strain measurement uses peak shifts through $\varepsilon=\Delta d/d$, but thermal expansion, composition change, and residual stress all shift peaks, so temperature control, composition analysis, or the $\sin^2\psi$ method must separate them. The correct reading of diffraction is always: first ask which grains the geometry sampled, then what broadened the peaks, and only then discuss phase and lattice.

```mermaid
flowchart TD
    A[Raw powder pattern] --> B[Calibrate zero and displacement]
    B --> C[Subtract background, strip K-alpha2]
    C --> D{Peak positions match a phase?}
    D -->|Yes| E[Rietveld full-profile refinement]
    D -->|No| F[Check texture and grazing geometry]
    E --> G[Lattice, phase fraction, occupancy]
    E --> H[Williamson-Hall size and strain]
    F --> I[Pole figure or 2D detector]
    G --> J[Residual plot and alternative models]
    H --> J
    I --> J
```

## Deep Dive 2：電子顯微鏡——SEM、TEM 與 STEM Deep Dive 2: Electron Microscopy

相對論電子波長由德布羅意關係給出，100、200、300 kV 對應波長約為 3.70、2.51、1.97 pm；未校正透射電鏡的點解析度受球差限制在約 0.2 nm 量級，球差校正後資訊極限可達約 0.05 nm 量級，但實際可見細節還受樣品厚度、漂移、劑量與對比傳遞函數限制。高分辨像中的條紋是相位對比干涉圖，不是原子位置的直接照片，離焦量改變會使對比反轉，嚴肅的結構判定需要像模擬與離焦序列對照。

The relativistic electron wavelength follows the de Broglie relation, with 100, 200, and 300 kV corresponding to about 3.70, 2.51, and 1.97 pm; uncorrected TEM point resolution is limited by spherical aberration to roughly 0.2 nm, and after aberration correction the information limit can reach about 0.05 nm, although visible detail still depends on specimen thickness, drift, dose, and the contrast transfer function. Fringes in high-resolution images are phase-contrast interference patterns, not direct photographs of atom positions, and changing defocus can reverse contrast, so serious structure determination needs image simulation and defocus-series comparison.

$$\lambda = \frac{h}{\sqrt{2m_0 eV\left(1+\dfrac{eV}{2m_0c^2}\right)}}$$

SEM 以聚焦電子束逐點掃描表面，二次電子主要來自近表面數納米，給出地形對比；背散射電子產額隨原子序數增加，給出成分對比；特徵 X 射線給出 EDX 成分。加速電壓越高，作用體積越大，表面細節被深層訊號稀釋且絕緣樣品充電更嚴重，因此奈米結構表面成像常降至 1–5 kV，並配合薄導電鍍層或低真空模式。鍍金改善導電卻增加顆粒狀紋理並掩蓋細小特徵，鍍碳干擾碳成分分析，選擇鍍層前要先想清楚要測甚麼。

SEM scans a focused electron beam point by point across the surface; secondary electrons escape mainly from the top few nanometres and give topographic contrast, backscattered-electron yield rises with atomic number and gives compositional contrast, and characteristic X-rays give EDX composition. Higher voltage enlarges the interaction volume, diluting surface detail with deep signal and worsening charging of insulators, so nanostructured surfaces are often imaged at 1–5 kV with a thin conductive coating or low-vacuum mode. Gold coating improves conduction but adds granular texture and hides fine features, while carbon coating interferes with carbon analysis, so the coating choice must follow what is to be measured.

TEM 要求電子穿透樣品，厚度通常需在約一百納米以下，製備方法包括電解雙噴、離子研磨與聚焦離子束切割；FIB 定位精確但留下鎵植入與非晶損傷層，低電壓清洗可減輕卻不能完全消除。選區電子衍射給出局域晶體取向與相，暗場像用單一衍射斑成像以凸顯特定晶粒或缺陷，STEM 的 HAADF 像強度近似隨原子序數的 1.6 至 2 次方增加，適合定位重原子柱，卻幾乎看不見鋰、氧等輕元素，輕元素位置需配合環形明場像或 EELS。

TEM requires electrons to pass through the specimen, so thickness usually must stay below about a hundred nanometres, with preparation by electropolishing, ion milling, or focused-ion-beam lift-out; FIB is precisely targeted but leaves gallium implantation and an amorphous damage layer that low-voltage cleaning reduces without fully removing. Selected-area electron diffraction gives local crystal orientation and phase, dark-field imaging uses a single diffraction spot to highlight specific grains or defects, and STEM HAADF intensity rises roughly as atomic number to the power 1.6 to 2, suiting heavy-atom columns while barely showing light elements such as lithium and oxygen, whose positions need annular bright-field imaging or EELS.

EDX 探測芯電子被打出後外層電子填補空穴放出的特徵 X 射線，適合快速元素面掃描，但輕元素 X 射線能量低、易被吸收且螢光產額低，偵測限通常在約 0.1–1 at% 量級且依條件而異。EELS 直接測量透射電子損失的能量，碳、氮、氧 K 邊清晰，近邊精細結構還反映鍵結與價態，能量解析度經單色化可達約 0.1 eV 量級；代價是需要薄樣品、多次散射會扭曲邊形，且定量需扣除冪律背景。兩者互補而非互斥，同一 STEM 探針位置同時採集兩種訊號已是常規。

EDX detects characteristic X-rays emitted when an outer electron fills a core hole, suiting rapid elemental mapping, but light-element X-rays are low in energy, easily absorbed, and low in fluorescence yield, with detection limits typically around 0.1–1 at% depending on conditions. EELS measures energy lost by transmitted electrons directly; carbon, nitrogen, and oxygen K edges are clear, near-edge fine structure reflects bonding and valence, and monochromated energy resolution reaches about 0.1 eV, at the cost of requiring thin specimens, multiple scattering distorting edge shapes, and power-law background subtraction for quantification. The two are complementary rather than exclusive, and collecting both at the same STEM probe position is now routine.

```mermaid
flowchart LR
    A[Electron gun] --> B{Accelerating voltage}
    B -->|1-30 kV SEM| C[Secondary electrons: topography]
    B -->|1-30 kV SEM| D[Backscattered: Z contrast]
    B -->|80-300 kV TEM| E[Phase contrast HRTEM]
    B -->|80-300 kV TEM| F[SAED diffraction]
    B -->|STEM probe| G[HAADF heavy columns]
    B -->|STEM probe| H[EELS valence and light elements]
    C --> I[Check charging and coating]
    E --> J[Simulate defocus series]
    G --> K[Pair with ABF for light atoms]
```


## Deep Dive 3：光譜學——XPS、拉曼與 FTIR Deep Dive 3: Spectroscopy — XPS, Raman, and FTIR

XPS 用單色 X 射線打出芯電子，由動能反推結合能；鋁 Kα 光子能量為 1486.6 eV，鎂 Kα 為 1253.6 eV，能譜儀功函需以金或銅標準校準。結合能隨氧化態升高而增加，因為價電子減少使芯電子感受到更強的有效核吸引，此為初態效應；光電離後周圍電子弛豫屏蔽空穴則降低表觀結合能，此為終態效應，兩者方向相反，故化學位移不能只用「電荷多少」一語帶過。絕緣樣品充電會使所有峰整體移動，以污染碳 C 1s 設為 284.8 eV 校正只是慣例而非物理定律，碳化學態不同時會引入系統誤差。

XPS ejects core electrons with monochromatic X-rays and infers binding energy from kinetic energy; aluminium Kα photons carry 1486.6 eV and magnesium Kα 1253.6 eV, and the spectrometer work function is calibrated against gold or copper standards. Binding energy rises with oxidation state because fewer valence electrons let core electrons feel stronger effective nuclear attraction, the initial-state effect; relaxation of surrounding electrons screening the hole after photoionization lowers apparent binding energy, the final-state effect, and since the two oppose each other chemical shifts cannot be reduced to charge alone. Charging of insulators shifts all peaks together, and setting adventitious-carbon C 1s to 284.8 eV is a convention rather than a physical law that introduces systematic error when carbon chemistry differs.

$$E_B = h\nu - E_K - \phi_{\rm spec}$$

振起衛星峰源於光電離同時激發價電子，例如芳香化合物碳 1s 主峰高結合能側約 6–8 eV 處的 π→π* 振起；因為額外激發消耗能量，出射電子動能較低，表觀結合能較高，所以衛星在高結合能側而非低側。過渡金屬的衛星強度與位置是價態指紋，鐵、鎳、銅的氧化態判定常依賴衛星形狀而非只看主峰位置。峰擬合必須施加自旋–軌道雙峰間距與面積比約束，例如 2p 雙峰面積比接近 2:1，否則任意加峰總能「改善」殘差卻失去化學意義。

Shake-up satellites arise when photoionization simultaneously excites a valence electron, for example the π→π* shake-up about 6–8 eV on the high-binding-energy side of the carbon 1s main peak in aromatic compounds; because the extra excitation consumes energy, the outgoing electron has lower kinetic energy and higher apparent binding energy, placing satellites on the high-binding-energy side. Transition-metal satellite intensity and position fingerprint valence states, and iron, nickel, and copper oxidation assignments often rely on satellite shape rather than main-peak position alone. Peak fitting must enforce spin-orbit doublet spacing and area-ratio constraints, such as the near 2:1 ratio for 2p doublets, otherwise adding arbitrary peaks always improves residuals while losing chemical meaning.

拉曼散射是光子與振動的非彈性交換：斯托克斯過程把能量交給振動，出射光子紅移；反斯托克斯過程從已激發振動取能量，出射光子藍移。反斯托克斯強度受熱佔據控制，溫度越高越強，兩者比值因此可測溫，但雷射本身加熱樣品、共振增強與探測效率差異都會扭曲比值。拉曼活性要求振動改變極化率，紅外活性要求振動改變偶極矩，具反演對稱的分子遵守互斥原則，兩種光譜互補而非重複。

Raman scattering is inelastic exchange between photons and vibrations: the Stokes process gives energy to a vibration and red-shifts the outgoing photon, while the anti-Stokes process takes energy from an already excited vibration and blue-shifts it. Anti-Stokes intensity is controlled by thermal occupation and grows with temperature, so their ratio can measure temperature, although laser heating itself, resonance enhancement, and detector-efficiency differences distort the ratio. Raman activity requires a vibration to change polarizability and infrared activity requires it to change dipole moment; centrosymmetric molecules obey mutual exclusion, making the two spectroscopies complementary rather than redundant.

$$\frac{I_S}{I_{aS}} = \left(\frac{\nu_0-\nu_v}{\nu_0+\nu_v}\right)^4 \exp\left(\frac{hc\tilde{\nu}_v}{k_B T}\right)$$

二維材料的拉曼指紋廣泛用於層數與應變判定：石墨烯 G 峰約在 1580 cm$^{-1}$、2D 峰約在 2700 cm$^{-1}$ 且形狀隨層數改變，二硫化鉬的面內與面外模式間距隨層數增加，六方氮化硼主峰約在 1370 cm$^{-1}$。然而摻雜、應變與溫度同樣移動峰位，單看一個峰位宣稱應變大小是常見錯誤，至少應同時追蹤兩個模式並用其不同響應方向解耦。FTIR 則擅長羥基、羰基等極性鍵與薄膜厚度干涉條紋，水蒸氣與二氧化碳吸收是常見背景偽影，吹掃與背景扣除的時機決定數據品質。

Raman fingerprints of two-dimensional materials are widely used for layer number and strain: graphene shows the G peak near 1580 cm$^{-1}$ and the 2D peak near 2700 cm$^{-1}$ whose shape changes with layer count, molybdenum disulfide mode spacing grows with layer number, and hexagonal boron nitride peaks near 1370 cm$^{-1}$. Doping, strain, and temperature all shift peaks, however, so claiming strain magnitude from one peak position is a common error; at least two modes should be tracked and decoupled through their different response directions. FTIR excels at polar bonds such as hydroxyl and carbonyl groups and at thin-film interference fringes, while water vapour and carbon dioxide absorption are common background artifacts whose purge and background timing determine data quality.

SERS 利用金、銀奈米結構的局域表面電漿共振把近場強度提高數個數量級，拉曼訊號近似隨場強四次方增強，熱點處增強可達 $10^6$ 量級甚至更高，但熱點分佈極不均勻，定量重現性是其長期難題。TERS 把金屬針尖當作光學天線把場局域到針尖半徑量級，空間解析度可達十至數十納米，代價是訊號弱、針尖退化與形貌串擾。兩者證明光學解析度極限是遠場傳播的限制，而非光與物質作用本身的限制。

SERS uses localized surface plasmon resonance in gold and silver nanostructures to raise near-field intensity by orders of magnitude; Raman signal scales roughly with the fourth power of field, and hot-spot enhancement can reach $10^6$ or more, but hot-spot distribution is extremely non-uniform and quantitative reproducibility remains its long-standing difficulty. TERS uses a metal tip as an optical antenna confining the field to roughly the tip radius, reaching spatial resolution of tens of nanometres at the cost of weak signal, tip degradation, and topographic cross-talk. Both prove the optical resolution limit constrains far-field propagation, not light-matter interaction itself.

```mermaid
sequenceDiagram
    participant P as Photon or electron probe
    participant S as Sample
    participant D as Detector
    P->>S: XPS photon 1486.6 eV
    S-->>D: Core electron, kinetic energy
    P->>S: Raman laser photon
    S-->>D: Stokes and anti-Stokes photons
    P->>S: FTIR infrared photon
    S-->>D: Absorbed dipole-active modes
    Note over S,D: Compare selection rules before assigning peaks
```

## Deep Dive 4：掃描探針——AFM 與 STM Deep Dive 4: Scanning Probes — AFM and STM

AFM 以懸臂偏折或共振頻移測量針尖–樣品力，接觸模式解析度高但橫向摩擦可損傷軟樣品，輕敲模式以振盪振幅衰減回饋、較溫和，非接觸頻率調制模式在真空中可達原子解析度。懸臂是簡諧振子，共振頻率由剛度與有效質量決定；品質因子越高，熱雜訊限制的力靈敏度越好，但響應越慢、掃描越易受振動與漂移影響，空氣中品質因子通常只有數百，真空中可達 $10^4$ 以上。qPlus 感測器以高剛度石英音叉抑制跳入接觸，實現絕緣表面真正的原子解析度。

AFM measures tip-sample force through cantilever deflection or resonance-frequency shift; contact mode is high resolution but lateral friction can damage soft specimens, tapping mode feeds back on oscillation-amplitude damping and is gentler, and non-contact frequency-modulation mode reaches atomic resolution in vacuum. The cantilever is a harmonic oscillator whose resonance frequency is set by stiffness and effective mass; higher quality factor improves thermally limited force sensitivity but slows response and increases vulnerability to vibration and drift, with quality factors of only a few hundred in air and above $10^4$ in vacuum. The qPlus sensor uses a stiff quartz tuning fork to suppress jump-to-contact, achieving true atomic resolution on insulating surfaces.

$$f_0 = \frac{1}{2\pi}\sqrt{\frac{k}{m_{\rm eff}}}, \qquad Q = \frac{f_0}{\Delta f}$$

AFM 高度圖是針尖形狀與樣品地形的卷積，陡峭側壁與窄溝槽會被針尖半徑展寬，顆粒橫向尺寸系統性偏大而高度相對可靠；雙針尖會使每個特徵重複出現，掃描方向旋轉九十度是快速診斷法。力–距離曲線可提取黏附力與楊氏模量，但接觸力學模型如 Hertz 或 DMT 的選擇、針尖半徑校準與壓入深度都會改變模量數值，報告模量而不報模型與校準等於沒有報告。開爾文探針力顯微鏡測量接觸電位差，把形貌與表面電位分開，適合功函與摻雜對比。

AFM height images convolve tip shape with specimen topography; steep sidewalls and narrow trenches are broadened by tip radius, particle lateral size is systematically overestimated while height is relatively reliable, and a double tip repeats every feature, with ninety-degree scan rotation as a rapid diagnostic. Force-distance curves yield adhesion and Young's modulus, but the contact-mechanics model choice such as Hertz or DMT, tip-radius calibration, and indentation depth all change modulus values, so reporting modulus without model and calibration is reporting nothing. Kelvin probe force microscopy measures contact potential difference, separating topography from surface potential for work-function and doping contrast.

STM 測量針尖與導電樣品間的隧穿電流，電流隨間距指數衰減，衰減常數由勢壘高度決定，典型功函約 4 eV 時衰減長度約為 0.05 nm 量級，間距改變 0.1 nm 使電流改變約一個數量級，這正是其原子級垂直靈敏度的來源。恆流像混合了地形與局域電子態密度，同一原子在不同偏壓下可顯亮或顯暗，掃描隧穿光譜以 $dI/dV$ 探測局域態密度，把成像升級為電子結構測量。STM 只能用於導電或薄絕緣層樣品，針尖狀態不可控是其重現性難題。

STM measures tunnelling current between tip and conducting specimen; current decays exponentially with gap, the decay constant set by barrier height, and for a typical work function near 4 eV the decay length is about 0.05 nm, so a 0.1 nm gap change alters current by roughly an order of magnitude, the source of its atomic vertical sensitivity. Constant-current images mix topography with local density of states, the same atom appearing bright or dark at different bias, while scanning tunnelling spectroscopy probes local density of states through $dI/dV$, upgrading imaging into electronic-structure measurement. STM works only on conductors or thin insulating layers, and uncontrolled tip state is its reproducibility challenge.

$$I \propto V\,\rho_s(E_F)\,\rho_t(E_F)\,e^{-2\kappa z}, \qquad \kappa = \frac{\sqrt{2m\phi}}{\hbar}$$

```mermaid
stateDiagram-v2
    [*] --> Far: z above 100 nm
    Far --> Attractive: van der Waals regime
    Attractive --> Tapping: amplitude feedback
    Attractive --> NonContact: frequency shift feedback
    Tapping --> Contact: setpoint too low
    Contact --> Damaged: lateral friction on soft sample
    NonContact --> AtomicResolution: vacuum high Q
    AtomicResolution --> [*]
```

## Deep Dive 5：熱、電學表徵與多技術相關 Deep Dive 5: Thermal, Electrical, and Multi-Technique Correlation

熱分析回答材料在溫度變化時發生甚麼：熱重分析記錄質量隨溫度變化，分解、氧化與溶劑損失各有特徵溫區；差示掃描量熱記錄熱流，玻璃轉變呈階梯、熔融呈吸熱峰、結晶呈放熱峰，峰面積給出焓變。升溫速率改變表觀轉變溫度，氣氛決定氧化或惰性路徑，樣品量與坩堝熱接觸影響基線；報告轉變溫度而不報速率與氣氛，數字便無法與文獻比較。熱膨脹與熱導率測量進一步把結構變化與器件熱管理連接起來。

Thermal analysis answers what happens as temperature changes: thermogravimetric analysis records mass versus temperature, with decomposition, oxidation, and solvent loss in characteristic ranges; differential scanning calorimetry records heat flow, with glass transition as a step, melting as an endothermic peak, and crystallization as an exothermic peak whose area gives enthalpy change. Heating rate shifts apparent transition temperatures, atmosphere decides oxidation versus inert pathways, and specimen mass and crucible contact affect baselines; reporting a transition temperature without rate and atmosphere makes the number incomparable with literature. Thermal expansion and conductivity measurements further connect structural change to device thermal management.

電學表徵從四探針法開始：外側探針通電流、內側探針測電壓，消除接觸電阻，薄膜片電阻由電壓電流比乘幾何因子得到，電阻率再乘膜厚。霍爾效應在磁場中產生橫向電壓，符號給載子類型、大小給載子濃度，結合電阻率得遷移率；但多載子、非均勻膜厚與接觸錯位都會扭曲結果，范德堡幾何與磁場反轉平均是標準對照。溫度依賴電阻區分金屬、半導體與跳躍傳導，活化能提取必須先確認傳導機制而非盲目畫阿倫尼烏斯圖。

Electrical characterization starts with the four-point probe: outer probes carry current and inner probes sense voltage, eliminating contact resistance; thin-film sheet resistance follows from the voltage-current ratio times a geometric factor, and resistivity multiplies by film thickness. The Hall effect produces transverse voltage in a magnetic field whose sign gives carrier type and magnitude gives carrier density, combining with resistivity for mobility; multiple carriers, non-uniform thickness, and contact misalignment distort results, with van der Pauw geometry and field-reversal averaging as standard controls. Temperature-dependent resistance distinguishes metals, semiconductors, and hopping conduction, and activation-energy extraction must first confirm the conduction mechanism rather than blindly drawing an Arrhenius plot.

$$R_s = \frac{\pi}{\ln 2}\frac{V}{I}, \qquad V_H = \frac{IB}{n e t}$$

多技術相關的紀律是讓每種技術回答它最擅長的問題，並在交界處互相驗證：XRD 給相與晶格，SEM 給形貌與尺寸分佈，TEM 給局域缺陷與界面，XPS 給表面化學，拉曼給鍵結與應變，電學給功能結果。當結論互相矛盾時，矛盾本身是資訊——例如 XRD 顯示單相而 TEM 發現第二相奈米顆粒，說明第二相含量低於衍射偵測限卻可能主導催化。樣品製備順序應由非破壞到破壞，先光學與衍射，後電子束與濺射，並為每一步保留未處理對照樣。

The discipline of multi-technique correlation is letting each technique answer what it does best and cross-checking at the boundaries: XRD gives phase and lattice, SEM gives morphology and size distribution, TEM gives local defects and interfaces, XPS gives surface chemistry, Raman gives bonding and strain, and electrical measurement gives functional outcome. When conclusions conflict, the conflict itself is information; XRD showing a single phase while TEM finds second-phase nanoparticles means the second phase lies below the diffraction detection limit yet may dominate catalysis. Preparation order should run from non-destructive to destructive, optics and diffraction before electron beams and sputtering, keeping an untreated control specimen for every step.

SIMS 以一次離子束濺射表面並以質譜分析二次離子，單離子可被電子倍增器偵測，偵測限可達 ppb 甚至更低，深度剖析解析度可達納米量級；但二次離子產率強烈依賴基體成分，同一元素在不同基體中產率可差數個數量級，絕對定量需要同基體標準樣。XPS 偵測限約在 0.1 at% 量級卻定量可靠，兩者對比說明靈敏度與定量準確度是不同軸線，選技術時必須分開評估。低能電子衍射則以約 20–500 eV 電子探測表面二維週期性，重構產生分數級斑點，斑點強度隨能量變化曲線可精修表面原子位置。

SIMS sputters the surface with a primary ion beam and mass-analyses secondary ions; single ions are detectable by electron multipliers, detection limits reach ppb or lower, and depth-profiling resolution reaches the nanometre scale, but secondary-ion yield depends strongly on matrix composition, varying by orders of magnitude for the same element in different matrices, so absolute quantification needs matrix-matched standards. XPS detection limits sit near 0.1 at% yet quantification is reliable, and the contrast shows sensitivity and quantitative accuracy are different axes to evaluate separately when choosing techniques. Low-energy electron diffraction probes surface two-dimensional periodicity with roughly 20–500 eV electrons; reconstruction produces fractional-order spots, and spot intensity-versus-energy curves refine surface atom positions.

```mermaid
mindmap
  root((Characterization plan))
    Structure
      XRD phase and lattice
      SAED local orientation
      LEED surface periodicity
    Morphology
      SEM surface and size
      TEM defects and interfaces
      AFM height and force
    Chemistry
      XPS surface valence
      Raman and FTIR bonding
      SIMS trace depth profile
    Function
      Four-point probe and Hall
      TGA and DSC thermal
      PL optical response
```


## 十道詳解 Ten Worked Solutions

### 詳解 1：由銅 (111) 峰求晶格參數 Solution 1: Lattice Parameter from the Copper (111) Peak

銅粉末圖中面心立方 (111) 峰位於 $2\theta=43.3°$，銅 Kα 波長為 1.5406 Å。先取布拉格角 $\theta=21.65°$，由布拉格定律得晶面間距 $d_{111}=\lambda/(2\sin\theta)=1.5406/(2\times0.3689)\approx2.088$ Å。立方晶系 $d_{111}=a/\sqrt{3}$，故 $a=2.088\times1.732\approx3.617$ Å，與室溫文獻值約 3.615 Å 一致；若計算得到 3.56 Å，通常是正弦值或角度減半步驟出錯，而非樣品真的收縮了百分之一點五。

The face-centred cubic (111) peak of copper powder lies at $2\theta=43.3°$ with copper Kα wavelength 1.5406 Å. Taking the Bragg angle $\theta=21.65°$, Bragg's law gives spacing $d_{111}=\lambda/(2\sin\theta)=1.5406/(2\times0.3689)\approx2.088$ Å. For a cubic crystal $d_{111}=a/\sqrt{3}$, so $a=2.088\times1.732\approx3.617$ Å, consistent with the room-temperature literature value near 3.615 Å; obtaining 3.56 Å usually signals an error in the sine value or angle-halving step rather than the specimen truly contracting by one and a half percent.

單峰定晶格只適合已知立方相的快速核對，正式報告應使用多個峰並以最小二乘或 Rietveld 精修同時擬合零點與樣品位移，因為位移誤差造成的峰移隨 $\cos\theta$ 變化，高角峰對晶格參數的約束更強。峰強比偏離標準卡時先檢查織構與顆粒統計：粗顆粒樣品中進入衍射條件的晶粒太少，峰強會隨裝樣方式劇烈變化，研磨、旋轉樣品與毛細管幾何都是對策。

A single peak suffices only for a quick check of a known cubic phase; formal reports should use multiple peaks with least squares or Rietveld refinement fitting zero error and specimen displacement simultaneously, because displacement-induced shifts vary as $\cos\theta$ and high-angle peaks constrain the lattice parameter more strongly. When intensity ratios deviate from the reference card, check texture and grain statistics first: in coarse-grained specimens too few grains meet the diffraction condition and intensities vary wildly with mounting, with grinding, specimen spinning, and capillary geometry as remedies.

### 詳解 2：謝樂公式估算矽奈米晶尺寸 Solution 2: Scherrer Size of Silicon Nanocrystals

矽 (111) 峰位於 $2\theta\approx28.4°$，即 $\theta=14.2°$，測得半峰全寬為 1.2°，儀器寬度經標準樣測得約 0.1°。先把寬度換成弧度：$\beta_{\rm obs}=1.2°\times\pi/180\approx0.0209$ rad，扣除儀器貢獻後約為 0.0208 rad 量級。取形狀因子 $K=0.9$、$\lambda=0.15406$ nm，得 $D=0.9\times0.15406/(0.0208\times\cos14.2°)\approx6.9$ nm；注意單位換算若把 Å 誤作 nm，答案會差十倍而得到約 69 nm，這是最常見的謝樂計算錯誤。

The silicon (111) peak lies near $2\theta\approx28.4°$, so $\theta=14.2°$, with measured full width at half maximum 1.2° and instrumental width about 0.1° from a standard. Converting to radians gives $\beta_{\rm obs}=1.2°\times\pi/180\approx0.0209$ rad, and removing the instrumental contribution leaves roughly 0.0208 rad. With shape factor $K=0.9$ and $\lambda=0.15406$ nm, $D=0.9\times0.15406/(0.0208\times\cos14.2°)\approx6.9$ nm; confusing ångströms with nanometres inflates the answer tenfold to about 69 nm, the most common Scherrer arithmetic error.

所得 6.9 nm 是相干衍射域尺寸而非必然的顆粒直徑，孿晶與堆垛層錯會把一個顆粒切成數個相干域，TEM 顆粒尺寸因此常大於謝樂尺寸。若微應變不可忽略，單峰謝樂會低估尺寸，必須用多峰威廉森–霍爾分析分離應變；寬度超過約 2° 時峰形與背景的區分變得主觀，尺寸小於約 2 nm 時布拉格峰本身趨於消失，應改用小角散射或電子顯微鏡。

The resulting 6.9 nm is the coherent diffraction domain size, not necessarily particle diameter; twins and stacking faults divide one particle into several coherent domains, so TEM particle size often exceeds the Scherrer size. If microstrain is non-negligible, single-peak Scherrer analysis underestimates size and multi-peak Williamson–Hall analysis must separate strain; beyond about 2° width, peak-background separation becomes subjective, and below roughly 2 nm Bragg peaks themselves fade, calling for small-angle scattering or electron microscopy instead.

### 詳解 3：TEM 波長與謝爾策解析度 Solution 3: TEM Wavelength and Scherzer Resolution

300 kV 電子的相對論波長約為 1.97 pm，比原子間距小兩個數量級，但未校正物鏡球差係數約為 1 mm 時，謝爾策點解析度由球差與離焦平衡決定，近似式 $d\approx0.66\,C_s^{1/4}\lambda^{3/4}$。代入 $C_s=10^6$ nm 與 $\lambda=0.00197$ nm，得 $d\approx0.66\times31.6\times0.00936\approx0.20$ nm，這解釋了為何波長雖小、未校正電鏡卻只能分辨約 0.2 nm 的晶格條紋。

The relativistic wavelength of 300 kV electrons is about 1.97 pm, two orders of magnitude below atomic spacings, yet with an uncorrected objective spherical-aberration coefficient near 1 mm the Scherzer point resolution is set by balancing spherical aberration against defocus, approximately $d\approx0.66\,C_s^{1/4}\lambda^{3/4}$. Substituting $C_s=10^6$ nm and $\lambda=0.00197$ nm gives $d\approx0.66\times31.6\times0.00936\approx0.20$ nm, explaining why uncorrected microscopes resolve only about 0.2 nm lattice fringes despite the tiny wavelength.

球差校正把有效 $C_s$ 降至約 0.01 mm 量級，同一公式給出約 0.06 nm，與校正電鏡約 0.05 nm 量級的資訊極限相符；但色差、樣品漂移、束損傷劑量上限與探測器量子效率共同決定實際可用解析度，脆弱材料在達到資訊極限前已被電子束改變。選電壓因此是解析度與損傷的談判：石墨烯等耐輻射材料可用 80 kV 以下避免敲出損傷，生物與有機樣品則靠冷凍與低劑量成像換取結構保真。

Aberration correction reduces effective $C_s$ to roughly 0.01 mm, and the same formula gives about 0.06 nm, matching the roughly 0.05 nm information limit of corrected microscopes; chromatic aberration, specimen drift, beam-damage dose limits, and detector quantum efficiency jointly decide usable resolution, and fragile materials are altered by the beam before reaching the information limit. Voltage choice is therefore a negotiation between resolution and damage: radiation-hard materials such as graphene use 80 kV or below to avoid knock-on damage, while biological and organic specimens trade cryogenic low-dose imaging for structural fidelity.

### 詳解 4：XPS 化學位移與逃逸深度 Solution 4: XPS Chemical Shift and Escape Depth

氧化鐵中 Fe 2p$_{3/2}$ 主峰結合能比金屬鐵高約 3–4 eV，並伴隨高結合能側約 8 eV 處的衛星峰。初態上，Fe$^{3+}$ 價電子被氧吸引，芯電子感受更強有效核電荷而結合更緊；終態上，金屬自由電子屏蔽空穴更有效，進一步拉開兩者差距。判定氧化態應同時使用主峰位置、衛星形狀與俄歇參數，後者結合光電子結合能與俄歇動能，對充電校正不敏感，是區分化學態的穩健工具。

The Fe 2p$_{3/2}$ main peak in iron oxide lies about 3–4 eV higher in binding energy than in metallic iron, accompanied by a satellite roughly 8 eV on the high-binding-energy side. In the initial state, oxygen draws valence electrons from Fe$^{3+}$, so core electrons feel stronger effective nuclear charge and bind more tightly; in the final state, metallic free electrons screen the hole more effectively, widening the gap further. Oxidation-state assignment should combine main-peak position, satellite shape, and the Auger parameter, which combines photoelectron binding energy with Auger kinetic energy and is insensitive to charging correction, making it a robust chemical-state tool.

若某芯能級光電子的非彈性平均自由程 $\lambda\approx1.5$ nm，垂直出射時約 95% 訊號來自 $3\lambda\approx4.5$ nm 以內；出射角改為與表面法線夾 60° 時有效深度變為 $3\lambda\cos60°\approx2.25$ nm，表面層相對權重上升，這就是角分辨 XPS 非破壞深度剖析的原理。氬濺射深度剖析雖可達更深，卻會還原氧化物並改變化學態，氣體團簇離子束對有機與氧化物較溫和；選剖析方法前先問要保留的是深度資訊還是化學資訊。

If a core-level photoelectron has inelastic mean free path $\lambda\approx1.5$ nm, about 95% of signal at normal emission comes from within $3\lambda\approx4.5$ nm; tilting emission to 60° from the surface normal reduces effective depth to $3\lambda\cos60°\approx2.25$ nm and raises the surface-layer weight, which is the principle of non-destructive angle-resolved XPS depth profiling. Argon sputter profiling reaches deeper but reduces oxides and changes chemical states, while gas-cluster ion beams are gentler on organics and oxides; before choosing a profiling method, ask whether depth information or chemical information must be preserved.

### 詳解 5：拉曼比值測溫 Solution 5: Raman Ratio Thermometry

矽光學聲子拉曼位移約為 520 cm$^{-1}$，以 532 nm 雷射激發時入射波數約為 18797 cm$^{-1}$。斯托克斯與反斯托克斯強度比的頻率四次方前因子約為 $[(18797-520)/(18797+520)]^4\approx0.80$，玻爾茲曼因子指數為 $hc\tilde{\nu}/k_BT$，其中 $hc\tilde{\nu}/k_B\approx1.439\times520\approx748$ K。室溫 300 K 時比值約為 $0.80\times e^{748/300}\approx0.80\times12.1\approx9.7$；若實測比值為 10，反推溫度約為 $748/\ln(10/0.80)\approx296$ K，與室溫相符。

The silicon optical-phonon Raman shift is about 520 cm$^{-1}$, and 532 nm excitation corresponds to an incident wavenumber near 18797 cm$^{-1}$. The fourth-power frequency prefactor in the Stokes to anti-Stokes ratio is about $[(18797-520)/(18797+520)]^4\approx0.80$, and the Boltzmann exponent is $hc\tilde{\nu}/k_BT$ with $hc\tilde{\nu}/k_B\approx1.439\times520\approx748$ K. At 300 K the ratio is about $0.80\times e^{748/300}\approx0.80\times12.1\approx9.7$; a measured ratio of 10 implies temperature near $748/\ln(10/0.80)\approx296$ K, consistent with room temperature.

此法是非接觸測溫的優雅應用，卻有三個陷阱：雷射功率過高會把樣品加熱到高於環境的溫度，測到的正是被測量行為改變的溫度；共振增強對斯托克斯與反斯托克斯的增強不對稱；探測器在兩側波長的量子效率不同需校準。正確流程是做功率梯度並外推至零功率、用已知溫度標準校準儀器響應，並報告雷射功率密度而非只報功率，因為聚焦光斑大小決定加熱程度。

This is an elegant non-contact thermometry method with three traps: excessive laser power heats the specimen above ambient, so the measurement reports a temperature changed by measuring; resonance enhancement acts asymmetrically on Stokes and anti-Stokes sides; and detector quantum efficiency differs at the two wavelengths and needs calibration. Correct procedure is a power series extrapolated to zero power, instrument-response calibration against a known-temperature standard, and reporting laser power density rather than power alone, because focal spot size sets the heating.


### 詳解 6：AFM 懸臂共振與力靈敏度 Solution 6: AFM Cantilever Resonance and Force Sensitivity

輕敲模式懸臂剛度約為 40 N/m、共振頻率約為 300 kHz，由 $f_0=(1/2\pi)\sqrt{k/m_{\rm eff}}$ 反推有效質量 $m_{\rm eff}=k/(2\pi f_0)^2\approx40/(1.88\times10^6)^2\approx1.1\times10^{-11}$ kg。空氣中品質因子約為數百，熱雜訊限制的力噪聲密度隨 $\sqrt{k/(f_0Q)}$ 改善，提高品質因子或降低剛度都增進靈敏度，但低剛度懸臂易跳入接觸、高品質因子響應慢，這正是接觸、輕敲與非接觸模式分工的物理根源。

A tapping-mode cantilever has stiffness near 40 N/m and resonance near 300 kHz; inverting $f_0=(1/2\pi)\sqrt{k/m_{\rm eff}}$ gives effective mass $m_{\rm eff}=k/(2\pi f_0)^2\approx40/(1.88\times10^6)^2\approx1.1\times10^{-11}$ kg. Quality factor in air is a few hundred, and thermally limited force-noise density improves as $\sqrt{k/(f_0Q)}$, so raising quality factor or lowering stiffness improves sensitivity, but soft cantilevers jump into contact and high quality factor responds slowly, the physical origin of the contact, tapping, and non-contact division of labour.

量測前必須校準偏折靈敏度與彈簧常數，熱調諧法利用均分定理由熱噪聲譜面積反推剛度，是最常用的原位校準。圖像偽影診斷遵循固定順序：旋轉掃描方向看特徵是否跟著轉、換針尖看寬度是否改變、改變設定點看高度是否穩定、做時間序列看漂移方向。所有顆粒同寬、邊緣出現條紋、高度隨掃描速度改變，分別指向針尖卷積、回饋振盪與漂移，而非樣品本身的新物理。

Deflection sensitivity and spring constant must be calibrated before measurement; the thermal-tune method inverts stiffness from thermal-noise spectral area through equipartition and is the most common in-situ calibration. Artifact diagnosis follows a fixed order: rotate scan direction to see whether features rotate with it, change the tip to see whether widths change, vary setpoint to test height stability, and record time series to find drift direction. Uniform particle widths, edge striping, and height changing with scan speed point respectively to tip convolution, feedback oscillation, and drift rather than new specimen physics.

### 詳解 7：STM 隧穿衰減 Solution 7: STM Tunnelling Decay

勢壘高度 $\phi\approx4$ eV 時衰減常數 $\kappa=\sqrt{2m\phi}/\hbar\approx10.2$ nm$^{-1}$，電流隨間距以 $e^{-2\kappa z}$ 衰減。間距增加 0.1 nm，電流變為原來的 $e^{-2\times10.2\times0.1}=e^{-2.04}\approx0.13$，即下降約八倍；電流改變十倍對應間距變化 $\ln10/(2\kappa)\approx0.11$ nm。恆流回饋把電流維持在設定值，針尖高度軌跡因此以約 0.01 nm 量級的垂直靈敏度追蹤表面，遠超機械定位精度。

For barrier height $\phi\approx4$ eV the decay constant is $\kappa=\sqrt{2m\phi}/\hbar\approx10.2$ nm$^{-1}$, and current decays with gap as $e^{-2\kappa z}$. Increasing the gap by 0.1 nm reduces current to $e^{-2\times10.2\times0.1}=e^{-2.04}\approx0.13$ of its value, roughly an eightfold drop; a tenfold current change corresponds to gap change $\ln10/(2\kappa)\approx0.11$ nm. Constant-current feedback holds current at the setpoint, so the tip-height trajectory tracks the surface with vertical sensitivity near 0.01 nm, far beyond mechanical positioning precision.

但恆流像不是純地形：電流同時正比於樣品與針尖在費米能級附近的局域態密度，吸附原子可能因態密度低而顯得凹陷，半導體表面在不同偏壓下由佔據態或空態主導成像。掃描隧穿光譜記錄 $I$–$V$ 曲線並計算 $dI/dV$，把形貌像升級為局域電子結構圖；報告 STM 像必須同時報偏壓與設定電流，缺了這兩個參數，圖像無法被他人重現或正確解讀。

Constant-current images are not pure topography, however: current is also proportional to sample and tip local density of states near the Fermi level, so an adsorbate can appear as a depression through low state density, and semiconductor surfaces image through occupied or empty states depending on bias. Scanning tunnelling spectroscopy records $I$–$V$ curves and computes $dI/dV$, upgrading topography into local electronic-structure maps; STM images must be reported with bias and setpoint current, without which they can neither be reproduced nor correctly interpreted.

### 詳解 8：威廉森–霍爾分離尺寸與應變 Solution 8: Williamson–Hall Separation of Size and Strain

某粉末兩個峰經儀器校正後：$\theta_1=15°$ 處 $\beta_1=0.30°$，$\theta_2=35°$ 處 $\beta_2=0.55°$。換成弧度並計算 $\beta\cos\theta$：第一峰 $0.00524\times0.966\approx0.00506$，$\sin\theta_1=0.259$；第二峰 $0.00960\times0.819\approx0.00786$，$\sin\theta_2=0.574$。以 $\beta\cos\theta$ 對 $4\sin\theta$ 作圖，斜率即微應變 $\varepsilon\approx(0.00786-0.00506)/(4\times0.574-4\times0.259)\approx0.0022$，截距約為 0.0028，由 $D=K\lambda/$截距得 $D\approx0.9\times0.15406/0.0028\approx50$ nm。

After instrumental correction a powder shows $\beta_1=0.30°$ at $\theta_1=15°$ and $\beta_2=0.55°$ at $\theta_2=35°$. Converting to radians and forming $\beta\cos\theta$ gives $0.00524\times0.966\approx0.00506$ with $\sin\theta_1=0.259$ for the first peak and $0.00960\times0.819\approx0.00786$ with $\sin\theta_2=0.574$ for the second. Plotting $\beta\cos\theta$ against $4\sin\theta$, the slope is microstrain $\varepsilon\approx(0.00786-0.00506)/(4\times0.574-4\times0.259)\approx0.0022$ and the intercept is about 0.0028, giving $D=K\lambda/\text{intercept}\approx0.9\times0.15406/0.0028\approx50$ nm.

兩點作圖只是教學示範，實務需至少四至五個峰並檢查線性：數據點系統性彎曲或按晶面族分組，說明尺寸或應變各向異性，應改用各向異性模型或全圖譜精修。峰寬定義必須一致，半峰全寬與積分寬度不可混用，洛倫茲與高斯成分的扣除方式也不同；把 $\beta$ 忘記換弧度是此分析最常見的數量級錯誤，檢查截距量級是否合理可即時發現。

Two points are only a teaching demonstration; practice needs at least four to five peaks with a linearity check, since systematically curved points or grouping by plane family indicate anisotropic size or strain requiring anisotropic models or full-pattern refinement. Width definitions must stay consistent, full width at half maximum and integral breadth cannot be mixed, and Lorentzian and Gaussian components subtract differently; forgetting to convert $\beta$ to radians is the most common order-of-magnitude error here, caught immediately by checking whether the intercept magnitude is sensible.

### 詳解 9：四探針與霍爾效應 Solution 9: Four-Point Probe and Hall Effect

薄膜四探針測得電壓電流比 $V/I=22\ \Omega$，片電阻 $R_s=(\pi/\ln2)\times22\approx4.53\times22\approx100\ \Omega/\square$；膜厚為 100 nm 時電阻率 $\rho=R_s t=100\times10^{-7}\ \Omega\cdot$m $=10^{-5}\ \Omega\cdot$m。霍爾測量中電流 1 mA、磁場 0.5 T、膜厚 100 nm、霍爾電壓 0.31 mV，由 $n=IB/(etV_H)$ 得載子濃度約為 $10^{-3}\times0.5/(1.6\times10^{-19}\times10^{-7}\times3.1\times10^{-4})\approx10^{26}$ m$^{-3}$，即 $10^{20}$ cm$^{-3}$，屬重摻雜半導體量級。

A thin film gives four-point-probe ratio $V/I=22\ \Omega$, so sheet resistance is $R_s=(\pi/\ln2)\times22\approx4.53\times22\approx100\ \Omega/\square$; at 100 nm thickness resistivity is $\rho=R_s t=100\times10^{-7}\ \Omega\cdot$m $=10^{-5}\ \Omega\cdot$m. In a Hall measurement with current 1 mA, field 0.5 T, thickness 100 nm, and Hall voltage 0.31 mV, $n=IB/(etV_H)$ gives carrier density near $10^{-3}\times0.5/(1.6\times10^{-19}\times10^{-7}\times3.1\times10^{-4})\approx10^{26}$ m$^{-3}$, or $10^{20}$ cm$^{-3}$, the heavily doped semiconductor range.

遷移率由 $\mu=1/(ne\rho)$ 得約 $1/(10^{26}\times1.6\times10^{-19}\times10^{-5})\approx6.2\times10^{-3}$ m$^2$/V·s，即約 62 cm$^2$/V·s。霍爾電壓的符號判定載子類型前，必須反轉磁場與電流方向取平均以消除接觸錯位電壓與熱電效應；雙載子導電時霍爾係數是兩種載子的加權差，單載子公式會給出錯誤濃度，磁場依賴測量是診斷方法。膜厚誤差直接傳入電阻率與濃度，厚度應以橢圓偏振、AFM 台階或截面電鏡獨立測量。

Mobility from $\mu=1/(ne\rho)$ is about $1/(10^{26}\times1.6\times10^{-19}\times10^{-5})\approx6.2\times10^{-3}$ m$^2$/V·s, roughly 62 cm$^2$/V·s. Before reading carrier type from Hall-voltage sign, field and current must be reversed and averaged to cancel contact-misalignment voltage and thermoelectric effects; with two-carrier conduction the Hall coefficient is a weighted difference and the single-carrier formula gives wrong density, diagnosed by field-dependent measurement. Thickness error propagates directly into resistivity and density, so thickness should be measured independently by ellipsometry, AFM step height, or cross-section microscopy.

### 詳解 10：設計多技術表徵方案與偵測限判斷 Solution 10: Designing a Multi-Technique Plan and Judging Detection Limits

假設要判定一種奈米催化劑的活性相，合理順序是先做非破壞測量：XRD 定主相與晶格，拉曼查鍵結與碳污染，SEM 看顆粒尺寸分佈；再做表面與局域測量：XPS 定表面氧化態，STEM-HAADF 定位重金屬顆粒並以 EELS 查價態；最後才做破壞性的 SIMS 深度剖析或反應後截面。每一步保留未處理對照，並預先寫下「若假設錯誤，每種技術應看到甚麼」，避免事後挑選支持結論的圖。

Suppose the active phase of a nanocatalyst must be identified; a sensible order starts non-destructively with XRD for majority phase and lattice, Raman for bonding and carbon contamination, and SEM for particle-size distribution, proceeds to surface and local measurement with XPS for surface oxidation state and STEM-HAADF to locate heavy-metal particles with EELS valence analysis, and ends with destructive SIMS depth profiling or post-reaction cross-sections. Keep untreated controls at every step and write down in advance what each technique should show if the hypothesis is wrong, avoiding after-the-fact selection of supportive images.

偵測限判斷決定「沒看到」是否有意義：XPS 約 0.1 at% 量級的偵測限意味著低於此含量的表面物種不能被排除，XRD 對低含量或非晶相不敏感，EDX 對輕元素定量粗糙；SIMS 可達 ppb 量級卻因基體效應難以絕對定量。正確的否定陳述應寫成「在某技術、某條件、某偵測限下未觀察到」，並用互補技術覆蓋盲區。樣品製備偽影同樣要量化：FIB 鎵植入、濺射還原、電子束損傷與空氣暴露時間都應記錄進方法部分，使他人能重現證據鏈而非只重現結論。

Detection-limit judgement decides whether not seeing something means anything: an XPS limit near 0.1 at% means surface species below that level cannot be excluded, XRD is insensitive to low-content or amorphous phases, EDX quantifies light elements crudely, and SIMS reaches ppb levels while matrix effects block absolute quantification. Correct negative statements read not observed under a stated technique, conditions, and detection limit, with complementary techniques covering blind spots. Preparation artifacts must likewise be quantified: FIB gallium implantation, sputter reduction, electron-beam damage, and air-exposure time belong in the methods so others can reproduce the evidence chain rather than only the conclusion.

```mermaid
flowchart TD
    A[Question and hypothesis] --> B[Non-destructive: XRD Raman SEM]
    B --> C[Surface: XPS ARXPS]
    C --> D[Local: STEM HAADF EELS]
    D --> E[Function: electrical thermal]
    E --> F{Consistent story?}
    F -->|No| G[Check detection limits and artifacts]
    G --> B
    F -->|Yes| H[Report controls and uncertainties]
```

## 總結與自學路線 Summary and Self-Study Route

本課的統一主線是證據鏈思維：探針物理決定訊號來源，幾何與製備決定取樣範圍，模型與校準決定數字可信度，互補技術決定結論邊界。掌握布拉格定律與謝樂公式只是入門，能指出每個峰還可能由織構、應變、充電或束損傷造成，並設計對照排除之，才是表徵專家的分界。建議以一個未知粉末樣品完成全流程練習：衍射相鑑定與精修、電鏡形貌與成分、光譜化學態、電學或熱學功能測量，最後寫一份含偵測限與偽影討論的報告。

The unifying thread of this course is evidence-chain thinking: probe physics decides signal origin, geometry and preparation decide sampling scope, models and calibration decide numerical credibility, and complementary techniques decide conclusion boundaries. Mastering Bragg's law and the Scherrer equation is only entry level; the expert boundary is naming how texture, strain, charging, or beam damage could also produce each peak and designing controls to exclude them. A recommended exercise is the full workflow on an unknown powder: diffraction phase identification and refinement, microscopy morphology and composition, spectroscopic chemical state, electrical or thermal functional measurement, and a final report including detection limits and artifact discussion.

## References 參考文獻

- Cullity (2014), B. D. and Stock, S. R. *Elements of X-Ray Diffraction*. 3rd ed. Pearson.
- Williams (2009), D. B. and Carter, C. B.. *Transmission Electron Microscopy: A Textbook for Materials Science*. 2nd ed. Springer.
- Goldstein (2018), J. I. et al. *Scanning Electron Microscopy and X-Ray Microanalysis*. 4th ed. Springer.
- Hofmann (2014), S. *Auger- and X-Ray Photoelectron Spectroscopy in Materials Science*. Springer.
- Briggs, D. and Grant, J. T. (2003). *Surface Analysis by Auger and X Ray Photoelectron Spectroscopy*. IM Publications.
- Giessibl (2003), F. J. Advances in atomic force microscopy. *Reviews of Modern Physics*, 75, 949–983.
- Egerton (2011), R. F. *Electron Energy-Loss Spectroscopy in the Electron Microscope*. 3rd ed. Springer.
- Ferraro, J. R., Nakamoto, K. and Brown, C. W. (2003). *Introductory Raman Spectroscopy*. 2nd ed. Academic Press.
- Binnig, G. and Rohrer, H. (1987). Scanning tunneling microscopy — from birth to adolescence. *Reviews of Modern Physics*, 59, 615–625.
- Schroder (2006), D. K. *Semiconductor Material and Device Characterization*. 3rd ed. Wiley.
