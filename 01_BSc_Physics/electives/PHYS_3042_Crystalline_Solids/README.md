# PHYS 3042 — Structure and Properties of Crystalline Solids 晶體固體的結構與性質

> HKUST BSc Physics elective · Bilingual 深度自學檔案 · 中英對照

HKUST BSc Physics elective · Bilingual in-depth self-study file · Chinese–English parallel text.

## 導論 Introduction

晶體固體物理用一個思想統一了力學、電學、熱學與光學性質：原子按週期性排列。週期性給出布拉菲格子與倒易空間，決定 X 射線衍射圖樣、電子能帶與聲子譜。Laue（1912）以晶體作光柵證實 X 射線的波動性；Bragg 父子（1913）給出簡潔的衍射條件；Bloch（1928）證明週期勢中的電子態是調幅平面波；Shechtman 等人（1984）發現準晶，迫使「晶體」定義由週期性放寬為具有銳利衍射圖樣的固體。

Crystalline solid physics unifies mechanical, electrical, thermal and optical properties with one idea: atoms are arranged periodically. Periodicity yields Bravais lattices and reciprocal space, and determines X-ray diffraction patterns, electron bands and phonon spectra. Laue (1912) used a crystal as a grating to prove the wave nature of X-rays; the Braggs (1913), father and son, gave the simple diffraction condition; Bloch (1928) proved that electron states in a periodic potential are modulated plane waves; Shechtman and collaborators (1984) discovered quasicrystals, forcing the definition of "crystal" to be relaxed from periodicity to a solid with a sharp diffraction pattern.

本檔案的五個深入主題是：布拉菲格子與對稱性、倒易格子與布里淵區、X 射線衍射與結構因子、電子能帶理論、晶格動力學與聲子。學習方法是每個抽象概念配一個可手算的例子：面心立方結構因子、銅的費米能、一維雙原子鏈色散，並用 VESTA 或 Python 模擬粉末衍射圖樣驗證手算。

The five deep dives in this file are: Bravais lattices and symmetry, reciprocal lattices and Brillouin zones, X-ray diffraction and structure factors, electron band theory, and lattice dynamics and phonons. The learning method is to pair each abstract concept with an example that can be worked by hand: the face-centred cubic structure factor, the Fermi energy of copper, and the dispersion of a one-dimensional diatomic chain, and to verify the hand calculations by simulating powder diffraction patterns with VESTA or Python.

## 雙語概念表 Bilingual Concept Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Bravais lattice | 布拉菲格子 | 平移對稱的無限點陣 |
| Unit cell | 單胞 | 重複堆砌成晶體的最小單元 |
| Basis | 基元 | 附著於每個格點的原子組 |
| Reciprocal lattice | 倒易格子 | 波矢空間中的對偶格子 |
| Brillouin zone | 布里淵區 | 倒易空間的 Wigner–Seitz 單胞 |
| Structure factor | 結構因子 | 單胞散射振幅的相干疊加 |
| Systematic absence | 系統消光 | 結構因子為零造成的缺峰 |
| Bloch theorem | Bloch 定理 | 週期勢本徵態為調幅平面波 |
| Band gap | 能隙 | 禁止電子態存在的能量區間 |
| Effective mass | 有效質量 | 能帶曲率給出的慣性量度 |
| Fermi surface | 費米面 | 動量空間中佔據與未佔據的分界 |
| Phonon | 聲子 | 晶格振動的量子 |
| Umklapp process | 倒逆過程 | 動量轉移一個倒格矢的散射 |
| Debye temperature | 德拜溫度 | 聲子譜截止的特徵溫度 |
| Space group | 空間群 | 230 種晶體對稱群 |

## 問題 1：5 個核心心智模型 Five Core Mental Models

### 模型一：對稱性決定一切 Symmetry determines everything

Neumann 原理指出，晶體的每個物理性質張量必須在晶體全部對稱操作下不變。由此在做任何計算前，已可預言哪些張量分量為零、哪些相等。230 個空間群窮盡了三維晶體的全部對稱可能性，分類先於計算。

Neumann's principle states that every physical property tensor of a crystal must be invariant under all of the crystal's symmetry operations. From this, before any calculation is done, one can already predict which tensor components vanish and which are equal. The 230 space groups exhaust all the possibilities for symmetry in three-dimensional crystals; classification comes before calculation.

### 模型二：倒易空間是自然語言 Reciprocal space is the natural language

衍射圖樣直接呈現倒易格子，Bloch 態以波矢 $\mathbf{k}$ 標記，聲子色散在布里淵區內繪製。實空間看原子位置，倒易空間看波的傳播與散射；凝聚態物理的大部分推理在倒易空間進行。

Diffraction patterns directly display the reciprocal lattice, Bloch states are labelled by the wavevector $\mathbf{k}$, and phonon dispersion is plotted within the Brillouin zone. In real space one sees atomic positions; in reciprocal space one sees the propagation and scattering of waves; most of the reasoning in condensed matter physics is carried out in reciprocal space.

### 模型三：結構因子決定強度 Structure factor determines intensity

衍射峰位置由格子幾何決定，強度由結構因子決定：單胞內各原子的散射波相位疊加。系統消光編碼格子定心類型，原子形狀因子編碼電子分佈，Debye–Waller 因子編碼熱振動。讀衍射圖就是逆向解碼這三層資訊。

The positions of diffraction peaks are determined by lattice geometry, and their intensities are determined by the structure factor: the phase superposition of the scattered waves from the individual atoms within the unit cell. Systematic absences encode the type of lattice centring, atomic form factors encode the electron distribution, and the Debye–Waller factor encodes thermal vibration. Reading a diffraction pattern is reverse-decoding these three layers of information.

### 模型四：能帶統一電學性質 Bands unify electrical properties

週期勢把自由電子拋物線劈裂成能帶與能隙。費米能級落在能帶內是金屬、落在小能隙是半導體、落在大能隙是絕緣體。有效質量把能帶曲率翻譯成半經典輸運的語言，連接量子能帶與經典電路圖像。

A periodic potential splits the free-electron parabola into energy bands and band gaps. If the Fermi level lies within a band the material is a metal, if it lies in a small band gap it is a semiconductor, and if it lies in a large band gap it is an insulator. The effective mass translates band curvature into the language of semiclassical transport, connecting quantum energy bands with the classical circuit picture.

### 模型五：聲子主導熱性質 Phonons dominate thermal properties

晶格振動量子化為聲子，德拜 $T^3$ 定律給出低溫熱容量，倒逆散射限制高溫熱導率，聲子色散揭示原子間力常數。熱性質的微觀載體不是原子本身，而是集體振動模式。

Lattice vibrations are quantised into phonons; the Debye $T^3$ law gives the low-temperature heat capacity, Umklapp scattering limits the high-temperature thermal conductivity, and phonon dispersion reveals the interatomic force constants. The microscopic carriers of thermal properties are not the atoms themselves, but the collective vibrational modes.

## 核心方程 Key Equations

$$2d\sin\theta=n\lambda\qquad(\text{Bragg's law, 1913})$$

$$\mathbf{b}_1=2\pi\frac{\mathbf{a}_2\times\mathbf{a}_3}{\mathbf{a}_1\cdot(\mathbf{a}_2\times\mathbf{a}_3)},\qquad \mathbf{a}_i\cdot\mathbf{b}_j=2\pi\delta_{ij}$$

$$F_{hkl}=\sum_j f_j\,e^{-2\pi i(hx_j+ky_j+lz_j)},\qquad I\propto|F_{hkl}|^2$$

$$\psi_{n\mathbf{k}}(\mathbf{r})=e^{i\mathbf{k}\cdot\mathbf{r}}u_{n\mathbf{k}}(\mathbf{r}),\qquad u_{n\mathbf{k}}(\mathbf{r}+\mathbf{R})=u_{n\mathbf{k}}(\mathbf{r})$$

$$\frac{1}{m^*}=\frac{1}{\hbar^2}\frac{d^2E}{dk^2},\qquad C_V=\frac{12\pi^4}{5}Nk_B\left(\frac{T}{\Theta_D}\right)^3\ (T\ll\Theta_D)$$

驗算一：銅 K$\alpha$ X 射線 $\lambda=1.5406$ Å，鋁面心立方 $a=4.05$ Å，(111) 面間距 $d=a/\sqrt3=2.338$ Å。Bragg 定律 $\sin\theta=\lambda/2d=1.5406/4.676=0.3295$，$\theta=19.24^\circ$，$2\theta=38.5^\circ$，與實驗粉末圖樣鋁 (111) 峰位置一致。驗算二：面心立方結構因子在 $h,k,l$ 全奇或全偶時 $F=4f$、混合奇偶時 $F=0$，故 (100) 消光、(111) 與 (200) 出現，與鋁圖樣一致。

Worked check one: for copper K$\alpha$ X-rays, $\lambda=1.5406$ Å; aluminium is face-centred cubic with $a=4.05$ Å, and the (111) interplanar spacing is $d=a/\sqrt3=2.338$ Å. By Bragg's law, $\sin\theta=\lambda/2d=1.5406/4.676=0.3295$, $\theta=19.24^\circ$, $2\theta=38.5^\circ$, in agreement with the position of the aluminium (111) peak in the experimental powder pattern. Worked check two: the face-centred cubic structure factor is $F=4f$ when $h,k,l$ are all odd or all even, and $F=0$ when odd and even are mixed, so (100) is extinguished while (111) and (200) appear, in agreement with the aluminium pattern.

## 問題 2：3 個根本分歧 Three Fundamental Disagreements

### 分歧一：結構測定——Ewald 球還是直接法？ Ewald sphere versus direct methods

- **幾何派最強論點**：Ewald 球構造把衍射條件變成直觀幾何，預測哪些反射可達、如何旋轉晶體掃描倒易空間，是實驗設計的語言。
- **直接法派最強論點**：Karle 與 Hauptman（1950）以概率關係由強度直接推相位，解決相位問題，使蛋白質等複雜結構可解，獲 1985 年諾貝爾化學獎。
- **裁決方向**：Ewald 球管幾何與實驗，直接法管相位求解，現代晶體學兩者並用。

- **Strongest argument of the geometric camp**: The Ewald sphere construction turns the diffraction condition into intuitive geometry, predicting which reflections are accessible and how to rotate the crystal to scan reciprocal space; it is the language of experimental design.
- **Strongest argument of the direct-methods camp**: Karle and Hauptman (1950) used probabilistic relationships to infer phases directly from intensities, solving the phase problem and making complex structures such as proteins solvable; they received the 1985 Nobel Prize in Chemistry.
- **Direction of adjudication**: The Ewald sphere handles geometry and experiment, direct methods handle phase determination, and modern crystallography uses both together.

### 分歧二：晶體秩序——週期還是非週期？ Periodic versus aperiodic order

- **週期派最強論點**：平移對稱給出嚴格分類（14 種布拉菲格子、230 空間群）與 Bloch 定理的全部推論，絕大多數固體確實週期排列。
- **準晶派最強論點**：Shechtman 等（1984）發現五重對稱衍射圖樣，週期晶體不可能有五重旋轉對稱；準週期序同樣給出銳利衍射，定義必須放寬。
- **裁決方向**：國際晶體學聯合會把晶體定義改為具有本質上離散衍射圖樣的固體，週期晶體成為其特例。

- **Strongest argument of the periodic camp**: Translational symmetry gives a strict classification (14 Bravais lattices, 230 space groups) and all the consequences of Bloch's theorem, and the great majority of solids are indeed arranged periodically.
- **Strongest argument of the quasicrystal camp**: Shechtman and collaborators (1984) discovered a diffraction pattern with fivefold symmetry, and a periodic crystal cannot have fivefold rotational symmetry; quasiperiodic order likewise gives sharp diffraction, so the definition must be relaxed.
- **Direction of adjudication**: The International Union of Crystallography changed the definition of a crystal to a solid with an essentially discrete diffraction pattern, with periodic crystals becoming a special case of it.

### 分歧三：能帶模型——緊束縛還是近自由電子？ Tight-binding versus nearly-free-electron

- **近自由電子派**：金屬中勢場微擾小，布里淵區邊界開隙的圖像定量成功，費米面形狀由此理解。
- **緊束縛派**：半導體與絕緣體中原子軌道重疊圖像更自然，化學鍵與能帶的聯繫一目了然，參數可由實驗擬合。
- **裁決方向**：兩者是同一薛定諤方程的兩個極限，選模型看勢場強度與所需直覺，現代第一性原理計算已超越兩者但直覺仍來自它們。

- **Nearly-free-electron camp**: In metals the potential perturbation is small, the picture of gaps opening at Brillouin zone boundaries is quantitatively successful, and the shapes of Fermi surfaces are understood from it.
- **Tight-binding camp**: In semiconductors and insulators the picture of overlapping atomic orbitals is more natural, the connection between chemical bonds and energy bands is clear at a glance, and the parameters can be fitted from experiment.
- **Direction of adjudication**: The two are the two limits of the same Schrödinger equation; the choice of model depends on the strength of the potential and the intuition required, and modern first-principles calculations have surpassed both, but the intuition still comes from them.

## 問題 3：10 個深度理解問題 Ten Probing Questions

1. 為何三維只有 14 種布拉菲格子？五重旋轉對稱為何與平移對稱不相容？
2. 面心立方的倒易格子為何是體心立方？布里淵區形狀如何？
3. Bragg 定律如何由 Laue 條件推出？兩者物理圖像有何不同？
4. Bloch 定理的物理意義是甚麼？為何完美晶體電阻為零？
5. 德拜模型與愛因斯坦模型在低溫熱容量的預測有何不同？誰對？
6. 金剛石與閃鋅礦結構的衍射圖樣如何區分？
7. 布里淵區邊界為何開能隙？駐波圖像如何解釋？
8. Wiedemann–Franz 定律為何成立？洛倫茲數的理論值如何算？
9. 倒逆過程為何是熱阻的來源？正常過程為何不產生熱阻？
10. 有效質量為負意味甚麼？空穴概念如何由此而生？

1. Why are there only 14 Bravais lattices in three dimensions? Why is fivefold rotational symmetry incompatible with translational symmetry?
2. Why is the reciprocal lattice of the face-centred cubic lattice the body-centred cubic lattice? What is the shape of its Brillouin zone?
3. How is Bragg's law derived from the Laue conditions? How do the physical pictures of the two differ?
4. What is the physical meaning of Bloch's theorem? Why is the resistance of a perfect crystal zero?
5. How do the predictions of the Debye model and the Einstein model for low-temperature heat capacity differ? Which one is correct?
6. How are the diffraction patterns of the diamond and zinc-blende structures distinguished?
7. Why does a band gap open at the Brillouin zone boundary? How does the standing-wave picture explain it?
8. Why does the Wiedemann–Franz law hold? How is the theoretical value of the Lorenz number calculated?
9. Why are Umklapp processes the source of thermal resistance? Why do normal processes not produce thermal resistance?
10. What does a negative effective mass mean? How does the hole concept arise from it?

## 深入 1：布拉菲格子與晶體對稱 Bravais Lattices and Symmetry

晶體結構等於格子加基元：格子給平移對稱，基元給每個格點的原子內容。七大晶系按對稱性分類，十四種布拉菲格子是全部平移格子類型。重要結構：面心立方（鋁、銅）配位數十二、堆積率 $0.74$；體心立方（鐵）配位數八；六方密堆積（鎂、鋅）；金剛石結構（碳、矽）是面心立方加雙原子基元，四面體鍵合；氯化鈉與氯化銫是離子晶體原型。

A crystal structure equals a lattice plus a basis: the lattice gives the translational symmetry, and the basis gives the atomic contents at each lattice point. The seven crystal systems are classified by symmetry, and the fourteen Bravais lattices are all the types of translational lattice. Important structures: face-centred cubic (aluminium, copper), coordination number twelve and packing fraction $0.74$; body-centred cubic (iron), coordination number eight; hexagonal close packing (magnesium, zinc); the diamond structure (carbon, silicon) is face-centred cubic plus a two-atom basis, with tetrahedral bonding; sodium chloride and caesium chloride are the prototypes of ionic crystals.

驗算堆積率：面心立方單胞含四個原子，面對角線 $4r=\sqrt2a$，原子總體積 $4\times\tfrac43\pi r^3$ 除以 $a^3$ 得 $\pi/(3\sqrt2)\approx0.740$，與密堆積上限一致。空間群在點群外加平移、螺旋軸與滑移面，共 230 種；查《國際晶體學表》是結構解析的日常工作。準晶的發現提醒：對稱分類的完備性只在週期假設內成立。

Worked check of the packing fraction: the face-centred cubic unit cell contains four atoms, the face diagonal is $4r=\sqrt2a$, and the total atomic volume $4\times\tfrac43\pi r^3$ divided by $a^3$ gives $\pi/(3\sqrt2)\approx0.740$, in agreement with the close-packing limit. Space groups add translations, screw axes and glide planes on top of point groups, 230 in total; consulting the *International Tables for Crystallography* is the daily work of structure determination. The discovery of quasicrystals is a reminder: the completeness of the symmetry classification holds only within the assumption of periodicity.

## 深入 2：倒易格子與布里淵區 Reciprocal Lattice and Brillouin Zones

倒易格子由 $\mathbf{a}_i\cdot\mathbf{b}_j=2\pi\delta_{ij}$ 定義，是波矢空間的格子。倒易格矢 $\mathbf{G}=h\mathbf{b}_1+k\mathbf{b}_2+l\mathbf{b}_3$ 垂直於 $(hkl)$ 晶面，長度 $2\pi/d_{hkl}$。第一布里淵區是倒易空間的 Wigner–Seitz 單胞：由原點到各倒易格點連線的垂直平分面圍成。面心立方的倒易格子是體心立方，其布里淵區為截角八面體；簡單立方的布里淵區是立方體。

The reciprocal lattice is defined by $\mathbf{a}_i\cdot\mathbf{b}_j=2\pi\delta_{ij}$ and is a lattice in wavevector space. A reciprocal lattice vector $\mathbf{G}=h\mathbf{b}_1+k\mathbf{b}_2+l\mathbf{b}_3$ is perpendicular to the $(hkl)$ crystal planes, with length $2\pi/d_{hkl}$. The first Brillouin zone is the Wigner–Seitz cell of reciprocal space: it is enclosed by the perpendicular bisector planes of the lines from the origin to each reciprocal lattice point. The reciprocal lattice of the face-centred cubic lattice is the body-centred cubic lattice, and its Brillouin zone is a truncated octahedron; the Brillouin zone of the simple cubic lattice is a cube.

布里淵區的物理角色：電子與聲子的波矢只需在第一區內標記，區外狀態等價於區內狀態加倒易格矢。區邊界是 Bragg 反射條件滿足之處，能隙在此打開，群速度在此為零。費米面與區邊界的相對位置決定金屬的輸運與磁性質，是凝聚態物理的核心圖像。

The physical role of the Brillouin zone: the wavevectors of electrons and phonons need only be labelled within the first zone, and a state outside the zone is equivalent to a state inside the zone plus a reciprocal lattice vector. The zone boundary is where the Bragg reflection condition is satisfied; band gaps open there, and the group velocity vanishes there. The relative position of the Fermi surface and the zone boundaries determines the transport and magnetic properties of metals, and is a core picture of condensed matter physics.

## 深入 3：X 射線衍射與結構因子 X-ray Diffraction and Structure Factor

Laue 條件要求散射波矢改變等於倒易格矢 $\Delta\mathbf{k}=\mathbf{G}$，等價於 Bragg 定律 $2d\sin\theta=n\lambda$。Ewald 球把條件幾何化：半徑 $1/\lambda$（或 $2\pi/\lambda$ 視約定）的球面與倒易格點相交處產生衍射。結構因子是單胞內原子散射振幅的相位疊加，強度正比其模平方；原子形狀因子隨散射角增大而衰減，Debye–Waller 因子 $e^{-2W}$ 描述熱振動造成的強度衰減，$W$ 正比溫度與 $\sin^2\theta/\lambda^2$。

The Laue condition requires the change in the scattering wavevector to equal a reciprocal lattice vector, $\Delta\mathbf{k}=\mathbf{G}$, which is equivalent to Bragg's law $2d\sin\theta=n\lambda$. The Ewald sphere geometrises the condition: diffraction is produced where a sphere of radius $1/\lambda$ (or $2\pi/\lambda$, depending on convention) intersects reciprocal lattice points. The structure factor is the phase superposition of the scattering amplitudes of the atoms within the unit cell, and the intensity is proportional to its squared modulus; the atomic form factor decays as the scattering angle increases, and the Debye–Waller factor $e^{-2W}$ describes the attenuation of intensity caused by thermal vibration, with $W$ proportional to the temperature and to $\sin^2\theta/\lambda^2$.

系統消光的判讀：體心立方 $h+k+l$ 奇數消光，面心立方奇偶混合消光，金剛石再加額外消光如 (200) 缺席。由粉末圖樣的峰位定格子常數、由消光定格子類型、由強度定原子位置，是 X 射線結構解析的三步。相位問題——只量強度不知相位——由直接法、重原子法或 Patterson 法解決。

Reading systematic absences: in the body-centred cubic lattice, reflections with $h+k+l$ odd are extinguished; in the face-centred cubic lattice, reflections with mixed odd and even indices are extinguished; diamond adds further absences, such as the absence of (200). Determining the lattice constant from the peak positions of a powder pattern, the lattice type from the absences, and the atomic positions from the intensities are the three steps of X-ray structure determination. The phase problem — only intensities are measured and the phases are unknown — is solved by direct methods, the heavy-atom method, or the Patterson method.

## 深入 4：電子能帶理論 Electron Band Theory

Bloch 定理：週期勢的本徵態是平面波乘週期函數，能量 $E_n(\mathbf{k})$ 形成能帶。Kronig–Penney 模型以一維方波勢解析展示能隙形成：允許能帶由超越方程決定，勢越強能隙越寬。近自由電子圖像中，區邊界的兩個行波簡併，勢的傅里葉分量把它們劈裂成兩個駐波——電荷堆在離子處的能量低、堆在離子間的能量高——能隙等於勢傅里葉分量模的兩倍。

Bloch's theorem: the eigenstates of a periodic potential are plane waves multiplied by periodic functions, and the energies $E_n(\mathbf{k})$ form energy bands. The Kronig–Penney model uses a one-dimensional square-wave potential to display analytically how band gaps form: the allowed bands are determined by a transcendental equation, and the stronger the potential, the wider the band gap. In the nearly-free-electron picture, the two travelling waves at the zone boundary are degenerate, and the Fourier component of the potential splits them into two standing waves — the one with charge piled up at the ions has lower energy, and the one with charge piled up between the ions has higher energy — and the band gap equals twice the modulus of the Fourier component of the potential.

金屬、半導體、絕緣體由費米能級位置與能隙大小區分；本徵半導體載流子濃度正比 $e^{-E_g/2k_BT}$，摻雜引入施主與受主能級控制 n 型與 p 型導電。有效質量由能帶曲率給出，帶頂曲率為負，引出空穴概念：滿帶缺一個電子等效於正電荷正質量的粒子。驗算：矽能隙 $1.12$ eV，室溫 $k_BT=0.0259$ eV，指數因子 $e^{-1.12/0.0518}=e^{-21.6}\approx4.1\times10^{-10}$，故本徵載流子稀少，摻雜才使矽器件實用。

Metals, semiconductors and insulators are distinguished by the position of the Fermi level and the size of the band gap; the carrier concentration of an intrinsic semiconductor is proportional to $e^{-E_g/2k_BT}$, and doping introduces donor and acceptor levels to control n-type and p-type conduction. The effective mass is given by the band curvature; the curvature at the top of a band is negative, which leads to the hole concept: a full band missing one electron is equivalent to a particle with positive charge and positive mass. Worked check: the band gap of silicon is $1.12$ eV, and at room temperature $k_BT=0.0259$ eV, so the exponential factor is $e^{-1.12/0.0518}=e^{-21.6}\approx4.1\times10^{-10}$; intrinsic carriers are therefore scarce, and only doping makes silicon devices practical.

## 深入 5：晶格動力學與聲子 Lattice Dynamics and Phonons

一維單原子鏈色散 $\omega=2\sqrt{K/m}\,|\sin(ka/2)|$，長波極限給聲速 $a\sqrt{K/m}$，區邊界群速度為零。雙原子鏈出現聲學支與光學支，區中心光學支頻率有限，對應兩子格反相振動，極性晶體中與紅外光耦合。驗算：$K=10$ N/m、$m=5\times10^{-26}$ kg 時 $\sqrt{K/m}=\sqrt{2\times10^{26}}\approx1.41\times10^{13}$ s$^{-1}$，最大頻率約 $2.83\times10^{13}$ rad/s，對應德拜溫度量級 $\hbar\omega/k_B\approx216$ K，合理。

The dispersion of a one-dimensional monatomic chain is $\omega=2\sqrt{K/m}\,|\sin(ka/2)|$; the long-wavelength limit gives the speed of sound $a\sqrt{K/m}$, and the group velocity at the zone boundary is zero. A diatomic chain exhibits an acoustic branch and an optical branch; the optical branch has a finite frequency at the zone centre, corresponding to the two sublattices vibrating in antiphase, and in polar crystals it couples to infrared light. Worked check: with $K=10$ N/m and $m=5\times10^{-26}$ kg, $\sqrt{K/m}=\sqrt{2\times10^{26}}\approx1.41\times10^{13}$ s$^{-1}$, the maximum frequency is about $2.83\times10^{13}$ rad/s, and the corresponding Debye-temperature scale is $\hbar\omega/k_B\approx216$ K, which is reasonable.

德拜模型以線性色散加截止頻率近似聲子譜，低溫熱容量 $T^3$ 定律、高溫趨近 Dulong–Petit 值 $3Nk_B$。愛因斯坦模型用單一頻率，低溫指數衰減，與實驗不符，差別在於長波聲學聲子。熱導率由聲子氣體公式 $\kappa=\tfrac13Cv\ell$ 估計，倒逆過程（Peierls, 1929）限制平均自由程 $\ell$，高溫 $\kappa\propto1/T$；低溫邊界散射主導，$\kappa\propto T^3$。

The Debye model approximates the phonon spectrum with a linear dispersion plus a cutoff frequency, giving the $T^3$ law for the low-temperature heat capacity and approaching the Dulong–Petit value $3Nk_B$ at high temperature. The Einstein model uses a single frequency and decays exponentially at low temperature, which does not agree with experiment; the difference lies in the long-wavelength acoustic phonons. Thermal conductivity is estimated by the phonon-gas formula $\kappa=\tfrac13Cv\ell$; Umklapp processes (Peierls, 1929) limit the mean free path $\ell$, with $\kappa\propto1/T$ at high temperature, while at low temperature boundary scattering dominates and $\kappa\propto T^3$.

## 圖表 Diagrams

```mermaid
flowchart TD
    A[晶體結構 Crystal structure] --> B[格子加基元 Lattice plus basis]
    B --> C[倒易格子 Reciprocal lattice]
    C --> D[衍射圖樣 Diffraction]
    C --> E[電子能帶 Bands]
    C --> F[聲子譜 Phonons]
    D --> G[結構解析]
    E --> H[電學性質]
    F --> I[熱學性質]
```

```mermaid
sequenceDiagram
    participant X as X射線源
    participant C as 晶體
    participant D as 探測器
    X->>C: 入射束 Incident beam
    C->>D: 衍射峰 Diffracted peaks
    D->>D: 記錄強度與角度
    D->>C: 反推結構因子
```

```mermaid
stateDiagram-v2
    [*] --> 絕緣體 Insulator
    絕緣體 Insulator --> 半導體 Semiconductor: 摻雜
    半導體 Semiconductor --> 金屬 Metal: 重摻雜
    金屬 Metal --> 超導體 Superconductor: 低溫
    超導體 Superconductor --> 金屬 Metal: 升溫
```

```mermaid
mindmap
  root((晶體固體))
    結構
      布拉菲格子
      空間群
    倒易空間
      布里淵區
      費米面
    衍射
      Bragg 定律
      結構因子
    能帶
      Bloch 定理
      有效質量
    聲子
      德拜模型
      倒逆散射
```

```mermaid
pie title 學習時間分配 Study time
    "推導 Derivations" : 35
    "習題 Problems" : 30
    "模擬 Simulation" : 20
    "閱讀 Reading" : 15
```

```mermaid
gantt
    title 十四週學習計劃 Study plan
    dateFormat YYYY-MM-DD
    section 結構
    格子與對稱 :a1, 2026-01-05, 21d
    倒易格子與衍射 :a2, after a1, 28d
    section 性質
    能帶理論 :a3, after a2, 28d
    聲子與熱性質 :a4, after a3, 21d
```

## 10 條編號詳解 Numbered Solutions

1. **布拉菲格子分類**：七大晶系按對稱性分，定心方式受對稱約束，總數十四；五重對稱與平移不相容因旋轉矩陣跡須為整數。
2. **面心立方結構因子**：四個原子位置相位疊加，奇偶混合時相消為零，全奇全偶時 $F=4f$。
3. **由 Laue 推 Bragg**：$|\mathbf{k}'-\mathbf{k}|=|\mathbf{G}|$ 加彈性散射 $|\mathbf{k}'|=|\mathbf{k}|$，幾何得 $2d\sin\theta=n\lambda$。
4. **Bloch 定理意義**：完美週期勢中電子態是延展的調幅平面波，不被散射，故理想晶體電阻為零，電阻來自缺陷與聲子。
5. **聲子熱容量**：德拜模型低溫 $T^3$ 與實驗吻合，愛因斯坦模型指數衰減錯誤，關鍵是長波聲學支。
6. **金剛石與閃鋅礦**：兩者格子相同，基元原子相同與否使某些反射強度不同，如 (200) 在金剛石消光、閃鋅礦弱出現。
7. **區邊界能隙**：駐波電荷分佈相對離子位置不同造成能量劈裂，能隙為勢傅里葉分量的兩倍。
8. **Wiedemann–Franz 定律**：同一電子氣同時載熱與載電，比值 $\kappa/\sigma T=L_0=2.44\times10^{-8}$ W·Ω/K²，由索末菲展開算出。
9. **聲子散射與熱導**：正常過程守恆總動量不產生熱阻，倒逆過程轉移倒易格矢改變熱流方向，高溫主導。
10. **有效質量與遷移率**：曲率大則有效質量小、遷移率高；帶頂負質量以空穴圖像處理。

1. **Bravais lattice classification**: The seven crystal systems are divided by symmetry, the centring types are constrained by symmetry, and the total is fourteen; fivefold symmetry is incompatible with translation because the trace of a rotation matrix must be an integer.
2. **Face-centred cubic structure factor**: The phases of the four atomic positions are superposed; when odd and even indices are mixed they cancel to zero, and when all are odd or all are even, $F=4f$.
3. **Deriving Bragg from Laue**: $|\mathbf{k}'-\mathbf{k}|=|\mathbf{G}|$ together with elastic scattering $|\mathbf{k}'|=|\mathbf{k}|$ gives $2d\sin\theta=n\lambda$ geometrically.
4. **Meaning of Bloch's theorem**: In a perfect periodic potential, electron states are extended modulated plane waves and are not scattered, so an ideal crystal has zero resistance; resistance comes from defects and phonons.
5. **Phonon heat capacity**: The Debye model's low-temperature $T^3$ law agrees with experiment, while the Einstein model's exponential decay is wrong; the key is the long-wavelength acoustic branch.
6. **Diamond and zinc blende**: The two have the same lattice, but whether the basis atoms are identical or not makes the intensities of certain reflections differ; for example, (200) is extinguished in diamond and appears weakly in zinc blende.
7. **Zone-boundary band gap**: The different standing-wave charge distributions relative to the ion positions cause the energy splitting, and the band gap is twice the Fourier component of the potential.
8. **Wiedemann–Franz law**: The same electron gas carries both heat and electricity, and the ratio $\kappa/\sigma T=L_0=2.44\times10^{-8}$ W·Ω/K² is calculated from the Sommerfeld expansion.
9. **Phonon scattering and thermal conduction**: Normal processes conserve the total momentum and produce no thermal resistance, while Umklapp processes transfer a reciprocal lattice vector and change the direction of the heat flow, dominating at high temperature.
10. **Effective mass and mobility**: Large curvature means small effective mass and high mobility; the negative mass at the top of a band is handled with the hole picture.

## 深度總結 Deep Insights Summary

1. 晶體對稱性在計算之前已決定性質張量的形式，分類是物理的起點。
2. 倒易空間是衍射、能帶與聲子的共同語言，布里淵區是其舞台。
3. 結構因子把衍射強度編碼為原子位置資訊，消光規律是解碼鑰匙。
4. 能帶與費米能級統一金屬、半導體與絕緣體的電學行為。
5. 聲子是熱性質的載體，德拜定律與倒逆散射給出定量預測。

1. Crystal symmetry already determines the form of the property tensors before any calculation; classification is the starting point of the physics.
2. Reciprocal space is the common language of diffraction, energy bands and phonons, and the Brillouin zone is its stage.
3. The structure factor encodes atomic-position information into diffraction intensities, and the absence rules are the decoding key.
4. Energy bands and the Fermi level unify the electrical behaviour of metals, semiconductors and insulators.
5. Phonons are the carriers of thermal properties, and the Debye law and Umklapp scattering give quantitative predictions.

## 附錄：粉末衍射模擬練習 Powder Diffraction Exercise

用 Python 模擬面心立方鋁的粉末圖樣：列出 $hkl$ 組合、算 $d$ 間距、Bragg 角與結構因子，畫出峰位與相對強度，與實驗圖樣對照。預期峰序為 (111)、(200)、(220)、(311)、(222)，$2\theta$ 約 38.5°、44.7°、65.1°、78.2°、82.4°（銅 K$\alpha$）。驗算 (200)：$d=a/2=2.025$ Å，$\sin\theta=1.5406/4.05=0.3804$，$\theta=22.35^\circ$，$2\theta=44.7^\circ$，吻合。把晶格常數改大百分之一，全部峰位左移，體會峰位對晶格常數的敏感度——這是 X 射線應力量測的原理。

Use Python to simulate the powder pattern of face-centred cubic aluminium: list the $hkl$ combinations, calculate the $d$-spacings, Bragg angles and structure factors, plot the peak positions and relative intensities, and compare them with the experimental pattern. The expected peak sequence is (111), (200), (220), (311), (222), with $2\theta$ about 38.5°, 44.7°, 65.1°, 78.2°, 82.4° (copper K$\alpha$). Worked check for (200): $d=a/2=2.025$ Å, $\sin\theta=1.5406/4.05=0.3804$, $\theta=22.35^\circ$, $2\theta=44.7^\circ$, in agreement. Increase the lattice constant by one percent and all the peak positions shift to the left; appreciate the sensitivity of peak positions to the lattice constant — this is the principle of X-ray stress measurement.

## 自學建議與 References

自學建議：以 Kittel 第 1–8 章為主線、Ashcroft & Mermin 查嚴格推導；用 VESTA 看晶體結構、Python 模擬粉末衍射與一維雙原子鏈色散。

Self-study advice: take Kittel chapters 1–8 as the main thread and consult Ashcroft & Mermin for rigorous derivations; use VESTA to view crystal structures and Python to simulate powder diffraction and the dispersion of a one-dimensional diatomic chain.

- Laue, M. von (1912). Interferenz-Erscheinungen bei Röntgenstrahlen. *Sitzungsberichte der Bayerischen Akademie der Wissenschaften*, 363–373.
- Bragg, W. H. & Bragg, W. L. (1913). The reflection of X-rays by crystals. *Proceedings of the Royal Society A*, 88, 428–438.
- Debye, P. (1912). Zur Theorie der spezifischen Wärmen. *Annalen der Physik*, 39, 789–839.
- Bloch, F. (1928). Über die Quantenmechanik der Elektronen in Kristallgittern. *Zeitschrift für Physik*, 52, 555–600.
- Peierls, R. (1929). Zur kinetischen Theorie der Wärmeleitung in Kristallen. *Annalen der Physik*, 3, 1055–1101.
- Karle, J. & Hauptman, H. (1950). The phases and magnitudes of the structure factors. *Acta Crystallographica*, 3, 181–187.
- Shechtman, D. et al. (1984). Metallic phase with long-range orientational order and no translational symmetry. *Physical Review Letters*, 53, 1951–1953.
- Ashcroft, N. W. & Mermin, N. D. (1976). *Solid State Physics*. Holt, Rinehart and Winston.
- Kittel, C. (2004). *Introduction to Solid State Physics* (8th ed.). Wiley.
