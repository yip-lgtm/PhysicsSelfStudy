# PHYS 3053 — Honors Electromagnetism I（榮譽電磁學 I，cross-listed）

榮譽電磁學 I 不是把入門課程的公式再背一次，而是把靜電學、靜磁學與邊界值問題提升到可以嚴格推導、檢查極限並判斷近似何時失效的層次。學生要能從電荷與電流分布出發，寫出微分與積分形式的場方程，選對座標與邊界條件，再用唯一性定理確認所得解不是眾多可能答案中的任意一個。這門課的核心訓練，是在對稱性、守恆律、勢函數與介質響應之間建立可靠的推理鏈。
Honors Electromagnetism I is not a second memorisation of introductory formulas; it raises electrostatics, magnetostatics, and boundary value problems to a level where derivations are rigorous, limits are checked, and the failure of approximations can be recognised. Starting from charge and current distributions, one writes the field equations in differential and integral form, chooses coordinates and boundary conditions correctly, and uses uniqueness theorems to confirm that a solution is not merely one arbitrary answer among many. The central training is to build a reliable chain of reasoning among symmetry, conservation laws, potentials, and material response.

本檔案採用 SI 單位，並把靜場視為完整 Maxwell 理論在時間導數可忽略時的受控極限，而不是與電動力學無關的另一套物理。靜電場無旋、靜磁場的散度為零，這些陳述各自只說了場的一半；另一半來自源的分布與邊界。真正困難之處往往不在積分技巧，而在辨認哪個量在界面上連續、哪個量可以跳變，以及無窮遠處的條件如何排除非物理解。
This file uses SI units and treats static fields as the controlled limit of full Maxwell theory when time derivatives are negligible, not as a separate physics disconnected from electrodynamics. The statements that an electrostatic field is irrotational and a magnetostatic field is divergence-free each describe only half of the field; the other half comes from sources and boundaries. The real difficulty is often not integration technique but recognising which quantities are continuous across an interface, which may jump, and how conditions at infinity exclude unphysical solutions.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 定義或判據 | Definition or criterion |
|---|---|---|---|
| 電場強度 | Electric field | 單位正試探電荷所受力 | Force per unit positive test charge |
| 電勢 | Electric potential | 單位電荷的電勢能差 | Potential-energy difference per unit charge |
| 電位移 | Electric displacement | 自由電荷決定其散度 | Its divergence is fixed by free charge |
| 極化強度 | Polarisation | 單位體積電偶極矩 | Electric dipole moment per unit volume |
| 束縛電荷 | Bound charge | 極化不均勻或終止處出現 | Appears where polarisation varies or ends |
| 磁感應強度 | Magnetic flux density | 決定運動電荷的磁力 | Determines magnetic force on moving charge |
| 磁場強度 | Magnetic field strength | 自由電流決定其旋度 | Its curl is fixed by free current |
| 磁化強度 | Magnetisation | 單位體積磁偶極矩 | Magnetic dipole moment per unit volume |
| 束縛電流 | Bound current | 磁化旋度與表面項 | Curl of magnetisation plus surface term |
| 高斯定律 | Gauss law | 電通量與包圍電荷相連 | Electric flux linked to enclosed charge |
| 安培定律 | Ampère law | 環流與穿過電流相連 | Circulation linked to current through loop |
| 泊松方程 | Poisson equation | 電勢的二階橢圓方程 | Second-order elliptic equation for potential |
| 拉普拉斯方程 | Laplace equation | 無源區的勢方程 | Potential equation in source-free regions |
| 狄利克雷條件 | Dirichlet condition | 邊界上指定勢的值 | Potential specified on the boundary |
| 諾伊曼條件 | Neumann condition | 邊界上指定法向導數 | Normal derivative specified on boundary |
| 唯一性定理 | Uniqueness theorem | 邊界資料足以鎖定解 | Boundary data suffice to fix the solution |
| 分離變數法 | Separation of variables | 把偏微分方程拆成常微分方程 | Splits a partial differential equation into ordinary ones |
| 勒讓德多項式 | Legendre polynomials | 球座標角向本徵函數 | Angular eigenfunctions in spherical coordinates |
| 球諧函數 | Spherical harmonics | 球面上的正交完備基 | Orthogonal complete basis on the sphere |
| 鏡像法 | Method of images | 以虛構源替代導體邊界 | Fictitious sources replace a conductor boundary |
| 格林函數 | Green function | 點源響應的核函數 | Kernel giving response to a point source |
| 多極展開 | Multipole expansion | 按距離冪次整理遠場 | Organises far field by powers of distance |
| 電偶極矩 | Electric dipole moment | 電荷分布的一階矩 | First moment of a charge distribution |
| 四極矩張量 | Quadrupole tensor | 電荷分布的二階矩 | Second moment of a charge distribution |
| 矢量勢 | Vector potential | 旋度給出磁感應強度 | Its curl gives magnetic flux density |
| 規範自由 | Gauge freedom | 勢可變而場不變 | Potentials may change while fields do not |
| 庫侖規範 | Coulomb gauge | 矢量勢散度為零 | Vector potential has zero divergence |
| 電容 | Capacitance | 電荷與電勢差之比 | Ratio of charge to potential difference |
| 電感 | Inductance | 磁通鏈與電流之比 | Ratio of flux linkage to current |
| 邊界條件 | Boundary conditions | 界面兩側場的銜接規則 | Matching rules for fields across an interface |
| 坡印廷矢量 | Poynting vector | 電磁能流密度 | Electromagnetic energy flux density |
| 唯一性與存在性 | Uniqueness and existence | 解是否唯一及是否存在 | Whether a solution is unique and exists |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：源、場與邊界缺一不可

只知道微分方程並不足以決定物理場，因為同一組方程容許加上任意滿足齊次方程與零邊界資料的解。源項告訴我們場在哪裡被產生，邊界條件告訴我們場如何與導體、介質和無窮遠銜接，兩者合起來才構成完整問題。把邊界當成事後補充，是邊界值問題中最常見也最昂貴的錯誤。
Knowing the differential equation alone does not determine the physical field, because the same equation permits adding any solution of the homogeneous equation with zero boundary data. Source terms state where the field is generated, while boundary conditions state how it joins conductors, dielectrics, and infinity; together they form the complete problem. Treating boundaries as an afterthought is the commonest and costliest error in boundary value problems.

### 心智模型二：對稱性先於積分

在動筆積分之前，先問系統在哪些平移、旋轉或反射下不變，答案會直接限制場的方向與自變量依賴。球對稱電荷分布的電場只能沿徑向且只依賴半徑，於是高斯定律立刻給出代數方程而非三維積分。對稱性不足時，勢函數展開與邊界匹配便取代直接求和，成為主要工具。
Before integrating, ask under which translations, rotations, or reflections the system is unchanged; the answer directly restricts field directions and variable dependence. The field of a spherically symmetric charge distribution can only be radial and depend only on radius, so Gauss law immediately gives an algebraic equation rather than a three-dimensional integral. When symmetry is insufficient, potential expansions and boundary matching replace direct summation as the main tools.

### 心智模型三：勢是壓縮資訊的語言

電勢把無旋的靜電場壓縮成一個標量函數，矢量勢則把無散的磁場壓縮成三個分量但換來規範自由。勢的價值不只在計算方便，更在於邊界條件、能量與多極展開在勢的語言中都更透明。選擇哪一種勢、哪一種規範，應由邊界幾何與所求物理量決定，而不是習慣。
The electric potential compresses an irrotational electrostatic field into one scalar function, while the vector potential compresses a divergence-free magnetic field into three components at the price of gauge freedom. Potentials are valuable not only for easier calculation but because boundary conditions, energy, and multipole expansions are all more transparent in their language. Which potential and which gauge to choose should be decided by boundary geometry and the quantity sought, not by habit.

### 心智模型四：介質是源的重新組織

介電質與磁性材料並沒有廢除真空定律，而是把原子尺度的束縛電荷與束縛電流組織成極化與磁化兩個宏觀場。引入電位移與磁場強度，是為了把自由源從束縛源中分離出來，使方程在實驗可控的量上閉合。忘記束縛源仍然真實存在，就會誤判界面電荷、退磁場與材料內部的力。
Dielectrics and magnetic materials do not repeal the vacuum laws; they organise atomic-scale bound charge and bound current into the macroscopic fields of polarisation and magnetisation. Introducing electric displacement and magnetic field strength separates free sources from bound sources so that the equations close on experimentally controllable quantities. Forgetting that bound sources remain real leads to errors about interface charge, demagnetising fields, and forces inside materials.

### 心智模型五：每條近似都要交代誤差尺度

多極展開、理想導體、線性介質與靜場近似都是有適用範圍的截斷，而不是自然界的精確陳述。合格的推導會同時給出小參數，例如源尺寸與觀察距離之比、趨膚深度與導體尺寸之比，或場變化時間與光行時間之比。沒有誤差尺度的近似只是猜測，有了尺度才成為可檢驗的物理主張。
Multipole expansion, ideal conductors, linear media, and the static approximation are all truncations with domains of validity, not exact statements about nature. A competent derivation also supplies the small parameter, such as source size over observation distance, skin depth over conductor size, or field variation time over light travel time. An approximation without an error scale is only a guess; with a scale it becomes a testable physical claim.

$$ \nabla\cdot\mathbf{E}=\frac{\rho}{\varepsilon_0},\qquad \nabla\times\mathbf{E}=0,\qquad \nabla\cdot\mathbf{B}=0,\qquad \nabla\times\mathbf{B}=\mu_0\mathbf{J} $$

上面四式是靜場的核心，但它們必須與界面條件一起讀，否則連均勻帶電球殼內外場的跳變都無法正確描述。電場法向分量的跳變由面電荷密度決定，切向分量在靜電情形連續；磁感應強度法向分量永遠連續，磁場強度切向分量的跳變由面自由電流決定。這些跳變條件不是額外假設，而是把積分形式方程壓到無限薄界面上的結果。
The four equations above are the core of statics, but they must be read together with interface conditions, otherwise even the field jump across a uniformly charged spherical shell cannot be described correctly. The jump in the normal component of the electric field is fixed by surface charge density, while its tangential component is continuous in electrostatics; the normal component of magnetic flux density is always continuous, and the jump in tangential magnetic field strength is fixed by surface free current. These jump conditions are not extra assumptions but the result of squeezing the integral equations onto an infinitesimally thin interface.

```mermaid
flowchart TD
    A[電荷與電流分布 Sources] --> B{對稱性足夠? Symmetry enough?}
    B -->|是 Yes| C[高斯或安培定律 Gauss or Ampere]
    B -->|否 No| D[勢方程 Potential equation]
    D --> E[邊界條件 Boundary conditions]
    E --> F[分離變數或鏡像法 Separation or images]
    C --> G[檢查極限與能量 Check limits and energy]
    F --> G
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：場是實體，還是計算工具？

場實體論的最強論點來自能量與動量在空間中的局域儲存：充電電容器斷開電源後，能量並不附著在電荷上，而是分布在電場存在的體積中，放電時又以可測的熱與輻射形式離開。坡印廷定理把這種局域守恆寫成連續性方程，使場看起來像攜帶能量流的物理介質。延遲勢更顯示源的變化需要時間傳播，瞬時超距作用無法解釋輻射壓與天線的能量外流。
The strongest argument for fields as physical entities comes from the local storage of energy and momentum in space: after a charged capacitor is disconnected, its energy is not attached to the charges but distributed through the volume where the electric field exists, and on discharge it leaves as measurable heat and radiation. Poynting theorem writes this local conservation as a continuity equation, making the field look like a physical medium carrying energy flow. Retarded potentials further show that changes in sources need time to propagate, so instantaneous action at a distance cannot explain radiation pressure or energy outflow from an antenna.

工具論的最強反駁是，靜場問題中一切可觀測量都能由電荷、電流與邊界條件算出，場本身從未被不經試探電荷而直接量到；勢的規範自由更顯示數學表示帶有冗餘。若把每一種表示都實體化，就會把規範選擇誤認成自然事實。成熟的立場通常承認場的局域能量動量與因果傳播，同時拒絕把某個特定勢函數當成唯一實在。
The strongest instrumentalist reply is that in static problems every observable can be computed from charges, currents, and boundary conditions, while the field itself is never measured except through a test charge; gauge freedom further shows that the mathematical representation contains redundancy. Reifying every representation would mistake a gauge choice for a fact of nature. A mature position usually accepts local field energy-momentum and causal propagation while refusing to treat one particular potential as uniquely real.

### 根本分歧二：宏觀介質方程是基本定律，還是有效理論？

把電位移與磁場強度視為基本量的最強理由是工程與實驗的閉合性：自由電荷與自由電流是可由電源與電極直接控制的量，線性介質的本構關係又能在寬廣頻率與場強範圍內精確預測電容與電感。沒有這套宏觀語言，設計變壓器、傳輸線與靜電屏蔽將被迫追蹤天文數量的原子。有效理論只要交代適用範圍，就不因非基本而失去科學地位。
The strongest reason to treat electric displacement and magnetic field strength as fundamental working quantities is experimental and engineering closure: free charge and free current are directly controlled by supplies and electrodes, and linear constitutive relations predict capacitance and inductance accurately over wide ranges of frequency and field strength. Without this macroscopic language, designing transformers, transmission lines, and electrostatic shielding would require tracking astronomical numbers of atoms. An effective theory does not lose scientific standing for being non-fundamental, provided its domain is stated.

還原論的最強反駁指出，本構關係在強場、高頻、近共振或奈米尺度會系統性失效，極化滯後與磁滯更顯示材料帶有歷史記憶，單一介電常數無法概括。微觀上只有電荷、電流與真空場是普遍的，宏觀場是平均後的記帳方式。兩種看法真正的分歧不在公式對錯，而在解釋的終點應停在哪一層尺度。
The strongest reductionist reply notes that constitutive relations fail systematically at strong fields, high frequencies, near resonances, or nanometre scales, while dielectric and magnetic hysteresis show that materials carry history which no single permittivity can summarise. Microscopically only charges, currents, and vacuum fields are universal; macroscopic fields are bookkeeping after averaging. The genuine disagreement is not about whether the formulas work but about at which scale explanation should stop.

### 根本分歧三：解析解與數值解誰更能代表理解？

解析解支持者的最強論點是，閉合形式同時揭示參數依賴、標度律與極限行為：多極展開一眼看出遠場按距離的冪次衰減，分離變數的本徵函數則顯示邊界幾何如何篩選模式。數值網格給出的數字若沒有解析骨架，很難判斷是物理效應還是離散誤差。考試與研究中，解析結構也是把新問題歸類到已知問題族的鑰匙。
The strongest argument for analytic solutions is that closed forms simultaneously reveal parameter dependence, scaling laws, and limiting behaviour: a multipole expansion shows at a glance how the far field decays in powers of distance, while separation-of-variables eigenfunctions show how boundary geometry selects modes. Numbers from a numerical grid are hard to interpret without an analytic skeleton, since physical effects and discretisation errors look alike. Analytic structure is also the key that classifies a new problem into a known family.

數值方法支持者的最強反駁是，現實器件的幾何與材料分布幾乎從不配合可分離座標，堅持解析解等於放棄回答真實問題。有限元與邊界元方法只要做網格收斂、能量守恆與已知極限三重檢查，誤差可以被量化到比材料參數的不確定度還小。理解的標誌不是解的形式，而是能否預測改變幾何或材料時答案如何移動。
The strongest reply from numerical methods is that real device geometries and material distributions almost never cooperate with separable coordinates, so insisting on analytic solutions means abandoning real questions. Finite-element and boundary-element methods, checked by mesh convergence, energy conservation, and known limits, can quantify errors below the uncertainty of material parameters. The mark of understanding is not the form of a solution but the ability to predict how the answer moves when geometry or material changes.

## 十個深度問題 Ten Deep Questions

1. 為什麼唯一性定理需要邊界資料，而不只是泊松方程本身？ / Why does uniqueness need boundary data, not merely Poisson equation itself?
2. 導體表面電荷為何只由外側法向電場決定，內部場為零扮演什麼角色？ / Why is conductor surface charge fixed by the outside normal field, and what role does the vanishing interior field play?
3. 多極展開在觀察點進入源分布內部時為何失效，收斂半徑由什麼決定？ / Why does multipole expansion fail inside the source, and what sets its radius of convergence?
4. 電偶極矩與原點選擇的關係如何依賴總電荷是否為零？ / How does origin dependence of the dipole moment depend on whether total charge vanishes?
5. 鏡像法給出的勢為何只在物理區域有效，鏡像電荷處的奇點為何不構成反駁？ / Why is an image potential valid only in the physical region, and why is the image singularity not a refutation?
6. 分離變數法中本徵值為何由邊界條件而非方程本身決定？ / Why are separation eigenvalues fixed by boundary conditions rather than by the equation alone?
7. 靜磁場不能寫成單值標量勢的障礙，與電流環繞有什麼拓撲關係？ / What topological relation links the obstruction to a single-valued magnetic scalar potential with current linkage?
8. 線性介質中能量密度二分之一的因子從何而來，非線性時如何修正？ / Where does the one-half in linear-medium energy density come from, and how is it corrected when nonlinear?
9. 規範變換改變矢量勢與標量勢時，為何電場與磁場必須同時保持不變？ / Why must both fields remain unchanged when a gauge transformation alters the two potentials?
10. 靜場近似的失效判據如何用系統尺寸、光速與變化時間尺度定量表達？ / How is failure of the static approximation quantified using system size, light speed, and variation timescale?

```mermaid
sequenceDiagram
    participant S as 源 Sources
    participant B as 邊界 Boundary
    participant P as 勢 Potential
    participant F as 場 Fields
    S->>P: 泊松方程 Poisson equation
    B->>P: 狄利克雷或諾伊曼資料 Data
    P->>F: 微分求場 Differentiate
    F->>B: 檢查跳變條件 Check jumps
    B-->>P: 不符則修正展開 Correct expansion
```

## Deep Dive 1：嚴格靜電學與泊松方程 Rigorous Electrostatics

靜電學的邏輯起點是庫侖定律與疊加原理，但榮譽課程要求把這兩者提升為場方程：散度方程編碼電荷是電場的源，旋度為零編碼靜電場做功與路徑無關。由旋度為零可引入電勢，代入散度方程便得到泊松方程，於是向量問題化為標量邊值問題。這個化約不是技巧性的偷懶，而是把兩個一階向量條件換成一個二階標量方程加邊界資料。
The logical starting point of electrostatics is Coulomb law plus superposition, but an honors course requires promoting them to field equations: the divergence equation encodes charge as the source of the electric field, and vanishing curl encodes path independence of electrostatic work. Vanishing curl allows a potential, and substitution into the divergence equation yields Poisson equation, turning a vector problem into a scalar boundary value problem. This reduction is not lazy trickery; it exchanges two first-order vector conditions for one second-order scalar equation plus boundary data.

$$ \mathbf{E}=-\nabla\Phi,\qquad \nabla^2\Phi=-\frac{\rho}{\varepsilon_0} $$

唯一性定理的證明使用能量型積分：設兩個解之差滿足拉普拉斯方程與齊次邊界條件，對其梯度平方積分並分部積分，邊界項消失後只能得到梯度處處為零。狄利克雷問題因此解唯一，諾伊曼問題則只差一個任意常數，正好對應電勢零點的自由。這個證明同時解釋了為什麼鏡像法與猜測解只要滿足方程與邊界條件便必然正確。
The uniqueness proof uses an energy-type integral: the difference of two solutions satisfies Laplace equation with homogeneous boundary conditions, and integrating its squared gradient by parts makes the boundary term vanish, forcing the gradient to be zero everywhere. A Dirichlet problem therefore has a unique solution, while a Neumann problem is unique up to an arbitrary constant, matching freedom in the zero of potential. The same proof explains why image methods and guessed solutions are necessarily correct once they satisfy the equation and the boundary conditions.

導體在靜電平衡時是等勢體，內部電場為零，淨電荷只能分布在表面，表面外側電場垂直於表面且大小由面電荷密度決定。這些結論不是定義，而是自由電荷移動到不再受力為止的結果；若內部仍有電場，電荷會繼續流動，與平衡矛盾。屏蔽效應由此而來：空腔導體在無內部電荷時，腔內電場為零，外界場只在外表面感應電荷。
A conductor in electrostatic equilibrium is an equipotential body with zero interior field; net charge resides only on its surface, and the exterior field is normal to the surface with magnitude fixed by surface charge density. These conclusions are not definitions but the result of free charge moving until it feels no force; any remaining interior field would drive further flow, contradicting equilibrium. Shielding follows: an empty conducting cavity has zero field inside when it contains no charge, and external fields only induce charge on the outer surface.

電容概念把幾何與介質封裝成一個可測參數，但它的定義依賴線性：電荷與電勢差成正比時比例常數才與充電程度無關。平行板、球形與圓柱電容器給出不同的幾何依賴，邊緣效應則提醒理想公式忽略了有限尺寸處的場線外凸。串並聯規則本質上是電荷守恆與電勢疊加的會計，不是新的物理定律。
Capacitance packages geometry and dielectric into one measurable parameter, but its definition relies on linearity: only when charge is proportional to potential difference is the ratio independent of how much charge is stored. Parallel-plate, spherical, and cylindrical capacitors show different geometric dependences, while fringing reminds us that ideal formulas ignore field lines bulging at finite edges. Series and parallel rules are bookkeeping from charge conservation and potential addition, not new laws of physics.

靜電能的兩種寫法揭示了自能的微妙處：把電荷分布組裝起來所需的功寫成電荷與勢乘積的一半，而場能寫法把同一能量分布到全空間的電場平方積分中。點電荷的場能在原點發散，顯示古典模型在極小尺度失效，必須引入有限尺寸或量子修正。考試中若能量出現二分之一因子的爭議，通常源於把固定電勢的外電源做功與系統內能混為一談。
The two writings of electrostatic energy expose the subtlety of self-energy: assembly work for a charge distribution is half the product of charge and potential, while the field form distributes the same energy as an integral of squared electric field over all space. The field energy of a point charge diverges at the origin, showing that the classical model fails at very small scales and needs finite size or quantum correction. Disputes about factors of one-half in examinations usually come from confusing work done by a fixed-potential supply with internal energy of the system.

```mermaid
stateDiagram-v2
    [*] --> 未充電 Uncharged
    未充電 Uncharged --> 充電中 Charging: 外電源做功 Supply work
    充電中 Charging --> 平衡 Equilibrium: 導體等勢 Equipotential
    平衡 Equilibrium --> 放電 Discharging: 接通負載 Load connected
    放電 Discharging --> 未充電 Uncharged: 能量轉為熱 Heat
```

## Deep Dive 2：邊界值問題與分離變數 Boundary Value Problems

邊界值問題的分類先於求解技巧：狄利克雷條件指定勢，諾伊曼條件指定法向導數，混合條件則在不同邊界段採用不同資料。物理上，導體電勢由電源固定時是狄利克雷問題，絕緣邊界或給定表面電荷時更接近諾伊曼問題。選錯問題類型，之後再精巧的級數展開也只是在解另一個物理系統。
Classification of a boundary value problem precedes solution technique: Dirichlet conditions specify potential, Neumann conditions specify normal derivative, and mixed conditions use different data on different boundary parts. Physically, a conductor held at fixed potential by a supply is a Dirichlet problem, while an insulating boundary or prescribed surface charge is closer to a Neumann problem. Choosing the wrong problem type means later elegant series expansions merely solve a different physical system.

直角座標中的分離變數把拉普拉斯方程拆成三個常微分方程，分離常數的正負號由邊界是否要求衰減或振盪決定。有限方向通常給出正弦或餘弦本徵函數，無限方向給出指數衰減，兩者乘積構成滿足邊界的模式。正交性使展開係數可由投影積分逐一求得，這正是傅里葉方法的電磁學版本。
Separation of variables in Cartesian coordinates splits Laplace equation into three ordinary differential equations, with signs of separation constants decided by whether boundaries demand decay or oscillation. Finite directions usually give sine or cosine eigenfunctions and infinite directions give exponential decay; their products form modes satisfying the boundaries. Orthogonality lets expansion coefficients be found one by one by projection integrals, which is the electromagnetic version of Fourier method.

球座標分離產生徑向冪次與勒讓德函數，軸對稱時角向部分化為勒讓德多項式，徑向部分是半徑的正冪與負冪組合。原點正則性排除負冪，無窮遠衰減排除正冪，剩下的是由邊界球面資料決定係數的級數。帶電球殼、介電球在均勻外場中、接地導體球外點電荷，都是這套語言的標準應用。
Separation in spherical coordinates produces radial powers and Legendre functions; with axial symmetry the angular part becomes Legendre polynomials and the radial part combines positive and negative powers of radius. Regularity at the origin excludes negative powers and decay at infinity excludes positive powers, leaving a series whose coefficients are fixed by data on a boundary sphere. A charged shell, a dielectric sphere in a uniform external field, and a point charge outside a grounded conducting sphere are standard applications of this language.

$$ \Phi(r,\theta)=\sum_{l=0}^{\infty}\left(A_l r^l+\frac{B_l}{r^{l+1}}\right)P_l(\cos\theta) $$

柱座標分離引入貝塞爾函數，處理圓柱導體、波導截面與軸對稱但非球對稱的電極幾何。本徵值由邊界半徑處的零點決定，因此模式譜是離散的，截斷級數的誤差隨保留項數系統下降。選擇座標的原則是讓邊界成為座標面，否則邊界條件會把模式耦合起來，失去分離的優勢。
Separation in cylindrical coordinates introduces Bessel functions and handles cylindrical conductors, waveguide cross-sections, and axisymmetric but non-spherical electrode geometries. Eigenvalues are fixed by zeros at the boundary radius, so the mode spectrum is discrete and truncation error falls systematically as more terms are retained. The principle in choosing coordinates is to make boundaries coordinate surfaces; otherwise boundary conditions couple the modes and destroy the advantage of separation.

鏡像法是唯一性定理的直接紅利：接地無限導體平面外的點電荷，可用平面另一側的鏡像負電荷替代，物理半空間中的勢同時滿足泊松方程與零電勢邊界。導體球的鏡像電荷位置與大小則由球面等勢條件反解，得到倒數關係。鏡像只在物理區域代表真實場，導體內部或平面另一側的公式值沒有物理意義。
The method of images is a direct dividend of uniqueness: a point charge outside a grounded infinite conducting plane can be replaced by a negative image charge across the plane, and the potential in the physical half-space satisfies both Poisson equation and zero-potential boundary. For a conducting sphere, image position and magnitude are solved from the equipotential condition on the sphere, giving an inversion relation. Images represent the real field only in the physical region; formula values inside the conductor or across the plane have no physical meaning.

格林函數把邊界值問題寫成點源響應的疊加，自由空間格林函數對應庫侖勢，帶邊界的格林函數則額外滿足齊次邊界條件。它的價值在於把幾何資訊一次性封裝，之後任意源分布只需積分。這也是數值邊界元方法的理論根基：只離散邊界而非整個體積。
The Green function writes a boundary value problem as superposition of point-source responses; the free-space Green function corresponds to Coulomb potential, while a boundary Green function additionally satisfies homogeneous boundary conditions. Its value lies in packaging geometric information once, after which any source distribution requires only integration. This is also the theoretical root of boundary-element numerics, which discretise only the boundary rather than the whole volume.

```mermaid
flowchart LR
    A[邊界幾何 Geometry] --> B{座標面吻合? Coordinate surfaces match?}
    B -->|球面 Sphere| C[勒讓德展開 Legendre]
    B -->|柱面 Cylinder| D[貝塞爾展開 Bessel]
    B -->|平面 Plane| E[鏡像法 Images]
    B -->|任意 Arbitrary| F[有限元或邊界元 FEM or BEM]
    C --> G[係數投影 Projection]
    D --> G
    E --> G
    F --> G
```

## Deep Dive 3：多極展開與遠場 Multipole Expansion

多極展開回答一個極實用的問題：當觀察距離遠大於源尺寸時，複雜電荷分布的場如何被少數幾個矩概括。把庫侖核按源座標與觀察距離之比展開，零階項只看總電荷，一階項看電偶極矩，二階項看四極矩，高階項依次衰減得更快。分子、原子核與天線的遠場分析都建立在這種按尺度分離的整理之上。
Multipole expansion answers a very practical question: when observation distance is much larger than source size, how can the field of a complicated charge distribution be summarised by a few moments? Expanding the Coulomb kernel in the ratio of source coordinate to observation distance, the zeroth term sees only total charge, the first sees dipole moment, the second quadrupole moment, and higher terms decay successively faster. Far-field analysis of molecules, nuclei, and antennas all rest on this scale-separated organisation.

$$ \Phi(\mathbf{r})=\frac{1}{4\pi\varepsilon_0}\left[\frac{Q}{r}+\frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2}+\frac{1}{2r^3}\sum_{ij}Q_{ij}\hat r_i\hat r_j+\cdots\right] $$

電偶極場的角向結構由餘弦因子控制，沿偶極軸方向最強、赤道面較弱且方向相反，勢按距離平方衰減而場按立方衰減。均勻外場中偶極子的力矩趨向把偶極矩轉向場方向，勢能則在同向時最低。非均勻場還會對偶極子施加淨力，這是介電泳與原子束偏轉的共同原理。
The angular structure of a dipole field is controlled by a cosine factor, strongest along the dipole axis and weaker with opposite direction in the equatorial plane; potential decays as inverse square of distance and field as inverse cube. In a uniform external field the torque on a dipole tends to align its moment with the field, and potential energy is lowest when aligned. A non-uniform field also exerts a net force on a dipole, the common principle behind dielectrophoresis and atomic-beam deflection.

四極矩描述電荷分布偏離球對稱的程度，總電荷與偶極矩皆為零的分布仍可有顯著四極場，例如線性三電荷排列。四極勢按距離立方衰減，場按四次方衰減，因此只在近距離或高精度測量中重要。原子核四極矩與分子四極矩分別探測核形變與電子雲各向異性，是結構物理的敏感指標。
The quadrupole moment describes departure of a charge distribution from spherical symmetry; a distribution with zero total charge and zero dipole moment can still have a significant quadrupole field, as in a linear three-charge arrangement. Quadrupole potential decays as inverse cube of distance and its field as inverse fourth power, so it matters only at short range or in high-precision measurement. Nuclear and molecular quadrupole moments probe nuclear deformation and electron-cloud anisotropy respectively, making them sensitive indicators in structural physics.

展開的收斂條件是觀察點位於包圍全部源的最小球面之外，進入源區後級數可能發散或收斂極慢。此時應改用直接積分、局域展開或數值方法，而不是盲目增加項數。截斷誤差可用第一個被忽略項估計，這使多極方法成為可控近似而非形式遊戲。
The convergence condition is that the observation point lies outside the smallest sphere enclosing all sources; inside the source region the series may diverge or converge extremely slowly. One should then switch to direct integration, local expansions, or numerical methods rather than blindly adding terms. Truncation error can be estimated from the first neglected term, making the multipole method a controlled approximation rather than a formal game.

原點選擇的影響有清晰層級：總電荷非零時偶極矩依賴原點，總電荷為零時偶極矩與原點無關；同理，低階矩消失時次一階矩才成為內稟量。這解釋了為什麼中性分子的偶極矩是可測的分子常數，而離子的偶極矩必須同時說明參考點。報告多極矩而不交代原點與約定，是文獻中常見的歧義來源。
Origin dependence has a clear hierarchy: when total charge is nonzero the dipole moment depends on origin, and when total charge vanishes it does not; likewise, the next moment becomes intrinsic only when lower moments vanish. This explains why the dipole moment of a neutral molecule is a measurable molecular constant while that of an ion requires stating the reference point. Reporting multipole moments without origin and convention is a common source of ambiguity in the literature.

外場中的感應多極矩把展開與材料響應連接起來：極化率張量描述感應偶極如何隨外場方向改變，各向異性分子因此在場中受到取向力矩。拉曼散射與克爾效應都源於極化率的各向異性或場依賴。靜場多極語言由此延伸到光學，是榮譽課程向後續電動力學的橋樑。
Induced multipole moments in an external field connect expansion with material response: the polarisability tensor describes how an induced dipole changes with field direction, so anisotropic molecules experience orienting torques in a field. Raman scattering and the Kerr effect both arise from anisotropy or field dependence of polarisability. Static multipole language thus extends into optics and forms a bridge from this honors course to later electrodynamics.

```mermaid
graph TD
    A[局域電荷分布 Localised charge] --> B[總電荷 Q Total charge]
    A --> C[偶極矩 p Dipole]
    A --> D[四極矩 Qij Quadrupole]
    B --> E[勢按 1/r Potential]
    C --> F[勢按 1/r^2 Potential]
    D --> G[勢按 1/r^3 Potential]
    E --> H[遠場主導 Far-field dominant]
    F --> I[中距離修正 Correction]
    G --> J[近距離細節 Detail]
```

## Deep Dive 4：嚴格靜磁學與矢量勢 Rigorous Magnetostatics

靜磁學的兩條方程一條禁止磁單極，一條把磁場旋度與穩恒電流相連；電流必須穩恒且滿足連續性，否則電荷積累會產生隨時間變化的電場，靜場假設自行崩潰。畢奧—薩伐爾定律是旋度方程在無窮邊界條件下的積分形式，安培定律則是其環流版本。兩者的關係與庫侖定律和高斯定律的關係完全平行。
The two magnetostatic equations forbid magnetic monopoles and link magnetic curl to steady current; currents must be steady and satisfy continuity, otherwise charge accumulation produces a time-varying electric field and the static assumption collapses by itself. Biot-Savart law is the integral form of the curl equation under boundary conditions at infinity, and Ampère law is its circulation version. Their relation exactly parallels that between Coulomb law and Gauss law.

$$ \nabla\cdot\mathbf{B}=0,\qquad \nabla\times\mathbf{B}=\mu_0\mathbf{J},\qquad \mathbf{B}=\nabla\times\mathbf{A} $$

磁感應強度散度為零保證矢量勢存在，代入旋度方程並選庫侖規範後，每個分量滿足泊松型方程，解是電流分布的體積分。規範自由意味矢量勢可加上任意標量函數的梯度而不改變磁場，因此勢的數值本身不是觀測量。儘管如此，磁通量可寫成矢量勢沿邊界的環流，這在阿哈羅諾夫—玻姆效應中獲得量子意義。
Vanishing divergence of magnetic flux density guarantees a vector potential; substituting into the curl equation and choosing Coulomb gauge makes each component satisfy a Poisson-type equation solved by a volume integral over current. Gauge freedom means the vector potential can gain the gradient of any scalar function without changing the magnetic field, so its numerical value is not itself observable. Nevertheless magnetic flux equals circulation of the vector potential around the boundary, which acquires quantum meaning in the Aharonov-Bohm effect.

安培定律的威力與高斯定律一樣依賴對稱性：無限長直導線、無限大電流面與理想螺線管都能由環流積分直接得到場。有限長導線或環形線圈則需畢奧—薩伐爾積分或矢量勢展開，結果常以橢圓積分表示。把安培定律用在缺乏對稱性的問題上，只能得到環流約束而非逐點場值。
The power of Ampère law, like Gauss law, depends on symmetry: an infinite straight wire, an infinite current sheet, and an ideal solenoid all yield fields directly from circulation integrals. A finite wire or circular loop instead needs Biot-Savart integration or vector-potential expansion, with results often expressed through elliptic integrals. Applying Ampère law to a problem without symmetry gives only a circulation constraint, not pointwise field values.

磁偶極是電流環的遠場極限，磁矩由電流乘以環面積並按右手定則定向，其場的角向結構與電偶極場形式相同。均勻磁場對磁偶極施加力矩而非淨力，非均勻場的梯度則產生平移力，斯特恩—革拉赫實驗正是利用此效應分離自旋態。永磁體的宏觀場也可理解為大量原子磁矩與束縛電流的總和。
A magnetic dipole is the far-field limit of a current loop; its moment is current times loop area directed by the right-hand rule, and its field has the same angular structure as an electric dipole field. A uniform magnetic field exerts torque rather than net force on a magnetic dipole, while field gradients produce translational force, the effect used in the Stern-Gerlach experiment to separate spin states. The macroscopic field of a permanent magnet can likewise be understood as the sum of many atomic moments and bound currents.

磁場對運動電荷不做功，因為洛倫茲磁力永遠垂直於速度；電動機與磁鐵吸引的能量來源需追溯到電源維持電流或材料內能的變化。這個看似矛盾的結論是檢驗能量會計的試金石：固定電流與固定磁通兩種約束下，機械功與場能變化的符號關係不同。混淆約束條件，是磁能計算中最隱蔽的錯誤。
The magnetic field does no work on a moving charge because the Lorentz magnetic force is always perpendicular to velocity; energy for motors and magnet attraction must be traced to supplies maintaining currents or changes in material internal energy. This apparently paradoxical conclusion is a touchstone for energy accounting: under fixed-current and fixed-flux constraints, the sign relation between mechanical work and field-energy change differs. Confusing constraint conditions is the most hidden error in magnetic energy calculations.

電感把磁通鏈與電流的線性關係封裝成電路參數，自感描述線圈自身磁通，互感描述兩線圈間的耦合且滿足互易性。諾伊曼公式把互感寫成兩迴路的雙重線積分，顯示它只依賴幾何。變壓器、無線充電與超導量子干涉器件都建立在互感與磁通量子化的不同層次之上。
Inductance packages the linear relation between flux linkage and current into a circuit parameter; self-inductance describes a coil's own flux and mutual inductance describes coupling between two coils with reciprocity. The Neumann formula writes mutual inductance as a double line integral over two loops, showing that it depends only on geometry. Transformers, wireless charging, and superconducting quantum interference devices all build on different levels of mutual inductance and flux quantisation.

```mermaid
flowchart TD
    A[穩恒電流 Steady current] --> B{對稱性 Symmetry?}
    B -->|高 High| C[安培環流 Ampere circulation]
    B -->|低 Low| D[矢量勢積分 Vector potential]
    D --> E[取旋度 Curl]
    C --> F[磁場 Magnetic field]
    E --> F
    F --> G[力矩與能量 Torque and energy]
    G --> H[檢查約束 Check constraints]
```

## Deep Dive 5：介質、邊界條件與 Maxwell 方程 Media and Maxwell Equations

介電質的極化在體內產生束縛電荷、在表面產生束縛面電荷，電位移的引入使高斯定律只含自由電荷，從而把實驗可控量放在方程右邊。線性各向同性介質中極化與電場成正比，比例由電極化率刻畫，介電常數隨之定義。介電球在均勻外場中的解顯示內部場均勻但被削弱，外部場是原場加偶極場，這是邊界匹配的典範結果。
Polarisation of a dielectric produces bound charge in the volume and bound surface charge at boundaries; introducing electric displacement makes Gauss law contain only free charge, placing the experimentally controlled quantity on the right-hand side. In a linear isotropic dielectric polarisation is proportional to electric field through susceptibility, from which permittivity is defined. A dielectric sphere in a uniform external field has a uniform but reduced internal field, while the external field is the original field plus a dipole field, a paradigmatic boundary-matching result.

磁性材料的磁化產生束縛體電流與面電流，磁場強度的旋度只含自由電流，於是安培定律在有磁介質時仍保持簡潔形式。順磁、抗磁與鐵磁的差別在於磁化率的符號、大小與歷史依賴，鐵磁的磁滯回線面積直接量度每周期耗散的能量。退磁場依賴樣品形狀，細長針與薄片在同一外場中的內部場可以差異巨大。
Magnetisation of magnetic materials produces bound volume and surface currents; the curl of magnetic field strength contains only free current, so Ampère law keeps a clean form in magnetic media. Paramagnetism, diamagnetism, and ferromagnetism differ in sign, magnitude, and history dependence of susceptibility, and the area of a ferromagnetic hysteresis loop directly measures energy dissipated per cycle. The demagnetising field depends on sample shape, so a long needle and a thin plate can have very different internal fields in the same applied field.

界面條件把微分方程與材料邊界接合：電場切向分量在靜電情形連續，電位移法向分量的跳變等於自由面電荷；磁感應強度法向分量連續，磁場強度切向分量的跳變等於自由面電流。折射定律式的場線偏折由此而來，高介電常數一側的電場線更貼近法線。任何邊界匹配計算的第一步，都是逐項寫下這些條件而非憑記憶猜測。
Interface conditions join differential equations to material boundaries: tangential electric field is continuous in electrostatics and the jump in normal electric displacement equals free surface charge; normal magnetic flux density is continuous and the jump in tangential magnetic field strength equals free surface current. Refraction-like bending of field lines follows, with electric field lines closer to the normal on the high-permittivity side. The first step of any boundary-matching calculation is writing these conditions term by term rather than guessing from memory.

$$ \hat{\mathbf{n}}\times(\mathbf{E}_2-\mathbf{E}_1)=0,\qquad \hat{\mathbf{n}}\cdot(\mathbf{D}_2-\mathbf{D}_1)=\sigma_f $$

$$ \hat{\mathbf{n}}\cdot(\mathbf{B}_2-\mathbf{B}_1)=0,\qquad \hat{\mathbf{n}}\times(\mathbf{H}_2-\mathbf{H}_1)=\mathbf{K}_f $$

完整 Maxwell 方程在靜場四式之上加入法拉第感應與位移電流，兩項時間導數把電場與磁場耦合起來並預言電磁波。位移電流不是修補項，而是電荷守恆與安培定律相容的必然要求：充電電容器極板間沒有傳導電流，變化的電場卻必須產生磁場。榮譽 E&M I 以靜場為主，但每條靜場結論都應能指出它在完整理論中被哪一項修正。
The full Maxwell equations add Faraday induction and displacement current to the four static equations; the two time derivatives couple electric and magnetic fields and predict electromagnetic waves. Displacement current is not a patch but a necessity for compatibility between charge conservation and Ampère law: between charging capacitor plates there is no conduction current, yet the changing electric field must produce a magnetic field. Honors E&M I centres on statics, but every static conclusion should identify which term of the full theory corrects it.

$$ \nabla\times\mathbf{E}=-\frac{\partial\mathbf{B}}{\partial t},\qquad \nabla\times\mathbf{H}=\mathbf{J}_f+\frac{\partial\mathbf{D}}{\partial t} $$

能量與動量的局域守恆由坡印廷定理給出：場能密度變化率加能流散度等於場對電荷做功的負值。靜場中能流可以非零，例如交叉電磁場的裝置內部存在循環能流，儘管總能量不變。角動量儲存在場中則解釋了費曼圓盤悖論一類問題，顯示靜場並非沒有動力學內容。
Local conservation of energy and momentum is given by Poynting theorem: the rate of change of field energy density plus divergence of energy flux equals the negative of work done by fields on charges. Energy flux can be nonzero in static configurations, for example circulating inside devices with crossed electric and magnetic fields even while total energy is constant. Angular momentum stored in fields explains problems of the Feynman disk type and shows that statics is not devoid of dynamical content.

從靜場走向輻射的門檻是源的變化時間與光穿越系統時間之比：比值很大時準靜近似成立，比值接近一時必須使用推遲勢與完整波動方程。天線、波導與光學是後續課程的主題，但它們的邊界條件與多極語言全部繼承自本課程。把靜場學扎實，等於先掌握電動力學的語法，再學習它的詩篇。
The threshold from statics to radiation is the ratio of source variation time to light crossing time of the system: when the ratio is large the quasi-static approximation holds, and when it approaches unity retarded potentials and the full wave equation are required. Antennas, waveguides, and optics belong to later courses, but their boundary conditions and multipole language are inherited entirely from this course. Mastering statics means mastering the grammar of electrodynamics before its poetry.

```mermaid
graph LR
    A[靜電 Electrostatics] --> C[Maxwell 方程組 Maxwell equations]
    B[靜磁 Magnetostatics] --> C
    C --> D[法拉第感應 Faraday induction]
    C --> E[位移電流 Displacement current]
    D --> F[電磁波 Waves]
    E --> F
    F --> G[輻射與光學 Radiation and optics]
    C --> H[坡印廷定理 Poynting theorem]
```

## 十道詳解 Ten Worked Solutions

### 詳解 1：均勻帶電實心球的場與勢

半徑為 R、總電荷為 Q 的均勻帶電絕緣球具有完整球對稱性，高斯面選同心球面後通量只由包圍電荷決定。球外包圍全部電荷，場與點電荷相同；球內包圍電荷按體積比例隨半徑立方增長，場因此隨半徑線性增加。把場由無窮遠積分回來得到勢，球心勢是表面勢的一點五倍。
A uniformly charged insulating sphere of radius R and total charge Q has full spherical symmetry, so choosing a concentric Gaussian sphere makes flux depend only on enclosed charge. Outside, all charge is enclosed and the field equals that of a point charge; inside, enclosed charge grows with the cube of radius by volume fraction, so the field increases linearly with radius. Integrating the field inward from infinity gives the potential, with the centre at one and a half times the surface value.

$$ E(r)=\frac{Qr}{4\pi\varepsilon_0 R^3}\ (r<R),\qquad E(r)=\frac{Q}{4\pi\varepsilon_0 r^2}\ (r>R) $$

取 Q 為一奈庫侖、R 為十厘米，表面場強約為每米九百伏特，半半徑處約為每米四百五十伏特。數值檢查同時驗證了線性內場與平方反比外場在邊界連續，這是因為體電荷分布沒有面電荷跳變。若改為導體球，全部電荷移到表面，內場變為零而外場不變，對比凸顯源分布而非總電荷決定內部結構。
With Q of one nanocoulomb and R of ten centimetres, the surface field is about nine hundred volts per metre and the field at half radius about four hundred fifty volts per metre. The numerical check also verifies continuity between the linear interior field and inverse-square exterior field, because a volume charge distribution has no surface-charge jump. For a conducting sphere instead, all charge moves to the surface, the interior field vanishes while the exterior is unchanged, highlighting that source distribution rather than total charge determines internal structure.

### 詳解 2：平行板電容器的電容與儲能

忽略邊緣效應時，平行板間電場均勻，大小由面電荷密度除以介電常數給出，電勢差等於場強乘以板距。電容因此正比於面積、反比於間距，加入介電質時再乘以相對介電常數。儲能可用電容與電勢差平方一半計算，也可由場能密度乘以板間體積得到，兩條路徑必須一致。
Neglecting fringing, the field between parallel plates is uniform with magnitude given by surface charge density over permittivity, and potential difference equals field times plate separation. Capacitance is therefore proportional to area and inversely proportional to gap, multiplied by relative permittivity when a dielectric is inserted. Stored energy can be computed as half capacitance times squared potential difference, or as field energy density times the volume between plates; the two routes must agree.

$$ C=\frac{\varepsilon_0 A}{d},\qquad U=\frac{1}{2}CV^2=\frac{\varepsilon_0 E^2}{2}Ad $$

面積一百平方厘米、間距一毫米的空氣電容器電容約為八十八點五皮法，充到一百伏特時儲能約為零點四四微焦。這個能量雖小，卻足以說明靜電放電為何能損壞電子元件：能量集中在極小體積與極短時間內釋放。縮小間距提高電容的同時也提高擊穿風險，設計必須在兩者之間取捨。
An air capacitor of area one hundred square centimetres and gap one millimetre has capacitance about eighty-eight point five picofarads and stores about zero point four four microjoules at one hundred volts. Small as this energy is, it explains why electrostatic discharge damages electronics: the energy is released in a tiny volume over a very short time. Reducing the gap raises capacitance while also raising breakdown risk, and design must trade one against the other.

### 詳解 3：接地導體平面外的鏡像力

點電荷位於接地無限導體平面外距離 d 處，鏡像法在平面另一側等距處放置等量異號電荷，兩者勢在平面上處處抵消，滿足接地邊界。物理半空間中的場等於兩電荷場之和，導體表面感應電荷總量等於負的原電荷。原電荷受力等於它與鏡像電荷之間的庫侖吸引力，方向指向平面。
A point charge at distance d outside a grounded infinite conducting plane is handled by placing an equal opposite image charge at the mirror position; their potentials cancel everywhere on the plane, satisfying the grounded boundary. The field in the physical half-space equals the sum of the two charge fields, and total induced surface charge equals the negative of the original charge. Force on the original charge equals Coulomb attraction toward its image, directed toward the plane.

$$ F=\frac{1}{4\pi\varepsilon_0}\frac{q^2}{(2d)^2}=\frac{q^2}{16\pi\varepsilon_0 d^2} $$

一微庫侖電荷距平面一厘米時吸引力約為二十二點五牛頓，遠大於其重力，顯示靜電吸附在微機電系統中不可忽略。距離減半時力增為四倍，這種強距離依賴使表面粗糙度與間隙控制成為器件可靠性的關鍵。注意鏡像電荷不是真實電荷，它只在物理區域重現正確場。
A one-microcoulomb charge one centimetre from the plane experiences attraction of about twenty-two point five newtons, far exceeding its weight and showing that electrostatic adhesion cannot be ignored in microelectromechanical systems. Halving the distance quadruples the force, and this strong distance dependence makes surface roughness and gap control central to device reliability. Note that the image charge is not real; it reproduces the correct field only in the physical region.

### 詳解 4：電偶極子的軸向場與力矩

電偶極矩由負電荷指向正電荷，軸線遠處的勢是偶極項，取負梯度得到場強按距離立方衰減且軸向係數為二。赤道面上的場方向與偶極矩相反且大小只有軸向的一半，這種各向異性是偶極場的指紋。均勻外場中力矩等於偶極矩叉乘電場，勢能等於負的點積，穩定平衡在同向時取得。
The dipole moment points from negative to positive charge; far along the axis the potential is the dipole term, and taking its negative gradient gives a field decaying as inverse cube of distance with axial coefficient two. In the equatorial plane the field points opposite the moment with half the axial magnitude, an anisotropy that fingerprints a dipole field. In a uniform external field torque equals moment cross field and potential energy equals the negative dot product, with stable equilibrium when aligned.

$$ E_{\text{axis}}=\frac{2p}{4\pi\varepsilon_0 r^3},\qquad \boldsymbol{\tau}=\mathbf{p}\times\mathbf{E},\qquad U=-\mathbf{p}\cdot\mathbf{E} $$

分子尺度偶極矩約十的負二十九次方庫侖米，在一奈米軸向距離產生的場約為每米一點八億伏特，足以顯著極化鄰近分子。這個估計解釋了氫鍵與溶劑化能的量級，也提醒連續介質近似在分子尺度必然粗糙。把偶極場外推到源尺寸以內會發散，實際電荷分布的有限大小會截斷這種發散。
A molecular-scale dipole moment of about ten to the minus twenty-ninth coulomb-metres produces an axial field near one hundred eighty million volts per metre at one nanometre, enough to polarise neighbouring molecules strongly. This estimate explains the scale of hydrogen bonding and solvation energies and warns that continuum approximations are necessarily crude at molecular scales. Extrapolating the dipole field inside the source size diverges, while the finite size of a real charge distribution cuts off that divergence.

### 詳解 5：介電球在均勻外場中的邊界匹配

半徑為 a、相對介電常數為 εr 的介電球置於均勻外場中，軸對稱性使勢展開只含勒讓德一階項：球內是均勻場對應的線性勢，球外是原均勻場加偶極勢。在球面上匹配勢連續與電位移法向分量連續，解出內部場削弱因子與外部偶極矩。這是分離變數與界面條件合作的標準範例。
A dielectric sphere of radius a and relative permittivity εr in a uniform external field has axial symmetry, so the potential expansion contains only the first Legendre term: inside it is the linear potential of a uniform field, and outside it is the original uniform field plus a dipole potential. Matching continuity of potential and of normal electric displacement on the sphere gives the internal field reduction factor and the external dipole moment. This is the standard example of separation of variables cooperating with interface conditions.

$$ \mathbf{E}_{\text{in}}=\frac{3}{\varepsilon_r+2}\mathbf{E}_0,\qquad \mathbf{p}=4\pi\varepsilon_0 a^3\frac{\varepsilon_r-1}{\varepsilon_r+2}\mathbf{E}_0 $$

相對介電常數為四時內部場恰為外場的一半，偶極係數則為二分之一乘以幾何因子。當介電常數趨向無窮，結果回到導體球的偶極矩與內部零場，極限檢查通過。這個解也是克勞修斯—莫索蒂關係把微觀極化率與宏觀介電常數相連的幾何基礎。
For relative permittivity four, the internal field is exactly half the external field and the dipole coefficient is one half times the geometric factor. As permittivity tends to infinity the result returns to the conducting-sphere dipole moment and zero internal field, passing the limit check. This solution is also the geometric basis of the Clausius-Mossotti relation connecting microscopic polarisability with macroscopic permittivity.

### 詳解 6：長直導線的磁場與兩導線間力

無限長直導線的磁場繞導線成同心圓，安培環路選同心圓後環流化為場強乘以圓周，直接解出場按距離反比衰減。方向由右手定則給出，拇指沿電流、四指沿磁場。第二根平行導線處在第一根的磁場中受洛倫茲力，電流同向相吸、反向相斥。
The magnetic field of an infinite straight wire circles the wire concentrically; choosing a concentric circular Amperian loop turns circulation into field strength times circumference and directly gives inverse-distance decay. Direction follows the right-hand rule, thumb along current and fingers along field. A second parallel wire sits in the field of the first and feels a Lorentz force, attracting for currents in the same direction and repelling for opposite directions.

$$ B=\frac{\mu_0 I}{2\pi r},\qquad \frac{F}{L}=\frac{\mu_0 I_1 I_2}{2\pi d} $$

十安培電流在兩厘米外產生約零點一毫特斯拉的磁場，約為地磁場的兩倍。安培的舊定義正是建立在兩導線間力的精確測量上，顯示靜磁公式曾直接支撐單位制。實際導線有限長時，靠近端部的場偏離此公式，偏差尺度由距離與導線長度之比控制。
A ten-ampere current produces a field of about zero point one millitesla at two centimetres, roughly twice the geomagnetic field. The former definition of the ampere rested precisely on measuring force between two wires, showing that magnetostatic formulas once directly supported the unit system. For a wire of finite length the field near its ends departs from this formula, with deviation controlled by the ratio of distance to wire length.

### 詳解 7：理想螺線管與環形線圈

理想長螺線管用矩形安培環路分析：管內場均勻且沿軸向，管外場近似為零，環流條件給出場強等於真空磁導率乘以單位長度匝數與電流。環形線圈則把場約束在環內，場強隨半徑反比變化，因為同一安培環路在不同半徑處的周長不同。兩者都是對稱性把積分方程化為代數方程的典範。
An ideal long solenoid is analysed with a rectangular Amperian loop: the interior field is uniform and axial, the exterior field is approximately zero, and circulation gives field strength as vacuum permeability times turns per unit length times current. A toroidal coil confines its field inside the ring, with strength varying inversely with radius because the same Amperian loop has different circumference at different radii. Both are paradigms of symmetry reducing an integral equation to algebra.

$$ B=\mu_0 n I,\qquad B_{\text{toroid}}=\frac{\mu_0 N I}{2\pi r} $$

每米一千匝、電流兩安培的螺線管內部場約為二點五一毫特斯拉，加鐵芯後可放大數百倍但受飽和限制。螺線管端部的邊緣場是加速器與磁共振成像中場均勻性設計的主要敵人。環形線圈漏磁小，因此在電感與變壓器中受青睞，代價是繞線工藝較複雜。
A solenoid with one thousand turns per metre carrying two amperes has an interior field of about two point five one millitesla; an iron core can amplify this hundreds of times but is limited by saturation. Fringing fields at solenoid ends are the main enemy of field-uniformity design in accelerators and magnetic resonance imaging. Toroidal coils leak little flux and are therefore favoured for inductors and transformers, at the cost of more complex winding.

### 詳解 8：電流環軸線上的場與磁偶極極限

半徑為 R 的圓形電流環，軸線上由對稱性只剩軸向場分量，畢奧—薩伐爾積分中每個電流元的貢獻投影後相同，積分化為圓周乘以單元貢獻。環心處場最強，遠離環面後按距離立方衰減，正是磁偶極場的軸向形式。這個計算把畢奧—薩伐爾定律、多極展開與磁矩定義一次連接起來。
For a circular current loop of radius R, symmetry leaves only the axial field component on its axis; in the Biot-Savart integral every current element contributes the same projected amount, so the integral becomes circumference times a single-element contribution. The field is strongest at the centre and decays as inverse cube of distance far from the loop plane, exactly the axial form of a magnetic dipole field. This calculation connects Biot-Savart law, multipole expansion, and the definition of magnetic moment in one stroke.

$$ B_z(z)=\frac{\mu_0 I R^2}{2(R^2+z^2)^{3/2}},\qquad B_z(0)=\frac{\mu_0 I}{2R} $$

五安培電流、半徑五厘米的線圈中心場約為六十二點八微特斯拉，與地磁場同量級。亥姆霍茲線圈把兩個這樣的環相距一個半徑放置，使中心附近場的二階變化互相抵消，得到大體積均勻場。原子物理實驗常用它抵消地磁場，設計原理正是軸向場公式的泰勒展開。
A five-ampere loop of radius five centimetres has a centre field of about sixty-two point eight microtesla, the same order as the geomagnetic field. Helmholtz coils place two such loops one radius apart so that second-order variation near the centre cancels, yielding a large uniform-field volume. Atomic physics experiments use them to cancel the geomagnetic field, and the design principle is precisely the Taylor expansion of the axial field formula.

### 詳解 9：同軸電纜的電容與電感

同軸電纜內導體半徑 a、外導體內半徑 b，單位長度電荷在兩導體間產生徑向電場，積分得到電勢差正比於半徑比的自然對數，電容因此由對數因子決定。磁場方面，安培定律給出導體間的環向磁場，磁通積分給出單位長度電感。兩者乘積恰為真空光速平方的倒數，預示傳輸線波速。
In a coaxial cable with inner conductor radius a and outer conductor inner radius b, charge per unit length produces a radial electric field between conductors; integrating gives potential difference proportional to the natural logarithm of the radius ratio, so capacitance is fixed by that logarithmic factor. For the magnetic field, Ampère law gives an azimuthal field between conductors and flux integration gives inductance per unit length. Their product is exactly the inverse square of the vacuum speed of light, foreshadowing transmission-line wave speed.

$$ \frac{C}{L}=\frac{2\pi\varepsilon_0}{\ln(b/a)},\qquad \frac{\mathcal{L}}{L}=\frac{\mu_0}{2\pi}\ln\frac{b}{a} $$

內半徑一毫米、外半徑五毫米時單位長度電容約為三十四點六皮法每米，電感約為零點三二微亨每米。特性阻抗由電感與電容之比的平方根給出，約為九十六歐姆，接近常見射頻電纜規格。靜場計算由此直接通向高頻傳輸線理論，是課程連貫性的最佳例證。
With inner radius one millimetre and outer radius five millimetres, capacitance per unit length is about thirty-four point six picofarads per metre and inductance about zero point three two microhenries per metre. Characteristic impedance, the square root of inductance over capacitance, is about ninety-six ohms, close to common radio-frequency cable specifications. Static calculation thus leads directly to high-frequency transmission-line theory, the best illustration of the coherence of this course.

### 詳解 10：電感儲能與磁場能量密度

電感器充電時電源對抗自感電動勢做功，積分得到儲能為電感乘以電流平方的一半。把同一能量寫成磁場能量密度在體積上的積分，螺線管情形兩種算法一致，能量密度正比於磁感應強度平方除以真空磁導率。斷電時這份能量必須有去處，否則電感兩端電壓會衝高到擊穿絕緣或產生電弧。
When an inductor charges, the supply works against self-induced electromotive force, and integration gives stored energy as half inductance times squared current. Writing the same energy as an integral of magnetic energy density over volume agrees for a solenoid, with density proportional to squared magnetic flux density over vacuum permeability. On switch-off this energy must go somewhere, otherwise voltage across the inductor rises until insulation breaks down or an arc forms.

$$ U=\frac{1}{2}\mathcal{L}I^2,\qquad u_B=\frac{B^2}{2\mu_0} $$

十毫亨電感通以兩安培電流儲能零點零二焦耳，足以在斷開時產生明顯火花，繼電器電路因此並聯續流二極管。超導磁體把同樣原理放大到兆焦量級，失超保護成為磁共振與粒子加速器設計的核心安全課題。能量會計在這裡不是抽象練習，而是直接決定器件生死。
A ten-millihenry inductor carrying two amperes stores zero point zero two joules, enough for a visible spark on disconnection, which is why relay circuits add flyback diodes. Superconducting magnets scale the same principle to megajoules, making quench protection a central safety topic in magnetic resonance and particle accelerator design. Energy accounting here is not an abstract exercise but directly decides device survival.

## 總結與學習路徑 Summary and Study Path

榮譽電磁學 I 的主線可以壓縮成一句話：源與邊界共同決定場，勢與對稱性使求解成為可能，多極展開與介質模型把複雜分布整理成可測參數。掌握這條主線後，法拉第定律、位移電流與電磁波只是把靜場語法加上時間導數。反之，若邊界條件與唯一性含糊，後續電動力學的每個推導都會在同一個地方出錯。
The main line of Honors Electromagnetism I compresses into one sentence: sources and boundaries jointly determine fields, potentials and symmetry make solution possible, and multipole expansion with medium models organise complicated distributions into measurable parameters. Once this line is mastered, Faraday law, displacement current, and electromagnetic waves merely add time derivatives to static grammar. Conversely, if boundary conditions and uniqueness remain vague, every later electrodynamics derivation will fail at the same place.

建議的練習順序是先用高斯與安培定律處理高對稱問題，再用分離變數與鏡像法處理邊界問題，然後用多極展開估計遠場，最後把介質與能量會計合併檢查。每道題都應寫出小參數、極限檢查與單位檢查，三者缺一便不算完成。這種紀律正是榮譽課程與普通課程的真正差別所在。
The recommended practice order is to handle high-symmetry problems with Gauss and Ampère laws first, then boundary problems with separation and images, then far fields with multipole estimates, and finally combined checks of media and energy accounting. Every problem should state its small parameter, limit check, and unit check; missing any one means it is not finished. This discipline is the real difference between an honors course and an ordinary one.

```mermaid
mindmap
  root((榮譽電磁學 I Honors EM I))
    靜電 Electrostatics
      泊松方程 Poisson
      唯一性 Uniqueness
      電容 Capacitance
    邊界值 Boundary values
      分離變數 Separation
      鏡像法 Images
      格林函數 Green function
    多極 Multipoles
      偶極 Dipole
      四極 Quadrupole
    靜磁 Magnetostatics
      矢量勢 Vector potential
      電感 Inductance
    介質 Media
      極化 Polarisation
      磁化 Magnetisation
```

## References 參考文獻

- Maxwell (1865), *A Dynamical Theory of the Electromagnetic Field*, Philosophical Transactions of the Royal Society.
- Stratton (1941), *Electromagnetic Theory*, McGraw-Hill.
- Jackson (1999), *Classical Electrodynamics*, 3rd edition, Wiley.
- Purcell (2013), *Electricity and Magnetism*, 3rd edition with Morin, Cambridge University Press.
- Griffiths (2017), *Introduction to Electrodynamics*, 4th edition, Cambridge University Press.
- Landau (1984), *Electrodynamics of Continuous Media*, 2nd edition with Lifshitz, Pergamon.
