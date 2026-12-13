# PHYS 4051 — Quantum Mechanics II 量子力學（二）

> **Phase 1 BSc Core｜HKUST PHYS 4051｜Advanced QM: time-dependent perturbation, angular-momentum coupling, identical particles, scattering, many-body methods**
> **進階量子力學：含時微擾、角動量耦合、全同粒子、散射與多體方法。Bilingual 深度自學檔案 · 中英對照。**

量子力學（一）主要回答「定態是甚麼」：給定哈密頓量 $\hat H$，求本徵值與本徵態。
Quantum Mechanics I mainly asks for stationary states. QM II asks harder operational questions:
系統受外場驅動時如何躍遷？兩個角動量如何合成？多個全同粒子為何不能隨意佔據狀態？
粒子撞擊勢場後往哪裏散射？大量粒子互相作用時，平均場何時足夠、何時失效？
本課的五條主線，正是回答這五類問題的工具箱。

先修假設 Prerequisites：線性代數（本徵值、么正變換、張量積）、QM I 的薛丁格方程、
諧振子、氫原子、角動量代數與自旋、定態微擾論。若 Clebsch–Gordan 係數或升降算符仍不熟，
應先補回，否則耦合與 Wigner–Eckart 定理只會變成查表練習。

| 主線 Theme | 核心問題 Core question | 代表工具 Representative tool |
|---|---|---|
| 含時演化 | 外場如何引起躍遷？ | 相互作用繪景、Fermi 黃金定則 |
| 角動量耦合 | 複合系統的總角動量是甚麼？ | Clebsch–Gordan 係數 |
| 全同粒子 | 對稱性如何限制佔據？ | 對稱化、Slater 行列式 |
| 散射 | 由入射波預測出射角分布？ | Born 近似、分波法、S 矩陣 |
| 多體 | 相互作用系統如何近似求解？ | Hartree–Fock、二次量子化、BCS |

## 核心心智模型

### 核心心智模型 1：時間演化是么正變換 Time evolution is unitary

封閉系統的狀態由么正算符 $\hat U(t)$ 演化，總概率守恆；這是所有繪景共同的不變量。

$$i\hbar\frac{\partial}{\partial t}|\psi(t)\rangle=\hat H|\psi(t)\rangle,\qquad |\psi(t)\rangle=\hat U(t,t_0)|\psi(t_0)\rangle$$

若 $\hat H$ 不含時，$\hat U=e^{-i\hat Ht/\hbar}$；若 $\hat H(t)$ 含時但不同時刻的哈密頓量不對易，
必須用時間排序算符 $\mathcal T$，不能把指數簡單拆開。
Schrödinger 1926 建立波動力學；Dirac 1930 的《量子力學原理》把態矢量與算符語言系統化。
直覺上，么正性等於「概率不漏失」：任何近似若令 $\sum_n|c_n(t)|^2$ 明顯偏離 1，
先檢查近似階數或數值步長，而不是急於給物理解釋。

### 核心心智模型 2：角動量耦合是基底變換 Coupling is a change of basis

兩個子系統的態空間是張量積 $\mathcal H_1\otimes\mathcal H_2$。未耦合基 $|j_1m_1\rangle|j_2m_2\rangle$
方便描述各自投影；耦合基 $|JM\rangle$ 方便描述守恆的總角動量。兩者由 Clebsch–Gordan 係數連接：

$$|JM\rangle=\sum_{m_1+m_2=M}\langle j_1j_2m_1m_2|JM\rangle\,|j_1m_1\rangle|j_2m_2\rangle$$

允許的 $J$ 滿足三角條件 $|j_1-j_2|\le J\le j_1+j_2$，且 $M=m_1+m_2$。
Clebsch 1870 與 Gordan 1875 的工作源於不變量理論，後來成為原子光譜與粒子物理的共同語言。
重點不是背表，而是知道「哪一組量子數在所選哈密頓量下近似守恆」，再選基底令矩陣近對角。

### 核心心智模型 3：全同粒子的對稱性先於動力學 Symmetry precedes dynamics

交換兩個全同粒子不應產生可觀測的新物理。玻色子總波函數對交換對稱，費米子反對稱；
這不是由勢能推出的結果，而是量子統計的公設，並與自旋—統計定理相連（Pauli 1940）。
因此佔據數先受限制：玻色子單粒子態可容納 $n_i=0,1,2,\dots$，費米子只容許 $n_i=0,1$。
化學的週期表、金屬的費米面、激光與玻色—愛因斯坦凝聚，差別首先來自這一條對稱性規則，
其次才是粒子間相互作用的細節。

### 核心心智模型 4：微擾把躍遷看成共振累積 Perturbation is resonant accumulation

弱外場 $H'(t)$ 不會瞬間「跳」到新態；它在每個時刻注入一點振幅，
只有當驅動相位與能級差相位長期同相時，振幅才相干累積成可觀躍遷概率。
這解釋了 Rabi 振盪、吸收線寬與 Fermi 黃金定則中的能量守恆 $\delta$ 函數：
長時間極限下，非共振項互相抵消，共振項線性累積。Fermi 1932 討論 $\beta$ 衰變時
系統使用這類躍遷率公式，「黃金定則」之名後來流行。工程上，激光、磁共振與量子位元控制
都是在管理這種相位累積：頻率對準、脈衝面積 $\int\Omega_R(t)\,dt$ 決定翻轉角。

### 核心心智模型 5：散射是邊界條件加逆問題 Scattering is boundary conditions plus inversion

散射實驗給入射平面波，量度遠處出射球面波的角分布 $d\sigma/d\Omega=|f(\theta,\phi)|^2$。
理論任務有兩方向：正問題是由勢 $V(\mathbf r)$ 算散射振幅 $f$；逆問題是由量得的截面反推勢或結構。
Born 1926 提出弱勢近似；Heisenberg 1943 發展 S 矩陣觀點，把漸近入、出態的么正映射放在中心。
材料表徵、中子與 X 射線衍射、粒子探測器設計，本質上都在解不同精度的散射逆問題。

## 根本分歧

### 根本分歧 1：Schrödinger、Heisenberg 與相互作用繪景

三種繪景不是三套物理，而是把時間依賴放在不同對象上的記帳方式，量測概率完全相同。

| 繪景 Picture | 隨時間變 What evolves | 適用場景 Best for |
|---|---|---|
| Schrödinger | 態 $|\psi(t)\rangle$ | 定態、波包、初學計算 |
| Heisenberg | 算符 $\hat A_H(t)=\hat U^\dagger\hat A\hat U$ | 守恆量、場論、對應原理 |
| Interaction | 態與算符各分擔一部分 | 含時微擾、Fermi 黃金定則 |

分歧的實質是計算策略：已知 $H_0$ 的精確解、只對 $H'$ 做近似時，相互作用繪景最省力；
討論算符代數與守恆律時 Heisenberg 繪景最透明。考試常見錯誤是混用繪景：
在相互作用繪景用了 $H'$ 的 Schrödinger 形式，卻忘了它應變換為 $H'_I(t)=e^{iH_0t/\hbar}H'e^{-iH_0t/\hbar}$。

### 根本分歧 2：含時散射圖像 vs 定態 S 矩陣圖像

含時圖像想像波包入射、與靶作用、再分離，物理直觀強，適合脈衝與有限時間過程；
定態圖像假設單色入射波永續存在，以相移 $\delta_\ell$ 與 S 矩陣元 $S_\ell=e^{2i\delta_\ell}$ 描述。
兩者在漸近極限等價，但近似的失效方式不同：Born 近似失效於強勢與多次散射，
分波法在高能需要很多 $\ell$ 而變得笨重。選擇方法前先估計無量綱參數：
勢強 $|V|a/(\hbar v)$ 與 $ka$（$a$ 為勢程、$k$ 為波數），再決定工具。

### 根本分歧 3：波函數多體方法 vs 二次量子化

第一量子化把 $N$ 個粒子的波函數寫在 $3N$ 維構型空間，Slater 行列式、變分法屬此類，
圖像具體但粒子數固定、對稱化繁瑣。二次量子化改以佔據數與產生／湮滅算符描述，
粒子數可變，天然適合場、激發與凝聚態準粒子。兩者不是對錯之爭：
氦原子變分計算用波函數最直接；超導 BCS 理論與量子場論則必須用二次量子化才簡潔。
判斷標準是「粒子數是否守恆、激發是否集體、對稱化是否成為主要成本」。

## 深度理解：10 問

1. 為甚麼兩能級週期驅動下 $|c_n(t)|^2$ 呈 Rabi 振盪，而失諧 $\Delta$ 增大時振幅下降、頻率上升？
2. 如何由一階含時微擾振幅，在長時間與連續末態極限導出 Fermi 黃金定則？
3. 自旋 $1/2\otimes1/2$ 如何分解為三重態與單重態？兩者的交換對稱性有何不同？
4. 為甚麼兩個全同費米子的相對運動不能同時取自旋三重態與軌道 $l=0$？
5. Born 近似的定量有效條件是甚麼？它在低能與高能分別如何失效？
6. 給定球方勢阱，$\ell=1$ 分波的相移如何由邊界匹配求得？
7. Hartree–Fock 為何比 Hartree 多出交換項？交換項的符號與物理來源是甚麼？
8. 如何用變分法估計氦原子基態能量，並理解有效核電荷 $Z_{\rm eff}<2$？
9. Wigner–Eckart 定理如何把矩陣元的幾何部分與動力學部分分離？
10. 為甚麼 BCS Cooper 對波函數在空間上延展至相干長度 $\xi$，而不是局域成一點？

## Deep Dive 1：含時量子力學與躍遷 Time-Dependent QM

把哈密頓量拆為可解部分與微擾：$\hat H=\hat H_0+\hat H'(t)$。相互作用繪景的態
$|\psi_I(t)\rangle=e^{iH_0t/\hbar}|\psi_S(t)\rangle$ 滿足
$i\hbar\,d|\psi_I\rangle/dt=\hat H'_I(t)|\psi_I\rangle$，形式解為時間排序指數：

$$\hat U_I(t,t_0)=\mathcal T\exp\left[-\frac{i}{\hbar}\int_{t_0}^{t}\hat H'_I(t')\,dt'\right]$$

展開到一階，初態 $|i\rangle$ 到末態 $|f\rangle$ 的振幅為
$c_f^{(1)}(t)=-(i/\hbar)\int_0^t H'_{fi}(t')e^{i\omega_{fi}t'}dt'$，其中 $\hbar\omega_{fi}=E_f-E_i$。
若驅動為近共振正弦場，旋波近似（rotating-wave approximation）捨去快振盪的反旋項，
兩能級系統化為有效哈密頓量，得到 Rabi 公式；若末態是連續譜，則得到黃金定則的躍遷率。
絕熱定理是另一極限：哈密頓量變化遠慢於能隙對應頻率時，系統留在瞬時本徵態，只累積動力學與 Berry 相位；
Berry 1984 指出幾何相位可觀測，影響分子、凝聚態與量子計算的相位門設計。

```mermaid
graph TD
    A[Total H = H0 + H prime t] --> B[Interaction picture]
    B --> C[Time-ordered exponential U_I]
    C --> D{Final states}
    D -->|Discrete, near resonance| E[Rabi oscillation]
    D -->|Continuum| F[Fermi golden rule rate]
    D -->|Very slow change| G[Adiabatic following + Berry phase]
    E --> H[Qubit gates, NMR, laser control]
    F --> I[Decay widths, absorption lines]
```

工程對應 Engineering：激光—原子相互作用、磁共振成像的射頻脈衝、超導量子位元的微波控制，
都以 Rabi 頻率 $\Omega_R$ 與失諧 $\Delta$ 參數化；脈衝整形的目的，是在速度與泄漏到第三能級之間取捨。

## Deep Dive 2：角動量加法與 Wigner–Eckart 定理 Addition of Angular Momenta

耦合基的構造可由最高權態出發，用總降算符 $\hat J_-=\hat J_{1-}+\hat J_{2-}$ 逐級生成，
再以正交性定出其餘組合。以 $1/2\otimes1/2=1\oplus0$ 為例：
$|1,1\rangle=|\uparrow\uparrow\rangle$，降一次得 $|1,0\rangle=(|\uparrow\downarrow\rangle+|\downarrow\uparrow\rangle)/\sqrt2$，
與之正交的反對稱組合即單重態 $|0,0\rangle=(|\uparrow\downarrow\rangle-|\downarrow\uparrow\rangle)/\sqrt2$。
三重態對交換對稱、單重態反對稱，這一點直接連到全同粒子一節。

Wigner 1931 與 Eckart 1930 的定理指出，球張量算符 $\hat T^k_q$ 的矩陣元可分解為
Clebsch–Gordan 幾何因子乘上與投影無關的約化矩陣元：

$$\langle j'm'|\hat T^k_q|jm\rangle=\langle jm\,kq|j'm'\rangle\,\langle j'\|\hat T^k\|j\rangle$$

（不同教材的約化矩陣元定義差一個 $\sqrt{2j'+1}$ 等因子，查表前必須核對約定。）
實用價值在選擇定則：$m'=m+q$、$|j-k|\le j'\le j+k$，且同一約化矩陣元支配整組投影分量，
所以量一條譜線強度可預測同多重態其他分量的相對強度。原子光譜、核磁共振與粒子衰變角分布都靠這一點。

```mermaid
graph TD
    A[Uncoupled basis j1 m1, j2 m2] --> B[Clebsch-Gordan transform]
    B --> C[Coupled basis J M]
    C --> D[J from |j1-j2| to j1+j2]
    C --> E[M = m1 + m2 conserved]
    D --> F[Example: 1/2 + 1/2 = triplet 1 + singlet 0]
    E --> G[Selection rules via Wigner-Eckart]
    F --> H[Bell states, spectroscopy]
```

## Deep Dive 3：全同粒子與 Slater 行列式 Identical Particles

$N$ 個費米子的反對稱波函數可寫成 Slater 行列式（Slater 1929）：
行列式的行是粒子、列是單粒子軌道，交換兩粒子即交換兩行，符號自動反轉；
兩粒子佔同一軌道即兩列相同，行列式為零——Pauli 不相容原理（Pauli 1925）由此成為代數事實。
玻色子則用永久式（permanent）對稱化，允許多重佔據，宏觀佔據同一態即凝聚。

統計分布亦隨之分岔：玻色—愛因斯坦分布分母為 $e^{(\varepsilon-\mu)/k_BT}-1$（Bose 1924、Einstein 1925），
費米—狄拉克分布分母為 $e^{(\varepsilon-\mu)/k_BT}+1$（Fermi 1926、Dirac 1926）。
正負號之差看似微小，卻分別產生凝聚與費米面兩種宏觀世界：前者給激光、超流與 BEC，
後者給原子殼層、金屬導電與白矮星的簡併壓。

```mermaid
graph TD
    A[Identical particles] --> B{Spin}
    B -->|Integer| C[Bosons: symmetric]
    B -->|Half-integer| D[Fermions: antisymmetric]
    C --> E[Occupation 0,1,2,...]
    D --> F[Occupation 0 or 1: Pauli]
    E --> G[BEC, laser, superfluid]
    F --> H[Periodic table, Fermi sea, metals]
    D --> I[Slater determinant]
```

注意自旋與軌道要一起看總對稱性：兩個電子自旋單重態（反對稱）可配對稱的 $l=0$ 軌道；
自旋三重態（對稱）必須配反對稱軌道，即奇數 $l$。這正是氦原子仲氦／正氦能級分裂的根源，
也是化學鍵中單重態成鍵的量子力學理由。

## Deep Dive 4：散射理論 Scattering Theory

定態散射的漸近波函數寫成入射平面波加出射球面波：
$\psi\to e^{ikz}+f(\theta)e^{ikr}/r$。微分截面 $d\sigma/d\Omega=|f(\theta)|^2$（軸對稱勢）。
Born 近似把勢內波函數以入射波代替，一階振幅為勢的 Fourier 變換：

$$f_B(\mathbf q)=-\frac{2m}{\hbar^2 q}\int_0^\infty V(r)\sin(qr)\,r\,dr,\qquad q=2k\sin\frac{\theta}{2}$$

分波法則把波函數按 $\ell$ 展開，每個分波只獲得相移 $\delta_\ell$：

$$f(\theta)=\frac{1}{k}\sum_{\ell=0}^{\infty}(2\ell+1)e^{i\delta_\ell}\sin\delta_\ell\,P_\ell(\cos\theta),\qquad \sigma_{\rm tot}=\frac{4\pi}{k^2}\sum_\ell(2\ell+1)\sin^2\delta_\ell$$

光學定理 $\sigma_{\rm tot}=(4\pi/k)\,\mathrm{Im}\,f(0)$ 把總截面與前向振幅聯繫起來，
是么正性的直接後果，常用作數值計算的自洽檢查。共振出現在某 $\delta_\ell$ 快速穿過 $\pi/2$ 時，
截面出現 Breit–Wigner 峰（Breit 與 Wigner 1936），寬度 $\Gamma$ 對應準束縛態壽命 $\hbar/\Gamma$。

```mermaid
graph TD
    A[Incident plane wave] --> B[Target potential V r]
    B --> C[Scattered spherical wave f theta]
    C --> D[d sigma / d Omega = |f| squared]
    D --> E{Regime}
    E -->|Weak V| F[Born approximation]
    E -->|Low energy, short range| G[Partial waves, phase shifts]
    E -->|Resonance| H[delta crosses pi/2: Breit-Wigner peak]
    F --> I[X-ray, neutron scattering]
    G --> J[Ultracold atoms, nuclear scattering]
```

## Deep Dive 5：多體方法與二次量子化 Many-Body QM

二次量子化的代數必須記對：玻色子用對易子 $[\hat a,\hat a^\dagger]=1$，
費米子用反對易子 $\{\hat a,\hat a^\dagger\}=1$、$\{\hat a,\hat a\}=0$（後者即 Pauli 原理）。
佔據數算符 $\hat n=\hat a^\dagger\hat a$ 對費米子只有 0、1 兩本徵值。

平均場方面，Hartree 1928 的自洽場讓每個電子在其他電子平均電荷分布中運動；
Fock 1930 指出反對稱化額外帶來交換項，Hartree–Fock 因此自動包含 Pauli 排斥的能量後果，
但仍缺瞬時關聯（correlation energy）。後續的組態相互作用（CI）、耦合簇（CC）、
Møller–Plesset 微擾（MP2）都是在 HF 參考態上系統補回關聯，代價是計算量陡增。
強關聯一維系統則用密度矩陣重整化群 DMRG（White 1992）與張量網絡。
超導的 BCS 理論（Bardeen、Cooper 與 Schrieffer 1957）是另一種集體圖像：
費米面附近微弱吸引即可形成 Cooper 對（Cooper 1956），對波函數延展約相干長度 $\xi$，
大量對相干凝聚產生能隙與零電阻。

```mermaid
graph TD
    A[Many-body system] --> B{Interaction regime}
    B -->|Mean field adequate| C[Hartree-Fock: direct + exchange]
    C --> D[Add correlation: CI, CC, MP2]
    B -->|Weak coupling| E[Perturbation, Feynman diagrams]
    B -->|Strongly correlated 1D| F[DMRG, tensor networks]
    B -->|Fermi surface + attraction| G[BCS Cooper pairs, gap]
    D --> H[Quantum chemistry]
    G --> I[Superconductors, superfluid He-3]
```

## 詳解 1：Rabi 振盪

設驅動場令耦合強度為 $\hbar\Omega_R/2$（$\Omega_R$ 為共振 Rabi 頻率），失諧 $\Delta=\omega-\omega_0$。
旋波近似下激發概率為

$$P_e(t)=\frac{\Omega_R^2}{\Omega_R^2+\Delta^2}\sin^2\left(\frac{\sqrt{\Omega_R^2+\Delta^2}\;t}{2}\right)$$

物理讀法：有效場方向傾斜，態矢量繞傾斜軸進動，所以失諧時翻轉不完全（振幅 $<1$）但進動更快。
共振 $\Delta=0$ 時 $P_e=\sin^2(\Omega_R t/2)$，$\pi$ 脈衝時間 $t_\pi=\pi/\Omega_R$ 完成全翻轉。
若驅動太強，旋波近似失效，出現 Bloch–Siegert 位移；若有退相干，振盪包絡指數衰減，
衰減時間即量子位元的 $T_2$ 量級。Rabi 1937 的分子束共振實驗是此圖像的源頭。

## 詳解 2：Fermi 黃金定則推導

一階振幅 $c_f^{(1)}(t)=-(i/\hbar)H'_{fi}\int_0^t e^{i(\omega_{fi}-\omega)t'}dt'$
（取驅動的吸收分量）。積分給出 $\mathrm{sinc}$ 型函數，$|c_f|^2$ 在 $\omega_{fi}=\omega$ 附近
形成高度 $\propto t^2$、寬度 $\propto 1/t$ 的峰。對連續末態以態密度 $\rho(E_f)$ 積分，
利用 $\lim_{t\to\infty}\sin^2(xt/2)/(\pi t x^2/2)=\delta(x)$，得躍遷率

$$\Gamma=\frac{2\pi}{\hbar}\left|\langle f|\hat H'|i\rangle\right|^2\rho(E_f)$$

要點：率正比於矩陣元平方與末態密度；能量守恆是長時間相干累積的結果而非瞬時要求，
有限時間內有 $\Delta E\sim\hbar/t$ 的展寬，這正是譜線自然寬度與不確定性關係的同一回事。

## 詳解 3：三重態與單重態分解

$1/2\otimes1/2=1\oplus0$，四個乘積態重組為
$|1,1\rangle=|\uparrow\uparrow\rangle$、
$|1,0\rangle=(|\uparrow\downarrow\rangle+|\downarrow\uparrow\rangle)/\sqrt2$、
$|1,-1\rangle=|\downarrow\downarrow\rangle$ 與
$|0,0\rangle=(|\uparrow\downarrow\rangle-|\downarrow\uparrow\rangle)/\sqrt2$。
驗算方法：對每個態作用 $\hat S^2$ 與 $\hat S_z$，或檢查交換算符本徵值（+1 三重態、−1 單重態）。
單重態是自旋糾纏的原型（Bell 態之一，Bell 1964 把它用於檢驗局域隱變量），
總自旋為零且在任意軸測量都反相關；三重態 $M=0$ 雖同樣糾纏，交換對稱性相反，
這一點在全同粒子問題中決定允許的軌道對稱性。

## 詳解 4：費米子與 $l=0$ 的限制

兩全同費米子總波函數必須反對稱。相對軌道角動量 $l$ 的空間波函數交換宇稱為 $(-1)^l$。
若自旋取三重態（對稱，+1），空間部分須反對稱，故 $l$ 為奇數，$l=0$ 被禁；
若自旋取單重態（反對稱，−1），空間部分可對稱，$l=0$ 允許。
所以原問題的準確說法是「三重態費米子對不能處於相對 s 波」，而非一概而論。
這解釋了超冷費米氣體中 s 波散射被 Pauli 抑制、須靠自旋混合或 p 波共振；
也解釋氦原子正氦（1s2s 三重態）能量低於仲氦單重態：反對稱空間波函數使電子互相避開，
庫侖排斥較小，交換積分以負號進入能量。

## 詳解 5：Born 近似的有效條件

Born 近似要求散射波在勢區內遠小於入射波。對程 $a$、深 $V_0$ 的勢，
低能判據約為 $|V_0|a^2 m/\hbar^2\ll1$（勢不足以形成束縛態量級）；
高能判據約為 $|V_0|a/(\hbar v)\ll1$（穿越時間太短，勢來不及大幅扭曲波函數）。
Rutherford 散射是特例：庫侖勢雖長程，Born 結果與精確解同式，屬巧合而非通例。
失效徵兆包括：預測總截面違反光學定理的么正性、出現束縛態或共振時截面被嚴重低估。
X 射線與中子散射常用 Born 式的運動學近似，強散射樣品則須動力學衍射理論修正多次散射。

## 詳解 6：方勢阱的 $\ell=1$ 相移

勢阱內（$r<a$）徑向函數正比於球 Bessel 函數 $j_1(k'r)$，$k'=\sqrt{2m(E+V_0)}/\hbar$；
阱外寫成 $j_1(kr)\cos\delta_1-n_1(kr)\sin\delta_1$ 的組合。在 $r=a$ 匹配對數導數得

$$\tan\delta_1=\frac{k a\,j_1'(ka)-\beta j_1(ka)}{k a\,n_1'(ka)-\beta n_1(ka)},\qquad \beta=\frac{k'a\,j_1'(k'a)}{j_1(k'a)}$$

低能 $ka\ll1$ 時 $\delta_\ell\propto k^{2\ell+1}$，故 $\ell=1$ 相移按 $k^3$ 消失，
低能散射由 s 波主導——這是超冷原子只用散射長度 $a_s$ 描述碰撞的原因，
$\delta_0\simeq-ka_s$。硬球極限下 $\delta_0=-ka$，總截面低能趨於 $4\pi a^2$，
是幾何截面 $\pi a^2$ 的四倍，初學者常在此低估量子散射。

## 詳解 7：交換項的來源

Hartree 方程把每個電子看成在其他電子的平均電荷雲中運動，波函數取簡單乘積，未反對稱化。
Hartree–Fock 以 Slater 行列式為試探波函數並變分，期望值中除直接庫侖積分 $J_{ij}$ 外，
行列式展開的交叉項給出交換積分 $K_{ij}$，能量為
$E=\sum_i h_i+\tfrac12\sum_{ij}(J_{ij}-K_{ij})$（同自旋軌道間才有交換）。
交換項只對同自旋電子作用，符號為負，降低能量，其物理本質是 Pauli 原理令同自旋電子
空間上互相避開（Fermi 洞），減少庫侖排斥。Hund 第一規則與鐵磁交換作用都源於此。
注意交換不是一種新的力，而是反對稱化加庫侖相互作用的統計後果。

## 詳解 8：氦原子變分估計

取試探波函數為兩電子各佔有效核電荷 $Z_{\rm eff}$ 的 1s 軌道並配自旋單重態，
能量期望值（原子單位）為 $E(Z_{\rm eff})=Z_{\rm eff}^2-2ZZ_{\rm eff}+\tfrac58Z_{\rm eff}$，
其中 $\tfrac58Z_{\rm eff}$ 是電子間排斥。對 $Z_{\rm eff}$ 極小化得
$Z_{\rm eff}=Z-5/16=27/16\approx1.69$，$E_{\min}=-(27/16)^2\approx-2.85$ a.u.，
與實驗值 $-2.90$ a.u. 相差約 2%。$Z_{\rm eff}<2$ 的物理意義是屏蔽：
每個電子部分遮蔽核電荷，使對方感受到較弱的吸引。
變分原理保證 $E_{\rm trial}\ge E_0$，改進試探函數（加入 $r_{12}$ 顯式關聯，Hylleraas 1929）
可逼近實驗值，這也是現代量子化學一切變分方法的邏輯原型。

## 詳解 9：Wigner–Eckart 定理的用法

定理把矩陣元拆成「幾何」與「動力學」：幾何部分是 Clebsch–Gordan 係數，
只依賴 $j,m,k,q$ 的耦合代數；動力學部分是約化矩陣元 $\langle j'\|\hat T^k\|j\rangle$，
包含徑向積分等全部物理細節，但與投影 $m,m',q$ 無關。
因此同一多重態內所有分量的相對強度由幾何因子完全決定，只需計算或量測一個約化量。
例：電偶極躍遷 $k=1$ 給出選擇定則 $\Delta m=0,\pm1$ 與宇稱改變；
磁偶極、電四極依此類推。Landé 間隔定則與 Zeeman 分裂的相對強度，
都是這一定理在原子光譜中的具體化。寫答案時務必註明約化矩陣元約定，
不同教材差 $\sqrt{2j'+1}$ 因子，混用會令數值差一個根號因子。

## 詳解 10：Cooper 對與相干長度

Cooper 1956 證明：費米海之上加入兩電子，即使吸引任意弱，也形成束縛對，
因為費米面限制了可用態空間，態密度在費米能處有限而非隨能量消失。
對波函數由費米面附近薄層內的動量態疊加而成，動量寬度 $\Delta k\sim\Delta/(\hbar v_F)$
（$\Delta$ 為能隙），由不確定性關係空間延展 $\xi\sim\hbar v_F/\Delta$，
典型超導體 $\xi$ 為數十至數百納米，遠大於晶格常數，故大量 Cooper 對在空間上重疊，
不能看成稀薄的玻色分子氣體。BCS 基態是這些對的相干疊加，激發需拆對，代價 $2\Delta$。
強耦合極限下對才收縮成局域玻色子（BEC 端），BCS–BEC 跨越正是調節 $\xi$ 與粒子間距之比。

## 學者與文獻 Scholars and references

| 學者 Scholar | 年份 Year | 貢獻 Contribution |
|---|---|---|
| Pauli | 1925 | 不相容原理 exclusion principle |
| Schrödinger | 1926 | 波動力學 wave mechanics |
| Born | 1926 | 散射近似與概率詮釋 |
| Hartree | 1928 | 自洽場方法 self-consistent field |
| Dirac | 1930 | 態矢量形式體系與相對論方程 |
| Wigner | 1931 | 群論與 Wigner–Eckart 定理 |
| Fermi | 1932 | $\beta$ 衰變與躍遷率公式 |
| Breit & Wigner | 1936 | 共振截面公式 |
| Rabi | 1937 | 磁共振與 Rabi 振盪 |
| Berry | 1984 | 幾何相位 geometric phase |
| Bardeen, Cooper & Schrieffer | 1957 | BCS 超導理論 |
| White | 1992 | DMRG 密度矩陣重整化群 |

教材建議 Textbooks：Griffiths《Introduction to Quantum Mechanics》第 6–11 章作入門主線；
Sakurai《Modern Quantum Mechanics》補角動量與散射的嚴謹推導；
Shankar《Principles of Quantum Mechanics》補路徑積分與多體入門。MIT OCW 8.05、8.06 可作習題來源。

## 深度總結 Deep insights

1. **么正性是底線 Unitarity is sacred** — 概率守恆貫穿所有繪景與近似，違反它即近似失效的警號。
2. **耦合即選基 Coupling is basis choice** — 選對量子數，哈密頓量自動變簡單。
3. **Pauli 原理即化學 Pauli is chemistry** — 週期表、化學鍵、費米面同源於反對稱化。
4. **散射是逆問題 Scattering inverts structure** — 由截面反推勢與結構，是實驗物理的日常。
5. **多體即湧現 Many-body is emergence** — 能隙、凝聚、交換作用都不是單粒子性質的簡單加總。

## 自學檢查清單 Self-study checklist

- 能默寫三種繪景的變換關係，並說明何時用哪一種。
- 能由最高權態手工構造 $1\otimes1/2$ 的耦合基，不查表。
- 能解釋交換項為何只作用於同自旋電子。
- 能估計給定勢的 Born 判據與主導分波 $\ell_{\max}\sim ka$。
- 能用變分法重做氦原子計算，並說明屏蔽的物理意義。
- 每週至少完整推導一條公式（黃金定則或相移匹配），而非只看結果。

## 附錄：常見錯誤清單 Common pitfalls

第一，混用繪景：在相互作用繪景忘記把 $H'$ 變換為 $H'_I(t)$，
或把 Heisenberg 算符與 Schrödinger 態同時演化而重複計算。
第二，耦合基只查表不驗算：寫完 Clebsch–Gordan 組合應檢查歸一化、
$M=m_1+m_2$ 與正交性，三項有一項不過即係數有誤。
第三，全同粒子只看自旋不看軌道：總對稱性是自旋與空間兩部分的乘積，
單獨判斷任何一部分都會得出錯誤的允許態。
第四，Born 近似不估判據：先算 $|V_0|a/(\hbar v)$ 與 $ka$ 再選方法，
並以光學定理檢查截面自洽性。
第五，交換項當成新力：它只是反對稱化加庫侖作用的統計後果，
符號與同自旋限制都由此而來。把這五條貼在習題本首頁，
本課大半失分可以避免。
