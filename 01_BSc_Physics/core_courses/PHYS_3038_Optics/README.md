# PHYS 3038 Optics 光學

> Phase 1 BSc Core | HKUST PHYS 3038 | Geometric, Wave and Modern Optics
> 幾何光學、波動光學與現代光學 | Bilingual Study Notes 中英對照自學教材

光學研究光如何產生、傳播、與物質作用，以及如何被成像和量測。
Optics studies how light is generated, propagates, interacts with matter, forms images, and is measured.
本教材把光線、波前、光子三種語言放在同一框架：尺度遠大於波長時用光線，
尺度接近波長時用波，單光子計數或受激輻射時用量子圖像。
These notes place the three languages of rays, wavefronts, and photons in a single framework: use rays when the scale is much larger than the wavelength, waves when the scale is close to the wavelength, and the quantum picture for single-photon counting or stimulated emission.
三種語言不是互相取代，而是適用範圍不同；選錯語言，計算再精確也會答錯問題。
The three languages do not replace one another; they differ in their range of applicability. Choose the wrong language, and however precise the calculation, you will answer the wrong question.
學習時每遇到一個公式，先問三件事：假設是甚麼、單位是甚麼、極限情況是否合理。
When studying, whenever you meet a formula, first ask three things: what the assumptions are, what the units are, and whether the limiting cases are reasonable.
例如透鏡公式在物距趨向無限時應給出像在焦平面，雙縫間距在縫距增大時應變小。
For example, the lens formula should place the image in the focal plane as the object distance tends to infinity, and the double-slit fringe spacing should decrease as the slit separation increases.
這些檢查比背誦更重要，因為考試和實驗中最常見的錯誤正是符號、單位與近似失效。
These checks matter more than memorisation, because the most common errors in examinations and experiments are precisely signs, units, and the failure of approximations.
全文中文解釋概念，英文保留術語，方便閱讀 Hecht、Born and Wolf 等英文教材。
Throughout, the Chinese explains the concepts and the English retains the terminology, to make it easier to read English textbooks such as Hecht and Born and Wolf.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文 | English | 定義要點 |
|---|---|---|
| 折射率 | Refractive index | 真空光速與介質相速度之比 |
| 光程 | Optical path length | 折射率乘幾何路程 |
| 波前 | Wavefront | 相位相同的點所成曲面 |
| 干涉 | Interference | 相干波疊加造成強度重新分布 |
| 繞射 | Diffraction | 波通過孔徑後偏離直線傳播 |
| 相干長度 | Coherence length | 保持可見干涉的最大光程差 |
| 偏振 | Polarization | 電場振盪方向的狀態 |
| 雙折射 | Birefringence | 不同偏振有不同折射率 |
| 數值孔徑 | Numerical aperture | 收集光錐能力的量度 |
| 艾里斑 | Airy disk | 圓孔繞射的中央亮斑 |
| 光柵 | Diffraction grating | 週期結構把波長分開角度 |
| 全內反射 | Total internal reflection | 由密介質入射且角度夠大時全反射 |
| 受激輻射 | Stimulated emission | 入射光子誘發同相位光子發射 |
| 全息 | Holography | 記錄振幅與相位並重建波前 |
| 群速度 | Group velocity | 波包包絡的傳播速度 |
| 相速度 | Phase velocity | 單一相位面的傳播速度 |
| 馬呂斯定律 | Malus law | 線偏振光通過檢偏器的強度規律 |
| 色散 | Dispersion | 折射率隨波長改變 |

## 核心心智模型 / Core Mental Models

### 1. 惠更斯—菲涅耳原理 Huygens-Fresnel Principle

波前上每一點都可看成次波源，下一時刻的波前是這些次波的包絡，
而空間中一點的總場是所有次波按相位疊加的結果。
Every point on a wavefront can be regarded as a source of secondary wavelets; the wavefront at the next instant is the envelope of these secondary wavelets, and the total field at a point in space is the result of superposing all the secondary wavelets according to their phases.
Huygens (1690) 提出次波想法，Fresnel (1818) 加上干涉疊加與傾斜因子，
才同時解釋直線傳播、繞射與泊松亮斑。
Huygens (1690) proposed the secondary-wavelet idea, and Fresnel (1818) added interference superposition and the obliquity factor, so that rectilinear propagation, diffraction, and the Poisson spot could all be explained at once.
直覺上，光不是沿一條線走，而是探索許多路徑，相位相長的路徑留下來。
Intuitively, light does not travel along a single line but explores many paths, and the paths that add constructively in phase are the ones that remain.
這模型預測：孔徑越小，繞射展開越寬，因為可疊加的次波範圍被截斷。
This model predicts that the smaller the aperture, the wider the diffractive spread, because the range of secondary wavelets that can superpose is truncated.
限制是它本身是標量近似，忽略偏振與邊界的矢量性質，近場需更完整理論。
Its limitation is that it is itself a scalar approximation, ignoring polarization and the vector nature of boundaries; the near field requires a more complete theory.

### 2. 費馬原理 Fermat Principle

光在兩點之間走光程取極值的路徑，即光程的一階變分為零。
Light travels between two points along the path for which the optical path length is an extremum, that is, the first variation of the optical path length is zero.
它不是說光「想」最快，而是波動疊加中相位駐定路徑主導的結果。
This does not mean that light “wants” to be fastest; it is the result of the stationary-phase path dominating in wave superposition.
由它可一次推出直線傳播、反射定律與折射定律，統一幾何光學。
From it one can derive rectilinear propagation, the law of reflection, and the law of refraction all at once, unifying geometric optics.
Fermat (1662) 的想法早於波動理論成熟，卻與後來駐相原理完全一致。
Fermat's (1662) idea predates the maturity of wave theory, yet it agrees completely with the later principle of stationary phase.
梯度折射率介質中光線彎曲、海市蜃樓、光纖中的模式，都可由此理解。
The bending of rays in a gradient-index medium, mirages, and modes in optical fibres can all be understood from it.
注意極值可以是最小、最大或鞍點，說「最短時間」只是常見情況的簡化。
Note that the extremum can be a minimum, a maximum, or a saddle point; saying “least time” is only a simplification of the common case.

### 3. 干涉即疊加 Interference as Superposition

兩束相干光相遇時，電場相加，強度出現交叉項，於是能量重新分布。
When two coherent beams meet, the electric fields add, a cross term appears in the intensity, and energy is therefore redistributed.
亮紋不是能量被創造，暗紋也不是能量消失，總功率在無損耗下守恆。
Bright fringes are not energy being created, nor are dark fringes energy disappearing; the total power is conserved in the absence of loss.
Young (1804) 的雙縫實驗證明光的波動性，關鍵在相位差穩定。
Young's (1804) double-slit experiment proved the wave nature of light, the key being a stable phase difference.
若兩束光頻率不同或相位隨機跳動，交叉項時間平均為零，只剩強度相加。
If the two beams have different frequencies or their phases jump randomly, the time average of the cross term is zero and only the intensities add.
因此干涉儀本質上是相位量測器：奈米級路程改變會變成可見條紋移動。
An interferometer is therefore essentially a phase-measuring instrument: a path change at the nanometre level becomes a visible fringe shift.
LIGO、光纖傳感器與光學鍍膜，都是把微小相位差放大成強度差。
LIGO, fibre-optic sensors, and optical coatings all amplify a tiny phase difference into an intensity difference.

### 4. 繞射即傅里葉變換 Diffraction as Fourier Optics

夫琅和費繞射圖樣是孔徑場的傅里葉變換，焦平面把空間頻率分開。
The Fraunhofer diffraction pattern is the Fourier transform of the aperture field, and the focal plane separates the spatial frequencies.
矩形孔給出 sinc 函數，圓孔給出艾里圖樣，週期光柵給出離散級次。
A rectangular aperture gives a sinc function, a circular aperture gives the Airy pattern, and a periodic grating gives discrete orders.
Fraunhofer (1817) 研究光柵與太陽光譜，Abbe (1873) 把成像理解為空間頻率篩選。
Fraunhofer (1817) studied gratings and the solar spectrum, and Abbe (1873) understood imaging as spatial-frequency filtering.
這模型解釋為何顯微鏡有解析度上限：透鏡孔徑截斷高空間頻率，細節丟失。
This model explains why a microscope has a resolution limit: the lens aperture truncates the high spatial frequencies and detail is lost.
也解釋空間濾波：擋住焦平面某些頻率，就能去噪、增強邊緣或做相襯成像。
It also explains spatial filtering: blocking certain frequencies in the focal plane can remove noise, enhance edges, or produce phase-contrast imaging.
近場菲涅耳繞射則是傳播距離不夠遠，二次相位因子不能忽略的情形。
Near-field Fresnel diffraction, by contrast, is the situation in which the propagation distance is not far enough and the quadratic phase factor cannot be ignored.

### 5. 偏振是二維狀態 Polarization as a Two-Dimensional State

光是橫波，電場在垂直傳播方向的平面內振盪，狀態由兩個分量描述。
Light is a transverse wave; the electric field oscillates in the plane perpendicular to the direction of propagation, and the state is described by two components.
完全偏振光可用 Jones 向量表示，部分偏振或非偏振光要用 Stokes 參量。
Fully polarized light can be represented by a Jones vector, while partially polarized or unpolarized light requires Stokes parameters.
Stokes (1852) 提出以強度差描述偏振，Jones (1941) 發展矩陣演算。
Stokes (1852) proposed describing polarization through intensity differences, and Jones (1941) developed the matrix calculus.
偏振不是裝飾：液晶顯示、光隔離器、應力雙折射檢測都靠它工作。
Polarization is not decoration: liquid-crystal displays, optical isolators, and stress-birefringence inspection all work by relying on it.
兩個正交偏振分量若無固定相位關係，就不能互相干涉，這常被初學者忽略。
If two orthogonal polarization components have no fixed phase relation, they cannot interfere with each other, something beginners often overlook.
把偏振想成二維量子態的經典對應，有助理解後來的量子光學與量子資訊。
Thinking of polarization as the classical counterpart of a two-dimensional quantum state helps in understanding the later quantum optics and quantum information.

```mermaid
mindmap
  root((Optics))
    Geometric
      Fermat
      Snell
      Lenses
    Wave
      Interference
      Diffraction
      Coherence
    Polarization
      Jones
      Stokes
      Birefringence
    Modern
      Laser
      Fiber
      Holography
```

## 根本分歧 / Fundamental Disagreements

### 分歧一：微粒說與波動說 Corpuscles versus Waves

甲方最強論點：Newton (1704) 在《光學》中以微粒解釋直線傳播、反射與折射，
並預言光在水中應更快；微粒圖像直觀，也與後來的光子概念表面相似。
Side A's strongest argument: Newton (1704), in his Opticks, explained rectilinear propagation, reflection, and refraction with corpuscles, and predicted that light should be faster in water; the corpuscle picture is intuitive and also superficially similar to the later photon concept.
乙方最強論點：Huygens (1690) 與 Fresnel (1818) 的波動說能定量預測繞射條紋、
泊松亮斑與偏振，Foucault (1850) 更量到光在水中比在空氣中慢，與微粒說預言相反。
Side B's strongest argument: the wave theory of Huygens (1690) and Fresnel (1818) can quantitatively predict diffraction fringes, the Poisson spot, and polarization, and Foucault (1850) even measured light to be slower in water than in air, opposite to the corpuscular prediction.
裁決：經典層面波動說勝出；Einstein (1905) 的光量子與現代量子電動力學則顯示，
光既非經典粒子也非經典波，而是量子場的激發，干涉與計數行為並存。
Verdict: at the classical level the wave theory wins; Einstein's (1905) light quantum and modern quantum electrodynamics show that light is neither a classical particle nor a classical wave, but an excitation of the quantum field, with interference and counting behaviour coexisting.
考試中寫「光子沿直線像子彈」是錯的；正確說法是探測事件局域、傳播振幅疊加。
Writing in an examination that “photons travel in straight lines like bullets” is wrong; the correct statement is that detection events are localised while propagation amplitudes superpose.

### 分歧二：以太與相對論 Ether versus Relativity

甲方最強論點：波似乎需要介質，十九世紀物理學家假設以太承載光波，
並預期地球運動會造成可量測的以太風，星光光行差也一度支持此圖像。
Side A's strongest argument: waves seem to need a medium, so nineteenth-century physicists assumed an ether carrying the light waves and expected the Earth's motion to produce a measurable ether wind, and stellar aberration at one time also supported this picture.
乙方最強論點：Michelson and Morley (1887) 未量到預期的條紋移動，
Maxwell (1865) 方程給出的光速與參考系無關，Einstein (1905) 以相對論原理統一之。
Side B's strongest argument: Michelson and Morley (1887) did not measure the expected fringe shift, the speed of light given by Maxwell's (1865) equations is independent of the reference frame, and Einstein (1905) unified this with the principle of relativity.
裁決：不需要機械以太；真空本身有電磁場自由度，折射率來自物質極化響應。
Verdict: no mechanical ether is needed; the vacuum itself has electromagnetic-field degrees of freedom, and the refractive index comes from the polarisation response of matter.
但要注意，介質中相速度可以大於真空光速而不違反相對論，因為訊息速度由群速度
與波前速度限制；反常色散區的表觀超光速不傳遞新資訊。
But note that the phase velocity in a medium can exceed the speed of light in vacuum without violating relativity, because the signal velocity is limited by the group velocity and the wavefront velocity; the apparent superluminal speed in a region of anomalous dispersion does not transmit new information.

### 分歧三：幾何光學與波動光學 Rays versus Fields

甲方最強論點：光線追跡簡單、快速，鏡頭設計、照明與光纖幾何都靠它，
當孔徑遠大於波長且不看焦點附近細節時，誤差可以忽略。
Side A's strongest argument: ray tracing is simple and fast, and lens design, illumination, and fibre geometry all rely on it; when the aperture is much larger than the wavelength and detail near the focus is not examined, the error can be ignored.
乙方最強論點：焦斑大小、解析度、鍍膜反射率與近場耦合都由波決定，
Rayleigh (1879) 判據顯示再完美的透鏡也有繞射極限，光線圖像給不出此上限。
Side B's strongest argument: focal-spot size, resolution, coating reflectivity, and near-field coupling are all determined by the wave, and Rayleigh's (1879) criterion shows that even a perfect lens has a diffraction limit, an upper bound the ray picture cannot give.
裁決：兩者是同一理論的不同近似；波長趨向零的極限回到光線，
但只要問題涉及波長尺度、相位或偏振，就必須用波動或矢量理論。
Verdict: the two are different approximations of the same theory; the limit as the wavelength tends to zero returns to rays, but as soon as a problem involves the wavelength scale, phase, or polarization, wave or vector theory must be used.
實務流程常是先光線追跡定布局，再波動計算查焦斑、雜散光與公差敏感度。
In practice the workflow is often to first use ray tracing to set the layout, then use wave calculations to check the focal spot, stray light, and tolerance sensitivity.

```mermaid
flowchart TD
  A[Question scale] --> B{Size versus wavelength}
  B -->|Much larger| C[Ray optics]
  B -->|Similar| D[Wave optics]
  B -->|Single photon| E[Quantum optics]
  C --> F[Lens layout]
  D --> G[Diffraction limit]
  E --> H[Photon counting]
```

## 深度理解問題 / Deep Understanding Questions

1. 為何薄透鏡公式可由費馬原理或折射公式推出，符號約定改變時哪些量變號？
   Why can the thin-lens formula be derived from Fermat's principle or the refraction formula, and which quantities change sign when the sign convention changes?
2. 雙縫條紋間距如何由相位差導出，為何縫寬會調制條紋包絡？
   How is the double-slit fringe spacing derived from the phase difference, and why does the slit width modulate the fringe envelope?
3. 單縫繞射第一暗紋位置如何計算，為何中央亮紋寬度是其他亮紋的兩倍？
   How is the position of the first dark fringe in single-slit diffraction calculated, and why is the central bright fringe twice as wide as the other bright fringes?
4. 光柵解析本領為何等於級次乘刻線數，自由光譜範圍又如何限制？
   Why does a grating's resolving power equal the order times the number of grooves, and how is the free spectral range limited?
5. 數值孔徑如何決定顯微鏡解析度與景深，兩者為何此消彼長？
   How does the numerical aperture determine a microscope's resolution and depth of field, and why do the two trade off against each other?
6. 四分之一波片如何把線偏振變成圓偏振，入射角度不是四十五度時結果如何？
   How does a quarter-wave plate turn linear polarization into circular polarization, and what is the result when the incidence angle is not forty-five degrees?
7. 相干長度與光譜寬度有何定量關係，為何白光干涉只見少數條紋？
   What is the quantitative relation between coherence length and spectral width, and why does white-light interference show only a few fringes?
8. 雙折射晶體中尋常光與非尋常光的波前有何不同，波片厚度如何選？
   How do the wavefronts of the ordinary and extraordinary rays in a birefringent crystal differ, and how is the wave-plate thickness chosen?
9. 雷射線寬為何遠窄於自發輻射線寬，腔長與品質因子如何影響模式間距？
   Why is a laser linewidth far narrower than a spontaneous-emission linewidth, and how do cavity length and quality factor affect the mode spacing?
10. 共聚焦顯微鏡如何用針孔拒絕離焦光，它突破的是對比度還是繞射極限？
   How does a confocal microscope use a pinhole to reject out-of-focus light, and is what it improves the contrast or the diffraction limit?

## 核心方程 / Core Equations

折射定律中，入射角與折射角都從法線量起，折射率為無量綱量：
In the law of refraction, the angles of incidence and refraction are both measured from the normal, and the refractive index is dimensionless:

$$n_1 \sin\theta_1 = n_2 \sin\theta_2$$

符號解釋：下標一與二代表入射與折射介質，角度單位為弧度或度但須一致。
Symbol explanation: the subscripts one and two denote the incident and refracting media, and the angles are in radians or degrees but must be consistent.
極限檢查：兩介質折射率相等時角度不變；入射角為零時不偏折。
Limit check: when the two media have equal refractive indices the angle is unchanged; at zero angle of incidence there is no bending.

費馬原理寫成光程變分為零，光程單位為長度：
Fermat's principle is written as the variation of the optical path length being zero, and the optical path length has units of length:

$$\delta \int n \, ds = 0$$

符號解釋：折射率乘路程元再積分，變分符號表示對路徑作一階擾動。
Symbol explanation: the refractive index times the path element is integrated, and the variation symbol denotes a first-order perturbation of the path.
它同時包含反射與折射，是幾何光學的統一出發點。
It contains both reflection and refraction and is the unified starting point of geometric optics.

薄透鏡成像公式採用實物實像為正的約定：
The thin-lens imaging formula adopts the convention that a real object and a real image are positive:

$$\frac{1}{s} + \frac{1}{s'} = \frac{1}{f}$$

符號解釋：物距、像距與焦距單位相同，必須同用米或毫米。
Symbol explanation: the object distance, image distance, and focal length have the same units and must all be in metres or all in millimetres.
極限檢查：物距趨向無限時像距趨向焦距，與平行光聚焦一致。
Limit check: as the object distance tends to infinity the image distance tends to the focal length, consistent with parallel light focusing.

雙束干涉強度含交叉項，相位差決定亮暗：
The intensity of two-beam interference contains a cross term, and the phase difference determines bright and dark:

$$I = I_1 + I_2 + 2\sqrt{I_1 I_2}\cos\delta$$

符號解釋：強度單位為瓦每平方米，相位差為無量綱弧度。
Symbol explanation: the intensity is in watts per square metre, and the phase difference is in dimensionless radians.
等強度且相位差為零時強度為單束四倍，總功率仍守恆因暗處補償。
At equal intensities and zero phase difference the intensity is four times that of a single beam, and total power is still conserved because the dark places compensate.

單縫夫琅和費繞射強度由 sinc 函數平方給出：
The single-slit Fraunhofer diffraction intensity is given by the square of the sinc function:

$$I(\theta) = I_0 \left(\frac{\sin\beta}{\beta}\right)^2, \quad \beta = \frac{\pi a}{\lambda}\sin\theta$$

符號解釋：縫寬與波長單位相同，比值無量綱，角度從光軸量起。
Symbol explanation: the slit width and wavelength have the same units, their ratio is dimensionless, and the angle is measured from the optical axis.
第一暗紋在正弦值等於波長除縫寬處，縫越窄圖樣越寬。
The first dark fringe is where the sine equals the wavelength divided by the slit width; the narrower the slit, the wider the pattern.

光柵方程決定各級衍射角方向：
The grating equation determines the diffraction angle of each order:

$$d\sin\theta_m = m\lambda$$

符號解釋：光柵常數為相鄰刻線間距，級次為整數。
Symbol explanation: the grating constant is the spacing between adjacent grooves, and the order is an integer.
右邊絕對值不能超過光柵常數，否則該級次不存在。
The absolute value of the right-hand side cannot exceed the grating constant, otherwise that order does not exist.

圓孔繞射第一暗環的角半徑由艾里圖樣給出：
The angular radius of the first dark ring in circular-aperture diffraction is given by the Airy pattern:

$$\theta_{\min} = 1.22\frac{\lambda}{D}$$

符號解釋：孔徑直徑與波長同單位，角度以弧度計且很小。
Symbol explanation: the aperture diameter and wavelength have the same units, and the angle is measured in radians and is small.
望遠鏡口徑加倍，角解析度改善一倍，與直覺一致。
Doubling a telescope's aperture improves its angular resolution by a factor of two, consistent with intuition.

馬呂斯定律描述線偏振光通過檢偏器後的強度：
Malus's law describes the intensity of linearly polarized light after passing through an analyser:

$$I = I_0\cos^2\theta$$

符號解釋：角度為入射偏振方向與檢偏器透光軸夾角。
Symbol explanation: the angle is the angle between the incident polarization direction and the analyser's transmission axis.
角度九十度時理想強度為零，實際偏振片有消光比下限。
At an angle of ninety degrees the ideal intensity is zero, and a real polariser has a lower limit set by its extinction ratio.

相干長度與頻率寬度成反比：
The coherence length is inversely proportional to the frequency width:

$$l_c \approx \frac{c}{\Delta\nu} \approx \frac{\lambda^2}{\Delta\lambda}$$

符號解釋：光速除頻率寬度得長度，第二式適用窄帶近似。
Symbol explanation: the speed of light divided by the frequency width gives a length, and the second expression applies in the narrowband approximation.
白光頻寬大，相干長度只有微米量級，所以薄膜顏色對厚度敏感。
White light has a large bandwidth and a coherence length of only the order of micrometres, so thin-film colours are sensitive to thickness.

光子能量與頻率成正比，Planck (1901) 與 Einstein (1905) 的核心關係：
The photon energy is proportional to the frequency, the core relation of Planck (1901) and Einstein (1905):

$$E = h\nu = \frac{hc}{\lambda}$$

符號解釋：普朗克常數單位焦耳秒，頻率單位赫茲，乘積為焦耳。
Symbol explanation: Planck's constant is in joule-seconds and the frequency in hertz, so their product is in joules.
波長越短光子能量越高，藍光光子能量約為紅光的一點六倍。
The shorter the wavelength, the higher the photon energy; a blue photon has about 1.6 times the energy of a red photon.

## Deep Dive 1：幾何光學與成像 Geometric Optics and Imaging

幾何光學把光看成光線，規則只有反射與折射，卻能設計複雜鏡頭。
Geometric optics treats light as rays, with only the rules of reflection and refraction, yet it can design complex lenses.
平面折射成像、球面折射、薄透鏡與厚透鏡都可由同一近軸近似推出。
Plane refraction imaging, spherical refraction, thin lenses, and thick lenses can all be derived from the same paraxial approximation.
近軸近似要求角度小，正弦與正切近似等於角度本身，單位為弧度。
The paraxial approximation requires small angles, with sine and tangent approximately equal to the angle itself, in radians.
超出近軸範圍就出現球差、彗差、像散等像差，需要非球面與多片組合修正。
Beyond the paraxial range, aberrations such as spherical aberration, coma, and astigmatism appear, requiring aspheric surfaces and multi-element combinations to correct them.
色差來自折射率隨波長改變，消色差透鏡用不同色散材料互相補償。
Chromatic aberration comes from the refractive index changing with wavelength, and an achromatic lens uses materials of different dispersion to compensate each other.
全內反射發生在光由高折射率射向低折射率且入射角大於臨界角時，
臨界角正弦等於低折射率除高折射率；光纖正是靠此把光困在纖芯。
Total internal reflection occurs when light travels from a higher to a lower refractive index and the angle of incidence exceeds the critical angle, whose sine equals the lower refractive index divided by the higher; an optical fibre relies on exactly this to confine light in the core.
但全內反射時低折射率一側仍有倏逝場，衰減長度約波長量級，
這使稜鏡耦合、近場顯微與表面等離子體傳感成為可能。
But during total internal reflection there is still an evanescent field on the lower-index side, with a decay length of about the order of the wavelength, which makes prism coupling, near-field microscopy, and surface-plasmon sensing possible.
工程上先定焦距、視場與光圈，再用光線追跡優化像差與公差。
In engineering, one first sets the focal length, field of view, and aperture, then uses ray tracing to optimise aberrations and tolerances.
記住光圈數越小進光越多、景深越淺、像差通常越難修正。
Remember that a smaller f-number lets in more light, gives a shallower depth of field, and usually makes aberrations harder to correct.

```mermaid
sequenceDiagram
  participant Source
  participant Lens
  participant Sensor
  Source->>Lens: Parallel rays
  Lens->>Sensor: Focus at focal plane
  Source->>Lens: Off axis rays
  Lens->>Sensor: Shifted image point
```

## Deep Dive 2：干涉與干涉儀 Interference and Interferometers

干涉儀把路程差轉成條紋，靈敏度可達波長的千分之一以下。
An interferometer turns a path difference into fringes, with a sensitivity that can reach below one-thousandth of a wavelength.
邁克耳孫干涉儀用分束器把光分成兩臂再合併，移動一臂鏡面改變光程差。
A Michelson interferometer uses a beam splitter to divide the light into two arms and recombine them; moving one arm's mirror changes the optical path difference.
馬赫—曾德爾干涉儀兩臂分開更遠，適合量測折射率與相位物體。
In a Mach-Zehnder interferometer the two arms are separated further, making it suitable for measuring refractive index and phase objects.
法布里—珀羅干涉儀靠多光束干涉得到尖銳透射峰，用作濾光與雷射腔。
A Fabry-Perot interferometer uses multiple-beam interference to obtain sharp transmission peaks and serves as a filter and a laser cavity.
薄膜干涉中反射相位跳變至關重要：由低折射率反射到高折射率時相位翻轉半波。
In thin-film interference the reflection phase jump is crucial: on reflection from a lower to a higher refractive index the phase flips by half a wave.
增透膜利用四分之一波長厚度使兩反射光相消，條件同時涉及折射率匹配。
An antireflection coating uses a quarter-wavelength thickness to make the two reflected beams cancel, a condition that also involves refractive-index matching.
白光下看到的油膜顏色，是不同波長在不同厚度處相長的結果。
The oil-film colours seen in white light are the result of different wavelengths adding constructively at different thicknesses.
量測時條紋可見度下降提示相干性不足、偏振不正交或振動過大。
A fall in fringe visibility during measurement indicates insufficient coherence, polarization that is not orthogonal, or excessive vibration.
LIGO 量測的是差分臂長變化，靠多次反射放大有效光程與精密隔振。
LIGO measures the differential change in arm length, relying on multiple reflections to amplify the effective optical path and on precise vibration isolation.
初學者常把條紋移動一格誤作鏡面移動一波長，實際邁克耳孫中是半波長，
因為光往返兩次，光程改變是鏡面位移的兩倍。
Beginners often mistake a fringe shift of one fringe for a mirror movement of one wavelength; in a Michelson interferometer it is actually half a wavelength, because the light makes a round trip and the optical path change is twice the mirror displacement.

```mermaid
stateDiagram-v2
  [*] --> Split
  Split --> ArmOne
  Split --> ArmTwo
  ArmOne --> Recombine
  ArmTwo --> Recombine
  Recombine --> Bright
  Recombine --> Dark
```

## Deep Dive 3：繞射與傅里葉光學 Diffraction and Fourier Optics

繞射不是孔徑邊緣把光「弄彎」的神秘效應，而是有限孔徑截斷波前的必然結果。
Diffraction is not the mysterious effect of an aperture edge “bending” the light, but the inevitable result of a finite aperture truncating the wavefront.
夫琅和費區距離遠或在透鏡焦平面觀察，圖樣是孔徑的傅里葉變換。
In the Fraunhofer region, at large distance or observed in a lens's focal plane, the pattern is the Fourier transform of the aperture.
菲涅耳區距離近，圖樣隨距離演化，圓孔中心可亮可暗，取決於菲涅耳數。
In the Fresnel region the distance is short, the pattern evolves with distance, and the centre of a circular aperture can be bright or dark depending on the Fresnel number.
菲涅耳波帶片利用半波帶相長聚焦，效率低但可用於 X 光與太赫茲。
A Fresnel zone plate uses half-wave zones adding constructively to focus; its efficiency is low but it can be used for X-rays and terahertz waves.
光柵把不同波長分到不同角度，解析本領隨總刻線數與級次增加，
但高級次會與相鄰級次重疊，自由光譜範圍因此變小，需交叉色散。
A grating separates different wavelengths into different angles, and its resolving power increases with the total number of grooves and the order, but high orders overlap with adjacent orders, so the free spectral range becomes smaller and cross-dispersion is needed.
阿貝成像理論說物體的空間頻率先在透鏡後焦面分開，再重組為像，
擋住零級會得到暗場像，移動相位板可把相位物變成強度對比。
Abbe's imaging theory says that an object's spatial frequencies are first separated in the lens's back focal plane and then recombined into an image; blocking the zero order gives a dark-field image, and shifting a phase plate can turn a phase object into intensity contrast.
全息由 Gabor (1948) 提出，記錄物光與參考光干涉圖，同時保存振幅與相位，
再用參考光照明即可重建三維波前；數碼全息則以感測器加計算重建取代底片。
Holography was proposed by Gabor (1948): recording the interference pattern of object light and reference light preserves both amplitude and phase at once, and illuminating it again with the reference light reconstructs the three-dimensional wavefront; digital holography replaces the photographic plate with a sensor plus computational reconstruction.
理解傅里葉光學後，濾波、壓縮感知與計算成像都變成同一語言的不同應用。
Once Fourier optics is understood, filtering, compressive sensing, and computational imaging all become different applications of the same language.

```mermaid
graph LR
  A[Aperture field] --> B[Fourier transform]
  B --> C[Focal plane]
  C --> D[Spatial filter]
  D --> E[Inverse transform]
  E --> F[Image]
```

## Deep Dive 4：偏振與雙折射 Polarization and Birefringence

線偏振、圓偏振與橢圓偏振是兩個正交分量振幅與相位差的不同組合。
Linear, circular, and elliptical polarization are different combinations of the amplitudes and phase difference of two orthogonal components.
相位差為零或半波時是線偏振，振幅相等且相位差四分之一波時是圓偏振。
A phase difference of zero or half a wave gives linear polarization, and equal amplitudes with a phase difference of a quarter wave give circular polarization.
波片利用雙折射使快軸與慢軸分量累積不同相位，厚度決定延遲量。
A wave plate uses birefringence to make the fast-axis and slow-axis components accumulate different phases, and its thickness determines the retardation.
四分之一波片加線偏振片組成圓偏振器，反過來可把圓偏振變回線偏振。
A quarter-wave plate plus a linear polariser forms a circular polariser, and in reverse it can turn circular polarization back into linear polarization.
光隔離器用磁光法拉第旋轉加偏振片，讓光單向通過，保護雷射不受回光干擾。
An optical isolator uses magneto-optic Faraday rotation plus a polariser to let light pass in one direction only, protecting the laser from back-reflected light.
液晶顯示靠電場改變液晶分子取向，從而改變偏振旋轉與透光率。
A liquid-crystal display uses an electric field to change the orientation of the liquid-crystal molecules, thereby changing the polarization rotation and the transmittance.
應力使透明材料產生雙折射，偏振光檢測可無損顯示應力分布。
Stress makes a transparent material birefringent, and polarized-light inspection can display the stress distribution non-destructively.
天空偏振來自瑞利散射，昆蟲與航海儀器都利用它定向。
Sky polarization comes from Rayleigh scattering, and both insects and nautical instruments use it for orientation.
量測偏振時要報告完整斯托克斯參量，只報強度會丟失方向與旋向資訊。
When measuring polarization, report the full Stokes parameters; reporting only the intensity loses the direction and handedness information.
龐加萊球把所有完全偏振態映射到球面，正交態位於對蹠點，幾何非常直觀。
The Poincare sphere maps all fully polarized states onto a sphere, with orthogonal states at antipodal points; the geometry is very intuitive.

```mermaid
pie title Polarization examples
  "Linear" : 40
  "Circular" : 25
  "Elliptical" : 20
  "Unpolarized" : 15
```

## Deep Dive 5：相干性、雷射與現代光學 Coherence and Lasers

相干性分時間與空間兩面：前者看頻寬，後者看光源角大小。
Coherence has temporal and spatial aspects: the former concerns bandwidth, the latter the angular size of the source.
熱光源頻寬大、相干長度短；雷射靠受激輻射與諧振腔選模，線寬極窄。
A thermal source has a large bandwidth and a short coherence length; a laser, relying on stimulated emission and cavity mode selection, has an extremely narrow linewidth.
Maiman (1960) 實現第一台紅寶石雷射，關鍵是粒子數反轉與光學諧振腔。
Maiman (1960) realised the first ruby laser, the keys being population inversion and an optical resonator.
腔模間距由腔長決定，增益曲線決定哪些模式能起振，模式競爭決定單模或多模。
The cavity mode spacing is determined by the cavity length, the gain curve determines which modes can oscillate, and mode competition determines single-mode or multimode operation.
雷射不是「更亮的燈」：它的方向性、相干性與可聚焦性來自同一物理。
A laser is not a “brighter lamp”: its directionality, coherence, and focusability come from the same physics.
聚焦光斑大小受繞射限制，功率密度卻可高到切割、焊接與誘發非線性效應。
The focused spot size is limited by diffraction, yet the power density can be high enough for cutting, welding, and inducing nonlinear effects.
非線性光學中折射率隨強度改變，出現自聚焦、倍頻與光學參量放大。
In nonlinear optics the refractive index changes with intensity, giving rise to self-focusing, frequency doubling, and optical parametric amplification.
光纖通信用低損耗窗口與摻鉺放大器，把相干光源變成全球資訊基礎設施。
Fibre-optic communication uses low-loss windows and erbium-doped amplifiers to turn coherent sources into a global information infrastructure.
共聚焦與雙光子顯微鏡用點掃描與非線性激發提高光學切片能力，
但橫向解析度仍受繞射與信噪比限制，宣稱突破極限時要看判據與樣本條件。
Confocal and two-photon microscopes use point scanning and nonlinear excitation to improve optical sectioning, but lateral resolution is still limited by diffraction and signal-to-noise ratio; when a claim of breaking the limit is made, look at the criterion and the sample conditions.
超分辨技術如受激發射損耗與單分子定位，是用時間或開關資訊換取空間解析度。
Super-resolution techniques such as stimulated emission depletion and single-molecule localisation trade temporal or switching information for spatial resolution.

```mermaid
gantt
  title Optics milestones
  dateFormat YYYY
  section Wave theory
  Huygens treatise :1690, 1y
  Fresnel memoir :1818, 1y
  section Modern
  Einstein photon :1905, 1y
  Gabor holography :1948, 1y
  Maiman laser :1960, 1y
```

```mermaid
classDiagram
  class LightSource
  class Lens
  class Detector
  LightSource --> Lens
  Lens --> Detector
```

## 詳解 / Solutions

### 詳解 1：薄透鏡成像

步驟一，寫公式並統一單位：物距零點三零米，焦距零點一零米。
Step one: write the formula and unify the units: the object distance is 0.30 m and the focal length is 0.10 m.
步驟二，代入倒數關係，像距倒數等於焦距倒數減物距倒數。
Step two: substitute into the reciprocal relation; the reciprocal of the image distance equals the reciprocal of the focal length minus the reciprocal of the object distance.
計算得每米十減三點三三等於六點六七，像距約零點一五米。
The calculation gives 10 per metre minus 3.33 equals 6.67, so the image distance is about 0.15 m.
步驟三，放大率等於負像距除物距，約負零點五，負號表示倒立。
Step three: the magnification equals minus the image distance divided by the object distance, about -0.5, the minus sign indicating inversion.
單位檢查：倒數單位為每米，相減合理；結果為米。
Unit check: the reciprocal unit is per metre, so the subtraction is consistent; the result is in metres.
極限檢查：物距趨向無限，像距趨向零點一零米焦距，正確。
Limit check: as the object distance tends to infinity, the image distance tends to the 0.10 m focal length, which is correct.
誤差來源：透鏡厚度、主平面位置與近軸近似，近物時更明顯。
Sources of error: lens thickness, principal-plane position, and the paraxial approximation, more pronounced for near objects.

### 詳解 2：雙縫條紋間距

步驟一，相位差由路程差決定，亮紋條件是路程差為波長整數倍。
Step one: the phase difference is determined by the path difference, and the bright-fringe condition is that the path difference is an integer multiple of the wavelength.
步驟二，小角度下路程差近似縫距乘角度，屏上位置近似距離乘角度。
Step two: at small angles the path difference is approximately the slit separation times the angle, and the position on the screen is approximately the distance times the angle.
步驟三，相鄰亮紋間距等於波長乘屏距除縫距。
Step three: the spacing between adjacent bright fringes equals the wavelength times the screen distance divided by the slit separation.
代入波長六百三十三奈米、屏距一點零米、縫距零點二五毫米。
Substitute a wavelength of 633 nm, a screen distance of 1.0 m, and a slit separation of 0.25 mm.
計算得間距約二點五毫米，與實驗室常見尺度一致。
The calculation gives a spacing of about 2.5 mm, consistent with the scale commonly seen in the laboratory.
單位檢查：奈米乘米除毫米，換算後為毫米，量綱為長度。
Unit check: nanometres times metres divided by millimetres converts to millimetres, with the dimension of length.
極限檢查：縫距加倍間距減半；波長越長間距越大，紅光條紋較疏。
Limit check: doubling the slit separation halves the spacing; the longer the wavelength, the larger the spacing, so red-light fringes are more widely spaced.

### 詳解 3：單縫第一暗紋

步驟一，把縫分成兩半，上下半對應點路程差半波長時相消。
Step one: divide the slit into two halves; when corresponding points in the upper and lower halves differ in path by half a wavelength, they cancel.
步驟二，第一暗紋條件為縫寬乘正弦角度等於波長。
Step two: the first dark-fringe condition is that the slit width times the sine of the angle equals the wavelength.
代入縫寬零點一零毫米、波長五百五十奈米，比值為零點零零五五。
Substitute a slit width of 0.10 mm and a wavelength of 550 nm; the ratio is 0.0055.
步驟三，小角度近似下角度約零點零零五五弧度，即零點三二度。
Step three: in the small-angle approximation the angle is about 0.0055 rad, that is, 0.32 degrees.
屏距一點零米時第一暗紋離中心約五點五毫米，中央亮紋寬約十一毫米。
At a screen distance of 1.0 m the first dark fringe is about 5.5 mm from the centre, and the central bright fringe is about 11 mm wide.
單位檢查：角度無量綱，乘距離得長度。
Unit check: the angle is dimensionless, and multiplied by a distance it gives a length.
誤差檢查：角度小，正弦近似誤差遠小於量測誤差，可放心使用。
Error check: the angle is small and the sine-approximation error is far smaller than the measurement error, so it can be used with confidence.

### 詳解 4：光柵解析本領

步驟一，解析本領定義為波長除可分辨最小波長差。
Step one: resolving power is defined as the wavelength divided by the smallest resolvable wavelength difference.
步驟二，瑞利判據要求一波長主極大落在另一波長第一極小處。
Step two: the Rayleigh criterion requires the principal maximum of one wavelength to fall on the first minimum of the other wavelength.
步驟三，推導得解析本領等於級次乘被照亮刻線總數。
Step three: derivation gives the resolving power equal to the order times the total number of illuminated grooves.
例：每毫米六百線、照亮寬度二十毫米，總刻線一萬二千。
Example: 600 lines per millimetre and an illuminated width of 20 mm give a total of 12,000 grooves.
一級工作時解析本領一萬二千，五百五十奈米處可分辨約零點零四六奈米。
Working in first order, the resolving power is 12,000, and at 550 nm about 0.046 nm can be resolved.
單位檢查：解析本領無量綱，波長差與波長同單位。
Unit check: resolving power is dimensionless, and the wavelength difference has the same units as the wavelength.
極限檢查：只照亮一半光柵，解析本領減半，實驗中要讓光束充滿光柵。
Limit check: illuminating only half the grating halves the resolving power; in an experiment, let the beam fill the grating.

### 詳解 5：顯微鏡解析度與數值孔徑

步驟一，數值孔徑等於介質折射率乘收集半角正弦。
Step one: the numerical aperture equals the medium's refractive index times the sine of the collection half-angle.
步驟二，瑞利判據下最小可分辨距離約零點六一波長除數值孔徑。
Step two: under the Rayleigh criterion the smallest resolvable distance is about 0.61 times the wavelength divided by the numerical aperture.
代入波長五百五十奈米、油鏡數值孔徑一點四。
Substitute a wavelength of 550 nm and an oil-immersion objective numerical aperture of 1.4.
計算得約二百四十奈米，接近可見光顯微鏡的實際極限。
The calculation gives about 240 nm, close to the practical limit of a visible-light microscope.
單位檢查：波長除無量綱量仍為長度。
Unit check: a wavelength divided by a dimensionless quantity is still a length.
極限檢查：數值孔徑增大解析度改善，但景深變淺、工作距離變短。
Limit check: a larger numerical aperture improves resolution, but the depth of field becomes shallower and the working distance shorter.
誤差來源：像差、樣本折射率失配與信噪比，理論值通常達不到。
Sources of error: aberrations, sample refractive-index mismatch, and signal-to-noise ratio; the theoretical value is usually not reached.

### 詳解 6：四分之一波片

步驟一，入射線偏振與快軸成四十五度，分解為等振幅兩分量。
Step one: the incident linear polarization makes forty-five degrees with the fast axis and decomposes into two components of equal amplitude.
步驟二，波片使慢軸分量延遲四分之一波長，相位差九十度。
Step two: the wave plate delays the slow-axis component by a quarter wavelength, a phase difference of ninety degrees.
步驟三，等振幅加九十度相位差合成圓偏振，旋向由延遲符號決定。
Step three: equal amplitudes plus a ninety-degree phase difference combine into circular polarization, whose handedness is determined by the sign of the retardation.
若入射角度改為三十度，兩分量振幅不等，結果為橢圓偏振。
If the incidence angle is changed to thirty degrees, the two component amplitudes are unequal and the result is elliptical polarization.
單位檢查：相位差以弧度或波長分數表示，不可與長度混淆。
Unit check: a phase difference is expressed in radians or as a fraction of a wavelength and must not be confused with a length.
極限檢查：波片轉九十度，快慢軸互換，圓偏振旋向反轉。
Limit check: rotating the wave plate by ninety degrees swaps the fast and slow axes and reverses the handedness of the circular polarization.
誤差來源：波片只對設計波長是四分之一波，寬帶光需消色差設計。
Source of error: a wave plate is a quarter-wave plate only at its design wavelength; broadband light needs an achromatic design.

### 詳解 7：相干長度估算

步驟一，用波長平方除波長寬度估算相干長度。
Step one: estimate the coherence length using the wavelength squared divided by the wavelength width.
白光中心波長五百五十奈米，寬度約三百奈米。
White light has a central wavelength of 550 nm and a width of about 300 nm.
計算得相干長度約一微米，所以只有薄膜與近零光程差才見彩色條紋。
The calculation gives a coherence length of about 1 micrometre, so coloured fringes are seen only with thin films and near-zero optical path difference.
氦氖雷射線寬若為一兆赫，相干長度約三百米，干涉儀臂差可很大。
If a helium-neon laser has a linewidth of 1 MHz, its coherence length is about 300 m, so the interferometer arm difference can be very large.
單位檢查：奈米平方除奈米得奈米，換算為微米正確。
Unit check: nanometres squared divided by nanometres gives nanometres, correctly converting to micrometres.
極限檢查：頻寬趨向零相干長度趨向無限，與理想單色光一致。
Limit check: as the bandwidth tends to zero the coherence length tends to infinity, consistent with ideal monochromatic light.
誤差提醒：不同定義有二倍因子，報告時要註明所用定義。
Error reminder: different definitions differ by a factor of two, so state the definition used when reporting.

### 詳解 8：全內反射臨界角

步驟一，臨界角正弦等於低折射率除高折射率。
Step one: the sine of the critical angle equals the lower refractive index divided by the higher refractive index.
玻璃折射率一點五零，空氣約一點零零，比值零點六六七。
Glass has a refractive index of 1.50 and air about 1.00, giving a ratio of 0.667.
步驟二，取反正弦得臨界角約四十一點八度，從法線量起。
Step two: taking the inverse sine gives a critical angle of about 41.8 degrees, measured from the normal.
入射角四十五度的直角稜鏡因此能全反射，常用作反射鏡替代品。
A right-angle prism at a forty-five-degree angle of incidence can therefore totally reflect and is commonly used as a mirror substitute.
單位檢查：角度單位度與弧度不可混用，計算器模式要確認。
Unit check: degrees and radians must not be mixed; confirm the calculator mode.
極限檢查：兩折射率接近時臨界角趨向九十度，全反射越來越難。
Limit check: as the two refractive indices approach each other the critical angle tends to ninety degrees and total reflection becomes ever harder.
誤差來源：表面污染與倏逝場耦合會降低反射率，稜鏡面要保持潔淨。
Source of error: surface contamination and evanescent-field coupling reduce the reflectivity, so the prism faces must be kept clean.

### 詳解 9：增透膜厚度

步驟一，膜上下表面反射光要相消，光程差需半波長。
Step one: the light reflected from the film's upper and lower surfaces must cancel, so the optical path difference must be half a wavelength.
考慮一次相位翻轉，四分之一波長光學厚度滿足條件。
Taking one phase flip into account, a quarter-wavelength optical thickness satisfies the condition.
步驟二，物理厚度等於波長除四倍膜折射率。
Step two: the physical thickness equals the wavelength divided by four times the film's refractive index.
設計波長五百五十奈米、氟化鎂折射率一點三八。
The design wavelength is 550 nm and magnesium fluoride has a refractive index of 1.38.
計算得厚度約一百奈米，與實際鍍膜量級一致。
The calculation gives a thickness of about 100 nm, consistent with the scale of real coatings.
單位檢查：波長除無量綱得長度，結果為奈米。
Unit check: a wavelength divided by a dimensionless quantity gives a length, and the result is in nanometres.
極限檢查：波長偏離設計值反射率上升，所以鏡頭反光常呈紫綠色。
Limit check: as the wavelength departs from the design value the reflectivity rises, which is why lens reflections often appear purple-green.
誤差來源：入射角改變有效光程，寬角度鏡頭需多層膜設計。
Source of error: the angle of incidence changes the effective optical path, and wide-angle lenses need multilayer designs.

### 詳解 10：望遠鏡角解析度

步驟一，用一點二二波長除口徑估算第一暗環角半徑。
Step one: estimate the angular radius of the first dark ring using 1.22 times the wavelength divided by the aperture.
口徑零點二零米，波長五百五十奈米。
The aperture is 0.20 m and the wavelength is 550 nm.
計算得角度約三點四乘十的負六次方弧度，約零點六九角秒。
The calculation gives an angle of about 3.4 times ten to the power of minus six radians, about 0.69 arcseconds.
步驟二，換算時一弧度等於二十萬六千二百六十五角秒，要寫明。
Step two: in the conversion, one radian equals 206,265 arcseconds, and this must be stated.
單位檢查：波長除口徑無量綱，即弧度。
Unit check: a wavelength divided by an aperture is dimensionless, that is, in radians.
極限檢查：口徑加倍角解析度改善一倍，但大氣視寧度常先成為瓶頸。
Limit check: doubling the aperture improves the angular resolution by a factor of two, but atmospheric seeing often becomes the bottleneck first.
誤差來源：大氣湍流、光學像差與探測器採樣，自適應光學可部分修正。
Sources of error: atmospheric turbulence, optical aberrations, and detector sampling; adaptive optics can partially correct these.

## 實驗與工程提示 / Laboratory and Engineering Notes

做干涉實驗先查相干性、偏振與機械穩定性，再懷疑公式。
When doing an interference experiment, first check coherence, polarization, and mechanical stability before suspecting the formula.
量測條紋間距要用多條紋總距離除以間隔數，減少讀數誤差。
To measure fringe spacing, use the total distance across many fringes divided by the number of intervals, reducing reading error.
雷射實驗必須戴對應波長護目鏡，絕不可直視或用鏡面反射入眼。
In laser experiments you must wear goggles for the corresponding wavelength and must never look directly at the beam or reflect it into the eye with a mirror surface.
光學平台上光束高度保持一致，調整鏡架時一次只動一個自由度。
Keep the beam height consistent on the optical bench, and when adjusting a mirror mount move only one degree of freedom at a time.
記錄數據時寫波長、溫度、距離與儀器型號，方便日後追溯系統誤差。
When recording data, write down the wavelength, temperature, distances, and instrument model, to make later tracing of systematic errors easier.
工程設計要在解析度、視場、體積、成本與公差之間取捨，沒有全能鏡頭。
Engineering design must trade off resolution, field of view, volume, cost, and tolerances; there is no all-powerful lens.

## 一頁總結 / One-Page Summary

光學的核心是相位：路徑決定相位，相位決定疊加，疊加決定強度分布。
The core of optics is phase: the path determines the phase, the phase determines the superposition, and the superposition determines the intensity distribution.
幾何光學是波長趨向零的近似，費馬原理統一反射與折射。
Geometric optics is the approximation as the wavelength tends to zero, and Fermat's principle unifies reflection and refraction.
干涉量測相位差，繞射顯示孔徑的傅里葉變換，兩者同源於疊加。
Interference measures phase differences and diffraction displays the Fourier transform of the aperture; both originate from superposition.
偏振描述電場方向，波片與雙折射控制兩分量相位差。
Polarization describes the electric-field direction, and wave plates and birefringence control the phase difference between the two components.
相干性決定條紋可見度，雷射以受激輻射與諧振腔獲得窄線寬與方向性。
Coherence determines fringe visibility, and a laser obtains a narrow linewidth and directionality through stimulated emission and a resonator.
解析度受繞射限制，數值孔徑與口徑越大越好，但景深與像差隨之而來。
Resolution is limited by diffraction; a larger numerical aperture and aperture are better, but depth of field and aberrations come with them.
每條公式都要查單位、極限與近似條件，這是本課最重要的習慣。
Every formula must be checked for units, limits, and approximation conditions; this is the most important habit in this course.
記住五個模型：次波疊加、駐定光程、干涉交叉項、傅里葉孔徑、二維偏振態。
Remember the five models: secondary-wavelet superposition, stationary optical path, the interference cross term, the Fourier aperture, and the two-dimensional polarization state.

## 延伸閱讀 / Further Reading

- Hecht, Optics — 概念清晰，適合本科主線與習題訓練。
- Born and Wolf, Principles of Optics — 波動光學與相干理論的權威參考。
- Goodman, Introduction to Fourier Optics — 傅里葉光學與成像系統。
- Saleh and Teich, Fundamentals of Photonics — 光子學、雷射與光纖的橋樑教材。
- Feynman Lectures on Physics, Volume I, chapters on optics — 以路徑觀點理解費馬原理。
- MIT OpenCourseWare 8.03 Waves and Vibrations — 波動與光學的公開課程材料。
