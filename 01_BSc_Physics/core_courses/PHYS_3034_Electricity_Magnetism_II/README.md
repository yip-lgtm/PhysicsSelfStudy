# PHYS 3034 Electricity and Magnetism II 電磁學 II

## 課程定位 / Course Overview

本課程是電磁學的第二部分，重點不再只是靜電場與靜磁場，而是隨時間變化的場如何互相生成、如何以光速傳播、如何攜帶能量與動量，以及加速電荷如何輻射電磁波。
This course is the second part of electromagnetism. Its focus is no longer only electrostatic and magnetostatic fields, but how time-varying fields generate one another, how they propagate at the speed of light, how they carry energy and momentum, and how accelerating charges radiate electromagnetic waves.

學習這門課時，最重要的轉變是把電場與磁場看成一個統一物理實體的兩個面向，而不是兩種互不相干的力。
When studying this course, the most important shift is to regard the electric and magnetic fields as two aspects of one unified physical entity, rather than as two unrelated forces.

靜電學中的庫侖定律看似是超距作用，但完整的理論告訴我們，任何場的改變都只能以有限速度傳播，這個速度正是真空光速。
Coulomb's law in electrostatics looks like action at a distance, but the complete theory tells us that any change in the field can propagate only at a finite speed, and that speed is precisely the speed of light in vacuum.

本檔案以中英對照方式整理核心概念、推導與計算，適合配合 Griffiths 的教材逐章自學與複習考試。
These notes organise the core concepts, derivations, and calculations in a Chinese-English parallel format, and are suitable for chapter-by-chapter self-study and examination revision alongside Griffiths' textbook.

全課的主線可以概括為四步：先寫下場方程，再求波動解，然後計算能量流，最後把源頭的運動與輻射連接起來。
The main thread of the whole course can be summarised in four steps: first write down the field equations, then find the wave solutions, then calculate the energy flow, and finally connect the motion of the source with radiation.

相對論部分不是附加章節，而是檢驗整套理論一致性的關鍵，因為電磁學先於狹義相對論預言了光速不變的結構。
The relativity part is not an add-on chapter, but the key to testing the consistency of the whole theory, because electromagnetism predicted the structure of the invariance of the speed of light before special relativity.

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
A charge does not act directly across empty space on a distant charge; instead, it first establishes a field around itself, and the field then carries the influence outward at a finite speed.

因此能量與動量可以暫時儲存在真空中的場裏，即使那裏沒有任何物質。
Therefore energy and momentum can be temporarily stored in the field in vacuum, even where there is no matter at all.

這個觀點由 Faraday (1831) 的力線圖像萌芽，後來被完整的場方程嚴格化。
This viewpoint germinated from Faraday's (1831) picture of lines of force, and was later made rigorous by the complete field equations.

考試中遇到能量去向問題時，先問能量儲存在哪裏的場、又沿哪個方向流動。
When you meet a question in an examination about where energy goes, first ask in which region's field the energy is stored, and in which direction it flows.

### 2. 變化的電場生磁場，變化的磁場生電場 / Changing Fields Generate Each Other

法拉第定律說變化的磁通量產生環繞電場，安培定律的修正項說變化的電通量產生環繞磁場。
Faraday's law says that a changing magnetic flux produces a circulating electric field, and the correction term in Ampere's law says that a changing electric flux produces a circulating magnetic field.

兩者互相維持，便不需要介質也能形成自持傳播的電磁波。
The two sustain each other, so a self-sustaining propagating electromagnetic wave can form without any medium.

Maxwell (1865) 加入位移電流項，補齊了電荷守恆並預言了電磁波。
Maxwell (1865) added the displacement-current term, completed charge conservation, and predicted electromagnetic waves.

Hertz (1887) 在實驗中產生並偵測到電磁波，證實了這個預言。
Hertz (1887) produced and detected electromagnetic waves experimentally, confirming this prediction.

### 3. 波攜帶能量與動量 / Waves Carry Energy and Momentum

坡印廷向量給出單位面積、單位時間流過的能量，方向沿傳播方向。
The Poynting vector gives the energy flowing per unit area per unit time, in the direction of propagation.

因為波有動量，照射到表面時會產生輻射壓，完全吸收與完全反射的壓力相差一倍。
Because a wave has momentum, when it shines on a surface it produces radiation pressure, and the pressures for complete absorption and complete reflection differ by a factor of two.

Poynting (1884) 提出了能量流的向量表達，使能量守恆可以寫成局域形式。
Poynting (1884) proposed the vector expression for energy flow, so that energy conservation can be written in local form.

太陽帆、光鑷與雷射冷卻都直接利用了輻射的動量傳遞。
Solar sails, optical tweezers, and laser cooling all directly exploit the momentum transfer of radiation.

### 4. 輻射來自加速電荷 / Radiation Comes from Accelerating Charges

靜止電荷只有靜電場，勻速運動電荷的場隨它一起移動，兩者都不向無窮遠送出能量。
A stationary charge has only an electrostatic field, and the field of a uniformly moving charge moves along with it; neither sends energy out to infinity.

只有加速時，場線出現折 kink 並脫離電荷，以一除以距離的輻射場形式傳播出去。
Only when it accelerates do the field lines develop a kink and detach from the charge, propagating away in the form of a radiation field that falls as one over distance.

Larmor (1897) 給出了非相對論加速電荷的輻射功率公式。
Larmor (1897) gave the formula for the radiated power of a nonrelativistic accelerating charge.

天線、同步輻射光源與韌致輻射本質上都是同一機制的不同速度與幾何版本。
Antennas, synchrotron radiation sources, and bremsstrahlung are in essence versions of the same mechanism at different speeds and in different geometries.

### 5. 電與磁是相對論統一體 / Electricity and Magnetism Are Relativistically Unified

在一個慣性系中純電場的現象，在另一個慣性系中會同時出現磁場分量。
A phenomenon that is a purely electric field in one inertial frame will, in another inertial frame, simultaneously exhibit a magnetic-field component.

因此磁力可以理解為電場在運動參考系中的相對論修正，而非獨立的基本力。
Therefore magnetic force can be understood as the relativistic correction to the electric field in a moving reference frame, rather than as an independent fundamental force.

Einstein (1905) 以光速不變與相對性原理重建了力學，使電磁學方程在所有慣性系中形式相同。
Einstein (1905) rebuilt mechanics using the invariance of the speed of light and the principle of relativity, so that the equations of electromagnetism have the same form in all inertial frames.

Lorentz (1895) 的變換早已隱含在方程的對稱性之中，只是物理詮釋後來才被看清。
Lorentz's (1895) transformation was already implicit in the symmetry of the equations; only its physical interpretation was seen clearly later.

## 三個根本分歧 / Three Fundamental Disagreements

### 分歧一：超距作用還是場論 / Action at a Distance versus Field Theory

超距作用派的最強論點是庫侖定律與牛頓引力形式簡單、計算方便，在靜態問題中完全夠用。
The strongest argument of the action-at-a-distance school is that Coulomb's law and Newtonian gravity are simple in form and convenient to calculate with, and are completely adequate for static problems.

場論派的最強論點是有限傳播速度、局域能量守恆，以及電磁波可以脫離源獨立存在。
The strongest argument of the field-theory school is the finite speed of propagation, local energy conservation, and the fact that electromagnetic waves can exist independently, detached from their source.

裁決是場論勝出，因為輻射在源停止後仍可被遠處接收，能量在途中必須有載體。
The verdict is that field theory wins, because radiation can still be received far away after the source has stopped, so the energy in transit must have a carrier.

現代物理把場視為基本實體，粒子則是場的激發，這是場論圖像的延伸。
Modern physics regards fields as fundamental entities and particles as excitations of fields; this is an extension of the field-theory picture.

### 分歧二：以太還是無以太 / Ether versus No Ether

以太派的最強論點是波通常需要介質，電磁波也應有承載介質並定義絕對靜止系。
The strongest argument of the ether school is that waves normally require a medium, so electromagnetic waves should also have a carrying medium that defines an absolute rest frame.

反對派的最強論點是干涉實驗測不到地球相對以太的運動，且方程本身不挑選特殊參考系。
The strongest argument of the opponents is that interferometry experiments cannot detect the Earth's motion relative to the ether, and the equations themselves do not select a special reference frame.

裁決是無以太的相對論詮釋勝出，光速不變是時空結構的性質而非介質的性質。
The verdict is that the ether-free relativistic interpretation wins: the invariance of the speed of light is a property of the structure of spacetime, not a property of a medium.

需要注意的是，真空仍有電磁性質如介電常數與磁導率，但這不等於力學以太。
It should be noted that vacuum still has electromagnetic properties such as permittivity and permeability, but this does not amount to a mechanical ether.

### 分歧三：古典場還是量子場 / Classical Field versus Quantum Field

古典派的最強論點是麥克斯韋方程在天線、光學與電路尺度上精度極高且計算直接。
The strongest argument of the classical school is that Maxwell's equations are extremely accurate and direct to calculate with at the scales of antennas, optics, and circuits.

量子派的最強論點是光電效應、黑體輻射與自發輻射需要光子與量子化場才能解釋。
The strongest argument of the quantum school is that the photoelectric effect, blackbody radiation, and spontaneous emission require photons and a quantised field to explain.

Dirac (1927) 把電磁場量子化，開啟了量子電動力學的道路。
Dirac (1927) quantised the electromagnetic field, opening the road to quantum electrodynamics.

裁決是兩者適用範圍不同：光子數巨大時古典場是極佳近似，單光子尺度必須用量子場。
The verdict is that the two have different ranges of applicability: when the photon number is enormous the classical field is an excellent approximation, while at the single-photon scale one must use the quantum field.

本課程使用古典理論，但應知道它的邊界在哪裏，避免把近似當成最終真理。
This course uses the classical theory, but one should know where its boundary lies, to avoid mistaking an approximation for the final truth.

## 十條深度理解問題 / Ten Deep Understanding Questions

1. 為何真空平面波中電場、磁場與傳播方向三者互相垂直？請從散度方程與旋度方程分別論證。
Why are the electric field, the magnetic field, and the direction of propagation mutually perpendicular in a vacuum plane wave? Argue separately from the divergence equations and the curl equations.

2. 如何由能量守恆推導坡印廷定理，並解釋導線中能量主要由場在導線外傳輸這句話？
How is the Poynting theorem derived from energy conservation, and how do you explain the statement that in a wire the energy is mainly transported by the field outside the wire?

3. 為何推遲時間必須是源時間加上距離除以光速，而不是同時取值？若改用超前勢會違反甚麼？
Why must the retarded time be the source time plus the distance divided by the speed of light, rather than being evaluated at the same time? What would be violated if advanced potentials were used instead?

4. 加速電荷的輻射場為何按一除以距離衰減，而靜電場按一除以距離平方衰減？
Why does the radiation field of an accelerating charge decay as one over distance, whereas the electrostatic field decays as one over distance squared?

5. 導體中電磁波的趨膚深度如何隨頻率與電導率變化，對高頻電路設計有何後果？
How does the skin depth of an electromagnetic wave in a conductor vary with frequency and conductivity, and what consequences does this have for high-frequency circuit design?

6. 正入射反射係數公式如何由邊界條件得到，為何折射率匹配可以減少反射？
How is the formula for the normal-incidence reflection coefficient obtained from the boundary conditions, and why can refractive-index matching reduce reflection?

7. 布魯斯特角處為何 p 偏振反射消失？請用振盪偶極輻射方向圖給出直觀解釋。
Why does p-polarised reflection vanish at the Brewster angle? Give an intuitive explanation using the radiation pattern of an oscillating dipole.

8. 半波偶極天線的方向圖與增益如何由電流分佈積分得到，與短偶極有何不同？
How are the pattern and gain of a half-wave dipole antenna obtained by integrating its current distribution, and how do they differ from those of a short dipole?

9. 為何說磁場是電場的相對論效應？請以兩條載流導線或運動電荷為例說明。
Why is it said that the magnetic field is a relativistic effect of the electric field? Explain using two current-carrying wires or a moving charge as an example.

10. 場張量的兩個不變量分別是甚麼，它們如何判斷一個場能否變換成純電場或純磁場？
What are the two invariants of the field tensor, and how do they determine whether a field can be transformed into a purely electric field or a purely magnetic field?

## Deep Dive 1 真空平面波與能量流 / Plane Waves and Energy Flow

真空中的麥克斯韋方程組是本章的出發點，四條方程分別描述電場散度、磁場散度、法拉第定律與安培定律的修正形式。
Maxwell's equations in vacuum are the starting point of this chapter; the four equations describe respectively the divergence of the electric field, the divergence of the magnetic field, Faraday's law, and the corrected form of Ampere's law.

$$
\nabla \cdot \mathbf{E} = \frac{\rho}{\epsilon_0}, \qquad \nabla \cdot \mathbf{B} = 0
$$

符號說明：rho 是電荷密度，epsilon0 是真空介電常數，散度量度場從一點淨流出的程度。
Symbol guide: rho is the charge density, epsilon0 is the vacuum permittivity, and divergence measures the extent to which a field flows net outward from a point.

$$
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}, \qquad \nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
$$

符號說明：J 是電流密度，mu0 是真空磁導率，右邊第二項即位移電流的貢獻。
Symbol guide: J is the current density, mu0 is the vacuum permeability, and the second term on the right-hand side is the contribution of the displacement current.

在無源真空中對法拉第定律取旋度，並代入安培定律，便得到電場的波動方程。
In source-free vacuum, taking the curl of Faraday's law and substituting Ampere's law gives the wave equation for the electric field.

$$
\nabla^2 \mathbf{E} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}, \qquad c = \frac{1}{\sqrt{\mu_0 \epsilon_0}}
$$

符號說明：c 是波速，數值約為每秒三億米，與測得的光速一致，這不是巧合而是理論預言。
Symbol guide: c is the wave speed, with a value of about three hundred million metres per second, consistent with the measured speed of light; this is not a coincidence but a theoretical prediction.

平面波解取複數形式時，散度方程要求波向量與電場垂直，旋度方程要求磁場沿波向量叉乘電場方向。
When the plane-wave solution is taken in complex form, the divergence equations require the wavevector to be perpendicular to the electric field, and the curl equations require the magnetic field to lie along the direction of the wavevector cross the electric field.

$$
\mathbf{B} = \frac{1}{c} \hat{\mathbf{k}} \times \mathbf{E}, \qquad E = cB
$$

符號說明：k 帽是傳播方向單位向量，電場振幅是磁場振幅的 c 倍，單位檢查時伏特每米除以特斯拉正好是速度。
Symbol guide: k-hat is the unit vector in the direction of propagation, the electric-field amplitude is c times the magnetic-field amplitude, and in a units check volts per metre divided by tesla is exactly a speed.

能量密度在電場與磁場之間平均分配，坡印廷向量則指出能量流動的方向與大小。
The energy density is shared equally between the electric and magnetic fields, while the Poynting vector indicates the direction and magnitude of the energy flow.

$$
u = \frac{1}{2}\epsilon_0 E^2 + \frac{1}{2\mu_0} B^2, \qquad \mathbf{S} = \frac{1}{\mu_0} \mathbf{E} \times \mathbf{B}
$$

符號說明：u 是單位體積能量，S 是單位面積功率，兩者之比給出能量傳輸速度。
Symbol guide: u is the energy per unit volume, S is the power per unit area, and the ratio of the two gives the energy-transport speed.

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
The figure above shows the logical closed loop of self-sustaining propagation: a change in either field generates the other field, so the wave needs no medium.

偏振描述電場向量末端隨時間描出的軌跡，線偏振、圓偏振與橢圓偏振是三種基本情形。
Polarization describes the trajectory traced over time by the tip of the electric-field vector; linear polarization, circular polarization, and elliptical polarization are the three basic cases.

圓偏振波攜帶角動量，這一點在光與原子相互作用的選擇定則中非常重要。
A circularly polarized wave carries angular momentum, a point that is very important in the selection rules for the interaction of light with atoms.

## Deep Dive 2 介質中的波與邊界條件 / Waves in Media and Boundary Conditions

進入線性介質後，電位移與磁場強度把束縛電荷與束縛電流的效應打包進介電常數與磁導率。
On entering a linear medium, the electric displacement and the magnetic field strength package the effects of bound charge and bound current into the permittivity and the permeability.

$$
\mathbf{D} = \epsilon \mathbf{E}, \qquad \mathbf{H} = \frac{1}{\mu} \mathbf{B}, \qquad n = \sqrt{\frac{\epsilon \mu}{\epsilon_0 \mu_0}}
$$

符號說明：n 是折射率，多數光學材料磁性很弱，折射率近似等於相對介電常數的平方根。
Symbol guide: n is the refractive index; most optical materials are very weakly magnetic, so the refractive index is approximately equal to the square root of the relative permittivity.

介面邊界條件來自把場方程在薄盒與薄迴路上積分，結論是切向電場連續、法向電位移的跳變由自由面電荷決定。
The interface boundary conditions come from integrating the field equations over a thin box and a thin loop; the conclusion is that the tangential electric field is continuous, and the jump in the normal electric displacement is determined by the free surface charge.

Fresnel (1823) 推導了反射與透射振幅隨入射角與偏振的變化公式。
Fresnel (1823) derived the formulas for how the reflection and transmission amplitudes vary with angle of incidence and polarization.

正入射時公式最簡單，反射功率比例只取決於兩邊折射率之差與和。
At normal incidence the formulas are simplest, and the reflected power fraction depends only on the difference and the sum of the refractive indices on the two sides.

$$
R = \left( \frac{n_1 - n_2}{n_1 + n_2} \right)^2, \qquad T = \frac{4 n_1 n_2}{(n_1 + n_2)^2}
$$

符號說明：R 是反射功率比例，T 是透射功率比例，兩者之和等於一，這是能量守恆的檢查。
Symbol guide: R is the reflected power fraction, T is the transmitted power fraction, and the sum of the two equals one, which is a check of energy conservation.

Brewster (1815) 發現特定入射角下反射光完全線偏振，這個角度滿足正切等於折射率之比。
Brewster (1815) discovered that at a specific angle of incidence the reflected light is completely linearly polarized, and that this angle satisfies the condition that its tangent equals the ratio of the refractive indices.

$$
\tan \theta_B = \frac{n_2}{n_1}
$$

符號說明：theta_B 是布魯斯特角，此時反射光與折射光互相垂直。
Symbol guide: theta_B is the Brewster angle, at which the reflected light and the refracted light are mutually perpendicular.

導體是極端介質，自由電荷迅速響應，使波在趨膚深度內衰減並把能量轉成焦耳熱。
A conductor is an extreme medium: free charges respond rapidly, so the wave decays within the skin depth and converts its energy into Joule heat.

$$
\delta = \sqrt{\frac{2}{\mu \omega \sigma}}
$$

符號說明：sigma 是電導率，omega 是角頻率，頻率越高趨膚深度越小，高頻電流只走導線表面。
Symbol guide: sigma is the conductivity, omega is the angular frequency; the higher the frequency, the smaller the skin depth, and high-frequency current flows only at the surface of the conductor.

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
The figure above shows, in sequence form, the order of incidence, reflection, transmission, and absorption.

全反射發生在光由光密介質射向光疏介質且入射角超過臨界角時，倏逝波沿介面傳播但不傳輸平均功率。
Total internal reflection occurs when light travels from an optically denser medium towards an optically rarer medium and the angle of incidence exceeds the critical angle; an evanescent wave propagates along the interface but transports no average power.

光纖通訊正是利用全反射把光限制在纖芯中長距離傳輸，損耗可低至每公里零點二分貝量級。
Optical-fibre communication precisely uses total internal reflection to confine light in the fibre core for long-distance transmission, with losses that can be as low as of the order of zero point two decibels per kilometre.

## Deep Dive 3 推遲勢與輻射 / Retarded Potentials and Radiation

勢的語言把四條場方程化簡為兩個波動方程，前提是選好規範，洛倫茲規範最適合相對論討論。
The language of potentials simplifies the four field equations into two wave equations, provided a gauge is chosen well; the Lorenz gauge is the most suitable for relativistic discussion.

$$
\nabla^2 V - \frac{1}{c^2} \frac{\partial^2 V}{\partial t^2} = -\frac{\rho}{\epsilon_0}, \qquad \nabla^2 \mathbf{A} - \frac{1}{c^2} \frac{\partial^2 \mathbf{A}}{\partial t^2} = -\mu_0 \mathbf{J}
$$

符號說明：V 是標量勢，A 是向量勢，方程右邊是源，左邊是波動算符作用在勢上。
Symbol guide: V is the scalar potential, A is the vector potential, the right-hand side of the equation is the source, and the left-hand side is the wave operator acting on the potential.

波動方程的物理解是推遲勢，即場點現在的勢取決於源在較早時刻的狀態。
The physical solution of the wave equation is the retarded potential, that is, the potential at a field point now depends on the state of the source at an earlier time.

$$
V(\mathbf{r}, t) = \frac{1}{4\pi \epsilon_0} \int \frac{\rho(\mathbf{r}', t_r)}{|\mathbf{r} - \mathbf{r}'|} d^3 r', \qquad t_r = t - \frac{|\mathbf{r} - \mathbf{r}'|}{c}
$$

符號說明：帶撇量是源點位置，推遲時間扣除了光從源點走到場點所需的時間。
Symbol guide: primed quantities are the source-point position, and the retarded time subtracts the time needed for light to travel from the source point to the field point.

對振盪電偶極子，遠場輻射的電場沿極角方向，強度正比於偶極矩二階導數與角度正弦。
For an oscillating electric dipole, the electric field of the far-field radiation lies along the polar-angle direction, with a strength proportional to the second derivative of the dipole moment and to the sine of the angle.

$$
P = \frac{p_0^2 \omega^4}{12 \pi \epsilon_0 c^3}
$$

符號說明：p0 是偶極矩振幅，功率正比於頻率四次方，這解釋了天空為何是藍色。
Symbol guide: p0 is the dipole-moment amplitude, and the power is proportional to the fourth power of the frequency, which explains why the sky is blue.

單個加速電荷的拉莫爾公式是偶極輻射的粒子版本，功率正比於加速度平方。
The Larmor formula for a single accelerating charge is the particle version of dipole radiation, with power proportional to the square of the acceleration.

$$
P = \frac{q^2 a^2}{6 \pi \epsilon_0 c^3}
$$

符號說明：q 是電荷，a 是加速度，單位檢查給出瓦特，靜止或勻速時功率為零，符合預期極限。
Symbol guide: q is the charge, a is the acceleration, a units check gives watts, and when the charge is at rest or moving uniformly the power is zero, in accord with the expected limit.

相對論版本顯示垂直加速度比平行加速度輻射強得多，同步輻射因此極為明亮且方向集中。
The relativistic version shows that perpendicular acceleration radiates much more strongly than parallel acceleration, so synchrotron radiation is therefore extremely bright and concentrated in direction.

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
The figure above writes the relation between the charge's state of motion and whether it radiates as state transitions; the key threshold is that the acceleration is nonzero.

近場與遠場的分界大約在波長量級，近場以感應與靜電項為主，遠場以輻射項為主。
The boundary between the near field and the far field is roughly of the order of the wavelength; the near field is dominated by induction and electrostatic terms, and the far field by the radiation term.

天線設計本質上是控制電流分佈，使各部分輻射在目標方向同相疊加、在其他方向抵消。
Antenna design is in essence controlling the current distribution so that the radiation from each part adds in phase in the target direction and cancels in other directions.

## Deep Dive 4 波導與共振腔 / Waveguides and Resonant Cavities

金屬波導的邊界條件要求切向電場在理想導體表面為零，於是橫向波數被量子化成離散模式。
The boundary conditions of a metal waveguide require the tangential electric field to vanish at the surface of an ideal conductor, so the transverse wavenumber is quantised into discrete modes.

$$
k^2 = k_c^2 + \beta^2, \qquad f_c = \frac{c k_c}{2\pi}
$$

符號說明：k_c 是截止波數，beta 是沿波導方向的傳播常數，頻率低於截止頻率時波不能傳播。
Symbol guide: k_c is the cutoff wavenumber, beta is the propagation constant along the waveguide direction, and when the frequency is below the cutoff frequency the wave cannot propagate.

橫電模式與橫磁模式的區別在於縱向分量是磁場還是電場，橫電磁模式只存在於雙導體傳輸線。
The distinction between transverse-electric modes and transverse-magnetic modes lies in whether the longitudinal component is the magnetic field or the electric field, and the transverse-electromagnetic mode exists only in a two-conductor transmission line.

矩形波導最常用的是主模，電場在寬邊方向呈半個正弦分佈，設計時工作頻率選在主模頻帶內。
The mode most commonly used in a rectangular waveguide is the dominant mode, in which the electric field has a half-sine distribution across the broad dimension, and in design the operating frequency is chosen within the dominant-mode band.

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
The figure above organises the mode classification as a mind map; note that the transverse-electromagnetic mode requires two separate conductors and does not exist in a hollow waveguide.

共振腔是三個方向都被邊界限制的波導，頻率完全離散，品質因數量度儲能與損耗之比。
A resonant cavity is a waveguide bounded in all three directions, its frequencies are completely discrete, and the quality factor measures the ratio of stored energy to loss.

$$
Q = \omega \frac{\text{stored energy}}{\text{power loss}}
$$

符號說明：Q 是品質因數，Q 越高共振越尖銳，微波濾波器與粒子加速腔都追求高 Q。
Symbol guide: Q is the quality factor; the higher Q is, the sharper the resonance, and both microwave filters and particle-accelerator cavities pursue high Q.

介質波導如光纖靠全反射而非金屬邊界導引，模式由折射率分佈決定，單模光纖纖芯只有數微米。
A dielectric waveguide such as an optical fibre is guided by total internal reflection rather than by metal boundaries, its modes are determined by the refractive-index distribution, and the core of a single-mode fibre is only a few micrometres across.

理解模式概念對量子力學也有幫助，因為兩者都是邊界條件導致離散本徵值的例子。
Understanding the concept of modes also helps with quantum mechanics, because both are examples of boundary conditions leading to discrete eigenvalues.

## Deep Dive 5 相對論電磁學 / Relativistic Electromagnetism

四維勢與四維電流把標量與向量部分打包，場張量則把電場與磁場打包成一個反對稱張量。
The four-potential and the four-current package the scalar and vector parts, while the field tensor packages the electric and magnetic fields into one antisymmetric tensor.

$$
F^{\mu\nu} = \partial^\mu A^\nu - \partial^\nu A^\mu, \qquad \partial_\mu F^{\mu\nu} = \mu_0 J^\nu
$$

符號說明：希臘指標跑遍時間與三個空間方向，這條方程同時包含高斯定律與安培定律。
Symbol guide: the Greek indices run over time and the three spatial directions, and this one equation contains both Gauss's law and Ampere's law.

另一組方程由場張量定義自動滿足，對應磁場散度為零與法拉第定律。
The other set of equations is automatically satisfied by the definition of the field tensor, and corresponds to the divergence of the magnetic field being zero and to Faraday's law.

場變換公式顯示平行分量不變，垂直分量互相混合，混合強度由速度與光速之比決定。
The field-transformation formulas show that the parallel components are unchanged, the perpendicular components mix with each other, and the strength of the mixing is determined by the ratio of the speed to the speed of light.

$$
\mathbf{E}'_\perp = \gamma (\mathbf{E} + \mathbf{v} \times \mathbf{B})_\perp, \qquad \mathbf{B}'_\perp = \gamma \left( \mathbf{B} - \frac{\mathbf{v} \times \mathbf{E}}{c^2} \right)_\perp
$$

符號說明：gamma 是洛倫茲因子，速度遠小於光速時公式退化為熟悉的低速近似。
Symbol guide: gamma is the Lorentz factor, and when the speed is much smaller than the speed of light the formulas degenerate into the familiar low-speed approximations.

兩個洛倫茲不變量決定場的本質：電場與磁場點積，以及電場平方減去光速平方乘磁場平方。
The two Lorentz invariants determine the nature of a field: the dot product of the electric and magnetic fields, and the square of the electric field minus the square of the speed of light times the square of the magnetic field.

$$
\mathbf{E} \cdot \mathbf{B}, \qquad E^2 - c^2 B^2
$$

符號說明：平面波兩者皆為零，稱為零場；靜電場第二個不變量為正，靜磁場則為負。
Symbol guide: for a plane wave both are zero, and it is called a null field; for an electrostatic field the second invariant is positive, and for a magnetostatic field it is negative.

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
The figure above shows, as a class diagram, the relations among the objects of relativistic electromagnetism; source, potential, field, and force form a complete chain.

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
The timeline in the figure above reminds us that the equations appeared before their interpretation, and that physical understanding often lags one step behind mathematical structure.

全球定位系統必須同時修正狹義與廣義相對論效應，否則定位誤差每天累積達公里量級。
The Global Positioning System must correct for both special- and general-relativistic effects at the same time, otherwise the positioning error accumulates each day to the order of kilometres.

## 詳解 / Solutions

### 1. 平面波橫波性的證明

第一步寫出平面波試探解，電場振幅為常向量，相位由波向量與角頻率決定。
Step one: write out the plane-wave trial solution; the electric-field amplitude is a constant vector, and the phase is determined by the wavevector and the angular frequency.

第二步代入電場散度為零，得到波向量與電場振幅點積為零，即兩者垂直。
Step two: substitute into the condition that the divergence of the electric field is zero, obtaining that the dot product of the wavevector and the electric-field amplitude is zero, that is, the two are perpendicular.

第三步代入磁場散度為零，同理得到波向量與磁場垂直。
Step three: substitute into the condition that the divergence of the magnetic field is zero, likewise obtaining that the wavevector is perpendicular to the magnetic field.

第四步代入法拉第定律，得到磁場方向沿波向量叉乘電場方向，三者構成右手系。
Step four: substitute into Faraday's law, obtaining that the magnetic-field direction lies along the wavevector cross the electric field, the three forming a right-handed system.

單位檢查：波向量單位是每米，角頻率單位是每秒，兩者之比是速度，正是光速。
Units check: the unit of the wavevector is per metre, the unit of angular frequency is per second, and the ratio of the two is a speed, precisely the speed of light.

極限情況：頻率趨近零時波長趨近無窮，橫波性仍成立但場退化為準靜態分佈。
Limiting case: as the frequency tends to zero the wavelength tends to infinity; transversality still holds, but the field degenerates into a quasi-static distribution.

### 2. 坡印廷定理的推導

第一步寫下電場能量密度與磁場能量密度對時間的導數。
Step one: write down the time derivatives of the electric-field energy density and the magnetic-field energy density.

第二步用安培定律與法拉第定律把場的時間導數換成旋度表達。
Step two: use Ampere's law and Faraday's law to replace the time derivatives of the fields with curl expressions.

第三步利用向量恆等式把兩項合併成坡印廷向量的散度加電流做功項。
Step three: use a vector identity to combine the two terms into the divergence of the Poynting vector plus the term for work done by the current.

$$
\frac{\partial u}{\partial t} + \nabla \cdot \mathbf{S} = -\mathbf{J} \cdot \mathbf{E}
$$

符號說明：右邊是場對電荷做功的功率密度，負號表示場能量因此減少。
Symbol guide: the right-hand side is the power density with which the field does work on charges, and the negative sign indicates that the field energy decreases as a result.

單位檢查：每一項單位都是瓦特每立方米，量綱一致。
Units check: every term has units of watts per cubic metre, so the dimensions are consistent.

極限情況：穩態直流導線中能量密度不變，坡印廷向量指向導線內部，補充焦耳熱損耗。
Limiting case: in a steady direct-current wire the energy density does not change, and the Poynting vector points into the interior of the wire, replenishing the Joule-heating loss.

### 3. 太陽光輻射壓估算

第一步取太陽常數約每平方米一千三百六十瓦特，這是坡印廷向量的時間平均。
Step one: take the solar constant as about one thousand three hundred and sixty watts per square metre; this is the time average of the Poynting vector.

第二步完全吸收時輻射壓等於光強除以光速。
Step two: for complete absorption, the radiation pressure equals the light intensity divided by the speed of light.

$$
P_{rad} = \frac{I}{c} \approx \frac{1360}{3.00 \times 10^8} \approx 4.5 \times 10^{-6} \ \text{Pa}
$$

符號說明：I 是光強，結果約四點五微帕斯卡，雖小但對大面積太陽帆可累積可觀推力。
Symbol guide: I is the light intensity, and the result is about four point five micropascals; although small, it can accumulate appreciable thrust on a large-area solar sail.

第三步完全反射時動量改變加倍，壓力也加倍，約九微帕斯卡。
Step three: for complete reflection the momentum change doubles, and the pressure also doubles, to about nine micropascals.

單位檢查：瓦特每平方米除以米每秒等於牛頓每平方米，即帕斯卡。
Units check: watts per square metre divided by metres per second equals newtons per square metre, that is, pascals.

極限情況：光強為零時壓力為零，公式在非相對論表面速度下成立。
Limiting case: when the light intensity is zero the pressure is zero, and the formula holds for a surface moving at nonrelativistic speed.

### 4. 空氣到玻璃正入射反射

第一步取空氣折射率約一，玻璃折射率約一點五。
Step one: take the refractive index of air as about one, and the refractive index of glass as about one point five.

第二步代入正入射反射功率公式，分子是零點五，分母是二點五。
Step two: substitute into the normal-incidence reflected-power formula; the numerator is zero point five and the denominator is two point five.

$$
R = \left( \frac{1 - 1.5}{1 + 1.5} \right)^2 = (0.2)^2 = 0.04
$$

符號說明：結果是百分之四，即每面玻璃約反射百分之四的入射功率。
Symbol guide: the result is four percent, that is, each glass surface reflects about four percent of the incident power.

第三步透射比例為百分之九十六，兩者相加等於一，滿足能量守恆。
Step three: the transmitted fraction is ninety-six percent, and the two add up to one, satisfying energy conservation.

單位檢查：折射率無量綱，比例無量綱，合理。
Units check: refractive index is dimensionless and the fraction is dimensionless, which is reasonable.

極限情況：兩邊折射率相等時反射為零，這正是折射率匹配與抗反射鍍膜的原理。
Limiting case: when the refractive indices on the two sides are equal the reflection is zero; this is precisely the principle of refractive-index matching and anti-reflection coatings.

### 5. 銅導體趨膚深度計算

第一步取銅電導率約五點八乘十的七次方西門子每米，磁導率近似真空值。
Step one: take the conductivity of copper as about five point eight times ten to the seventh power siemens per metre, and the permeability as approximately the vacuum value.

第二步取頻率一百兆赫茲，角頻率為二派乘頻率。
Step two: take the frequency as one hundred megahertz; the angular frequency is two pi times the frequency.

$$
\delta = \sqrt{\frac{2}{\mu_0 \omega \sigma}} \approx 6.6 \times 10^{-6} \ \text{m}
$$

符號說明：結果約六點六微米，電流只在表面薄層流動，導線內部幾乎不用。
Symbol guide: the result is about six point six micrometres; the current flows only in a thin surface layer, and the interior of the conductor is almost unused.

第三步頻率降到五十赫茲時趨膚深度約九毫米，家用電線可視為電流均勻分佈。
Step three: when the frequency falls to fifty hertz the skin depth is about nine millimetres, and household wiring can be regarded as having a uniform current distribution.

單位檢查：根號內量綱為平方米，開方後為米，正確。
Units check: the dimension inside the square root is square metres, and after taking the root it is metres, which is correct.

極限情況：電導率趨近無窮的理想導體趨膚深度為零，場完全被排除在外。
Limiting case: for an ideal conductor whose conductivity tends to infinity the skin depth is zero, and the field is completely excluded from the interior.

### 6. 振盪偶極輻射功率與瑞利散射

第一步寫出偶極輻射功率公式，確認功率正比於頻率四次方與偶極振幅平方。
Step one: write out the dipole-radiation power formula, and confirm that the power is proportional to the fourth power of the frequency and to the square of the dipole amplitude.

第二步比較藍光與紅光，波長約四百五十納米對六百五十納米，頻率比約一點四四。
Step two: compare blue light and red light, with wavelengths of about four hundred and fifty nanometres versus six hundred and fifty nanometres, so the frequency ratio is about one point four four.

第三步頻率比四次方約四點三，即藍光散射約為紅光的四倍以上。
Step three: the fourth power of the frequency ratio is about four point three, that is, blue light is scattered more than four times as much as red light.

這解釋了晴空呈藍色、夕陽呈紅色，因為藍光在長路徑中被散射殆盡。
This explains why a clear sky appears blue and the setting sun appears red, because blue light is scattered away over the long path.

單位檢查：偶極矩單位庫侖米，公式整體給出瓦特。
Units check: the unit of dipole moment is coulomb-metres, and the formula as a whole gives watts.

極限情況：散射體尺寸接近波長時瑞利近似失效，需用米氏散射理論。
Limiting case: when the size of the scatterer approaches the wavelength the Rayleigh approximation fails, and Mie scattering theory must be used.

### 7. 拉莫爾功率與原子穩定性估算

第一步假設電子繞原子核作圓周運動，半徑約五乘十的負十一次方米。
Step one: assume the electron moves in a circle around the nucleus, with a radius of about five times ten to the minus eleventh power metres.

第二步由庫侖力提供向心力，求出速度約光速的百分之一量級，加速度極大。
Step two: the Coulomb force provides the centripetal force; solving gives a speed of the order of one percent of the speed of light, and an enormous acceleration.

第三步代入拉莫爾公式，輻射功率使總能量在約十的負十一次方秒內耗盡。
Step three: substituting into the Larmor formula, the radiated power exhausts the total energy within about ten to the minus eleventh power seconds.

結論是古典原子不穩定，必須用量子力學的定態概念取代古典軌道圖像。
The conclusion is that the classical atom is unstable, and the concept of stationary states in quantum mechanics must replace the classical orbital picture.

單位檢查：電荷平方乘加速度平方除以介電常數與光速三次方，量綱為瓦特。
Units check: charge squared times acceleration squared divided by the permittivity and the cube of the speed of light has the dimension of watts.

極限情況：加速度為零時不輻射，與勻速運動電荷不輻射一致。
Limiting case: when the acceleration is zero there is no radiation, consistent with a uniformly moving charge not radiating.

### 8. 半波偶極天線增益理解

第一步設天線長度等於半波長，電流沿天線呈正弦分佈，兩端為零、中央最大。
Step one: let the antenna length equal half a wavelength; the current along the antenna has a sinusoidal distribution, zero at the two ends and maximum at the centre.

第二步把天線分成許多短電流元，遠場是各元輻射帶相位差的疊加積分。
Step two: divide the antenna into many short current elements; the far field is the superposition integral of the radiation from each element with its phase difference.

第三步積分結果方向圖在垂直天線方向最強，沿天線軸方向為零。
Step three: the pattern resulting from the integration is strongest in the direction perpendicular to the antenna, and zero along the antenna axis.

第四步對全空間積分功率並與各向同性輻射比較，增益約二點一五分貝。
Step four: integrate the power over all space and compare with isotropic radiation; the gain is about two point one five decibels.

單位檢查：增益是功率比，無量綱，用分貝表示時取十倍對數。
Units check: gain is a power ratio, dimensionless, and when expressed in decibels one takes ten times the logarithm.

極限情況：天線遠短於波長時退化為短偶極方向圖，增益約一點五分貝。
Limiting case: when the antenna is far shorter than the wavelength it degenerates into the short-dipole pattern, with a gain of about one point five decibels.

### 9. 運動電荷的場與磁力起源

第一步在電荷靜止系中只有庫侖電場，方向沿徑向，大小按距離平方衰減。
Step one: in the rest frame of the charge there is only the Coulomb electric field, directed radially, with magnitude decaying as the inverse square of distance.

第二步變換到實驗室系，垂直電場分量被洛倫茲因子放大，場線向橫向壓縮。
Step two: transforming to the laboratory frame, the perpendicular electric-field component is amplified by the Lorentz factor, and the field lines are compressed transversely.

第三步同時出現環繞運動方向的磁場，滿足磁場等於速度叉乘電場除以光速平方。
Step three: at the same time a magnetic field appears circulating around the direction of motion, satisfying the relation that the magnetic field equals velocity cross electric field divided by the square of the speed of light.

$$
\mathbf{B} = \frac{\mathbf{v} \times \mathbf{E}}{c^2}
$$

符號說明：此式對勻速運動電荷成立，顯示磁場完全由電場與速度決定。
Symbol guide: this formula holds for a uniformly moving charge, and shows that the magnetic field is completely determined by the electric field and the velocity.

單位檢查：速度乘電場除以速度平方，量綱為特斯拉，正確。
Units check: velocity times electric field divided by velocity squared has the dimension of tesla, which is correct.

極限情況：速度趨近零時磁場消失，回到靜電學；速度接近光速時場集中成薄餅狀。
Limiting case: as the velocity tends to zero the magnetic field disappears and one returns to electrostatics; as the velocity approaches the speed of light the field is concentrated into a pancake shape.

### 10. 波導截止頻率計算

第一步取矩形波導寬邊二點二八厘米，這是常見微波波段尺寸。
Step one: take the broad dimension of a rectangular waveguide as two point two eight centimetres; this is a common microwave-band size.

第二步主模截止波長等於寬邊兩倍，即約四點五六厘米。
Step two: the cutoff wavelength of the dominant mode equals twice the broad dimension, that is, about four point five six centimetres.

第三步截止頻率等於光速除以截止波長，約六點六吉赫茲。
Step three: the cutoff frequency equals the speed of light divided by the cutoff wavelength, about six point six gigahertz.

$$
f_c = \frac{c}{2a} \approx \frac{3.00 \times 10^8}{0.0456} \approx 6.6 \times 10^9 \ \text{Hz}
$$

符號說明：a 是寬邊長度，工作頻率必須高於截止頻率且低於下一模式截止頻率。
Symbol guide: a is the length of the broad dimension, and the operating frequency must be higher than the cutoff frequency and lower than the cutoff frequency of the next mode.

單位檢查：速度除以長度等於每秒，即赫茲。
Units check: speed divided by length equals per second, that is, hertz.

極限情況：頻率剛高於截止時群速度很小，色散嚴重，實際設計避開此區間。
Limiting case: when the frequency is just above cutoff the group velocity is very small and dispersion is severe, so practical design avoids this interval.

```mermaid
pie title Plane wave energy split
  "Electric part" : 50
  "Magnetic part" : 50
```

上圖以圓餅圖強調平面波能量在電場與磁場之間平均分配，這是檢查計算的快速方法。
The figure above uses a pie chart to emphasise that plane-wave energy is shared equally between the electric and magnetic fields, which is a quick method for checking calculations.

## 一頁總結 / One-Page Summary

電磁學第二部分的核心是時間變化：變化的磁場生電場，變化的電場生磁場，兩者結合成以光速傳播的波。
The core of the second part of electromagnetism is time variation: a changing magnetic field generates an electric field, a changing electric field generates a magnetic field, and the two combine into a wave propagating at the speed of light.

波攜帶能量與動量，坡印廷向量與輻射壓把場的能量帳目寫成局域守恆律。
Waves carry energy and momentum, and the Poynting vector and radiation pressure write the energy account of the field as a local conservation law.

介質與邊界決定反射、透射、偏振與趨膚效應，邊界條件是所有這些現象的共同源頭。
Media and boundaries determine reflection, transmission, polarization, and the skin effect, and the boundary conditions are the common source of all these phenomena.

推遲勢體現因果性，加速電荷是輻射的唯一源頭，天線與同步輻射是其工程與科學應用。
Retarded potentials embody causality, accelerating charges are the sole source of radiation, and antennas and synchrotron radiation are its engineering and scientific applications.

相對論把電場與磁場統一為場張量，顯示磁力是電場的相對論面向，方程在所有慣性系中形式相同。
Relativity unifies the electric and magnetic fields into the field tensor, shows that magnetic force is the relativistic aspect of the electric field, and the equations have the same form in all inertial frames.

考試策略是先辨認 regime：靜態、準靜態、輻射區還是波導模式，再選對應公式並做單位與極限檢查。
The examination strategy is first to identify the regime: static, quasi-static, radiation zone, or waveguide mode, then choose the corresponding formulas and carry out units and limiting-case checks.

## 延伸閱讀 / Further Reading

- Griffiths, Introduction to Electrodynamics, 第四版，第八至十二章涵蓋守恆律、電磁波、勢與輻射、相對論。
Griffiths, Introduction to Electrodynamics, fourth edition, chapters eight to twelve cover conservation laws, electromagnetic waves, potentials and radiation, and relativity.

- Jackson, Classical Electrodynamics, 第三版，適合進階讀者，波導與輻射章節尤為詳盡。
Jackson, Classical Electrodynamics, third edition, is suitable for advanced readers, and its chapters on waveguides and radiation are especially detailed.

- Hecht, Optics, 第五版，偏振、干涉與菲涅耳公式的實驗面向寫得清楚易讀。
Hecht, Optics, fifth edition, writes the experimental aspects of polarization, interference, and the Fresnel formulas clearly and readably.

- Purcell and Morin, Electricity and Magnetism, 第三版，以相對論觀點講磁力起源，概念性極強。
Purcell and Morin, Electricity and Magnetism, third edition, explain the origin of magnetic force from a relativistic viewpoint, with exceptionally strong conceptual clarity.

- MIT OpenCourseWare 8.07 電磁學課程講義與習題，適合配合本檔案做計算練習。
MIT OpenCourseWare 8.07 electromagnetism course lecture notes and exercises are suitable for use together with these notes for calculation practice.
