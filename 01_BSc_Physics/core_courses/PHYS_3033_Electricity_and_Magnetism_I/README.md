# PHYS 3033 — Electricity and Magnetism I

> HKUST BSc Physics core · 3 credits · 雙語深度自學教材 [1]

## 課程定位與可檢驗目標

HKUST 的 BSc Physics curriculum 列 PHYS 3033 Electricity and Magnetism I 為 3 學分，後續課程為 PHYS 3034 Electricity and Magnetism II。[1] MIT 8.02 的 undergraduate 教材分為 electrostatics、magnetic fields and forces、Maxwell's equations 三部分，構成本教材的對照課程範圍。[2]

完成學習後，應能由 Coulomb 定律建立電場、依對稱性選擇 Gaussian surface、解 Poisson 與 Laplace 邊值問題、計算穩恒電流的磁場，並以 Maxwell 方程解釋感應、電磁波及能流。所需數學包括向量微積分、線積分、面積分、散度定理和 Stokes 定理。

Griffiths《Introduction to Electrodynamics》第四版第 2–9 章涵蓋 electrostatics、potentials、fields in matter、magnetostatics、electrodynamics、Maxwell 方程、守恆律和 electromagnetic waves。[3] 下文用同一知識鏈串接方程、近似和物理邊界條件。

### 單元與學習產出

| 單元 | 可檢驗產出 | 核心工具 |
|---|---|---|
| 靜電場 | 對點電荷、環和線分佈計算場 | Coulomb 積分與疊加 |
| Gauss 定律 | 判斷球、柱、平面對稱並求場 | 通量與散度 |
| 電勢 | 從來源與邊界條件求 $V$ 和 $\mathbf E$ | Poisson、Laplace 方程 |
| 導體和介質 | 求表面電荷與介質界面跳量 | 唯一性、$\mathbf D$、$\mathbf P$ |
| 磁靜力學 | 求導線、線圈、螺線管的 $\mathbf B$ | Biot–Savart、Ampère |
| 時變場 | 求感應電動勢並檢查連續方程 | Faraday、Ampère–Maxwell |
| 電磁波 | 求偏振、波速及平均能流 | 波動方程、Poynting 向量 |

## 問題 1：五個物理心智模型

### MM1 — 電場是可局部測量的場

定義 $\mathbf E=\mathbf F/q$，單位 N C$^{-1}$，等價於 V m$^{-1}$。點電荷場為 $\mathbf E=q\hat{\mathbf r}/(4\pi\epsilon_0r^2)$。方向由源電荷正負決定，大小按距離平方反比衰減。Coulomb 於 1785 年以扭秤研究電荷力；Faraday 在十九世紀以場線發展連續場的物理圖像。[3]

測試電荷不是場的來源定義。把測試電荷取得很小，可以減少它對待測系統的擾動。多個來源產生的場按向量相加，不能先相加場強大小再猜方向。

### MM2 — 對稱性讓 Gauss 定律成為求場工具

Gauss 定律 $\oint_S\mathbf E\cdot d\mathbf A=Q_{\rm enc}/\epsilon_0$ 對任何封閉面成立。只有場在所選面上大小固定且與法向的夾角已知時，積分才可化成代數式。球對稱點源給 $E=q/(4\pi\epsilon_0r^2)$；無限線電荷給 $E=\lambda/(2\pi\epsilon_0r)$。

有限線段沒有平移對稱。Gauss 定律仍限制總通量，但不能獨自給各點場值。遇到不充分對稱的分布，應回到 Coulomb 向量積分或電勢積分。

### MM3 — 電勢把靜電場變成標量邊值問題

靜電場滿足 $\nabla\times\mathbf E=0$，在單連通區域可寫成 $\mathbf E=-\nabla V$。與 $\nabla\cdot\mathbf E=\rho/\epsilon_0$ 聯用，得到 Poisson 方程 $\nabla^2V=-\rho/\epsilon_0$。無電荷區域滿足 Laplace 方程 $\nabla^2V=0$。

來源電荷決定方程，導體電勢或無窮遠條件決定邊界值。唯一性定理指出指定適當邊界值後，區域內解唯一。這是鏡像法和分離變數法能成立的數學依據。[3]

### MM4 — 穩恒電流產生環繞磁場

穩恒電流滿足 $\nabla\cdot\mathbf J=0$。Biot–Savart 定律可對任意穩恒電流元積分；Ampère 環路定律在高對稱時更直接。長直線電流外，$B=\mu_0I/(2\pi r)$，方向依右手定則環繞導線。

安培定律給總環流，不會自動決定任意點磁場。只有當對稱性保證環路上 $B$ 固定時才能提出積分號。此判斷可防止把定律誤當成萬用代數公式。

### MM5 — Maxwell 方程同時描述源、感應和傳播

四條方程規定 $\mathbf E$ 的散度、$\mathbf B$ 的散度、$\mathbf E$ 的旋度及 $\mathbf B$ 的旋度。Maxwell 在 Ampère 定律加入位移電流項，令充電電容器兩種跨面得出一致環流，也維持電荷連續方程。Maxwell 在 1860 年代整理場方程；Hertz 於 1887–1888 年產生並檢測無線電波。[3][4]

真空中無源場滿足 $\nabla^2\mathbf E=\mu_0\epsilon_0\partial_t^2\mathbf E$，波速 $c=(\mu_0\epsilon_0)^{-1/2}=2.998\times10^8$ m s$^{-1}$。電場和磁場因此成為互相耦合的傳播解。

## 問題 2：三個概念上的根本分歧

### DG1 — 超距作用與局部場

**A：超距作用。** Coulomb 定律直接把兩點電荷的位置差代入力的平方反比公式，對靜態問題精簡而有效。
**B：場描述。** Faraday 與 Maxwell 將相互作用描述為場在空間中的局部變化，場本身可攜能量。
**張力：** 靜態極限可用 Coulomb 形式，但因果傳播須以有限速度場處理。狹義相對論排除超光速因果訊號，現代經典電動力學採場方程描述。[3]

### DG2 — 機械以太與相對論真空

**A：以太假說。** 十九世紀物理學家以機械介質作為光波載體，試圖把光與聲波類比。
**B：相對論。** Michelson–Morley 1887 年實驗未見預期以太風；Einstein 1905 年以光速不變建立狹義相對論。
**張力：** 波是否需要機械介質？Maxwell 方程預測真空波速，現代電磁學以場為自由度而不假設機械以太。[4]

### DG3 — 經典電磁場與量子光子

**A：經典場。** Maxwell 方程可描述宏觀電磁波、天線、電路和光學中的連續能量流。
**B：量子描述。** Planck 1900 年與 Einstein 1905 年的量子論證及光電效應表明，微觀能量交換呈量子化。
**張力：** 適用尺度不同。PHYS 3033 以經典場為主；光與物質的量子交互作用須用量子電動力學，不應把兩者混為同一近似。[4]

## 問題 3：十個深入問題與雙語答案

### Q1 — 為什麼點電荷場是 $1/r^2$？

**Why does the point-charge field scale as $1/r^2$?**

在三維空間，半徑 $r$ 的球面面積是 $4\pi r^2$。球對稱場的總通量不因半徑改變。Gauss 定律寫成 $4\pi r^2E=q/\epsilon_0$，所以 $E$ 必須按 $r^{-2}$ 衰減。

若假設場按 $r^{-n}$，球面通量會按 $r^{2-n}$ 改變。只有 $n=2$ 能同時符合球對稱和固定通量。這是三維幾何的結果，不是公式中可任意替換的指數。

### Q2 — 無限線電荷為什麼選圓柱面？

**Why choose a cylindrical Gaussian surface for an infinite line charge?**

無限線的平移與旋轉對稱令 $\mathbf E$ 徑向且只依賴離軸距離 $r$。取同軸圓柱，端面法向沿線，電場與端面垂直，因此端面通量為零。

側面上 $E$ 固定，通量為 $E2\pi rL$。包圍電量為 $\lambda L$，故 $E2\pi rL=\lambda L/\epsilon_0$，得到 $E=\lambda/(2\pi\epsilon_0r)$。有限線段缺少平移對稱，不能照搬這個答案。

### Q3 — 電勢如何導出 Poisson 方程？

**How does potential lead to Poisson's equation?**

靜電下 Faraday 定律給 $\nabla\times\mathbf E=0$。在單連通區域，無旋場可寫成 $\mathbf E=-\nabla V$。因此兩點間電勢差與路徑無關。

對 $\mathbf E=-\nabla V$ 取散度，再用 Gauss 微分式 $\nabla\cdot\mathbf E=\rho/\epsilon_0$，得 $\nabla^2V=-\rho/\epsilon_0$。右側代表局部電荷來源；邊界值指定具體解。

### Q4 — 鏡像法為什麼能解接地平面？

**Why does the image method solve a grounded plane problem?**

真實電荷 $q$ 位於 $z=a>0$。把數學鏡像 $-q$ 放在 $z=-a$，平面 $z=0$ 上每點到兩電荷距離相同，總電勢為零。

鏡像不是導體內的真實點電荷。它只構造一個在真實區域滿足 Poisson 方程及接地邊界條件的解。唯一性定理保證此解就是原問題解。球面邊界需另一組鏡像電量和位置。

### Q5 — 帶電界面上電場如何跳變？

**How does the electric field jump across a charged interface?**

取跨界面的薄 pillbox。當厚度趨零，側面通量消失。Gauss 定律得 $\epsilon_0(E_{2n}-E_{1n})=\sigma$，法向由介質 1 指向介質 2。

若無面電荷，法向分量連續。靜電旋度方程則要求切向電場連續。兩種邊界條件分別源自散度與旋度方程，不可互換。

### Q6 — $\mathbf D$ 和 $\mathbf P$ 的物理角色是什麼？

**What roles do $\mathbf D$ and $\mathbf P$ play?**

極化向量 $\mathbf P$ 描述介質偶極矩密度。束縛電荷密度為 $\rho_b=-\nabla\cdot\mathbf P$。因此總電荷可拆為自由電荷與束縛電荷。

定義 $\mathbf D=\epsilon_0\mathbf E+\mathbf P$，即可寫 $\nabla\cdot\mathbf D=\rho_f$。$\mathbf D$ 是有用的輔助場，不是獨立於 $\mathbf E$ 的新基本場。線性均勻介質常近似 $\mathbf D=\epsilon\mathbf E$。

### Q7 — Ampère 定律與 Biot–Savart 各在何時方便？

**When is Ampère's law preferable to Biot–Savart?**

無限直線電流、理想長螺線管和環形線圈具對稱性，可選環路令 $B$ 固定，Ampère 定律便能直接求場。這些幾何的磁場可以從環流方程提出。

有限線圈的軸上場通常用 Biot–Savart 積分。任意位置的 $B$ 沿路徑可能改變，安培環流仍成立但不再給簡單代數解。選方法看對稱性，不是看哪條定律比較「普遍」。

### Q8 — 位移電流如何解決電容器問題？

**How does displacement current resolve the capacitor problem?**

充電時導線截面有傳導電流，兩板間卻沒有電子穿越真空。若只用原始 Ampère 定律，不同跨面包住的傳導電流不同，結果矛盾。

Maxwell 加入 $\epsilon_0d\Phi_E/dt$。板間電通量變化提供相同環流。對微分式取散度得到 $\nabla\cdot\mathbf J+\partial_t\rho=0$，即電荷連續方程。位移電流項不表示真空中有自由電子穿板。

### Q9 — 平面波的場方向和能量方向如何確定？

**How are plane-wave directions and energy flow determined?**

真空平面波可寫為 $\mathbf E=E_0\hat{\mathbf x}\cos(kz-\omega t)$。Maxwell 方程要求 $\mathbf B$ 沿 $y$ 軸，且 $E_0=cB_0$。色散關係為 $\omega=ck$。

$\mathbf E$、$\mathbf B$ 與傳播向量兩兩垂直。Poynting 向量 $\mathbf S=\mathbf E\times\mathbf B/\mu_0$ 指示能量傳播方向。介質中波速及衰減需依材料本構關係重新求解。

### Q10 — 為什麼加速電荷會輻射？

**Why does an accelerated charge radiate?**

靜止點電荷具有 Coulomb 場，沒有向外輸送能量的遠場輻射項。加速電荷的時變場包含橫向遠場，能量可經 Poynting 向量離開來源。

非相對論點電荷的總功率由 Larmor 公式 $P=q^2a^2/(6\pi\epsilon_0c^3)$ 給出。公式適用於速度遠小於 $c$ 的經典近似；高速情況須使用 Liénard 公式。

## 深入 1：Coulomb 積分保留方向資訊

體電荷密度 $\rho(\mathbf r')$ 在觀測點 $\mathbf r$ 產生的場為

$$\mathbf E(\mathbf r)=\frac{1}{4\pi\epsilon_0}\int \rho(\mathbf r')\frac{\mathbf r-\mathbf r'}{|\mathbf r-\mathbf r'|^3}\,d^3r'.$$

積分核由源點指向觀測點。每個體積元的貢獻是向量；若先相加大小，方向相反的部分不會互相抵銷。均勻圓環在軸上的橫向分量成對抵銷，只剩軸向場。先找對稱性，通常能大幅簡化積分。

## 深入 2：通量與散度的連結

散度定理把封閉面的通量改寫為體積積分：$\oint_{\partial V}\mathbf E\cdot d\mathbf A=\int_V\nabla\cdot\mathbf E\,dV$。Gauss 定律右側是 $\int_V\rho/\epsilon_0\,dV$。因為此等式對任意體積成立，得到局部關係 $\nabla\cdot\mathbf E=\rho/\epsilon_0$。

散度描述一點附近淨外流，不是向量場強度。點電荷原點的奇異性由 delta 函數表示。把源點當作普通的無電荷空間會失去 Gauss 定律的局部來源。

## 深入 3：導體、電容與能量條件

理想導體靜電平衡時內部 $\mathbf E=0$，表面為等勢面，過量自由電荷位於表面。平行板面積 $A$ 遠大於板距 $d$ 時，邊緣效應可忽略，$C\simeq\epsilon_0A/d$。

電位差固定時 $U=\tfrac12CV^2$；電荷固定時 $U=Q^2/(2C)$。插入介質比較儲能時，必須說清楚電源是否保持連接。固定 $V$ 與固定 $Q$ 是不同物理約束，不能混用能量結論。

## 深入 4：磁通變化與感應方向

穩恒電流的磁場可由 $d\mathbf B=(\mu_0/4\pi)I\,d\boldsymbol\ell\times\hat{\mathbf r}/r^2$ 計算。叉積指定磁場方向垂直於電流元和觀測向量。對面積 $S$ 的線圈，磁通為 $\Phi_B=\int_S\mathbf B\cdot d\mathbf A$。

Faraday 定律給 $\mathcal E=-d\Phi_B/dt$。負號表達感應效應反抗磁通的變化，不表示感應場永遠與原場相反。先判斷外加磁通增加或減少，再選線圈電流方向。

## 深入 5：場方程與能量守恆

無源真空中有 $\nabla\cdot\mathbf E=0$、$\nabla\cdot\mathbf B=0$、$\nabla\times\mathbf E=-\partial_t\mathbf B$、$\nabla\times\mathbf B=\mu_0\epsilon_0\partial_t\mathbf E$。對 Faraday 式取旋度，使用 $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E$，導出波動方程。

場能量密度為 $u=\tfrac12\epsilon_0E^2+B^2/(2\mu_0)$，能流密度為 $\mathbf S=\mathbf E\times\mathbf B/\mu_0$。Poynting 定理表示場能變化等於流入能量減去場對物質做功。[3]

## 課程專屬 Mermaid 圖解

### 靜電源到邊值解

```mermaid
graph TD
    Q[Charge density rho C m^-3] --> Coulomb[Coulomb superposition]
    Q --> Gauss[Gauss flux Qenc / epsilon0]
    Coulomb --> E[Electric field E V m^-1]
    Gauss --> E
    E --> V[Potential V with E = -grad V]
    V --> Poisson[Poisson equation laplacian V = -rho / epsilon0]
    Poisson --> BC[Conductor boundary values]
```

### 靜電求解的狀態流程

```mermaid
stateDiagram-v2
    [*] --> DefineSources
    DefineSources: Specify rho in C m^-3
    DefineSources --> DefineDomain
    DefineDomain: Mark vacuum dielectric conductor regions
    DefineDomain --> SolvePotential
    SolvePotential: Solve Poisson or Laplace equation
    SolvePotential --> ApplyBoundary
    ApplyBoundary: Set V or normal derivative
    ApplyBoundary --> RecoverField
    RecoverField: E = -grad V in V m^-1
    RecoverField --> Verify: Check flux and units
    Verify --> [*]
```

### 電場方法選擇

```mermaid
flowchart TD
    Source[Known charge distribution] --> Sym{Sufficient symmetry?}
    Sym -->|Spherical cylindrical planar| GS[Choose Gaussian surface]
    Sym -->|No| CI[Integrate Coulomb vector kernel]
    GS --> Constant{Is field constant on surface?}
    Constant -->|Yes| Flux[Evaluate enclosed charge and flux]
    Constant -->|No| CI
    CI --> Potential[Consider scalar-potential integration]
    Flux --> Test[Check direction limiting case SI units]
    Potential --> Test
```

### 穩恒電流磁源分類

```mermaid
classDiagram
    class CurrentSource {
      +current I A
      +steady condition divJ = 0
    }
    class StraightWire {
      +field mu0 I / 2 pi r T
      +azimuthal direction
    }
    class CircularLoop {
      +moment I A_loop
      +axial symmetry
    }
    class LongSolenoid {
      +turn density n m^-1
      +inside field mu0 n I T
    }
    CurrentSource <|-- StraightWire
    CurrentSource <|-- CircularLoop
    CurrentSource <|-- LongSolenoid
```

### 充電電容器的場與電流

```mermaid
sequenceDiagram
    participant Supply as Voltage source
    participant Wire as Conduction current I A
    participant Plates as Capacitor plates
    participant Flux as Electric flux PhiE V m
    Supply->>Wire: Drive charge
    Wire->>Plates: Surface charge accumulates
    Plates->>Flux: Electric field changes in gap
    Flux->>Wire: epsilon0 dPhiE/dt balances current
    Note over Wire,Flux: Ampere-Maxwell law is independent of chosen spanning surface
```

## Worked solutions：十題計算與推理

### Solution 1 — 同軸線電荷

取半徑 $r$、長度 $L$ 的圓柱。線電荷包圍量為 $\lambda L$。端面通量為零，側面通量為 $E2\pi rL$。Gauss 定律給 $E=\lambda/(2\pi\epsilon_0r)$。若 $\lambda=1.0\,\mu$C m$^{-1}$ 且 $r=0.10$ m，則 $E\approx1.80\times10^5$ V m$^{-1}$。正電荷場向外。

### Solution 2 — 均勻帶電薄球殼

對 $r>R$ 的同心 Gaussian 球，$4\pi r^2E=Q/\epsilon_0$，故 $E=Q/(4\pi\epsilon_0r^2)$。對 $r<R$，包圍電荷為零；球對稱令 $E$ 固定，故 $E=0$。在殼面，法向場跳量為 $\sigma/\epsilon_0$，$\sigma=Q/(4\pi R^2)$。答案依賴球對稱。

### Solution 3 — 均勻有限線段電勢

長度 $L$ 的線段位於 $x\in[-L/2,L/2]$，線密度 $\lambda$。在垂直平分線距離 $a$ 處，$V=k\lambda\int_{-L/2}^{L/2}dx/\sqrt{x^2+a^2}$。積分得 $V=2k\lambda\,\mathrm{asinh}(L/(2a))$。當 $a\gg L$，此式趨近 $k\lambda L/a=kQ/a$，與總電荷 $Q$ 的點電荷遠場一致。

### Solution 4 — 平行板電容器

忽略邊緣效應，板間 $E=V/d$、$\sigma=\epsilon_0E$、$Q=\sigma A$，所以 $C=\epsilon_0A/d$。取 $A=0.020$ m$^2$、$d=1.0$ mm，$C\approx1.77\times10^{-10}$ F。若 $V=100$ V，$U=CV^2/2\approx8.85\times10^{-7}$ J。條件是板距遠小於線性尺寸。

### Solution 5 — 接地平面鏡像法

真電荷 $q$ 在 $z=a>0$，鏡像 $-q$ 在 $z=-a$。平面上到兩電荷距離相等，因此候選電勢 $V=0$。鏡像位於真實求解區域外；唯一性定理證明真實半空間解等於候選解。作用力等於兩點電荷相吸，大小 $F=q^2/(16\pi\epsilon_0a^2)$，方向朝平面。

### Solution 6 — 圓環軸上磁場

半徑 $R$、電流 $I$ 的圓環，在軸上距中心 $z$ 處，各電流元的橫向場抵銷，軸向場相加。距離 $s=\sqrt{R^2+z^2}$，積分結果 $B_z=\mu_0IR^2/[2(R^2+z^2)^{3/2}]$。中心場為 $\mu_0I/(2R)$。遠場 $z\gg R$ 時按 $z^{-3}$ 衰減，符合磁偶極形式。

### Solution 7 — 長螺線管

每單位長度匝數 $n$、電流 $I$。取矩形 Ampère 環路，外部場近似零，端邊與場垂直。內部邊長 $L$ 的環流為 $BL$，包圍電流為 $nLI$。因此 $BL=\mu_0nLI$，$B=\mu_0nI$。有限長線圈端部有漏磁，此式是長管近似。

### Solution 8 — Faraday 感應方向

單匝半徑 $r$ 的線圈垂直置於均勻 $B(t)$ 中，磁通 $\Phi_B=\pi r^2B$。感應電動勢 $\mathcal E=-\pi r^2dB/dt$。若磁場指向紙內且增強，線圈產生紙外磁場以反抗通量增加，故電流逆時針。電阻為 $R$ 時 $|I|=\pi r^2|dB/dt|/R$。

### Solution 9 — 真空平面波

令 $\mathbf E=E_0\hat{\mathbf x}\cos(kz-\omega t)$。Faraday 方程得 $B_0=kE_0/\omega=E_0/c$，磁場沿 $y$ 軸。若 $E_0=3.0$ V m$^{-1}$，$B_0\approx1.00\times10^{-8}$ T。平均能流 $\langle S\rangle=E_0^2/(2\mu_0c)$ 沿 $+z$。$E_0$ 是峰值而非 RMS 值。

### Solution 10 — 同軸線能流

內導體半徑 $a$ 帶 $+\lambda$，外導體內半徑 $b$ 帶 $-\lambda$，介質中 $E_r=\lambda/(2\pi\epsilon_0r)$。內導體電流 $I$ 產生 $B_\phi=\mu_0I/(2\pi r)$。故 $\mathbf S=\mathbf E\times\mathbf B/\mu_0$ 沿電纜軸。截面積分給功率 $VI$；電磁能量在介質場中傳遞，電子漂移並非能量沿線輸送的完整圖像。

## 學習檢核

不看筆記寫出 Maxwell 真空四式，並說明各式限制散度或旋度。每次用 Gauss 或 Ampère 定律，都分別寫明定律普遍成立和對稱性可令場提出積分的條件。計算場時標明法向、環路方向與 SI 單位。計算能量時說明固定的是 $Q$ 還是 $V$。

## References

[1]: https://ugadmin.hkust.edu.hk/curriculum_hb/1314hb/3y/pdf/12-13phys-pm2.pdf "HKUST BSc Physics curriculum 2013–14"
[2]: https://ocw.mit.edu/courses/8-02-physics-ii-electricity-and-magnetism-spring-2019/ "MIT OpenCourseWare 8.02 Physics II Spring 2019"
[3]: https://nucleares.unam.mx/~martinel/griffiths_4ed.pdf "David J. Griffiths Introduction to Electrodynamics Fourth Edition"
[4]: https://www.britannica.com/science/electromagnetism "Electromagnetism historical overview"
