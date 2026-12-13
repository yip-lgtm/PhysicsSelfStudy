# PHYS 5170 — Solid State Physics I 固體物理學（一）

> HKUST PHYS 5170 | MSc elective 研究生選修 | Bilingual self-study archive 中英對照深度自學檔案
> Prerequisites 先修：quantum mechanics 量子力學、statistical mechanics 統計力學、electromagnetism 電磁學、linear algebra 線性代數。

## 課程定位 Course Positioning

Solid State Physics I asks how $10^{23}$ interacting electrons and ions produce metals, insulators, semiconductors, magnets and superconductors. It is not a catalogue of materials; it is a language of symmetry, reciprocal space, quasiparticles and order parameters that lets one predict conductivity, heat capacity, optical absorption and magnetic response from a crystal structure.

固體物理學（一）要回答的核心問題是：約 $10^{23}$ 個互相作用的電子與離子，如何共同產生金屬、絕緣體、半導體、磁體與超導體等截然不同的宏觀行為。本課程不是材料名錄，而是一套由對稱性、倒易空間、準粒子與序參量組成的語言；掌握這套語言之後，讀者應能由晶體結構出發，推斷電導、熱容、光吸收與磁響應，並明白每一個近似在何處失效、失效時會出現甚麼新物理。

本檔案保留原文的關鍵事實與數字：矽在 300 K 的能隙為 1.12 eV，砷化鎵為 1.42 eV，銅的費米能量約 7.0 eV，銅的晶格常數為 3.61 Å，典型費米速度約 $10^6$ m/s，矽中聲速約 $5\times10^3$ m/s。這些數字不是裝飾，而是檢查推導是否合理的第一道防線：若算出的能隙差一個數量級、費米速度接近光速、或聲子頻率遠超紅外範圍，通常代表單位、邊界條件或模型假設出了錯。

學習方法上，每一節先給英文物理圖像，再給中文詳解，最後落到可計算的方程與可測量的量。讀者應反覆練習三種轉換：由實空間結構轉到倒易空間，由微觀哈密頓量轉到低能有效理論，由色散關係轉到態密度與輸運係數。這三種轉換正是固體物理專家與背誦名詞者之間的分界。

| 主題 Topic | 核心問題 Core question | 主要可觀測量 Observable |
|---|---|---|
| 能帶 Bands | 電子能在哪裏傳播？ | 電阻率、霍爾係數、光學能隙 |
| 聲子 Phonons | 晶格如何攜帶熱？ | 熱容、熱導率、中子散射 |
| 磁性 Magnetism | 自旋如何排列？ | 磁化率、磁滯、磁振子 |
| 超導 Superconductivity | 電阻為何消失？ | 臨界溫度、邁斯納效應、能隙 |
| 拓撲 Topology | 邊界態為何受保護？ | 量子霍爾電導、表面態 |

## 一、核心心智模型（5 個）Five Core Mental Models

### 核心心智模型 1：週期勢能與 Bloch 定理給出能帶

An electron in a perfect crystal does not see a random landscape; it sees the same potential in every unit cell. Bloch 1929 proved that eigenstates can be labelled by a band index $n$ and crystal momentum $\mathbf{k}$, with a plane-wave envelope modulated by a cell-periodic function. Energies $E_n(\mathbf{k})$ form bands separated by gaps.

晶體中的電子看到的不是雜亂無章的勢能地形，而是每個原胞中重複出現的同一勢能。Bloch 1929 證明，本徵態可用能帶指標 $n$ 與晶體動量 $\mathbf{k}$ 標記，其波函數是平面波包絡乘以一個與晶格同週期的函數。能量 $E_n(\mathbf{k})$ 隨 $\mathbf{k}$ 連續變化形成能帶，能帶之間可以存在沒有傳播態的能隙。這個模型最深刻之處在於尺度分離：原胞內部的原子尺度物理藏在週期函數裏，而長距離輸運主要由能帶色散的形狀、斜率與曲率決定。

$$V(\mathbf{r}+\mathbf{R})=V(\mathbf{r}),\qquad \psi_{n\mathbf{k}}(\mathbf{r})=e^{i\mathbf{k}\cdot\mathbf{r}}u_{n\mathbf{k}}(\mathbf{r}),\qquad u_{n\mathbf{k}}(\mathbf{r}+\mathbf{R})=u_{n\mathbf{k}}(\mathbf{r})$$

中文要點：$\mathbf{R}$ 是晶格平移向量，$\mathbf{k}$ 不是自由電子的真動量，而是守恆到相差一個倒易晶格向量 $\mathbf{G}$ 的晶體動量。電子被外場加速時，$\hbar\dot{\mathbf{k}}$ 等於外力；電子被聲子或雜質散射時，$\mathbf{k}$ 的改變必須連同 $\mathbf{G}$ 一起記帳。忘記這一點，就會誤解 Umklapp 過程為何能產生熱阻、為何金屬電阻率在高溫近似線性上升。

典型帶寬約 1–10 eV，與原子能級間距同量級；矽能隙 1.12 eV 使它在室溫只有少量熱激發載流子，砷化鎵 1.42 eV 直接能隙則適合發光器件。判斷材料是金屬還是絕緣體，第一步不是看化學名稱，而是看費米能級是否落在能帶之內：落在帶內且有部分填充，通常是金屬；落在能隙且低溫無載流子，通常是絕緣體或半導體。強關聯材料是重要例外，後文根本分歧會專門處理。

### 核心心智模型 2：倒易晶格與 Brillouin 區編碼對稱性

The reciprocal lattice $\{\mathbf{G}\}$ defined by $e^{i\mathbf{G}\cdot\mathbf{R}}=1$ organises diffraction and crystal momentum. The first Brillouin zone is the Wigner–Seitz cell of reciprocal space; high-symmetry points $\Gamma,X,L,K$ mark where ARPES and quantum oscillations probe the band structure. Bethe 1929 and Slater 1934 developed the symmetry language still used daily.

倒易晶格由條件 $e^{i\mathbf{G}\cdot\mathbf{R}}=1$ 定義，它同時組織 X 射線與中子衍射的峰位，以及晶體動量的等價類。第一 Brillouin 區是倒易空間的 Wigner–Seitz 原胞，所有不等價的 $\mathbf{k}$ 都可摺疊回這個區域。高對稱點如 $\Gamma$、$X$、$L$、$K$ 不是地圖上的裝飾標籤，而是實驗真正測量的位置：角分辨光電子能譜沿這些路徑畫出色散，量子振盪測量費米面在這些方向的截面積。

$$ \mathbf{a}_i\cdot\mathbf{b}_j=2\pi\delta_{ij},\qquad |\mathbf{G}|\sim\frac{2\pi}{a}\sim2\times10^{10}\ \mathrm{m^{-1}}\quad(a\sim0.3\ \mathrm{nm}) $$

中文要點：實空間晶格越大，倒易空間越小；超晶格與摩爾紋材料之所以出現平坦能帶，正是因為實空間週期變大、Brillouin 區縮小、能帶被多次摺疊。當自由電子拋物線被摺疊回第一區，區邊界滿足 Bragg 條件 $|\mathbf{k}|=|\mathbf{k}+\mathbf{G}|$，週期勢能的傅里葉分量把兩個簡併平面波混合，劈裂出大小 $2|V_{\mathbf{G}}|$ 的能隙。這就是近自由電子圖像的全部精髓。

衍射峰、能隙位置與費米面形狀其實是同一幾何的三種讀法。看到衍射圖，先讀出倒易晶格；看到能帶圖，先問橫軸路徑穿過哪些高對稱點；看到輸運各向異性，先懷疑費米面不是球面。專家讀固體物理圖表時，腦中同時保留實空間與倒易空間兩張地圖，並隨時在兩者之間翻譯。

### 核心心智模型 3：聲子是量子化的集體晶格振動

A crystal with $N$ atoms and $Z$ atoms per primitive cell has $3Z$ phonon branches: three acoustic and $3Z-3$ optical. Born 1912 and von Kármán 1913 founded lattice dynamics; acoustic phonons are Goldstone modes of broken continuous translation symmetry, gapless with $\omega=v_s|\mathbf{q}|$ at small $\mathbf{q}$.

若原胞有 $Z$ 個原子，晶體共有 $3Z$ 支聲子分支，其中三支是聲學支，其餘 $3Z-3$ 支是光學支。聲學支在長波長極限相當於整塊晶體的彈性波，頻率隨波矢線性趨零；光學支則是原胞內原子相對運動，即使波矢為零也有有限頻率。Born 1912 與 von Kármán 1913 建立晶格動力學時，關鍵洞見是把原子位移看成耦合諧振子網絡，再用傅里葉變換把耦合方程對角化成獨立的簡正模。

$$\det\left[D_{\alpha\beta}(\mathbf{q})-\omega^2\delta_{\alpha\beta}\right]=0,\qquad D_{\alpha\beta}(\mathbf{q})=\frac{1}{M}\sum_{\mathbf{R}}\Phi_{\alpha\beta}(\mathbf{R})e^{i\mathbf{q}\cdot\mathbf{R}}$$

中文要點：動力學矩陣 $D$ 的本徵值給出 $\omega^2$，本徵向量給出原子如何相對運動。聲子不是某一個原子的振動，而是整個晶體的集體激發；正因如此，聲子能攜帶熱流、散射電子、參與超導配對，也能在拉曼與紅外光譜中留下指紋。熱導率的動理學估計 $\kappa=\frac13 C v_s^2\tau$ 把熱容、聲速與散射時間連在一起，是檢查任何熱輸運說法的快速工具。

低溫熱容的 Debye $T^3$ 定律來自聲學聲子態密度正比於 $\omega^2$；高溫 Dulong–Petit 定律則來自每個諧振模平均能量趨近 $k_BT$。同一套聲子圖像同時解釋兩端極限，中間溫度則需要真實色散與光學支貢獻。能說清這三段行為，才算真正理解聲子，而不是只記住名詞。

### 核心心智模型 4：序參量、對稱破缺與相變

Landau 1937 reduced phase transitions to an order parameter $\phi$, a symmetry group $G$ in the high-temperature phase, and a subgroup $H\subset G$ when $\langle\phi\rangle\neq0$. Ferromagnetism, superconductivity and charge-density waves differ in what $\phi$ is, not in the logic of symmetry breaking.

Landau 1937 把相變壓縮成三個要素：序參量 $\phi$、高溫相的對稱群 $G$、低溫相保留下來的子群 $H\subset G$。鐵磁體的序參量是磁化向量 $\mathbf{M}$，超導體的是複數配對振幅 $\Delta e^{i\theta}$，電荷密度波的是密度調製的振幅與相位。材料千差萬別，但判斷相變的第一步相同：先問哪個對稱性被破缺、序參量如何變換、自由能中哪些項被對稱性允許。

$$F[\phi]=F_0+a(T-T_c)\phi^2+b\phi^4+c|\nabla\phi|^2+\cdots,\qquad \xi\sim|T-T_c|^{-\nu},\quad \chi\sim|T-T_c|^{-\gamma}$$

中文要點：Landau 展開的威力在於普適性。臨界指數 $\nu$、$\gamma$ 主要由空間維度、序參量分量數與作用程決定，而不是由化學細節決定；這解釋了為何磁體、液氣臨界點與超流體可以共享同一組指數。它的局限同樣清楚：平均場忽略漲落，在低維或臨界區附近會給出錯誤指數，需要重正化群修正。拓撲序更進一步，基態簡併與邊界激發不能只靠局域序參量分類。

Weiss 1907 的分子場、Bardeen 1957 與 Cooper 1957 和 Schrieffer 1957 的 BCS 理論、Peierls 1955 的晶格不穩定性分析，都可放進序參量框架比較。專家之間的共同語言不是某個材料，而是「對稱性—序參量—漲落—普適類」這條推理鏈。

### 核心心智模型 5：多體物理以準粒子與湧現激發運作

Landau 1956 Fermi-liquid theory says low-energy excitations near a Fermi surface behave as long-lived quasiparticles with renormalised mass $m^*$ and charge. When quasiparticles die, strange metals, spin liquids and fractional quantum Hall states appear. Laughlin 1983 described fractional charge; Tsui 1982, Stormer 1982 and Gossard 1982 discovered the fractional quantum Hall effect.

真實固體有約 $10^{23}$ 個互相作用的電子，直接求解多體波函數不可能。Landau 1956 的費米液體理論指出，費米面附近的低能激發仍像長壽命粒子，只是質量、電荷與相互作用被重正化；銅的費米能量約 7.0 eV，簡單金屬的 $m^*/m_e$ 約 0.5–5，重費米子化合物如 CeCu$_6$ 可達 10–100。準粒子圖像成功時，電阻、熱容與磁化率都能用近自由粒子公式加修正參數描述。

$$\frac{1}{\tau}\propto\frac{(k_BT)^2+(\hbar\omega)^2}{E_F},\qquad C=\gamma T,\quad \gamma\propto m^*k_F$$

中文要點：準粒子散射率正比於 $T^2$ 與 $\omega^2$，是費米液體最可檢驗的預言之一；低溫電阻率的 $T^2$ 項、熱容的線性項都與此相連。當實驗看到電阻率正比於 $T$、譜函數沒有尖銳準粒子峰，專家會說準粒子圖像正在崩潰，系統可能進入奇異金屬或強關聯相。磁振子、等離子體子、激子、極化子與分數電荷激發，都是不同自由度組織出的湧現粒子。

因此固體物理的第五個心智模型是分層思維：先找低能自由度，再問它們像甚麼粒子、帶甚麼量子數、如何衰變。能帶電子、聲子、磁振子與 Cooper 對不在同一層次，卻共享同一套提問方式。

```mermaid
graph TD
    A[Crystal structure 晶體結構] --> B[Reciprocal lattice 倒易晶格]
    B --> C[Bands and Fermi surface 能帶與費米面]
    A --> D[Phonons 聲子]
    C --> E[Transport 輸運]
    D --> E
    C --> F[Order parameter 序參量]
    F --> G[Magnetism / Superconductivity 磁性與超導]
    E --> H[Quasiparticles 準粒子]
    G --> H
```

## 二、根本分歧（3 個）Three Fundamental Disagreements

### 根本分歧 1：自由電子優先還是緊束縛優先

Position A, the Kittel 1953 tradition, starts from nearly free electrons, folds parabolas into the Brillouin zone, and treats $V_{\mathbf{G}}$ as a perturbation. It explains sodium, potassium and aluminium beautifully. Position B, the Slater 1934 tight-binding tradition, starts from atomic orbitals and hopping integrals; it is indispensable for copper 3d bands, iron magnetism, silicon $sp^3$ hybrids and modern topological models.

分歧一是教學與建模的起點之爭。自由電子派以 Kittel 1953 與 Ashcroft 1976、Mermin 1976 的傳統為代表，先畫空晶格拋物線，再摺疊進 Brillouin 區，最後把週期勢能當微擾；這條路線對鈉、鉀、鋁等近自由電子金屬極為成功，費米面形狀與霍爾效應都一目了然。緊束縛派以 Slater 1934 與 Koster 1954 的方法為代表，先取原子軌道作基底，再計算格點間跳躍積分；銅的 3d 能帶、鐵的磁性、矽的 $sp^3$ 雜化與多數拓撲模型離開緊束縛幾乎無法表述。

兩派最強論點其實互補：近自由電子回答「為何弱勢能已能打開能隙」，緊束縛回答「能帶的軌道成分與化學趨勢從何而來」。只學前者，讀不懂以跳躍參數寫成的現代文獻；只學後者，又容易忘記費米面幾何與 Bragg 散射的直觀。成熟做法是雙向翻譯：給一個緊束縛模型，能畫出色散與費米面；給一張能帶圖，能猜出主要軌道成分與跳躍方向。Hohenberg 1964、Kohn 1965 與 Sham 1965 的密度泛函理論在實踐中跨越兩派，但其 Kohn–Sham 能帶仍需謹慎詮釋，不能無條件當作真實激發能。

### 根本分歧 2：獨立粒子圖像還是強關聯現實

Band theory predicts many semiconductors to about 0.1 eV, yet Mott 1949, Anderson 1958 and Hubbard 1963 showed that when on-site repulsion $U$ exceeds bandwidth $W$, a half-filled band can become an insulator. Bednorz 1986 and Müller 1986 cuprates keep the argument alive: doped Mott insulator or paired band electrons?

分歧二是固體物理最深的理論裂縫。獨立粒子派指出，能帶理論加密度泛函能把矽、鍺、砷化鎵等半導體的能隙與有效質量算到約 0.1 eV 量級，整個半導體工業都建立在這套圖像上。強關聯派以 Mott 1949、Anderson 1958、Hubbard 1963 為源頭，指出當格點內庫侖排斥 $U$ 大於帶寬 $W$，半填充能帶可以局域化成 Mott 絕緣體，氧化鎳與釩氧化物正是能帶理論定性失敗的例子。

Bednorz 1986 與 Müller 1986 發現銅氧化物高溫超導後，這場爭論變成四十年的未決問題：超導究竟源於摻雜 Mott 絕緣體的強關聯物理，還是仍可由某種推廣的配對理論描述？動態平均場理論 Metzner 1989、Vollhardt 1989 與 Georges 1992 等人的工作提供了中間道路，把局域關聯精確處理、把動量依賴近似掉。判斷一個材料落在哪一側，要看 $U/W$、填充數、軌道簡併與實驗譜函數，而不是看它是否「看起來像金屬」。

### 根本分歧 3：體態晶體學還是表面、低維與拓撲

Bulk Bloch theory assumes an infinite perfect crystal. Klitzing 1980 quantum Hall effect, Novoselov 2004 and Geim 2004 graphene, Kane 2005 and Mele 2005 topological insulators, and Cao 2018 magic-angle twisted bilayer graphene show that boundaries, dimension and topology can dominate.

分歧三是研究前沿的重心之爭。體態派認為無限完美晶體的 Bloch 理論是根基，表面只是微擾，二維材料是特例；這套理論被角分辨光電子能譜、量子振盪與中子散射反覆驗證，教科書也因此以體態為先。低維拓撲派指出，Klitzing 1980 的整數量子霍爾效應、Novoselov 2004 與 Geim 2004 的石墨烯、Kane 2005 與 Mele 2005 的拓撲絕緣體、Cao 2018 的魔角扭轉雙層石墨烯，都不能只靠體態能帶理解：邊界態、拓撲不變量、摩爾紋平坦帶與 Mermin 1966、Wagner 1966 的漲落定理共同決定物理。

兩派的真正分歧不在誰對誰錯，而在課程與研究資源應先投向何處。若只教體態，學生面對現代文獻會處處卡住；若跳過體態直接講拓撲，學生又缺乏費米面、對稱性與散射的根基。合理次序是先體態、後邊界，並在每一步標明假設：平移對稱是否仍在、時間反演是否破缺、維度是否改變了漲落與序的穩定性。

```mermaid
graph TD
    A[Material 材料] --> B{U/W small? 關聯弱?}
    B -->|Yes 是| C[Band theory 能帶理論]
    B -->|No 否| D[Mott / DMFT 強關聯]
    A --> E{Dimension / topology? 維度與拓撲?}
    E -->|Bulk 體態| F[Bloch + Fermi surface]
    E -->|Edge / 2D 邊界二維| G[Topological states 拓撲態]
    C --> H[Predict observables 預測可觀測量]
    D --> H
    F --> H
    G --> H
```

## 三、深度理解 10 問 Ten Probing Questions

### 深度理解 1：Bloch 定理為何來自離散平移對稱？準晶會破壞甚麼？

Because $[H,T_{\mathbf{R}}]=0$ for every lattice translation, $H$ and translations share eigenstates with $T_{\mathbf{R}}\psi=e^{i\mathbf{k}\cdot\mathbf{R}}\psi$. Shechtman 1984 quasicrystals have long-range order without periodicity, so ordinary $\mathbf{k}$ and a finite Brillouin zone fail; cut-and-project methods restore a higher-dimensional description.

哈密頓量與每個晶格平移算符對易，因為動能項平移不變、勢能項滿足 $V(\mathbf{r}+\mathbf{R})=V(\mathbf{r})$。平移算符彼此對易，構成阿貝爾群，因此可與哈密頓量同時對角化，本徵值必為相位 $e^{i\mathbf{k}\cdot\mathbf{R}}$，這正是 Bloch 形式。Shechtman 1984 發現的準晶有長程有序與尖銳衍射峰，卻沒有週期平移，普通 $\mathbf{k}$ 標記與有限 Brillouin 區隨之失效；Levine 1984、Steinhardt 1984 的高維投影圖像把準晶看成高維週期結構的低維切片，Bloch 思想以推廣形式存活。深度理解的標誌，是能說清定理依賴哪個對稱性，而不是背出波函數形式。

### 深度理解 2：近自由電子能隙為何是 $2|V_{\mathbf{G}}|$？

At a zone boundary two plane waves $\mathbf{k}$ and $\mathbf{k}-\mathbf{G}$ are degenerate. The Fourier component $V_{\mathbf{G}}$ couples them into symmetric and antisymmetric standing waves with energies split by $2|V_{\mathbf{G}}|$; one piles charge on ions, the other between ions.

在 Brillouin 區邊界，波矢 $\mathbf{k}$ 與 $\mathbf{k}-\mathbf{G}$ 的自由電子能量相等，微擾論的分母趨零，必須先在簡併子空間對角化。週期勢能的傅里葉分量 $V_{\mathbf{G}}$ 是兩個平面波之間的耦合矩陣元，對角化後得到對稱與反對稱駐波，能量分別移動 $\pm|V_{\mathbf{G}}|$，能隙因此是 $2|V_{\mathbf{G}}|$。物理圖像同樣重要：一種駐波把電荷堆在離子位置、勢能較低，另一種把電荷堆在離子之間、勢能較高。能隙不是「電子撞牆反彈」的古典結果，而是駐波電荷分佈不同造成的能量劈裂。

$$E_{\pm}=\frac{\hbar^2k^2}{2m}\pm|V_{\mathbf{G}}|,\qquad E_g=2|V_{\mathbf{G}}|$$

### 深度理解 3：聲子為何有色散 $\omega(\mathbf{q})$ 而不是單一頻率？

Atoms are coupled, so normal modes are waves labelled by wavevector $\mathbf{q}$ and branch $s$. Changing $\mathbf{q}$ changes phase relations between cells and therefore restoring forces; acoustic branches start at zero, optical branches start finite.

單個諧振子只有一個頻率，耦合振子網絡卻有大量簡正模。每個模式由波矢 $\mathbf{q}$ 與分支 $s$ 標記，相鄰原胞的相位差是 $\mathbf{q}\cdot\mathbf{R}$；相位差改變時，原子間相對位移與回復力隨之改變，頻率自然成為 $\omega_s(\mathbf{q})$。聲學支長波長時相鄰原子幾乎同相運動，回復力小、頻率趨零；光學支原胞內原子反相運動，即使 $\mathbf{q}=0$ 也有有限頻率。色散曲線的斜率給群速度，曲率與平坦段決定態密度峰，聲子壽命則由非諧散射決定。

### 深度理解 4：Drude 模型成功在哪、失敗在哪？

Drude 1900 explained Ohm's law, Hall effect sign for simple metals and thermal conductivity order of magnitude with $\sigma=ne^2\tau/m$. It failed on electronic heat capacity, predicting far too large a value, and on positive Hall coefficients. Sommerfeld 1928 Fermi statistics fixed the heat capacity; band theory fixed the Hall sign via holes.

Drude 1900 把電子看成經典氣體，得到電導率 $\sigma=ne^2\tau/m$，成功解釋歐姆定律、簡單金屬霍爾效應符號與熱導率量級。兩個著名失敗迫使理論升級：其一，經典電子氣預言的電子熱容遠大於實驗，因為實際上只有費米面附近約 $k_BT/E_F$ 比例的電子能被熱激發；Sommerfeld 1928 引入費米統計後，熱容變成正比於 $T$ 的小量。其二，某些金屬霍爾係數為正，經典電子氣無法解釋；能帶理論指出近滿帶的空穴以正電荷方式響應，符號問題迎刃而解。Drude 公式形式被保留，$\tau$ 與 $n$ 的微觀詮釋卻被徹底更換。

$$\sigma=\frac{ne^2\tau}{m^*},\qquad R_H=-\frac{1}{ne}\ \text{(electrons)},\qquad R_H=+\frac{1}{pe}\ \text{(holes)}$$

### 深度理解 5：費米能級態密度為何決定低溫電子性質？

At low temperature only states within $k_BT$ of $E_F$ can change occupation. Hence heat capacity, Pauli susceptibility, conductivity and superconducting pairing all scale with $g(E_F)$, the density of states at the Fermi level.

低溫下，費米海深處的電子沒有空態可躍遷，完全填滿的能帶也不響應弱外場；真正參與物理的只有費米能級附近寬度約 $k_BT$ 的薄殼。於是電子熱容係數 $\gamma$、Pauli 磁化率、電導率與超導配對強度都正比於或強烈依賴費米能級態密度 $g(E_F)$。這解釋了為何能帶圖上費米能級附近的小特徵——平坦帶、van Hove 奇點、狄拉克點——能造成宏觀性質的巨大差異，也解釋了為何總電子數龐大卻只有少數電子決定低溫行為。

$$g(E)=\sum_n\int\frac{d^3k}{(2\pi)^3}\delta(E-E_n(\mathbf{k})),\qquad \gamma=\frac{\pi^2k_B^2}{3}g(E_F)$$

### 深度理解 6：BCS 超導能隙從何而來？

Bardeen 1957, Cooper 1957 and Schrieffer 1957 showed phonon-mediated attraction pairs electrons near the Fermi surface into Cooper pairs. The condensate opens a gap $\Delta$ in the excitation spectrum, with $2\Delta(0)\approx3.53k_BT_c$ in weak coupling.

Cooper 1957 先證明費米海之上的兩個電子即使只有微弱吸引也會束縛成對；Bardeen 1957 與 Schrieffer 1957 再把這個想法推廣成多體基態：費米面附近電子通過聲子交換形成自旋單態、動量相反的 Cooper 對，凝聚成宏觀相位相干的序參量。激發一個準粒子需要拆散配對並付出能隙 $\Delta$ 的代價，弱耦合極限給出普適比值 $2\Delta(0)\approx3.53k_BT_c$。能隙不是單電子能帶隙，而是多體凝聚體的激發隙；這正是超導體電阻消失與邁斯納效應的共同根源。

### 深度理解 7：拓撲絕緣體的表面態為何受時間反演保護？

Kane 2005 and Mele 2005 predicted insulators with a bulk gap but gapless helical surface states. Time-reversal symmetry forces Kramers degeneracy at surface high-symmetry points, so non-magnetic disorder cannot backscatter a surface electron without flipping spin.

拓撲絕緣體的體態有能隙，表面卻有無能隙的螺旋態：自旋方向與動量鎖定，往右走的電子自旋向上、往左走的自旋向下。Kane 2005 與 Mele 2005 指出，時間反演對稱保證表面高對稱點的 Kramers 簡併；非磁性雜質要把電子背散射，必須同時翻轉自旋，而時間反演對稱禁止這種矩陣元，因此表面態對普通無序穩健。Bernevig 2006、Hughes 2006、Zhang 2006 提出具體材料方案，Konig 2007 實驗確認。保護不是魔法，而是對稱性對散射通道的選擇定則。

### 深度理解 8：霍爾係數符號為何能區分電子與空穴？

In a magnetic field carriers deflect sideways until a Hall electric field balances the Lorentz force. The sign of $R_H$ follows carrier charge in a single-band model; near a band top, effective mass is negative and holes carry the current with positive sign.

磁場中載流子受洛倫茲力偏轉，電荷在樣品側面累積，直到霍爾電場與磁力平衡。單帶模型中霍爾係數符號直接跟隨載流子電荷；但在能帶頂部附近，電子有效質量為負，集體響應等價於正電荷空穴。實驗上霍爾測量因此同時給出載流子濃度與類型，是半導體摻雜表徵的日常工具。多帶材料如半金屬中，電子與空穴貢獻競爭，霍爾係數隨磁場與溫度變化，簡單符號判讀失效，必須做多帶擬合。

### 深度理解 9：光學聲子何時拉曼活化、何時紅外活化？

Selection rules follow symmetry: infrared activity requires a changing dipole moment, Raman activity requires changing polarisability. In centrosymmetric crystals, mutual exclusion makes modes either IR or Raman active, not both.

光學聲子能否被光激發，取決於它如何變換。紅外吸收要求振動產生變化的電偶極矩，拉曼散射要求振動改變極化率張量。具有反演中心的晶體中，模式有確定宇稱：奇宇稱模式可紅外活化，偶宇稱模式可拉曼活化，兩者互斥。矽的區中心光學聲子是拉曼活化而非紅外活化，正是這種選擇定則的日常例子。讀光譜時先問對稱性，再問頻率，順序不可顛倒。

### 深度理解 10：Kondo 效應與 Wilson 重正化群為何是里程碑？

Kondo 1964 explained the low-temperature resistivity minimum from magnetic impurities; perturbation theory diverged logarithmically. Wilson 1975 numerical renormalisation group showed screening of the impurity spin into a singlet, a non-perturbative fixed-point picture.

含磁性雜質的金屬電阻率在低溫出現極小值並重新上升，Kondo 1964 用自旋翻轉散射解釋，微擾計算卻出現對數發散，提示低溫物理不能靠逐階微擾。Wilson 1975 的數值重正化群把能量尺度逐層積分掉，證明雜質自旋最終被傳導電子屏蔽成單態，系統流向強耦合不動點。這是理論物理的里程碑，因為它示範了如何處理多尺度、非微擾問題，同一思想後來貫穿臨界現象、量子雜質與強關聯物理。電阻極小值背後，是一整套尺度流動的世界觀。

```mermaid
graph TD
    A[Question 問題] --> B{Symmetry? 對稱性}
    B --> C[Bloch / selection rules]
    A --> D{Density of states? 態密度}
    D --> E[Low-T properties 低溫性質]
    A --> F{Interactions? 相互作用}
    F --> G[BCS / Kondo / Mott]
    C --> H[Answer with scale 用尺度作答]
    E --> H
    G --> H
```

## 四、Deep Dive 1..5 深入專題

### Deep Dive 1：能帶理論基礎——Bloch、Brillouin 區與費米面

Band theory workflow: choose a structure, build reciprocal lattice, compute $E_n(\mathbf{k})$, fill electrons to $E_F$, draw the Fermi surface, then derive density of states, velocities and effective masses. Ashcroft 1976 and Mermin 1976 remain the clearest exposition; Kittel 1953 gives the compact version.

能帶理論的完整工作流是：先確定晶體結構與原胞，再建倒易晶格與 Brillouin 區，然後計算色散 $E_n(\mathbf{k})$，按電子數填充至費米能級，畫出費米面，最後由色散導出態密度、群速度與有效質量。任何一步出錯，後面全部錯位：原胞選錯會摺疊出假能帶，電子數數錯會把費米能級放錯位置，自旋簡併漏掉會把態密度差一倍。

| English | 中文 | Meaning 意義 |
|---|---|---|
| Band index | 能帶指標 | 第幾條色散曲面 |
| Crystal momentum | 晶體動量 | 守恆到相差 $\mathbf{G}$ |
| Fermi surface | 費米面 | $E_n(\mathbf{k})=E_F$ 的等能面 |
| Effective mass | 有效質量 | 色散曲率的倒數 |
| Group velocity | 群速度 | $\mathbf{v}=\hbar^{-1}\nabla_{\mathbf{k}}E$ |

$$\mathbf{v}_n(\mathbf{k})=\frac{1}{\hbar}\nabla_{\mathbf{k}}E_n(\mathbf{k}),\qquad \left(\frac{1}{m^*}\right)_{ij}=\frac{1}{\hbar^2}\frac{\partial^2E}{\partial k_i\partial k_j}$$

中文詳解：有效質量不是電子真的變重或變輕，而是晶格週期勢能對加速響應的編碼。能帶底部曲率為正，電子像正質量粒子；能帶頂部曲率為負，空穴圖像更自然；狄拉克點附近色散線性，有效質量概念失效，要改用費米速度描述。石墨烯費米速度約 $10^6$ m/s 且與載流子濃度無關，正是線性色散的標誌。工程上，矽電子有效質量與谷簡併決定遷移率與器件電流，能帶工程就是刻意調整這些量。

決策流程：先問材料是金屬、半導體還是絕緣體，再問能隙是直接還是間接，再問費米面形狀與主要軌道成分。直接能隙適合發光，間接能隙如矽適合電子器件但發光效率低；這個簡單區分解釋了矽主宰邏輯芯片、砷化鎵與氮化鎵主宰光電器件的產業格局。

```mermaid
graph TD
    A[Structure 結構] --> B[Reciprocal lattice 倒易晶格]
    B --> C[Dispersion 色散]
    C --> D[Fill electrons 填充電子]
    D --> E[Fermi surface 費米面]
    E --> F[DOS / velocity / mass 態密度速度質量]
    F --> G[Device / experiment 器件與實驗]
```

### Deep Dive 2：聲子、熱性質與芯片熱管理

Phonons carry heat in insulators and semiconductors, scatter electrons in metals, and set thermal expansion through anharmonicity. Debye 1912 $T^3$ law, Einstein 1907 single-frequency model and Boltzmann transport together span the temperature range.

聲子在絕緣體與半導體中是主要熱載體，在金屬中既攜熱又散射電子，非諧性還決定熱膨脹與聲子壽命。Einstein 1907 用單一頻率近似光學支，Debye 1912 用線性色散與截止頻率描述聲學支，兩者合起來覆蓋多數熱容曲線。芯片熱管理面對的正是聲子物理：界面聲子模式不匹配造成熱邊界電阻，納米結構中聲子平均自由程與器件尺寸可比，傅里葉熱傳導定律開始失效。

| English | 中文 | Meaning 意義 |
|---|---|---|
| Acoustic branch | 聲學支 | 長波長彈性波 |
| Optical branch | 光學支 | 原胞內相對運動 |
| Debye temperature | Debye 溫度 | 聲子譜的特徵尺度 |
| Umklapp process | 倒逆過程 | 動量改變含 $\mathbf{G}$ |
| Thermal conductivity | 熱導率 | 熱流對溫度梯度的響應 |

$$C_V=\frac{12\pi^4}{5}Nk_B\left(\frac{T}{\Theta_D}\right)^3\quad(T\ll\Theta_D),\qquad \kappa=\frac13Cv_s^2\tau$$

中文詳解：Debye $T^3$ 定律的推導只需三步：聲學聲子態密度正比於 $\omega^2$，每個模式平均能量由 Bose 分佈給出，積分換元後溫度只以 $T^3$ 出現。鋁的 Debye 溫度約 428 K，鉛約 105 K，鑽石高達約 2230 K；數值越大，晶格越硬、聲速越高。工程師選散熱材料時，鑽石與碳化矽的高熱導率正來自強共價鍵與高聲速，而合金化散射聲子則是熱電材料降低熱導率的常用手段。

雙原子鏈模型給出最清楚的分支圖像：聲學支與光學支在區邊界打開頻隙，質量差越大頻隙越大。把這個一維圖像推廣到三維並加上極化方向，就得到真實晶體的聲子譜骨架；中子非彈性散射與非彈性 X 射線散射測量的正是這張譜。

### Deep Dive 3：磁性——由 Hund 定則到自旋液體

Magnetism starts from atomic Hund rules, exchange interactions and anisotropy. Weiss 1907 mean field, Heisenberg 1928 exchange model and spin-wave theory explain ferromagnets; frustration can prevent order entirely and produce spin liquids.

固體磁性由三層物理疊加：原子層的 Hund 定則決定局域磁矩大小，格點間交換作用決定磁矩如何排列，各向異性決定磁化方向的難易。Weiss 1907 分子場給出居里溫度的平均場估計，Heisenberg 1928 交換模型寫下自旋間相互作用，自旋波理論則描述有序態之上的集體激發——磁振子，其低溫磁化強度按 Bloch $T^{3/2}$ 定律下降。

| English | 中文 | Meaning 意義 |
|---|---|---|
| Exchange interaction | 交換作用 | 自旋排列的能量來源 |
| Magnon | 磁振子 | 自旋波的量子 |
| Frustration | 阻挫 | 相互作用無法同時滿足 |
| Spin liquid | 自旋液體 | 無序卻強關聯的磁態 |
| Anisotropy | 各向異性 | 磁化方向的能量偏好 |

$$H=-J\sum_{\langle ij\rangle}\mathbf{S}_i\cdot\mathbf{S}_j,\qquad M(T)=M(0)\left[1-BT^{3/2}\right]$$

中文詳解：交換常數 $J$ 為正傾向鐵磁排列，為負傾向反鐵磁排列，但真實材料中直接交換、超交換與雙交換競爭，符號由軌道填充與鍵角決定，Goodenough 1955 與 Kanamori 1959 的規則正是整理這種化學趨勢。三角晶格反鐵磁體中三個自旋無法兩兩反平行，阻挫使系統在極低溫仍不有序，可能形成自旋液體，激發分數化為自旋子。磁性因此是檢驗多體理論的理想場：同一哈密頓量在不同晶格幾何下給出鐵磁、反鐵磁、螺旋序或液體態。

應用上，永磁材料要高各向異性與高居里溫度，自旋電子學要可控的磁隧穿與自旋流，量子磁體則提供分數化激發的實驗平台。讀磁性論文先問三件事：磁矩來自哪個軌道、交換路徑是甚麼、基態破缺了哪個對稱性。

```mermaid
graph TD
    A[Atomic moment 原子磁矩] --> B[Exchange 交換]
    B --> C{Frustrated? 阻挫?}
    C -->|No 否| D[Ordered magnet 有序磁體]
    C -->|Yes 是| E[Spin liquid 自旋液體]
    D --> F[Magnons 磁振子]
    E --> G[Spinons 自旋子]
```

### Deep Dive 4：超導——由 BCS 到銅氧化物

Superconductivity combines zero resistance, Meissner expulsion and flux quantisation. London 1935 equations describe screening; BCS 1957 explains conventional superconductors; cuprates, iron-based superconductors and MgB$_2$ show pairing can be far richer.

超導的三大標誌是零電阻、邁斯納磁場排斥與磁通量子化。London 1935 方程以穿透深度 $\lambda$ 描述磁場在超導體表面衰減，Pippard 1953 引入相干長度 $\xi$，Abrikosov 1957 預言第二類超導體的渦旋晶格。BCS 理論解釋傳統超導體的配對與能隙，銅氧化物、鐵基超導體與二硼化鎂則顯示配對對稱性、多帶效應與強關聯能把圖像推向更豐富的領域。

| English | 中文 | Meaning 意義 |
|---|---|---|
| Cooper pair | Cooper 對 | 束縛的電子對 |
| Penetration depth | 穿透深度 | 磁場衰減長度 $\lambda$ |
| Coherence length | 相干長度 | 序參量變化尺度 $\xi$ |
| Vortex | 渦旋 | 量子化磁通線 |
| Critical field | 臨界磁場 | 破壞超導的磁場 |

$$\nabla^2\mathbf{B}=\frac{\mathbf{B}}{\lambda^2},\qquad \Phi_0=\frac{h}{2e},\qquad \kappa=\frac{\lambda}{\xi}$$

中文詳解：磁通量子 $h/2e$ 中的因子 2 是配對電荷為 $2e$ 的直接證據，實驗測量比任何理論口號都更有力。$\kappa=\lambda/\xi$ 小於 $1/\sqrt2$ 是第一類超導體，大於則是第二類，後者在混合態中以渦旋形式容納磁通，因而能承受高磁場，成為超導磁體的實用材料。鉛薄膜、二硼化鎂的相干長度與穿透深度估計，是把 BCS 能隙、費米速度與臨界磁場連起來的標準練習。銅氧化物 $d$ 波配對在節點方向能隙為零，低溫性質呈冪律而非指數衰減，與傳統 $s$ 波形成鮮明對照。

### Deep Dive 5：拓撲凝聚態——由量子霍爾到摩爾紋

Topology classifies phases by global invariants rather than local order. Klitzing 1980 quantised Hall conductance, Thouless 1982 TKNN invariant, Haldane 1988 Chern insulator model and Cao 2018 moiré flat bands form one storyline: bulk invariant dictates boundary states.

拓撲相的分類不用局域序參量，而用整體不變量。Klitzing 1980 發現霍爾電導以 $e^2/h$ 為單位精確量子化，Thouless 1982 與 Kohmoto 1982、Nightingale 1982、Nijs 1982 的 TKNN 理論把量子化追溯到能帶的陳數，Haldane 1988 在無外磁場模型中實現陳絕緣體，Cao 2018 摩爾紋平坦帶則把拓撲、關聯與超導放進同一可調平台。體態—邊界對應是貫穿全線的原則：體態不變量改變之處，邊界必須出現無能隙態。

| English | 中文 | Meaning 意義 |
|---|---|---|
| Chern number | 陳數 | 能帶的拓撲不變量 |
| Berry curvature | Berry 曲率 | $\mathbf{k}$ 空間的幾何場 |
| Edge state | 邊界態 | 邊界上的傳導通道 |
| Moiré band | 摩爾紋能帶 | 扭轉超晶格的摺疊能帶 |
| Flat band | 平坦帶 | 動能被抑制的能帶 |

$$\sigma_{xy}=C\frac{e^2}{h},\qquad C=\frac{1}{2\pi}\int_{\mathrm{BZ}}\Omega(\mathbf{k})\,d^2k$$

中文詳解：Berry 曲率 $\Omega(\mathbf{k})$ 是波函數幾何在動量空間的場強，陳數 $C$ 是它在整個 Brillouin 區的積分，必須是整數。整數不能連續改變，所以拓撲相只有在能隙關閉時才能轉變；這解釋了量子霍爾平台的驚人精確度，也解釋了為何拓撲保護對無序穩健。石墨烯費米速度與載流子濃度無關、扭轉雙層石墨烯魔角約 1.1 度出現平坦帶，都是幾何與對稱共同作用的結果。分類拓撲相的決策流程是：先列對稱性，再問維度，最後查不變量類型。

```mermaid
graph TD
    A[Symmetries 對稱性] --> B[Dimension 維度]
    B --> C[Invariant 不變量]
    C --> D{Nontrivial? 非平庸?}
    D -->|Yes 是| E[Protected boundary 受保護邊界]
    D -->|No 否| F[Trivial insulator 平庸絕緣體]
    E --> G[Quantised response 量子化響應]
```

## 五、十條編號詳解 Worked Solutions 1–10

以下十題全部連數值作答。常數取 $\hbar=1.055\times10^{-34}$ J·s、$m_e=9.11\times10^{-31}$ kg、$e=1.602\times10^{-19}$ C、$k_B=1.381\times10^{-23}$ J/K $=8.617\times10^{-5}$ eV/K。The ten solutions below all carry numerical values, using the constants stated here.

### 詳解 1：銅的費米波矢、費米能量與費米速度

情境：銅每個原子貢獻一個傳導電子，電子密度 $n=8.47\times10^{28}$ m$^{-3}$，求 $k_F$、$E_F$、$v_F$ 與費米溫度 $T_F$。自由電子氣在三維中填滿半徑 $k_F$ 的球，計入自旋二重簡併，$n=k_F^3/(3\pi^2)$，因此

$$k_F=(3\pi^2n)^{1/3}=\left(29.61\times8.47\times10^{28}\right)^{1/3}\approx1.36\times10^{10}\ \mathrm{m^{-1}}$$

$$E_F=\frac{\hbar^2k_F^2}{2m_e}\approx\frac{(1.055\times10^{-34})^2(1.36\times10^{10})^2}{2\times9.11\times10^{-31}}\approx1.13\times10^{-18}\ \mathrm{J}\approx7.0\ \mathrm{eV}$$

$$v_F=\frac{\hbar k_F}{m_e}\approx1.57\times10^{6}\ \mathrm{m/s},\qquad T_F=\frac{E_F}{k_B}\approx8.1\times10^{4}\ \mathrm{K}$$

中文結論：$E_F\approx7.0$ eV 與課程給定值一致，$v_F$ 約為光速的百分之零點五，非相對論近似完全成立。$T_F$ 高達八萬開爾文，解釋了為何室溫下電子氣仍高度簡併、只有費米面附近約 $300/81000\approx0.4\%$ 的電子參與熱激發，電子熱容因此遠小於經典預言。English: $E_F\approx7.0$ eV matches the course value, $v_F$ is about half a percent of light speed so the non-relativistic treatment is safe, and $T_F\approx8.1\times10^4$ K explains why the electron gas stays highly degenerate at room temperature with only about 0.4 percent of electrons thermally active.

### 詳解 2：近自由電子能隙與區邊界能量

情境：一維晶格常數 $a=0.40$ nm，週期勢能傅里葉分量 $|V_G|=0.50$ eV，求第一 Brillouin 區邊界的自由電子能量與能隙。區邊界波矢 $k=\pi/a=7.85\times10^{9}$ m$^{-1}$，自由電子能量為

$$E_0=\frac{\hbar^2k^2}{2m_e}=\frac{\hbar^2\pi^2}{2m_ea^2}\approx3.77\times10^{-19}\ \mathrm{J}\approx2.35\ \mathrm{eV}$$

簡併的兩個平面波被 $V_G$ 混合，劈裂為 $E_\pm=E_0\pm|V_G|$，即 $1.85$ eV 與 $2.85$ eV，能隙 $E_g=2|V_G|=1.00$ eV。

中文結論：能隙大小只由勢能傅里葉分量決定，區邊界位置只由晶格常數決定；兩者獨立，正是能帶工程的兩個旋鈕——改成分調 $V_G$，改應變或超晶格週期調區邊界。矽能隙 1.12 eV 與此估計同量級，說明弱勢能圖像抓住了能隙的尺度，儘管矽的真實能帶需要更完整的計算。English: Gap size is set by the potential Fourier component and zone-boundary position by the lattice constant; independently tunable, they are the two knobs of band engineering — composition tunes $V_G$, strain or superlattice period tunes the boundary. Silicon's 1.12 eV gap is the same order, showing the weak-potential picture captures the scale.

### 詳解 3：緊束縛能帶寬度、有效質量與最大群速度

情境：一維緊束縛模型 $E(k)=E_0-2t\cos(ka)$，跳躍積分 $t=0.50$ eV，$a=0.30$ nm。帶寬為 $E_{\max}-E_{\min}=4t=2.0$ eV。帶底 $k=0$ 附近展開 $\cos(ka)\approx1-(ka)^2/2$，得 $E\approx(E_0-2t)+ta^2k^2$，與拋物線 $\hbar^2k^2/(2m^*)$ 比較：

$$m^*=\frac{\hbar^2}{2ta^2}=\frac{(1.055\times10^{-34})^2}{2(0.50\times1.602\times10^{-19})(0.30\times10^{-9})^2}\approx7.7\times10^{-31}\ \mathrm{kg}\approx0.85\,m_e$$

群速度 $v=\hbar^{-1}dE/dk=(2ta/\hbar)\sin(ka)$，最大值在 $ka=\pi/2$：

$$v_{\max}=\frac{2ta}{\hbar}\approx\frac{2(8.01\times10^{-20})(0.30\times10^{-9})}{1.055\times10^{-34}}\approx4.6\times10^{5}\ \mathrm{m/s}$$

中文結論：跳躍積分越大，能帶越寬、有效質量越小、速度越高；帶頂曲率為負，有效質量為負，空穴圖像隨之出現。$t$ 的典型量級零點一至一電子伏特，直接決定材料是寬帶金屬還是窄帶強關聯系統。English: Larger hopping means wider bands, smaller effective mass, and higher velocity; negative curvature at the band top gives negative effective mass and the hole picture. Typical $t$ of 0.1–1 eV decides whether a material is a wide-band metal or a narrow-band strongly correlated system.

### 詳解 4：Debye 溫度、截止頻率與低溫熱容

情境：鋁的 Debye 溫度 $\Theta_D=428$ K，求 Debye 截止角頻率、頻率，以及 $T=42.8$ K（即 $0.1\Theta_D$）時每摩爾晶格熱容。由 $k_B\Theta_D=\hbar\omega_D$：

$$\omega_D=\frac{k_B\Theta_D}{\hbar}=\frac{1.381\times10^{-23}\times428}{1.055\times10^{-34}}\approx5.6\times10^{13}\ \mathrm{rad/s},\qquad f_D=\frac{\omega_D}{2\pi}\approx8.9\times10^{12}\ \mathrm{Hz}$$

低溫 Debye 定律 $C_V=(12\pi^4/5)R(T/\Theta_D)^3$，其中 $12\pi^4/5\approx233.8$：

$$C_V\approx233.8\times8.314\times(0.1)^3\approx1.94\ \mathrm{J\,mol^{-1}K^{-1}}$$

中文結論：截止頻率約九太赫茲，落在遠紅外，與聲子譜的實驗尺度一致。$42.8$ K 時熱容只有高溫 Dulong–Petit 值 $3R\approx24.9$ J mol$^{-1}$K$^{-1}$ 的約百分之八，$T^3$ 壓低效應極強；實驗上畫 $C_V/T$ 對 $T^2$ 的直線，截距給電子項 $\gamma$、斜率給 Debye 溫度，是固體物理最標準的數據處理之一。English: The cutoff near nine terahertz sits in the far infrared, matching measured phonon spectra. At 42.8 K the heat capacity is only about eight percent of the Dulong–Petit value $3R$, showing the strength of $T^3$ suppression; plotting $C_V/T$ against $T^2$ gives the electronic $\gamma$ from the intercept and $\Theta_D$ from the slope.

### 詳解 5：Drude 弛豫時間、平均自由程與霍爾係數

情境：銅室溫電導率 $\sigma=5.96\times10^{7}$ S/m，$n=8.47\times10^{28}$ m$^{-3}$，$v_F=1.57\times10^{6}$ m/s（詳解 1）。由 $\sigma=ne^2\tau/m_e$：

$$\tau=\frac{\sigma m_e}{ne^2}=\frac{5.96\times10^{7}\times9.11\times10^{-31}}{8.47\times10^{28}\times(1.602\times10^{-19})^2}\approx2.5\times10^{-14}\ \mathrm{s}$$

$$\ell=v_F\tau\approx1.57\times10^{6}\times2.5\times10^{-14}\approx3.9\times10^{-8}\ \mathrm{m}=39\ \mathrm{nm},\qquad R_H=-\frac{1}{ne}\approx-7.4\times10^{-11}\ \mathrm{m^3/C}$$

中文結論：平均自由程約三十九納米，約為一百個晶格常數，電子在散射前穿越許多原胞，Bloch 波圖像因此自洽；若 $\ell$ 小到接近晶格常數，準粒子圖像便接近崩潰（Ioffe–Regel 判據）。霍爾係數負號確認銅以電子型載流子為主，量級與單帶估計一致。English: The mean free path of about 39 nm spans roughly one hundred lattice constants, so the Bloch-wave picture is self-consistent; approaching one lattice constant would signal quasiparticle breakdown by the Ioffe–Regel criterion. The negative Hall coefficient confirms electron-like carriers in copper at the single-band magnitude.

### 詳解 6：矽的本徵載流子、摻雜與費米能級移動

情境：矽能隙 $E_g=1.12$ eV，300 K 本徵載流子濃度 $n_i\approx1.0\times10^{10}$ cm$^{-3}$。先估計 400 K 的 $n_i$：$n_i\propto T^{3/2}\exp(-E_g/2k_BT)$，$E_g/(2k_B)\approx6499$ K，

$$\frac{n_i(400)}{n_i(300)}=\left(\frac{400}{300}\right)^{3/2}\exp\left[-6499\left(\frac{1}{400}-\frac{1}{300}\right)\right]\approx1.54\times e^{5.42}\approx3.5\times10^{2}$$

即 $n_i(400)\approx3.5\times10^{12}$ cm$^{-3}$。再考慮 300 K 摻雜 $N_D=1.0\times10^{16}$ cm$^{-3}$ 的 n 型矽：$n\approx N_D$，由質量作用定律 $np=n_i^2$ 得少數載流子 $p=n_i^2/N_D=10^{20}/10^{16}=1.0\times10^{4}$ cm$^{-3}$；費米能級相對本徵能級移動

$$E_F-E_i=k_BT\ln\frac{N_D}{n_i}=0.02585\times\ln(10^{6})\approx0.36\ \mathrm{eV}$$

中文結論：溫度升一百開爾文，本徵載流子增約三百五十倍，指數因子主宰一切，這是半導體器件溫度敏感的根源。摻雜把費米能級推向導帶零點三六電子伏特，少數載流子被壓低六個數量級，p–n 結的整流與光伏效應都建立在這種可控的不平衡之上。English: A hundred-kelvin rise multiplies intrinsic carriers about 350-fold; the exponential dominates, explaining semiconductor temperature sensitivity. Doping pushes the Fermi level 0.36 eV toward the conduction band and suppresses minority carriers by six orders of magnitude, the controlled imbalance behind p–n rectification and photovoltaics.

### 詳解 7：迴旋共振與 Landau 能級間距

情境：半導體電子有效質量 $m^*=0.10\,m_e$，磁場 $B=1.0$ T。迴旋角頻率與頻率：

$$\omega_c=\frac{eB}{m^*}=\frac{1.602\times10^{-19}\times1.0}{0.10\times9.11\times10^{-31}}\approx1.76\times10^{12}\ \mathrm{rad/s},\qquad f_c=\frac{\omega_c}{2\pi}\approx2.8\times10^{11}\ \mathrm{Hz}$$

Landau 能級間距 $\hbar\omega_c\approx1.85\times10^{-22}$ J $\approx1.16$ meV。與熱能比較：300 K 時 $k_BT\approx25.9$ meV，遠大於間距，能級被熱展寬淹沒；4 K 時 $k_BT\approx0.34$ meV，小於間距，量子振盪與量子霍爾平台才清晰可見。

中文結論：迴旋共振頻率直接量測有效質量，是能帶參數的經典實驗方法。量子極限要求 $\hbar\omega_c>k_BT$ 且大於散射展寬 $\hbar/\tau$，這解釋了為何量子霍爾實驗需要低溫、強磁場與高遷移率樣品三者同時滿足。English: Cyclotron frequency measures effective mass directly. The quantum limit needs $\hbar\omega_c$ above both $k_BT$ and scattering broadening $\hbar/\tau$, explaining why quantum Hall experiments demand low temperature, strong field, and high mobility simultaneously.

### 詳解 8：BCS 能隙與相干長度——以鋁為例

情境：鋁的超導臨界溫度 $T_c=1.18$ K，費米速度取 $v_F\approx2.0\times10^{6}$ m/s。弱耦合 BCS 關係 $2\Delta(0)=3.53\,k_BT_c$，即 $\Delta(0)=1.764\,k_BT_c$：

$$\Delta(0)=1.764\times8.617\times10^{-5}\times1.18\approx1.79\times10^{-4}\ \mathrm{eV}=0.179\ \mathrm{meV}$$

BCS 相干長度 $\xi_0=\hbar v_F/(\pi\Delta)$，$\Delta=1.79\times10^{-4}\times1.602\times10^{-19}\approx2.87\times10^{-23}$ J：

$$\xi_0=\frac{1.055\times10^{-34}\times2.0\times10^{6}}{\pi\times2.87\times10^{-23}}\approx2.3\times10^{-6}\ \mathrm{m}=2.3\ \mu\mathrm{m}$$

中文結論：能隙只有零點一八毫電子伏特，遠小於半導體能隙，卻足以在低溫完全改變輸運；相干長度達微米量級，意味 Cooper 對在空間上高度重疊、包含大量電子對，超導是集體凝聚而非孤立分子。$T_c$ 越高能隙越大、相干長度越短，銅氧化物奈米量級的 $\xi$ 與此形成對照，也使其對無序與晶界遠更敏感。English: A gap of only 0.179 meV, far below semiconductor gaps, still transforms low-temperature transport; the micrometre coherence length means Cooper pairs overlap heavily, so superconductivity is collective condensation, not isolated molecules. Higher $T_c$ means larger gap and shorter $\xi$; cuprate nanometre coherence lengths contrast sharply and bring far greater disorder sensitivity.

### 詳解 9：Pauli 磁化率估計

情境：估計銅傳導電子的 Pauli 自旋磁化率。費米能級態密度（每單位體積、每焦耳，含自旋）$g(E_F)=3n/(2E_F)$，取 $n=8.47\times10^{28}$ m$^{-3}$、$E_F=1.13\times10^{-18}$ J：

$$g(E_F)=\frac{3\times8.47\times10^{28}}{2\times1.13\times10^{-18}}\approx1.13\times10^{47}\ \mathrm{J^{-1}m^{-3}}$$

$$\chi_{\mathrm{Pauli}}=\mu_0\mu_B^2g(E_F)\approx(4\pi\times10^{-7})(9.27\times10^{-24})^2(1.13\times10^{47})\approx1.2\times10^{-5}$$

中文結論：Pauli 磁化率約 $10^{-5}$ 量級、與溫度近乎無關，因為只有費米面附近電子能翻轉自旋響應磁場；這與局域磁矩的 Curie 磁化率正比於 $1/T$ 形成鮮明對照，實驗上由溫度依賴性即可區分巡遊電子與局域磁矩。銅的總磁化率還包含離子實的抗磁貢獻，符號與大小需兩項相加才與實驗比較。English: Pauli susceptibility is of order $10^{-5}$ and nearly temperature-independent because only Fermi-surface electrons can flip spins, contrasting with Curie $1/T$ behaviour of local moments; temperature dependence alone distinguishes itinerant from localised magnetism. Copper's total susceptibility also includes core diamagnetism, so both terms must be summed before comparing with experiment.

### 詳解 10：量子霍爾電阻、磁長度與石墨烯 Landau 能級

情境：二維電子氣在 $B=10$ T 下處於填充因子 $\nu=2$ 平台。霍爾電導與電阻量子化為

$$\sigma_{xy}=\nu\frac{e^2}{h}=2\times\frac{(1.602\times10^{-19})^2}{6.626\times10^{-34}}\approx7.7\times10^{-5}\ \mathrm{S},\qquad R_{xy}=\frac{h}{\nu e^2}\approx1.29\times10^{4}\ \Omega$$

磁長度 $\ell_B=\sqrt{\hbar/(eB)}$：

$$\ell_B=\sqrt{\frac{1.055\times10^{-34}}{1.602\times10^{-19}\times10}}\approx8.1\times10^{-9}\ \mathrm{m}=8.1\ \mathrm{nm}$$

石墨烯費米速度 $v_F\approx1.0\times10^{6}$ m/s，第一 Landau 能級 $E_1=v_F\sqrt{2e\hbar B}$：

$$E_1=1.0\times10^{6}\sqrt{2\times1.602\times10^{-19}\times1.055\times10^{-34}\times10}\approx1.84\times10^{-20}\ \mathrm{J}\approx0.115\ \mathrm{eV}$$

中文結論：霍爾電阻約一萬二千九百歐姆的量子化精度可達十億分之一量級，成為電阻計量標準；磁長度八奈米給出 Landau 軌道尺度。石墨烯能級間距零點一一五電子伏特遠大於普通半導體在同一磁場的毫電子伏特間距（詳解 7），且按 $\sqrt{B}$ 而非 $B$ 增長，這是狄拉克色散的直接指紋，也是石墨烯量子霍爾效應能在較高溫度觀察的原因。English: The quantised Hall resistance near 12.9 kΩ is precise to about a part per billion and serves as the resistance standard; the 8.1 nm magnetic length sets the Landau orbit scale. Graphene's 0.115 eV level spacing dwarfs ordinary semiconductor millielectronvolt spacings at the same field and grows as $\sqrt{B}$, the direct fingerprint of Dirac dispersion and the reason its quantum Hall effect survives to higher temperatures.
