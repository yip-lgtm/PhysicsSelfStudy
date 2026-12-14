# PHYS 1314 — Honors General Physics II

> Phase 1 BSc Foundation | HKUST PHYS 1314 | Rigorous electromagnetism, optics and modern physics, smaller class
> Bilingual 深度自學檔案 · 中英對照

本課程是榮譽版普通物理第二部分，核心不是背誦更多公式，而是把電場、磁場、電路、電磁波、光學與近代物理連成一條邏輯鏈：電荷與電流產生場，場攜帶能量與動量，隨時間變化的場互相耦合並以光速傳播，而光與物質的相互作用最終迫使我們引入相對論與量子概念。學生應能由對稱性選擇高斯面或安培環路，能寫出邊界條件，能區分近場與輻射場，並能判斷一個經典模型在甚麼尺度失效。所有計算均使用國際單位制，常用常數取 $c=2.998\times10^8\ \mathrm{m\,s^{-1}}$、$\varepsilon_0=8.854\times10^{-12}\ \mathrm{C^2\,N^{-1}\,m^{-2}}$、$\mu_0\approx4\pi\times10^{-7}\ \mathrm{H\,m^{-1}}$、$e=1.602\times10^{-19}\ \mathrm{C}$ 與 $h=6.626\times10^{-34}\ \mathrm{J\,s}$。

This course is the honors version of the second part of general physics. Its core is not memorizing more formulae, but connecting electric fields, magnetic fields, circuits, electromagnetic waves, optics, and modern physics into one logical chain: charges and currents produce fields, fields carry energy and momentum, time-varying fields couple to each other and propagate at the speed of light, and the interaction of light with matter ultimately forces us to introduce relativity and quantum concepts. Students should be able to choose a Gaussian surface or an Amperian loop from symmetry, write down boundary conditions, distinguish near fields from radiation fields, and judge at what scale a classical model fails. All calculations use SI units, with $c=2.998\times10^8\ \mathrm{m\,s^{-1}}$, $\varepsilon_0=8.854\times10^{-12}\ \mathrm{C^2\,N^{-1}\,m^{-2}}$, $\mu_0\approx4\pi\times10^{-7}\ \mathrm{H\,m^{-1}}$, $e=1.602\times10^{-19}\ \mathrm{C}$, and $h=6.626\times10^{-34}\ \mathrm{J\,s}$.

學習方法上，每個主題都應走完四步：先用一句話說清物理圖像，再寫控制方程與適用條件，接着用對稱性或量綱簡化問題，最後檢查極限情況與數量級。例如討論電容器時，圖像不是「兩塊金屬板」，而是「被束縛電荷與自由電荷共同決定的場與能量儲存」；討論雙縫時，圖像不是「光是波所以有條紋」，而是「兩條路徑的相位差決定機率幅如何相加」。這種習慣能避免把公式當作互不相干的配方，也能讓你在面對陌生裝置時先問源、場、邊界與能量流向何處。

As a study method, every topic should pass through four steps: first state the physical picture in one sentence, then write the governing equations and their conditions of validity, next simplify the problem using symmetry or dimensional analysis, and finally check limiting cases and orders of magnitude. For a capacitor, for example, the picture is not merely "two metal plates" but "a field and stored energy determined jointly by bound and free charges"; for a double slit, the picture is not merely "light is a wave so there are fringes" but "the phase difference between two paths determines how amplitudes add." This habit prevents formulae from becoming unrelated recipes and trains you, when facing an unfamiliar device, to ask first where the sources, fields, boundaries, and energy flow are.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 核心關係 Core relation | 物理意義 Physical meaning |
|---|---|---|---|
| 電場 | Electric field | $\vec F=q\vec E$ | 單位正電荷所受的力 |
| 磁場 | Magnetic field | $\vec F=q\vec v\times\vec B$ | 只對運動電荷施力且不做功 |
| 電勢 | Electric potential | $\Delta V=-\int\vec E\cdot d\vec l$ | 單位電荷的電勢能差 |
| 電通量 | Electric flux | $\Phi_E=\oint\vec E\cdot d\vec A$ | 穿過閉合面的場線淨數目 |
| 高斯定律 | Gauss's law | $\oint\vec E\cdot d\vec A=Q_{\rm enc}/\varepsilon_0$ | 電荷是電場的源 |
| 電容 | Capacitance | $C=Q/V$ | 儲存電荷與能量的能力 |
| 介電質 | Dielectric | $\vec D=\varepsilon_0\vec E+\vec P$ | 極化產生束縛電荷 |
| 電流密度 | Current density | $\vec J=nq\vec v_d$ | 單位面積的電荷流 |
| 電阻率 | Resistivity | $\vec E=\rho\vec J$ | 材料阻礙電流的程度 |
| 基爾霍夫定律 | Kirchhoff's rules | $\sum I=0,\ \sum\Delta V=0$ | 電荷與能量守恆 |
| RC 時間常數 | RC time constant | $\tau=RC$ | 充放電的特徵時間 |
| 磁通量 | Magnetic flux | $\Phi_B=\int\vec B\cdot d\vec A$ | 穿過迴路的磁場 |
| 法拉第定律 | Faraday's law | $\mathcal E=-d\Phi_B/dt$ | 變磁通產生電動勢 |
| 電感 | Inductance | $\mathcal E=-L\,dI/dt$ | 電流變化受到的慣性 |
| 位移電流 | Displacement current | $\varepsilon_0\,d\Phi_E/dt$ | 變電場等效於電流源 |
| 坡印廷向量 | Poynting vector | $\vec S=\vec E\times\vec B/\mu_0$ | 電磁能流密度 |
| 平面波 | Plane wave | $E=E_0\cos(kz-\omega t)$ | 等相位面為平面的波 |
| 折射率 | Refractive index | $n=c/v$ | 介質中相速度的減慢 |
| 干涉 | Interference | $\delta=d\sin\theta$ | 路徑差決定相長或相消 |
| 繞射 | Diffraction | $a\sin\theta=m\lambda$ | 有限孔徑造成的展寬 |
| 光柵 | Diffraction grating | $d\sin\theta=m\lambda$ | 多縫產生尖銳主極大 |
| 偏振 | Polarization | $I=I_0\cos^2\theta$ | 電場振動方向的選擇 |
| 勞侖茲因子 | Lorentz factor | $\gamma=1/\sqrt{1-v^2/c^2}$ | 相對論效應的強弱 |
| 時間膨脹 | Time dilation | $\Delta t=\gamma\Delta\tau$ | 運動鐘相對實驗室變慢 |
| 長度收縮 | Length contraction | $L=L_0/\gamma$ | 運動物體沿運動方向縮短 |
| 光電效應 | Photoelectric effect | $K_{\max}=hf-\phi$ | 光子能量決定電子動能 |
| 康普頓散射 | Compton scattering | $\Delta\lambda=\lambda_C(1-\cos\theta)$ | 光子與電子彈性碰撞 |
| 德布羅意波長 | de Broglie wavelength | $\lambda=h/p$ | 物質波的空間尺度 |
| 不確定性原理 | Uncertainty principle | $\Delta x\,\Delta p\ge\hbar/2$ | 共軛量不能同時任意精確 |
| 規範自由度 | Gauge freedom | $\vec A\to\vec A+\nabla\chi$ | 勢的描述不唯一而場唯一 |
| 輻射功率 | Radiated power | $P=q^2a^2/(6\pi\varepsilon_0c^3)$ | 加速電荷輻射能量 |
| 等離子體頻率 | Plasma frequency | $\omega_p=\sqrt{ne^2/(\varepsilon_0m)}$ | 截止頻率以下波被反射 |

表格中的每一行都應能展開成一段推導或一個可檢驗的預言，否則只是詞彙表。以位移電流為例，它不是為了修補公式而虛構的名詞，而是電荷守恆與安培定律一致性的必然要求：充電電容器兩極板之間沒有傳導電流，但磁場仍然存在，變化的電通量正好補上缺口。以德布羅意波長為例，它把動量與空間周期連起來，解釋了為何電子在晶體中會出現繞射圖樣，也說明宏觀物體的波長小得無法觀測。把概念表當作檢查清單，逐行追問「源是甚麼、量綱是甚麼、極限是甚麼」，比反覆閱讀定義有效得多。

Every row of the table should be expandable into a derivation or a testable prediction; otherwise it is only a vocabulary list. Displacement current, for example, is not a term invented to patch a formula, but a necessary requirement for consistency between charge conservation and Ampère's law: between the plates of a charging capacitor there is no conduction current, yet a magnetic field still exists, and the changing electric flux exactly fills the gap. The de Broglie wavelength connects momentum with a spatial period, explaining why electrons produce diffraction patterns in crystals and why the wavelengths of macroscopic objects are far too small to observe. Using the concept table as a checklist and asking of each row "what is the source, what are the dimensions, and what is the limit" is far more effective than rereading definitions.

```mermaid
mindmap
  root((PHYS 1314 Honors))
    Electrostatics
      Gauss law
      Potential
      Capacitance
    Circuits
      Kirchhoff
      RC and RL
      Resonance
    Magnetism
      Lorentz force
      Faraday law
      Inductance
    EM waves
      Maxwell equations
      Poynting vector
      Radiation
    Optics
      Interference
      Diffraction
      Polarization
    Modern
      Relativity
      Photons
      Matter waves
```

## 核心方程 Core Equations

麥克斯韋方程組的微分形式把四條經驗定律寫成場在每一點的局部關係。第一條說電荷是電場散度的源，第二條說磁場沒有單極源，第三條說變化的磁場產生旋轉的電場，第四條說電流與變化的電場共同產生旋轉的磁場。積分形式適合利用對稱性求場，微分形式適合推導波方程、邊界條件與能量守恆，兩者是同一物理內容在不同數學語言下的表達。注意第四條中的位移電流項由麥克斯韋加入，它使方程組在真空中自洽地預言電磁波。

The differential form of Maxwell's equations writes four empirical laws as local relations for the fields at each point. The first says charge is the source of the divergence of the electric field, the second says the magnetic field has no monopole source, the third says a changing magnetic field produces a curling electric field, and the fourth says current together with a changing electric field produces a curling magnetic field. The integral form is suited to finding fields by symmetry, while the differential form is suited to deriving the wave equation, boundary conditions, and energy conservation; the two are the same physical content in different mathematical languages. Note that the displacement-current term in the fourth equation was added by Maxwell, and it makes the equations self-consistently predict electromagnetic waves in vacuum.

$$\nabla\cdot\vec E=\frac{\rho}{\varepsilon_0},\qquad \nabla\cdot\vec B=0$$

$$\nabla\times\vec E=-\frac{\partial\vec B}{\partial t},\qquad \nabla\times\vec B=\mu_0\vec J+\mu_0\varepsilon_0\frac{\partial\vec E}{\partial t}$$

$$\vec F=q\left(\vec E+\vec v\times\vec B\right),\qquad u=\frac{\varepsilon_0E^2}{2}+\frac{B^2}{2\mu_0},\qquad \vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

在無源真空中對法拉第定律取旋度，並利用恆等式 $\nabla\times(\nabla\times\vec E)=\nabla(\nabla\cdot\vec E)-\nabla^2\vec E$ 與 $\nabla\cdot\vec E=0$，可得電場滿足波方程，波速恰為 $1/\sqrt{\varepsilon_0\mu_0}$。這個數值與實測光速一致，是十九世紀物理學最深刻的統一之一：光不再是獨立的現象，而是電磁場的一種傳播模式。推導同時顯示電場與磁場互相維持，任何一個場的空間變化都與另一個場的時間變化綁在一起，因此真空波必然是橫波且兩場同相。

In source-free vacuum, taking the curl of Faraday's law and using the identity $\nabla\times(\nabla\times\vec E)=\nabla(\nabla\cdot\vec E)-\nabla^2\vec E$ together with $\nabla\cdot\vec E=0$ shows that the electric field satisfies a wave equation whose speed is exactly $1/\sqrt{\varepsilon_0\mu_0}$. That this number agrees with the measured speed of light is one of the deepest unifications in nineteenth-century physics: light is no longer an independent phenomenon but one propagating mode of the electromagnetic field. The derivation also shows that the electric and magnetic fields sustain each other, with the spatial variation of either field tied to the time variation of the other, so a vacuum wave must be transverse with the two fields in phase.

$$\nabla^2\vec E-\frac{1}{c^2}\frac{\partial^2\vec E}{\partial t^2}=0,\qquad c=\frac{1}{\sqrt{\varepsilon_0\mu_0}}$$


## 五個核心心智模型 Five Core Mental Models

### 心智模型一：場是實在的能量與動量載體

第一個心智模型是把場看作實在的物理系統，而非計算力的數學工具。電荷在某處產生場，場以有限速度傳播到遠處，遠處電荷感受到的是它所在位置的場，而不是瞬時作用的遙遠電荷。場的能量密度由電場與磁場的平方決定，能流由坡印廷向量給出，因此一個正在放電的電容器、一個傳輸功率的同軸電纜、以及一束激光，都可以用同一套能量帳本描述。這個圖像解釋了輻射壓、光的動量以及電磁波能在真空中傳播的原因，也為相對論中「沒有超距作用」埋下伏筆。

The first mental model treats the field as a real physical system rather than a mathematical tool for computing forces. A charge produces a field somewhere, the field propagates to a distant place at finite speed, and a distant charge responds to the field at its own location rather than to a remote charge acting instantaneously. The field energy density is determined by the squares of the electric and magnetic fields and the energy flux is given by the Poynting vector, so a discharging capacitor, a coaxial cable transmitting power, and a laser beam can all be described with the same energy ledger. This picture explains radiation pressure, the momentum of light, and why electromagnetic waves can travel through vacuum, and it prepares the ground for the relativistic rejection of action at a distance.

實際解題時，場圖像要求你先畫出場線或等勢面，標明對稱性，再決定用高斯定律、疊加積分還是邊界條件。導體在靜電平衡時內部電場為零、表面是等勢面、電場垂直於表面，這三句話其實是同一平衡條件的不同側面。若把外場突然改變，導體中的自由電荷會重新分佈直至內部場再次抵消，這個弛豫過程在金屬中極快，在半導體或電解質中則慢得多，時間尺度本身就是材料性質的資訊。

In actual problem solving, the field picture requires you to sketch field lines or equipotential surfaces first, mark the symmetry, and then decide whether to use Gauss's law, a superposition integral, or boundary conditions. For a conductor in electrostatic equilibrium, the statements that the interior field vanishes, the surface is an equipotential, and the field is normal to the surface are three facets of one equilibrium condition. If the external field suddenly changes, free charges in the conductor redistribute until the interior field cancels again; this relaxation is extremely fast in a metal but much slower in a semiconductor or electrolyte, and the time scale itself is information about the material.

### 心智模型二：勢與規範——描述可以冗餘，物理必須唯一

第二個心智模型是勢與規範自由度。因為磁場散度為零，可以寫 $\vec B=\nabla\times\vec A$；再代入法拉第定律可得電場由標量勢與矢量勢的時間變化共同決定。勢並不唯一：對任意標量函數 $\chi$ 作規範變換，電場與磁場保持不變。這種冗餘不是缺陷，而是選擇方便描述的自由，例如庫侖規範讓標量勢滿足泊松方程，勞侖茲規範（Lorenz gauge，注意拼寫源於 Ludvig Lorenz 而非 Hendrik Lorentz）讓四個勢分量各自滿足波方程。到了量子力學，規範相位更成為可觀測的干涉效應的來源。

The second mental model is potentials and gauge freedom. Because the magnetic field is divergence-free, we can write $\vec B=\nabla\times\vec A$; substituting into Faraday's law then shows that the electric field is determined jointly by the scalar potential and the time variation of the vector potential. The potentials are not unique: under a gauge transformation with an arbitrary scalar function $\chi$, the electric and magnetic fields remain unchanged. This redundancy is not a defect but the freedom to choose a convenient description; the Coulomb gauge makes the scalar potential satisfy Poisson's equation, while the Lorenz gauge (note the spelling, from Ludvig Lorenz rather than Hendrik Lorentz) makes each of the four potential components satisfy a wave equation. In quantum mechanics, the gauge phase further becomes the source of observable interference effects.

$$\vec B=\nabla\times\vec A,\qquad \vec E=-\nabla V-\frac{\partial\vec A}{\partial t}$$

$$\vec A\to\vec A+\nabla\chi,\qquad V\to V-\frac{\partial\chi}{\partial t},\qquad \nabla\cdot\vec A+\frac{1}{c^2}\frac{\partial V}{\partial t}=0\ \text{(Lorenz gauge)}$$

理解規範的關鍵是分清「描述的自由」與「物理的自由」。改變規範不改變任何可測量的場、力或能量，正如改變坐標原點不改變兩點之間的距離；但若忘記同時變換所有相關量，就會得出錯誤結論。在電路理論中，接地點的選擇正是標量勢零點的選擇，電壓表永遠量的是兩點之差而非絕對電勢，這是規範思想在實驗室中最日常的體現。

The key to understanding gauge freedom is distinguishing freedom of description from freedom of physics. Changing the gauge changes no measurable field, force, or energy, just as shifting a coordinate origin does not change the distance between two points; but forgetting to transform all related quantities consistently leads to wrong conclusions. In circuit theory, the choice of ground point is exactly the choice of the zero of scalar potential, and a voltmeter always measures a difference between two points rather than an absolute potential, which is the most everyday laboratory expression of the gauge idea.

### 心智模型三：電路是場的集總近似

第三個心智模型是把電路看作電磁場在低頻、小尺寸極限下的集總近似。基爾霍夫電流定律來自電荷守恆，電壓定律來自法拉第定律在磁通可忽略或集中於電感元件時的簡化。當電路尺寸遠小於波長、且信號變化時間遠長於光穿越電路的時間時，電壓與電流可以定義在節點與支路上；反之，長傳輸線必須用分佈參數描述，電壓成為位置與時間的函數。這個模型解釋了為何同一條導線在直流下是等勢體，在微波頻率下卻表現出顯著的電感、電容與輻射損耗。

The third mental model views a circuit as the lumped approximation to electromagnetic fields in the low-frequency, small-size limit. Kirchhoff's current law comes from charge conservation, and the voltage law comes from Faraday's law when magnetic flux is negligible or concentrated in inductive elements. When the circuit size is much smaller than the wavelength and the signal variation time is much longer than the light-crossing time of the circuit, voltage and current can be defined at nodes and branches; otherwise, a long transmission line must be described with distributed parameters and voltage becomes a function of position and time. This model explains why the same wire is an equipotential at direct current yet shows significant inductance, capacitance, and radiation loss at microwave frequencies.

電阻、電容與電感分別對應能量耗散、電場儲能與磁場儲能。RC 電路的指數弛豫、RL 電路的電流建立、LC 電路的能量振盪與 RLC 共振，都是同一組微分方程在不同參數下的面貌。共振時電感與電容的電抗抵消，電流最大而品質因子決定峰的尖銳程度；這既是收音機選台的原理，也是精密測量中噪聲與帶寬權衡的根源。解題時先判斷哪種能量佔主導，往往比直接套公式更快看清行為。

Resistance, capacitance, and inductance correspond respectively to energy dissipation, electric-field energy storage, and magnetic-field energy storage. The exponential relaxation of an RC circuit, the current build-up of an RL circuit, the energy oscillation of an LC circuit, and RLC resonance are faces of the same differential equations under different parameters. At resonance the inductive and capacitive reactances cancel, the current is maximal, and the quality factor sets the sharpness of the peak; this is both the principle of radio tuning and the root of the noise-bandwidth trade-off in precision measurement. When solving problems, judging first which form of energy dominates often reveals the behavior faster than applying a formula directly.

```mermaid
flowchart TD
    A[Charge and current sources] --> B[Electric and magnetic fields]
    B --> C{Size much smaller than wavelength?}
    C -->|Yes| D[Lumped circuit: nodes and branches]
    C -->|No| E[Transmission line or full Maxwell solver]
    D --> F[Kirchhoff laws]
    F --> G[RC relaxation]
    F --> H[RL build-up]
    F --> I[RLC resonance]
    E --> J[Voltage as function of position and time]
```

### 心智模型四：波的相位決定干涉與繞射

第四個心智模型是以相位為核心理解光學。干涉與繞射本質上是同一件事：多條路徑或孔徑上無數子波的振幅按相位相加，強度取總振幅的平方。雙縫條紋間距由波長、縫距與屏距決定；單縫衍射的中央亮紋寬度由縫寬決定；光柵用許多縫把主極大壓得尖銳，從而獲得高光譜分辨本領。薄膜干涉還要計入反射時的半波相位突變，邁克爾遜干涉儀則把光程差轉換成可數的條紋移動，成為精密測長的工具。

The fourth mental model understands optics with phase at its center. Interference and diffraction are essentially the same thing: amplitudes from multiple paths, or from countless wavelets across an aperture, add according to their phases, and the intensity is the square of the total amplitude. Double-slit fringe spacing is set by wavelength, slit separation, and screen distance; the width of the central maximum in single-slit diffraction is set by the slit width; a grating uses many slits to sharpen the principal maxima and thereby achieve high spectral resolving power. Thin-film interference must also include the half-wave phase change on reflection, while the Michelson interferometer converts optical path difference into countable fringe shifts and becomes a tool for precision length measurement.

相位圖像還統一了幾何光學與波動光學：當孔徑遠大於波長時，繞射角極小，光線近似成立；當結構尺度接近波長時，必須回到波的疊加。折射率可以理解為介質中相速度的改變，色散則是折射率隨頻率變化，使棱鏡分光、透鏡出現色差。偏振進一步提醒我們光是橫波，電場方向的選擇會影響透過偏振片的強度，也影響反射光的偏振態，這在太陽眼鏡、液晶顯示與應力測量中都有直接應用。

The phase picture also unifies geometrical and wave optics: when an aperture is much larger than the wavelength, diffraction angles are tiny and the ray approximation holds; when structural scales approach the wavelength, one must return to wave superposition. Refractive index can be understood as a change of phase velocity in a medium, and dispersion is the variation of refractive index with frequency, which lets a prism split light and causes chromatic aberration in lenses. Polarization further reminds us that light is a transverse wave; the choice of electric-field direction affects the intensity transmitted through a polarizer and the polarization state of reflected light, with direct applications in sunglasses, liquid-crystal displays, and stress measurement.

### 心智模型五：相對論與量子是經典圖像的邊界

第五個心智模型是把相對論與量子力學看作經典電磁學在高速與微觀尺度下的邊界修正。麥克斯韋方程組在伽利略變換下不協變，卻在勞侖茲變換下保持形式不變；愛因斯坦把這一點提升為原理，得到時間膨脹、長度收縮與質能關係。另一方面，黑體輻射、光電效應與康普頓散射顯示電磁輻射的能量以光子為單位交換，電子繞射則顯示物質也具有波性。經典場論並未被推翻，而是在其適用範圍內成為更深理論的極限。

The fifth mental model views relativity and quantum mechanics as boundary corrections to classical electromagnetism at high speeds and microscopic scales. Maxwell's equations are not covariant under Galilean transformations but keep their form under Lorentz transformations; Einstein elevated this fact into a principle, obtaining time dilation, length contraction, and the mass-energy relation. On the other hand, blackbody radiation, the photoelectric effect, and Compton scattering show that electromagnetic energy is exchanged in units of photons, while electron diffraction shows that matter also has wave character. Classical field theory is not overthrown; within its domain it becomes the limit of a deeper theory.

在相對論電磁學中，電場與磁場不再是獨立的實體，而是同一電磁場張量在不同慣性系中的分量；一個參考系中的純電場，在另一個參考系中可以同時呈現電場與磁場。四維勢與四維電流把規範條件與電荷守恆寫成協變形式，輻射公式也推廣為相對論性的里納公式。理解這一點後，磁力可以被看作電力的相對論效應之一種表現，雖然完整的推導需要仔細處理電荷密度在勞侖茲收縮下的變化。

In relativistic electromagnetism, the electric and magnetic fields are no longer independent entities but components of a single electromagnetic field tensor in different inertial frames; a purely electric field in one frame can appear as both electric and magnetic fields in another. The four-potential and four-current write the gauge condition and charge conservation in covariant form, and the radiation formula generalizes to the relativistic Liénard formula. Once this is understood, magnetic force can be seen as one manifestation of relativistic effects on electric force, although a complete derivation must carefully handle how charge density changes under Lorentz contraction.

$$E^2-(pc)^2=(mc^2)^2,\qquad \gamma=\frac{1}{\sqrt{1-v^2/c^2}},\qquad \lambda=\frac{h}{p},\qquad K_{\max}=hf-\phi$$

```mermaid
sequenceDiagram
    participant S as Source charge
    participant F as Electromagnetic field
    participant D as Detector
    S->>F: Accelerate and emit disturbance
    F->>F: Propagate at speed c with phase delay
    F->>D: Arrive after r/c, exert Lorentz force
    D->>D: Record energy flux and momentum transfer
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：超距作用還是場的傳播

支持超距作用的最強論證來自牛頓引力的巨大成功與庫侖定律的簡潔：只要知道電荷的位置與大小，就能直接寫出力的大小與方向，無需引入看不見的介質。在靜電與穩恆電流問題中，這種算法與場的算法給出完全相同的答案，而且概念更節省。若世界在每一瞬間都由粒子位置完全決定，場似乎只是多餘的中介，奧卡姆剃刀似乎站在超距作用一邊。

The strongest argument for action at a distance comes from the enormous success of Newtonian gravity and the simplicity of Coulomb's law: knowing only the positions and magnitudes of charges, one can write the force directly without introducing an invisible medium. In electrostatic and steady-current problems, this method gives exactly the same answers as the field method with fewer concepts. If the world at each instant were completely determined by particle positions, the field would seem a superfluous intermediary, and Occam's razor would appear to favor action at a distance.

支持場的最強論證是有限傳播速度與能量局域性。加速電荷發出的輻射在源停止運動後仍繼續傳播並能加熱遠處吸收體，能量在途中必須有載體；赫茲實驗與後來的無線電技術直接證實電磁擾動以光速傳播。相對論更禁止瞬時作用，因為「同一瞬間」本身依參考系而異。現代物理因此把場視為基本實體，粒子之間的相互作用由場的局域耦合傳遞，這一立場在量子場論中得到進一步發展。

The strongest argument for fields is finite propagation speed and the locality of energy. Radiation emitted by an accelerated charge continues to travel after the source stops moving and can heat a distant absorber, so the energy in transit must have a carrier; Hertz's experiments and later radio technology directly confirmed that electromagnetic disturbances propagate at the speed of light. Relativity further forbids instantaneous action because "the same instant" itself depends on the reference frame. Modern physics therefore treats the field as fundamental, with interactions between particles mediated by local coupling to fields, a position developed further in quantum field theory.

### 根本分歧二：伽利略時空還是勞侖茲時空

支持伽利略變換的最強論證是日常經驗與牛頓力學的成功：在低速下速度簡單相加，時間被視為對所有觀察者相同，長度是絕對的。麥克斯韋方程組若要在伽利略時空中成立，就需要一個特殊的以太參考系，光速只在該系中各向同性。十九世紀許多物理學家正是沿這條路線尋找以太漂移，因為放棄絕對時間看似代價過高。

The strongest argument for Galilean transformations is everyday experience and the success of Newtonian mechanics: at low speeds velocities simply add, time is taken to be the same for all observers, and length is absolute. For Maxwell's equations to hold in Galilean spacetime, a special ether frame would be needed in which alone the speed of light is isotropic. Many nineteenth-century physicists searched for ether drift along exactly this line, because abandoning absolute time seemed too high a price.

支持勞侖茲時空的最強論證是實驗與理論的雙重一致：邁克爾遜-莫雷實驗未測到預期的以太漂移，後續更精密的實驗也未發現光速各向異性；而麥克斯韋方程組天然具有勞侖茲協變性，無需附加假設。愛因斯坦把光速不變與相對性原理並列為公設，推出的時間膨脹與長度收縮已在粒子壽命、原子鐘與衛星導航中反覆驗證。代價是放棄絕對同時性，收益是電磁學與力學在同一時空框架中統一。

The strongest argument for Lorentzian spacetime is the double agreement of experiment and theory: the Michelson-Morley experiment found no expected ether drift, later and more precise experiments found no anisotropy of the speed of light, and Maxwell's equations are naturally Lorentz covariant without extra hypotheses. Einstein placed the constancy of the speed of light alongside the relativity principle as postulates, and the resulting time dilation and length contraction have been repeatedly verified in particle lifetimes, atomic clocks, and satellite navigation. The price is abandoning absolute simultaneity; the gain is unifying electromagnetism and mechanics in one spacetime framework.

### 根本分歧三：經典連續場還是量子化輻射

支持經典連續場的最強論證是它在宏觀光學與工程中的驚人精度：干涉、繞射、偏振、天線輻射與電路行為都由經典麥克斯韋理論定量預言，激光的相干性也能用經典波描述到很高程度。若光只是粒子流，雙縫條紋與薄膜顏色便難以解釋；連續場圖像的成功說明它抓住了某種真實結構，而非僅是近似技巧。

The strongest argument for the classical continuous field is its astonishing accuracy in macroscopic optics and engineering: interference, diffraction, polarization, antenna radiation, and circuit behavior are all quantitatively predicted by classical Maxwell theory, and laser coherence can be described by classical waves to a high degree. If light were merely a stream of particles, double-slit fringes and thin-film colors would be hard to explain; the success of the continuous-field picture shows that it captures some real structure rather than being a mere approximation trick.

支持量子化輻射的最強論證來自能量交換的離散性：光電效應中電子最大動能只由頻率決定而與光強無關，康普頓散射中波長移動符合光子與電子彈性碰撞，黑體譜在高頻端的截止也要求能量量子。量子電動力學最終調和兩者：電磁場本身被量子化，光子是場的激發，經典波是大量光子相干疊加的極限。分歧的解決不是一方消滅另一方，而是劃清各自的適用範圍。

The strongest argument for quantized radiation comes from the discreteness of energy exchange: in the photoelectric effect the maximum electron kinetic energy depends only on frequency and not on intensity, the wavelength shift in Compton scattering matches elastic photon-electron collisions, and the high-frequency cutoff of the blackbody spectrum also requires energy quanta. Quantum electrodynamics finally reconciles the two: the electromagnetic field itself is quantized, photons are excitations of the field, and a classical wave is the limit of a coherent superposition of many photons. The resolution of the disagreement is not one side eliminating the other, but a clear delineation of each side's domain.

```mermaid
stateDiagram-v2
    [*] --> ClassicalField
    ClassicalField --> Relativity: Maxwell covariance demanded
    ClassicalField --> Quantum: Photoelectric and Compton data
    Relativity --> QuantumFieldTheory: Covariant quantization
    Quantum --> QuantumFieldTheory: Field excitations as photons
    QuantumFieldTheory --> [*]
```

## 十個深度問題 Ten Deep Questions

以下十個深度問題不是背誦題，而是要求把推導、數量級與物理圖像同時說清的檢查點。回答每一題時都應先寫假設與適用範圍，再給出關鍵方程，最後用一個極限或實驗後果檢驗結論。若只能寫出公式而說不出「為甚麼另一種寫法是錯的」，通常表示理解仍停留在配方層面。

The following ten deep questions are not recall questions but checkpoints requiring derivation, orders of magnitude, and physical picture to be stated together. In answering each, write the assumptions and domain of validity first, then the key equations, and finally test the conclusion with a limit or an experimental consequence. If you can only write a formula but cannot say why an alternative formulation is wrong, your understanding usually remains at the level of recipes.

1. 給定標量勢與矢量勢，如何導出電場與磁場，並證明規範變換不改變兩者？
2. 為甚麼勞侖茲規範能把勢的方程解耦成四個波方程，而庫侖規範在輻射問題中較不方便？
3. 加速電荷為何必然輻射？拉莫公式中功率與加速度平方成正比的物理來源是甚麼？
4. 電磁應力張量如何同時描述場的動量流與作用在物質上的力？
5. 等離子體中平面波的色散關係 $\omega^2=\omega_p^2+c^2k^2$ 如何導出，截止頻率的意義是甚麼？
6. 磁單極子至今未被發現，但狄拉克如何論證只要存在一個單極子，電荷就必須量子化？
7. 矩形諧振腔的模式頻率如何由邊界條件決定，為甚麼最低模式不能所有指標同時為零？
8. 為甚麼宏觀物理選用推遲勢而非超前勢，這與因果律和熱力學第二定律各有甚麼關係？
9. 如何用四維動量守恆導出康普頓散射公式，並解釋電子反衝的角色？
10. 麥克斯韋方程組的勞侖茲協變性在甚麼意義上是唯一的，改變方程形式會破壞甚麼守恆律？

每個深度問題都對應一個常見的誤解來源。例如第一題常把電場誤寫為只有負梯度項，忘記時變矢量勢的貢獻；第五題常把相速度大於光速誤解為信號超光速，忽略群速度才是能量與資訊的傳播速度；第八題常把推遲勢當作純數學選擇，忽略邊界條件與吸收體的存在。把誤解寫出來並逐一排除，是榮譽課程與普通課程在深度上的主要差別。

Each deep question corresponds to a common source of misunderstanding. The first, for example, is often answered with only the negative-gradient term, forgetting the contribution of a time-varying vector potential; the fifth often mistakes a phase velocity greater than the speed of light for superluminal signaling, ignoring that group velocity carries energy and information; the eighth often treats retarded potentials as a purely mathematical choice, ignoring boundary conditions and the presence of absorbers. Writing out the misconceptions and eliminating them one by one is the main difference in depth between an honors course and a regular course.


## 五個深度探討 Five Deep Dives

### Deep Dive 1：微分形式、邊界條件與唯一性

微分形式的價值在於把場的局域行為與源的局域分佈直接連繫，並自然導出介面上的邊界條件。把高斯定律應用於跨越介面的扁盒，可得電位移的法向分量躍變等於自由面電荷密度；把法拉第定律應用於跨越介面的狹長迴路，可得電場切向分量連續（在有限場的假設下）。同理，磁場法向分量連續，磁場強度切向分量的躍變由自由面電流決定。這些條件加上介質的本構關係，構成求解靜電、靜磁與波導問題的完整框架。

The value of the differential form lies in connecting the local behavior of fields directly to the local distribution of sources and in naturally yielding boundary conditions at interfaces. Applying Gauss's law to a flat pillbox straddling an interface shows that the jump in the normal component of electric displacement equals the free surface charge density; applying Faraday's law to a narrow loop straddling the interface shows that the tangential component of the electric field is continuous, assuming finite fields. Similarly, the normal component of the magnetic field is continuous, and the jump in the tangential component of magnetic field strength is set by the free surface current. Together with constitutive relations for media, these conditions form the complete framework for solving electrostatic, magnetostatic, and waveguide problems.

唯一性定理保證：在給定邊界條件與源分佈後，靜電勢的解是唯一的。因此只要猜出一個滿足泊松方程與邊界條件的勢，無論用鏡像法、分離變量法還是直覺構造，它就是正確答案。鏡像法正是利用這一點，用像電荷代替導體表面的感應電荷分佈。計算電磁學中的有限元與時域有限差分方法，本質上是把微分方程與邊界條件離散化，在網格上求解場的演化。

The uniqueness theorem guarantees that, given boundary conditions and source distribution, the solution for the electrostatic potential is unique. Hence any guessed potential satisfying Poisson's equation and the boundary conditions, whether constructed by the method of images, separation of variables, or intuition, is the correct answer. The method of images exploits exactly this, replacing the induced charge distribution on a conductor by image charges. Finite-element and finite-difference time-domain methods in computational electromagnetics essentially discretize the differential equations and boundary conditions and solve for the field evolution on a grid.

$$\hat n\cdot(\vec D_2-\vec D_1)=\sigma_f,\qquad \hat n\times(\vec E_2-\vec E_1)=0,\qquad \hat n\cdot(\vec B_2-\vec B_1)=0,\qquad \hat n\times(\vec H_2-\vec H_1)=\vec K_f$$

### Deep Dive 2：勢、規範與推遲解

勢的方程在勞侖茲規範下化為帶源的波方程，其解是推遲勢：場點在時刻 $t$ 的勢由源在較早時刻 $t-|\vec r-\vec r\,'|/c$ 的狀態決定。推遲不是額外假設，而是波方程在「無入射輻射」邊界條件下的解；超前解在數學上同樣存在，但對應於波向源匯聚的非物理邊界條件。輻射問題、天線理論與散射計算都建立在推遲勢之上，因為它自動編碼了因果傳播。

Under the Lorenz gauge, the equations for the potentials become wave equations with sources, whose solutions are the retarded potentials: the potential at a field point at time $t$ is determined by the source at the earlier time $t-|\vec r-\vec r\,'|/c$. Retardation is not an extra assumption but the solution of the wave equation under the boundary condition of no incoming radiation; the advanced solution exists mathematically as well but corresponds to the unphysical boundary condition of waves converging onto the source. Radiation problems, antenna theory, and scattering calculations all rest on retarded potentials because they automatically encode causal propagation.

$$V(\vec r,t)=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\vec r\,',t-|\vec r-\vec r\,'|/c)}{|\vec r-\vec r\,'|}\,d^3r',\qquad \vec A(\vec r,t)=\frac{\mu_0}{4\pi}\int\frac{\vec J(\vec r\,',t-|\vec r-\vec r\,'|/c)}{|\vec r-\vec r\,'|}\,d^3r'$$

規範選擇會改變勢的傳播表象卻不改變場的因果性。庫侖規範下標量勢看似瞬時響應，但矢量勢的相應部分恰好抵消其非因果部分，總電場仍以光速傳播。這個例子提醒我們：中間量的表象不能直接當作物理信號，必須回到可觀測量判斷因果。量子力學中的阿哈羅諾夫-玻姆效應則顯示，勢的閉合迴路積分具有可觀測後果，規範結構比經典直覺更深。

Gauge choice changes the apparent propagation of the potentials without changing the causality of the fields. In the Coulomb gauge the scalar potential appears to respond instantaneously, but the corresponding part of the vector potential exactly cancels its acausal part, and the total electric field still propagates at the speed of light. This example warns us that the appearance of intermediate quantities cannot be taken directly as a physical signal; causality must be judged from observables. The Aharonov-Bohm effect in quantum mechanics further shows that the closed-loop integral of the potential has observable consequences, so the gauge structure is deeper than classical intuition suggests.

### Deep Dive 3：相對論電磁學與場張量

相對論電磁學把電場與磁場統一為反對稱的電磁場張量 $F^{\mu\nu}$，把電荷與電流統一為四維電流，把標量勢與矢量勢統一為四維勢。麥克斯韋方程組寫成兩條張量方程後，勞侖茲協變性一目了然。場的變換公式顯示，垂直於運動方向的電場與磁場互相混合，平行分量不變；不變量 $E^2-c^2B^2$ 與 $\vec E\cdot\vec B$ 決定一個場能否在某參考系中化為純電場或純磁場。

Relativistic electromagnetism unifies the electric and magnetic fields into the antisymmetric electromagnetic field tensor $F^{\mu\nu}$, charge and current into the four-current, and the scalar and vector potentials into the four-potential. Once Maxwell's equations are written as two tensor equations, their Lorentz covariance is manifest. The field transformation formulae show that electric and magnetic components perpendicular to the motion mix with each other while parallel components are unchanged; the invariants $E^2-c^2B^2$ and $\vec E\cdot\vec B$ determine whether a field can be reduced to a purely electric or purely magnetic field in some frame.

$$\vec E'_\parallel=\vec E_\parallel,\qquad \vec E'_\perp=\gamma\left(\vec E+\vec v\times\vec B\right)_\perp,\qquad \vec B'_\perp=\gamma\left(\vec B-\frac{\vec v\times\vec E}{c^2}\right)_\perp$$

加速器與同步輻射光源是相對論電磁學的工程體現：相對論電子在磁場中偏轉時，輻射被壓縮到沿運動方向的窄錐內，頻譜延伸到 X 射線波段。全球定位系統必須同時修正狹義與廣義相對論效應，否則定位誤差每天累積達公里量級。這些應用說明相對論不是哲學裝飾，而是精密工程的必要組成部分。

Accelerators and synchrotron radiation sources are engineering embodiments of relativistic electromagnetism: when relativistic electrons are deflected in a magnetic field, their radiation is compressed into a narrow cone along the direction of motion and the spectrum extends into the X-ray band. The Global Positioning System must correct for both special and general relativistic effects, otherwise positioning errors would accumulate to kilometers per day. These applications show that relativity is not philosophical decoration but a necessary component of precision engineering.

### Deep Dive 4：輻射、散射與天線

加速電荷輻射是電磁理論最具預言力的部分之一。非相對論極限下拉莫公式給出總輻射功率與加速度平方成正比；振盪電偶極子的輻射圖樣正比於 $\sin^2\theta$，總功率正比於頻率四次方，這解釋了為何天空是藍色的：瑞利散射對短波長的散射遠強於長波長。相對論推廣的里納公式則描述同步輻射與軔致輻射，後者是 X 射線管中電子撞擊靶材產生連續譜的機制。

Radiation from accelerated charges is one of the most predictive parts of electromagnetic theory. In the nonrelativistic limit the Larmor formula gives total radiated power proportional to the square of the acceleration; the radiation pattern of an oscillating electric dipole is proportional to $\sin^2\theta$ and the total power to the fourth power of frequency, which explains why the sky is blue: Rayleigh scattering is far stronger at short wavelengths than at long ones. The relativistic Liénard generalization describes synchrotron radiation and bremsstrahlung, the latter being the mechanism by which electrons striking a target in an X-ray tube produce a continuous spectrum.

$$P=\frac{q^2a^2}{6\pi\varepsilon_0c^3},\qquad \frac{dP}{d\Omega}=\frac{p_0^2\omega^4}{32\pi^2\varepsilon_0c^3}\sin^2\theta\ \text{(time-averaged dipole pattern)}$$

天線理論是輻射理論的工程化：半波偶極子、八木天線與拋物面天線都在控制電流分佈以塑造輻射圖樣，增益與方向性本質上是能量在角度上的重新分配而非能量創造。近場區場隨距離衰減更快且電磁場相位關係複雜，遠場區則近似為橫波平面波，功率密度隨距離平方衰減。雷達、無線通訊與射電天文學共享同一套輻射與接收互易原理。

Antenna theory is the engineering form of radiation theory: half-wave dipoles, Yagi antennas, and parabolic reflectors all control current distributions to shape radiation patterns, and gain and directivity are essentially redistributions of energy over angle rather than creation of energy. In the near field the fields decay faster with distance and their phase relation is complicated, while in the far field the wave is approximately a transverse plane wave with power density falling as the inverse square of distance. Radar, wireless communication, and radio astronomy share the same reciprocity principle between radiation and reception.

```mermaid
graph LR
    A[Oscillating dipole] --> B[Near field: reactive energy]
    A --> C[Far field: radiation 1/r]
    C --> D[Pattern sin squared theta]
    D --> E[Antenna gain]
    D --> F[Rayleigh scattering]
    D --> G[Synchrotron and bremsstrahlung]
```

### Deep Dive 5：物質中的電磁場與色散

物質中的電磁學引入電位移與磁場強度，把自由源與束縛源分開：極化 $\vec P$ 描述束縛電荷的位移，磁化 $\vec M$ 描述束縛電流的效應。線性各向同性介質中 $\vec D=\varepsilon\vec E$、$\vec H=\vec B/\mu$，但真實材料的介電常數與磁導率都隨頻率變化，這種色散正是折射率隨波長變化、吸收峰出現以及因果性約束實部與虛部的來源。克拉默斯-克勒尼希關係把色散與吸收聯繫起來，說明透明窗口與吸收帶不可能任意設計。

Electromagnetism in matter introduces electric displacement and magnetic field strength to separate free from bound sources: polarization $\vec P$ describes the displacement of bound charges and magnetization $\vec M$ the effect of bound currents. In a linear isotropic medium $\vec D=\varepsilon\vec E$ and $\vec H=\vec B/\mu$, but the permittivity and permeability of real materials both vary with frequency; this dispersion is the source of wavelength-dependent refractive index, absorption peaks, and the causal constraint linking real and imaginary parts. The Kramers-Kronig relations connect dispersion with absorption, showing that transparency windows and absorption bands cannot be designed arbitrarily.

$$\vec D=\varepsilon_0\vec E+\vec P,\qquad \vec H=\frac{\vec B}{\mu_0}-\vec M,\qquad \omega^2=\omega_p^2+c^2k^2\ \text{(plasma dispersion)}$$

等離子體是色散介質的極端例子：低於等離子體頻率的電磁波無法傳播而被反射，這使電離層能反射短波無線電實現遠距離通訊，也使金屬在可見光波段呈現高反射率。光纖、光子晶體與超材料則通過結構設計控制色散與群速度。從材料角度看，電容器介電質的擊穿場強、磁芯的飽和與遲滯、以及半導體的載流子遷移率，都是場方程與物質本構關係共同決定的工程參數。

A plasma is an extreme example of a dispersive medium: electromagnetic waves below the plasma frequency cannot propagate and are reflected, which lets the ionosphere reflect shortwave radio for long-distance communication and makes metals highly reflective in the visible band. Optical fibers, photonic crystals, and metamaterials control dispersion and group velocity through structural design. From a materials standpoint, the breakdown field of a capacitor dielectric, the saturation and hysteresis of a magnetic core, and the carrier mobility of a semiconductor are all engineering parameters determined jointly by the field equations and the constitutive relations of matter.

```mermaid
flowchart LR
    A[Free charge and current] --> B[Maxwell equations with D and H]
    B --> C[Polarization P]
    B --> D[Magnetization M]
    C --> E[Bound charge and dielectric response]
    D --> F[Bound current and magnetic response]
    E --> G[Dispersion and absorption]
    F --> G
```


## 十道詳解 Ten Worked Solutions

### 詳解 1：均勻帶電球體的電場與電勢

一個半徑 $R=0.10\ \mathrm{m}$、總電荷 $Q=2.0\ \mu\mathrm{C}$ 的絕緣球，電荷均勻分佈於體積內。由球對稱性，電場沿徑向且大小只依賴 $r$。在球外取同心高斯面，包圍電荷為 $Q$，得 $E=Q/(4\pi\varepsilon_0r^2)$；在球內包圍電荷為 $Q r^3/R^3$，得 $E=Qr/(4\pi\varepsilon_0R^3)$，即電場隨 $r$ 線性增長。球面處兩式一致，數值為 $E(R)=(8.988\times10^9)(2.0\times10^{-6})/(0.10)^2\approx1.80\times10^6\ \mathrm{V\,m^{-1}}$，已接近空氣擊穿場強的量級，提醒我們微庫侖電荷集中在小球上並不「溫和」。

An insulating sphere of radius $R=0.10\ \mathrm{m}$ carries total charge $Q=2.0\ \mu\mathrm{C}$ distributed uniformly through its volume. By spherical symmetry the field is radial and its magnitude depends only on $r$. Outside the sphere a concentric Gaussian surface encloses charge $Q$, giving $E=Q/(4\pi\varepsilon_0r^2)$; inside, the enclosed charge is $Qr^3/R^3$, giving $E=Qr/(4\pi\varepsilon_0R^3)$, so the field grows linearly with $r$. The two expressions agree at the surface, with value $E(R)=(8.988\times10^9)(2.0\times10^{-6})/(0.10)^2\approx1.80\times10^6\ \mathrm{V\,m^{-1}}$, close to the breakdown field of air, a reminder that microcoulombs concentrated on a small sphere are not "gentle."

球面電勢（取無窮遠為零）為 $V(R)=Q/(4\pi\varepsilon_0R)\approx1.80\times10^5\ \mathrm{V}$。球心電勢需由球面再向內積分：$V(0)=V(R)+\int_0^R E_{\rm in}\,dr=V(R)+Q/(8\pi\varepsilon_0R)=\tfrac32 V(R)\approx2.70\times10^5\ \mathrm{V}$。檢查極限：若電荷改為分佈在導體表面，球內電場為零而電勢處處等於 $V(R)$，與體分佈結果不同，說明「總電荷相同」不意味「內部場相同」，源的分佈細節至關重要。

The surface potential, with zero at infinity, is $V(R)=Q/(4\pi\varepsilon_0R)\approx1.80\times10^5\ \mathrm{V}$. The center potential requires integrating inward from the surface: $V(0)=V(R)+\int_0^R E_{\rm in}\,dr=V(R)+Q/(8\pi\varepsilon_0R)=\tfrac32V(R)\approx2.70\times10^5\ \mathrm{V}$. As a limiting check, if the charge instead resided on a conducting surface, the interior field would vanish and the potential would equal $V(R)$ everywhere, different from the volume-distribution result; equal total charge does not imply equal interior fields, and the details of the source distribution matter.

### 詳解 2：介電質電容器與能量

平行板電容器面積 $A=0.020\ \mathrm{m^2}$、板距 $d=1.0\ \mathrm{mm}$，先在真空中充電至 $V_0=100\ \mathrm{V}$ 後斷開電源，再插入相對介電常數 $\kappa=5.0$ 的介電質填滿板間。真空電容 $C_0=\varepsilon_0A/d=(8.854\times10^{-12})(0.020)/(1.0\times10^{-3})\approx1.77\times10^{-10}\ \mathrm{F}$，電荷 $Q=C_0V_0\approx1.77\times10^{-8}\ \mathrm{C}$。斷開電源後自由電荷不變，插入介電質使電容增至 $5C_0$，電壓降為 $V=Q/(5C_0)=20\ \mathrm{V}$，電場由 $1.0\times10^5$ 降為 $2.0\times10^4\ \mathrm{V\,m^{-1}}$，原因是極化束縛電荷部分抵消自由電荷的場。

A parallel-plate capacitor of area $A=0.020\ \mathrm{m^2}$ and separation $d=1.0\ \mathrm{mm}$ is charged in vacuum to $V_0=100\ \mathrm{V}$, disconnected, and then filled with a dielectric of relative permittivity $\kappa=5.0$. The vacuum capacitance is $C_0=\varepsilon_0A/d=(8.854\times10^{-12})(0.020)/(1.0\times10^{-3})\approx1.77\times10^{-10}\ \mathrm{F}$ and the charge is $Q=C_0V_0\approx1.77\times10^{-8}\ \mathrm{C}$. After disconnection the free charge is fixed; inserting the dielectric raises the capacitance to $5C_0$, the voltage falls to $V=Q/(5C_0)=20\ \mathrm{V}$, and the field drops from $1.0\times10^5$ to $2.0\times10^4\ \mathrm{V\,m^{-1}}$ because bound polarization charge partially cancels the field of the free charge.

儲能由 $U_0=\tfrac12C_0V_0^2\approx8.85\times10^{-7}\ \mathrm{J}$ 降為 $U=Q^2/(2\cdot5C_0)=U_0/5\approx1.77\times10^{-7}\ \mathrm{J}$，減少的能量等於電場對介電質做功，把它吸入板間。若改為保持電源連接，電壓不變而電荷與儲能都增至五倍，多出的能量由電源提供且一半以上用於做功。兩種情形結果相反，關鍵在於先認清哪個量被外部條件固定：斷開時固定電荷，連接時固定電壓。

The stored energy falls from $U_0=\tfrac12C_0V_0^2\approx8.85\times10^{-7}\ \mathrm{J}$ to $U=Q^2/(2\cdot5C_0)=U_0/5\approx1.77\times10^{-7}\ \mathrm{J}$, and the lost energy equals the work done by the field pulling the dielectric between the plates. If instead the battery stayed connected, the voltage would be fixed while charge and stored energy both increased fivefold, with the extra energy supplied by the battery and more than half going into work. The two cases give opposite results, and the key is identifying which quantity the external condition fixes: charge when disconnected, voltage when connected.

### 詳解 3：RLC 串聯共振

串聯電路 $R=20\ \Omega$、$L=0.10\ \mathrm{H}$、$C=10\ \mu\mathrm{F}$，接交流電源幅值 $\mathcal E_0=100\ \mathrm{V}$。共振角頻率 $\omega_0=1/\sqrt{LC}=1/\sqrt{0.10\times1.0\times10^{-5}}=1.0\times10^3\ \mathrm{rad\,s^{-1}}$，即 $f_0=\omega_0/(2\pi)\approx159\ \mathrm{Hz}$。共振時感抗 $\omega_0L=100\ \Omega$ 與容抗 $1/(\omega_0C)=100\ \Omega$ 抵消，阻抗等於 $R$，電流幅值 $I_0=\mathcal E_0/R=5.0\ \mathrm{A}$，且與電源同相。電感與電容兩端電壓幅值各為 $I_0\times100\ \Omega=500\ \mathrm{V}$，遠高於電源電壓，這是共振電壓放大的體現，也是高品質因子電路絕緣設計必須考慮的因素。

A series circuit with $R=20\ \Omega$, $L=0.10\ \mathrm{H}$, and $C=10\ \mu\mathrm{F}$ is driven by an alternating source of amplitude $\mathcal E_0=100\ \mathrm{V}$. The resonant angular frequency is $\omega_0=1/\sqrt{LC}=1/\sqrt{0.10\times1.0\times10^{-5}}=1.0\times10^3\ \mathrm{rad\,s^{-1}}$, that is $f_0=\omega_0/(2\pi)\approx159\ \mathrm{Hz}$. At resonance the inductive reactance $\omega_0L=100\ \Omega$ cancels the capacitive reactance $1/(\omega_0C)=100\ \Omega$, the impedance equals $R$, and the current amplitude is $I_0=\mathcal E_0/R=5.0\ \mathrm{A}$ in phase with the source. The voltage amplitudes across the inductor and capacitor are each $I_0\times100\ \Omega=500\ \mathrm{V}$, far above the source voltage; this resonant voltage magnification must be considered in insulation design for high-quality-factor circuits.

平均功率 $\bar P=\tfrac12\mathcal E_0I_0=250\ \mathrm{W}$，全部耗散在電阻上；品質因子 $Q=\omega_0L/R=5.0$，帶寬 $\Delta\omega=\omega_0/Q=200\ \mathrm{rad\,s^{-1}}$。若頻率偏離共振，電流相位超前或滯後，平均功率下降。檢查量綱與極限：$R\to0$ 時共振電流發散，現實中由電源內阻、輻射損耗與元件非線性限制，理想模型在此失效，這正是模型邊界意識的實際用途。

The average power is $\bar P=\tfrac12\mathcal E_0I_0=250\ \mathrm{W}$, all dissipated in the resistor; the quality factor is $Q=\omega_0L/R=5.0$ and the bandwidth is $\Delta\omega=\omega_0/Q=200\ \mathrm{rad\,s^{-1}}$. Away from resonance the current leads or lags in phase and the average power falls. Checking dimensions and limits, as $R\to0$ the resonant current diverges, while in reality source resistance, radiation loss, and component nonlinearity limit it; the ideal model fails there, which is exactly where awareness of model boundaries is useful.

### 詳解 4：平面電磁波的場與強度

真空中平面波電場幅值 $E_0=300\ \mathrm{V\,m^{-1}}$，沿 $z$ 方向傳播，電場沿 $x$ 方向。磁場幅值 $B_0=E_0/c=300/(3.00\times10^8)=1.00\times10^{-6}\ \mathrm{T}$，方向由 $\vec S\parallel\vec E\times\vec B$ 決定為 $y$ 方向。時間平均強度 $I=\tfrac12\varepsilon_0cE_0^2=\tfrac12(8.854\times10^{-12})(3.00\times10^8)(300)^2\approx1.20\times10^2\ \mathrm{W\,m^{-2}}$，約為正午陽光強度的十分之一量級。平均能量密度 $\bar u=I/c\approx4.0\times10^{-7}\ \mathrm{J\,m^{-3}}$，電場與磁場各貢獻一半。

A plane wave in vacuum has electric-field amplitude $E_0=300\ \mathrm{V\,m^{-1}}$, propagates along $z$, and has its electric field along $x$. The magnetic-field amplitude is $B_0=E_0/c=300/(3.00\times10^8)=1.00\times10^{-6}\ \mathrm{T}$, directed along $y$ as required by $\vec S\parallel\vec E\times\vec B$. The time-averaged intensity is $I=\tfrac12\varepsilon_0cE_0^2=\tfrac12(8.854\times10^{-12})(3.00\times10^8)(300)^2\approx1.20\times10^2\ \mathrm{W\,m^{-2}}$, roughly a tenth of the order of noon sunlight. The average energy density is $\bar u=I/c\approx4.0\times10^{-7}\ \mathrm{J\,m^{-3}}$, contributed equally by the electric and magnetic fields.

若此波垂直入射到完全吸收面，輻射壓 $p=I/c\approx4.0\times10^{-7}\ \mathrm{Pa}$；完全反射面則加倍。數值雖小，但對太陽帆與光鑷而言正是工作機制。注意磁場對電荷的力通常遠小於電場力，因為 $vB/E\sim v/c$，只有在相對論速度或電場被屏蔽的情形下磁力才佔主導，這解釋了為何日常電器中磁效應常需用電流的集體效應來放大。

If this wave falls normally on a perfectly absorbing surface, the radiation pressure is $p=I/c\approx4.0\times10^{-7}\ \mathrm{Pa}$; a perfectly reflecting surface doubles it. The value is small, but it is exactly the working mechanism of solar sails and optical tweezers. Note that the magnetic force on a charge is usually far smaller than the electric force because $vB/E\sim v/c$; only at relativistic speeds or when the electric field is shielded does the magnetic force dominate, which explains why magnetic effects in everyday devices usually need amplification through the collective effect of currents.

### 詳解 5：雙縫干涉與光柵分辨

雙縫間距 $d=0.25\ \mathrm{mm}$，屏距 $L=1.20\ \mathrm{m}$，入射光波長 $\lambda=600\ \mathrm{nm}$。相鄰亮紋間距 $\Delta y=\lambda L/d=(600\times10^{-9})(1.20)/(0.25\times10^{-3})\approx2.88\times10^{-3}\ \mathrm{m}$，即約 $2.9\ \mathrm{mm}$，肉眼可測。第三級亮紋位置 $y_3=3\Delta y\approx8.6\ \mathrm{mm}$，對應角度 $\theta\approx y_3/L=7.2\times10^{-3}\ \mathrm{rad}$，小角度近似 $\sin\theta\approx\theta$ 的相對誤差約 $\theta^2/6\sim10^{-5}$，完全可忽略。

A double slit has separation $d=0.25\ \mathrm{mm}$, screen distance $L=1.20\ \mathrm{m}$, and incident wavelength $\lambda=600\ \mathrm{nm}$. The spacing between adjacent bright fringes is $\Delta y=\lambda L/d=(600\times10^{-9})(1.20)/(0.25\times10^{-3})\approx2.88\times10^{-3}\ \mathrm{m}$, about $2.9\ \mathrm{mm}$ and measurable by eye. The third-order bright fringe lies at $y_3=3\Delta y\approx8.6\ \mathrm{mm}$, corresponding to angle $\theta\approx y_3/L=7.2\times10^{-3}\ \mathrm{rad}$; the relative error of the small-angle approximation $\sin\theta\approx\theta$ is about $\theta^2/6\sim10^{-5}$, entirely negligible.

若改用每毫米 $600$ 條刻線的光柵，縫距 $d=1/600\ \mathrm{mm}\approx1.67\ \mu\mathrm{m}$，一級主極大滿足 $\sin\theta=\lambda/d=0.36$，即 $\theta\approx21^\circ$，小角度近似不再適用。光柵總刻線數 $N=3000$ 時一級分辨本領 $\lambda/\Delta\lambda=mN=3000$，在 $600\ \mathrm{nm}$ 處可分辨約 $0.20\ \mathrm{nm}$ 的波長差，足以分開鈉雙線。這說明雙縫給出條紋位置，光柵靠多縫相干把峰壓尖，兩者的物理核心都是相位疊加。

With a grating of $600$ lines per millimeter instead, the spacing is $d=1/600\ \mathrm{mm}\approx1.67\ \mu\mathrm{m}$ and the first-order principal maximum satisfies $\sin\theta=\lambda/d=0.36$, that is $\theta\approx21^\circ$, where the small-angle approximation no longer applies. With $N=3000$ illuminated lines, the first-order resolving power is $\lambda/\Delta\lambda=mN=3000$, resolving about $0.20\ \mathrm{nm}$ at $600\ \mathrm{nm}$, enough to separate the sodium doublet. The double slit sets fringe positions while the grating sharpens peaks through many-slit coherence; the physical core of both is phase superposition.


### 詳解 6：單縫繞射與薄膜干涉

單縫寬度 $a=0.10\ \mathrm{mm}$，波長 $500\ \mathrm{nm}$，屏距 $2.0\ \mathrm{m}$。第一暗紋滿足 $a\sin\theta=\lambda$，得 $\theta\approx\lambda/a=5.0\times10^{-3}\ \mathrm{rad}$，位置 $y\approx L\theta=1.0\ \mathrm{cm}$，中央亮紋全寬約 $2.0\ \mathrm{cm}$。縫越窄中央亮紋越寬，這與不確定性原理的直覺一致：位置被限制得越緊，橫向動量分佈越寬。實際雙縫圖樣是干涉條紋被單縫繞射包絡調制，缺級出現在干涉極大與繞射極小重合處。

A single slit of width $a=0.10\ \mathrm{mm}$ is illuminated at wavelength $500\ \mathrm{nm}$ with screen distance $2.0\ \mathrm{m}$. The first minimum satisfies $a\sin\theta=\lambda$, giving $\theta\approx\lambda/a=5.0\times10^{-3}\ \mathrm{rad}$ and position $y\approx L\theta=1.0\ \mathrm{cm}$, so the central maximum is about $2.0\ \mathrm{cm}$ wide. The narrower the slit, the wider the central maximum, consistent with the intuition of the uncertainty principle: tighter position confinement means a broader transverse momentum distribution. A real double-slit pattern is interference fringes modulated by the single-slit diffraction envelope, with missing orders where interference maxima coincide with diffraction minima.

薄膜例子：折射率 $n=1.33$ 的肥皂膜在空氣中，垂直入射波長 $600\ \mathrm{nm}$ 的光。上表面反射有半波相位突變，下表面反射（由高折射率到低）沒有，故相長條件為 $2nt=(m+\tfrac12)\lambda$。最小非零厚度取 $m=0$，得 $t=\lambda/(4n)=600/(4\times1.33)\approx113\ \mathrm{nm}$。這解釋了肥皂泡顏色隨厚度變化，也解釋了抗反射鍍膜取四分之一波長厚度的設計原則。

For a thin-film example, consider a soap film of refractive index $n=1.33$ in air at normal incidence with wavelength $600\ \mathrm{nm}$. Reflection at the top surface carries a half-wave phase change while reflection at the bottom surface, from higher to lower index, does not, so constructive interference requires $2nt=(m+\tfrac12)\lambda$. The smallest nonzero thickness, with $m=0$, is $t=\lambda/(4n)=600/(4\times1.33)\approx113\ \mathrm{nm}$. This explains why soap-bubble colors vary with thickness and why antireflection coatings are designed a quarter wavelength thick.

### 詳解 7：相對論運動學與能量

一艘飛船以 $0.80c$ 相對地球運動，船上時鐘記錄的固有時間間隔為 $10$ 年。勞侖茲因子 $\gamma=1/\sqrt{1-0.80^2}=1/0.60\approx1.67$，地球系測得的時間間隔 $\Delta t=\gamma\Delta\tau\approx16.7$ 年。飛船固有長度 $100\ \mathrm{m}$，地球系測得長度 $L=L_0/\gamma=60\ \mathrm{m}$。兩個效應都源於同時性的相對性：測量運動物體長度要求同時記錄兩端位置，而「同時」依參考系而異，因此長度收縮不是材料被壓縮。

A spacecraft moves at $0.80c$ relative to Earth, and a clock aboard records a proper time interval of $10$ years. The Lorentz factor is $\gamma=1/\sqrt{1-0.80^2}=1/0.60\approx1.67$, so the interval measured in Earth's frame is $\Delta t=\gamma\Delta\tau\approx16.7$ years. A spacecraft of proper length $100\ \mathrm{m}$ is measured from Earth to have length $L=L_0/\gamma=60\ \mathrm{m}$. Both effects stem from the relativity of simultaneity: measuring a moving object's length requires recording both ends simultaneously, and "simultaneously" depends on the frame, so length contraction is not a physical compression of the material.

同一速度下電子（靜止能量 $0.511\ \mathrm{MeV}$）的總能量 $E=\gamma mc^2\approx0.852\ \mathrm{MeV}$，動能 $K=(\gamma-1)mc^2\approx0.341\ \mathrm{MeV}$，動量 $pc=\sqrt{E^2-(mc^2)^2}\approx0.681\ \mathrm{MeV}$。牛頓公式 $\tfrac12mv^2$ 給出 $0.32\,mc^2\approx0.164\ \mathrm{MeV}$，低估一半以上，顯示 $0.80c$ 已深入相對論區。低速極限下 $(\gamma-1)mc^2\to\tfrac12mv^2$，相對論公式平滑回到牛頓結果，這是任何新理論必須滿足的對應原理。

At the same speed, an electron with rest energy $0.511\ \mathrm{MeV}$ has total energy $E=\gamma mc^2\approx0.852\ \mathrm{MeV}$, kinetic energy $K=(\gamma-1)mc^2\approx0.341\ \mathrm{MeV}$, and momentum $pc=\sqrt{E^2-(mc^2)^2}\approx0.681\ \mathrm{MeV}$. The Newtonian formula $\tfrac12mv^2$ gives $0.32\,mc^2\approx0.164\ \mathrm{MeV}$, underestimating by more than half and showing that $0.80c$ is deep in the relativistic regime. In the low-speed limit $(\gamma-1)mc^2\to\tfrac12mv^2$, so the relativistic formula returns smoothly to the Newtonian result, as the correspondence principle requires of any new theory.

### 詳解 8：光電效應與截止電壓

金屬功函數 $\phi=2.30\ \mathrm{eV}$，入射光波長 $400\ \mathrm{nm}$。光子能量 $E=hc/\lambda$，用 $hc\approx1240\ \mathrm{eV\,nm}$ 得 $E=1240/400=3.10\ \mathrm{eV}$。最大光電子動能 $K_{\max}=E-\phi=0.80\ \mathrm{eV}$，截止電壓 $V_s=K_{\max}/e=0.80\ \mathrm{V}$。截止波長 $\lambda_0=hc/\phi\approx539\ \mathrm{nm}$，波長更長的光無論多強都不能打出電子。增加光強只增加光子數目與光電流，不改變單個電子的最大動能，這是經典波理論無法解釋而光子圖像自然給出的結果。

A metal has work function $\phi=2.30\ \mathrm{eV}$ and is illuminated at wavelength $400\ \mathrm{nm}$. The photon energy is $E=hc/\lambda$; with $hc\approx1240\ \mathrm{eV\,nm}$ this gives $E=1240/400=3.10\ \mathrm{eV}$. The maximum photoelectron kinetic energy is $K_{\max}=E-\phi=0.80\ \mathrm{eV}$ and the stopping voltage is $V_s=K_{\max}/e=0.80\ \mathrm{V}$. The threshold wavelength is $\lambda_0=hc/\phi\approx539\ \mathrm{nm}$, and longer-wavelength light cannot eject electrons however intense it is. Increasing intensity only increases photon number and photocurrent without changing the maximum energy per electron, a result classical wave theory cannot explain but the photon picture gives naturally.

實驗上畫出截止電壓對頻率的直線，斜率即 $h/e$，截距給出功函數，這是測量普朗克常數的經典方法。注意功函數依賴金屬種類與表面狀態，同一金屬不同晶面數值可差零點幾電子伏特，因此引用數值時必須註明條件。光電效應的現代應用包括光電倍增管、影像感測器與太陽能電池，後者的光伏效應是同一量子吸收過程在半導體結中的表現。

Experimentally, plotting stopping voltage against frequency gives a straight line whose slope is $h/e$ and whose intercept gives the work function, a classic method of measuring Planck's constant. Note that the work function depends on the metal and its surface condition, varying by a few tenths of an electron volt between crystal faces of the same metal, so quoted values must state their conditions. Modern applications of the photoelectric effect include photomultiplier tubes, image sensors, and solar cells, the photovoltaic effect in the last being the same quantum absorption process in a semiconductor junction.

### 詳解 9：康普頓散射

波長 $\lambda=0.071\ \mathrm{nm}$ 的 X 射線被近似自由的電子散射，散射角 $\theta=90^\circ$。康普頓波長 $\lambda_C=h/(m_ec)=2.426\ \mathrm{pm}$，波長移動 $\Delta\lambda=\lambda_C(1-\cos\theta)=2.426\ \mathrm{pm}$，散射光子波長變為 $0.0734\ \mathrm{nm}$。入射光子能量 $E=hc/\lambda\approx17.5\ \mathrm{keV}$，散射後約 $16.9\ \mathrm{keV}$，差額約 $0.58\ \mathrm{keV}$ 成為電子反衝動能。推導只需能量與動量守恆，把光子視為能量 $hf$、動量 $h/\lambda$ 的粒子即可。

X-rays of wavelength $\lambda=0.071\ \mathrm{nm}$ scatter from approximately free electrons at angle $\theta=90^\circ$. The Compton wavelength is $\lambda_C=h/(m_ec)=2.426\ \mathrm{pm}$, so the wavelength shift is $\Delta\lambda=\lambda_C(1-\cos\theta)=2.426\ \mathrm{pm}$ and the scattered photon wavelength becomes $0.0734\ \mathrm{nm}$. The incident photon energy is $E=hc/\lambda\approx17.5\ \mathrm{keV}$, falling to about $16.9\ \mathrm{keV}$ after scattering, with the difference of about $0.58\ \mathrm{keV}$ becoming electron recoil kinetic energy. The derivation needs only conservation of energy and momentum, treating the photon as a particle of energy $hf$ and momentum $h/\lambda$.

散射角為 $180^\circ$ 時移動最大，$\Delta\lambda=2\lambda_C\approx4.85\ \mathrm{pm}$；散射角為零時無移動。對可見光而言移動相對波長只有約 $10^{-5}$ 量級，難以觀測，這解釋了為何康普頓效應要用 X 射線發現。束縛很緊的電子與整個原子一起反衝，有效質量大得多，移動可忽略，於是散射譜中同時出現未移動峰與移動峰，兩峰的相對強度反映原子的電子結構。

At a scattering angle of $180^\circ$ the shift is maximal, $\Delta\lambda=2\lambda_C\approx4.85\ \mathrm{pm}$; at zero angle there is no shift. For visible light the shift is only about $10^{-5}$ of the wavelength and hard to observe, which explains why the Compton effect had to be discovered with X-rays. Tightly bound electrons recoil together with the whole atom, whose effective mass is far larger, so their shift is negligible; the scattered spectrum therefore shows both an unshifted and a shifted peak, whose relative intensities reflect the atomic electron structure.

### 詳解 10：輻射功率、腔模與等離子體截止

電子在磁場中作圓周運動，加速度大小 $a=1.0\times10^{18}\ \mathrm{m\,s^{-2}}$（非相對論近似下估算）。拉莫功率 $P=e^2a^2/(6\pi\varepsilon_0c^3)$，分子 $e^2a^2=(1.602\times10^{-19})^2(1.0\times10^{18})^2\approx2.57\times10^{-2}$，分母 $6\pi\varepsilon_0c^3\approx6\pi(8.854\times10^{-12})(2.70\times10^{25})\approx4.51\times10^{15}$，得 $P\approx5.7\times10^{-18}\ \mathrm{W}$。單個電子的輻射極弱，但 $10^{12}$ 個電子相干或非相干疊加後可達可測水平，這是同步輻射光源需要高束流電流的原因。

An electron moves in a circle in a magnetic field with acceleration magnitude $a=1.0\times10^{18}\ \mathrm{m\,s^{-2}}$, estimated in the nonrelativistic approximation. The Larmor power is $P=e^2a^2/(6\pi\varepsilon_0c^3)$; the numerator is $e^2a^2=(1.602\times10^{-19})^2(1.0\times10^{18})^2\approx2.57\times10^{-2}$ and the denominator is $6\pi\varepsilon_0c^3\approx6\pi(8.854\times10^{-12})(2.70\times10^{25})\approx4.51\times10^{15}$, giving $P\approx5.7\times10^{-18}\ \mathrm{W}$. A single electron radiates extremely weakly, but $10^{12}$ electrons adding coherently or incoherently reach measurable levels, which is why synchrotron light sources require high beam currents.

矩形腔尺寸 $L_x=L_y=3.0\ \mathrm{cm}$、$L_z=5.0\ \mathrm{cm}$，模式頻率 $f_{mnp}=\tfrac c2\sqrt{(m/L_x)^2+(n/L_y)^2+(p/L_z)^2}$。取最低的非平凡組合例如 $(1,1,0)$ 型估算，$f\approx\tfrac{3.0\times10^8}{2}\sqrt{(33.3)^2+(33.3)^2}\approx7.1\times10^9\ \mathrm{Hz}$，屬微波波段，與微波爐和雷達腔體的尺度一致。等離子體方面，電子密度 $n=1.0\times10^{18}\ \mathrm{m^{-3}}$ 時 $\omega_p=\sqrt{ne^2/(\varepsilon_0m_e)}\approx5.6\times10^{10}\ \mathrm{rad\,s^{-1}}$，對應 $f_p\approx9.0\ \mathrm{GHz}$，低於此頻率的波在此等離子體中被反射。兩個估算共同說明：邊界與介質決定了電磁波能以甚麼頻率存在與傳播。

For a rectangular cavity of dimensions $L_x=L_y=3.0\ \mathrm{cm}$ and $L_z=5.0\ \mathrm{cm}$, mode frequencies are $f_{mnp}=\tfrac c2\sqrt{(m/L_x)^2+(n/L_y)^2+(p/L_z)^2}$. Taking a lowest nontrivial combination such as $(1,1,0)$ as an estimate gives $f\approx\tfrac{3.0\times10^8}{2}\sqrt{(33.3)^2+(33.3)^2}\approx7.1\times10^9\ \mathrm{Hz}$, in the microwave band and consistent with the scale of microwave-oven and radar cavities. For a plasma of electron density $n=1.0\times10^{18}\ \mathrm{m^{-3}}$, $\omega_p=\sqrt{ne^2/(\varepsilon_0m_e)}\approx5.6\times10^{10}\ \mathrm{rad\,s^{-1}}$, corresponding to $f_p\approx9.0\ \mathrm{GHz}$, below which waves are reflected in this plasma. Together the two estimates show that boundaries and media determine at what frequencies electromagnetic waves can exist and propagate.

```mermaid
timeline
    title From fields to photons
    1865 : Maxwell equations predict EM waves
    1887 : Hertz detects radio waves
    1905 : Einstein relativity and light quanta
    1916 : Millikan verifies photoelectric law
    1923 : Compton scattering confirms photon momentum
    1927 : Electron diffraction confirms matter waves
```

## 總結與自學建議 Summary and Study Advice

本章的主線可以濃縮為五句話：場攜帶能量與動量，勢的冗餘由規範描述，電路是場的低頻近似，相位疊加決定光學圖樣，相對論與量子劃定經典理論的邊界。複習時應能不看書寫出麥克斯韋方程組的微分與積分形式、邊界條件、平面波關係、干涉與繞射條件、勞侖茲變換與光子能量動量關係，並各配一個數量級例子。做到這一點，後續的電動力學、光學與量子力學課程便有了共同的語言基礎。

The main thread of this chapter compresses into five sentences: fields carry energy and momentum, redundancy of potentials is described by gauge freedom, circuits are the low-frequency approximation to fields, phase superposition determines optical patterns, and relativity and quantum theory delimit classical theory. In review you should be able to write from memory Maxwell's equations in differential and integral form, the boundary conditions, plane-wave relations, interference and diffraction conditions, Lorentz transformations, and photon energy-momentum relations, each with an order-of-magnitude example. Achieving this gives later courses in electrodynamics, optics, and quantum mechanics a shared linguistic foundation.

自學材料方面，建議以 Griffiths 的電動力學教材為主線閱讀場、勢、輻射與相對論章節，以 Jackson 的經典電動力學作為參考查閱更完整的推導與特殊函數處理；光學部分可配合 Hecht 的教材理解干涉儀與傅里葉光學。閱讀時每推導一步都檢查量綱與極限，並把數值估算當作理解的一部分而非附屬品。榮譽課程的價值不在於提前學完高年級內容，而在於養成這種可遷移的嚴謹習慣。

For self-study, use Griffiths's electrodynamics text as the main line for fields, potentials, radiation, and relativity, with Jackson's Classical Electrodynamics as a reference for fuller derivations and special-function treatments; for optics, Hecht's text complements this on interferometers and Fourier optics. While reading, check dimensions and limits at every step of a derivation and treat numerical estimation as part of understanding rather than an accessory. The value of an honors course lies not in finishing advanced material early but in forming this transferable habit of rigor.

## References

- Maxwell (1865). J. C. Maxwell, A dynamical theory of the electromagnetic field. Philosophical Transactions of the Royal Society of London, 155, 459–512.
- Hertz (1887). H. Hertz, Ueber sehr schnelle electrische Schwingungen. Annalen der Physik, 267(7), 421–448.
- Einstein (1905). A. Einstein, Zur Elektrodynamik bewegter Körper. Annalen der Physik, 322(10), 891–921.
- Einstein (1905). A. Einstein, Ueber einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt. Annalen der Physik, 322(6), 132–148.
- Compton (1923). A. H. Compton, A quantum theory of the scattering of X-rays by light elements. Physical Review, 21(5), 483–502.
- Dirac (1931). P. A. M. Dirac, Quantised singularities in the electromagnetic field. Proceedings of the Royal Society A, 133, 60–72.
- Griffiths (2017). D. J. Griffiths, Introduction to Electrodynamics (4th ed.). Cambridge University Press.
- Jackson (1999). J. D. Jackson, Classical Electrodynamics (3rd ed.). Wiley.
- Hecht (2017). E. Hecht, Optics (5th ed.). Pearson.
