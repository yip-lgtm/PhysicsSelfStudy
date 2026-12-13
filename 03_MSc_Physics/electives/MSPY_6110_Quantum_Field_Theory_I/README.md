# MSPY 6110 — Quantum Field Theory I 量子場論 I

> **MSc Physics Elective | HKUST MSPY 6110**
> **相對論性量子場、正則量子化、費曼圖、重整化入門**
> **Relativistic quantum fields, canonical quantization, Feynman diagrams, renormalization**
> **Bilingual 深度自學檔案 · 中英對照**
> **約定 Conventions：自然單位 $\hbar=c=1$，度規 $(+,-,-,-)$，$p^2=m^2$**

---

## 導論：點解需要量子場論？
## Introduction: Why Quantum Field Theory Is Necessary

量子力學加狹義相對論，兩者一結婚就生出量子場論（QFT）。
原因好具體：相對論允許能量同質量互換，
$E=mc^2$ 意味住粒子數唔再守恆——高能碰撞可以創造粒子對，
衰變可以消滅粒子。固定粒子數嘅薛定諤波函數框架裝唔落呢件事。
解決方法係將場（field）提升為基本對象：
場喺每一個時空點都有自由度，量子化之後，
粒子就係場嘅激發量子，創造同湮滅只係激發數增減，
唔再係概念危機。

歷史主線：Klein 1926 同 Gordon 1926 寫出相對論性標量波方程；
Dirac 1928 為電子寫出一階方程，預言反粒子，
Anderson 1932 喺宇宙射線發現正電子證實；
Pauli 1940 證明自旋-統計定理；
Tomonaga 1946、Schwinger 1948、Feynman 1949 三條路線
建成量子電動力學（QED），Dyson 1949 證明三者等價；
Ward 1950 嘅恆等式保證規範不變性喺量子層面存活；
Wilson 1974 嘅重整化群改變成個領域對「無窮大」嘅理解；
Gross 1973、Wilczek 1973、Politzer 1973 發現漸近自由，
令量子色動力學（QCD）成為強相互作用理論。
Peskin 1995 同 Weinberg 1995 嘅教科書，
係本課嘅標準參照（Peskin & Schroeder 第 1–7 章為主）。

本課目標好實在：學完之後，你要能夠
（1）由拉氏量寫出運動方程同傳播子；
（2）用正則量子化或者路徑積分建立自由場嘅 Fock 空間；
（3）用費曼規則計算樹圖（tree-level）散射截面；
（4）講得清重整化做緊乜、跑動耦合點嚟。
呢四樣係入粒子物理、凝聚態場論、弦論嘅共同門票。

---

## 問題 1：5 個核心心智模型
## Question 1: The 5 Core Mental Models

### 核心心智模型 1：場比粒子更基本
**Fields are more fundamental than particles.**

二次量子化（second quantization）統一量子力學同相對論：
場係算符，粒子係場模嘅量子激發。
波粒二象性唔再係謎——場永遠係場，
「粒子性」嚟自激發數嘅離散性同探測器嘅局域響應。
真空唔係空無一物，而係場嘅基態，有漲落、有虛粒子對，
Casimir 效應同 Lamb 位移就係真空結構嘅實驗證據。
專家睇世界嘅方式：先問有咩場、咩對稱，
粒子譜係由場嘅表示論讀出嚟嘅。

### 核心心智模型 2：對稱性經 Noether 定理產生守恆律
**Symmetries generate conservation laws via Noether's theorem.**

Noether 1918 定理：每一個連續對稱性對應一條守恆流
$\partial_\mu j^\mu=0$。時空平移俾能量-動量守恆，
旋轉俾角動量，整體相位 $U(1)$ 俾電荷守恆。
更進一步，局域規範對稱性（gauge symmetry）唔止俾守恆律，
仲決定相互作用嘅形式：要求 $U(1)$ 局域不變，
就必須引入光子場同協變導數，QED 嘅耦合形式被完全鎖定。
Lorentz 不變性加局域性，則推出自旋-統計連接。
對稱性唔係裝飾，係理論嘅建築藍圖。

### 核心心智模型 3：微擾論組織相互作用，費曼圖係簿記系統
**Perturbation theory organizes interactions; diagrams are bookkeeping.**

將哈密頓量拆 $H=H_0+H_{\mathrm{int}}$，
相互作用圖景下 S 矩陣係 Dyson 級數
$S=T\exp[-i\int d^4x\,\mathcal{H}_{\mathrm{int}}]$。
展開每一項用 Wick 1950 定理拆成傳播子嘅乘積，
每一種配對畫成一張費曼圖。
圖唔係粒子真實軌跡嘅照片，而係積分項嘅索引卡：
邊條線係邊個傳播子、邊個頂點俾邊個因子，
全部有規則可循。耦合細（QED $\alpha\approx1/137$）時
頭幾項就夠精確；耦合大（低能 QCD）時成套方法失效，
要改用格點（lattice）等非微擾工具。

### 核心心智模型 4：重整化係尺度依賴嘅物理，唔係遮醜布
**Renormalization is scale-dependent physics, not hiding infinities.**

圈圖積分喺高動量發散，表面睇係理論病咗。
Wilson 1974 嘅圖像：理論本身有適用尺度，
積分走高能自由度之後，低能有效理論嘅參數（質量、耦合）
隨尺度 $\mu$ 跑動，跑動由 beta 函數控制。
可觀測量唔依賴 $\mu$，呢個條件就係重整化群方程。
QED 耦合隨能量增大（屏蔽），QCD 耦合隨能量減小
（漸近自由，Gross 1973、Politzer 1973）——
同一個框架，兩個相反結論，都被實驗證實。

### 核心心智模型 5：路徑積分連接量子力學與量子場論
**Path integrals connect quantum mechanics to QFT.**

Feynman 1948 路徑積分：振幅係對所有場構型求和，
權重 $e^{iS[\phi]}$。編時乘積嘅真空期望值寫成

$$\langle0|T\phi(x)\phi(y)|0\rangle=\frac{\int\mathcal{D}\phi\,\phi(x)\phi(y)\,e^{iS[\phi]}}{\int\mathcal{D}\phi\,e^{iS[\phi]}}$$

規範理論入面路徑積分特別順手（規範固定、鬼場自然出現），
亦係通往弦論同量子引力形式討論嘅橋。
正則量子化令么正性（unitarity）明顯，
路徑積分令 Lorentz 不變性明顯——
兩種語言講同一套物理，揀邊種睇問題。

```mermaid
graph TD
    A[Quantum field theory 量子場論] --> B[Fields fundamental 場最基本]
    A --> C[Symmetry and Noether 對稱守恆]
    A --> D[Perturbation and diagrams 微擾費曼圖]
    A --> E[Renormalization 重整化]
    A --> F[Path integral 路徑積分]
    B --> G[Particles as excitations 粒子係激發]
    C --> H[Gauge interactions 規範相互作用]
    D --> I[Cross sections 散射截面]
    E --> J[Running couplings 跑動耦合]
    F --> K[Generating functional 生成泛函]
```

---

## 問題 2：3 個根本分歧
## Question 2: Three Fundamental Disagreements

### 根本分歧 1：正則量子化定路徑積分，邊個先係「真」嘅定義？
**Canonical versus path-integral quantization.**

| 面向 Aspect | 正則量子化 Canonical | 路徑積分 Path integral |
|---|---|---|
| 出發點 | 算符、對易關係 | 拉氏量、作用量 |
| Hilbert 空間 | 核心、顯式 | 湧現、隱式 |
| 規範理論 | 約束哈密頓量，繁瑣 | 規範固定優雅 |
| 么正性 | 明顯 | 需要小心驗證 |
| 代表教材 | Peskin 第 2 章 | Zinn-Justin、Weinberg |

- **正則派最強論點**：物理態、么正性、因果性全部喺
  Hilbert 空間入面睇得清清楚楚；測度 $\mathcal{D}\phi$
  喺數學上根本未定義好，路徑積分係形式操作。
- **路徑積分派最強論點**：Lorentz 不變性全程顯式，
  規範理論同非阿貝爾理論嘅證明（可重整化、BRST）幾乎都靠佢；
  格點 QFT 亦係路徑積分離散化，係唯一能算低能 QCD 嘅方法。
- **裁決**：實務上係分工唔係勝負——證明么正性用正則，
  算規範理論振幅用路徑積分推導嘅費曼規則。

### 根本分歧 2：Wilson 重整化定傳統重整化——截斷係物理定數學？
**Wilsonian versus conventional renormalization.**

| 面向 Aspect | Wilson 圖像 | 傳統圖像 |
|---|---|---|
| 哲學 | 有效場論，逐尺度積分 | 消去無窮大，留有限預言 |
| 參數 | 隨尺度跑動 | 喺重整化點固定 |
| 截斷 $\Lambda$ | 物理嘅（新物理門檻） | 數學調節子，最後攞走 |
| 代表人物 | Wilson 1974、Polchinski | Pauli、Dirac 早期態度 |

- **Wilson 派**：所有理論都係有效理論，標準模型都唔例外；
  不可重整化唔係死罪，只係話高維算符被 $\Lambda$ 壓抑，
  引力嘅有效場論就係咁用。
- **傳統派**：可重整化曾經成功篩選出標準模型；
  如果咩都得，預言力就會稀釋，
  「理論必須可重整化」係有歷史戰績嘅判據。
- **裁決**：現代共識偏向 Wilson，但傳統判據喺
  「基本理論」層面仍然指導模型建構，兩者係層次之爭。

### 根本分歧 3：公理化定構造性 QFT——嚴格性值幾多？
**Axiomatic versus constructive QFT.**

| 面向 Aspect | 公理化 Axiomatic | 構造性 Constructive |
|---|---|---|
| 出發點 | Wightman 1956 公理、Osterwalder-Schrader | 由簡單模型逐步構造 |
| 目標 | 嚴格證明普遍定理 | 顯式造出相互作用理論 |
| 成就 | PCT 定理、自旋-統計 | 低維模型、格點結果 |
| 狀態 | 數學物理 | 活躍研究，Yang-Mills 質量間隙未解 |

- **公理派**：PCT 同自旋-統計呢啲全稱定理，
  只有喺公理框架先證明得乾淨；冇嚴格基礎，
  微擾級數嘅漸近性質永遠講唔清。
- **實用派**：QED 預言電子 $g-2$ 到十位數字，
  唔等數學家批核先可以用；構造性進展慢，
  四維 Yang-Mills 存在性至今係千禧年難題。
- **裁決**：兩條路線回答唔同問題——
  「點解必然如此」同「數值係幾多」，唔好混為一談。

```mermaid
graph TD
    A[Disagreements 分歧] --> B[Canonical versus path integral]
    A --> C[Wilsonian versus conventional]
    A --> D[Axiomatic versus constructive]
    B --> E[Unitarity versus covariance]
    C --> F[Cutoff physical or regulator]
    D --> G[Rigor versus prediction]
```

---

## 問題 3：10 個深度理解問題
## Question 3: Ten Questions That Distinguish Deep Understanding

1. 由 Lorentz 不變作用量推導 Klein-Gordon 方程
   $(\Box+m^2)\phi=0$，講明每一項嘅量綱。
   **Derive the Klein-Gordon equation from the action.**
2. 點解色散關係必須係 $E^2=\mathbf{p}^2+m^2$？
   同 Poincaré 群 Casimir 有咩關係？
   **Why this dispersion relation? Connect to Casimirs.**
3. 自由場模式展開點解必然出現產生/湮滅算符同 Fock 空間？
   **Why do creation operators and Fock space appear?**
4. 微觀因果性點樣迫使整數自旋場對易、半整數自旋場反對易？
   **How does microcausality force spin-statistics?**
5. 傳播子點解定義為編時乘積真空期望值？$i\epsilon$ 處方邊度嚟？
   **Why is the propagator a time-ordered vev? Origin of i-epsilon?**
6. 由相互作用哈密頓量推導 Dyson 級數，編時算符 $T$ 做緊乜？
   **Derive the Dyson series; what does time-ordering do?**
7. Wick 定理點樣將編時乘積拆成正規序加收縮？收縮點解係傳播子？
   **How does Wick's theorem produce propagators?**
8. 費曼規則每個因子（傳播子、頂點、對稱因子）嘅來源係乜？
   **Where does each Feynman-rule factor come from?**
9. 計算 $e^+e^-\to\mu^+\mu^-$ 樹圖微分截面，解釋 $1+\cos^2\theta$。
   **Compute the cross section; explain the angular shape.**
10. QED 頂點 $-ie\gamma^\mu$ 點樣保證規範不變？
    Ward 恆等式 $q_\mu\mathcal{M}^\mu=0$ 證明啲乜？
    **How does the vertex respect gauge invariance?**

---

## Deep Dive 1：相對論性波方程——Klein-Gordon 與 Dirac
## Deep Dive 1: Relativistic Wave Equations

標量場作用量（Klein 1926、Gordon 1926 方程嘅拉氏量形式）：

$$S=\int d^4x\left[\frac12(\partial_\mu\phi)(\partial^\mu\phi)-\frac12m^2\phi^2\right]$$

變分 $\delta S/\delta\phi=0$ 俾出 Euler-Lagrange 方程：

$$(\Box+m^2)\phi(x)=0,\qquad \Box\equiv\partial_\mu\partial^\mu=\partial_t^2-\nabla^2$$

平面波解 $\phi\propto e^{-ip\cdot x}$ 代入得 $p^2=m^2$，
即 $E^2=\mathbf{p}^2+m^2$。單粒子詮釋嘅困難：
守恆流 $j^\mu=i(\phi^*\partial^\mu\phi-\phi\partial^\mu\phi^*)$
嘅時間分量可以為負，唔可以當概率密度——
但當電荷密度就完全合理。呢個「困難」其實係線索：
方程描述嘅係帶電荷嘅場，唔係單粒子波函數。

Dirac 1928 要求一階方程 $(i\gamma^\mu\partial_\mu-m)\psi=0$，
$\{\gamma^\mu,\gamma^\nu\}=2g^{\mu\nu}$，
平方之後每個分量都滿足 Klein-Gordon 方程。
解嘅結構：

$$\psi(x)=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2E_p}}\sum_s\left[b_s(\mathbf{p})u^s(p)e^{-ip\cdot x}+d_s^\dagger(\mathbf{p})v^s(p)e^{ip\cdot x}\right]$$

$u^s$ 係粒子旋量、$v^s$ 係反粒子旋量，
負能解被重新詮釋為反粒子產生算符——
Dirac 嘅「負能海」圖像現代版就係呢個展開式。

| 方程 Equation | 自旋 Spin | 場 Field | 備註 Note |
|---|---|---|---|
| Klein-Gordon | 0 | 標量 scalar | Higgs、π 介子近似 |
| Dirac | 1/2 | 旋量 spinor | 電子、夸克 |
| Proca | 1 | 有質量矢量 | $m\to0$ 極限係 Maxwell |
| Rarita-Schwinger | 3/2 | 旋量-矢量 | 超引力 gravitino |

分類背後係 Lorentz 群表示論：場嘅自旋由
$(A,B)$ 表示決定，相互作用形式受表示乘積規則約束。
呢個就係「對稱決定動力學」喺自由場層面嘅體現。

```mermaid
graph TD
    A[Relativistic equations 相對論方程] --> B[Klein-Gordon spin 0]
    A --> C[Dirac spin one half]
    A --> D[Proca spin 1]
    B --> E[Scalar field 標量場]
    C --> F[Antiparticles 反粒子]
    D --> G[Maxwell limit Maxwell極限]
    F --> H[Positron discovery 正電子]
```

---

## Deep Dive 2：正則量子化與傳播子
## Deep Dive 2: Canonical Quantization and the Propagator

將經典場提升為算符，模式展開：

$$\hat{\phi}(x)=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2E_p}}\left(\hat{a}_{\mathbf{p}}e^{-ip\cdot x}+\hat{a}_{\mathbf{p}}^\dagger e^{ip\cdot x}\right)$$

等時對易關係 $[\phi(t,\mathbf{x}),\pi(t,\mathbf{y})]=i\delta^{(3)}(\mathbf{x}-\mathbf{y})$
等價於產生/湮滅算符代數：

$$[\hat{a}_{\mathbf{p}},\hat{a}_{\mathbf{q}}^\dagger]=(2\pi)^3\delta^{(3)}(\mathbf{p}-\mathbf{q})$$

真空 $|0\rangle$ 由 $\hat{a}_{\mathbf{p}}|0\rangle=0$ 定義，
$\hat{a}_{\mathbf{p}}^\dagger|0\rangle$ 係單粒子態，
重複作用生成 Fock 空間——任意粒子數態嘅直和。
哈密頓量正規序之後 $H=\int\frac{d^3p}{(2\pi)^3}E_p\,\hat{a}_{\mathbf{p}}^\dagger\hat{a}_{\mathbf{p}}$，
能量係各模式量子數乘 $E_p$ 之和，圖像同諧振子完全平行：
場就係無窮多個諧振子嘅集合。

Feynman 傳播子定義為編時乘積真空期望值：

$$D_F(x-y)=\langle0|T\phi(x)\phi(y)|0\rangle=\int\frac{d^4p}{(2\pi)^4}\frac{i}{p^2-m^2+i\epsilon}e^{-ip\cdot(x-y)}$$

$i\epsilon$ 處方將極點推離實軸：正能極點向下、負能極點向上，
保證正能態向前傳播、負能（反粒子）態向後傳播，
呢個正係 Feynman 1949 嘅邊界條件選擇。
傳播子同時係 Klein-Gordon 算符嘅格林函數，
$(\Box+m^2)D_F(x)=-i\delta^{(4)}(x)$（符號隨約定）。

微觀因果性（microcausality）：
類空分離（spacelike）時 $[\phi(x),\phi(y)]=0$，
量度唔可以超光速互相影響。
Dirac 場要用反對易關係
$\{\psi(t,\mathbf{x}),\psi^\dagger(t,\mathbf{y})\}=\delta^{(3)}(\mathbf{x}-\mathbf{y})$
先至同時滿足因果性同能量下有界——
Pauli 1940 自旋-統計定理嘅核心就喺呢度。

```mermaid
graph TD
    A[Classical field 經典場] --> B[Promote to operator 提升算符]
    B --> C[Mode expansion 模式展開]
    C --> D[Creation operators 產生算符]
    D --> E[Fock space Fock空間]
    C --> F[Propagator 傳播子]
    F --> G[i epsilon prescription]
    B --> H[Microcausality 微觀因果性]
    H --> I[Spin-statistics 自旋統計]
```

---

## Deep Dive 3：費曼圖與微擾論
## Deep Dive 3: Feynman Diagrams and Perturbation Theory

相互作用圖景下 S 矩陣嘅 Dyson 級數：

$$S=T\exp\left[-i\int d^4x\,\mathcal{H}_{\mathrm{int}}(x)\right]=\sum_{n=0}^{\infty}\frac{(-i)^n}{n!}\int d^4x_1\cdots d^4x_n\,T\{\mathcal{H}_{\mathrm{int}}(x_1)\cdots\mathcal{H}_{\mathrm{int}}(x_n)\}$$

Wick 1950 定理：編時乘積等於正規序乘積加所有可能收縮，
收縮 $\contraction{}{\phi}{(x)}{\phi}\phi(x)\phi(y)$ 就係傳播子 $D_F(x-y)$。
真空期望值只剩完全收縮項，於是每一項都變成
傳播子乘積嘅積分——費曼圖就係呢啲項嘅圖像索引。

$\phi^4$ 理論 $\mathcal{L}_{\mathrm{int}}=-\frac{\lambda}{4!}\phi^4$ 嘅規則：
內線俾 $i/(p^2-m^2+i\epsilon)$、頂點俾 $-i\lambda$、
每個圈動量積分 $\int d^4p/(2\pi)^4$、
除以對稱因子 $S$、外線截肢（amputation）後
用 LSZ 公式連到 S 矩陣元。
樹圖 $2\to2$ 散射振幅 $\mathcal{M}=-\lambda$（約定符號隨定義），
質心系微分截面（無質量極限示意）：

$$\frac{d\sigma}{d\Omega}=\frac{|\mathcal{M}|^2}{64\pi^2 s}=\frac{\lambda^2}{64\pi^2 s}$$

其中 $s=(p_1+p_2)^2$ 係 Mandelstam 變量。
要記住：截面正比耦合平方、反比能量平方，
係量綱分析已經預言到嘅標度，費曼圖負責俾出係數同角度依賴。
圈圖（loop）帶來發散同跑動耦合，係 Deep Dive 5 嘅主題。

```mermaid
graph TD
    A[Interaction picture 相互作用圖景] --> B[Dyson series Dyson級數]
    B --> C[Wick theorem Wick定理]
    C --> D[Contractions 收縮]
    D --> E[Propagators 傳播子]
    E --> F[Feynman diagrams 費曼圖]
    F --> G[Tree level 樹圖]
    F --> H[Loops 圈圖]
    G --> I[Cross section 截面]
    H --> J[Divergences 發散]
```

---

## Deep Dive 4：量子電動力學 QED 入門
## Deep Dive 4: Introduction to QED

QED 拉氏量：

$$\mathcal{L}=\bar{\psi}(i\gamma^\mu D_\mu-m)\psi-\frac14F_{\mu\nu}F^{\mu\nu},\qquad D_\mu=\partial_\mu+ieA_\mu$$

協變導數 $D_\mu$ 嘅出現唔係選擇，係局域 $U(1)$ 規範不變性嘅要求；
展開就得到相互作用 $\mathcal{L}_{\mathrm{int}}=-e\bar{\psi}\gamma^\mu\psi A_\mu$，
頂點因子 $-ie\gamma^\mu$。光子質量項 $\frac12m^2A_\mu A^\mu$
破壞規範不變性，所以光子必須無質量——
對稱性直接預言粒子性質嘅最佳例子。

QED 費曼規則要點：費米子傳播子
$i(\slashed{p}+m)/(p^2-m^2+i\epsilon)$；
光子傳播子（Feynman 規範）$-ig_{\mu\nu}/(q^2+i\epsilon)$；
外線費米子俾 $u(p)$、$\bar{v}(p)$ 等旋量；
外線光子俾極化矢量 $\epsilon_\mu(k)$。
Ward 1950 恆等式 $q_\mu\mathcal{M}^\mu=0$ 保證
將極化矢量換成動量時振幅為零，
即非物理極化唔貢獻，電荷守恆喺量子層面成立。

經典計算 $e^+e^-\to\mu^+\mu^-$（樹圖，單光子交換，
忽略電子同 μ 子質量）：

$$\mathcal{M}=\frac{e^2}{s}\left[\bar{v}(p_2)\gamma^\mu u(p_1)\right]\left[\bar{u}(p_3)\gamma_\mu v(p_4)\right]$$

自旋平均平方 $|\mathcal{M}|^2$ 正比 $t^2+u^2$，
微分截面同總截面：

$$\frac{d\sigma}{d\Omega}=\frac{\alpha^2}{4s}\left(1+\cos^2\theta\right),\qquad \sigma=\frac{4\pi\alpha^2}{3s}$$

$1+\cos^2\theta$ 嘅形狀嚟自自旋 1 光子嘅角動量結構，
係 LEP 等對撞機嘅標準校準過程。
QED 嘅精度標誌係電子反常磁矩 $g-2$：
Schwinger 1948 一圈結果 $\alpha/2\pi$，
現代計算同實驗吻合到十位數字量級，
係成個物理學最精確嘅理論-實驗對照。

```mermaid
graph TD
    A[Local U1 symmetry 局域U1對稱] --> B[Covariant derivative 協變導數]
    B --> C[Photon field 光子場]
    B --> D[Vertex minus ie gamma]
    D --> E[Ward identity Ward恆等式]
    E --> F[Charge conservation 電荷守恆]
    C --> G[Massless photon 光子無質量]
    D --> H[Scattering amplitudes 散射振幅]
    H --> I[g minus 2 precision 精密驗證]
```

---

## Deep Dive 5：重整化基礎——冪次計數與跑動耦合
## Deep Dive 5: Renormalization Basics

圈圖積分 $\int d^4p$ 喺大動量可能發散。
表觀發散度（superficial degree of divergence）$D$
由量綱分析估計：QED 入面
$D=4-\frac32E_f-E_\gamma$（$E_f$ 外費米子線數、
$E_\gamma$ 外光子線數），只有少數圖 $D\geq0$，
所以 QED 可重整化——無窮多張圖嘅發散
只需要有限個反項（counterterm）吸收。
$\phi^4$ 理論同理：$D=4-E$，只有二點同四點函數發散。
（原文冪次計數公式寫法含混，呢度用標準 QED 形式；
判據精神相同：數外線定發散。）

重整化程序：將拉氏量參數拆成重整化值加反項，
例如 $\phi$ 場強、質量、耦合各有 $Z$ 因子；
用重整化條件（例如喺 $\mu$ 尺度定義耦合）固定反項嘅有限部分，
唔同方案（最小減除 MS、$\overline{\mathrm{MS}}$、在殼方案）
俾出唔同中間定義，但物理可觀測量一致。

跑動耦合由 beta 函數控制：

$$\mu\frac{d\lambda}{d\mu}=\beta(\lambda),\qquad \beta(\lambda)=\frac{3\lambda^2}{16\pi^2}+O(\lambda^3)\quad(\phi^4\ \text{理論})$$

$\beta>0$ 表示耦合隨能量增大，$\phi^4$ 同 QED 都係咁；
QCD 嘅 $\beta(\alpha_s)<0$（Gross 1973、Wilczek 1973、Politzer 1973），
耦合喺高能變弱——漸近自由，夸克喺短距離近乎自由，
深非彈性散射實驗證實。Wilson 1974 嘅重整化群
將呢啲計算組織成「尺度變換下理論點流動」嘅完整圖像：
固定點、相關/無關算符、普適類，
同凝聚態臨界現象用同一套數學。

```mermaid
graph TD
    A[Loop integrals 圈圖積分] --> B{Divergent 發散?}
    B -->|Yes 是| C[Counterterms 反項]
    C --> D[Renormalized parameters 重整化參數]
    D --> E[Running coupling 跑動耦合]
    E --> F[Beta function beta函數]
    F --> G[QED grows QED增大]
    F --> H[QCD asymptotic freedom 漸近自由]
    D --> I[Physical observables 可觀測量]
```

---

## 詳解 1：Klein-Gordon 方程推導
## Solution 1: Deriving Klein-Gordon

對作用量變分，邊界項丟棄（場喺無窮遠消失）：
$\delta S=\int d^4x\,[-\Box\phi-m^2\phi]\delta\phi$，
任意 $\delta\phi$ 下 $\delta S=0$ 要求
$(\Box+m^2)\phi=0$。
量綱檢查（自然單位）：$[\phi]=1$（能量量綱），
$[\partial_\mu]=1$，兩項同為量綱 4，拉氏密度量綱正確。
呢個變分套路係全課基本功：任何新理論先寫作用量，
方程、守恆流、費曼規則全部由佢出。

## 詳解 2：色散關係與 Casimir
## Solution 2: Dispersion and Casimirs

Lorentz 變換保持 $p^\mu p_\mu$ 不變，
單粒子態由 Poincaré 群不可約表示分類，
兩個 Casimir 係 $P^2=m^2$ 同 $W^2=-m^2s(s+1)$
（$W$ 係 Pauli-Lubanski 矢量）。
所以質量同自旋係粒子嘅「身份證」，
色散 $E=\sqrt{\mathbf{p}^2+m^2}$ 唔係假設而係表示論結論。
正能要求嚟自穩定性：能譜下有界，真空先至穩定。
Wightman 1956 公理將呢啲要求寫成嚴格框架。

## 詳解 3：產生算符與 Fock 空間
## Solution 3: Creation Operators and Fock Space

自由場方程線性，通解係平面波疊加；
量子化將疊加係數提升為算符，
正頻部分配湮滅算符、負頻部分配產生算符，
先至保證哈密頓量正定同對易關係成立。
Fock 空間係 $0,1,2,\dots$ 粒子扇區嘅直和，
相互作用可以喺扇區之間跳躍——
粒子產生/湮滅由「不可能」變成「矩陣元非零」。
Dirac 場同理，只係換成反對易關係，
Pauli 不相容原理自動成立：$(b^\dagger)^2=0$。

## 詳解 4：微觀因果性與自旋-統計
## Solution 4: Microcausality and Spin-Statistics

類空分離兩點，唔同 Lorentz 系入面時間次序可以顛倒；
量度互不影響要求場算符（反）對易為零。
整數自旋場用對易、半整數用反對易，
先至同時滿足因果性、能量下有界、概率正定；
掉轉嚟用就會出負範數態或者無下界能量。
Pauli 1940 嘅證明係 QFT 最深刻嘅定理之一：
自旋同統計呢兩個睇落無關嘅性質，
被相對論加因果性綁死。

## 詳解 5：傳播子與 $i\epsilon$
## Solution 5: Propagator and i-Epsilon

編時乘積真空期望值量度「喺 $y$ 激發場、喺 $x$ 探測到」
嘅振幅，係散射計算嘅基本磚。
動量空間 $i/(p^2-m^2+i\epsilon)$ 嘅極點位置
決定傳播邊界條件：Feynman 處方令正能向前、負能向後，
等價於反粒子向前傳播。
冇 $i\epsilon$，積分路徑唔定義，振幅冇意義；
呢個細節係因果性喺動量空間嘅化身，考試必問。

## 詳解 6：Dyson 級數
## Solution 6: Dyson Series

相互作用圖景：態以 $H_{\mathrm{int}}$ 演化，
算符以 $H_0$ 演化。演化算符滿足積分方程，
迭代解俾出級數，編時算符 $T$ 將較晚嘅算符排左邊，
保證每一項符合時間次序。
$S$ 矩陣係 $t\to+\infty$ 嘅演化算符，
連接入態同出態。級數係微擾展開：
第 $n$ 項正比耦合 $n$ 次方，
耦合細先至收斂得快——QED 得，低能 QCD 唔得。

## 詳解 7：Wick 定理
## Solution 7: Wick's Theorem

編時乘積同正規序乘積嘅差，嚟自產生/湮滅算符對易時
產生嘅 c 數項。Wick 1950 定理系統化呢件事：
$T\{\phi_1\cdots\phi_n\}$ 等於正規序項
加所有成對收縮嘅正規序項之和。
真空期望值入面正規序項全部為零，
只剩完全收縮，即傳播子乘積。
費曼圖嘅每條內線，就係一次收縮嘅圖像。

## 詳解 8：費曼規則來源
## Solution 8: Origin of Feynman Rules

傳播子嚟自收縮；頂點因子嚟自
$\mathcal{L}_{\mathrm{int}}$ 嘅係數乘 $-i$ 同組合因子
（例如 $\phi^4/4!$ 嘅 $4!$ 同展開嘅收縮數相消，
剩 $-i\lambda$）；圈積分嚟自未被外動量固定嘅內動量；
對稱因子嚟自等價收縮嘅重複計數；
每個頂點動量守恆嚟自時空平移不變性嘅傅里葉變換。
規則唔係要背嘅口訣，每一條都可以追溯到 Dyson 級數一步。

## 詳解 9：$e^+e^-\to\mu^+\mu^-$ 截面
## Solution 9: Electron-Positron Annihilation

樹圖單光子交換，振幅如 Deep Dive 4。
跡技術（trace technology）計自旋平均：
$\overline{|\mathcal{M}|^2}=\frac{2e^4}{s^2}(t^2+u^2)$
（無質量極限），用 $t,u$ 同散射角關係
$t=-\frac{s}{2}(1-\cos\theta)$ 等，
得到 $d\sigma/d\Omega=\frac{\alpha^2}{4s}(1+\cos^2\theta)$。
積分得 $\sigma=4\pi\alpha^2/3s$，隨能量平方反比下降。
$1+\cos^2\theta$ 反映自旋 1 中間態；
如果中間態係標量，角度分佈會係 $\sin^2\theta$，
所以角度形狀係自旋嘅指紋。

## 詳解 10：規範不變與 Ward 恆等式
## Solution 10: Gauge Invariance and Ward Identity

協變導數保證拉氏量喺
$\psi\to e^{-ie\alpha(x)}\psi$、
$A_\mu\to A_\mu+\partial_\mu\alpha$ 下不變，
頂點形式被鎖定為 $-ie\gamma^\mu$，
唔可以任意改。Ward 1950 恆等式
$q_\mu\mathcal{M}^\mu=0$ 係規範不變性喺振幅層面嘅表現：
將光子極化換成佢嘅動量（純規範模式）振幅消失，
保證非物理極化唔入可觀測量、電荷守恆、
同埋光子質量唔會被輻射修正生成。
QCD 嘅推廣係 Slavnov-Taylor 恆等式，
係證明非阿貝爾理論可重整化嘅關鍵。

---

## 深度總結 Deep Insights Summary

1. **場係主角，粒子係激發** — 創造湮滅唔再係危機，
   真空有結構，Fock 空間裝得落任意粒子數。
2. **對稱決定動力學** — Noether 1918 俾守恆律，
   局域規範對稱俾相互作用形式同無質量光子。
3. **圖係簿記，唔係照片** — 費曼圖索引 Dyson 級數嘅項，
   每個因子可追溯，耦合大小決定方法邊界。
4. **重整化係尺度物理** — Wilson 1974 圖像下
   跑動耦合係預言，漸近自由同 QED 屏蔽係同一框架兩面。
5. **QED 係模板** — $U(1)$ 換成 $SU(3)$、$SU(2)\times U(1)$
   就係 QCD 同電弱理論，學好 QED 等於學好標準模型文法。

**自學建議 Study plan**
- 必讀：Peskin 1995《An Introduction to Quantum Field Theory》第 1–7 章；
  Srednicki《Quantum Field Theory》作現代對照；
  Weinberg 1995 第一卷作深度參照。
- 配對：Tong 嘅劍橋 QFT 講義；Schwartz《Quantum Field Theory and the Standard Model》。
- 工具：FeynCalc（Mathematica 跡計算）、FORM（代數化簡）。
- 產出：親手計三個 QED 樹圖過程、推導 Ward 恆等式、
  計一圈傳播子修正並指出發散結構。

**權威教材章節對照 Textbook map**

| 主題 Topic | Peskin | Weinberg | Tong |
|---|---|---|---|
| Klein-Gordon 量子化 | Ch. 2 | Vol.1 Ch.5 | Ch. 2 |
| Dirac 量子化 | Ch. 3 | Vol.1 Ch.5 | Ch. 3 |
| 路徑積分 | Ch. 9 | Vol.1 Ch.9 | Ch. 4 |
| QED | Ch. 4–5 | Vol.1 Ch.6 | Ch. 5 |
| 重整化 | Ch. 10–12 | Vol.1 Ch.12 | Ch. 7 |

**Key references 關鍵文獻**
- Noether 1918, *Nachr. Ges. Wiss. Göttingen* — 對稱與守恆律。
- Dirac 1928, *Proc. Roy. Soc. A* 117, 610 — 電子相對論方程。
- Pauli 1940, *Phys. Rev.* 58, 716 — 自旋-統計定理。
- Feynman 1949, *Phys. Rev.* 76, 769 — 傳播子與圖方法。
- Dyson 1949, *Phys. Rev.* 75, 486 — 三種 QED 表述等價。
- Wick 1950, *Phys. Rev.* 80, 268 — 編時乘積定理。
- Ward 1950, *Phys. Rev.* 78, 182 — 規範恆等式。
- Gross 1973, *Phys. Rev. Lett.* 30, 1343 — 漸近自由。
- Wilson 1974, *Rev. Mod. Phys.* 47, 773 — 重整化群。
- Peskin 1995, *An Introduction to Quantum Field Theory* — 標準教材。

## 補充：做 QFT 計算嘅工作紀律
## Supplement: Working Discipline for QFT Calculations

每一條計算開始之前，先寫低約定：度規符號、自然單位、
傳播子同頂點嘅符號定義，因為文獻之間嘅正負號差異
係初學者最常見嘅錯誤來源，唔係物理理解不足。
計完振幅之後做三重檢查：量綱啱唔啱、極限行為合唔合理
（例如質量趨零、能量趨高時標度點變）、
同已知結果或者對稱性要求（Ward 恆等式、么正性）有冇衝突。
三重檢查過關，先至好相信個係數。
呢個習慣睇落慢，實際上係所有熟練計算者嘅共同紀律，
亦係考試入面攞分同失分嘅分界線。
