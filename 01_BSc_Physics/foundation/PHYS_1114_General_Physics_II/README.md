# PHYS 1114 — General Physics II (E&M, Optics, Modern)

> Phase 1 BSc Foundation | HKUST PHYS 1114 | Continuation of General Physics I

本課程由靜電學出發，經電路、磁學與電磁感應，走到 Maxwell 方程、電磁波、光學及現代物理入門；核心訓練不是背公式，而是辨認對稱性、守恆量與邊界條件，再選擇最省力的物理定律。
This course moves from electrostatics through circuits, magnetism and electromagnetic induction to Maxwell's equations, electromagnetic waves, optics and an introduction to modern physics; its central training is not memorising formulae but recognising symmetry, conserved quantities and boundary conditions, then choosing the most economical physical law.

若 General Physics I 的主角是質點的運動，本課程的主角則是場：電荷與電流在空間中建立電場與磁場，場攜帶能量與動量，並以有限速度傳播相互作用，最終把光理解為電磁波的一個頻段。
If the protagonist of General Physics I is the motion of a particle, the protagonist here is the field: charges and currents establish electric and magnetic fields in space, the fields carry energy and momentum and transmit interactions at finite speed, and light is finally understood as one band of electromagnetic waves.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 定義或判準 Definition or criterion | 典型單位 Typical unit |
|---|---|---|---|
| 電荷 | Electric charge | 守恆且量子化的源量 | C |
| 庫侖定律 | Coulomb's law | 點電荷間力與距離平方成反比 | N |
| 電場 | Electric field | 單位正試探電荷所受力 | N/C 或 V/m |
| 電通量 | Electric flux | 電場穿過曲面的面積分 | N·m²/C |
| 高斯定律 | Gauss's law | 閉合通量等於包圍電荷除以真空介電常數 | — |
| 電勢 | Electric potential | 單位電荷的電勢能 | V |
| 等勢面 | Equipotential surface | 電勢相同、與電場垂直的面 | — |
| 電容 | Capacitance | 電荷與電勢差之比 | F |
| 介電質 | Dielectric | 可極化並削弱內部電場的絕緣體 | — |
| 電流 | Electric current | 單位時間通過截面的電荷 | A |
| 漂移速度 | Drift velocity | 載流子平均定向速度 | m/s |
| 電阻率 | Resistivity | 材料阻礙電流的固有性質 | Ω·m |
| 電動勢 | Electromotive force | 非靜電力每單位電荷所作功 | V |
| 基爾霍夫定律 | Kirchhoff's rules | 節點電流與迴路電壓守恆 | — |
| RC 時間常數 | RC time constant | 電容充放電的特徵時間 | s |
| 洛倫茲力 | Lorentz force | 電荷在電磁場中的受力 | N |
| 磁場 | Magnetic field | 對運動電荷施加垂直力的場 | T |
| 畢奧—薩伐爾定律 | Biot–Savart law | 電流元產生磁場的規律 | — |
| 安培定律 | Ampère's law | 磁場環流與穿過電流的關係 | — |
| 磁通量 | Magnetic flux | 磁場穿過曲面的面積分 | Wb |
| 法拉第定律 | Faraday's law | 磁通量變化率決定感應電動勢 | V |
| 楞次定律 | Lenz's law | 感應效應反抗磁通量變化 | — |
| 電感 | Inductance | 磁通鏈與電流之比 | H |
| 位移電流 | Displacement current | 變化電場在安培定律中的等效項 | A |
| 坡印廷向量 | Poynting vector | 電磁能流密度 | W/m² |
| 折射率 | Refractive index | 真空光速與介質相速度之比 | — |
| 全內反射 | Total internal reflection | 光由密入疏且入射角超臨界角 | — |
| 干涉 | Interference | 相干波疊加形成強弱分布 | — |
| 繞射 | Diffraction | 波遇障礙或孔徑時偏離直進 | — |
| 偏振 | Polarization | 橫波振動方向的分布 | — |
| 光電效應 | Photoelectric effect | 光子能量超過功函數才逸出電子 | — |
| 功函數 | Work function | 電子脫離金屬所需最小能量 | eV |
| 玻爾模型 | Bohr model | 角動量量子化的氫原子模型 | — |
| 德布羅意波長 | de Broglie wavelength | 普朗克常數除以粒子動量 | m |

## 核心方程 Core Equations

$$
\vec F=\frac{1}{4\pi\varepsilon_0}\frac{q_1q_2}{r^2}\hat r,\qquad 
\oint \vec E\cdot d\vec A=\frac{Q_{\rm enc}}{\varepsilon_0},\qquad
V_b-V_a=-\int_a^b \vec E\cdot d\vec l
$$

$$
\vec F=q(\vec E+\vec v\times\vec B),\qquad
\oint \vec B\cdot d\vec l=\mu_0 I_{\rm enc}+\mu_0\varepsilon_0\frac{d\Phi_E}{dt},\qquad
\mathcal E=-\frac{d\Phi_B}{dt}
$$

$$
\nabla\cdot\vec E=\frac{\rho}{\varepsilon_0},\quad
\nabla\cdot\vec B=0,\quad
\nabla\times\vec E=-\frac{\partial\vec B}{\partial t},\quad
\nabla\times\vec B=\mu_0\vec J+\mu_0\varepsilon_0\frac{\partial\vec E}{\partial t}
$$

$$
c=\frac{1}{\sqrt{\varepsilon_0\mu_0}},\qquad
\vec S=\frac{1}{\mu_0}\vec E\times\vec B,\qquad
n_1\sin\theta_1=n_2\sin\theta_2,\qquad
K_{\max}=h\nu-\phi
$$

## 五個心智模型 Five Mental Models

### 心智模型一：場是中介者 Mental Model 1: The Field as Mediator

電荷不直接「隔空拉扯」遠處物體，而是先改變周圍空間的電場，另一電荷再回應所在位置的場；這種圖像把作用的傳播、能量儲存位置與輻射都變成可計算的問題。
A charge does not directly pull a distant object across empty space; it first alters the electric field around it, and another charge responds to the field at its own location. This picture turns propagation, the location of stored energy and radiation into calculable questions.

場的價值在複雜源分布時尤其明顯：無數電荷的合力可先疊加成一個場，再乘以試探電荷，避免每一對電荷重複配對；但疊加原理成立的前提是真空線性介質，強場或非線性材料須另行處理。
The value of the field is clearest for complicated source distributions: the effect of countless charges can first be superposed into one field and then multiplied by a test charge, avoiding repeated pairwise bookkeeping; superposition, however, presumes a linear medium, so strong fields or nonlinear materials need separate treatment.

### 心智模型二：對稱性換取積分 Mental Model 2: Symmetry Buys Integrals

高斯定律與安培定律本身永遠成立，但只有當球面、圓柱或平面對稱性使場的大小在所選曲面或路徑上恒定時，它們才直接給出場強；否則它們仍是約束條件，卻不能代替積分。
Gauss's law and Ampère's law are always true, but they yield the field directly only when spherical, cylindrical or planar symmetry makes the field magnitude constant over the chosen surface or path; otherwise they remain constraints rather than substitutes for integration.

因此解題第一步應先問源的對稱性，而不是急於套公式：點電荷與均勻球殼適合球面高斯面，無限長直導線適合圓柱面，無限大平板適合藥盒形高斯面，理想螺線管適合矩形安培迴路。
The first step in a problem should therefore be to ask about the symmetry of the source rather than rush to a formula: a point charge and a uniform spherical shell suit a spherical Gaussian surface, an infinite straight wire a cylindrical surface, an infinite sheet a pillbox, and an ideal solenoid a rectangular Amperian loop.

### 心智模型三：勢能與電勢的帳本 Mental Model 3: The Ledger of Potential

保守靜電場可由標量電勢完整描述，電場是電勢的負梯度；把向量問題化為標量，常常使疊加、邊界與能量計算簡單得多，代價是必須小心參考點與符號。
A conservative electrostatic field can be described completely by the scalar electric potential, with the field as its negative gradient; reducing a vector problem to a scalar often simplifies superposition, boundaries and energy calculations, at the cost of care with reference points and signs.

電路中的電壓同樣是每單位電荷的能量帳：電池把化學能轉成電勢能，電阻把電勢能轉成熱，電容與電感則暫時儲存能量；基爾霍夫迴路定律本質上是能量守恆的會計規則。
Voltage in a circuit is likewise an energy ledger per unit charge: a battery converts chemical energy into electric potential energy, a resistor converts it into heat, and capacitors and inductors store it temporarily; Kirchhoff's loop rule is essentially an accounting rule for energy conservation.

### 心智模型四：變化互相生成 Mental Model 4: Change Generates Change

法拉第定律說變化磁場伴隨環流電場，麥克斯韋修正則說變化電場同樣伴隨環流磁場；兩者互為因果鏈，便容許電磁擾動脫離源頭，以光速在真空中自持傳播。
Faraday's law says a changing magnetic field is accompanied by a circulating electric field, and Maxwell's correction says a changing electric field is likewise accompanied by a circulating magnetic field; linked together, they allow an electromagnetic disturbance to detach from its source and propagate self-sustained through vacuum at the speed of light.

這也解釋了為何靜電與靜磁只是極限情形：只要場隨時間變化，電與磁便不能完全分家，電路中的電感、輻射損耗與傳輸線效應都是這種耦合的工程面貌。
This also explains why electrostatics and magnetostatics are only limiting cases: once fields vary with time, electricity and magnetism cannot be fully separated, and inductance, radiation loss and transmission-line effects in circuits are engineering faces of that coupling.

### 心智模型五：波與光子兩本帳 Mental Model 5: Two Ledgers, Wave and Photon

干涉、繞射與偏振要求把光看成相位可疊加的波，光電效應與康普頓散射卻要求能量與動量以光子為單位交換；現代圖像是量子場的激發，兩本帳各在不同問題中給出正確預測。
Interference, diffraction and polarization require light to be treated as a wave whose phases superpose, whereas the photoelectric effect and Compton scattering require energy and momentum to be exchanged in photon units; the modern picture is excitation of a quantum field, with each ledger giving correct predictions in its domain.

判斷用哪本帳的關鍵是探測方式：測量路徑差與相位時用波，測量單次碰撞的能量動量守恆時用光子；把兩者說成「有時是波、有時是粒子」只是入門口號，不是完整理論。
The key to choosing a ledger is the mode of detection: use the wave when measuring path difference and phase, and the photon when measuring energy–momentum conservation in a single collision; saying it is sometimes a wave and sometimes a particle is an introductory slogan, not the complete theory.

```mermaid
mindmap
  root((General Physics II))
    Electrostatics
      Coulomb
      Gauss
      Potential
      Capacitance
    Circuits
      Current
      Resistance
      Kirchhoff
      RC transient
    Magnetism
      Lorentz force
      Biot-Savart
      Ampere
    Induction
      Faraday
      Lenz
      Inductance
    Maxwell and waves
      Displacement current
      Poynting vector
      Radiation
    Optics and modern
      Interference
      Diffraction
      Polarization
      Photoelectric effect
      Bohr atom
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：超距作用還是場 Fundamental Disagreement 1: Action at a Distance or Field

支持超距作用的最強論證是簡潔與精確：庫侖定律與牛頓引力都以距離函數直接給出力，不必假設看不見的媒介，在靜態問題中預測與場論完全一致，且避免追問場本身由甚麼構成。
The strongest argument for action at a distance is simplicity and precision: Coulomb's law and Newtonian gravity give the force directly as a function of separation without postulating an invisible medium, agree exactly with field theory in static problems, and avoid asking what the field itself is made of.

支持場的最強論證是因果與能量：電荷加速後，遠處的響應延遲出現，輻射在途中攜帶可量度的能量與動量；若作用瞬時跨越空間，這段時間能量便無處安放，場則給出局域守恆的完整帳目。
The strongest argument for the field is causality and energy: after a charge accelerates, the distant response arrives with a delay, and the radiation in transit carries measurable energy and momentum; if action crossed space instantaneously, that energy would have nowhere to reside meanwhile, whereas the field provides a locally conserved account.

裁決不在哲學偏好而在可觀測後果：電磁波的有限傳播速度、輻射壓力與天線能量流都證實場是物理實在；超距公式保留為靜態極限的計算捷徑，而非基本圖像。
The verdict rests not on philosophical taste but on observable consequences: the finite propagation speed of electromagnetic waves, radiation pressure and antenna energy flow all confirm the field as physically real; action-at-a-distance formulae survive as computational shortcuts in the static limit, not as the fundamental picture.

### 根本分歧二：以太還是相對論 Fundamental Disagreement 2: Ether or Relativity

支持以太的最強論證來自波的類比：聲波需要空氣、水波需要水，麥克斯韋波既然是振動，似乎也需要承載振動的介質，而且以太可為光速提供一個特權靜止參考系。
The strongest argument for the ether comes from the analogy with other waves: sound needs air and water waves need water, so Maxwellian waves, being oscillations, seemingly need a medium to oscillate, and the ether would provide a privileged rest frame for the speed of light.

支持相對論的最強論證是實驗與對稱性：邁克耳孫—莫雷實驗未測到預期的以太風，麥克斯韋方程在洛倫茲變換下保持形式不變；愛因斯坦把光速不變提升為原理，反而同時解釋了電磁學與力學的參考系問題。
The strongest argument for relativity is experiment plus symmetry: the Michelson–Morley experiment detected no expected ether wind, and Maxwell's equations keep their form under Lorentz transformations; Einstein elevated the constancy of light speed to a principle and thereby resolved frame questions in both electromagnetism and mechanics.

裁決是拋棄機械以太，但保留「真空有物理性質」這一點：現代量子場論中的真空可極化並有漲落，卻不定義特權參考系，與十九世紀的以太有本質分別。
The verdict is to abandon the mechanical ether while retaining the idea that vacuum has physical properties: the vacuum of modern quantum field theory can be polarised and fluctuate, yet defines no privileged frame, which is essentially different from the nineteenth-century ether.

### 根本分歧三：光是波還是粒子 Fundamental Disagreement 3: Is Light a Wave or a Particle

支持波動說的最強論證是干涉與繞射的定量成功：楊氏雙縫條紋間距、單縫衍射極小位置與偏振的橫波性質，都能由波長與相位精確預測，粒子流圖像難以自然給出相消干涉。
The strongest argument for the wave view is the quantitative success with interference and diffraction: Young's double-slit fringe spacing, single-slit minima and the transverse nature of polarization are all predicted precisely from wavelength and phase, whereas a stream of particles does not naturally produce destructive interference.

支持粒子說的最強論證是能量交換的量子化：光電效應中電子最大動能只隨頻率線性增加而與光強無關，且低於閾頻率時再強的光也無電子逸出，連續波能量累積圖像無法解釋。
The strongest argument for the particle view is quantised energy exchange: in the photoelectric effect the maximum electron kinetic energy rises linearly with frequency and not with intensity, and below a threshold frequency no electrons emerge however bright the light, which a continuous-wave energy-accumulation picture cannot explain.

裁決是量子場的激發既非經典波亦非經典粒子：傳播時振幅按波疊加，探測時能量以整份光子交付；雙縫逐個光子累積出干涉圖樣，正是兩面同時成立的證據。
The verdict is that excitation of a quantum field is neither a classical wave nor a classical particle: amplitudes superpose like waves during propagation, while energy is delivered in whole photons at detection; single photons accumulating into an interference pattern in a double-slit experiment show both faces at once.

```mermaid
flowchart TD
    A[Static charges] --> B[Coulomb and Gauss]
    C[Steady currents] --> D[Biot-Savart and Ampere]
    B --> E[Potential and capacitance]
    D --> F[Force and torque]
    G[Changing magnetic flux] --> H[Faraday induction]
    I[Changing electric field] --> J[Displacement current]
    H --> K[Maxwell equations]
    J --> K
    B --> K
    D --> K
    K --> L[Electromagnetic waves]
    L --> M[Optics]
    L --> N[Photon energy]
```

## 十個深度問題 Ten Deep Questions

1. 為何高斯定律只對平方反比力給出與半徑無關的通量，而對其他冪次失效？
   Why does Gauss's law give radius-independent flux only for an inverse-square force and fail for other powers?
2. 平行板電容器的電容如何由高斯定律與電勢差逐步導出，邊緣效應在何時不可忽略？
   How is parallel-plate capacitance derived step by step from Gauss's law and potential difference, and when do edge effects matter?
3. 為何原版安培定律用於充電電容器時自相矛盾，麥克斯韋項如何修復？
   Why does the original Ampère law contradict itself for a charging capacitor, and how does Maxwell's term repair it?
4. 理想螺線管內部磁場為何均勻、外部近乎為零，有限長度帶來甚麼修正？
   Why is the field inside an ideal solenoid uniform and nearly zero outside, and what correction does finite length bring?
5. 法拉第定律的負號若反轉，會如何違反能量守恆？
   If the sign in Faraday's law were reversed, how exactly would energy conservation be violated?
6. 位移電流並非電荷流動，為何仍能產生磁場並維持電荷守恆？
   Displacement current is not a flow of charge, so why can it still produce a magnetic field and preserve charge conservation?
7. 振盪電偶極子的輻射功率為何按角頻率四次方增長，並呈 $\sin^2\theta$ 角分布？
   Why does oscillating-dipole radiation grow as the fourth power of angular frequency with a $\sin^2\theta$ angular pattern?
8. 真空平面電磁波為何必有 $E=cB$，且電場、磁場與傳播方向互相垂直？
   Why must a vacuum plane electromagnetic wave satisfy $E=cB$ with field and propagation directions mutually perpendicular?
9. 馬呂斯定律的 $\cos^2\theta$ 如何由電場投影與強度正比於振幅平方共同得出？
   How does the $\cos^2\theta$ in Malus's law follow from field projection together with intensity proportional to amplitude squared?
10. 愛因斯坦光電方程如何同時解釋閾頻率、截止電壓與光強只影響光電流？
    How does Einstein's photoelectric equation simultaneously explain threshold frequency, stopping potential, and intensity affecting only photocurrent?

上述問題刻意按「定律—矛盾—修復—應用」的次序排列，因為電磁學的歷史正是這樣推進：每一條靜態定律在時間變化時暴露缺口，修補缺口的項最終拼出完整的麥克斯韋方程組。
These questions are deliberately ordered as law, contradiction, repair and application, because the history of electromagnetism advanced exactly that way: each static law exposed a gap when time variation entered, and the terms that repaired the gaps eventually assembled into Maxwell's complete equations.

```mermaid
sequenceDiagram
    participant Source as Accelerating charge
    participant Field as Electromagnetic field
    participant Detector as Distant detector
    Source->>Field: disturbance created
    Field->>Field: changing E sustains B
    Field->>Field: changing B sustains E
    Field->>Detector: arrives after r/c
    Detector->>Detector: energy and momentum absorbed
```


## Deep Dive 1：靜電學——電場、電勢與電容 Deep Dive 1: Electrostatics — Field, Potential and Capacitance

庫侖定律給出兩點電荷間力的大小與方向，同號相斥、異號相吸；把試探電荷的電量除掉便得到電場，於是源電荷的影響被寫成空間每點的向量，之後任何電荷的受力只是其電量乘以當地電場。
Coulomb's law gives the magnitude and direction of the force between two point charges, repulsive for like signs and attractive for opposite signs; dividing out the test charge yields the electric field, so the influence of source charges becomes a vector at every point of space, and the force on any later charge is merely its charge times the local field.

連續電荷分布的電場是積分問題，關鍵是先利用對稱性判斷哪些分量相消：均勻帶電環軸線上徑向分量互相抵消，只剩軸向分量；均勻帶電圓盤可看成許多環的疊加，半徑趨於無限時回復無限大平板的恒定電場。
The field of a continuous charge distribution is an integration problem whose key is first using symmetry to see which components cancel: on the axis of a uniformly charged ring the radial components cancel and only the axial part survives; a uniformly charged disk is a superposition of many rings and recovers the constant field of an infinite sheet as its radius tends to infinity.

高斯定律把電場的散度與電荷密度直接相連，其幾何根源是平方反比與球面積 $4\pi r^2$ 的精確抵消；導體靜電平衡時內部電場為零、多餘電荷分布於外表面、表面外側電場垂直表面，這三點都是高斯定律與自由電荷移動的後果。
Gauss's law ties the divergence of the electric field directly to charge density, its geometric root being the exact cancellation between inverse-square falloff and sphere area $4\pi r^2$; in electrostatic equilibrium a conductor has zero internal field, excess charge on its outer surface and a surface-normal field just outside, all consequences of Gauss's law and mobile charge.

電勢把靜電問題標量化：點電荷電勢正比於電量除以距離，多電荷電勢直接代數相加，不必處理方向；等勢面與電場線垂直，沿等勢面移動電荷不作功，這是繪製場圖與理解電極形狀的基本工具。
Potential scalarises electrostatics: the potential of a point charge is proportional to charge over distance, and potentials from many charges add algebraically without directional bookkeeping; equipotential surfaces are perpendicular to field lines and moving a charge along one does no work, a basic tool for field maps and electrode shapes.

電容器儲存的是分離電荷與場能量，而非淨電荷；平行板電容正比於面積、反比於間距，插入介電質後分子極化產生束縛電荷，削弱內部電場，使同一電壓能容納更多自由電荷，電容按介電常數倍增。
A capacitor stores separated charge and field energy rather than net charge; parallel-plate capacitance is proportional to area and inversely proportional to separation, and inserting a dielectric polarises molecules so bound charge weakens the internal field, allowing more free charge at the same voltage and multiplying capacitance by the dielectric constant.

能量密度 $u=\tfrac12\varepsilon_0E^2$ 表明能量住在場中而非極板上，這一點在介電質受力、靜電壓力與後來的電磁波能流中反覆出現；工程上電容用於濾波、耦合、定時與脈衝功率，限制因素是擊穿場強與漏電流。
The energy density $u=\tfrac12\varepsilon_0E^2$ shows that energy resides in the field rather than on the plates, a point recurring in dielectric forces, electrostatic pressure and later electromagnetic energy flow; in engineering capacitors serve filtering, coupling, timing and pulsed power, limited by breakdown field strength and leakage current.

## Deep Dive 2：電流與電路——漂移、電阻與暫態 Deep Dive 2: Current and Circuits — Drift, Resistance and Transients

金屬中電子隨機熱運動速度雖大，淨電流卻只來自微小的平均漂移；電流等於載流子密度、電荷、截面積與漂移速度的乘積，因此大電流並不意味電子跑得快，而是參與者極多。
Electrons in a metal have large random thermal speeds, yet net current comes only from a tiny average drift; current equals carrier density times charge times cross-sectional area times drift velocity, so a large current does not mean fast electrons but very many participants.

歐姆定律是許多材料在有限範圍內的經驗線性關係，電阻正比於長度、反比於截面積，比例係數電阻率隨溫度變化：金屬升溫時晶格振動加劇散射而電阻上升，半導體升溫時載流子增多而電阻可下降。
Ohm's law is an empirical linear relation for many materials over a limited range, with resistance proportional to length and inversely proportional to cross-sectional area; the proportionality factor, resistivity, varies with temperature, rising in metals as lattice vibration increases scattering and possibly falling in semiconductors as carrier numbers grow.

焦耳加熱 $P=VI=I^2R=V^2/R$ 是電勢能轉為熱的速率，選用哪個形式取決於已知量與串並聯情境；輸電線用高電壓低電流正是為了在相同功率下把 $I^2R$ 損耗壓低。
Joule heating $P=VI=I^2R=V^2/R$ is the rate at which potential energy becomes heat, and the useful form depends on known quantities and series or parallel context; power transmission uses high voltage and low current precisely to suppress $I^2R$ loss at fixed delivered power.

基爾霍夫節點定律是電荷守恆，迴路定律是能量守恆；複雜電路先標電流方向與迴路繞行方向，再列方程，負號答案只表示實際方向與假設相反，不表示計算錯誤。
Kirchhoff's junction rule is charge conservation and the loop rule is energy conservation; for a complex circuit one first marks assumed current directions and loop traversal directions, then writes equations, and a negative answer merely means the actual direction opposes the assumption, not that the calculation failed.

RC 電路的充電與放電按指數趨近穩態，時間常數 $\tau=RC$ 決定快慢：一個時間常數後電容電壓達到最終值的約百分之六十三，放電則降至約百分之三十七；電容電壓不能突變，是分析開關瞬間的鑰匙。
Charging and discharging in an RC circuit approach steady state exponentially with time constant $\tau=RC$ setting the pace: after one time constant the capacitor voltage reaches about sixty-three percent of its final value when charging and falls to about thirty-seven percent when discharging; capacitor voltage cannot change abruptly, which is the key to analysing switching instants.

```mermaid
stateDiagram-v2
    [*] --> Charging
    Charging --> Steady: t much greater than RC
    Steady --> Discharging: switch moved
    Discharging --> Empty: t much greater than RC
    Empty --> Charging: switch restored
    Charging --> Charging: voltage rises exponentially
    Discharging --> Discharging: voltage falls exponentially
```

## Deep Dive 3：磁學——洛倫茲力、安培定律與磁材料 Deep Dive 3: Magnetism — Lorentz Force, Ampère's Law and Magnetic Materials

磁場對運動電荷的力垂直於速度與磁場，因此磁力本身不作功、不改變速率，只改變方向；帶電粒子在均勻磁場中作圓周或螺旋運動，迴旋半徑由動量、電量與磁場決定，是質譜儀與迴旋加速器的原理。
The magnetic force on a moving charge is perpendicular to both velocity and field, so it does no work and changes direction but not speed; a charged particle in a uniform magnetic field moves in a circle or helix whose radius is set by momentum, charge and field, the principle behind mass spectrometers and cyclotrons.

載流導線受力是大量運動電荷受力的總和，寫成電流、長度向量與磁場的叉積；載流線圈在磁場中受力矩而轉動，磁矩方向與磁場對齊時勢能最低，電動機與指針式電錶都利用這一力矩。
The force on a current-carrying wire is the sum of forces on its many moving charges, written as the cross product of current, length vector and field; a current loop in a magnetic field experiences a torque, with potential energy lowest when its magnetic moment aligns with the field, and both motors and moving-coil meters exploit this torque.

畢奧—薩伐爾定律給出任意電流元的磁場貢獻，適合有限導線與圓線圈軸線；安培定律則在高對稱時捷徑求場：無限長直導線周圍磁場按距離反比衰減，理想螺線管內部均勻而外部近乎為零，環形螺線管磁場被約束在環內。
The Biot–Savart law gives the field contribution of an arbitrary current element and suits finite wires and the axis of a circular loop; Ampère's law is the shortcut under high symmetry: the field around an infinite straight wire falls inversely with distance, an ideal solenoid has uniform interior field and almost none outside, and a toroid confines its field within the ring.

磁性材料分順磁、抗磁與鐵磁三類：鐵磁體內磁疇在外場下對齊而產生強得多的磁化，磁滯回線的面積代表每週期耗散的能量；變壓器鐵芯選軟磁材料以降低磁滯與渦流損耗，永磁體則選硬磁材料保持剩磁。
Magnetic materials fall into paramagnetic, diamagnetic and ferromagnetic classes: domains in a ferromagnet align under an applied field to produce far stronger magnetisation, and the area of the hysteresis loop is the energy dissipated per cycle; transformer cores use soft magnetic materials to reduce hysteresis and eddy-current loss, while permanent magnets use hard materials to retain remanence.

霍爾效應把磁場轉成可量測的橫向電壓，符號揭示載流子是電子還是電洞，大小給出載流子密度；它是半導體表徵與無接觸磁場感測的標準工具，也提醒我們電流的微觀載體不可僅由電流大小推斷。
The Hall effect converts a magnetic field into a measurable transverse voltage whose sign reveals whether carriers are electrons or holes and whose magnitude gives carrier density; it is a standard tool for semiconductor characterisation and contactless field sensing, and a reminder that the microscopic carriers cannot be inferred from current magnitude alone.

```mermaid
graph LR
    A[Moving charge] --> B[Lorentz force]
    B --> C[Circular motion]
    C --> D[Mass spectrometer]
    E[Current loop] --> F[Torque]
    F --> G[Motor]
    H[Hall voltage] --> I[Carrier sign and density]
    J[Ferromagnet] --> K[Domains align]
    K --> L[Hysteresis loss]
```


## Deep Dive 4：感應、麥克斯韋方程與電磁波 Deep Dive 4: Induction, Maxwell's Equations and Electromagnetic Waves

法拉第定律指出感應電動勢等於磁通量變化率的負值，改變磁通量的方式有三：改變磁場、改變迴路面積、改變兩者夾角；發電機轉動線圈屬於第三種，變壓器改變原線圈電流屬於第一種，導軌上滑動的棒屬於第二種。
Faraday's law states that induced electromotive force equals the negative rate of change of magnetic flux, and flux can be changed in three ways: changing the field, changing the loop area, or changing the angle between them; a generator's rotating coil uses the third, a transformer varying primary current the first, and a rod sliding on rails the second.

楞次定律是能量守恆的方向規則：感應電流的磁場反抗原磁通量的變化，而非反抗磁場本身；磁鐵插入線圈時須作功克服斥力，所作的功正是電路中耗散或儲存的能量。
Lenz's law is the directional rule of energy conservation: the induced current's field opposes the change in original flux, not the field itself; pushing a magnet into a coil requires work against repulsion, and that work is exactly the energy dissipated or stored in the circuit.

電感是電流的「慣性」：自感電動勢反抗電流變化，磁場儲能為 $\tfrac12LI^2$；RL 電路時間常數為 $L/R$，開關斷開時電感維持電流而可能產生高壓火花，繼電器與點火線圈正是利用或防範這一效應。
Inductance is the inertia of current: self-induced electromotive force opposes changes in current and magnetic stored energy is $\tfrac12LI^2$; the RL time constant is $L/R$, and interrupting the circuit lets the inductor sustain current and possibly produce a high-voltage spark, an effect exploited or guarded against in relays and ignition coils.

交流電路中電阻電壓與電流同相，電感電壓超前四分之一週期，電容電壓落後四分之一週期；阻抗把三者合成，諧振時感抗與容抗相消、電流最大，收音機選台與濾波器設計都建立在這一頻率選擇性上。
In alternating-current circuits resistor voltage is in phase with current, inductor voltage leads by a quarter cycle and capacitor voltage lags by a quarter cycle; impedance combines the three, and at resonance inductive and capacitive reactances cancel so current is maximal, the frequency selectivity on which radio tuning and filter design rest.

麥克斯韋位移電流項修復了安培定律在充電電容器上的矛盾，並使四條方程在真空中導出波動方程，波速由真空常數決定且恰等於光速；這是理論預言先於實驗證實的經典案例，赫茲其後產生並探測到電磁波。
Maxwell's displacement-current term repaired Ampère's law for a charging capacitor and let the four equations yield a wave equation in vacuum whose speed is fixed by vacuum constants and equals the speed of light; this is a classic case of theory preceding experimental confirmation, with Hertz later generating and detecting electromagnetic waves.

平面電磁波中電場與磁場同相、互相垂直且都垂直於傳播方向，能量一半在電場一半在磁場；坡印廷向量給出能流方向與大小，輻射壓力則顯示電磁波攜帶動量，太陽帆與光鑷都利用這一微小但可累積的推力。
In a plane electromagnetic wave the electric and magnetic fields are in phase, mutually perpendicular and both perpendicular to propagation, with energy shared equally between them; the Poynting vector gives the direction and magnitude of energy flow, and radiation pressure shows that the wave carries momentum, a small but accumulable push exploited by solar sails and optical tweezers.

```mermaid
timeline
    title From Static Laws to Waves
    1785 : Coulomb torsion balance
    1820 : Oersted deflects compass
    1831 : Faraday induction
    1865 : Maxwell equations
    1888 : Hertz detects waves
    1905 : Einstein photon and relativity
    1913 : Bohr hydrogen model
```

## Deep Dive 5：光學與現代物理入門 Deep Dive 5: Optics and an Introduction to Modern Physics

幾何光學以光線近似處理反射與折射：反射角等於入射角，折射服從司乃耳定律，光由光密介質進入光疏介質且入射角超過臨界角時發生全內反射，光纖正是靠反覆全內反射把光約束在纖芯中傳播。
Geometrical optics treats reflection and refraction in the ray approximation: the reflection angle equals the incidence angle, refraction obeys Snell's law, and light passing from a denser to a rarer medium beyond the critical angle undergoes total internal reflection, the repeated effect by which an optical fibre confines light in its core.

薄透鏡成像由物距、像距與焦距的倒數關係給出，放大率的正負表示正立或倒立、絕對值表示放大或縮小；顯微鏡與望遠鏡都是兩組透鏡的接力，前者放大近物、後者放大遠物的角大小。
Thin-lens imaging follows the reciprocal relation among object distance, image distance and focal length, with the sign of magnification indicating upright or inverted and its magnitude enlarged or reduced; microscopes and telescopes are both two-lens relays, the former magnifying a near object and the latter the angular size of a distant one.

波動光學的核心是相位：雙縫干涉亮紋出現在光程差為波長整數倍處，單縫繞射極小出現在孔寬方向的光程差為波長整數倍處，薄膜干涉還須計入反射時的半波相位改變；條紋位置因此是精密量測波長與厚度的尺。
The heart of wave optics is phase: double-slit bright fringes occur where path difference is a whole number of wavelengths, single-slit minima where the path difference across the aperture is a whole number of wavelengths, and thin-film interference must also count the half-wavelength phase change on reflection; fringe positions thus become precision rulers for wavelength and thickness.

偏振顯示光是橫波：自然光通過理想偏振片後強度減半，兩片偏振片夾角決定透射強度，第三片斜插在交叉偏振片之間反而能讓部分光通過，因為它逐次投影改變了偏振方向；液晶顯示與應力光彈分析都依賴偏振調制。
Polarization shows light is a transverse wave: unpolarised light loses half its intensity through an ideal polariser, the angle between two polarisers sets transmitted intensity, and a third polariser inserted diagonally between crossed ones lets some light through by successively projecting and rotating the polarization direction; liquid-crystal displays and photoelastic stress analysis both rely on polarization modulation.

現代物理由三個裂縫開啟：黑體輻射迫使普朗克引入能量量子，光電效應迫使愛因斯坦把量子歸於光本身，原子光譜的離散譜線迫使玻爾量子化角動量；德布羅意再把波長賦予物質粒子，為波動力學鋪路。
Modern physics opened through three cracks: blackbody radiation forced Planck to introduce energy quanta, the photoelectric effect forced Einstein to attribute the quantum to light itself, and discrete atomic spectral lines forced Bohr to quantise angular momentum; de Broglie then assigned a wavelength to matter particles, paving the way for wave mechanics.

玻爾模型成功給出氫原子能級與里德伯公式，卻無法處理多電子原子與譜線強度，顯示它只是過渡理論；學習它的價值在於看清量子化假設如何被光譜數據逼出來，以及舊理論在何處必然讓位於量子力學。
The Bohr model successfully yields hydrogen energy levels and the Rydberg formula yet cannot handle multi-electron atoms or line intensities, showing it is a transitional theory; its value in study lies in seeing how quantisation was forced by spectral data and where the old theory must give way to quantum mechanics.

```mermaid
flowchart LR
    A[Incident light] --> B{Interface}
    B -->|reflection| C[Angle preserved]
    B -->|refraction| D[Snell law]
    D --> E{Beyond critical angle}
    E -->|yes| F[Total internal reflection]
    E -->|no| G[Transmitted ray]
    F --> H[Optical fibre]
    A --> I[Double slit]
    I --> J[Interference fringes]
    A --> K[Polariser]
    K --> L[Malus law]
```


## 十道詳解 Ten Worked Solutions

### 詳解 1：高斯定律與平方反比 Solution 1: Gauss's Law and the Inverse Square

設點電荷 $Q$ 位於球心，半徑 $r$ 球面上電場大小恒為 $kQ/r^2$ 且處處沿法線，通量等於場強乘面積 $4\pi r^2$，$r^2$ 精確相消而得 $Q/\varepsilon_0$；若力律改為 $1/r^3$，通量將隨 $1/r$ 衰減，不再只由包圍電荷決定。
Place point charge $Q$ at the centre of a sphere of radius $r$; the field magnitude on the surface is constantly $kQ/r^2$ and everywhere normal, so flux equals field times area $4\pi r^2$, the $r^2$ cancels exactly giving $Q/\varepsilon_0$; if the force law were $1/r^3$, flux would decay as $1/r$ and no longer be fixed by enclosed charge alone.

數值檢查：$Q=2.0\,\mu\text{C}$ 時通量為 $2.0\times10^{-6}/8.85\times10^{-12}\approx2.26\times10^{5}\ \text{N·m}^2/\text{C}$，與所選球半徑無關；這也說明通量是源的量度，而場強是局地量度，兩者不可混淆。
Numerical check: for $Q=2.0\,\mu\text{C}$ the flux is $2.0\times10^{-6}/8.85\times10^{-12}\approx2.26\times10^{5}\ \text{N·m}^2/\text{C}$, independent of the chosen sphere radius; flux measures the source while field strength measures the local condition, and the two must not be confused.

### 詳解 2：平行板電容推導 Solution 2: Deriving Parallel-Plate Capacitance

兩板面積 $A$、間距 $d$、帶電 $\pm Q$，忽略邊緣時板間電場為 $\sigma/\varepsilon_0=Q/(\varepsilon_0A)$，電勢差為場強乘間距 $Qd/(\varepsilon_0A)$，於是電容 $C=Q/V=\varepsilon_0A/d$；邊緣效應在間距與板尺寸可比時使實際電容略大於此值。
For plates of area $A$, separation $d$ and charges $\pm Q$, neglecting edges the field between them is $\sigma/\varepsilon_0=Q/(\varepsilon_0A)$ and the potential difference is field times separation, $Qd/(\varepsilon_0A)$, so capacitance $C=Q/V=\varepsilon_0A/d$; edge effects make the actual capacitance slightly larger when separation is comparable to plate size.

數值例子：$A=0.010\ \text{m}^2$、$d=1.0\ \text{mm}$ 時 $C=8.85\times10^{-12}\times0.010/0.0010=8.85\times10^{-11}\ \text{F}$，約八十九皮法；充至十二伏特儲能 $\tfrac12CV^2\approx6.4\times10^{-9}\ \text{J}$，顯示空氣平行板電容的儲能密度很低。
Numerical example: with $A=0.010\ \text{m}^2$ and $d=1.0\ \text{mm}$, $C=8.85\times10^{-12}\times0.010/0.0010=8.85\times10^{-11}\ \text{F}$, about eighty-nine picofarads; charged to twelve volts it stores $\tfrac12CV^2\approx6.4\times10^{-9}\ \text{J}$, showing the low energy density of an air parallel-plate capacitor.

### 詳解 3：安培定律的矛盾與修復 Solution 3: The Contradiction in Ampère's Law and Its Repair

充電電容器的導線有傳導電流 $I$，取環繞導線的安培迴路，選平面截面得穿過電流 $I$，選穿過電容器間隙的曲面得零，同一迴路環流卻只有一個值，原版安培定律因此自相矛盾。
A charging capacitor's wire carries conduction current $I$; for an Amperian loop around the wire, a flat surface gives enclosed current $I$ while a surface bulging through the capacitor gap gives zero, yet the loop circulation has only one value, so the original Ampère law contradicts itself.

麥克斯韋加入位移電流 $\varepsilon_0\,d\Phi_E/dt$ 後，間隙中變化電場恰好補上 $I$：板間電場為 $Q/(\varepsilon_0A)$，電通量變化率乘 $\varepsilon_0$ 等於 $dQ/dt=I$，兩種曲面結果一致，電荷守恆亦同時成立。
After Maxwell added displacement current $\varepsilon_0\,d\Phi_E/dt$, the changing field in the gap supplies exactly $I$: the field between plates is $Q/(\varepsilon_0A)$, so $\varepsilon_0$ times the rate of change of electric flux equals $dQ/dt=I$, both surfaces agree, and charge conservation holds simultaneously.

### 詳解 4：螺線管磁場 Solution 4: The Solenoid Field

理想螺線管每單位長度 $n$ 匝、電流 $I$，取一邊在管內、一邊在管外的矩形安培迴路，管外場近乎為零、與軸垂直的兩邊貢獻相消，只剩管內邊 $B\ell=\mu_0(n\ell)I$，故 $B=\mu_0nI$ 且與位置無關。
For an ideal solenoid with $n$ turns per unit length carrying current $I$, take a rectangular Amperian loop with one side inside and one outside; the outside field is nearly zero and the perpendicular sides cancel, leaving $B\ell=\mu_0(n\ell)I$, hence $B=\mu_0nI$ independent of position.

數值例子：$n=1000\ \text{m}^{-1}$、$I=2.0\ \text{A}$ 時 $B=4\pi\times10^{-7}\times1000\times2.0\approx2.5\times10^{-3}\ \text{T}$，約為地磁場的五十倍；有限長螺線管在端部場強約降至中央一半，精密磁體須用亥姆霍茲線圈或超導線圈修正。
Numerical example: with $n=1000\ \text{m}^{-1}$ and $I=2.0\ \text{A}$, $B=4\pi\times10^{-7}\times1000\times2.0\approx2.5\times10^{-3}\ \text{T}$, about fifty times Earth's field; a finite solenoid's field falls to roughly half the central value at its ends, so precision magnets use Helmholtz or superconducting coils for correction.

### 詳解 5：楞次定律與能量守恆 Solution 5: Lenz's Law and Energy Conservation

假設感應電流方向反轉，使其磁場增強原磁通量的變化，則磁通量變化率更大、感應電動勢更大、電流再更大，形成無源自激增長，同時電阻持續發熱，能量憑空產生，違反能量守恆。
Suppose the induced current reversed so its field reinforced the change in original flux; the flux change rate would grow, the induced electromotive force would grow, the current would grow further in sourceless self-excitation, while the resistor kept heating, creating energy from nothing and violating conservation.

正確方向使外力必須作功：磁鐵以速度推入線圈時感應電流產生斥力，推入功等於電路焦耳熱與場能變化之和；負號因此不是約定俗成，而是能量帳的必然結果。
The correct direction forces the external agent to do work: as a magnet is pushed into a coil the induced current produces repulsion, and the pushing work equals Joule heat plus change in field energy; the negative sign is therefore not a convention but a necessity of the energy ledger.

數值例子：線圈磁通量在 $0.10\ \text{s}$ 內由 $0.020\ \text{Wb}$ 增至 $0.050\ \text{Wb}$，平均感應電動勢大小為 $0.030/0.10=0.30\ \text{V}$；若迴路電阻為 $3.0\ \Omega$，平均電流約 $0.10\ \text{A}$，方向使自身磁場指向原磁場的反方向。
Numerical example: if coil flux rises from $0.020\ \text{Wb}$ to $0.050\ \text{Wb}$ in $0.10\ \text{s}$, the average induced electromotive force is $0.030/0.10=0.30\ \text{V}$; with loop resistance $3.0\ \Omega$ the average current is about $0.10\ \text{A}$, directed so its own field points opposite the original field.


### 詳解 6：位移電流的數值 Solution 6: A Numerical Displacement Current

平行板電容器面積 $0.010\ \text{m}^2$、間距 $1.0\ \text{mm}$，電壓以每秒一千伏特速率上升；電容約八十九皮法，位移電流等於電容乘電壓變化率，即 $8.85\times10^{-11}\times1000\approx8.9\times10^{-8}\ \text{A}$，與導線傳導電流相等。
A parallel-plate capacitor of area $0.010\ \text{m}^2$ and separation $1.0\ \text{mm}$ has voltage rising at one thousand volts per second; its capacitance is about eighty-nine picofarads, so displacement current equals capacitance times voltage rate, $8.85\times10^{-11}\times1000\approx8.9\times10^{-8}\ \text{A}$, equal to the conduction current in the wires.

這個數值雖小，概念卻重大：間隙中沒有電荷跨越，磁場卻與導線周圍連續銜接；高頻電路中電壓變化率大得多，寄生電容的位移電流成為串擾與輻射的主要來源。
The value is small but the concept is major: no charge crosses the gap, yet the magnetic field joins continuously to that around the wires; in high-frequency circuits voltage rates are far larger, and displacement current through parasitic capacitance becomes a main source of crosstalk and radiation.

### 詳解 7：偶極輻射圖樣 Solution 7: The Dipole Radiation Pattern

振盪電偶極子的輻射電場正比於加速度的橫向分量，沿振盪軸方向橫向分量為零、垂直方向最大，故功率角分布正比於 $\sin^2\theta$，呈甜甜圈形；總平均功率正比於偶極矩平方與角頻率四次方。
The radiation field of an oscillating electric dipole is proportional to the transverse component of acceleration, which vanishes along the oscillation axis and is maximal perpendicular to it, so the power pattern is proportional to $\sin^2\theta$ in a doughnut shape; total average power is proportional to dipole moment squared and the fourth power of angular frequency.

四次方依賴解釋了為何高頻天線輻射效率高、為何藍光散射遠強於紅光：頻率加倍使輻射功率增至十六倍；瑞利散射的天空藍正是分子偶極輻射四次方律的日常證據。
The fourth-power dependence explains why high-frequency antennas radiate efficiently and why blue light scatters far more strongly than red: doubling frequency multiplies radiated power by sixteen; the blue of Rayleigh-scattered sky is everyday evidence of the fourth-power law for molecular dipole radiation.

### 詳解 8：平面波的 $E=cB$ Solution 8: Why $E=cB$ in a Plane Wave

真空無源區法拉第定律的微分形式把電場旋度與磁場時間變化率相連，平面波中空間變化率帶出波數 $k$、時間變化率帶出角頻率 $\omega$，比較大小得 $kE=\omega B$，而 $\omega/k=c$，故 $E=cB$。
In source-free vacuum the differential form of Faraday's law links the curl of the electric field to the time rate of change of the magnetic field; for a plane wave spatial variation brings in wavenumber $k$ and time variation brings in angular frequency $\omega$, comparing magnitudes gives $kE=\omega B$, and since $\omega/k=c$, it follows that $E=cB$.

數值例子：電場振幅 $300\ \text{V/m}$ 的波，磁場振幅為 $300/(3.00\times10^8)=1.00\times10^{-6}\ \text{T}$；平均強度為 $\tfrac12\varepsilon_0cE_0^2\approx1.2\times10^{2}\ \text{W/m}^2$，磁場雖小，能量卻與電場平分。
Numerical example: a wave with electric amplitude $300\ \text{V/m}$ has magnetic amplitude $300/(3.00\times10^8)=1.00\times10^{-6}\ \text{T}$; its average intensity is $\tfrac12\varepsilon_0cE_0^2\approx1.2\times10^{2}\ \text{W/m}^2$, and although the magnetic field is small in tesla, it carries half the energy.

### 詳解 9：馬呂斯定律 Solution 9: Malus's Law

線偏振光電場振幅 $E_0$ 入射偏振片，只有沿透射軸的分量 $E_0\cos\theta$ 通過，強度正比於振幅平方，故透射強度 $I=I_0\cos^2\theta$；自然光可看成所有偏振方向平均，$\cos^2\theta$ 平均為二分之一，透射強度減半。
Linearly polarised light of amplitude $E_0$ incident on a polariser transmits only the component $E_0\cos\theta$ along the transmission axis, and intensity is proportional to amplitude squared, so transmitted intensity is $I=I_0\cos^2\theta$; unpolarised light averages over all directions, the average of $\cos^2\theta$ is one half, and intensity is halved.

數值例子：入射強度 $80\ \text{W/m}^2$、夾角六十度時透射為 $80\times\cos^2 60^\circ=80\times0.25=20\ \text{W/m}^2$；夾角九十度理想全消光，實際偏振片的消光比受材料吸收與散射限制。
Numerical example: incident intensity $80\ \text{W/m}^2$ at sixty degrees transmits $80\times\cos^2 60^\circ=80\times0.25=20\ \text{W/m}^2$; at ninety degrees extinction is ideally complete, while a real polariser's extinction ratio is limited by material absorption and scattering.

### 詳解 10：光電效應與截止電壓 Solution 10: Photoelectric Effect and Stopping Potential

金屬功函數 $\phi=2.30\ \text{eV}$，以波長 $400\ \text{nm}$ 光照射，光子能量為 $hc/\lambda=1240/400\approx3.10\ \text{eV}$，最大動能為 $3.10-2.30=0.80\ \text{eV}$，截止電壓因此為 $0.80\ \text{V}$，與光強無關。
For a metal of work function $\phi=2.30\ \text{eV}$ illuminated at wavelength $400\ \text{nm}$, photon energy is $hc/\lambda=1240/400\approx3.10\ \text{eV}$, maximum kinetic energy is $3.10-2.30=0.80\ \text{eV}$, and stopping potential is therefore $0.80\ \text{V}$, independent of intensity.

閾波長為 $1240/2.30\approx539\ \text{nm}$，波長更長的光子能量不足，再亮也無光電子；增強光強只增加每秒光子數與光電流，這正是經典波動圖像預測失敗、光子圖像成功之處。
The threshold wavelength is $1240/2.30\approx539\ \text{nm}$; longer-wavelength photons lack the energy and produce no photoelectrons however bright the light, while raising intensity only increases photon rate and photocurrent, exactly where the classical wave picture fails and the photon picture succeeds.

## 綜合應用：由場到器件 Synthesis: From Fields to Devices

把本課程的器件排成一條鏈便能看清統一性：電容器靠電場儲能，電感靠磁場儲能，變壓器靠變化磁通耦合兩迴路，天線把電路振盪轉成自由電磁波，光纖以全內反射引導波，太陽能電池則以光子能量跨越能隙產生電流。
Arranging this course's devices in a chain reveals the unity: a capacitor stores energy in an electric field, an inductor in a magnetic field, a transformer couples two circuits through changing flux, an antenna converts circuit oscillation into free electromagnetic waves, a fibre guides waves by total internal reflection, and a solar cell uses photon energy to cross a band gap and produce current.

考試與工程的共同紀律是先寫守恆與對稱，再寫公式：電荷守恆管節點，能量守恆管迴路與楞次方向，動量守恆管輻射壓力，對稱性決定能否用高斯或安培捷徑；公式記錯可由量綱與極限情形檢查挽回。
The common discipline of examinations and engineering is to write conservation and symmetry before formulae: charge conservation governs junctions, energy conservation governs loops and Lenz direction, momentum conservation governs radiation pressure, and symmetry decides whether Gauss or Ampère shortcuts apply; a misremembered formula can be caught by dimensional and limiting-case checks.

學習建議是每章親手推導一次關鍵結果——平行板電容、螺線管磁場、RC 指數、平面波 $E=cB$、光電方程——並各配一個數值例子；能推導加能估算，才算把公式變成自己的工具，而非考前借來的符號。
The study advice is to derive each key result by hand once per chapter — parallel-plate capacitance, solenoid field, the RC exponential, plane-wave $E=cB$, and the photoelectric equation — each with a numerical example; derivation plus estimation is what turns formulae into one's own tools rather than symbols borrowed before an examination.

## References

- Coulomb (1785), Premier mémoire sur l'électricité et le magnétisme, Histoire de l'Académie Royale des Sciences.
- Young (1804), Experiments and calculations relative to physical optics, Philosophical Transactions of the Royal Society.
- Malus (1809), Sur une propriété de la lumière réfléchie, Mémoires de la Société d'Arcueil.
- Ampère (1827), Mémoire sur la théorie mathématique des phénomènes électro-dynamiques, Mémoires de l'Académie Royale des Sciences.
- Faraday (1832), Experimental researches in electricity, Philosophical Transactions of the Royal Society.
- Maxwell (1865), A dynamical theory of the electromagnetic field, Philosophical Transactions of the Royal Society.
- Hertz (1888), Ueber die Ausbreitungsgeschwindigkeit der electrodynamischen Wirkungen, Annalen der Physik.
- Planck (1901), Ueber das Gesetz der Energieverteilung im Normalspectrum, Annalen der Physik.
- Einstein (1905), Ueber einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt, Annalen der Physik.
- Bohr (1913), On the constitution of atoms and molecules, Philosophical Magazine.
- Young, H. D. and Freedman, R. A., University Physics with Modern Physics, Pearson.
- Griffiths, D. J., Introduction to Electrodynamics, Cambridge University Press.

