# PHYS — Particle Physics and Universe (cross-listed)

> HKUST PHYS 4055 · 3 credits · prerequisite PHYS 3036 or PHYS 3037. 粒子物理與宇宙：雙語深度自學講義。

## 課程範圍與學習成果

HKUST 課程介紹列出 Feynman diagrams、標準模型基本粒子、電弱統一、Higgs mechanism、LHC 對撞機，以及粒子物理與宇宙學的交會。[1] 2026–27 官方課程目錄補充了可檢驗成果：以對稱性組織粒子譜、定性描述粒子反應、推導費曼規則並計算簡單過程、解釋標準模型成功和限制，以及說明希格斯機制。[2]

完成本講義後，學生應能辨認夸克、輕子、規範玻色子與希格斯；以量子數檢查簡單反應；由費曼規則組織樹階振幅；用不變質量解釋共振搜尋；比較反應率與宇宙膨脹率；說明標準模型尚未解決的問題。官方先修是量子力學 PHYS 3036 或 PHYS 3037；本講義假定讀者熟悉狹義相對論、線性代數和微積分。[1][2]

## 5 個核心心智模型（5MM）

### MM1 — 規範對稱性限制相互作用

Gauge symmetry constrains which fields may interact. 標準模型的規範群是 SU(3)$_C$ × SU(2)$_L$ × U(1)$_Y$。局域對稱性決定規範場與允許的頂點結構，但耦合常數和 Yukawa 矩陣仍需測量。PDG 2024 採用電弱真空期望值 $v=246.22$ GeV。[3]

$$D_\mu=\partial_\mu-ig_sT^aG^a_\mu-ig\frac{\tau^i}{2}W^i_\mu-ig'\frac{Y}{2}B_\mu.$$

協變導數逐項表示色、弱同位旋和超荷。檢查反應先核對量子數，再計算振幅。守恆律能判斷反應是否允許，卻不單獨決定反應率。

### MM2 — 費曼圖是微擾計算的記帳法

A Feynman diagram encodes a term in an amplitude expansion; it is not a photograph. 費曼圖中的外線是漸近態，內線是傳播子，頂點代表作用量的耦合。內線通常離開質殼，不能視為被探測器看到的實粒子。

$$\text{scalar propagator} = \frac{i}{p^2-m^2+i\epsilon}.$$

以 $e^+e^-\to\mu^+\mu^-$ 為例，QED 樹階振幅正比於 $e^2$，截面量級正比於 $\alpha^2$。所有不可區分圖先相加振幅，再取模平方，因為它們會干涉。[4]

### MM3 — 守恆量篩選反應

Conservation laws provide the first consistency test. 局域頂點守恆電荷與四動量。強、電磁反應通常守恆夸克味；弱帶電流可改變夸克味，並由 CKM 矩陣控制。中微子振盪表示味態與質量態不同，不能假設每種味數永久守恆。[3]

$$Q_{\rm in}=Q_{\rm out},\qquad p^\mu_{\rm in}=p^\mu_{\rm out}.$$

例如 $\pi^+\to\mu^+\nu_\mu$ 的初末態電荷均為 $+1$。電荷檢查通過只是必要條件，還須符合角動量、能量動量和作用量結構。

### MM4 — 對撞機結論由統計分布推論

Collider data are reconstructed observables, not particle labels. 對撞機事件數的簡化期望是

$$N_s=\mathcal{L}_{\rm int}\sigma\mathcal{B}\epsilon.$$

積分亮度 $\mathcal{L}_{\rm int}$、產生截面 $\sigma$、分支比 $\mathcal B$ 和效率 $\epsilon$ 都影響計數。希格斯粒子於 2012 年由 ATLAS 和 CMS 報告，在約 125 GeV 區域觀察到新粒子；證據來自多衰變道、背景模型和統計組合。[5]

### MM5 — 宇宙膨脹改變粒子平衡

Cosmic expansion competes with microscopic interaction rates. 若反應率 $\Gamma$ 大於哈伯率 $H$，粒子族群趨向熱平衡；若 $\Gamma\lesssim H$，反應可能凍結或退耦。微觀質量與截面因此能留下宇宙學痕跡。[6]

$$H^2=\frac{8\pi G}{3}\rho-\frac{k c^2}{a^2}+\frac{\Lambda c^2}{3}.$$

在輻射主導時 $H$ 約隨 $T^2$ 變化，精確係數取決於相對論自由度。PDG 給出的標準關係為 $\Omega_\nu h^2=\sum m_\nu/(93.12\,\mathrm{eV})$，適用於指定質量範圍和標準熱史。[6]

## 三項根本分歧（3DG）

### DG1 — 擴充標準模型：有效場論或具體新粒子模型？

EFT 一方主張先以對稱性允許的高維算符整理偏離標準模型的可能性。它不要求新粒子直接產生，也能統合精密測量。[7] 具體紫外模型一方認為，超對稱等架構會同時預測粒子譜和可搜尋訊號，較易形成可反駁的模型。[8] 核心張力是模型獨特性與涵蓋面。Weinberg 1979 和 Martin 1997 分別代表兩種研究路徑。[7][8]

### DG2 — 暗物質是否為新粒子？

粒子暗物質路線以星系旋轉、引力透鏡、星系團和宇宙微波背景的引力證據為動機，搜尋 WIMP、軸子或暗部門候選。另一方指出觀測到的是引力效應，尚非暗物質粒子的非引力直接探測；模型仍須說明結構形成與重子回饋。Rubin、Ford 與 Thonnard 1980 的星系旋轉曲線支持額外質量分布，但不識別其微觀本質。[9]

### DG3 — 宇宙加速源自宇宙常數還是動態新物理？

宇宙常數 $\Lambda$ 提供簡潔基準模型，狀態方程為 $w=-1$。動態暗能量允許 $w$ 隨時間改變；修正引力則修改大尺度引力方程。Riess et al. 1998 和 Perlmutter et al. 1999 以 Ia 型超新星支持宇宙加速膨脹。[10] 觀測須區分真實偏離、參數簡併與系統誤差。

## 10 個探究問題與詳解（10Q）

### Q1. 對稱性如何組織粒子譜？

規範群指定場的表示，限制相互作用頂點。標準模型以 SU(3)$_C$ × SU(2)$_L$ × U(1)$_Y$ 描述強與電弱作用。[3]

希格斯真空態使 $W$、$Z$ 有質量，光子仍無質量。費米子質量取決於 Yukawa 耦合，故對稱性不會預測所有質量數值。

實作檢查時先列出場的量子數與允許頂點，再求振幅。這樣能判定反應是否相容，但不能直接得出其頻率。

### Q2. 實粒子與虛粒子如何區分？

實粒子是散射初態或末態的漸近態，滿足 $E^2=p^2c^2+m^2c^4$。虛粒子是內線傳播子，通常不滿足質殼條件。

在 $e^+e^-\to\mu^+\mu^-$ 中，可由虛光子或 $Z$ 交換。當質心能量接近 $Z$ 質量，傳播子接近共振，截面上升；計算須納入衰變寬度。

所以圖上的內線不是短命粒子的照片。它是振幅計算的數學成分。

### Q3. 標準模型為何成功但不完整？

它以量子場論描述強、弱和電磁作用，並成功預測多種粒子及高精度測量。ATLAS 和 CMS 於 2012 年報告約 125 GeV 的希格斯候選，支持電弱對稱破缺機制。[5]

最小標準模型沒有暗物質粒子，也不包含量子重力。中微子振盪顯示中微子質量非零，超出最初的最小無質量版本。[3]

不完整不表示某一擴充模型已獲證實。可用直接搜尋、精密測量和宇宙觀測分別限制新模型。

### Q4. 費曼圖如何成為截面？

先依初末態和守恆量列出允許圖。對每圖用費曼規則建立振幅 $\mathcal M$，對不可觀測的自旋與色作平均或總和。

截面來自 $|\mathcal M|^2$ 乘上通量及末態相空間。若末態有相同粒子，還須加入對稱因子。不同圖的振幅通常會干涉。

LHC 預測還要卷積部分子分布、加入高階 QCD 修正、強子化和探測器響應。樹階計算是起點而非完整模擬。

### Q5. 為何高能碰撞能探測短尺度？

de Broglie 關係給出 $\lambda\sim\hbar c/E$。取 $\hbar c=197.3$ MeV fm，$E=1$ TeV 時尺度約 $1.97\times10^{-4}$ fm。

短波長提高解析小尺度的能力，但不保證能產生新粒子。產生率還受可用碰撞能量、耦合、部分子分布和衰變分支比限制。

質子內部分子只攜帶質子動量的一部分，所以子碰撞能量通常低於質子對撞機的 $\sqrt{s}$。

### Q6. 如何用不變質量尋找共振？

由兩個末態四動量計算 $m_{12}^2=(p_1+p_2)^2$。若來自同一母粒子，重建質量可能在母粒子質量附近形成峰。

峰寬受到自然寬度、儀器解析度和輻射效應影響。背景選擇、重建效率及事件切割都會改變分布。

主張新粒子須檢驗背景假設、系統誤差與多重搜尋效應，並以其他資料驗證。單一峰本身不足以構成發現。

### Q7. 為什麼 $\Gamma/H$ 是退耦判準？

$\Gamma$ 是每粒子的典型反應率，$H^{-1}$ 是膨脹時間尺度。若 $\Gamma/H\gg1$，反應能在宇宙顯著膨脹前多次發生，族群維持接近熱平衡。

宇宙冷卻會降低密度和可用能量。當比值降至約 1 以下，反應跟不上膨脹，粒子可能凍結或退耦。

這只是量級判斷。精確殘留豐度須求解 Boltzmann 方程並納入有效自由度。[6]

### Q8. 中微子為何連結兩個領域？

中微子振盪測出非零質量平方差，代表味本徵態是質量態疊加，粒子理論必須加入質量和混合機制。[3]

早期宇宙中，中微子曾參與熱平衡。具質量中微子的自由流動會抑制小尺度結構，宇宙微波背景和星系分布可限制總質量。[6]

PDG 關係 $\Omega_\nu h^2=\sum m_\nu/(93.12\,\mathrm{eV})$ 假定標準熱史及適用質量範圍。更動假設會改變參數推論。[6]

### Q9. 質子對撞背景為何難以只靠提高能量解決？

質子由夸克和膠子組成，硬散射的子過程能量近似滿足 $\hat{s}=x_1x_2s$。$x_1,x_2$ 隨事件改變，因此單一質子質心能量不是子碰撞可用能量。

QCD 多噴流截面很大，許多事件能模仿新物理末態。分析須用控制區、資料驅動背景估算、模擬和系統檢查。

提高 $\sqrt{s}$ 擴大可達質量，但亮度、觸發效率和系統誤差也影響搜尋敏感度。

### Q10. 如何評估新物理發現主張？

先定義訊號假設、背景模型和統計檢定。報告能標校準、效率、系統不確定度和搜尋質量範圍；多重掃描會引入 look-elsewhere effect。

不同衰變道、獨立分析和新增資料可檢驗結果是否穩定。若效應只在單一選擇或單一背景模型出現，可信度會降低。

粒子物理常以約五個標準差作為發現慣例，但數字不能取代系統檢查和獨立確認。

## 5 個雙語深度研讀（5DD）

## 深入 1 — 電弱破缺如何產生粒子質量

The electroweak starting point is SU(2)$_L$ × U(1)$_Y$. 電弱理論從兩個規範群開始，光子和 $Z$ 並非最初互不相干的基本場。Higgs 雙重態取得真空期望值後，規範場組合成 $W^\pm$、$Z$ 和光子。未破缺的 $U(1)_{\rm EM}$ 對應無質量光子。[3]

$$M_W=\frac{gv}{2},\qquad M_Z=\frac{v}{2}\sqrt{g^2+g'^2},\qquad v=246.22\;\mathrm{GeV}.$$

實測質量還包含輻射修正。費米子質量由 Yukawa 耦合形成，耦合值各異且需實驗量度。希格斯機制說明質量來源，不解釋所有耦合為何取特定數值。

## 深入 2 — 從拉格朗日量到可測振幅

A diagram becomes a calculation only after its rules are specified. 費曼圖須附上外線態、傳播子、頂點因子和積分測度，才能組成振幅。QED 電子—光子頂點含 $-ie\gamma^\mu$，並在每頂點守恆四動量與電荷。

$$\mathcal M=\sum_i\mathcal M_i,\qquad P\propto|\mathcal M|^2.$$

不同圖先相干相加，然後才取平方，因此會有干涉項。樹階是最低微擾階；高精度預測須計入圈圖和重整化。Peskin 與 Schroeder 1995 提供系統量子場論處理。[4]

## 深入 3 — 探測器如何把衝突轉為物理結果

A detector records tracks, timing and deposited energy. 探測器不直接記錄「一個希格斯」，而是記錄徑跡和量能器訊號。重建演算法將資訊轉成粒子候選，再以控制樣本校準能量、效率和背景。

$$N=\mathcal L_{\rm int}\sigma\mathcal B\epsilon.$$

高計數下 $S/\sqrt B$ 可作粗略估算，但正式結果需使用包含 nuisance parameters 的似然。ATLAS 和 CMS 2012 年的希格斯證據結合多個衰變道與統計分析。[5]

## 深入 4 — 熱宇宙的粒子豐度演化

The early Universe expands while its temperature falls. 早期宇宙的尺度因子 $a(t)$ 增長，輻射溫度大致隨 $a^{-1}$ 下降。粒子豐度同時受碰撞、衰變和膨脹稀釋控制。

$$\dot n+3Hn=-\langle\sigma v\rangle(n^2-n_{\rm eq}^2).$$

左側的 $3Hn$ 是膨脹稀釋項，右側描述湮滅和逆反應。反應率不足時，粒子豐度離開平衡值。熱遺跡模型依賴質量、截面和熱史；單一關係式不會識別暗物質種類。[6]

## 深入 5 — 標準模型與宇宙學共同檢驗微觀物理

The Standard Model is successful and incomplete. 標準模型描述強、弱和電磁作用，但最小版本未提供暗物質粒子，也未把量子重力納入同一框架；中微子非零質量要求擴充粒子內容。[3]

粒子實驗限制單次反應，宇宙學則檢驗微觀作用長期累積的效果。中微子質量會影響結構形成，暗物質候選的早期熱史則決定其殘留丰度。[6]

跨尺度推論須同時列明宇宙背景、初始條件、粒子熱史和探測器模型。這些假設決定不同觀測限制能否直接比較。

## 10 個 worked solutions（10SL）

以下每段程式可各自以 `python3` 執行，只使用標準函式庫。計算是明確列出的物理量之數值核對，不替代完整場論分析。

### SL1 — 靜止電子正電子湮滅

**題目 / Problem.** 靜止 $e^+e^-$ 產生兩個反向光子。$m_ec^2=0.510999$ MeV，求每個光子能量。

**解答 / Solution.** 初態總能量為 $2m_ec^2$，總動量為零。末態對稱且反向，因此每個光子能量為 $0.510999$ MeV。

```python
me_c2_MeV = 0.510999
E_gamma_MeV = (2 * me_c2_MeV) / 2
print(f"each photon = {E_gamma_MeV:.6f} MeV")
```

### SL2 — 1 TeV 的約化波長尺度

使用 $\hbar c=197.3269804$ MeV fm，計算 $\hbar c/E$。將 1 TeV 換為 $10^6$ MeV，結果約 $1.97\times10^{-4}$ fm。這是尺度估算，不保證實際碰撞解析度。

```python
hbar_c_MeV_fm = 197.3269804
energy_MeV = 1.0e6
length_fm = hbar_c_MeV_fm / energy_MeV
print(f"scale = {length_fm:.3e} fm")
```

### SL3 — 檢查 $\pi^+\to\mu^+\nu_\mu$ 電荷

初態電荷為 $+1$。末態 $+1+0=+1$，符合電荷守恆。此檢查未處理角動量或衰變率。

```python
initial = 1
final = 1 + 0
print("charge conserved:", initial == final)
```

### SL4 — 背對背雙光子質量

兩光子各 62.5 GeV，夾角 $\pi$。由 $m^2=2E_1E_2(1-\cos\theta)$ 得 $m=125$ GeV。真實質量解析度還受能量和角度解析度影響。

```python
import math
E1, E2, theta = 62.5, 62.5, math.pi
m2 = 2 * E1 * E2 * (1 - math.cos(theta))
print(f"m_gg = {math.sqrt(m2):.1f} GeV")
```

### SL5 — 預期事件數

取 $\mathcal L=100$ fb$^{-1}$、$\sigma=2$ fb、$\mathcal B=0.5$ 和 $\epsilon=0.2$。則 $N=20$，單位相消。這是期望值而非實際計數。

```python
lumi, sigma, branching, efficiency = 100.0, 2.0, 0.5, 0.2
expected = lumi * sigma * branching * efficiency
print(f"expected events = {expected:.1f}")
```

### SL6 — 衰變寬度換算壽命

以 $\tau=\hbar/\Gamma$，$\hbar=6.582119569\times10^{-25}$ GeV s、$\Gamma=2$ GeV，得到 $3.29\times10^{-25}$ s。寬度愈大，壽命愈短。

```python
hbar_GeV_s = 6.582119569e-25
width_GeV = 2.0
print(f"lifetime = {hbar_GeV_s / width_GeV:.3e} s")
```

### SL7 — 部分子質心能量

質子對撞能量為 13 TeV，$x_1=0.2$、$x_2=0.1$。以 $\sqrt{\hat s}=\sqrt{x_1x_2}\sqrt s$ 得 1.84 TeV。

```python
import math
x1, x2, sqrt_s_TeV = 0.2, 0.1, 13.0
print(f"sqrt(shat) = {math.sqrt(x1*x2)*sqrt_s_TeV:.3f} TeV")
```

### SL8 — 反應與膨脹速率比較

若 $\Gamma=3.0\times10^{-2}$ s$^{-1}$、$H=1.0\times10^{-2}$ s$^{-1}$，則 $\Gamma/H=3$，反應仍可能維持近似平衡。精確退耦需解 Boltzmann 方程。

```python
gamma, hubble = 3.0e-2, 1.0e-2
ratio = gamma / hubble
print(f"Gamma/H = {ratio:.1f}; near equilibrium = {ratio > 1}")
```

### SL9 — 中微子密度參數

對質量總和 $0.12$ eV，按 PDG 標準關係計算 $\Omega_\nu h^2=0.12/93.12\simeq1.29\times10^{-3}$。此式使用標準熱史和指定質量範圍。[6]

```python
sum_mnu_eV = 0.12
omega_nu_h2 = sum_mnu_eV / 93.12
print(f"Omega_nu h^2 = {omega_nu_h2:.3e}")
```

### SL10 — 背景統計波動估算

$B=100$、$S=20$ 時，粗略 $S/\sqrt B=2$。此估算假定高統計且背景已知；不能當作發現顯著度。

```python
import math
background, signal = 100.0, 20.0
print(f"rough S/sqrt(B) = {signal/math.sqrt(background):.1f}")
```

## 課程專屬階梯練習：由量子數到宇宙觀測

以下練習依序從守恆量、振幅、實驗推論走到宇宙熱史。每個項目都能用本講義方程或指定資料完成，並可作為十題詳解的延伸作業。

1. 寫出電子、正電子和光子的電荷，檢查湮滅反應的電荷守恆。
2. 對 $e^+e^-\to\mu^+\mu^-$ 標出初末態，分清外線與內線。
3. 說明虛光子傳播子為何不必滿足實粒子的質殼條件。
4. 以電荷和四動量守恆檢查 $\pi^+\to\mu^+\nu_\mu$。
5. 由 SU(3)$_C$ × SU(2)$_L$ × U(1)$_Y$ 指認標準模型三個規範因子。
6. 說明 Higgs 真空期望值如何令 $W$ 和 $Z$ 質量不為零。
7. 用未破缺 $U(1)_{\rm EM}$ 解釋光子為何保持無質量。
8. 比較規範玻色子與 Higgs 玻色子的自旋。
9. 用 $M_W=gv/2$ 檢查式中 $g$、$v$ 和質量的量綱。
10. 說明 Yukawa 耦合如何進入費米子質量項。
11. 由費曼規則判斷增加一個 QED 頂點會如何改變耦合階數。
12. 解釋為何不可區分圖必須先相加振幅再取平方。
13. 從 $|\mathcal M|^2$ 指出干涉項的來源。
14. 說明樹階計算與圈圖修正的差異。
15. 列出將振幅轉為截面所需的通量和相空間因素。
16. 由四動量內積推導兩光子不變質量公式。
17. 對背對背等能光子計算雙光子質量。
18. 說明探測器能量解析度如何展寬重建峰。
19. 以 $N=\mathcal L_{\rm int}\sigma\mathcal B\epsilon$ 計算預期訊號數。
20. 解釋積分亮度和截面的單位如何相消成事件數。
21. 指出控制區域如何約束背景模型。
22. 說明系統誤差為何要在似然中作為 nuisance parameters 處理。
23. 以 $\hat s=x_1x_2s$ 計算質子內部分子的子碰撞能量。
24. 解釋部分子分布如何限制高質量搜尋事件率。
25. 比較反應率 $\Gamma$ 與膨脹率 $H$ 的物理意義。
26. 說明 $\Gamma/H\gg1$ 對熱平衡的含義。
27. 說明 $\Gamma/H\ll1$ 為何表示反應無法追上膨脹。
28. 從 Boltzmann 方程辨認膨脹稀釋項和碰撞項。
29. 以 PDG 中微子關係計算指定質量總和對 $\Omega_\nu h^2$ 的貢獻。
30. 比較對撞機、宇宙微波背景和大尺度結構對粒子模型的互補限制。

## 五個課程專屬 Mermaid 圖（5MR）

### 圖 1 — 標準模型粒子分類

```mermaid
classDiagram
    class Fermion {
      +spin 1/2
      +matter field
    }
    class Quark {
      +six flavours
      +colour charge
    }
    class Lepton {
      +charged and neutral species
      +no colour charge
    }
    class GaugeBoson {
      +spin 1
      +mediates gauge force
    }
    class Higgs {
      +spin 0
      +mass about 125 GeV
    }
    Fermion <|-- Quark
    Fermion <|-- Lepton
    GaugeBoson ..> Quark : gluon couples to colour
    GaugeBoson ..> Lepton : photon and weak bosons
    Higgs ..> Fermion : Yukawa coupling
```

### 圖 2 — 電弱真空與規範玻色子

```mermaid
stateDiagram-v2
    [*] --> Symmetric: SU(2)L x U(1)Y
    Symmetric --> HiggsVacuum: v = 246.22 GeV
    HiggsVacuum --> Wpair: charged bosons acquire mass
    HiggsVacuum --> Zboson: neutral massive combination
    HiggsVacuum --> Photon: unbroken U(1)EM
    Wpair --> ChargedCurrent: weak transitions
    Zboson --> NeutralCurrent: neutral weak interaction
    Photon --> QED: massless electromagnetic field
```

### 圖 3 — 希格斯雙光子搜尋分析流程

```mermaid
flowchart TD
    A[13 TeV proton collisions] --> B[Trigger and select photon candidates]
    B --> C[Calibrate photon energy and direction]
    C --> D[Reconstruct four-vectors p1 and p2]
    D --> E[Calculate diphoton invariant mass m_gg]
    E --> F[Define signal and control regions]
    F --> G[Fit background and resonance near 125 GeV]
    G --> H[Cross-check systematics and other channels]
```

### 圖 4 — 粒子反應與宇宙退耦

```mermaid
graph LR
    A[Expansion: scale factor a grows] --> B[Temperature T falls]
    B --> C[Compare interaction rate Gamma with H]
    C -->|Gamma much greater than H| D[Equilibrium: n approaches n_eq]
    C -->|Gamma about H| E[Freeze-out: solve Boltzmann equation]
    C -->|Gamma much less than H| F[Decoupled species]
    E --> G[Relic abundance depends on mass and cross-section]
    F --> H[CMB and structure formation constraints]
```

### 圖 5 — LHC 質子碰撞的推論序列

```mermaid
sequenceDiagram
    participant B as Proton beams
    participant P as Partons x1 and x2
    participant H as Hard interaction
    participant D as Detector
    participant A as Analysis
    B->>P: collide at sqrt(s) = 13 TeV
    P->>H: sqrt(shat) = sqrt(x1 x2 s)
    H->>D: particles decay and shower
    D->>A: tracks and calorimeter deposits
    A->>A: calibrate, reconstruct and estimate background
    A-->>B: infer cross-section using luminosity and efficiency
```

## 參考閱讀

先讀 Griffiths 建立基本粒子與反應概念，再用 Peskin–Schroeder 理解量子場論振幅，最後以 PDG 查閱標準模型和宇宙參數。[3][4][6][11] 下列來源分別支援課程範圍、實驗事實與理論論述。

## References

[1]: https://physics.hkust.edu.hk/phys-4055-particle-physics-and-universe "HKUST PHYS 4055 course page"
[2]: https://prog-crs.hkust.edu.hk/ugcourse/2026-27/PHYS "HKUST 2026–27 Physics course catalog"
[3]: https://pdg.lbl.gov/2024/reviews/rpp2024-rev-standard-model.pdf "Particle Data Group 2024 Review: Standard Model"
[4]: https://www.cambridge.org/highereducation/books/an-introduction-to-quantum-field-theory/3E14A4B7B31D5A4F422A4E1E4D7BA5A9 "Peskin and Schroeder, An Introduction to Quantum Field Theory"
[5]: https://home.cern/news/press-release/physics/cern-experiments-observe-particle-consistent-long-sought-higgs-boson "CERN announcement of the Higgs-like particle"
[6]: https://pdg.lbl.gov/2024/reviews/rpp2024-rev-cosmological-parameters.pdf "Particle Data Group 2024 Review: Cosmological Parameters"
[7]: https://doi.org/10.1103/PhysRev.177.691 "Weinberg 1979, Phenomenological Lagrangians"
[8]: https://arxiv.org/abs/hep-ph/9709356 "Martin 1997, A Supersymmetry Primer"
[9]: https://doi.org/10.1086/158165 "Rubin, Ford, and Thonnard 1980, galaxy rotation curves"
[10]: https://doi.org/10.1086/300499 "Riess et al. 1998, accelerating universe evidence"
[11]: https://www.cambridge.org/highereducation/books/introduction-to-elementary-particles/683D1AB4EE84EA4CDAF033E2C1B4C9D7 "Griffiths, Introduction to Elementary Particles"
