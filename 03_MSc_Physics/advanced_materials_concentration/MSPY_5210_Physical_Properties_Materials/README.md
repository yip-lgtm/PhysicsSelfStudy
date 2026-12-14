# MSPY 5210 — Physical Properties of Materials（材料物理性質）

## 課程定位與學習路線 Course Orientation

材料物理性質這門課要回答一個看似簡單、實際極深的問題：為什麼同樣由電子與原子核組成，銅能導電、鑽石堅硬透明、矽可做晶體管、鐵能被磁化，而玻璃既脆又隔熱？答案不在化學成分的標籤裏，而在四個層次的組織之中：原子如何鍵結、原子如何排列成晶體或非晶結構、缺陷如何打斷完美週期、以及電子與聲子等激發如何在外場下響應。本檔案把晶體結構、鍵結、缺陷、力學、熱學、電學、磁學、光學與相圖串成一條因果鏈，並用可手算的例子檢驗每一步推理。

This course asks a deceptively simple question: why, when all are made of electrons and nuclei, does copper conduct, diamond stay hard and transparent, silicon make transistors, iron magnetise, and glass remain brittle and insulating? The answer lies not in chemical labels but in four levels of organisation: how atoms bond, how they arrange into crystalline or amorphous structures, how defects break perfect periodicity, and how excitations such as electrons and phonons respond to external fields. This file links crystal structure, bonding, defects, and mechanical, thermal, electrical, magnetic and optical properties with phase diagrams into one causal chain, tested at each step by hand-checkable calculations.

學習方法上，每個性質都應追問三件事：載體是甚麼（電子、聲子、位錯、磁疇還是光子耦合的極化），限制載體的散射或釘扎機制是甚麼，以及溫度、成分與微結構改變時哪一項先變。只背公式會在換材料時失效；掌握載體與散射的圖像，則能預測新合金、薄膜或納米結構的大致行為，再用測量去修正數量級。

For study method, ask three things of every property: what is the carrier (electrons, phonons, dislocations, magnetic domains, or photon-coupled polarisation), what scattering or pinning mechanism limits that carrier, and which term changes first when temperature, composition or microstructure changes. Memorised formulae fail when the material changes; a carrier-and-scattering picture predicts the rough behaviour of a new alloy, film or nanostructure, which measurement then refines to the right order of magnitude.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 定義要點 Definition | 典型量級或例子 Scale or example |
|---|---|---|---|
| 晶格 | lattice | 週期平移對稱的數學骨架 | 簡立方、體心立方、面心立方 |
| 基元 | basis / motif | 附在每個格點的原子組 | 金剛石結構的雙原子基元 |
| 配位數 | coordination number | 最近鄰原子數目 | 面心立方 12，體心立方 8 |
| 堆積因子 | atomic packing factor | 硬球體積佔晶胞比例 | 面心立方 0.74，體心立方 0.68 |
| 布拉格衍射 | Bragg diffraction | 晶面反射的相長干涉 | $2d\sin\theta=n\lambda$ |
| 倒易晶格 | reciprocal lattice | 傅立葉空間的週期結構 | 布里淵區的邊界來源 |
| 共價鍵 | covalent bond | 共享電子對的方向性鍵 | 矽、鑽石的高熔點與硬度 |
| 離子鍵 | ionic bond | 電子轉移後庫侖吸引 | 氯化鈉的脆性與絕緣性 |
| 金屬鍵 | metallic bond | 離子實浸在電子海中 | 銅的延展性與導電性 |
| 范德華鍵 | van der Waals bond | 瞬時偶極的弱吸引 | 石墨層間、分子晶體 |
| 氫鍵 | hydrogen bond | 氫與電負性原子的定向作用 | 冰的開放結構 |
| 空位 | vacancy | 缺失一個原子的點缺陷 | 平衡濃度隨溫度指數上升 |
| 間隙原子 | interstitial | 擠進晶格空隙的原子 | 鋼中的碳原子 |
| 位錯 | dislocation | 線缺陷，滑移的載體 | 刃型與螺型位錯 |
| 晶界 | grain boundary | 不同取向晶粒的界面 | 霍爾—佩奇強化 |
| 能帶 | energy band | 週期勢中允許的能量區間 | 價帶、導帶、帶隙 |
| 費米能級 | Fermi level | 零溫時最高佔據態能量 | 金屬導電的參考能量 |
| 有效質量 | effective mass | 能帶曲率的倒數度量 | 砷化鎵電子約 $0.067m_e$ |
| 聲子 | phonon | 晶格振動的量子 | 熱容與晶格熱導的載體 |
| 德拜溫度 | Debye temperature | 聲子譜截止的溫度尺度 | 銅約 343 K，鑽石約 1860 K |
| 彈性模量 | elastic modulus | 應力與可逆應變之比 | 鋼約 200 GPa，鋁約 70 GPa |
| 屈服強度 | yield strength | 開始明顯塑性變形的應力 | 由位錯可動性決定 |
| 韌性 | toughness | 斷裂前吸收的能量 | 裂紋尖端塑性區大小相關 |
| 電導率 | electrical conductivity | 電流密度對電場之比 | 銅約 $6\times10^7$ S/m |
| 遷移率 | mobility | 載子漂移速度對電場之比 | 矽電子約 1400 cm²/V·s |
| 霍爾效應 | Hall effect | 磁場中橫向電壓 | 判別載子類型與濃度 |
| 介電常數 | permittivity | 極化響應的強弱 | 氧化矽約 3.9 |
| 磁疇 | magnetic domain | 自發磁化方向一致的區域 | 疇壁移動造成磁滯 |
| 居里溫度 | Curie temperature | 鐵磁有序消失的溫度 | 鐵約 1043 K |
| 複折射率 | complex refractive index | 折射與吸收的合併描述 | $\tilde n=n+i\kappa$ |
| 吸收係數 | absorption coefficient | 光強衰減的倒長度 | 直接帶隙半導體約 $10^4$ cm⁻¹ |
| 相圖 | phase diagram | 平衡相隨成分溫度的地圖 | 槓桿定律求相分數 |
| 共晶 | eutectic | 液體同時析出兩固相 | 焊錫的低熔點組成 |
| 固溶體 | solid solution | 溶質溶入基體晶格 | 黃銅中的鋅 |
| 析出強化 | precipitation hardening | 第二相顆粒阻擋位錯 | 鋁合金時效硬化 |
| 熱膨脹 | thermal expansion | 非諧振動造成的尺寸變化 | 鋁約 $23\times10^{-6}$ K⁻¹ |
| 超導 | superconductivity | 零電阻與邁斯納效應 | 鈮的臨界溫度約 9.2 K |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：結構決定性質，缺陷決定差異 Mental Model 1: Structure Sets Properties, Defects Set Differences

完美晶體的對稱性決定哪些張量分量可以非零、能帶如何折疊、滑移系有幾個；但工程上真正拉開差距的往往是缺陷：同樣是鐵，純鐵軟而含碳鋼硬；同樣是矽，摻雜百萬分之一的磷就把電阻率改幾個數量級。因此看任何材料，先問理想結構給出的上限，再問缺陷種類與濃度如何把實際值拉離上限，兩步缺一不可。

The symmetry of a perfect crystal decides which tensor components may be nonzero, how bands fold, and how many slip systems exist; yet engineering differences usually come from defects. Pure iron is soft while carbon steel is hard, and doping silicon with one part per million of phosphorus changes its resistivity by orders of magnitude. For any material, first ask what ceiling the ideal structure sets, then ask how defect type and concentration pull the real value away from that ceiling; neither step can be skipped.

### 心智模型二：一切輸運都是載體加散射 Mental Model 2: All Transport Is Carriers Plus Scattering

電流由電子或空穴攜帶，熱流由電子與聲子攜帶，塑性變形由位錯攜帶，磁化翻轉由疇壁攜帶。輸運係數的骨架永遠是載體濃度乘以單個載體攜帶量，再乘以兩次散射之間的自由飛行。溫度升高時，載體數與散射率常朝相反方向變，理解淨效應的符號，就是理解金屬電阻隨溫度上升而半導體電阻下降的關鍵。

Electric current is carried by electrons or holes, heat by electrons and phonons, plastic strain by dislocations, and magnetisation reversal by domain walls. Every transport coefficient has the same skeleton: carrier density times what each carrier transports times the free flight between scattering events. On heating, carrier number and scattering rate often move in opposite directions, and reading the sign of the net effect is exactly what explains why metal resistance rises with temperature while semiconductor resistance falls.

### 心智模型三：能量地景與勢壘 Mental Model 3: Energy Landscapes and Barriers

相變、擴散、位錯滑移、疇壁移動與化學反應，本質上都是系統在自由能地景上越過勢壘。勢壘高度以熱能 $k_BT$ 為單位決定速率的指數因子，勢壘兩邊的自由能差決定方向。這解釋了為何淬火能凍結亞穩相、為何時效硬化有最佳溫度、以及為何小幅升溫能讓擴散速率倍增。

Phase transformations, diffusion, dislocation glide, domain-wall motion and chemical reactions are all, at heart, a system crossing barriers on a free-energy landscape. Barrier height measured in units of thermal energy $k_BT$ sets the exponential rate factor, while the free-energy difference across the barrier sets the direction. This explains why quenching freezes metastable phases, why age hardening has an optimum temperature, and why a modest temperature rise can multiply a diffusion rate.

### 心智模型四：對稱性與守恆律先於細節 Mental Model 4: Symmetry and Conservation Before Detail

在寫任何微觀模型之前，先用對稱性刪掉不可能的項：立方晶體只有三個獨立彈性常數，中心對稱晶體沒有壓電效應，時間反演對稱使非磁材料的霍爾電壓必須依賴外加磁場。克拉默斯—克勒尼希關係則來自因果律，把光學吸收譜與折射率鎖在一起。這種先篩選、後計算的習慣，能避免在錯誤的自由度上浪費推導。

Before writing any microscopic model, use symmetry to delete impossible terms: a cubic crystal has only three independent elastic constants, a centrosymmetric crystal has no piezoelectric effect, and time-reversal symmetry forces the Hall voltage of a non-magnetic material to depend on an applied field. The Kramers–Kronig relations come from causality and lock optical absorption to refractive index. This habit of screening first and calculating second avoids wasting derivations on degrees of freedom that cannot exist.

### 心智模型五：尺度跨越與均勻化 Mental Model 5: Crossing Scales and Homogenisation

宏觀性質是微觀事件的平均，但平均的方式取決於尺度比：晶粒遠小於樣品時可用多晶平均，裂紋尖端塑性區與晶粒同尺度時平均失效，薄膜厚度接近電子平均自由程時體電阻率公式失效。每次引用一個體性質數值，都應同時報出它成立的尺度與溫度窗口，否則數字只是標籤而非知識。

Macroscopic properties are averages of microscopic events, but how the averaging works depends on scale ratios: polycrystalline averaging works when grains are far smaller than the sample, it fails when a crack-tip plastic zone is the size of a grain, and bulk resistivity fails when film thickness approaches the electron mean free path. Whenever you quote a bulk property value, quote the scale and temperature window in which it holds; otherwise the number is a label, not knowledge.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：自由電子圖像還是能帶圖像 Fundamental Disagreement 1: Free Electrons or Bands

德魯德（1900）的經典自由電子氣把金屬電子看成理想氣體，單靠碰撞時間就同時解釋了電導與熱導，並預言維德曼—弗朗茨比值接近實驗；這是它最強的論證：一個參數 $\tau$ 連結兩個獨立測量，數量級全對。支持者還會指出，在室溫工程估算中，德魯德公式配合實測載子濃度依然夠用，複雜的能帶計算常只是把同一個 $\tau$ 換個名字。

Drude (1900) treated metal electrons as a classical ideal gas and, from a single collision time, explained both electrical and thermal conduction while predicting a Wiedemann–Franz ratio close to experiment; that is its strongest argument, since one parameter $\tau$ links two independent measurements with correct orders of magnitude. Supporters add that for room-temperature engineering estimates the Drude formula with a measured carrier density is still adequate, and elaborate band calculations often merely rename the same $\tau$.

布洛赫（1928）的能帶理論反駁：經典圖像預言電子熱容約 $3k_B/2$ 每電子，實驗卻小約兩個數量級，因為只有費米面附近的電子能被熱激發；更致命的是，自由電子氣無法解釋為何有些固體是絕緣體、霍爾係數為何有時為正。能帶填充與費米—狄拉克統計一次解決三個反常，這是量子圖像不可替代的證據。現代共識是分工：能帶決定載子與態密度，德魯德式散射時間描述其動力學。

Bloch (1928) and band theory reply that the classical picture predicts an electronic heat capacity near $3k_B/2$ per electron, about two orders above experiment, because only electrons near the Fermi surface can be thermally excited; worse, a free-electron gas cannot explain insulators or positive Hall coefficients. Band filling with Fermi–Dirac statistics resolves all three anomalies at once, which is the quantum picture's irreplaceable evidence. The modern consensus is a division of labour: bands set carriers and density of states, while a Drude-like scattering time describes their dynamics.

### 根本分歧二：愛因斯坦振子還是德拜聲子譜 Fundamental Disagreement 2: Einstein Oscillators or the Debye Spectrum

愛因斯坦（1907）假設所有原子以同一頻率振動，最強論證是簡潔與普適：一個特徵溫度就給出熱容在高溫趨向杜隆—珀蒂極限、低溫凍結的定性圖像，而且對光學聲子支與分子內振動，這種單頻近似至今仍是光譜學的實用工具。許多複雜晶體的熱容擬合仍用若干愛因斯坦項疊加，參數有明確的光譜對應。

Einstein (1907) assumed all atoms vibrate at one frequency; the strongest argument is simplicity with universality, since a single characteristic temperature yields the Dulong–Petit limit at high temperature and freeze-out at low temperature, and for optical phonon branches and intramolecular vibrations this single-frequency approximation remains a practical spectroscopic tool. Heat-capacity fits of many complex crystals still sum several Einstein terms whose parameters correspond to real spectral features.

德拜（1912）指出真實固體有連續的聲學聲子譜，低頻模式數正比於頻率平方，於是低溫熱容正比於 $T^3$ 而非指數衰減；奈恩斯特等人的低溫量熱證實了 $T^3$ 律，這是德拜模型決定性的實驗勝利。反方最強論證是證偽性的：愛因斯坦模型在十開爾文量級把銅的熱容低估幾個數量級，任何參數調整都救不回指數形式。今日的共識是德拜管聲學支、愛因斯坦項管光學支，兩者是同一聲子譜的兩段近似。

Debye (1912) objected that a real solid has a continuous acoustic phonon spectrum whose low-frequency mode count grows as frequency squared, giving heat capacity proportional to $T^3$ rather than exponential decay; low-temperature calorimetry by Nernst and others confirmed the $T^3$ law, Debye's decisive experimental victory. The strongest counter-argument is falsification: at temperatures near ten kelvin the Einstein model underestimates copper's heat capacity by orders of magnitude, and no parameter adjustment can rescue the exponential form. Today's consensus assigns Debye to the acoustic branches and Einstein terms to optical branches, two approximations of one phonon spectrum.

### 根本分歧三：局域密度近似還是雜化泛函 Fundamental Disagreement 3: Local Density or Hybrid Functionals in DFT

密度泛函理論的支持者強調，霍恩伯格—科恩（1964）與科恩—沈（1965）把多體問題化為電子密度，局域密度近似與廣義梯度近似讓數百原子體系的結構、彈性常數與相穩定性成為日常計算，成本比波函數方法低幾個數量級。最強論證是生產力：材料基因組式的篩選、缺陷形成能與相圖計算，絕大多數都建立在這類泛函之上，誤差模式已被大量文獻摸清。

Supporters of density functional theory stress that Hohenberg and Kohn (1964) and Kohn and Sham (1965) reduced the many-body problem to the electron density, and that local-density and generalised-gradient approximations made structures, elastic constants and phase stability of hundred-atom systems routine at a cost orders below wavefunction methods. The strongest argument is productivity: materials-genome screening, defect formation energies and phase-diagram calculations overwhelmingly rest on these functionals, whose error patterns are now well documented.

批評者指出，局域近似系統性低估帶隙——矽的實驗帶隙約 1.12 eV，局域密度近似只給約 0.6 eV——並過度束縛、誤判強關聯氧化物的金屬絕緣體性質；海德—斯庫塞里亞—恩澤霍夫（2003）等雜化泛函混入部分精確交換，能大幅修正帶隙與局域化。代價是計算量上升一至兩個數量級。共識因此是任務分工：結構與能量學用便宜泛函，光學與缺陷能級用雜化泛函或多體微擾，並永遠報告所用近似。

Critics note that local approximations systematically underestimate band gaps — silicon's experimental gap is about 1.12 eV while the local density approximation gives roughly 0.6 eV — overbind, and misjudge metal–insulator behaviour in strongly correlated oxides; hybrid functionals such as Heyd, Scuseria and Ernzerhof (2003) mix in a fraction of exact exchange and largely repair gaps and localisation. The price is one to two orders more computation. The consensus is therefore task division: cheap functionals for structure and energetics, hybrids or many-body perturbation for optics and defect levels, and always report the approximation used.

## 十個深度問題 Ten Deep Questions

**問題一：為何面心立方與密排六方同為最密堆積，延展性卻常差很遠？**

**Question 1: Why do face-centred cubic and hexagonal close-packed structures share the densest packing yet often differ greatly in ductility?**

**問題二：若把銅的晶粒從微米級細化到十納米，強度、電阻與熱導各如何變，哪一項先飽和？**

**Question 2: If copper grains are refined from micrometres to ten nanometres, how do strength, resistivity and thermal conductivity each change, and which saturates first?**

**問題三：為何金屬電阻率在高溫近線性上升，半導體電阻率卻指數下降，兩者散射機制有何不同？**

**Question 3: Why does metal resistivity rise almost linearly at high temperature while semiconductor resistivity falls exponentially, and how do their scattering mechanisms differ?**

**問題四：熱膨脹為何必然是非諧效應？若勢能完全諧和，平均原子間距會怎樣？**

**Question 4: Why must thermal expansion be an anharmonic effect, and what happens to mean atomic spacing in a perfectly harmonic potential?**

**問題五：同一塊矽，摻磷與摻硼後霍爾電壓符號相反，但熱導率幾乎不變，為什麼？**

**Question 5: Why does the Hall voltage of silicon reverse sign between phosphorus and boron doping while its thermal conductivity barely changes?**

**問題六：為何玻璃的熱導率低且隨溫度緩升，晶體石英的熱導率卻較高且隨溫度下降？**

**Question 6: Why is glass thermal conductivity low and slowly rising with temperature, while crystalline quartz conducts better and falls with temperature?**

**問題七：鐵磁體在居里溫度以上仍有局域磁矩，為何宏觀磁化消失而磁化率服從居里—外斯律？**

**Question 7: Above the Curie temperature a ferromagnet keeps local moments, so why does macroscopic magnetisation vanish while susceptibility follows the Curie–Weiss law?**

**問題八：金屬在等離子體頻率以下高反射、以上漸透明，這與半導體在帶隙以上的強吸收有何本質區別？**

**Question 8: Metals reflect strongly below the plasma frequency and turn transparent above it; how does this differ in essence from strong semiconductor absorption above the band gap?**

**問題九：共晶相圖中，槓桿定律給出的相分數為何不能直接預測硬度與韌性？**

**Question 9: In a eutectic phase diagram, why can lever-rule phase fractions not directly predict hardness and toughness?**

**問題十：超導體的熱導率在臨界溫度以下下降，而電阻同時歸零，兩者為何不矛盾？**

**Question 10: Why does a superconductor's thermal conductivity fall below the critical temperature while its electrical resistance vanishes, and why is this not a contradiction?**

## Deep Dive 1：晶體結構、鍵結與缺陷 Deep Dive 1: Crystal Structure, Bonding and Defects

晶體由晶格加基元定義：晶格給平移對稱，基元給每個格點的原子內容。銅是面心立方、配位數十二、堆積因子 0.74；鐵在室溫是體心立方、配位數八、堆積因子 0.68，加熱到約 912 °C 轉為面心立方，這一相變正是鋼熱處理能溶入更多碳的結構原因。矽與鑽石是金剛石立方，兩個面心立方子晶格沿體對角線錯開四分之一，每個原子以四面體共價鍵連接四個鄰居，開放結構換來高硬度與半導體帶隙。

A crystal is defined by lattice plus basis: the lattice gives translational symmetry and the basis gives the atomic content at each lattice point. Copper is face-centred cubic with coordination twelve and packing factor 0.74; iron at room temperature is body-centred cubic with coordination eight and packing factor 0.68, transforming near 912 °C to face-centred cubic, the structural reason steel heat treatment can dissolve more carbon. Silicon and diamond are diamond cubic, two face-centred sublattices offset by a quarter body diagonal, each atom tetrahedrally bonded to four neighbours, an open structure that buys hardness and a semiconducting gap.

鍵結類型預言性質組合：金屬鍵無方向性，位錯滑移不需打斷特定鍵，故延展；共價鍵有方向性，滑移必須扭曲鍵角，故硬而脆；離子鍵在滑移時同號離子相鄰產生排斥，故氯化鈉沿特定晶面解理；范德華鍵弱而無方向，石墨層間易滑移而層內共價網絡極強，形成鮮明的各向異性。選材料時先看鍵結，就能預測硬度、熔點、導電與脆性的大致組合，再查數據表確認。

Bond type predicts property combinations: metallic bonds are non-directional, so dislocation glide need not break specific bonds and metals are ductile; covalent bonds are directional, so glide must distort bond angles and such solids are hard and brittle; ionic slip brings like charges together, so sodium chloride cleaves on specific planes; van der Waals bonding is weak between graphite layers while the in-plane covalent network is extremely strong, producing striking anisotropy. Reading the bond type first predicts the rough combination of hardness, melting point, conduction and brittleness before any data table is consulted.

缺陷按維度分類：零維空位與間隙原子、一維位錯、二維晶界與堆疊層錯、三維析出相與孔洞。空位在平衡時有非零濃度，因為熵增益抵償形成能；位錯是塑性變形的載體，柏格斯矢量標記滑移的晶格平移量；晶界既阻擋位錯造成強化，又是擴散快速通道與腐蝕優先位置。缺陷工程的本質，就是在強化、導電、擴散與穩定性之間做取捨。

Defects classify by dimension: zero-dimensional vacancies and interstitials, one-dimensional dislocations, two-dimensional grain boundaries and stacking faults, and three-dimensional precipitates and voids. Vacancies have nonzero equilibrium concentration because entropy gain offsets formation energy; dislocations carry plastic deformation, with the Burgers vector marking the lattice translation of slip; grain boundaries block dislocations and strengthen, yet also serve as fast diffusion paths and preferred corrosion sites. Defect engineering is, in essence, trading off strength, conduction, diffusion and stability against one another.

布拉格定律把晶面間距與衍射角相連，是量測結構的入口；但衍射峰強度還含基元的結構因子，某些反射會系統性缺失，反過來告訴我們是體心還是面心。理解這一點，就能從一張粉末衍射圖讀出晶格常數、相組成與殘餘應變，而不只是背誦峰位表。

Bragg's law links interplanar spacing to diffraction angle and is the entry point for measuring structure; but peak intensities also contain the basis structure factor, so certain reflections are systematically absent, revealing body-centred versus face-centred lattices. Understanding this lets one read lattice parameter, phase composition and residual strain from a powder diffraction pattern rather than merely memorising a table of peak positions.

$$2d_{hkl}\sin\theta = n\lambda, \qquad d_{hkl}=\frac{a}{\sqrt{h^2+k^2+l^2}}\ \text{(cubic)}$$

```mermaid
flowchart TD
    A[Bonding type] --> B{Directional?}
    B -->|Metallic, no| C[Ductile, conducting]
    B -->|Covalent, yes| D[Hard, brittle, semiconducting]
    B -->|Ionic| E[Insulating, cleaves]
    B -->|Van der Waals| F[Soft, anisotropic layers]
    C --> G[Dislocation glide easy]
    D --> H[Glide distorts bond angles]
```

## Deep Dive 2：力學性質——彈性、塑性與斷裂 Deep Dive 2: Mechanical Properties — Elasticity, Plasticity and Fracture

彈性是可逆的鍵長與鍵角改變，廣義胡克定律用四階張量連接應力與應變；對稱性把它大幅削減，立方晶體只剩三個獨立常數，多晶平均後得到楊氏模量、剪切模量與泊松比。模量主要由鍵結強弱與原子間距決定，對缺陷不敏感，這是它與強度的根本區別：加熱處理能把鋼的屈服強度改數倍，卻幾乎改不了它的 200 GPa 模量。

Elasticity is reversible change of bond lengths and angles, described by a fourth-rank tensor linking stress and strain; symmetry reduces it drastically, leaving three independent constants for a cubic crystal, and polycrystalline averaging yields Young's modulus, shear modulus and Poisson's ratio. Modulus is set mainly by bond stiffness and atomic spacing and is insensitive to defects, the fundamental contrast with strength: heat treatment can multiply steel's yield strength several-fold while barely changing its 200 GPa modulus.

塑性變形靠位錯滑移，臨界分切應力由施密德定律給出，取向因子最大為 0.5。強化手段全部是給位錯設障：固溶原子造成晶格畸變、析出顆粒迫使位錯繞過或切過、晶界迫使滑移換系、冷加工增加位錯密度使彼此糾纏。霍爾—佩奇關係把屈服強度與晶粒尺寸的負二分之一次方相連，但晶粒細到十納米量級時晶界滑移接管，關係反轉，這是尺度跨越的典型例子。

Plastic deformation proceeds by dislocation glide, with critical resolved shear stress given by Schmid's law and a maximum orientation factor of 0.5. All strengthening methods obstruct dislocations: solute atoms distort the lattice, precipitate particles force dislocations to bow or cut, grain boundaries force slip to change system, and cold work raises dislocation density until tangles impede each other. The Hall–Petch relation ties yield strength to the inverse square root of grain size, but below roughly ten nanometres grain-boundary sliding takes over and the trend reverses, a textbook case of scale crossing.

斷裂由裂紋尖端的應力集中控制，格里菲斯能量平衡給出脆性材料的臨界應力正比於表面能與裂紋長度之比的平方根。韌性材料在裂紋尖端形成塑性區耗散能量，斷裂韌度因此遠高於表面能估算。設計承力結構時，強度決定截面、韌性決定容許缺陷尺寸，兩者必須同時校核，只追高強度常換來災難性脆斷。

Fracture is controlled by stress concentration at a crack tip, and the Griffith energy balance gives a brittle critical stress proportional to the square root of surface energy over crack length. Tough materials dissipate energy in a plastic zone at the crack tip, so fracture toughness far exceeds surface-energy estimates. In load-bearing design, strength sizes the cross-section while toughness sets the tolerable flaw size; both must be checked together, since chasing strength alone often buys catastrophic brittle failure.

蠕變與疲勞提醒我們時間也是載荷：高溫下空位擴散與位錯攀移讓材料在恆應力下緩慢伸長，循環載荷下裂紋在遠低於屈服的應力幅逐周擴展。渦輪葉片用定向凝固消除橫向晶界抗蠕變，飛機結構用損傷容限設計假設裂紋已存在並定期檢查，都是把缺陷與時間寫進設計哲學。

Creep and fatigue remind us that time is also a load: at high temperature vacancy diffusion and dislocation climb let a material slowly elongate under constant stress, while under cyclic loading cracks grow cycle by cycle at stress amplitudes far below yield. Turbine blades use directional solidification to remove transverse grain boundaries against creep, and aircraft structures use damage-tolerant design that assumes cracks exist and inspects for them, both writing defects and time into the design philosophy.

$$\sigma_{ij}=C_{ijkl}\,\varepsilon_{kl}, \qquad \sigma_y=\sigma_0+k\,d^{-1/2}, \qquad \sigma_f=\sqrt{\frac{2E\gamma}{\pi a}}$$

```mermaid
mindmap
  root((Mechanical response))
    Elastic
      Modulus from bonds
      Anisotropy from symmetry
    Plastic
      Dislocation glide
      Solid solution
      Precipitation
      Grain refinement
    Fracture
      Griffith balance
      Plastic zone
      Toughness
    Time dependent
      Creep
      Fatigue
```

## Deep Dive 3：熱性質——聲子、熱容與熱導 Deep Dive 3: Thermal Properties — Phonons, Heat Capacity and Conduction

固體熱容在室溫附近接近杜隆—珀蒂值每摩爾原子約 25 焦耳每開爾文，因為每個原子三個振動方向各貢獻動能與勢能各一份經典均分。低溫下量子凍結登場：德拜模型把聲學聲子譜取為線性色散加截止頻率，得到熱容正比於溫度三次方；金屬另有電子項正比於溫度，因為只有費米面附近約 $k_BT/E_F$ 比例的電子能被激發。低溫量熱畫成熱容除以溫度對溫度平方的圖，截距給電子係數、斜率給德拜溫度，是固體物理的標準萃取手法。

Solid heat capacity near room temperature approaches the Dulong–Petit value of about 25 joules per kelvin per mole of atoms, because each atom's three vibration directions contribute classical equipartition shares of kinetic and potential energy. At low temperature quantum freeze-out appears: the Debye model takes a linear acoustic phonon spectrum with a cutoff frequency and obtains heat capacity proportional to temperature cubed; metals add an electronic term linear in temperature, since only a fraction near $k_BT/E_F$ of electrons near the Fermi surface can be excited. Plotting heat capacity over temperature against temperature squared gives the electronic coefficient as intercept and the Debye temperature from the slope, a standard extraction in solid-state physics.

熱導率的動理學骨架是三分之一乘熱容乘速度乘平均自由程。晶體中聲子平均自由程在高溫被三聲子倒逆過程限制，正比於溫度倒數，故熱導率隨溫度下降；低溫下邊界散射截斷自由程，熱導率跟隨熱容的三次方。玻璃中無序使自由程壓到原子間距量級，熱導率低且隨溫度緩升。金屬中電子主導熱導，維德曼—弗朗茨定律把熱導與電導之比鎖定為洛倫茲數乘溫度，前提是散射近彈性。

The kinetic skeleton of thermal conductivity is one third times heat capacity times velocity times mean free path. In crystals at high temperature, three-phonon umklapp processes limit the phonon mean free path in inverse proportion to temperature, so conductivity falls as temperature rises; at low temperature boundary scattering caps the path and conductivity follows the cubic heat capacity. In glass, disorder compresses the path to atomic spacing, giving low conductivity that rises slowly with temperature. In metals electrons dominate heat conduction, and the Wiedemann–Franz law locks the ratio of thermal to electrical conductivity to the Lorenz number times temperature, provided scattering is nearly elastic.

熱膨脹來自勢能曲線的不對稱：諧和勢中平均位移恆為零，非諧項使振幅大的一側更容易伸長，平均間距隨溫度增加。格呂奈森參數把膨脹、熱容與彈性模量聯繫起來，讓我們能由量熱預測膨脹。負膨脹材料如某些框架氧化物利用橫向振動的幾何收縮，在精密光學與電子封裝中與正膨脹材料配對補償。

Thermal expansion comes from asymmetry of the potential-energy curve: in a harmonic well the mean displacement is always zero, while anharmonic terms let the large-amplitude side stretch more easily, so mean spacing grows with temperature. The Grüneisen parameter links expansion, heat capacity and elastic modulus, letting calorimetry predict expansion. Negative-expansion framework oxides exploit geometric contraction from transverse vibrations and are paired with positive-expansion materials to compensate in precision optics and electronic packaging.

$$C_V=9Nk_B\left(\frac{T}{\theta_D}\right)^3\int_0^{\theta_D/T}\frac{x^4e^x}{(e^x-1)^2}\,dx, \qquad \kappa=\tfrac{1}{3}C_V v l, \qquad \frac{\kappa}{\sigma T}=L_0=\frac{\pi^2}{3}\left(\frac{k_B}{e}\right)^2$$

```mermaid
sequenceDiagram
    participant H as Heater
    participant P as Phonons
    participant E as Electrons
    participant S as Sensor
    H->>P: excite lattice modes
    H->>E: excite Fermi-surface electrons
    P->>P: umklapp scattering limits path
    E->>S: carry heat and charge together
    P->>S: carry heat only
    S-->>H: measured kappa and sigma
```

## Deep Dive 4：電學與磁學性質 Deep Dive 4: Electrical and Magnetic Properties

能帶填充一舉分出三類材料：費米能級落在帶內是金屬，落在小帶隙中是半導體，落在大帶隙中是絕緣體。半導體的本徵載子濃度指數依賴帶隙與溫度，摻雜把費米能級推向導帶或價帶，得到電子或空穴主導的導電。遷移率由聲子與雜質散射競爭決定，低溫雜質散射主導、高溫聲子散射主導，遷移率對溫度曲線的峰值位置因此能診斷摻雜水平。

Band filling separates three material classes at a stroke: Fermi level inside a band gives a metal, inside a small gap a semiconductor, inside a large gap an insulator. Intrinsic carrier concentration in a semiconductor depends exponentially on gap and temperature, while doping pushes the Fermi level toward conduction or valence band to give electron- or hole-dominated conduction. Mobility is set by competition between phonon and impurity scattering, impurity-dominated at low temperature and phonon-dominated at high temperature, so the peak of mobility versus temperature diagnoses doping level.

霍爾效應是量測載子的手術刀：電流與磁場叉乘的洛倫茲力把載子推向一側，橫向電壓的符號給載子類型、大小給濃度，與電導率聯立給遷移率。介電響應則是束縛電荷的極化，電子、離子與取向極化在不同頻率先後退出，介電常數隨頻率階梯下降並伴隨損耗峰；鐵電體的自發極化可被電場翻轉，壓電體把應力與極化耦合，是傳感與驅動的物理基礎。

The Hall effect is a scalpel for measuring carriers: the Lorentz force from current crossed with magnetic field pushes carriers sideways, and the transverse voltage sign gives carrier type, its magnitude gives concentration, and combined with conductivity it gives mobility. Dielectric response is polarisation of bound charge, with electronic, ionic and orientational contributions dropping out in turn as frequency rises, so permittivity steps down with loss peaks; ferroelectrics switch spontaneous polarisation with field and piezoelectrics couple stress to polarisation, the physical basis of sensing and actuation.

磁性來自電子自旋與軌道角動量，交換作用使相鄰磁矩傾向平行或反平行，於是出現鐵磁、反鐵磁與亞鐵磁有序。宏觀磁化由磁疇的疇壁移動與磁矩轉動實現，釘扎疇壁的缺陷造成磁滯與矯頑力：軟磁材料要疇壁易動以降低損耗，永磁材料要疇壁難動以保持磁化，同一物理、相反工程。居里溫度以上長程有序消失，磁化率服從居里—外斯律，分母中的溫度偏移記錄交換作用的符號與強弱。

Magnetism comes from electron spin and orbital angular momentum, and exchange coupling makes neighbouring moments prefer parallel or antiparallel alignment, producing ferromagnetic, antiferromagnetic and ferrimagnetic order. Macroscopic magnetisation proceeds by domain-wall motion and moment rotation, while defects pinning walls cause hysteresis and coercivity: soft magnets want walls mobile to cut losses, permanent magnets want walls immobile to retain magnetisation — one physics, opposite engineering. Above the Curie temperature long-range order vanishes and susceptibility follows the Curie–Weiss law, whose temperature offset records the sign and strength of exchange.

超導是電子配對成庫珀對後的宏觀量子凝聚，巴丁—庫珀—施里弗（1957）理論給出能隙約為 1.76 倍玻爾茲曼常數乘臨界溫度。零電阻與邁斯納排磁同時出現，倫敦穿透深度刻畫磁場在表面衰減的長度。超導熱導率在臨界溫度以下下降並不矛盾：配對的電子不攜帶熵，能攜帶熱的正常電子隨溫度降低而減少，而無散射的凝聚體攜帶電流卻不攜帶熱。

Superconductivity is macroscopic quantum condensation of electrons paired into Cooper pairs, with Bardeen, Cooper and Schrieffer (1957) giving a gap near 1.76 times Boltzmann's constant times the critical temperature. Zero resistance and Meissner flux expulsion appear together, and the London penetration depth measures how far field decays from the surface. Falling thermal conductivity below the critical temperature is no contradiction: paired electrons carry no entropy, heat-carrying normal electrons dwindle as temperature drops, and the unscattered condensate carries current without carrying heat.

$$\sigma=ne\mu=\frac{ne^2\tau}{m^*}, \qquad R_H=-\frac{1}{ne}\ \text{(electrons)}, \qquad \chi=\frac{C}{T-\theta}, \qquad \Delta(0)\approx1.76\,k_BT_c$$

```mermaid
stateDiagram-v2
    [*] --> Paramagnetic
    Paramagnetic --> Ferromagnetic: cool below Tc
    Ferromagnetic --> Paramagnetic: heat above Tc
    Ferromagnetic --> Saturated: apply strong field
    Saturated --> Remanent: remove field
    Remanent --> Reversed: reverse field past coercivity
    Reversed --> Remanent: remove field
```

## Deep Dive 5：光學性質與相圖 Deep Dive 5: Optical Properties and Phase Diagrams

光學響應由複折射率統一描述，實部管相位速度、虛部管吸收，吸收係數等於四倍圓周率乘消光係數除以真空波長。金屬中自由電子在等離子體頻率以下屏蔽電場造成高反射，以上電子來不及響應而漸趨透明；半導體在光子能量超過帶隙時發生帶間躍遷，直接帶隙吸收陡峭、間接帶隙需要聲子參與而吸收邊平緩。克拉默斯—克勒尼希關係保證吸收譜與折射率互為希爾伯特變換，量測其一可推算另一。

Optical response is unified by the complex refractive index, whose real part governs phase velocity and imaginary part governs absorption, with absorption coefficient equal to four pi times the extinction coefficient over vacuum wavelength. In metals, free electrons screen the field below the plasma frequency, causing high reflection, and cannot respond above it, so the metal turns transparent; in semiconductors, interband transitions begin when photon energy exceeds the gap, steeply for direct gaps and gradually for indirect gaps needing phonon assistance. Kramers–Kronig relations guarantee absorption and refractive index are Hilbert transforms of each other, so measuring one yields the other.

發光是吸收的逆過程：直接帶隙材料輻射複合快，是發光二極管與激光的選擇；矽的間接帶隙使複合多以熱形式耗散，卻也讓光生載子壽命長，適合太陽能電池。激子是電子空穴束縛態，在低維材料中束縛能大，主導吸收與發射光譜；等離子體共振把光場壓縮到納米尺度，是傳感與表面增強光譜的引擎。

Emission is absorption in reverse: direct-gap materials recombine radiatively and fast, the choice for light-emitting diodes and lasers; silicon's indirect gap dissipates recombination mostly as heat yet gives photogenerated carriers long lifetimes, suiting solar cells. Excitons are bound electron–hole states whose binding is large in low-dimensional materials and dominates their spectra; plasmon resonances compress optical fields to nanometre scales and power sensing and surface-enhanced spectroscopy.

相圖是平衡態的地圖，吉布斯相律數自由度，槓桿定律給相分數，共晶、包晶與固溶度曲線決定凝固路徑與最終組織。但相圖只說終點不說速率：過冷、形核勢壘與擴散距離決定實際組織是平衡的粗大兩相、亞穩的馬氏體，還是非晶。把相圖與時間—溫度—轉變曲線合讀，才是熱處理設計的完整方法；只用槓桿定律預測硬度，會漏掉相的形貌、連通性與界面密度這些真正控制位錯與裂紋的因素。

A phase diagram is a map of equilibrium, with the Gibbs phase rule counting degrees of freedom, the lever rule giving phase fractions, and eutectic, peritectic and solvus lines fixing solidification paths and final microstructure. But the diagram gives destinations, not rates: undercooling, nucleation barriers and diffusion distances decide whether the real structure is coarse equilibrium two-phase, metastable martensite, or amorphous. Reading the phase diagram together with time–temperature–transformation curves is the complete method of heat-treatment design; predicting hardness from the lever rule alone misses phase morphology, connectivity and interface density, the factors that actually control dislocations and cracks.

合金設計因此是多目標權衡：加溶質強化但降低電導，加析出相強化但可能脆化，細化晶粒同時強化增韌卻加速高溫蠕變。現代計算相圖方法把熱力學數據庫與動力學模型結合，篩選成分窗口後再用實驗驗證；物理學家的角色是知道每個模型省略了甚麼，工程師的角色是決定省略是否可接受。

Alloy design is therefore multi-objective balancing: solute strengthens but lowers conductivity, precipitates strengthen but may embrittle, and grain refinement strengthens and toughens while accelerating high-temperature creep. Modern computational phase-diagram methods combine thermodynamic databases with kinetic models to screen composition windows before experimental validation; the physicist's role is knowing what each model omits, and the engineer's role is deciding whether the omission is acceptable.

$$\tilde n=n+i\kappa, \qquad \alpha=\frac{4\pi\kappa}{\lambda_0}, \qquad \omega_p=\sqrt{\frac{ne^2}{\varepsilon_0 m^*}}, \qquad F=\mathcal{C}-P+2$$

```mermaid
timeline
    title From melt to microstructure
    Liquid : homogeneous melt
    Nucleation : undercooling sets barrier
    Growth : diffusion sets spacing
    Solid state : precipitation and ageing
    Service : creep fatigue corrosion
```

## 十道編號詳解 Ten Numbered Solutions

### 詳解 1：銅的布拉格衍射角 Solution 1: Bragg Angle for Copper

銅為面心立方，晶格常數約 3.615 埃，銅靶 X 射線波長約 1.542 埃。最強的 (111) 反射晶面間距等於晶格常數除以根號三，約 2.087 埃。代入布拉格定律，正弦值等於波長除以兩倍間距，約 0.369，得到掠射角約 21.7 度，衍射儀記錄的二倍角約 43.3 度，與標準粉末圖譜一致。若合金化使晶格膨脹百分之一，峰位向低角移動約 0.44 度，這正是用衍射測固溶成分的原理，峰移方向先於精確數值給出定性結論。

Copper is face-centred cubic with lattice parameter about 3.615 ångströms, and copper-target X-rays have wavelength about 1.542 ångströms. The strongest (111) reflection has interplanar spacing equal to the lattice parameter over root three, about 2.087 ångströms. Inserting into Bragg's law, the sine equals wavelength over twice the spacing, about 0.369, giving a glancing angle near 21.7 degrees and a diffractometer angle near 43.3 degrees, matching standard powder patterns. If alloying expands the lattice by one percent, the peak shifts to lower angle by about 0.44 degrees, the principle behind measuring solid-solution content by diffraction, where shift direction gives a qualitative conclusion before precise numbers.

$$d_{111}=\frac{3.615}{\sqrt3}=2.087\ \text{Å},\qquad \sin\theta=\frac{1.542}{2(2.087)}=0.369,\qquad 2\theta\approx43.3^\circ$$

### 詳解 2：平衡空位濃度 Solution 2: Equilibrium Vacancy Concentration

取銅的空位形成能約 1.3 電子伏特，忽略形成熵前因子，平衡空位分數約為形成能除以熱能的負指數。1000 開爾文時熱能約 0.0862 電子伏特，指數約負 15.1，分數約 $2.8\times10^{-7}$，即每三百五十萬個原子約一個空位。室溫時指數約負 50，分數約 $10^{-22}$，平衡值可忽略；因此室溫觀察到的空位幾乎全來自淬火、輻照或塑性變形的非平衡引入，這解釋了淬火後電阻率先高後隨退火下降。

Taking copper's vacancy formation energy as about 1.3 electronvolts and ignoring the formation-entropy prefactor, the equilibrium vacancy fraction is the exponential of minus formation energy over thermal energy. At 1000 kelvin thermal energy is about 0.0862 electronvolts, the exponent is near minus 15.1, and the fraction is about $2.8\times10^{-7}$, roughly one vacancy per three and a half million atoms. At room temperature the exponent is near minus 50 and the fraction near $10^{-22}$, negligible in equilibrium; room-temperature vacancies therefore come almost entirely from quenching, irradiation or plastic deformation, explaining why resistivity is high after quenching and falls during annealing.

$$\frac{n_v}{N}\approx\exp\!\left(-\frac{E_f}{k_BT}\right)=\exp\!\left(-\frac{1.3}{8.617\times10^{-5}\times1000}\right)\approx2.8\times10^{-7}$$

### 詳解 3：霍爾效應求載子 Solution 3: Carriers from the Hall Effect

鍺樣品測得霍爾係數為正 400 立方厘米每庫侖，電導率為 0.02 每歐姆厘米。正號表示空穴主導導電；空穴濃度等於一除以基本電荷與霍爾係數之積，換算後約每立方厘米 $1.6\times10^{16}$ 個。霍爾遷移率等於電導率乘霍爾係數，約 8 平方厘米每伏特秒，遠低於純鍺的空穴遷移率，提示樣品缺陷或補償摻雜嚴重。注意公式符號：電子主導時霍爾係數為負，濃度取絕對值，切勿把負號帶進濃度。

A germanium sample shows Hall coefficient plus 400 cubic centimetres per coulomb and conductivity 0.02 per ohm-centimetre. The positive sign means holes dominate conduction; hole concentration equals one over the product of elementary charge and Hall coefficient, about $1.6\times10^{16}$ per cubic centimetre after unit conversion. Hall mobility equals conductivity times Hall coefficient, about 8 square centimetres per volt-second, far below pure germanium hole mobility, indicating heavy defects or compensating doping. Mind the sign convention: electron-dominated samples give negative Hall coefficient, and concentration uses its magnitude, never carrying the minus sign into a density.

$$p=\frac{1}{eR_H}=\frac{1}{(1.602\times10^{-19})(400\times10^{-6})}\approx1.6\times10^{22}\ \text{m}^{-3}=1.6\times10^{16}\ \text{cm}^{-3},\qquad \mu_H=\sigma R_H\approx8\ \text{cm}^2/\text{V·s}$$

### 詳解 4：德拜三次方熱容 Solution 4: Debye Cubic Heat Capacity

銅的德拜溫度約 343 開爾文，在 10 開爾文遠低於德拜溫度，晶格熱容用三次方公式：係數十二乘圓周率四次方除以五，再乘氣體常數，約每摩爾開爾文 1944 焦耳，乘上溫度比的三次方約 $2.48\times10^{-5}$，得每摩爾開爾文約 0.048 焦耳。電子項係數約每摩爾開爾文平方 0.70 毫焦耳，在 10 開爾文貢獻約 0.0070 焦耳每摩爾開爾文，約佔總量八分之一；降到 2 開爾文電子項反超，這正是低溫量熱能分離兩項的原因。

Copper's Debye temperature is about 343 kelvin, so at 10 kelvin, far below it, lattice heat capacity follows the cubic formula: the coefficient twelve pi to the fourth over five, times the gas constant, is about 1944 joules per mole-kelvin, times the cubed temperature ratio near $2.48\times10^{-5}$ gives about 0.048 joules per mole-kelvin. The electronic coefficient is about 0.70 millijoules per mole-kelvin-squared, contributing roughly 0.0070 joules per mole-kelvin at 10 kelvin, about one eighth of the total; by 2 kelvin the electronic term overtakes, which is why low-temperature calorimetry can separate the two.

$$C_V^{\text{lat}}\approx\frac{12\pi^4}{5}R\left(\frac{T}{\theta_D}\right)^3=1944\left(\frac{10}{343}\right)^3\approx0.048\ \text{J/mol·K}$$

### 詳解 5：維德曼—弗朗茨檢驗 Solution 5: Checking Wiedemann–Franz

室溫金熱導率約每米開爾文 317 瓦，電導率約每米 $4.1\times10^7$ 西門子，溫度 300 開爾文。洛倫茲數等於熱導率除以電導率與溫度之積，約 $2.58\times10^{-8}$ 瓦歐姆每開爾文平方，與自由電子理論值 $2.44\times10^{-8}$ 相差約百分之六。偏差來源包括聲子熱導的小貢獻、散射非彈性與能帶效應；若用此關係由電阻率估算合金熱導，誤差通常在百分之十量級，工程上可用但須註明是估算。

Room-temperature gold has thermal conductivity about 317 watts per metre-kelvin and electrical conductivity about $4.1\times10^7$ siemens per metre at 300 kelvin. The Lorenz number, thermal conductivity over the product of electrical conductivity and temperature, is about $2.58\times10^{-8}$ watt-ohms per kelvin squared, roughly six percent above the free-electron value $2.44\times10^{-8}$. Deviations come from a small phonon heat contribution, inelastic scattering and band effects; estimating alloy thermal conductivity from resistivity this way is typically good to about ten percent, usable in engineering if labelled an estimate.

$$L=\frac{\kappa}{\sigma T}=\frac{317}{(4.1\times10^7)(300)}\approx2.58\times10^{-8}\ \text{W·Ω·K}^{-2}\quad\text{vs}\quad L_0=2.44\times10^{-8}$$

### 詳解 6：金膜的光學穿透深度 Solution 6: Optical Penetration in Gold

波長 550 納米處金的消光係數約 2.5，吸收係數等於四倍圓周率乘消光係數除以波長，約每米 $5.7\times10^7$，穿透深度為其倒數，約 17.5 納米。厚度 100 納米的金膜約為 5.7 個穿透深度，透射強度衰減為入射的 $e^{-5.7}$，約千分之三，實際還要扣除表面反射。等離子體納米天線把金膜或金顆粒尺寸控制在數十納米，正是為了讓光場與金屬體積充分耦合而又不被完全吸收。

At 550 nanometres gold's extinction coefficient is about 2.5, so the absorption coefficient, four pi times extinction over wavelength, is about $5.7\times10^7$ per metre and the penetration depth its reciprocal, about 17.5 nanometres. A 100-nanometre gold film is about 5.7 penetration depths, attenuating transmitted intensity to $e^{-5.7}$, roughly three parts in a thousand, before surface reflection is even counted. Plasmonic nanoantennas keep gold film or particle dimensions at tens of nanometres precisely so the optical field couples through the metal volume without being wholly absorbed.

$$\alpha=\frac{4\pi\kappa}{\lambda_0}=\frac{4\pi(2.5)}{550\times10^{-9}}\approx5.7\times10^7\ \text{m}^{-1},\qquad \delta=\frac1\alpha\approx17.5\ \text{nm}$$

### 詳解 7：位錯密度與加工硬化 Solution 7: Dislocation Density and Work Hardening

泰勒關係把流變應力增量寫成取向因子、常數、剪切模量、柏格斯矢量與位錯密度平方根之積。銅的剪切模量約 48 吉帕，柏格斯矢量約 0.256 納米，取取向因子 3、常數 0.3，係數約 11 帕斯卡米。位錯密度由退火態每平方米 $10^{10}$ 升到冷加工後 $10^{14}$，平方根由 $10^5$ 升到 $10^7$ 每米，應力增量由約 1 兆帕升到約 110 兆帕；加上約 20 兆帕的摩擦應力，屈服強度約 130 兆帕，與冷拉銅線的量級相符。

The Taylor relation writes flow-stress increment as orientation factor times a constant times shear modulus times Burgers vector times square root of dislocation density. For copper, shear modulus about 48 gigapascals and Burgers vector about 0.256 nanometres, with orientation factor 3 and constant 0.3, give a coefficient near 11 pascal-metres. Raising dislocation density from $10^{10}$ per square metre annealed to $10^{14}$ after cold work raises its square root from $10^5$ to $10^7$ per metre, and the stress increment from about 1 megapascal to about 110 megapascals; adding roughly 20 megapascals of friction stress gives yield strength near 130 megapascals, matching cold-drawn copper wire.

$$\Delta\sigma=M\alpha Gb\sqrt{\rho}\approx3(0.3)(48\times10^9)(0.256\times10^{-9})(10^7)\approx110\ \text{MPa}$$

### 詳解 8：霍爾—佩奇晶粒強化 Solution 8: Hall–Petch Grain Refinement

取低碳鋼的摩擦應力約 70 兆帕，霍爾—佩奇斜率約 0.74 兆帕根號米。晶粒尺寸 100 微米時，尺寸負二分之一次方為每根號米 100，強化項約 74 兆帕，屈服強度約 144 兆帕；細化到 10 微米，強化項約 234 兆帕，屈服強度約 304 兆帕，強度翻倍而韌性通常同時改善，因為裂紋在每個晶界都要重新形核。但外推到 10 納米會預言數吉帕，實際晶界滑移使關係失效，提醒我們經驗律有適用窗口。

Take mild steel friction stress about 70 megapascals and Hall–Petch slope about 0.74 megapascal root-metres. At grain size 100 micrometres, inverse square root of size is 100 per root-metre, the strengthening term is about 74 megapascals and yield strength about 144 megapascals; refining to 10 micrometres raises the term to about 234 megapascals and yield strength to about 304 megapascals, doubling strength while toughness usually improves too, since cracks must renucleate at each boundary. Extrapolating to 10 nanometres would predict gigapascals, but grain-boundary sliding invalidates the relation there, a reminder that empirical laws have validity windows.

$$\sigma_y=70+0.74\,d^{-1/2};\quad d=10^{-4}\,\text{m}\Rightarrow144\ \text{MPa};\quad d=10^{-5}\,\text{m}\Rightarrow304\ \text{MPa}$$

### 詳解 9：槓桿定律與相分數 Solution 9: Lever Rule and Phase Fractions

某二元合金總成分為百分之四十的溶質，兩相平衡成分分別為百分之十與百分之八十。槓桿定律給出富溶質相分數等於總成分減貧相成分，再除以兩相成分差，即三十除以七十，約百分之四十三；貧相約百分之五十七。注意這是質量或摩爾分數，換成體積分數還要除以各自密度。更重要的是，分數相同而形貌不同——層片共晶、孤立顆粒或連通網絡——硬度與韌性可以差很遠，相分數只是組織描述的第一個數字。

A binary alloy has overall composition forty percent solute, with equilibrium phase compositions ten and eighty percent. The lever rule gives the solute-rich phase fraction as overall minus lean composition over the composition gap, thirty over seventy, about forty-three percent, leaving about fifty-seven percent lean phase. Note this is mass or mole fraction; volume fraction requires dividing by the respective densities. More importantly, equal fractions with different morphology — lamellar eutectic, isolated particles, or a connected network — can differ greatly in hardness and toughness, so phase fraction is only the first number describing microstructure.

$$f_\beta=\frac{C_0-C_\alpha}{C_\beta-C_\alpha}=\frac{40-10}{80-10}\approx0.43,\qquad f_\alpha\approx0.57$$

### 詳解 10：鈮的超導能隙與相干長度 Solution 10: Niobium Gap and Coherence Length

鈮的臨界溫度約 9.2 開爾文，弱耦合巴丁—庫珀—施里弗關係給出零溫能隙約 1.76 倍玻爾茲曼常數乘臨界溫度，約 1.40 毫電子伏特；拆散一個庫珀對需兩倍能隙，約 2.80 毫電子伏特，對應遠紅外光子。取費米速度約每秒 $1.37\times10^6$ 米，皮帕德相干長度等於約化普朗克常數乘費米速度除以圓周率乘能隙，約 205 納米。合金化引入散射可縮短有效相干長度並提高上臨界磁場，這是實用超導磁體用鈮鈦合金而非純鈮的原因之一。

Niobium's critical temperature is about 9.2 kelvin, and the weak-coupling Bardeen–Cooper–Schrieffer relation gives a zero-temperature gap near 1.76 times Boltzmann's constant times critical temperature, about 1.40 millielectronvolts; breaking a Cooper pair costs twice the gap, about 2.80 millielectronvolts, a far-infrared photon. With Fermi velocity about $1.37\times10^6$ metres per second, the Pippard coherence length, reduced Planck constant times Fermi velocity over pi times gap, is about 205 nanometres. Alloying introduces scattering that shortens the effective coherence length and raises the upper critical field, one reason practical superconducting magnets use niobium–titanium alloy rather than pure niobium.

$$\Delta(0)=1.76\,k_BT_c\approx1.76(8.617\times10^{-5})(9.2)\approx1.40\ \text{meV},\qquad \xi_0=\frac{\hbar v_F}{\pi\Delta(0)}\approx205\ \text{nm}$$

## 總結與自學檢查 Summary and Self-Check

把全課壓縮成一句話：鍵結與結構給出性質的舞台，缺陷與微結構決定實際演出，載體與散射給出輸運的數量級，相圖與動力學決定組織如何演化。複習時任選一種材料，依次寫出它的晶體結構、主要缺陷、電熱力磁光五種性質的載體與限制機制，再用一道手算核對數量級；能獨立完成這條鏈，才算把公式變成理解。下一步可對照卡洛斯特（2018）做習題，並用公開材料數據庫核對自己估算的模量、帶隙與熱導率。

Compressing the whole course into one sentence: bonding and structure set the stage for properties, defects and microstructure decide the actual performance, carriers and scattering give transport orders of magnitude, and phase diagrams with kinetics decide how microstructure evolves. When revising, pick any material and write out its crystal structure, dominant defects, and the carrier plus limiting mechanism for electrical, thermal, mechanical, magnetic and optical behaviour, then check one order of magnitude by hand; completing that chain unaided means formulae have become understanding. Next, work problems from Callister (2018) and check your estimated modulus, gap and thermal conductivity against public materials databases.

```mermaid
graph LR
    A[Bonding and structure] --> B[Defects and microstructure]
    B --> C[Carriers and scattering]
    C --> D[Measured properties]
    E[Phase diagram] --> B
    F[Kinetics] --> B
    D --> G[Design trade-offs]
    G --> A
```

## 量測方法速覽 Measurement Methods at a Glance

結構用 X 射線或中子衍射量晶格與相組成，用電子顯微鏡看位錯、析出相與晶界形貌；兩者互補，因為衍射給統計平均、顯微鏡給局部真相。只看顯微照片容易以偏概全，只看衍射峰又會漏掉少量但關鍵的第二相，合格的材料表徵永遠是多種探針交叉驗證。

Structure is measured by X-ray or neutron diffraction for lattice and phase composition, and by electron microscopy for dislocations, precipitates and grain-boundary morphology; the two complement each other because diffraction gives statistical averages while microscopy gives local truth. Microscopy alone invites overgeneralising from one field of view, while diffraction alone can miss a minor but decisive second phase, so competent materials characterisation always cross-checks several probes.

電學量測要用四探針消除接觸電阻，霍爾量測要反轉磁場與電流以消去熱電與錯位電壓；熱導量測要防輻射與對流漏熱，低溫下尤其如此。許多文獻中互相矛盾的數值，追根究底是量測幾何與寄生效應未處理，而非材料本身善變，讀數據先讀方法部分。

Electrical measurement should use four probes to eliminate contact resistance, and Hall measurement should reverse field and current to cancel thermoelectric and misalignment voltages; thermal-conductivity measurement must guard against radiative and convective heat leaks, especially at low temperature. Many contradictory values in the literature trace back to unhandled measurement geometry and parasitic effects rather than fickle materials, so read the methods section before the data.

力學測試要報告應變速率與溫度，磁測量要報告退磁因子與樣品形狀，光學量測要報告表面粗糙度與氧化層；這些元數據決定數值能否與他人比較。把元數據與數值一起記錄，是區分實驗物理與數字收藏的習慣。

Mechanical tests should report strain rate and temperature, magnetic measurements the demagnetising factor and sample shape, and optical measurements surface roughness and oxide layers; such metadata decide whether values can be compared with others. Recording metadata together with numbers is the habit that separates experimental physics from number collecting.

- 衍射定晶格，顯微鏡定形貌。
- Diffraction fixes the lattice; microscopy fixes the morphology.
- 四探針測電阻，霍爾測載子。
- Four probes measure resistance; the Hall effect measures carriers.
- 量熱分電子與聲子，熱導分載體與散射。
- Calorimetry separates electrons from phonons; thermal conductivity separates carriers from scattering.
- 拉伸給強度，斷裂試驗給韌性。
- Tensile tests give strength; fracture tests give toughness.
- 磁滯回線給矯頑力與剩磁，形狀修正不可省。
- Hysteresis loops give coercivity and remanence, and shape correction is not optional.
- 橢圓偏振給複折射率，吸收譜給帶隙。
- Ellipsometry gives the complex refractive index; absorption spectra give the band gap.

## References 參考文獻

- Ashcroft, N. W., and Mermin, N. D. (1976). *Solid State Physics*. Holt, Rinehart and Winston.
- Bardeen, J., Cooper, L. N., and Schrieffer, J. R. (1957). Theory of superconductivity. *Physical Review*, 108, 1175–1204.
- Bloch, F. (1928). Über die Quantenmechanik der Elektronen in Kristallgittern. *Zeitschrift für Physik*, 52, 555–600.
- Callister, W. D., and Rethwisch, D. G. (2018). *Materials Science and Engineering: An Introduction* (10th ed.). Wiley.
- Debye, P. (1912). Zur Theorie der spezifischen Wärmen. *Annalen der Physik*, 39, 789–839.
- Drude, P. (1900). Zur Elektronentheorie der Metalle. *Annalen der Physik*, 306, 566–613.
- Einstein, A. (1907). Die Plancksche Theorie der Strahlung und die Theorie der spezifischen Wärme. *Annalen der Physik*, 22, 180–190.
- Heyd, J., Scuseria, G. E., and Ernzerhof, M. (2003). Hybrid functionals based on a screened Coulomb potential. *Journal of Chemical Physics*, 118, 8207–8215.
- Hohenberg, P., and Kohn, W. (1964). Inhomogeneous electron gas. *Physical Review*, 136, B864–B871.
- Kittel, C. (2005). *Introduction to Solid State Physics* (8th ed.). Wiley.
- Kohn, W., and Sham, L. J. (1965). Self-consistent equations including exchange and correlation effects. *Physical Review*, 140, A1133–A1138.
- Nye, J. F. (1957). *Physical Properties of Crystals*. Oxford University Press.
