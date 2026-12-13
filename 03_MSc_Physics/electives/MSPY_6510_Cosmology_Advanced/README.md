# MSPY 6510 — Advanced Cosmology 高等宇宙學

> MSc Physics Elective｜HKUST MSPY 6510｜Early universe, inflation, CMB, dark matter, dark energy, structure formation
> 早期宇宙、暴脹、宇宙微波背景、暗物質、暗能量與結構形成｜中英對照深度自學檔案

本課的主線不是背誦 $\Lambda$CDM 參數，而是學會一條可檢驗的推理鏈：對稱性決定度規，度規與能動量決定膨脹史，膨脹史決定熱歷史與擾動增長，擾動再留下 CMB、各向異性、重子聲學振盪與星系分佈等化石證據。The discipline is therefore both geometric and statistical: one universe, many correlated observables, and a small parameter set that must survive all of them simultaneously.

學習時要分清三層語言。第一層是背景宇宙學 background cosmology，只談尺度因子 $a(t)$ 與平均密度；第二層是線性擾動 linear perturbations，談 $\delta=\delta\rho/\rho$ 如何增長或振盪；第三層是非線性結構與觀測系統誤差，談暈模型、偏差與巡天選擇效應。混淆三層，是理解 $H_0$ 與 $S_8$ 張力時最常見的錯誤。

---

## 核心心智模型

### 核心心智模型 1：對稱性先於動力學 Symmetry before dynamics

均勻與各向同性不是方便假設，而是把宇宙在最大尺度上壓縮成一個自由度 $a(t)$ 的物理陳述。Friedmann 1922 與 Robertson 1935、Walker 1936 的 FRW 度規寫成：

$$ds^2=-dt^2+a(t)^2\left[\frac{dr^2}{1-kr^2}+r^2(d\theta^2+\sin^2\theta\,d\phi^2)\right]$$

其中 $k=0,\pm1$ 分別代表平坦、閉合與開放空間。中文理解：星系不是在靜止舞台上向外飛，而是共動坐標近似不變、物理距離被 $a(t)$ 拉長。Hubble 1929 的紅移—距離關係因此是度規膨脹的低紅移近似，而非普通多普勒效應的全部故事。

這個模型的可證偽點很清楚：若大尺度各向同性嚴重破壞，CMB 溫度圖、星系計數與距離—紅移關係會在不同方向給出互相矛盾的膨脹率。現有數據支持 FRW 作為背景，但不證明它在暴脹前或奇點附近仍成立。

### 核心心智模型 2：膨脹史由狀態方程記帳 Expansion as bookkeeping

每種成分以 $w=p/\rho$ 標籤。輻射 $w=1/3$、冷物質 $w\simeq0$、宇宙常數 $w=-1$。能量守恆給出 $\rho\propto a^{-3(1+w)}$，所以輻射稀釋最快，物質其次，$\Lambda$ 不稀釋。宇宙史的先後次序，本質上是不同稀釋率的競賽。

$$H^2=\frac{8\pi G}{3}\rho-\frac{k}{a^2}+\frac{\Lambda}{3},\qquad \dot\rho+3H(\rho+p)=0$$

第一式是約束方程，第二式是熱力學記帳；兩者加上狀態方程便決定 $a(t)$。輻射主導時 $a\propto t^{1/2}$，物質主導時 $a\propto t^{2/3}$，$\Lambda$ 主導時趨向 $a\propto e^{Ht}$。學生應能由 $w$ 反推時代，而非只記結論。

### 核心心智模型 3：暴脹把量子漲落拉成經典種子 Inflation stretches quantum seeds

Guth 1981 提出暴脹，Starobinsky 1980 與 Linde 1982 發展慢滾圖像。近似指數膨脹使共動哈伯半徑 $(aH)^{-1}$ 縮小，原本在因果接觸內的小區域被拉到整個可觀測宇宙，從而處理視界、平坦與磁單極子問題。所需 e-fold 數典型為 $N\sim50$–$60$，但精確值依再加熱歷史而定。

更重要的是，暴脹場的量子漲落被拉出哈伯半徑後近似凍結，成為近尺度不變的曲率擾動。今日星系與 CMB 熱斑因此可追溯到極早期真空漲落；這是宇宙學最驚人的尺度跨越：微觀量子不確定性變成百萬秒差距結構的種子。

### 核心心智模型 4：CMB 是聲學物理的化石 CMB as acoustic fossil

重組前，光子與重子耦合為光子—重子流體；引力把流體拉入勢阱，輻射壓把它推出，於是形成聲學振盪。約 $z\simeq1100$、$T\simeq3000$ K 時電子與質子複合，光子退耦，振盪相位被印在溫度各向異性 $\Delta T/T\sim10^{-5}$ 上。

峰的位置測量聲視界與角直徑距離，峰高比例測量重子與冷暗物質密度，阻尼尾測量擴散尺度與 $n_s$，低 $\ell$ 平台保留 Sachs-Wolfe 效應。Planck 2020 的六參數擬合不是「看圖猜數」，而是玻爾茲曼方程把每個參數的指紋分開。

### 核心心智模型 5：暗部門以引力效應被認識 The dark sector is known gravitationally

暗物質證據來自星系旋轉曲線、星系團動力學、引力透鏡、子彈星系團中質量與重子分離，以及 CMB 要求 $\Omega_{\rm DM}\approx0.27$。暗能量證據來自 Ia 型超新星距離、BAO、CMB 與結構增長共同要求晚期加速，$\Omega_\Lambda\approx0.69$、$w\approx-1$。

心智模型要保留謙遜：我們對暗部門的「成分表」很精確，對其微觀身份卻幾乎無知。$\Lambda$CDM 是極成功的有效理論，不等於終極理論；張力可能來自系統誤差，也可能是新物理入口。

```mermaid
flowchart LR
    A[對稱性 Symmetry] --> B[FRW 度規 Metric]
    B --> C[膨脹史 Expansion history]
    C --> D[熱歷史 Thermal history]
    D --> E[擾動 Perturbations]
    E --> F[CMB 與 BAO]
    E --> G[星系與透鏡 LSS]
    F --> H[參數推斷 Inference]
    G --> H
    H --> I{一致? Consistent?}
    I -->|否 No| J[系統誤差或新物理]
    I -->|是 Yes| K[LambdaCDM 有效模型]
```

---

## 根本分歧

### 根本分歧 1：單場慢滾是否足夠 Single-field slow-roll versus alternatives

單場慢滾以一個勢 $V(\phi)$ 預測 $n_s$ 與張量標量比 $r$，並滿足一致性關係 $r=-8n_t$。Starobinsky $R^2$ 與 Higgs 暴脹預測 $r\approx0.003$；簡單 $\phi^2$ 混沌暴脹給 $r\approx0.13$，已被 $r<0.06$ 的限制強烈壓制。觀測 $n_s=0.965\pm0.004$ 支持慢滾偏離精確尺度不變。

多場、混合、自然暴脹與軸子單值模型可產生譜特徵、非高斯性或等曲率擾動，自由度更高、預測更弱。分歧核心不是「暴脹有沒有發生」的一句口號，而是數據能否選出微觀機制。原初 B 模、非高斯性 $f_{\rm NL}$ 與譜跑動將是裁決工具。

| 路線 Approach | 典型預測 Prediction | 主要風險 Risk |
|---|---|---|
| 單場慢滾 Single-field | 平滑譜、$r=16\epsilon$ | 勢的起源未明 |
| 多場 Multi-field | 特徵、等曲率、非高斯 | 參數過多 |
| 替代早期宇宙 Alternatives | 不同 $n_s,r$ 關係 | 難同時解視界與擾動 |

### 根本分歧 2：暗物質是粒子、場，還是引力修正 Dark matter identity

WIMP 熱凍結給出「奇蹟」：弱尺度湮滅截面 $\langle\sigma v\rangle\approx3\times10^{-26}\ {\rm cm^3\,s^{-1}}$ 自然留下 $\Omega_\chi h^2\approx0.12$。但 LHC 未見超對稱粒子，直接探測如 XENON、LUX、PandaX 把自旋無關截面壓到約 $10^{-46}$–$10^{-47}\ {\rm cm^2}$ 量級，簡單 WIMP 空間被擠壓。

軸子質量可低至 $10^{-6}$ eV 量級，以失準機制產生冷暗物質；keV 惰性中微子屬溫暗物質，會抑制小尺度結構；原初黑洞在 $10^{-16}$–$10^{2}M_\odot$ 的部分窗口仍受微透鏡與吸積限制；模糊暗物質 $m\sim10^{-22}$ eV 則在星系尺度呈現波動行為。修正引力要在星系、星系團、CMB 與透鏡四個尺度同時成功，難度遠高於解釋單條旋轉曲線。

### 根本分歧 3：$\Lambda$、動力學暗能量與張力 Lambda versus dynamics and tensions

宇宙常數只有一個數，卻擬合絕大多數數據；問題是其能量密度 $\rho_\Lambda\approx10^{-47}\ {\rm GeV^4}$ 遠小於量子場論朴素估計，且與物質密度今日同量級的巧合未解。精質 quintessence 給 $w>-1$，幻影 phantom 給 $w<-1$ 並帶來未來奇點與不穩定性，quintom 讓 $w$ 穿越 $-1$ 但需精細調節。

$H_0$ 張力把分歧量化：SH0ES 本地距離階梯約 $73.2\pm1.3$ km s$^{-1}$ Mpc$^{-1}$，Planck CMB 推斷 $67.4\pm0.5$，差異約 $5\sigma$。$S_8$ 方面 Planck 的 $\sigma_8\approx0.81$ 高於 KiDS 等弱透鏡約 $0.76$，約 $3\sigma$。早期暗能量可提高 CMB 推斷的 $H_0$，卻可能惡化 $S_8$；這說明「解一個張力」必須接受全數據集審判。

```mermaid
graph TD
    A[根本分歧 Disagreements] --> B[暴脹機制 Inflation]
    A --> C[暗物質身份 Dark matter]
    A --> D[暗能量本質 Dark energy]
    B --> B1[n_s 與 r]
    B --> B2[非高斯性 fNL]
    C --> C1[WIMP 與軸子]
    C --> C2[原初黑洞與溫暗物質]
    D --> D1[w 等於 -1?]
    D --> D2[H0 與 S8 張力]
```

---

## 深度理解：10 問

1. 如何由愛因斯坦方程與 FRW 度規導出 Friedmann 方程，並解釋曲率項的符號？
2. 平坦問題為何要求早期 $|\Omega-1|$ 極小？暴脹如何逆轉其增長？
3. 視界問題的定量版本是甚麼？共動哈伯半徑在暴脹與輻射時代如何變化？
4. 慢滾參數 $\epsilon,\eta$ 如何決定 $n_s$、$r$ 與暴脹能量尺度？
5. CMB 聲學峰的位置與高度分別測量哪些參數？Sachs-Wolfe 平台為何在低 $\ell$？
6. $\Lambda$CDM 六參數為何足以擬合 CMB、BAO 與超新星？簡併方向在哪裏？
7. 中微子退耦為何給出 $T_\nu=(4/11)^{1/3}T_\gamma$ 與 $N_{\rm eff}\approx3.046$？
8. BAO 如何成為標準尺？它測量的是 $H(z)$、角直徑距離，還是兩者？
9. $H_0$ 張力可能來自早期宇宙、晚期宇宙，還是距離階梯系統誤差？如何分辨？
10. 若未來測得 $r=0.01$，對暴脹勢、能量尺度與量子引力有甚麼含義？

---

## Deep Dive 1：宇宙學基礎 Cosmological foundations

FRW 度規的共動距離、光度距離與角直徑距離不可混用。紅移由 $1+z=a_0/a_e$ 定義；光子能量紅移與到達率時間膨脹各貢獻一個 $(1+z)^{-1}$，故光度距離含 $(1+z)$ 因子。角直徑距離在高紅移可非單調，這是膨脹宇宙幾何的直接後果。

臨界密度 $\rho_c=3H^2/(8\pi G)\approx10^{-29}\ {\rm g\,cm^{-3}}$ 只是今日哈伯率定義的標尺。$\Omega_i=\rho_i/\rho_c$ 的總和與曲率相連：$\Omega_{\rm tot}-1=k/(aH)^2$。Planck 給出空間近乎平坦，$|\Omega_k|$ 在千分之幾量級；這不證明 $k$ 精確為零，只限制曲率半徑遠大於哈伯尺度。

加速方程揭示壓力也產生引力：

$$\frac{\ddot a}{a}=-\frac{4\pi G}{3}(\rho+3p)+\frac{\Lambda}{3}$$

所以負壓不是反引力魔法，而是廣義相對論中能動量張量的必然結果。當 $w<-1/3$ 且該成分主導，膨脹加速。中文要點：宇宙學常數可寫成幾何項 $\Lambda g_{\mu\nu}$，也可寫成 $w=-1$ 流體；兩者在背景層面等價，微觀解釋完全不同。

熱歷史由溫度—時間關係串連。輻射時代 $H\sim T^2/M_{\rm Pl}$，弱作用退耦在 MeV、核合成在約 $0.1$ MeV、重組在 $0.3$ eV。每一事件都留下豐度或譜形證據，宇宙學因此是可由實驗室核物理校準的歷史科學。

```mermaid
timeline
    title 宇宙史 Cosmic history
    暴脹 Inflation : 指數膨脹與擾動種子
    再加熱 Reheating : 暴脹能量轉為輻射
    核合成 BBN : 輕元素豐度
    重組 Recombination : CMB 釋放 z 約 1100
    再電離 Reionization : 首批恆星與類星體
    暗能量主導 Lambda era : 晚期加速
```

## Deep Dive 2：暴脹 Inflation

慢滾條件要求勢平坦且曲率小：

$$\epsilon=\frac{M_{\rm Pl}^2}{2}\left(\frac{V'}{V}\right)^2\ll1,\qquad \eta=M_{\rm Pl}^2\frac{V''}{V},\quad |\eta|\ll1$$

e-fold 數 $N=\int Hdt\simeq\int V/(M_{\rm Pl}^2V')\,d\phi$。$N$ 不是普適常數：再加熱溫度與狀態方程改變可觀測模式離開哈伯半徑的時間，故同一模型在不同再加熱假設下預測的 $n_s,r$ 會沿軌跡移動。

標量與張量功率譜為：

$$\mathcal P_{\mathcal R}=\frac{H^2}{8\pi^2M_{\rm Pl}^2\epsilon},\qquad \mathcal P_t=\frac{2H^2}{\pi^2M_{\rm Pl}^2},\qquad r=16\epsilon$$

觀測振幅 $A_s\approx2.1\times10^{-9}$ 把 $H^2/\epsilon$ 固定；$r$ 再把 $H$ 本身固定。$V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV 說明原初引力波探測實際上在測量大統一尺度的膨脹率。Lyth 界限進一步把 $r$ 與場位移 $\Delta\phi$ 連起，觸及有效場論的量子引力修正問題。

暴脹結束後再加熱把真空能轉成粒子浴；若耦合太弱，宇宙會太冷而無法核合成，若產生過多重粒子或拓撲缺陷，又會破壞豐度。暴脹理論的完整性因此包括退出與再加熱，而非只有指數膨脹一段。

## Deep Dive 3：CMB 物理 CMB physics

溫度各向異性展開為球諧係數 $a_{\ell m}$，角功率譜 $C_\ell=\langle|a_{\ell m}|^2\rangle$。第一聲學峰在 $\ell\sim220$，對應聲視界 $r_s\approx145$ Mpc 投影到最後散射面。峰間距主要測量幾何，奇偶峰高比測量重子負載，第三峰高度對冷暗物質密度敏感。

Sachs-Wolfe 效應可寫成 $\Delta T/T\simeq\Phi/3$ 加上積分項；光子爬出勢阱損失能量，但產生它的時鐘變慢部分抵消，淨因子是 $1/3$ 而非 $1$。晚期 $\Lambda$ 使勢阱衰減，產生積分 Sachs-Wolfe 效應，聯繫 CMB 與大尺度結構交叉相關。

Silk 阻尼來自光子在重組前隨機行走抹平小尺度擾動，給出 $\ell>1000$ 的指數下降。偏振 E 模由四極各向異性散射產生，B 模則可來自原初引力波或透鏡把 E 模扭曲；分離兩者需要去透鏡 delensing。CMB 科學的前沿已從溫度峰轉向偏振、透鏡重建與前景分離。

| Planck 2020 參數 Parameter | 數值 Value | 物理意義 Meaning |
|---|---:|---|
| $H_0$ | $67.4\pm0.5$ km s$^{-1}$ Mpc$^{-1}$ | 今日膨脹率推斷 |
| $\Omega_b h^2$ | $0.0224\pm0.0001$ | 重子密度 |
| $\Omega_c h^2$ | $0.120\pm0.001$ | 冷暗物質密度 |
| $n_s$ | $0.965\pm0.004$ | 原初譜傾斜 |
| $\tau$ | $0.054\pm0.007$ | 再電離光深 |
| $10^9A_s$ | $2.10\pm0.03$ | 擾動振幅 |

```mermaid
flowchart TD
    A[原初擾動 Primordial] --> B[光子重子流體 Photon-baryon fluid]
    B --> C[聲學振盪 Acoustic oscillations]
    C --> D[重組 Recombination]
    D --> E[溫度峰 Temperature peaks]
    D --> F[E 模偏振 Polarization]
    E --> G[幾何與密度 Geometry and densities]
    F --> H[再電離與引力波 Reionization and tensors]
```

## Deep Dive 4：暗物質 Dark matter

旋轉曲線平坦意味 $v^2=GM(<r)/r$ 近似常數，故 $M(<r)\propto r$，遠超可見盤的質量分佈。星系團的 X 射線溫度、星系速度彌散與透鏡質量給出一致的質量—光度比。子彈星系團中，透鏡質量峰與發出 X 射線的熱氣體分離，強烈反駁「質量只是未見重子」的簡單圖像。

熱 WIMP 的遺跡密度由玻爾茲曼方程決定：膨脹率追上湮滅率 $n\langle\sigma v\rangle$ 時凍結。公式 $\Omega_\chi h^2\approx3\times10^{-27}/\langle\sigma v\rangle$（單位 ${\rm cm^3\,s^{-1}}$）顯示截面越大、遺跡越少。直接探測測量的是核反衝截面，與湮滅截面相關但不相同，模型依賴性不可忽略。

小尺度結構是冷、溫、模糊暗物質的戰場。冷暗物質預測大量子暈與尖銳中心密度；觀測的矮星系計數、核心—尖點與太大大問題可能由重子反饋解釋，也可能指向自相互作用或波動暗物質。判別需要同時模擬重子物理，否則會把天體物理誤認為粒子物理。

```mermaid
graph LR
    A[暗物質證據 Evidence] --> B[旋轉曲線 Rotation]
    A --> C[星系團與透鏡 Clusters and lensing]
    A --> D[CMB 峰高 CMB peaks]
    A --> E[結構增長 Growth]
    B --> F[非重子 Non-baryonic]
    C --> F
    D --> F
    E --> F
    F --> G[WIMP / 軸子 / PBH / 其他]
```

## Deep Dive 5：暗能量、BAO 與張力 Dark energy, BAO and tensions

BAO 是聲視界在星系相關函數留下的峰，尺度約 $150$ Mpc。橫向 BAO 測量角直徑距離，徑向 BAO 測量 $H(z)$；兩者結合打破 $\Omega_m$ 與 $w$ 的簡併。超新星給相對光度距離，CMB 給高紅移錨點，BAO 在中間紅移把膨脹史縫合。

增長率 $f=d\ln\delta/d\ln a\approx\Omega_m(z)^{0.55}$ 把背景與擾動分開。修正引力可保持相同 $H(z)$ 卻改變增長；紅移空間畸變與弱透鏡因此是檢驗廣義相對論的宇宙學實驗室。$S_8=\sigma_8\sqrt{\Omega_m/0.3}$ 正是為壓縮透鏡簡併而設計的組合。

$H_0$ 張力的可能解分三類：本地距離階梯系統誤差、晚期新物理改變低紅移距離、早期新物理縮小聲視界。第三類最受關注，因為 CMB 測量的是 $\theta_s=r_s/D_A$；若早期暗能量令 $r_s$ 變小，推斷的 $H_0$ 便上升。代價是可能改變物質密度與增長，必須面對 BAO 與透鏡數據。

科學態度上，$5\sigma$ 不是自動宣佈新物理；它表示在既定誤差模型下不一致。宇宙學的成熟，正在於把系統誤差、盲分析與跨探針一致性當作物理本身的一部分。

```mermaid
flowchart LR
    A[CMB 聲視界 Sound horizon] --> D[距離階梯 Distance ladder]
    B[BAO 標準尺 Standard ruler] --> D
    C[超新星 Supernovae] --> D
    D --> E[H0 推斷 Inference]
    E --> F{本地與早期一致?}
    F -->|否| G[早期暗能量或系統誤差]
    F -->|是| H[LambdaCDM 通過檢驗]
```

---

## 詳解 1：Friedmann 方程推導

把 FRW 度規代入愛因斯坦方程 $G_{\mu\nu}=8\pi GT_{\mu\nu}$，完美流體 $T^\mu{}_\nu={\rm diag}(-\rho,p,p,p)$。時間—時間分量給 $H^2=(8\pi G/3)\rho-k/a^2$；空間分量給加速方程。曲率項像有效能量密度 $\rho_k\propto a^{-2}$，正曲率 $k=+1$ 減少膨脹率，負曲率增加。中文檢查：量綱上 $H^2$ 與 $G\rho$ 同為時間$^{-2}$，$k/a^2$ 亦然（取 $c=1$）。

## 詳解 2：平坦問題

由 $\Omega-1=k/(aH)^2$，物質時代 $aH\propto a^{-1/2}$，故 $|\Omega-1|\propto a$ 增長；輻射時代增長更快。今日 $|\Omega-1|$ 至多千分之幾，倒推到普朗克時期需約 $10^{-60}$ 量級的初始精細調節。暴脹時 $H$ 近常數、$a$ 指數增長，$|\Omega-1|\propto e^{-2N}$ 被壓低，平坦成為吸引子而非巧合。

## 詳解 3：視界問題

標準熱大爆炸中，最後散射面上相隔大角度的區域在重組時並無因果接觸，溫度卻相同至 $10^{-5}$。暴脹使共動哈伯半徑 $(aH)^{-1}$ 縮小：今日可觀測宇宙來自暴脹前一個已熱平衡的小斑塊。暴脹後 $(aH)^{-1}$ 重新增長，模式依序重入哈伯半徑。關鍵量不是物理哈伯半徑 $H^{-1}$，而是共動版本。

## 詳解 4：慢滾譜

曲率擾動在哈伯穿越時 $\mathcal P_{\mathcal R}=H^2/(8\pi^2M_{\rm Pl}^2\epsilon)$。對 $\ln k$ 微分並用 $d\ln k\simeq Hdt$，得原文採用的 $n_s-1=6\epsilon-2\eta$ 約定形式（符號依 $\eta$ 定義，須在計算前聲明）。$n_s=0.965$ 表示大尺度功率略高。$r=16\epsilon$ 把張量振幅與慢滾速度直接相連。

## 詳解 5：CMB 峰與 Sachs-Wolfe

低 $\ell$ 由原初勢的 Sachs-Wolfe 效應主導，形成平台；中 $\ell$ 的峰是重組瞬間聲學振盪的相位快照；高 $\ell$ 被 Silk 擴散阻尼。第一峰 $\ell\sim220$ 給出聲視界角尺度，峰高奇偶差給重子密度，整體振幅與 $\tau$ 簡併。偏振可打破簡併，因為再電離在低 $\ell$ E 模留下凸起。

## 詳解 6：六參數 $\Lambda$CDM

六參數 $\Omega_bh^2,\Omega_ch^2,\theta_s,\tau,n_s,A_s$ 分別控制重子、暗物質、幾何、再電離、原初傾斜與振幅。CMB 固定多數組合，BAO 與超新星固定晚期幾何，透鏡固定增長；$\chi^2/{\rm dof}\approx1$ 表示在誤差內成功。簡併仍存在，例如 $A_s$ 與 $\tau$、$\Omega_m$ 與 $H_0$，故需多探針聯合。

## 詳解 7：中微子溫度

中微子在 $T\sim$ MeV 退耦，之後電子—正電子湮滅只加熱光子。熵守恆給光子溫度提升 $(11/4)^{1/3}$，故 $T_\nu=(4/11)^{1/3}T_\gamma\approx1.95$ K。非瞬時退耦與 QED 修正使 $N_{\rm eff}=3.046$ 而非整數 3；CMB 與 BBN 對此的測量檢驗早期宇宙粒子內容。

## 詳解 8：BAO 標準尺

重組時聲波走過的共動距離 $r_s\approx150$ Mpc 被凍結在物質分佈中，星系對分離在此尺度有過剩。橫向角尺度給 $D_A(z)$，徑向紅移間隔給 $H(z)$。BAO 的威力在於尺度可由早期物理校準、位置可由晚期巡天測量，連接兩個時代。

## 詳解 9：$H_0$ 張力

本地階梯由造父變星、TRGB 等校準 Ia 超新星，得約 $73$；CMB 由聲視界角尺度與 $\Lambda$CDM 外推得 $67.4$。分辨方法包括獨立距離指標、引力波標準汽笛、強透鏡時間延遲，以及檢查早期解是否破壞 BAO 與增長。若多條獨立本地路線一致而早期路線自洽，張力更像新物理。

## 詳解 10：張量標量比

$r=\mathcal P_t/\mathcal P_{\mathcal R}=16\epsilon$，現有限制 $r<0.06$。若測得 $r=0.01$，暴脹能量尺度約 $10^{16}$ GeV，場位移達普朗克量級，單場模型面臨 Lyth 界限與量子引力修正問題；同時原初 B 模將成為暴脹量子引力波的直接證據。未測得則壓低大場模型， favor 高原勢如 Starobinsky 模型。

---

## 總結與自學路線 Summary and study route

五個心智模型合起來是一句話：對稱性給舞台，狀態方程給歷史，暴脹給種子，CMB 與 BAO 給化石，暗部門給未解問題。Five models, one chain of inference. 進階學習應親手用 CLASS 或 CAMB 改變六參數，觀察 $C_\ell$ 與物質功率譜如何移動，再用公開似然做一次 MCMC；只讀結論而不摸參數簡併，無法真正理解精度宇宙學。

建議閱讀：Baumann 2022《Cosmology》、Dodelson and Schmidt 2020《Modern Cosmology》、Weinberg 2008《Cosmology》；原始文獻可追 Friedmann 1922、Guth 1981、Starobinsky 1980、Planck 2020。工具練習：計算不同 $w$ 的 $a(t)$、畫 $|\Omega-1|$ 演化、由 $r_s$ 估計第一峰 $\ell$、比較 $H_0$ 兩條路線的誤差預算。

最後提醒：宇宙學參數會隨數據更新，教材中的數值應標明來源與年份。保留原文事實的同時，把每個數字理解為「在某模型與數據集下的推斷」，正是高等宇宙學與科普敘事的分界。

---

## 附錄 A：量級推算工作坊 Order-of-magnitude workshop

以下練習把抽象參數變成可檢查的數字，建議逐項手算並寫明單位與假設。

### A1 哈伯時間與哈伯距離

取 $H_0=67.4$ km s$^{-1}$ Mpc$^{-1}$，哈伯時間 $H_0^{-1}$ 約 $14.5$ Gyr，
哈伯距離 $c/H_0$ 約 $4.45$ Gpc。宇宙年齡約 $13.8$ Gyr，小於哈伯時間，
因為物質時代膨脹減速、晚期才加速，積分 $\int da/(aH)$ 不等於 $H_0^{-1}$。
中文檢查：年齡是整段膨脹史的積分，不是今日速率的簡單倒數。

### A2 聲視界與第一峰

聲視界 $r_s\approx145$ Mpc，最後散射面共動距離約 $14$ Gpc，
角尺度 $\theta_s\approx r_s/D_C\approx0.0104$ rad，
對應 $\ell\approx\pi/\theta_s\approx300$ 量級；
精確峰位 $\ell\sim220$ 需計入驅動效應與投影因子。
此估算說明峰位主要由幾何決定，而非由原初譜形狀決定。

### A3 暴脹能量尺度

由 $r<0.06$ 與 $V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV，
得 $V^{1/4}\lesssim1.6\times10^{16}$ GeV。
若未來上限推進到 $r<0.001$，能量尺度上限降至約 $5.6\times10^{15}$ GeV，
大場模型將受更強壓制。注意此關係假設單場慢滾與標準再加熱。

### A4 暗物質凍結估算

取 $\langle\sigma v\rangle=3\times10^{-26}\ {\rm cm^3\,s^{-1}}$，
遺跡公式給 $\Omega_\chi h^2\approx0.1$，與觀測 $0.12$ 同量級。
若截面大十倍，遺跡密度小十倍；若粒子質量改變而耦合固定，
截面與凍結溫度同時改變，不能只改一個參數。
這正是 WIMP 奇蹟既吸引人又需要完整模型計算的原因。

### A5 中微子遺跡密度

$\Omega_\nu h^2=\sum m_\nu/93.14\ {\rm eV}$。
若 $\sum m_\nu=0.06$ eV（正常排序最低量級），
$\Omega_\nu h^2\approx6.4\times10^{-4}$，遠小於冷暗物質 $0.12$。
中微子因此不是主要暗物質，但其自由流仍可在小尺度留下可測抑制。

## 附錄 B：常見誤解與修正 Common pitfalls

- 誤解：紅移只是退行速度。修正：宇宙學紅移由尺度因子比定義，
  高紅移時退行速度語言失效。
- 誤解：宇宙有中心與邊緣。修正：FRW 模型無特殊中心，
  可觀測宇宙以觀測者為中心只是光錐定義。
- 誤解：暗能量是排斥力。修正：負壓在廣義相對論中經 $\rho+3p$ 產生加速，
  不需要新力。
- 誤解：CMB 溫度斑是星系照片。修正：它是重組時光子—重子流體的聲學快照，
  與今日結構經增長與投影相連。
- 誤解：$\Omega$ 總和精確等於一已被證明。修正：數據只限制曲率很小，
  精確平坦是暴脹預測與模型假設。
- 誤解：$H_0$ 張力等於 $\Lambda$CDM 已被推翻。修正：張力指出不一致，
  來源可能是系統誤差、早期或晚期新物理，需跨探針裁決。

## 附錄 C：自學檢查表 Study checklist

1. 能否由 $w$ 寫出 $\rho(a)$ 與 $a(t)$，並指出主導時代？
2. 能否解釋共動哈伯半徑在暴脹、輻射、物質與 $\Lambda$ 時代的增減？
3. 能否由 $n_s$ 與 $r$ 反推 $\epsilon$ 與 $\eta$ 的量級？
4. 能否說出 CMB 五個峰特徵各自測量的參數？
5. 能否比較 WIMP、軸子、原初黑洞的產生機制與探測方法？
6. 能否以 $r_s$ 說明 BAO 如何同時測量距離與 $H(z)$？
7. 能否寫出 $H_0$ 張力的三類解及其代價？
8. 能否用 CLASS 或 CAMB 改變一個參數並預測 $C_\ell$ 的移動方向？

完成以上八項後，再進入玻爾茲曼層級方程與似然分析，
便能把本課的心智模型轉化為可操作的研究技能。
