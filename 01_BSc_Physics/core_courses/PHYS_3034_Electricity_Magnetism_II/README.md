# PHYS 3034 Electricity and Magnetism II 電磁學 II

## 課程定位 / Course Overview

本課程是電磁學的第二部分，重點不再只是靜電場與靜磁場，而是隨時間變化的場如何互相生成、如何以光速傳播、如何攜帶能量與動量，以及加速電荷如何輻射電磁波。
This course studies time-dependent fields, electromagnetic waves, radiation, and the relativistic unity of electricity and magnetism.

學習這門課時，最重要的轉變是把電場與磁場看成一個統一物理實體的兩個面向，而不是兩種互不相干的力。
The central shift is to treat electric and magnetic fields as two aspects of one electromagnetic field.

靜電學中的庫侖定律看似是超距作用，但完整的理論告訴我們，任何場的改變都只能以有限速度傳播，這個速度正是真空光速。
Changes in the field propagate at a finite speed, the speed of light in vacuum, so causality is built into the theory.

本檔案以中英對照方式整理核心概念、推導與計算，適合配合 Griffiths 的教材逐章自學與複習考試。
The notes are bilingual and are designed for self-study alongside a standard undergraduate textbook.

全課的主線可以概括為四步：先寫下場方程，再求波動解，然後計算能量流，最後把源頭的運動與輻射連接起來。
The logical arc runs from field equations to waves, then to energy flow, and finally to radiation from moving charges.

相對論部分不是附加章節，而是檢驗整套理論一致性的關鍵，因為電磁學先於狹義相對論預言了光速不變的結構。
Relativity is not an add-on; electromagnetism already contains the structure that later forced a revision of space and time.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| English | 中文 | Symbol | Meaning 意義 |
|---|---|---|---|
| Electric field | 電場 | E | Force per unit charge 單位電荷受力 |
| Magnetic field | 磁場 | B | Field that deflects moving charges 使運動電荷偏轉的場 |
| Displacement current | 位移電流 | epsilon0 dE/dt | Changing electric field as a source 變化的電場作為源 |
| Poynting vector | 坡印廷向量 | S | Energy flux per unit area 單位面積能量流 |
| Radiation pressure | 輻射壓 | P_rad | Momentum carried by waves 波攜帶的動量造成的壓力 |
| Retarded time | 推遲時間 | t_r | Source time delayed by travel time 計入傳播延遲的源時間 |
| Retarded potential | 推遲勢 | V and A | Potentials evaluated at retarded time 在推遲時間取值的勢 |
| Gauge invariance | 規範不變性 | gauge | Potentials are not unique 勢的表示不唯一 |
| Skin depth | 趨膚深度 | delta | Penetration depth in a conductor 場進入導體的深度 |
| Refractive index | 折射率 | n | Ratio of light speeds 光速之比 |
| Fresnel coefficient | 菲涅耳係數 | r and t | Reflection and transmission amplitudes 反射與透射振幅 |
| Brewster angle | 布魯斯特角 | theta_B | Angle of zero p reflection p 偏振反射為零的角度 |
| Larmor formula | 拉莫爾公式 | P | Power radiated by accelerating charge 加速電荷輻射功率 |
| Synchrotron radiation | 同步輻射 | synchrotron | Radiation from relativistic circular motion 相對論圓周運動的輻射 |
| Field tensor | 場張量 | F | Relativistic package of E and B 電場與磁場的相對論封裝 |
| Four-potential | 四維勢 | A_mu | Scalar and vector potentials unified 標量勢與向量勢的統一 |
| Waveguide | 波導 | guide | Structure confining waves 限制波傳播的結構 |
| Antenna gain | 天線增益 | G | Directivity relative to isotropic 相對各向同性的方向性 |

## 五個核心心智模型 / Five Core Mental Models

### 1. 場是真實的物理實體 / Fields Are Real Physical Entities

電荷不直接隔空作用於遠處電荷，而是先在周圍建立場，場再以有限速度把影響傳出去。
Charges create fields, and fields carry influence at finite speed.

因此能量與動量可以暫時儲存在真空中的場裏，即使那裏沒有任何物質。
Energy and momentum can reside in the field itself, even in empty space.

這個觀點由 Faraday (1831) 的力線圖像萌芽，後來被完整的場方程嚴格化。
The field picture grew from lines of force into a quantitative theory.

考試中遇到能量去向問題時，先問能量儲存在哪裏的場、又沿哪個方向流動。
When tracking energy, ask where field energy sits and which way it flows.

### 2. 變化的電場生磁場，變化的磁場生電場 / Changing Fields Generate Each Other

法拉第定律說變化的磁通量產生環繞電場，安培定律的修正項說變化的電通量產生環繞磁場。
A changing magnetic flux creates a circulating electric field, and a changing electric flux creates a circulating magnetic field.

兩者互相維持，便不需要介質也能形成自持傳播的電磁波。
Mutual generation allows a self-sustaining wave with no medium.

Maxwell (1865) 加入位移電流項，補齊了電荷守恆並預言了電磁波。
The displacement current completed charge conservation and predicted electromagnetic waves.

Hertz (1887) 在實驗中產生並偵測到電磁波，證實了這個預言。
Experiments later produced and detected such waves in the laboratory.

### 3. 波攜帶能量與動量 / Waves Carry Energy and Momentum

坡印廷向量給出單位面積、單位時間流過的能量，方向沿傳播方向。
The Poynting vector gives energy crossing unit area per unit time.

因為波有動量，照射到表面時會產生輻射壓，完全吸收與完全反射的壓力相差一倍。
Because waves carry momentum, they exert radiation pressure on surfaces.

Poynting (1884) 提出了能量流的向量表達，使能量守恆可以寫成局域形式。
Energy conservation can then be written locally, point by point.

太陽帆、光鑷與雷射冷卻都直接利用了輻射的動量傳遞。
Solar sails and optical tweezers exploit this momentum transfer directly.

### 4. 輻射來自加速電荷 / Radiation Comes from Accelerating Charges

靜止電荷只有靜電場，勻速運動電荷的場隨它一起移動，兩者都不向無窮遠送出能量。
Static and uniformly moving charges do not radiate energy to infinity.

只有加速時，場線出現折 kink 並脫離電荷，以一除以距離的輻射場形式傳播出去。
Acceleration creates a kink in field lines that detaches and propagates away.

Larmor (1897) 給出了非相對論加速電荷的輻射功率公式。
The nonrelativistic radiated power is proportional to charge squared and acceleration squared.

天線、同步輻射光源與韌致輻射本質上都是同一機制的不同速度與幾何版本。
Antennas and synchrotron sources are versions of the same mechanism.

### 5. 電與磁是相對論統一體 / Electricity and Magnetism Are Relativistically Unified

在一個慣性系中純電場的現象，在另一個慣性系中會同時出現磁場分量。
A purely electric field in one frame generally has magnetic components in another frame.

因此磁力可以理解為電場在運動參考系中的相對論修正，而非獨立的基本力。
Magnetism can be viewed as a relativistic aspect of electricity.

Einstein (1905) 以光速不變與相對性原理重建了力學，使電磁學方程在所有慣性系中形式相同。
Special relativity made the field equations form-invariant in all inertial frames.

Lorentz (1895) 的變換早已隱含在方程的對稱性之中，只是物理詮釋後來才被看清。
The symmetry of the equations was present before its physical meaning was clarified.

## 三個根本分歧 / Three Fundamental Disagreements

### 分歧一：超距作用還是場論 / Action at a Distance versus Field Theory

超距作用派的最強論點是庫侖定律與牛頓引力形式簡單、計算方便，在靜態問題中完全夠用。
The strongest case for action at a distance is simplicity and success in static problems.

場論派的最強論點是有限傳播速度、局域能量守恆，以及電磁波可以脫離源獨立存在。
The strongest case for fields is finite propagation, local energy conservation, and waves existing far from sources.

裁決是場論勝出，因為輻射在源停止後仍可被遠處接收，能量在途中必須有載體。
The verdict favours fields, since radiation in transit must carry energy somewhere.

現代物理把場視為基本實體，粒子則是場的激發，這是場論圖像的延伸。
Modern physics extends this view by treating particles as excitations of fields.

### 分歧二：以太還是無以太 / Ether versus No Ether

以太派的最強論點是波通常需要介質，電磁波也應有承載介質並定義絕對靜止系。
The strongest ether argument was that waves normally need a medium and a preferred rest frame.

反對派的最強論點是干涉實驗測不到地球相對以太的運動，且方程本身不挑選特殊參考系。
Opponents noted that interferometry found no ether drift and the equations select no preferred frame.

裁決是無以太的相對論詮釋勝出，光速不變是時空結構的性質而非介質的性質。
The verdict is that light speed invariance reflects spacetime structure, not a material medium.

需要注意的是，真空仍有電磁性質如介電常數與磁導率，但這不等於力學以太。
Vacuum constants describe field response, not a mechanical ether wind.

### 分歧三：古典場還是量子場 / Classical Field versus Quantum Field

古典派的最強論點是麥克斯韋方程在天線、光學與電路尺度上精度極高且計算直接。
The classical theory is extremely accurate for antennas, optics, and circuits.

量子派的最強論點是光電效應、黑體輻射與自發輻射需要光子與量子化場才能解釋。
Quantum theory is required for the photoelectric effect, blackbody radiation, and spontaneous emission.

Dirac (1927) 把電磁場量子化，開啟了量子電動力學的道路。
Quantizing the electromagnetic field opened the path to quantum electrodynamics.

裁決是兩者適用範圍不同：光子數巨大時古典場是極佳近似，單光子尺度必須用量子場。
The verdict is scale-dependent: classical fields work for huge photon numbers, quantum fields for few photons.

本課程使用古典理論，但應知道它的邊界在哪裏，避免把近似當成最終真理。
Knowing the boundary of the classical approximation is part of mastering it.

## 十條深度理解問題 / Ten Deep Understanding Questions

1. 為何真空平面波中電場、磁場與傳播方向三者互相垂直？請從散度方程與旋度方程分別論證。
Why are the electric field, magnetic field, and propagation direction mutually perpendicular in vacuum?

2. 如何由能量守恆推導坡印廷定理，並解釋導線中能量主要由場在導線外傳輸這句話？
How does energy conservation lead to the Poynting theorem, and how is energy transported outside a wire?

3. 為何推遲時間必須是源時間加上距離除以光速，而不是同時取值？若改用超前勢會違反甚麼？
Why must potentials be evaluated at the retarded time, and what would advanced potentials violate?

4. 加速電荷的輻射場為何按一除以距離衰減，而靜電場按一除以距離平方衰減？
Why does the radiation field fall as inverse distance while the static field falls faster?

5. 導體中電磁波的趨膚深度如何隨頻率與電導率變化，對高頻電路設計有何後果？
How does skin depth depend on frequency and conductivity, and why does it matter for circuits?

6. 正入射反射係數公式如何由邊界條件得到，為何折射率匹配可以減少反射？
How do boundary conditions give the normal-incidence reflection coefficient?

7. 布魯斯特角處為何 p 偏振反射消失？請用振盪偶極輻射方向圖給出直觀解釋。
Why does p-polarized reflection vanish at the Brewster angle?

8. 半波偶極天線的方向圖與增益如何由電流分佈積分得到，與短偶極有何不同？
How do the pattern and gain of a half-wave dipole follow from its current distribution?

9. 為何說磁場是電場的相對論效應？請以兩條載流導線或運動電荷為例說明。
In what sense is magnetism a relativistic effect of electricity?

10. 場張量的兩個不變量分別是甚麼，它們如何判斷一個場能否變換成純電場或純磁場？
What are the two field invariants, and how do they classify fields under boosts?

## Deep Dive 1 真空平面波與能量流 / Plane Waves and Energy Flow

真空中的麥克斯韋方程組是本章的出發點，四條方程分別描述電場散度、磁場散度、法拉第定律與安培定律的修正形式。
The vacuum field equations are the starting point for everything in this course.

$$
\nabla \cdot \mathbf{E} = \frac{\rho}{\epsilon_0}, \qquad \nabla \cdot \mathbf{B} = 0
$$

符號說明：rho 是電荷密度，epsilon0 是真空介電常數，散度量度場從一點淨流出的程度。
Here rho is charge density and epsilon0 is the vacuum permittivity.

$$
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}, \qquad \nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
$$

符號說明：J 是電流密度，mu0 是真空磁導率，右邊第二項即位移電流的貢獻。
Here J is current density and mu0 is the vacuum permeability.

在無源真空中對法拉第定律取旋度，並代入安培定律，便得到電場的波動方程。
Taking the curl of the induction law in source-free vacuum yields the wave equation.

$$
\nabla^2 \mathbf{E} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}, \qquad c = \frac{1}{\sqrt{\mu_0 \epsilon_0}}
$$

符號說明：c 是波速，數值約為每秒三億米，與測得的光速一致，這不是巧合而是理論預言。
The wave speed computed from electric and magnetic constants matches the measured speed of light.

平面波解取複數形式時，散度方程要求波向量與電場垂直，旋度方程要求磁場沿波向量叉乘電場方向。
For a plane wave, divergence conditions give transversality and curl conditions fix the magnetic direction.

$$
\mathbf{B} = \frac{1}{c} \hat{\mathbf{k}} \times \mathbf{E}, \qquad E = cB
$$

符號說明：k 帽是傳播方向單位向量，電場振幅是磁場振幅的 c 倍，單位檢查時伏特每米除以特斯拉正好是速度。
The amplitude ratio has units of speed, which is a useful dimensional check.

能量密度在電場與磁場之間平均分配，坡印廷向量則指出能量流動的方向與大小。
Energy density is shared equally between electric and magnetic parts in a plane wave.

$$
u = \frac{1}{2}\epsilon_0 E^2 + \frac{1}{2\mu_0} B^2, \qquad \mathbf{S} = \frac{1}{\mu_0} \mathbf{E} \times \mathbf{B}
$$

符號說明：u 是單位體積能量，S 是單位面積功率，兩者之比給出能量傳輸速度。
The ratio of flux to density gives the energy transport speed.

```mermaid
flowchart LR
  A[Changing magnetic field] --> B[Circulating electric field]
  B --> C[Changing electric field]
  C --> D[Circulating magnetic field]
  D --> A
  B --> E[Energy flow]
  D --> E
```

上圖顯示自持傳播的邏輯閉環：任一場的變化都生成另一場，波因此無需介質。
The loop shows why the wave sustains itself without a medium.

偏振描述電場向量末端隨時間描出的軌跡，線偏振、圓偏振與橢圓偏振是三種基本情形。
Polarization describes the path traced by the electric field tip over time.

圓偏振波攜帶角動量，這一點在光與原子相互作用的選擇定則中非常重要。
Circularly polarized light carries angular momentum and obeys selection rules in atoms.

## Deep Dive 2 介質中的波與邊界條件 / Waves in Media and Boundary Conditions

進入線性介質後，電位移與磁場強度把束縛電荷與束縛電流的效應打包進介電常數與磁導率。
In linear media, material response is packaged into permittivity and permeability.

$$
\mathbf{D} = \epsilon \mathbf{E}, \qquad \mathbf{H} = \frac{1}{\mu} \mathbf{B}, \qquad n = \sqrt{\frac{\epsilon \mu}{\epsilon_0 \mu_0}}
$$

符號說明：n 是折射率，多數光學材料磁性很弱，折射率近似等於相對介電常數的平方根。
For most optical materials the refractive index is set mainly by permittivity.

介面邊界條件來自把場方程在薄盒與薄迴路上積分，結論是切向電場連續、法向電位移的跳變由自由面電荷決定。
Boundary conditions follow from integral forms applied to thin boxes and loops at an interface.

Fresnel (1823) 推導了反射與透射振幅隨入射角與偏振的變化公式。
Reflection and transmission amplitudes depend on angle and polarization.

正入射時公式最簡單，反射功率比例只取決於兩邊折射率之差與和。
At normal incidence the reflected power fraction depends only on the index contrast.

$$
R = \left( \frac{n_1 - n_2}{n_1 + n_2} \right)^2, \qquad T = \frac{4 n_1 n_2}{(n_1 + n_2)^2}
$$

符號說明：R 是反射功率比例，T 是透射功率比例，兩者之和等於一，這是能量守恆的檢查。
The sum of reflected and transmitted fractions equals one, as energy conservation requires.

Brewster (1815) 發現特定入射角下反射光完全線偏振，這個角度滿足正切等於折射率之比。
At a special angle the reflected light is completely polarized.

$$
\tan \theta_B = \frac{n_2}{n_1}
$$

符號說明：theta_B 是布魯斯特角，此時反射光與折射光互相垂直。
At this angle the reflected and refracted rays are perpendicular.

導體是極端介質，自由電荷迅速響應，使波在趨膚深度內衰減並把能量轉成焦耳熱。
In conductors the wave decays within the skin depth and deposits Joule heat.

$$
\delta = \sqrt{\frac{2}{\mu \omega \sigma}}
$$

符號說明：sigma 是電導率，omega 是角頻率，頻率越高趨膚深度越小，高頻電流只走導線表面。
Higher frequency means thinner skin depth, so radio-frequency current hugs the surface.

```mermaid
sequenceDiagram
  participant Source
  participant Interface
  participant Medium
  Source->>Interface: Incident wave arrives
  Interface->>Source: Reflected wave returns
  Interface->>Medium: Transmitted wave enters
  Medium->>Medium: Absorption converts energy to heat
```

上圖以時序方式顯示入射、反射、透射與吸收的先後關係。
The sequence view separates incident, reflected, transmitted, and absorbed energy.

全反射發生在光由光密介質射向光疏介質且入射角超過臨界角時，倏逝波沿介面傳播但不傳輸平均功率。
Total internal reflection produces an evanescent wave that carries no average power across the interface.

光纖通訊正是利用全反射把光限制在纖芯中長距離傳輸，損耗可低至每公里零點二分貝量級。
Optical fibres guide light by total internal reflection over long distances.

## Deep Dive 3 推遲勢與輻射 / Retarded Potentials and Radiation

勢的語言把四條場方程化簡為兩個波動方程，前提是選好規範，洛倫茲規範最適合相對論討論。
Potentials simplify the equations once a gauge is chosen, with the Lorenz gauge suited to relativity.

$$
\nabla^2 V - \frac{1}{c^2} \frac{\partial^2 V}{\partial t^2} = -\frac{\rho}{\epsilon_0}, \qquad \nabla^2 \mathbf{A} - \frac{1}{c^2} \frac{\partial^2 \mathbf{A}}{\partial t^2} = -\mu_0 \mathbf{J}
$$

符號說明：V 是標量勢，A 是向量勢，方程右邊是源，左邊是波動算符作用在勢上。
The scalar and vector potentials obey wave equations sourced by charge and current.

波動方程的物理解是推遲勢，即場點現在的勢取決於源在較早時刻的狀態。
The physical solution evaluates sources at the retarded time.

$$
V(\mathbf{r}, t) = \frac{1}{4\pi \epsilon_0} \int \frac{\rho(\mathbf{r}', t_r)}{|\mathbf{r} - \mathbf{r}'|} d^3 r', \qquad t_r = t - \frac{|\mathbf{r} - \mathbf{r}'|}{c}
$$

符號說明：帶撇量是源點位置，推遲時間扣除了光從源點走到場點所需的時間。
The retarded time subtracts the light travel time from source to field point.

對振盪電偶極子，遠場輻射的電場沿極角方向，強度正比於偶極矩二階導數與角度正弦。
For an oscillating dipole the far field is transverse and strongest perpendicular to the axis.

$$
P = \frac{p_0^2 \omega^4}{12 \pi \epsilon_0 c^3}
$$

符號說明：p0 是偶極矩振幅，功率正比於頻率四次方，這解釋了天空為何是藍色。
The fourth power of frequency explains why blue light scatters far more than red.

單個加速電荷的拉莫爾公式是偶極輻射的粒子版本，功率正比於加速度平方。
The Larmor formula is the single-particle version of dipole radiation.

$$
P = \frac{q^2 a^2}{6 \pi \epsilon_0 c^3}
$$

符號說明：q 是電荷，a 是加速度，單位檢查給出瓦特，靜止或勻速時功率為零，符合預期極限。
The units reduce to watts and the power vanishes without acceleration, as required.

相對論版本顯示垂直加速度比平行加速度輻射強得多，同步輻射因此極為明亮且方向集中。
Relativistic perpendicular acceleration radiates far more strongly, making synchrotron sources bright.

```mermaid
stateDiagram-v2
  [*] --> StaticCharge
  StaticCharge --> UniformMotion: constant velocity
  UniformMotion --> Accelerating: force applied
  Accelerating --> Radiating: field kink detaches
  Radiating --> FarField: inverse distance field
  FarField --> [*]
```

上圖把電荷運動狀態與是否輻射的關係寫成狀態轉換，關鍵門檻是加速度不為零。
Radiation switches on only when acceleration is nonzero.

近場與遠場的分界大約在波長量級，近場以感應與靜電項為主，遠場以輻射項為主。
Near and far zones are separated roughly by the wavelength scale.

天線設計本質上是控制電流分佈，使各部分輻射在目標方向同相疊加、在其他方向抵消。
Antenna design controls current distribution so radiation adds constructively in desired directions.

## Deep Dive 4 波導與共振腔 / Waveguides and Resonant Cavities

金屬波導的邊界條件要求切向電場在理想導體表面為零，於是橫向波數被量子化成離散模式。
Conducting walls force tangential electric field to vanish, quantizing transverse wavenumbers into modes.

$$
k^2 = k_c^2 + \beta^2, \qquad f_c = \frac{c k_c}{2\pi}
$$

符號說明：k_c 是截止波數，beta 是沿波導方向的傳播常數，頻率低於截止頻率時波不能傳播。
Below the cutoff frequency the wave cannot propagate and decays evanescently.

橫電模式與橫磁模式的區別在於縱向分量是磁場還是電場，橫電磁模式只存在於雙導體傳輸線。
Modes are classified by which longitudinal field component survives.

矩形波導最常用的是主模，電場在寬邊方向呈半個正弦分佈，設計時工作頻率選在主模頻帶內。
The dominant mode of a rectangular guide is chosen for single-mode operation.

```mermaid
mindmap
  Guide modes
    Transverse electric
      Longitudinal magnetic
      No longitudinal electric
    Transverse magnetic
      Longitudinal electric
      No longitudinal magnetic
    Transverse electromagnetic
      Two conductors
      No cutoff
    Cavity
      Standing waves
      Discrete resonances
```

上圖以心智圖整理模式分類，注意橫電磁模式需要兩個分離導體，空心波導中不存在。
The transverse electromagnetic mode needs two separate conductors.

共振腔是三個方向都被邊界限制的波導，頻率完全離散，品質因數量度儲能與損耗之比。
A cavity confines waves in all directions, giving discrete resonant frequencies.

$$
Q = \omega \frac{\text{stored energy}}{\text{power loss}}
$$

符號說明：Q 是品質因數，Q 越高共振越尖銳，微波濾波器與粒子加速腔都追求高 Q。
A higher quality factor means a sharper resonance and lower relative loss.

介質波導如光纖靠全反射而非金屬邊界導引，模式由折射率分佈決定，單模光纖纖芯只有數微米。
Dielectric guides such as fibres confine light by index contrast rather than metal walls.

理解模式概念對量子力學也有幫助，因為兩者都是邊界條件導致離散本徵值的例子。
Mode quantization by boundary conditions is a classical preview of quantum eigenvalues.

## Deep Dive 5 相對論電磁學 / Relativistic Electromagnetism

四維勢與四維電流把標量與向量部分打包，場張量則把電場與磁場打包成一個反對稱張量。
Four-vectors and the field tensor package electric and magnetic quantities covariantly.

$$
F^{\mu\nu} = \partial^\mu A^\nu - \partial^\nu A^\mu, \qquad \partial_\mu F^{\mu\nu} = \mu_0 J^\nu
$$

符號說明：希臘指標跑遍時間與三個空間方向，這條方程同時包含高斯定律與安培定律。
One tensor equation contains both the Gauss law and the Ampere law.

另一組方程由場張量定義自動滿足，對應磁場散度為零與法拉第定律。
The homogeneous equations encode the absence of magnetic charge and the induction law.

場變換公式顯示平行分量不變，垂直分量互相混合，混合強度由速度與光速之比決定。
Field transformation mixes perpendicular components while parallel components stay unchanged.

$$
\mathbf{E}'_\perp = \gamma (\mathbf{E} + \mathbf{v} \times \mathbf{B})_\perp, \qquad \mathbf{B}'_\perp = \gamma \left( \mathbf{B} - \frac{\mathbf{v} \times \mathbf{E}}{c^2} \right)_\perp
$$

符號說明：gamma 是洛倫茲因子，速度遠小於光速時公式退化為熟悉的低速近似。
At low speed the transformation reduces to familiar approximations.

兩個洛倫茲不變量決定場的本質：電場與磁場點積，以及電場平方減去光速平方乘磁場平方。
Two invariants classify whether a field can be transformed to purely electric or purely magnetic form.

$$
\mathbf{E} \cdot \mathbf{B}, \qquad E^2 - c^2 B^2
$$

符號說明：平面波兩者皆為零，稱為零場；靜電場第二個不變量為正，靜磁場則為負。
Plane waves have both invariants equal to zero.

```mermaid
classDiagram
  class FieldTensor
  class FourPotential
  class FourCurrent
  class LorentzForce
  FourPotential --> FieldTensor : derivative
  FourCurrent --> FieldTensor : source
  FieldTensor --> LorentzForce : acts on charge
```

上圖以類別圖顯示相對論電磁學各對象之間的關係，源、勢、場與力形成完整鏈條。
Source, potential, field, and force form one covariant chain.

```mermaid
timeline
  title Key milestones
  1831 : Induction discovered
  1865 : Field equations unified
  1887 : Waves detected
  1905 : Relativity reinterpretation
  1927 : Field quantization begins
```

上圖時間線提醒我們，方程先於詮釋出現，物理理解往往落後數學結構一步。
The equations arrived before their full physical interpretation.

全球定位系統必須同時修正狹義與廣義相對論效應，否則定位誤差每天累積達公里量級。
Satellite navigation must correct relativistic clock effects to stay accurate.

## 詳解 / Solutions

### 1. 平面波橫波性的證明

第一步寫出平面波試探解，電場振幅為常向量，相位由波向量與角頻率決定。
Start with a plane-wave ansatz with constant amplitude vectors.

第二步代入電場散度為零，得到波向量與電場振幅點積為零，即兩者垂直。
The divergence condition forces the wavevector perpendicular to the electric amplitude.

第三步代入磁場散度為零，同理得到波向量與磁場垂直。
The magnetic divergence condition gives the same result for the magnetic amplitude.

第四步代入法拉第定律，得到磁場方向沿波向量叉乘電場方向，三者構成右手系。
The induction law fixes the magnetic direction by a cross product.

單位檢查：波向量單位是每米，角頻率單位是每秒，兩者之比是速度，正是光速。
Units check: wavenumber over angular frequency gives inverse speed.

極限情況：頻率趨近零時波長趨近無窮，橫波性仍成立但場退化為準靜態分佈。
In the low-frequency limit the field becomes quasi-static.

### 2. 坡印廷定理的推導

第一步寫下電場能量密度與磁場能量密度對時間的導數。
Differentiate the electric and magnetic energy densities with respect to time.

第二步用安培定律與法拉第定律把場的時間導數換成旋度表達。
Replace time derivatives using the curl equations.

第三步利用向量恆等式把兩項合併成坡印廷向量的散度加電流做功項。
Combine terms with a vector identity into a divergence plus a work term.

$$
\frac{\partial u}{\partial t} + \nabla \cdot \mathbf{S} = -\mathbf{J} \cdot \mathbf{E}
$$

符號說明：右邊是場對電荷做功的功率密度，負號表示場能量因此減少。
The right side is power delivered by the field to charges.

單位檢查：每一項單位都是瓦特每立方米，量綱一致。
Every term has units of power per unit volume.

極限情況：穩態直流導線中能量密度不變，坡印廷向量指向導線內部，補充焦耳熱損耗。
In a steady wire the flux points inward to supply Joule heating.

### 3. 太陽光輻射壓估算

第一步取太陽常數約每平方米一千三百六十瓦特，這是坡印廷向量的時間平均。
Take the solar constant as the time-averaged energy flux.

第二步完全吸收時輻射壓等於光強除以光速。
For complete absorption the pressure equals intensity divided by light speed.

$$
P_{rad} = \frac{I}{c} \approx \frac{1360}{3.00 \times 10^8} \approx 4.5 \times 10^{-6} \ \text{Pa}
$$

符號說明：I 是光強，結果約四點五微帕斯卡，雖小但對大面積太陽帆可累積可觀推力。
The pressure is tiny but useful for large-area solar sails.

第三步完全反射時動量改變加倍，壓力也加倍，約九微帕斯卡。
Perfect reflection doubles the momentum change and the pressure.

單位檢查：瓦特每平方米除以米每秒等於牛頓每平方米，即帕斯卡。
Intensity over speed gives force per unit area.

極限情況：光強為零時壓力為零，公式在非相對論表面速度下成立。
The formula assumes a slowly moving surface.

### 4. 空氣到玻璃正入射反射

第一步取空氣折射率約一，玻璃折射率約一點五。
Use refractive indices of about one and about one point five.

第二步代入正入射反射功率公式，分子是零點五，分母是二點五。
Insert the values into the normal-incidence formula.

$$
R = \left( \frac{1 - 1.5}{1 + 1.5} \right)^2 = (0.2)^2 = 0.04
$$

符號說明：結果是百分之四，即每面玻璃約反射百分之四的入射功率。
About four percent of power reflects from each glass surface.

第三步透射比例為百分之九十六，兩者相加等於一，滿足能量守恆。
Transmission is ninety-six percent, completing energy conservation.

單位檢查：折射率無量綱，比例無量綱，合理。
Refractive index is dimensionless, so the ratio is dimensionless.

極限情況：兩邊折射率相等時反射為零，這正是折射率匹配與抗反射鍍膜的原理。
Matched indices give zero reflection, the basis of anti-reflection coatings.

### 5. 銅導體趨膚深度計算

第一步取銅電導率約五點八乘十的七次方西門子每米，磁導率近似真空值。
Take copper conductivity and approximately vacuum permeability.

第二步取頻率一百兆赫茲，角頻率為二派乘頻率。
Use a frequency of one hundred megahertz.

$$
\delta = \sqrt{\frac{2}{\mu_0 \omega \sigma}} \approx 6.6 \times 10^{-6} \ \text{m}
$$

符號說明：結果約六點六微米，電流只在表面薄層流動，導線內部幾乎不用。
The current occupies only a surface layer a few micrometres thick.

第三步頻率降到五十赫茲時趨膚深度約九毫米，家用電線可視為電流均勻分佈。
At mains frequency the skin depth is about nine millimetres.

單位檢查：根號內量綱為平方米，開方後為米，正確。
The quantity under the root has units of area.

極限情況：電導率趨近無窮的理想導體趨膚深度為零，場完全被排除在外。
A perfect conductor excludes the field completely.

### 6. 振盪偶極輻射功率與瑞利散射

第一步寫出偶極輻射功率公式，確認功率正比於頻率四次方與偶極振幅平方。
Recall that dipole power scales with the fourth power of frequency.

第二步比較藍光與紅光，波長約四百五十納米對六百五十納米，頻率比約一點四四。
Compare blue and red light frequencies through their wavelengths.

第三步頻率比四次方約四點三，即藍光散射約為紅光的四倍以上。
Raising the ratio to the fourth power gives more than a factor of four.

這解釋了晴空呈藍色、夕陽呈紅色，因為藍光在長路徑中被散射殆盡。
This explains blue skies and red sunsets in one mechanism.

單位檢查：偶極矩單位庫侖米，公式整體給出瓦特。
The dipole formula reduces to watts.

極限情況：散射體尺寸接近波長時瑞利近似失效，需用米氏散射理論。
The approximation fails when scatterer size approaches the wavelength.

### 7. 拉莫爾功率與原子穩定性估算

第一步假設電子繞原子核作圓周運動，半徑約五乘十的負十一次方米。
Model a classical electron orbiting at atomic radius.

第二步由庫侖力提供向心力，求出速度約光速的百分之一量級，加速度極大。
Coulomb attraction supplies centripetal acceleration of enormous magnitude.

第三步代入拉莫爾公式，輻射功率使總能量在約十的負十一次方秒內耗盡。
The radiated power would drain the orbital energy almost instantly.

結論是古典原子不穩定，必須用量子力學的定態概念取代古典軌道圖像。
Classical atoms collapse, so quantum stationary states are necessary.

單位檢查：電荷平方乘加速度平方除以介電常數與光速三次方，量綱為瓦特。
The Larmor combination has units of power.

極限情況：加速度為零時不輻射，與勻速運動電荷不輻射一致。
Zero acceleration gives zero radiation, as expected.

### 8. 半波偶極天線增益理解

第一步設天線長度等於半波長，電流沿天線呈正弦分佈，兩端為零、中央最大。
A half-wave dipole carries sinusoidal current with nodes at the ends.

第二步把天線分成許多短電流元，遠場是各元輻射帶相位差的疊加積分。
The far field is a phased sum over current elements.

第三步積分結果方向圖在垂直天線方向最強，沿天線軸方向為零。
The pattern peaks broadside and vanishes along the axis.

第四步對全空間積分功率並與各向同性輻射比較，增益約二點一五分貝。
Integrating over all directions gives a gain of about two point one five decibels.

單位檢查：增益是功率比，無量綱，用分貝表示時取十倍對數。
Gain is a dimensionless power ratio expressed in decibels.

極限情況：天線遠短於波長時退化為短偶極方向圖，增益約一點五分貝。
A very short dipole has a simpler pattern and lower gain.

### 9. 運動電荷的場與磁力起源

第一步在電荷靜止系中只有庫侖電場，方向沿徑向，大小按距離平方衰減。
In the rest frame the field is purely Coulombic and radial.

第二步變換到實驗室系，垂直電場分量被洛倫茲因子放大，場線向橫向壓縮。
Boosting compresses field lines transversely and strengthens the transverse field.

第三步同時出現環繞運動方向的磁場，滿足磁場等於速度叉乘電場除以光速平方。
A circulating magnetic field appears around the direction of motion.

$$
\mathbf{B} = \frac{\mathbf{v} \times \mathbf{E}}{c^2}
$$

符號說明：此式對勻速運動電荷成立，顯示磁場完全由電場與速度決定。
For uniform motion the magnetic field is fixed by velocity and electric field.

單位檢查：速度乘電場除以速度平方，量綱為特斯拉，正確。
The units reduce to tesla.

極限情況：速度趨近零時磁場消失，回到靜電學；速度接近光速時場集中成薄餅狀。
At low speed magnetism vanishes and electrostatics is recovered.

### 10. 波導截止頻率計算

第一步取矩形波導寬邊二點二八厘米，這是常見微波波段尺寸。
Take a standard rectangular guide width of about two point two eight centimetres.

第二步主模截止波長等於寬邊兩倍，即約四點五六厘米。
The dominant-mode cutoff wavelength is twice the broad dimension.

第三步截止頻率等於光速除以截止波長，約六點六吉赫茲。
Dividing light speed by cutoff wavelength gives about six point six gigahertz.

$$
f_c = \frac{c}{2a} \approx \frac{3.00 \times 10^8}{0.0456} \approx 6.6 \times 10^9 \ \text{Hz}
$$

符號說明：a 是寬邊長度，工作頻率必須高於截止頻率且低於下一模式截止頻率。
Operating frequency must lie above cutoff and below the next mode.

單位檢查：速度除以長度等於每秒，即赫茲。
Speed over length gives frequency.

極限情況：頻率剛高於截止時群速度很小，色散嚴重，實際設計避開此區間。
Near cutoff the group velocity is small and dispersion is severe.

```mermaid
pie title Plane wave energy split
  "Electric part" : 50
  "Magnetic part" : 50
```

上圖以圓餅圖強調平面波能量在電場與磁場之間平均分配，這是檢查計算的快速方法。
Equal energy sharing is a quick sanity check for plane-wave calculations.

## 一頁總結 / One-Page Summary

電磁學第二部分的核心是時間變化：變化的磁場生電場，變化的電場生磁場，兩者結合成以光速傳播的波。
The heart of the subject is time dependence and mutual field generation.

波攜帶能量與動量，坡印廷向量與輻射壓把場的能量帳目寫成局域守恆律。
Waves carry energy and momentum described by flux and pressure.

介質與邊界決定反射、透射、偏振與趨膚效應，邊界條件是所有這些現象的共同源頭。
Media and boundaries govern reflection, transmission, polarization, and skin effect.

推遲勢體現因果性，加速電荷是輻射的唯一源頭，天線與同步輻射是其工程與科學應用。
Retardation encodes causality and accelerating charges are the source of radiation.

相對論把電場與磁場統一為場張量，顯示磁力是電場的相對論面向，方程在所有慣性系中形式相同。
Relativity unifies the fields into one tensor valid in every inertial frame.

考試策略是先辨認 regime：靜態、準靜態、輻射區還是波導模式，再選對應公式並做單位與極限檢查。
Exam strategy: identify the regime first, then choose formulas and check units and limits.

## 延伸閱讀 / Further Reading

- Griffiths, Introduction to Electrodynamics, 第四版，第八至十二章涵蓋守恆律、電磁波、勢與輻射、相對論。
Griffiths covers conservation laws, waves, potentials, radiation, and relativity in the later chapters.

- Jackson, Classical Electrodynamics, 第三版，適合進階讀者，波導與輻射章節尤為詳盡。
Jackson is the advanced reference for waveguides and radiation theory.

- Hecht, Optics, 第五版，偏振、干涉與菲涅耳公式的實驗面向寫得清楚易讀。
Hecht gives a clear experimental treatment of polarization and Fresnel formulas.

- Purcell and Morin, Electricity and Magnetism, 第三版，以相對論觀點講磁力起源，概念性極強。
Purcell and Morin explain magnetism from relativity with exceptional clarity.

- MIT OpenCourseWare 8.07 電磁學課程講義與習題，適合配合本檔案做計算練習。
Open courseware lectures and problems pair well with these notes for practice.
