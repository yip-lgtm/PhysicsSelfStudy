# PHYS 2023 — Modern Physics Lab 現代物理實驗

## 課程定位 Course Orientation

現代物理實驗的價值，不在於重演歷史名人的結論，而在於親手把抽象常數變成可量度、可質疑、可重複的數字。學生在光電效應中量到普朗克常數與基本電荷的比值，在油滴或相關演示中體會電荷量子化，在弗朗克—赫茲管中看見原子只吸收特定能量，在光譜儀中把波長讀數轉化為里德伯常數，又在電子束偏轉中量度電荷質量比。每一個實驗都同時訓練三件事：建立物理模型、控制系統誤差、誠實報告不確定度；缺少任何一件，漂亮的數字都只是巧合。

The value of a modern physics laboratory is not to re-enact famous conclusions, but to turn abstract constants into numbers that can be measured, questioned, and reproduced by one's own hands. In the photoelectric effect students measure the ratio of Planck's constant to the elementary charge; in oil-drop work they confront charge quantization; in a Franck–Hertz tube they see atoms absorb only specific energies; with a spectrometer they convert wavelength readings into the Rydberg constant; and with an electron beam they measure the charge-to-mass ratio. Every experiment trains three things at once: building a physical model, controlling systematic error, and reporting uncertainty honestly. Without any one of them, a beautiful number is only a coincidence.

本檔案保留原課程的核心主題，包括光電效應、密立根油滴、弗朗克—赫茲實驗、原子光譜、電子荷質比、不確定度分析與實驗安全，同時修正若干常見的數值與概念錯誤。例如電子在毫特斯拉磁場中的迴旋頻率是千萬赫茲量級而非吉赫茲；汞的最低三重態能級需要分辨清楚；銅的功函數不能因教學數據方便而隨意改寫。閱讀時應把每條公式都追溯到守恆定律或受力平衡，而不是背誦代入步驟。

This file preserves the core topics of the original course, including the photoelectric effect, the Millikan oil drop, the Franck–Hertz experiment, atomic spectroscopy, the electron charge-to-mass ratio, uncertainty analysis, and laboratory safety, while correcting several common numerical and conceptual errors. For example, an electron's cyclotron frequency in a millitesla field is tens of megahertz, not gigahertz; mercury's lowest triplet levels must be distinguished carefully; and copper's work function cannot be rewritten merely to suit teaching data. When reading, trace every formula back to a conservation law or a force balance rather than memorising substitution steps.

實驗報告的推理鏈通常分為四層：原始讀數、校準與修正、模型擬合、物理詮釋。原始讀數要保留單位、儀器量程與環境條件；校準要說明零點、刻度與已知標準；擬合要交代權重、殘差與被排除數據的理由；詮釋則要比較結果與公認值，並指出差異最可能來自哪一項系統效應。這種分層寫法使讀者能夠定位錯誤，也使作者在結果不理想時仍能提出有證據的改進方案，而不是只寫一句「人為誤差」。

The reasoning chain in a laboratory report usually has four layers: raw readings, calibration and corrections, model fitting, and physical interpretation. Raw readings need units, instrument ranges, and environmental conditions; calibration must state zero offsets, scale factors, and known standards; fitting must explain weights, residuals, and reasons for excluding any data; interpretation must compare the result with the accepted value and identify the most likely systematic effect behind any difference. This layered writing lets a reader locate mistakes and lets the author propose evidence-based improvements when results are imperfect, instead of writing only the empty phrase “human error”.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 符號 Symbol | 實驗意義 Experimental meaning |
|---|---|---|---|
| 功函數 | work function | $\phi$ | 電子離開金屬表面所需最少能量 |
| 截止電壓 | stopping potential | $V_s$ | 使最快光電子恰好不能到達陽極的反向電壓 |
| 閾頻率 | threshold frequency | $\nu_0$ | 剛能產生光電子的最低入射頻率 |
| 普朗克常數 | Planck constant | $h$ | 光子能量與頻率的比例常數 |
| 基本電荷 | elementary charge | $e$ | 自由粒子電荷量子化的單位 |
| 荷質比 | charge-to-mass ratio | $e/m_e$ | 電子束在電磁場中偏轉的決定量 |
| 速度選擇器 | velocity selector | $v=E/B$ | 交叉電場與磁場選出特定速率 |
| 迴旋半徑 | cyclotron radius | $r=mv/(eB)$ | 磁場中圓周運動的半徑 |
| 激發能 | excitation energy | $E_{\rm ex}$ | 原子由基態躍升所需的能量 |
| 非彈性碰撞 | inelastic collision | $\Delta K$ | 碰撞中動能轉為內部激發能 |
| 弗朗克—赫茲峰距 | Franck–Hertz peak spacing | $\Delta V$ | 相鄰電流峰的電壓間隔 |
| 斯托克斯定律 | Stokes' law | $F=6\pi\eta rv$ | 低雷諾數球體所受黏滯阻力 |
| 終端速度 | terminal velocity | $v_t$ | 重力、浮力與阻力平衡時的速率 |
| 黏度 | viscosity | $\eta$ | 流體抵抗剪切流動的程度 |
| 滑移修正 | slip correction | $C_c$ | 油滴半徑接近空氣分子平均自由程時的修正 |
| 里德伯常數 | Rydberg constant | $R_\infty$ | 氫光譜波數公式的比例常數 |
| 巴耳末系 | Balmer series | $n_1=2$ | 躍遷至第二能級的可見光譜線 |
| 光柵方程 | grating equation | $d\sin\theta=m\lambda$ | 衍射角與波長的關係 |
| 分辨本領 | resolving power | $\lambda/\Delta\lambda$ | 分開兩條接近譜線的能力 |
| 校準曲線 | calibration curve | $y=f(x)$ | 已知標準與儀器讀數的對應 |
| 系統誤差 | systematic error | $\Delta_{\rm sys}$ | 重複量度下仍同方向偏移的誤差 |
| 隨機誤差 | random error | $\sigma$ | 重複量度間不可預測的散布 |
| 標準不確定度 | standard uncertainty | $u(x)$ | 以標準差表示的量度不確定程度 |
| 誤差傳播 | uncertainty propagation | $u_f$ | 由輸入不確定度推算結果不確定度 |
| 殘差 | residual | $y_i-\hat y_i$ | 數據點與擬合模型之差 |
| 擬合優度 | goodness of fit | $\chi^2$ | 模型與數據相符程度的統計量 |
| 暗電流 | dark current | $I_{\rm dark}$ | 無入射光時仍存在的電流 |
| 接觸電勢 | contact potential | $V_{\rm c}$ | 不同金屬表面功函數差造成的電勢偏移 |
| 空間電荷 | space charge | $\rho$ | 電子雲自身電場對束流的影響 |
| 地磁場 | geomagnetic field | $B_\oplus$ | 會干擾電子束軌跡的背景磁場 |
| 真空度 | vacuum pressure | $p$ | 影響電子平均自由程與放電狀態 |
| 汞蒸氣壓 | mercury vapour pressure | $p_{\rm Hg}$ | 由管溫決定並影響碰撞頻率 |
| 遲滯 | hysteresis | — | 讀數依掃描方向而不同的現象 |
| 零點漂移 | zero drift | $\Delta_0(t)$ | 儀器零點隨時間緩慢改變 |

## 安全與實驗倫理 Safety and Laboratory Ethics

安全討論必須以所在實驗室的手冊、儀器說明與導師指示為準，本檔案不代替任何官方規例。現代物理實驗常見危險包括高電壓電源、紫外光源、激光、加熱的汞管、真空玻璃器皿、強磁體與放射源演示；它們的共同原則是先辨識能量來源，再確認屏蔽、聯鎖、接地、護目與操作距離，最後才接通電源。任何異常氣味、火花、玻璃裂紋、冷卻失效或讀數突然跳變，都應先切斷相關能量並通知負責人員，而不是為了完成數據表而繼續操作。

Safety discussion must follow the manual of the laboratory in use, the instrument instructions, and the instructor's directions; this file does not replace any official regulation. Common hazards in modern physics experiments include high-voltage supplies, ultraviolet sources, lasers, heated mercury tubes, evacuated glassware, strong magnets, and radioactive-source demonstrations. Their shared principle is to identify the energy source first, then confirm shielding, interlocks, earthing, eye protection, and working distance, and only then switch on power. Any unusual smell, spark, cracked glass, cooling failure, or sudden jump in readings should lead to disconnecting the relevant energy and informing the responsible person, rather than continuing merely to complete a data table.

汞與紫外光尤其需要謹慎，因為危險未必立即可見。弗朗克—赫茲管內的汞通常密封在管中，破裂或過熱會改變風險性質，學生不應自行打開、加熱超出指定範圍或處理碎片；光電效應常用的汞燈與紫外光源則可能傷害眼睛與皮膚，觀察時要使用指定濾光片與遮罩，避免直視光源。這些提醒是一般物理常識層面的防範，不能被解讀為某所院校的正式程序，正式程序必須查閱當地文件。

Mercury and ultraviolet light require particular care because the hazard may not be immediately visible. Mercury in a Franck–Hertz tube is normally sealed inside the tube, and breakage or overheating changes the nature of the risk, so students should not open it, heat it beyond the specified range, or handle fragments themselves. Mercury lamps and ultraviolet sources used for the photoelectric effect can injure eyes and skin, so specified filters and shields should be used and direct viewing avoided. These reminders are general precautions at the level of physical common sense and must not be read as any institution's formal procedure, which must be checked in local documents.

數據倫理與身體安全同樣重要。密立根油滴的歷史爭議提醒我們，排除數據必須有事前可陳述的理由，例如油滴明顯蒸發、兩滴合併、計時被干擾或電荷在量度中途改變；不能因為某點不符合預期整數倍便事後刪除。保留原始記錄、標明排除點並做包含與不包含該點的敏感度分析，是現代實驗報告的基本誠信要求，也能把爭議由「是否作弊」轉化為可檢驗的統計問題。

Data ethics matter as much as physical safety. The historical controversy over Millikan's oil drops reminds us that excluding data requires a reason that can be stated in advance, such as obvious evaporation of a drop, two drops merging, interrupted timing, or charge changing during measurement; a point must not be deleted afterwards merely because it fails to fit an expected integer multiple. Keeping raw records, marking excluded points, and performing a sensitivity analysis with and without them are basic integrity requirements in a modern report, turning controversy from “was there cheating?” into a testable statistical question.

```mermaid
flowchart TD
    A[辨識能量來源 Identify energy source] --> B[查閱本地手冊 Check local manual]
    B --> C{屏蔽與接地確認 Shielding and earthing checked?}
    C -->|否 No| D[停止並詢問導師 Stop and ask instructor]
    C -->|是 Yes| E[低功率試運行 Low-power trial]
    E --> F[記錄原始數據 Record raw data]
    F --> G{出現異常 Abnormal sign?}
    G -->|是 Yes| H[切斷能量並通報 Disconnect and report]
    G -->|否 No| I[完成量度並關機 Finish and shut down]
```

## 不確定度分析 Uncertainty Analysis

不確定度不是報告末尾的裝飾，而是決定結論強度的核心。若光電效應斜率的不確定度為百分之十，結果與公認值相差百分之五並不構成矛盾；若不確定度只有千分之一，同樣差異便指向未處理的系統效應。學生應區分儀器解析度、重複量度的標準差、校準標準的不確定度與模型近似造成的偏差，並說明哪些項目以隨機方式合成、哪些以界限方式保守估計。

Uncertainty is not decoration at the end of a report but the core quantity that determines the strength of a conclusion. If the uncertainty in a photoelectric slope is ten percent, a five-percent difference from the accepted value is not a contradiction; if the uncertainty is only one part in a thousand, the same difference points to an untreated systematic effect. Students should distinguish instrument resolution, the standard deviation of repeated measurements, uncertainty in calibration standards, and bias from model approximations, and state which items are combined statistically and which are estimated conservatively as bounds.

對於函數 $f(x,y)$，在輸入不確定度較小且近似獨立時，標準不確定度可由偏導數傳播；若輸入量相關，例如同一校準因子同時影響兩個電壓讀數，便不能假設獨立。線性擬合的斜率不確定度還取決於橫座標的跨度：數據點擠在狹窄頻率範圍內，即使每點很精確，斜率仍會很不穩定。因此實驗設計本身就是不確定度分析的一部分，擴大自變量範圍、增加重複次數與交替量度順序，往往比買更昂貴的儀器更有效。

For a function $f(x,y)$, when input uncertainties are small and approximately independent, the standard uncertainty can be propagated through partial derivatives; if inputs are correlated, for example when one calibration factor affects two voltage readings, independence cannot be assumed. The uncertainty of a fitted slope also depends on the span of the horizontal coordinate: if data points are crowded into a narrow frequency range, the slope remains unstable even when each point is precise. Experimental design is therefore part of uncertainty analysis itself, and widening the independent-variable range, adding repetitions, and alternating measurement order are often more effective than buying a more expensive instrument.

$$
u_f^2=\left(\frac{\partial f}{\partial x}\right)^2u_x^2+\left(\frac{\partial f}{\partial y}\right)^2u_y^2+2\frac{\partial f}{\partial x}\frac{\partial f}{\partial y}\,{\rm cov}(x,y)
$$

殘差圖比單一相關係數更能揭示問題。隨機散布的殘差支持模型與誤差估計大致合理；呈弧形的殘差提示非線性或接觸電勢未修正；隨時間單調漂移的殘差提示燈源老化、溫度上升或零點漂移；某一點殘差特別大則要回查原始記錄。把殘差畫出來，等於讓數據自己指出模型缺少了甚麼，這是本科實驗最值得養成的習慣之一。

A residual plot reveals more than a single correlation coefficient. Randomly scattered residuals support the model and error estimates as roughly reasonable; arc-shaped residuals suggest nonlinearity or an uncorrected contact potential; residuals drifting monotonically with time suggest lamp ageing, temperature rise, or zero drift; and one very large residual calls for checking the raw record. Plotting residuals lets the data itself point to what the model is missing, and this is one of the most valuable habits to develop in undergraduate experimental work.

```mermaid
xychart-beta
    title "Residual pattern check 殘差形態檢查"
    x-axis "Run order 量度次序" [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "Residual 殘差" -3 --> 3
    bar [0.4, -0.7, 0.2, 1.1, -0.3, 0.6, -1.0, 0.1]
    line [0.4, -0.7, 0.2, 1.1, -0.3, 0.6, -1.0, 0.1]
```

## 五個心智模型 Five Mental Models

### 心智模型一：交叉場中的電子束 Mental Model 1: Electron Beam in Crossed Fields

電子荷質比實驗的心智圖像是「先選速、後彎曲」。速度選擇器中電場力與磁場力方向相反，只有速率滿足 $v=E/B$ 的電子直線通過；其後純磁場使電子作圓周運動，半徑由動量與磁場決定。Thomson (1897) 的突破在於證明陰極射線粒子的荷質比遠大於氫離子，而且不隨陰極材料與殘餘氣體改變，因而指向一種普遍存在的新粒子，而非普通原子碎片。

The mental picture of the charge-to-mass experiment is “select the speed first, then bend the beam”. In a velocity selector the electric and magnetic forces oppose each other, so only electrons with speed $v=E/B$ pass straight through; afterwards a pure magnetic field makes the electron move in a circle whose radius is set by its momentum and the field. The breakthrough of Thomson (1897) was to show that cathode-ray particles have a charge-to-mass ratio far larger than that of hydrogen ions and independent of cathode material and residual gas, pointing to a new universal particle rather than ordinary atomic fragments.

實際教學裝置常以亥姆霍茲線圈產生近似均勻磁場，並以加速電壓給出電子動能，於是 $e/m_e=2V/(B^2r^2)$。誤差來源包括地磁場未扣除、線圈磁場不均勻、電子束因空間電荷而擴散、半徑讀數受發光氣體寬度影響，以及加速電壓包含接觸電勢。把磁場反向重複量度、旋轉裝置檢查地磁影響、改變加速電壓驗證半徑的平方根標度，都是把模型由公式變成證據的方法。

Teaching apparatus often uses Helmholtz coils to produce an approximately uniform magnetic field and an accelerating voltage to set the electron kinetic energy, giving $e/m_e=2V/(B^2r^2)$. Error sources include an unsubtracted geomagnetic field, non-uniform coil fields, beam spreading from space charge, radius readings blurred by the glowing gas, and contact potentials included in the accelerating voltage. Reversing the magnetic field and repeating, rotating the apparatus to check geomagnetic effects, and varying the accelerating voltage to verify the square-root scaling of radius are ways to turn the model from a formula into evidence.

$$
\vec F=q(\vec E+\vec v\times\vec B),\qquad \frac{e}{m_e}=\frac{E}{B^2r}=\frac{2V}{B^2r^2}
$$

### 心智模型二：光子能量預算 Mental Model 2: Photon Energy Budget

光電效應可想像為一張嚴格的能量預算表：一個光子帶來 $h\nu$，電子逃出金屬表面至少付出功函數 $\phi$，餘額成為最大動能。Einstein (1905) 的關鍵不在於引入新常數，而在於把普朗克的量子由振子推廣到輻射本身，並預言截止電壓對頻率的斜率對所有材料相同。強度只改變光子數目，因而改變光電流大小，不改變單個電子的最大能量；這一點正是經典波動圖像最難解釋的地方。

The photoelectric effect can be imagined as a strict energy budget: one photon brings $h\nu$, the electron pays at least the work function $\phi$ to escape the metal surface, and the remainder becomes maximum kinetic energy. The key step of Einstein (1905) was not introducing a new constant but extending Planck's quantum from oscillators to radiation itself, predicting that the slope of stopping potential against frequency is the same for all materials. Intensity changes only the number of photons and hence the photocurrent, not the maximum energy of a single electron; this is precisely what the classical wave picture finds hardest to explain.

量度上，截止電壓不是電流表讀數恰好為零的電壓那麼簡單。陽極也會受散射光照射而發射電子，暗電流與漏電流會偏移零點，不同金屬的接觸電勢會平移整條曲線，表面氧化與吸附氣體會改變有效功函數。Millikan (1916) 花多年改進真空與表面處理才得到可信斜率，這段歷史說明精密物理往往是材料與儀器工程，而不只是方程本身。

In measurement, the stopping potential is not simply the voltage at which an ammeter reads exactly zero. The anode can also emit electrons under scattered light, dark and leakage currents shift the zero, contact potentials between different metals translate the whole curve, and surface oxidation and adsorbed gas change the effective work function. Millikan (1916) spent years improving vacuum and surface preparation before obtaining a trustworthy slope, and this history shows that precision physics is often materials and instrument engineering, not only the equation itself.

$$
K_{\max}=h\nu-\phi=eV_s,\qquad V_s=\frac{h}{e}\nu-\frac{\phi}{e},\qquad \nu_0=\frac{\phi}{h}
$$

### 心智模型三：原子作為共振吸收者 Mental Model 3: Atom as Resonant Absorber

弗朗克—赫茲實驗把原子想像為只接受特定面額的收款機。電子在汞蒸氣中加速，低於激發閾值時主要作彈性碰撞，幾乎不損失能量；一旦動能達到約四點九電子伏特，便可把這份能量交給汞原子，自己慢下來而難以越過收集極前的減速電勢，陽極電流於是下降。電壓再升高，電子在第一次損失後重新加速，還能第二次激發另一個原子，電流峰谷便以近似相等間隔重複。

The Franck–Hertz experiment imagines the atom as a cash register accepting only specific denominations. An electron accelerates through mercury vapour and, below the excitation threshold, collides mainly elastically with almost no energy loss; once its kinetic energy reaches about 4.9 electronvolts, it can hand that energy to a mercury atom and slow down so much that it struggles to cross the retarding potential before the collector, so the anode current falls. As voltage rises further, the electron re-accelerates after the first loss and can excite a second atom, so current peaks and dips repeat at nearly equal intervals.

需要分辨的是，汞基態到三重態的能級並非單一四點九電子伏特：$6\,{}^3P_0$、$6\,{}^3P_1$ 與 $6\,{}^3P_2$ 分別約為四點六七、四點八九與五點四六電子伏特，教學管中主導峰距接近四點九電子伏特，與最強的共振躍遷有關。Franck and Hertz (1914) 原初並未立即以波耳模型詮釋結果，後來才確認其支持量子化能級；這提醒學生，數據的意義常在理論對話中逐步清晰。管溫決定汞蒸氣壓，太冷則碰撞太少，太熱則電子在到達柵極前已多次散射，峰谷都會變鈍。

It must be distinguished that mercury's triplet levels above the ground state are not a single 4.9 electronvolts: $6\,{}^3P_0$, $6\,{}^3P_1$, and $6\,{}^3P_2$ lie at about 4.67, 4.89, and 5.46 electronvolts respectively, and the dominant peak spacing in teaching tubes is close to 4.9 electronvolts, associated with the strongest resonance transition. Franck and Hertz (1914) did not immediately interpret their result through Bohr's model and only later recognised its support for quantised levels, reminding students that the meaning of data often becomes clear gradually through dialogue with theory. Tube temperature sets mercury vapour pressure: too cold gives too few collisions, too hot makes electrons scatter many times before the grid, and either way peaks and dips become blunt.

$$
e^-+{\rm Hg}(6\,{}^1S_0)\rightarrow e^-+{\rm Hg}(6\,{}^3P_1),\qquad E_{\rm ex}\approx e\Delta V
$$

### 心智模型四：油滴力平衡與整數電荷 Mental Model 4: Oil-Drop Force Balance and Integer Charge

密立根油滴的心智模型是把不可見電荷轉化為可計時的運動。無電場時油滴以終端速度下落，由斯托克斯阻力、重力與浮力平衡推算半徑；加上電場後，上升或懸浮狀態給出電場力與重力的關係，進而得到電荷。單滴結果本身並不證明量子化，證據來自許多油滴電荷分布在基本電荷整數倍附近，以及同一油滴電荷改變時跳躍量反覆出現同一最小單位。

The mental model of Millikan's oil drop converts invisible charge into motion that can be timed. With no electric field a drop falls at terminal velocity, and the balance of Stokes drag, gravity, and buoyancy yields its radius; with a field applied, rising or levitation gives the relation between electric force and weight, and hence the charge. A single drop does not by itself prove quantization; the evidence comes from many drops whose charges cluster near integer multiples of the elementary charge and from repeated jumps by the same minimum unit when one drop's charge changes.

油滴半徑與空氣分子平均自由程相近時，連續流體假設失效，必須作 Cunningham (1910) 滑移修正，否則半徑與電荷會系統性偏低。溫度影響空氣黏度，油的密度與蒸發率影響質量，極板間距與電壓決定電場，布朗運動則限制計時精度。Millikan (1913) 的成功來自長時間追蹤同一油滴並控制這些細節；現代教學若只做少數油滴，應把目標定為理解方法與不確定度，而非宣稱獨立精確測定基本電荷。

When a drop's radius is comparable to the mean free path of air molecules, the continuum-fluid assumption fails and the slip correction of Cunningham (1910) is required, otherwise radius and charge are systematically underestimated. Temperature affects air viscosity, oil density and evaporation affect mass, plate separation and voltage set the electric field, and Brownian motion limits timing precision. The success of Millikan (1913) came from tracking the same drop for long periods while controlling these details; if a modern teaching session measures only a few drops, its goal should be understanding method and uncertainty rather than claiming an independent precise determination of the elementary charge.

$$
6\pi\eta r v_f=\frac{4}{3}\pi r^3(\rho_{\rm oil}-\rho_{\rm air})g,\qquad qE=6\pi\eta r(v_f+v_r)
$$

### 心智模型五：光譜線作為能級差的指紋 Mental Model 5: Spectral Lines as Fingerprints of Level Differences

光譜學的心智圖像是把原子能級差翻譯成顏色與角度。氫原子巴耳末系的可見譜線對應電子由較高能級落回第二能級，波長愈短代表能級差愈大；光柵或稜鏡把波長差轉化為角度差，校準後便可反推里德伯常數。Balmer (1885) 先由經驗公式整理譜線，Rydberg (1888) 將其推廣，Bohr (1913) 再由量子化角動量推導常數，三者顯示物理學常由規律、推廣與機制三步組成。

The mental picture of spectroscopy translates atomic level differences into colour and angle. Visible Balmer lines of hydrogen correspond to electrons falling from higher levels to the second level, with shorter wavelengths meaning larger level differences; a grating or prism converts wavelength differences into angular differences, and after calibration the Rydberg constant can be inferred. Balmer (1885) first organised the lines with an empirical formula, Rydberg (1888) generalised it, and Bohr (1913) derived the constant from quantised angular momentum, showing that physics often proceeds through pattern, generalisation, and mechanism.

光譜量度的成敗取決於校準與線形。已知汞燈或氖燈譜線可建立角度—波長關係，狹縫太寬會使譜線變寬並互相重疊，太窄則光強不足；光柵級次重疊需要濾光片分辨，讀數的視差與轉台回程誤差會造成方向性偏差。氫燈中還可能混入分子氫的寬帶發射，學生要學會分辨尖銳原子線與背景帶，而不是把每個亮斑都當作巴耳末線。

Success in spectroscopic measurement depends on calibration and line shape. Known mercury or neon lines establish the angle–wavelength relation; an excessively wide slit broadens lines until they overlap, while a very narrow slit gives too little light; overlapping grating orders need filters to separate, and parallax plus turntable backlash create directional bias. A hydrogen lamp may also contain broad molecular-hydrogen emission, so students must learn to distinguish sharp atomic lines from background bands instead of treating every bright patch as a Balmer line.

$$
\frac{1}{\lambda}=R_\infty\left(\frac{1}{n_1^2}-\frac{1}{n_2^2}\right),\qquad d\sin\theta=m\lambda
$$

```mermaid
mindmap
  root((Modern Physics Lab 現代物理實驗))
    Electron beam 電子束
      Velocity selector 速度選擇
      Magnetic bending 磁偏轉
    Photon 光子
      Work function 功函數
      Stopping potential 截止電壓
    Atom 原子
      Excitation 激發
      Spectral lines 光譜線
    Charge 電荷
      Oil drop 油滴
      Quantization 量子化
    Analysis 分析
      Calibration 校準
      Uncertainty 不確定度
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：連續能量還是量子跳躍 Fundamental Disagreement 1: Continuous Energy or Quantum Jumps

連續圖像的最強論證是它在宏觀世界極其成功：麥克斯韋方程預言電磁波，熱力學與統計力學解釋大量氣體行為，許多量度看似平滑變化。支持者會說，黑體輻射的短波困難可能只是物質吸收模型不完善，不必推翻連續性；光電效應的閾值也可能來自金屬表面共振或電子束縛細節。這個立場並非愚昧，而是要求新理論先證明舊框架在原則上不可能修補。

The strongest argument for the continuous picture is its enormous macroscopic success: Maxwell's equations predict electromagnetic waves, thermodynamics and statistical mechanics explain bulk gases, and many measurements appear to vary smoothly. Supporters would argue that the short-wavelength difficulty of blackbody radiation might reflect an imperfect model of material absorption rather than requiring abandonment of continuity, and that the photoelectric threshold might arise from surface resonances or details of electron binding. This position is not foolish; it demands that a new theory first prove the old framework impossible to repair in principle.

量子圖像的最強論證是多條獨立證據指向同一常數。Planck (1901) 的黑體公式、Einstein (1905) 的光電斜率、Franck and Hertz (1914) 的離散激發與 Bohr (1913) 的光譜公式，用不同裝置量到互相一致的量子尺度；若只是某種表面細節，很難解釋斜率與材料無關、峰距與原子能級對應、譜線位置又能由同一常數預言。實驗室的任務正是讓學生親自檢查這種跨實驗一致性。

The strongest argument for the quantum picture is that several independent lines of evidence point to the same constant. The blackbody formula of Planck (1901), the photoelectric slope of Einstein (1905), the discrete excitation of Franck and Hertz (1914), and the spectral formula of Bohr (1913) measure mutually consistent quantum scales with different apparatus; if these were merely surface details, it would be hard to explain a material-independent slope, peak spacings matching atomic levels, and spectral positions predicted by the same constant. The laboratory's task is precisely to let students check this cross-experiment consistency themselves.

### 根本分歧二：波、粒子還是互補描述 Fundamental Disagreement 2: Wave, Particle, or Complementary Descriptions

波動圖像的最強論證來自干涉與衍射：光通過雙狹縫形成條紋，電子束通過晶體也形成衍射圖樣，單靠獨立粒子直線運動無法自然產生相位相消。de Broglie (1924) 把波長與動量聯繫起來，Davisson and Germer (1927) 的電子衍射定量符合預言，說明波動性不是比喻，而是可量度的空間週期。光譜儀與光柵實驗每天都在利用這種波動性。

The strongest argument for the wave picture comes from interference and diffraction: light through a double slit forms fringes, and an electron beam through a crystal forms a diffraction pattern, neither of which follows naturally from independent particles moving in straight lines. De Broglie (1924) connected wavelength with momentum, and the electron diffraction of Davisson and Germer (1927) matched the prediction quantitatively, showing that waviness is not a metaphor but a measurable spatial period. Spectrometers and grating experiments use this wave character every day.

粒子圖像的最強論證來自局域的能量與動量交換：光電效應中單個電子一次取得整份能量，Compton (1923) 散射中 X 射線波長移動符合光子—電子碰撞守恆，探測器也以離散點擊記錄事件。Bohr (1928) 的互補原理主張兩種圖像對應不同實驗安排，不能在同一量度中同時完整使用；現代量子力學則以態與概率振幅統一兩者，本科實驗應避免把「既是波又是粒子」說成含糊口號，而要指出每個裝置量到的是哪一面。

The strongest argument for the particle picture comes from localised exchanges of energy and momentum: in the photoelectric effect a single electron acquires the whole energy at once, in the scattering of Compton (1923) the X-ray wavelength shift follows photon–electron collision conservation, and detectors record events as discrete clicks. The complementarity principle of Bohr (1928) holds that the two pictures correspond to different experimental arrangements and cannot both be used completely in one measurement; modern quantum mechanics unifies them through states and probability amplitudes, so undergraduate work should avoid turning “both wave and particle” into a vague slogan and instead state which aspect each apparatus measures.

### 根本分歧三：量度是揭示、擾動還是選擇 Fundamental Disagreement 3: Does Measurement Reveal, Disturb, or Select

揭示圖像的最強論證是許多經典量度確實近似被動：溫度計、電壓表與光譜儀在設計良好時對系統影響很小，重複量度收斂到同一值，誤差可用儀器規格描述。把這種經驗推廣到微觀世界，便會期望電子本來就有確定位置與動量，量子概率只反映無知。油滴與電子束的軌跡看似連續，也容易強化這種直覺。

The strongest argument for the revealing picture is that many classical measurements really are approximately passive: thermometers, voltmeters, and spectrometers, when well designed, affect a system very little, repeated measurements converge to the same value, and errors can be described by instrument specifications. Extending this experience to the microscopic world leads one to expect that an electron already possesses definite position and momentum and that quantum probability reflects only ignorance. The apparently continuous tracks of oil drops and electron beams easily reinforce this intuition.

擾動與選擇圖像的最強論證是量度裝置本身是物理系統，必須與被測系統交換能量或建立關聯；Stern and Gerlach (1922) 的磁場不只是讀出磁矩分量，還把原子束分成不同通道，之後的量度結果依賴先前安排。Bell (1964) 把局域隱變量期望寫成可檢驗不等式，Aspect (1982) 等實驗結果不支持最簡單的局域實在圖像。對本科實驗而言，結論不是玄學，而是操作紀律：記錄裝置狀態、量度順序與選擇條件，因為它們屬於結果的一部分。

The strongest argument for the disturbance-and-selection picture is that the measuring apparatus is itself a physical system that must exchange energy with, or become correlated with, the system measured; the magnetic field of Stern and Gerlach (1922) does not merely read out a magnetic-moment component but separates the atomic beam into channels, so later results depend on the earlier arrangement. Bell (1964) turned local hidden-variable expectations into testable inequalities, and experiments such as Aspect (1982) do not support the simplest local-realist picture. For undergraduate laboratory work the conclusion is not metaphysics but operational discipline: record apparatus state, measurement order, and selection conditions, because they are part of the result.

## 十個深度問題 Ten Deep Questions

### 深度問題一：為何磁場不做功卻能改變電子束形狀 Deep Question 1: Why Does a Magnetic Field Bend a Beam Without Doing Work

磁力始終垂直於速度，因此功率 $\vec F\cdot\vec v$ 為零，電子速率與動能不變，只改變方向。束形改變來自不同電子進入磁場的位置與方向不同，以及磁場不均勻使軌跡半徑隨位置變化；若觀察到電子能量改變，必定還有電場、碰撞或輻射在做功。這個檢查能幫助學生分辨磁偏轉、靜電偏轉與氣體散射造成的模糊。

The magnetic force is always perpendicular to velocity, so the power $\vec F\cdot\vec v$ is zero and the electron's speed and kinetic energy remain unchanged while its direction changes. Beam shape changes because different electrons enter the field at different positions and directions and because a non-uniform field makes the trajectory radius vary with position; if electron energy is observed to change, an electric field, collisions, or radiation must also be doing work. This check helps students distinguish magnetic deflection, electrostatic deflection, and blurring from gas scattering.

### 深度問題二：光強加倍為何不使截止電壓加倍 Deep Question 2: Why Does Doubling Light Intensity Not Double the Stopping Potential

在單光子吸收占主導的普通光強下，加倍強度是加倍單位時間到達的光子數，每個光子能量仍由頻率決定，所以光電流近似加倍而最大動能不變。若實驗中截止電壓隨強度明顯移動，應先懷疑陽極光電發射、空間電荷、表面加熱或電流零點判定方法，而不是急於推翻愛因斯坦方程。高強度激光下多光子過程可以改變結論，但那已超出普通教學燈源的適用範圍，報告必須註明條件。

At ordinary intensities where single-photon absorption dominates, doubling intensity doubles the number of photons arriving per unit time while each photon's energy is still set by frequency, so photocurrent roughly doubles and maximum kinetic energy stays fixed. If the measured stopping potential moves markedly with intensity, suspect anode photoemission, space charge, surface heating, or the method used to judge current zero before rushing to overturn Einstein's equation. Multiphoton processes at high laser intensity can change the conclusion, but that lies beyond ordinary teaching lamps and the conditions must be stated in the report.

### 深度問題三：接觸電勢如何偽裝成功函數 Deep Question 3: How Can Contact Potential Masquerade as Work Function

陰極與陽極使用不同金屬時，兩表面功函數差會在外電路讀數之外附加一個近似恒定的電勢偏移，使截止電壓對頻率直線整體平移。斜率仍給出 $h/e$，但截距不再是單一陰極功函數的直接量度；若把截距硬解讀為材料功函數，便可能得到不合理甚至為負的值。解決方法包括使用相同表面材料、獨立量度接觸電勢，或在報告中只宣稱有效截距而不過度詮釋。

When cathode and anode use different metals, the difference in surface work functions adds an approximately constant potential offset beyond the external circuit reading, translating the whole stopping-potential-versus-frequency line. The slope still gives $h/e$, but the intercept is no longer a direct measure of the cathode work function alone; forcing an interpretation as a material work function can produce unreasonable or even negative values. Remedies include using matched surface materials, measuring contact potential independently, or reporting only an effective intercept without over-interpreting it.

### 深度問題四：弗朗克—赫茲峰距為何比第一峰位置更可靠 Deep Question 4: Why Is Peak Spacing More Reliable Than the First Peak Position

第一峰的絕對電壓受陰極與柵極接觸電勢、電子初速分布、空間電荷與減速電壓設定影響，常偏離四點九伏特；相鄰峰距中許多恒定偏移互相抵消，因而更接近激發能除以基本電荷。正確做法是量度多個峰或谷的位置，對峰序號作線性擬合，以斜率作為峰距，並用殘差檢查峰距是否隨電壓系統性改變。只取兩個相鄰峰會把讀峰誤差全部放進結果。

The absolute voltage of the first peak is affected by cathode–grid contact potential, the initial speed distribution of electrons, space charge, and the retarding-voltage setting, so it often departs from 4.9 volts; in the spacing between adjacent peaks many constant offsets cancel, bringing it closer to excitation energy divided by elementary charge. The correct approach measures several peak or dip positions, fits them against peak index, takes the slope as the spacing, and uses residuals to check whether spacing changes systematically with voltage. Using only two neighbouring peaks puts all peak-reading error into the result.

### 深度問題五：油滴電荷直方圖為何不能單靠目測整數倍 Deep Question 5: Why Cannot an Oil-Drop Histogram Rely on Eyeballing Integer Multiples

目測容易受確認偏誤影響：研究者先猜基本電荷，再把每個測量值歸到最近整數倍，最後用歸類結果證明原猜測，形成循環。較嚴謹的方法是事前訂明排除準則，報告所有保留與排除的油滴，並以似然或最小二乘同時估計基本電荷與整數分配，同時比較其他可能單位。Franklin (1997) 對密立根記錄的再分析顯示，數據選擇的透明度與數值本身同樣重要。

Eyeballing is vulnerable to confirmation bias: a researcher first guesses the elementary charge, assigns each measurement to the nearest integer multiple, and then uses the assignments to prove the original guess, forming a circle. A more rigorous method states exclusion criteria in advance, reports all retained and excluded drops, estimates the elementary charge and integer assignments together by likelihood or least squares, and compares alternative possible units. The reanalysis by Franklin (1997) of Millikan's records shows that transparency of data selection matters as much as the values themselves.

### 深度問題六：光譜校準為何要用多條已知線 Deep Question 6: Why Calibrate a Spectrometer with Several Known Lines

單條已知線只能修正零點，無法檢查刻度是否線性、光柵方程的級次是否選錯，或轉台是否存在周期性誤差。多條已知線分布在整個量度範圍時，可以擬合校準函數並以殘差揭示系統偏差；未知氫線應落在校準範圍之內插，而非遠距離外推。若校準殘差呈弧形，應改用物理模型或更高階但有理由的函數，而不是無限制增加多項式階數去追逐噪聲。

A single known line can correct only the zero point and cannot check whether the scale is linear, whether the grating order has been chosen correctly, or whether the turntable has periodic error. Several known lines spread across the measurement range allow a calibration function to be fitted and residuals to reveal systematic bias; unknown hydrogen lines should lie within the calibrated range by interpolation rather than far extrapolation. If calibration residuals form an arc, use a physical model or a justified higher-order function rather than endlessly increasing polynomial degree to chase noise.

### 深度問題七：何時必須考慮相對論修正 Deep Question 7: When Must Relativistic Corrections Be Included

電子動能遠小於靜止能量五百一十一千電子伏特時，非相對論公式通常足夠；加速電壓達數千伏特時，修正約為千分之幾，數萬伏特時便達百分量級。判斷標準不是「現代物理所以要用相對論」，而是修正大小與目標不確定度比較：若實驗不確定度為百分之五，千分之一修正可忽略；若追求千分之一精度，則必須使用相對論動量。光子能量、康普頓散射與高速電子衍射則從一開始就需要相對論能量—動量關係。

When electron kinetic energy is far below the rest energy of 511 kiloelectronvolts, non-relativistic formulas are usually sufficient; at accelerating voltages of a few kilovolts corrections are a few parts in a thousand, and at tens of kilovolts they reach the percent level. The criterion is not “modern physics therefore relativity” but the size of the correction compared with the target uncertainty: with five-percent experimental uncertainty a part-per-thousand correction is negligible, while part-per-thousand precision requires relativistic momentum. Photon energy, Compton scattering, and fast-electron diffraction need the relativistic energy–momentum relation from the start.

### 深度問題八：為何重複量度不能消除系統誤差 Deep Question 8: Why Repetition Cannot Remove Systematic Error

重複量度平均只能壓低隨機散布，若電壓表校準偏高百分之二、極板間距量錯或地磁場未扣除，每次讀數都會同方向偏移，平均值只會更精確地錯。消除系統誤差需要改變條件：反向磁場、交換儀器、改變量度順序、使用獨立方法或量度已知標準。報告中把標準差除以根號次數後宣稱總不確定度很小，卻不列系統項，是本科實驗最常見的過度自信來源。

Averaging repetitions only suppresses random scatter; if a voltmeter reads two percent high, plate separation is measured incorrectly, or the geomagnetic field is not subtracted, every reading shifts in the same direction and the mean becomes more precisely wrong. Removing systematic error requires changing conditions: reversing the field, swapping instruments, altering measurement order, using an independent method, or measuring a known standard. Dividing a standard deviation by the square root of the count and claiming tiny total uncertainty without listing systematic terms is the most common source of overconfidence in undergraduate work.

### 深度問題九：模型擬合的權重應如何決定 Deep Question 9: How Should Fitting Weights Be Chosen

權重應反映每個數據點的不確定度，而不是研究者對某點的喜好；電流很小、接近噪聲底的點通常不確定度較大，峰位置由寬峰估計的點也應較低權重。若所有點不確定度相近，未加權最小二乘是合理起點，但必須檢查殘差是否隨自變量改變大小。任意刪除不合模型點或事後調整權重使直線通過預期值，會破壞擬合的證據價值，任何調整都要有儀器或程序上的理由並完整記錄。

Weights should reflect each point's uncertainty, not the researcher's preference for a point; points with tiny current near the noise floor usually carry larger uncertainty, and peak positions estimated from broad peaks deserve lower weight. If all points have similar uncertainty, unweighted least squares is a reasonable starting point, but residuals must be checked for changing magnitude with the independent variable. Arbitrarily deleting points that disobey a model or adjusting weights afterwards to make a line pass through an expected value destroys the evidential value of fitting, so any adjustment needs an instrumental or procedural reason and full documentation.

### 深度問題十：實驗結果與公認值不符時應先做甚麼 Deep Question 10: What To Do First When a Result Disagrees with the Accepted Value

第一步不是修改數據，而是重算單位、符號、級次、校準因子與公式適用條件，因為數量級錯誤常來自奈米與微米、頻率與波長、峰距與峰位置的混淆。第二步檢查原始記錄與殘差圖，尋找漂移、異常點與未記錄的條件改變。第三步設計一個能區分假設的對照量度，例如反向磁場或更換濾光片；只有在這些檢查後，才討論新物理或模型失效，而且結論強度必須與不確定度相稱。

The first step is not to modify data but to recheck units, signs, grating orders, calibration factors, and conditions for formula validity, because order-of-magnitude errors often come from confusing nanometres with micrometres, frequency with wavelength, or peak spacing with peak position. The second step examines raw records and residual plots for drift, outliers, and unrecorded condition changes. The third step designs a control measurement that distinguishes hypotheses, such as reversing a magnetic field or changing a filter; only after these checks should new physics or model failure be discussed, and the strength of any conclusion must match the uncertainty.

```mermaid
sequenceDiagram
    participant S as Student 學生
    participant L as Lamp 光源
    participant C as Cathode 陰極
    participant A as Anode 陽極
    participant M as Meter 電表
    S->>L: Select filter 選濾光片
    L->>C: Photons hν 光子入射
    C->>A: Photoelectrons 光電子
    S->>A: Sweep retarding voltage 掃描減速電壓
    A->>M: Current falls 電流下降
    M-->>S: Record I-V curve 記錄電流電壓曲線
    S->>S: Fit stopping potential 擬合截止電壓
```

## 五個深度探討 Five Deep Dives

### Deep Dive 1：光電效應的電流—電壓曲線形狀 Deep Dive 1: Shape of the Photoelectric Current–Voltage Curve

理想教科書圖把截止點畫成銳角，但真實電流—電壓曲線是平滑彎曲的，因為光電子離開表面時能量與方向都有分布，只有垂直於表面的動能分量能克服減速電場。溫度使費米分布尾部伸展，表面不同晶面功函數不同，散射光又在陽極產生反向光電流，於是淨電流為零的位置不等於最快電子停止的位置。成熟的分析應說明判定準則，例如外推曲線陡峭段、擬合模型或使用電流降至某比例的位置，並測試不同準則對斜率的影響。

Ideal textbook diagrams draw the stopping point as a sharp corner, but a real current–voltage curve bends smoothly because photoelectrons leave the surface with distributions of energy and direction, and only the kinetic-energy component normal to the surface overcomes the retarding field. Temperature extends the tail of the Fermi distribution, different crystal facets have different work functions, and scattered light produces a reverse photocurrent at the anode, so the point of zero net current is not where the fastest electrons stop. Mature analysis states the judging criterion, such as extrapolating the steep section, fitting a model, or using the point where current falls to a stated fraction, and tests how different criteria affect the slope.

濾光片的帶寬也會影響斜率。汞燈譜線本身尖銳，但濾光片可能漏過鄰近譜線或連續背景，實際入射頻率便不是標籤上單一數值；若漏光比例隨濾光片而變，截止電壓會被最高頻率成分主導，因為最快電子決定截止端。檢查方法是記錄光源光譜、使用單色儀、或在相同標稱頻率下更換濾光片組合，觀察截止電壓是否穩定。這些細節解釋了為何不同組別用同一方程卻得到不同斜率。

Filter bandwidth also affects the slope. Mercury lamp lines are sharp, but a filter may leak neighbouring lines or continuum background, so the actual incident frequency is not the single number on its label; if leakage varies between filters, the stopping potential is dominated by the highest-frequency component because the fastest electrons determine the stopping end. Checks include recording the source spectrum, using a monochromator, or changing filter combinations at the same nominal frequency to see whether stopping potential is stable. These details explain why different groups using the same equation obtain different slopes.

### Deep Dive 2：弗朗克—赫茲管的溫度與碰撞統計 Deep Dive 2: Temperature and Collision Statistics in the Franck–Hertz Tube

弗朗克—赫茲峰谷的清晰度是碰撞統計的結果。電子平均自由程太長時，許多電子未碰撞便到達柵極，電流下降不明顯；平均自由程太短時，電子在低能區已多次彈性散射，方向與能量分布變寬，峰谷被抹平。管溫控制汞蒸氣壓，進而控制平均自由程，因此同一支管在不同溫度下峰形差異很大；報告應記錄爐溫穩定時間與掃描方向，並避免在溫度仍漂移時取數據。

The clarity of Franck–Hertz peaks and dips is a result of collision statistics. When the electron mean free path is too long, many electrons reach the grid without colliding and the current drop is weak; when it is too short, electrons scatter elastically many times at low energy, broadening direction and energy distributions and smearing the peaks. Tube temperature controls mercury vapour pressure and hence mean free path, so one tube can show very different peak shapes at different temperatures; reports should record oven stabilisation time and scan direction and avoid taking data while temperature is still drifting.

減速電壓同樣影響對比度。減速太小，失去激發能的電子仍能到達陽極，谷不深；減速太大，正常電子也被擋住，整體電流低且噪聲相對大。最佳設定是訊號處理問題而非物理常數，學生應在固定其他條件下掃描減速電壓，選擇峰谷可分辨且峰距穩定的範圍。氖管版本常用於教學，因為發光層可視化激發位置，但氖的能級結構與汞不同，不能把汞的四點九電子伏特套用到氖。

Retarding voltage likewise affects contrast. If retardation is too small, electrons that lost excitation energy still reach the anode and dips are shallow; if too large, normal electrons are also blocked, total current is low, and noise is relatively large. The best setting is a signal-processing question rather than a physical constant, and students should scan retarding voltage with other conditions fixed to choose a range where peaks are resolvable and spacing is stable. Neon tubes are common in teaching because glowing layers visualise excitation positions, but neon's level structure differs from mercury's and the 4.9 electronvolts of mercury must not be transferred to neon.

```mermaid
stateDiagram-v2
    [*] --> Accelerating 加速中
    Accelerating --> Elastic 彈性碰撞: K below threshold 低於閾值
    Elastic --> Accelerating: Little energy loss 幾乎不失能
    Accelerating --> Exciting 激發汞原子: K reaches threshold 達到閾值
    Exciting --> Slowed 減速: Loses 4.9 eV 失去能量
    Slowed --> Accelerating: Re-accelerated 重新加速
    Slowed --> Collected 被收集: Crosses retarding field 越過減速場
    Collected --> [*]
```

### Deep Dive 3：油滴量度的布朗運動與選擇效應 Deep Dive 3: Brownian Motion and Selection Effects in Oil-Drop Measurement

油滴愈小，布朗運動相對愈明顯，計時起訖位置的隨機抖動直接轉化為速度不確定度；油滴愈大，下落太快又難以準確計時，且蒸發與形狀變化更明顯。實驗者自然偏好大小適中、帶電量低、能長時間追蹤的油滴，這種選擇本身會影響樣本分布。若只報告成功追蹤的油滴而不說明放棄準則，讀者無法判斷結果是否被選擇效應推向預期整數倍。

The smaller an oil drop, the more prominent Brownian motion becomes, and random jitter at timing start and end points converts directly into velocity uncertainty; the larger the drop, the faster it falls and the harder accurate timing becomes, with evaporation and shape changes also more obvious. Experimenters naturally prefer drops of moderate size, low charge, and long trackability, and this selection itself affects the sample distribution. If only successfully tracked drops are reported without abandonment criteria, readers cannot judge whether selection effects pushed results toward expected integer multiples.

現代重做油滴實驗可使用攝像與自動追蹤，減少人手計時偏誤，並保存完整軌跡供再分析。分析時應把每滴的多次下落與上升配對，檢查電荷是否在中途改變，估計黏度與溫度不確定度，並以模擬測試估計程序在已知基本電荷下能否無偏回收。歷史爭議的教訓不是「名人也會錯」這麼簡單，而是選擇、排除與停止規則必須在看見結果前盡量訂明。

A modern repetition of the oil-drop experiment can use video and automated tracking to reduce manual timing bias and preserve complete trajectories for reanalysis. Analysis should pair repeated falls and rises of each drop, check whether charge changed midway, estimate viscosity and temperature uncertainties, and test by simulation whether the estimation procedure recovers a known elementary charge without bias. The lesson of the historical controversy is not simply that famous scientists can err, but that selection, exclusion, and stopping rules should be specified as far as possible before seeing results.

### Deep Dive 4：光譜分辨本領與線寬 Deep Dive 4: Spectroscopic Resolving Power and Line Width

光柵的理論分辨本領等於級次乘以受照刻線數，但實際分辨受狹縫寬度、光學像差、探測器像素與譜線本身寬度限制。氫巴耳末線在教學光譜儀中看似單線，精密量度卻包含精細結構與同位素位移；把峰值位置當作單一波長時，必須說明儀器線形是否對稱。校準線與未知線使用相同狹縫與掃描設定，才能讓部分線形偏差互相抵消。

A grating's theoretical resolving power equals the order multiplied by the number of illuminated grooves, but practical resolution is limited by slit width, optical aberrations, detector pixels, and the intrinsic width of spectral lines. Hydrogen Balmer lines look single in a teaching spectrometer, yet precise measurement contains fine structure and isotope shifts; when a peak position is treated as one wavelength, the symmetry of the instrument line shape must be discussed. Using identical slit and scan settings for calibration and unknown lines lets some line-shape biases cancel.

波長量度的不確定度傳播到里德伯常數時並非一比一，因為公式含能級差因子；用多條巴耳末線共同擬合可降低隨機誤差，但若校準函數有共同偏差，多條線不會自動消除。較好的設計是交替量度校準線與氫線，左右兩個方向掃描以抵消回程誤差，並把每條線推得的里德伯常數分別列出，檢查是否隨波長呈趨勢。趨勢存在時，問題多半在校準而非原子物理。

Uncertainty in wavelength does not propagate one-to-one into the Rydberg constant because the formula contains level-difference factors; fitting several Balmer lines together reduces random error, but a common bias in the calibration function is not removed automatically by using more lines. A better design alternates calibration and hydrogen lines, scans in both directions to cancel backlash, and lists the Rydberg constant inferred from each line separately to check for a trend with wavelength. When a trend exists, the problem usually lies in calibration rather than atomic physics.

### Deep Dive 5：電子束實驗中的地磁場與空間電荷 Deep Dive 5: Geomagnetic Field and Space Charge in Electron-Beam Experiments

地磁場約為數十微特斯拉，與教學亥姆霍茲線圈產生的毫特斯拉磁場相比並非永遠可忽略，尤其在低磁場、大半徑條件下可造成百分量級偏差。由於地磁場方向固定，旋轉裝置或反向線圈電流時其影響符號不同，比較兩種配置可估計並修正。報告應記錄裝置方位與線圈電流方向，而不是只寫磁場大小；磁場是向量，忽略方向正是許多偏差的來源。

The geomagnetic field is tens of microteslas and is not always negligible compared with the millitesla fields of teaching Helmholtz coils, especially at low field and large radius where it can cause percent-level bias. Because its direction is fixed, rotating the apparatus or reversing coil current changes the sign of its effect, and comparing configurations allows estimation and correction. Reports should record apparatus orientation and coil-current direction rather than only field magnitude; the magnetic field is a vector, and ignoring direction is the source of many biases.

空間電荷使電子束自我排斥，束流愈大、電子愈慢，擴散愈嚴重，發光軌跡邊緣愈模糊，半徑讀數便依賴主觀判定。降低燈絲電流、提高加速電壓、縮短漂移距離都可減輕影響，但也會改變訊號強度與相對論修正。學生應在不同束流下重複量度並外推至低電流極限，或至少證明半徑讀數在所用電流範圍內穩定；這是把「看起來清楚」轉化為量化證據的例子。

Space charge makes an electron beam repel itself; larger beam current and slower electrons produce stronger spreading, blurrier glowing-track edges, and radius readings that depend on subjective judgement. Reducing filament current, raising accelerating voltage, and shortening drift distance all lessen the effect but also change signal strength and relativistic correction. Students should repeat measurements at different beam currents and extrapolate toward the low-current limit, or at least show that radius readings are stable over the current range used; this exemplifies turning “looks clear” into quantitative evidence.

```mermaid
flowchart LR
    A[原始讀數 Raw readings] --> B[校準 Calibration]
    B --> C[修正 Corrections]
    C --> D[模型擬合 Model fit]
    D --> E[殘差檢查 Residual check]
    E -->|有趨勢 Trend found| B
    E -->|隨機散布 Random scatter| F[不確定度合成 Combine uncertainty]
    F --> G[物理詮釋 Physical interpretation]
```

## 十道編號詳解 Ten Numbered Solutions

### 詳解 1：由加速電壓與軌跡半徑求荷質比 Solution 1: Charge-to-Mass Ratio from Voltage and Radius

電子由靜止經二百伏特加速，在一點二毫特斯拉均勻磁場中作半徑四點零厘米的圓周運動。由能量守恆得電子動能等於電荷乘電壓，由磁力提供向心力得動量等於電荷、磁場與半徑之積，消去速率後荷質比等於二倍電壓除以磁場平方與半徑平方之積。代入數字得約一點七四乘十的十一次方庫侖每千克，與公認值一點七五九乘十的十一次方相差約百分之一點三，在教學實驗合理範圍內；若地磁場未修正，這個差異方向還要結合裝置方位判斷。

An electron accelerated from rest through 200 volts moves in a circle of radius 4.0 centimetres in a uniform field of 1.2 milliteslas. Energy conservation gives kinetic energy equal to charge times voltage, and magnetic force providing centripetal force gives momentum equal to charge times field times radius; eliminating speed, the charge-to-mass ratio equals twice the voltage divided by the product of field squared and radius squared. Substituting gives about $1.74\times10^{11}$ coulombs per kilogram, about 1.3 percent from the accepted $1.759\times10^{11}$, within a reasonable teaching range; if the geomagnetic field is uncorrected, the direction of this difference must be judged with apparatus orientation.

$$
\frac{e}{m_e}=\frac{2(200)}{(1.2\times10^{-3})^2(0.040)^2}=1.74\times10^{11}\ {\rm C\,kg^{-1}}
$$

### 詳解 2：由兩點截止電壓估計普朗克常數 Solution 2: Estimating Planck's Constant from Two Stopping Potentials

某陰極在頻率五點五乘十的十四次方赫茲時截止電壓為零點四二伏特，在八點零乘十的十四次方赫茲時為一點四五伏特。斜率等於電壓差一點零三伏特除以頻率差二點五乘十的十四次方赫茲，即四點一二乘十的負十五次方伏特秒；乘基本電荷得普朗克常數約六點六零乘十的負三十四次方焦耳秒。截距給出的有效功函數約一點八五電子伏特，但接觸電勢未修正時不能把它直接宣稱為陰極材料的功函數，正式分析亦應使用多點擬合而非只用兩點。

A cathode has stopping potential 0.42 volts at frequency $5.5\times10^{14}$ hertz and 1.45 volts at $8.0\times10^{14}$ hertz. The slope is the voltage difference of 1.03 volts divided by the frequency difference of $2.5\times10^{14}$ hertz, namely $4.12\times10^{-15}$ volt-seconds; multiplying by the elementary charge gives Planck's constant of about $6.60\times10^{-34}$ joule-seconds. The intercept gives an effective work function near 1.85 electronvolts, but without contact-potential correction it must not be claimed directly as the cathode material's work function, and formal analysis should use a multi-point fit rather than only two points.

$$
\frac{h}{e}=\frac{1.45-0.42}{(8.0-5.5)\times10^{14}}=4.12\times10^{-15}\ {\rm V\,s},\qquad h=6.60\times10^{-34}\ {\rm J\,s}
$$

### 詳解 3：功函數與最長入射波長 Solution 3: Work Function and Maximum Incident Wavelength

若某表面有效功函數為二點三電子伏特，光子能量至少要等於此值才能產生光電子。利用光子能量等於一千二百四十電子伏特奈米除以波長奈米數，最長波長約為五百三十九奈米，屬於綠光；波長更長的紅光即使強度很高，在單光子圖像下也不能使電子逃逸，只會增加加熱。閾頻率等於光速除以此波長，約五點五六乘十的十四次方赫茲，報告時要註明功函數受表面狀態影響，不是普適常數。

If a surface has effective work function 2.3 electronvolts, photon energy must at least equal this value to produce photoelectrons. Using photon energy equal to 1240 electronvolt-nanometres divided by wavelength in nanometres, the maximum wavelength is about 539 nanometres, in the green; longer-wavelength red light, however intense, cannot liberate electrons in the single-photon picture and only adds heating. The threshold frequency is the speed of light divided by this wavelength, about $5.56\times10^{14}$ hertz, and reports should note that work function depends on surface condition and is not a universal constant.

$$
\lambda_{\max}=\frac{1240\ {\rm eV\,nm}}{2.3\ {\rm eV}}=539\ {\rm nm},\qquad \nu_0=\frac{c}{\lambda_{\max}}=5.56\times10^{14}\ {\rm Hz}
$$

### 詳解 4：弗朗克—赫茲峰位置擬合 Solution 4: Fitting Franck–Hertz Peak Positions

量得四個電流峰位於十點六、十五點四、二十點三與二十五點一伏特。相鄰間隔分別為四點八、四點九與四點八伏特，用首末峰估計平均峰距等於十四點五除以三，即四點八三伏特，對應激發能約四點八三電子伏特，接近汞四點八九電子伏特共振能級。第一峰不在四點九伏特並不矛盾，因為接觸電勢與電子初速造成整體偏移；正式報告應對峰序號作線性回歸並報告斜率不確定度與殘差。

Four current peaks are measured at 10.6, 15.4, 20.3, and 25.1 volts. Adjacent spacings are 4.8, 4.9, and 4.8 volts, and using first and last peaks the mean spacing is 14.5 divided by 3, namely 4.83 volts, corresponding to excitation energy near 4.83 electronvolts, close to mercury's 4.89-electronvolt resonance level. The first peak not lying at 4.9 volts is no contradiction because contact potential and initial electron speeds shift the whole pattern; a formal report should regress peak position on peak index and report slope uncertainty and residuals.

$$
\Delta V=\frac{25.1-10.6}{3}=4.83\ {\rm V},\qquad E_{\rm ex}\approx4.83\ {\rm eV}
$$

### 詳解 5：油滴半徑與電荷估計 Solution 5: Estimating Oil-Drop Radius and Charge

設空氣黏度為一點八一乘十的負五次方帕秒，油與空氣密度差為每立方米九百千克，油滴無電場下落終端速度為每秒零點一零毫米。由斯托克斯阻力與有效重力平衡得半徑約零點九六微米。若電場為每米十萬伏特時油滴以每秒零點零五毫米上升，電荷等於六派乘黏度、半徑與下落加上升速度之和，再除以電場，結果約四點九乘十的負十九次方庫侖，接近三倍基本電荷。此估計未作滑移修正，半徑如此小時修正不可忽略，正式結果必須包含它與溫度對黏度的影響。

Take air viscosity as $1.81\times10^{-5}$ pascal-seconds, oil–air density difference as 900 kilograms per cubic metre, and field-free terminal fall speed as 0.10 millimetres per second. Balancing Stokes drag against effective weight gives radius near 0.96 micrometres. If the drop rises at 0.05 millimetres per second in a field of $1.0\times10^5$ volts per metre, charge equals six pi times viscosity, radius, and the sum of fall and rise speeds, divided by field, giving about $4.9\times10^{-19}$ coulombs, close to three elementary charges. This estimate omits slip correction, which cannot be neglected at such a small radius, and a formal result must include it and the temperature dependence of viscosity.

$$
r=\sqrt{\frac{9\eta v_f}{2(\rho_{\rm oil}-\rho_{\rm air})g}}\approx9.6\times10^{-7}\ {\rm m},\qquad q=\frac{6\pi\eta r(v_f+v_r)}{E}\approx4.9\times10^{-19}\ {\rm C}
$$

### 詳解 6：由氫貝塔線求里德伯常數 Solution 6: Rydberg Constant from the Hydrogen Beta Line

氫貝塔線對應電子由第四能級落回第二能級，量得波長為四百八十六點一奈米。波數等於里德伯常數乘四分之一減十六分之一，即十六分之三倍里德伯常數；因此里德伯常數等於一除以波長與十六分之三之積。代入得約一點零九七乘十的七次方每米，與公認值接近。若只用一條線，校準偏差會全部進入結果；用阿爾法、貝塔、伽馬三線共同擬合並比較各自推得值，才能檢查波長相關偏差。

The hydrogen beta line corresponds to an electron falling from the fourth level to the second, with measured wavelength 486.1 nanometres. Wavenumber equals the Rydberg constant times one quarter minus one sixteenth, namely three sixteenths of the Rydberg constant; hence the constant equals one divided by the product of wavelength and three sixteenths. Substitution gives about $1.097\times10^7$ per metre, close to the accepted value. With only one line, calibration bias enters the result entirely; fitting alpha, beta, and gamma lines together and comparing values inferred from each checks wavelength-dependent bias.

$$
R_\infty=\frac{1}{(486.1\times10^{-9})(1/4-1/16)}=1.097\times10^7\ {\rm m^{-1}}
$$

### 詳解 7：光柵衍射角與級次 Solution 7: Grating Diffraction Angles and Orders

每毫米六百線的光柵，刻線間距等於一毫米除以六百，即一點六六七微米。氫阿爾法線波長六百五十六點三奈米，一級衍射正弦等於波長除以間距，約零點三九四，角度約二十三點二度；二級正弦約零點七八八，角度約五十二點零度；三級正弦大於一，不存在。量度時要分辨正負級次與零級位置，並檢查其他波長的一級線是否與目標二級線重疊，必要時加濾光片。

For a grating with 600 lines per millimetre, groove spacing is one millimetre divided by 600, namely 1.667 micrometres. For hydrogen alpha at 656.3 nanometres, the sine of the first-order angle is wavelength divided by spacing, about 0.394, giving 23.2 degrees; second order has sine about 0.788, giving 52.0 degrees; third order would require sine greater than one and does not exist. Measurement must distinguish positive and negative orders and the zero-order position, and check whether first-order lines of other wavelengths overlap the target second order, adding filters when necessary.

$$
d=\frac{1\ {\rm mm}}{600}=1.667\ \mu{\rm m},\qquad \sin\theta_1=\frac{0.6563}{1.667}=0.394,\quad \theta_1=23.2^\circ
$$

### 詳解 8：荷質比的不確定度傳播 Solution 8: Uncertainty Propagation for Charge-to-Mass Ratio

荷質比正比於加速電壓、反比於磁場平方與半徑平方，因此磁場與半徑的相對不確定度在傳播時要乘二。若電壓相對不確定度為百分之零點五、磁場為百分之一、半徑為百分之一點五，且三者獨立，總相對不確定度等於零點五平方、二平方與三平方之和的平方根，約百分之三點六。半徑項主導結果，改進重點應放在軌跡邊緣判定與磁場校準，而不是把電壓表換成更多位數的型號。

The charge-to-mass ratio is proportional to accelerating voltage and inversely proportional to field squared and radius squared, so relative uncertainties in field and radius are doubled during propagation. If voltage relative uncertainty is 0.5 percent, field 1 percent, and radius 1.5 percent, all independent, total relative uncertainty is the square root of $0.5^2+2^2+3^2$, about 3.6 percent. The radius term dominates, so improvement should focus on track-edge judgement and field calibration rather than replacing the voltmeter with a model showing more digits.

$$
\frac{u_{e/m}}{e/m}=\sqrt{(0.005)^2+(2\times0.010)^2+(2\times0.015)^2}=0.036
$$

### 詳解 9：電子衍射波長與布拉格角 Solution 9: Electron Diffraction Wavelength and Bragg Angle

一百電子伏特電子的德布羅意波長可用近似公式一點二二七除以電壓平方根奈米計算，得零點一二二七奈米。若晶面間距為零點二零三奈米，一級布拉格條件給出掠射角正弦等於波長除以二倍間距，約零點三零二，角度約十七點六度；散射角的定義與掠射角不同，報告圖示必須標明。Davisson and Germer (1927) 的重要性在於角度位置定量符合波長預言，而不只是看見一個亮斑。

The de Broglie wavelength of a 100-electronvolt electron can be calculated from the approximation 1.227 divided by the square root of voltage, in nanometres, giving 0.1227 nanometres. If crystal-plane spacing is 0.203 nanometres, the first-order Bragg condition gives the sine of the glancing angle as wavelength divided by twice the spacing, about 0.302, so the angle is near 17.6 degrees; scattering angle is defined differently from glancing angle and must be labelled in report diagrams. The importance of Davisson and Germer (1927) lies in angular positions quantitatively matching the wavelength prediction, not merely in seeing a bright spot.

$$
\lambda=\frac{1.227}{\sqrt{100}}\ {\rm nm}=0.1227\ {\rm nm},\qquad \sin\theta=\frac{\lambda}{2d}=0.302,\quad \theta=17.6^\circ
$$

### 詳解 10：康普頓散射的能量轉移 Solution 10: Energy Transfer in Compton Scattering

一百千電子伏特光子波長約十二點四皮米，與近似靜止的自由電子作九十度散射時，波長增加康普頓波長二點四二六皮米，散射光子波長約十四點八三皮米，能量約八十三點六千電子伏特。能量守恆給出反衝電子動能約十六點四千電子伏特。經典湯姆森散射預言波長不變，量到的移動因此直接支持光子帶有動量；實際原子中電子有束縛能，低能光子時不能把所有電子都當作自由電子。

A 100-kiloelectronvolt photon has wavelength near 12.4 picometres, and after scattering at ninety degrees from an approximately stationary free electron its wavelength increases by the Compton wavelength of 2.426 picometres, giving scattered wavelength near 14.83 picometres and energy near 83.6 kiloelectronvolts. Energy conservation gives recoil-electron kinetic energy near 16.4 kiloelectronvolts. Classical Thomson scattering predicts no wavelength change, so the measured shift directly supports photons carrying momentum; in real atoms electrons are bound, and at low photon energy not all electrons can be treated as free.

$$
\Delta\lambda=\frac{h}{m_ec}(1-\cos90^\circ)=2.426\ {\rm pm},\qquad K_e=100-83.6=16.4\ {\rm keV}
$$

```mermaid
timeline
    title Modern physics laboratory milestones 現代物理實驗里程碑
    1897 : Thomson electron charge-to-mass ratio 電子荷質比
    1905 : Einstein photoelectric explanation 光電效應解釋
    1913 : Bohr hydrogen model 氫原子模型
    1913 : Millikan oil drop 油滴實驗
    1914 : Franck-Hertz excitation 弗朗克赫茲激發
    1916 : Millikan photoelectric precision 光電精密量度
    1923 : Compton scattering 康普頓散射
    1927 : Electron diffraction 電子衍射
```

## 總結與自學路徑 Conclusion and Self-Study Path

完成這組實驗後，學生應能用一句話說清每個裝置量到甚麼、模型假設甚麼、最主要系統誤差來自哪裡。光電效應量斜率而非單點電壓，弗朗克—赫茲量峰距而非第一峰絕對位置，油滴量電荷分布與跳躍而非單滴奇蹟，光譜量校準後波長而非眼睛看到的顏色，電子束量向量磁場中的軌跡而非只讀線圈電流。把這五句寫進報告結論，通常比堆砌歷史年份更能顯示理解。

After completing this set of experiments, students should be able to state in one sentence what each apparatus measures, what the model assumes, and where the main systematic error arises. The photoelectric effect measures a slope rather than a single voltage, Franck–Hertz measures peak spacing rather than absolute first-peak position, the oil drop measures charge distributions and jumps rather than a single-drop miracle, spectroscopy measures calibrated wavelength rather than colour seen by eye, and the electron beam measures a trajectory in a vector magnetic field rather than merely coil current. Putting these five sentences into a report conclusion usually shows understanding better than piling up historical years.

自學時建議先重做本檔案十道詳解並遮住答案檢查單位，再選一個實驗寫出完整不確定度預算表，最後閱讀原始論文的圖表與方法段落，比較作者如何處理異常點。進階方向包括以攝像追蹤油滴、以光電二極管陣列記錄光譜、以數值擬合代替人手讀峰；但自動化不能代替校準與模型檢查，軟件輸出愈多位小數，愈要追問輸入假設。現代物理實驗的真正成果，是學會讓數字接受質疑。

For self-study, first redo the ten solutions in this file with answers covered and check units, then choose one experiment and write a complete uncertainty budget table, and finally read the figures and methods sections of original papers to compare how authors handled outliers. Advanced directions include video tracking of oil drops, photodiode-array spectroscopy, and numerical fitting instead of manual peak reading; but automation cannot replace calibration and model checking, and the more decimal places software prints, the more its input assumptions must be questioned. The real outcome of a modern physics laboratory is learning to let numbers withstand scrutiny.

## References 參考文獻

- Balmer, J. J. (1885). Notiz über die Spectrallinien des Wasserstoffs. *Annalen der Physik und Chemie*, 261(5), 80–87.
- Bohr, N. (1913). On the constitution of atoms and molecules. *Philosophical Magazine*, 26(151), 1–25.
- Compton, A. H. (1923). A quantum theory of the scattering of X-rays by light elements. *Physical Review*, 21(5), 483–502.
- Cunningham, E. (1910). On the velocity of steady fall of spherical particles through fluid medium. *Proceedings of the Royal Society A*, 83(563), 357–365.
- Davisson, C., and Germer, L. H. (1927). Diffraction of electrons by a crystal of nickel. *Physical Review*, 30(6), 705–740.
- Einstein, A. (1905). Über einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt. *Annalen der Physik*, 322(6), 132–148.
- Franck, J., and Hertz, G. (1914). Über Zusammenstöße zwischen Elektronen und den Molekülen des Quecksilberdampfes und die Ionisierungsspannung desselben. *Verhandlungen der Deutschen Physikalischen Gesellschaft*, 16, 457–467.
- Franklin, A. (1997). Millikan's oil-drop experiments. *Chemical Educator*, 2(1), 1–14.
- Millikan, R. A. (1913). On the elementary electrical charge and the Avogadro constant. *Physical Review*, 2(2), 109–143.
- Millikan, R. A. (1916). A direct photoelectric determination of Planck's “h”. *Physical Review*, 7(3), 355–388.
- Planck, M. (1901). Über das Gesetz der Energieverteilung im Normalspectrum. *Annalen der Physik*, 309(3), 553–563.
- Rydberg, J. R. (1888). Recherches sur la constitution des spectres d'émission des éléments chimiques. *Kongliga Svenska Vetenskaps-Akademiens Handlingar*, 23(11), 1–155.
- Thomson, J. J. (1897). Cathode rays. *Philosophical Magazine*, 44(269), 293–316.
- Bevington, P. R., and Robinson, D. K. (2003). *Data Reduction and Error Analysis for the Physical Sciences* (3rd ed.). McGraw-Hill.
- Melissinos, A. C., and Napolitano, J. (2003). *Experiments in Modern Physics* (2nd ed.). Academic Press.
- Taylor, J. R. (1997). *An Introduction to Error Analysis* (2nd ed.). University Science Books.
