# MSPY 6810 — Heavy Ion Collision Physics 重離子碰撞物理

> MSc Physics Elective | HKUST MSPY 6810 | Quark-gluon plasma, relativistic heavy-ion collisions, collective phenomena, QGP probes
> 理學碩士物理選修｜夸克—膠子等離子體、相對論性重離子碰撞、集體現象與 QGP 探針
> Bilingual deep self-study notes · 中英對照深度自學檔案

本課研究的問題可以濃縮成一句話：當兩個原子核以接近光速相撞，普通強子物質被壓縮加熱到色禁閉失效時，形成的夸克—膠子等離子體（quark-gluon plasma, QGP）究竟是甚麼狀態的物質？它不是課本想像中自由夸克與膠子的稀薄氣體，而是一種在約 $10^{-23}$ 秒內迅速膨脹、冷卻、強子化的強耦合液體。實驗上我們永遠不能直接「看見」它，只能從末態數以千計的強子、光子、輕子對與噴注反推其溫度、黏度、狀態方程與輸運係數。這種由末態反推初態與中間態的逆問題，正是本課的智力核心：每一個觀測量都是一次帶噪聲的層析掃描，物理學家的任務是把幾十種探針拼成自洽的時空圖像。
The central question is what matter becomes when colour confinement melts in an ultra-relativistic nuclear collision. The answer emerging from RHIC and the LHC is not a weakly interacting gas but a strongly coupled, rapidly expanding liquid whose properties must be inferred, tomographically, from final-state hadrons, photons, dileptons and jets.

學習路線建議分四層：第一層是 QCD 熱力學與相圖，知道 $T_c\approx156$ MeV 的跨越（crossover）是甚麼意思；第二層是碰撞幾何與初態，理解參與者偏心率如何播下集體流的種子；第三層是相對論黏性流體力學，理解壓力梯度如何把空間各向異性轉化為動量各向異性；第四層是硬探針，包括噴注淬火、重夸克擴散、夸克偶素熔解與電磁輻射，它們在不同時間尺度上取樣介質。四層缺一不可：沒有狀態方程，流體模型無從閉合；沒有初態漲落，三角流 $v_3$ 無法解釋；沒有硬探針，流體圖像便缺乏獨立驗證。

---

## 一、核心心智模型（5 個）

### 模型 1：QGP 是強耦合近完美流體，不是弱耦合氣體
**QGP is a strongly coupled near-perfect fluid, not a weakly coupled gas.**

早期微擾 QCD 圖像預期在 $T\gg\Lambda_{\rm QCD}$ 時耦合 $\alpha_s$ 變小，QGP 應像氣體一樣自由膨脹，橢圓流 $v_2$ 應該很小。但 RHIC 在 2005 年公布的結果恰恰相反：$v_2$ 大到接近理想流體力學的上限，意味著介質在約 1 fm/$c$ 內已達到局域平衡、平均自由程極短。Kovtun 2005 由 AdS/CFT 提出 $\eta/s\ge 1/(4\pi)\approx0.08$ 的猜想下限，而唯象提取給出 $\eta/s\approx0.1$–$0.2$，即剪切黏度與熵密度之比接近量子下限。用日常語言說，這滴「夸克湯」流動得比水更順滑，是已知最完美的液體之一。這個模型改變了整個領域的研究範式：問題不再是「有沒有集體行為」，而是「黏度隨溫度如何變化、體黏度峰值在哪裡」。
The large elliptic flow at RHIC showed the plasma thermalises within about 1 fm/$c$ and flows almost without friction, with $\eta/s$ close to the conjectured quantum bound $1/(4\pi)$.

注意「完美」不等於「無黏度」：$\eta/s$ 的溫度依賴、體黏度 $\zeta/s$ 在 $T_c$ 附近的峰值、以及二階輸運係數都會在精確數據中留下指紋。把 QGP 想成液體，是為了提醒自己：集體模（聲波、擴散）比單粒子軌道更適合描述它的演化，正如描述水波不需要追蹤每個水分子。

### 模型 2：集體流是初態幾何的流體響應，是最靈敏的「形狀記憶」
**Collective flow is the hydrodynamic response to initial geometry.**

非中心碰撞中，兩個核的重疊區呈杏仁形，短軸方向壓力梯度更大，物質被更猛烈地推向平面內，於是末態粒子方位角分佈出現 $\cos2\phi$ 調制，即橢圓流 $v_2$。更一般地，初態能量密度的 $n$ 階偏心率 $\epsilon_n$ 經流體響應轉化為 $n$ 階流諧波 $v_n$，小偏心率時近似線性。三角流 $v_3$ 尤其關鍵：平均幾何對 $v_3$ 的貢獻為零，它完全來自逐事件的核子位置漲落，實驗卻測到清晰的 $v_3$，證明漲落真實存在且流體響應近乎線性。這就像把一滴墨水的初始形狀編碼進它擴散後的圖案——流諧波是初態的傅里葉指紋。
Flow harmonics are Fourier fingerprints of the initial geometry: $v_2$ from the almond shape, $v_3$ purely from event-by-event fluctuations, converted by pressure gradients into momentum anisotropy.

因此流數據同時約束三件事：初態模型（Glauber 還是色玻璃凝聚）、狀態方程的軟硬、以及黏度造成的阻尼。高階諧波 $v_4,v_5$ 對黏度更敏感，因為短波長結構被黏性抹平得更快；這正是多諧波聯合擬合能分離初態與輸運的原因。

### 模型 3：硬探針是介質的層析針，噴注重構能量損失
**Hard probes are tomographic needles: jets, heavy quarks and quarkonia sample the medium.**

碰撞最初的硬散射產生高橫動量部分子，它們穿越 QGP 時以碰撞與輻射方式損失能量，末態強子產額被壓低，核修正因子 $R_{AA}\approx0.2$（LHC 上 $p_T\approx10$ GeV 的帶電強子）。噴注淬火參數 $\hat q$ 量度單位路徑長度上的橫動量展寬，唯象值約為每飛米數 GeV$^2$ 量級，遠高於冷核物質。重夸克（粲、底）因質量大、形成時間與輻射死錐效應而損失較少，卻仍顯示 $R_{AA}(D)\approx0.4$ 並參與集體流，說明它們與介質強耦合、擴散係數 $D_s$ 很小。夸克偶素則像一組不同尺寸的溫度計：束縛越鬆、半徑越大的態（$\psi'$、$\Upsilon(2S)$）越早被色屏蔽熔解，緊湊的 $\Upsilon(1S)$ 存活最久，這就是「序貫熔解」。
Jets lose energy by collisions and medium-induced radiation; heavy quarks diffuse and flow; quarkonia melt sequentially according to their size and binding energy. Each probe samples a different time and length scale.

層析比喻的要點在於路徑長度依賴：平面外噴注穿越更厚的介質、損失更多，於是高 $p_T$ 粒子也帶有 $v_2$。把 $R_{AA}$、噴注子結構、重味流與夸克偶素壓低放在一起，才能把「介質有多密、多熱、耦合多強」三個問題分開回答。

### 模型 4：QCD 相圖由溫度與重子化學勢兩軸組織，臨界點是未解之謎
**The QCD phase diagram is organised by temperature and baryon chemical potential.**

格點 QCD 在 $\mu_B=0$ 處給出明確結論：禁閉—退禁閉不是一級相變，而是平滑跨越，贗臨界溫度 $T_c\approx156$ MeV，手徵對稱性近似恢復與退禁閉在同一溫區發生。沿 $\mu_B$ 軸向右，許多模型預言跨越線終止於一個二階臨界點，之後是一級相變線；但臨界點位置至今未定，原筆記寫的 $\mu_B\sim100$ MeV 只能視為模型猜測的量級，RHIC 能量掃描（Beam Energy Scan）正用淨質子漲落的高階累積量尋找它。化學凍結溫度 $T_{\rm ch}\approx156$ MeV 與 $T_c$ 幾乎重合，意味著強子產額在強子化瞬間即被「凍結」，之後只有彈性散射改變動量譜。
Lattice QCD establishes a smooth crossover at $\mu_B=0$ with $T_c\approx156$ MeV; a critical endpoint at finite $\mu_B$ is predicted by many models but not yet located, motivating the RHIC beam-energy scan.

理解相圖要分清三條線：跨越線（熱力學量快速變化但解析）、化學凍結線（產額固定）、動力學凍結線（動量譜固定，$T_{\rm fo}\approx100$ MeV）。三者不重合，恰恰記錄了系統從 QGP 到自由強子的冷卻歷史。

### 模型 5：整個碰撞是多階段級聯，每階段有專屬的有效理論
**A collision is a multi-stage cascade, each stage governed by its own effective theory.**

現代唯象框架（如 JETSCAPE、MUSIC 加強子級聯）把演化切成五段：初態（Glauber 或 IP-Glasma 給出能量密度與流速剖面）→ 預平衡（約 0.1–1 fm/$c$，動理學理論或 Glasma 場演化）→ 黏性流體力學（約 1–10 fm/$c$）→ 強子化與粒子化（Cooper–Frye 凍結面抽樣）→ 強子級聯（UrQMD/SMASH 的再散射與共振衰變）。每一段的近似都必須在交界處守恆能量動量與守恆荷。這個級聯圖像的價值在於把「模型不確定度」定位到具體階段：初態漲落譜、預平衡時長、$\eta/s(T)$ 曲線、切換溫度 $T_{\rm switch}$ 各自影響不同的觀測量組合，貝葉斯分析正是利用這種可分離性同時提取多個參數並給出後驗不確定度。
Initial state, pre-equilibrium, viscous hydrodynamics, particlisation and hadronic cascade form a chain of effective theories; Bayesian inference exploits the fact that different stages imprint on different observables.

```mermaid
flowchart LR
    A[初態幾何<br/>Glauber / CGC] --> B[預平衡<br/>Glasma / 動理學]
    B --> C[黏性流體<br/>η/s, ζ/s, EoS]
    C --> D[粒子化<br/>Cooper-Frye]
    D --> E[強子級聯<br/>再散射與衰變]
    E --> F[末態觀測量<br/>譜, v_n, HBT]
    A -.硬散射.-> G[噴注 / 重夸克 / 光子]
    G -.穿越介質.-> F
```

---

## 二、根本分歧（3 個）

### 分歧 1：完美流體圖像與微觀自由度之爭
流體力學的成功無可置疑：它同時描述 $v_2$、$v_3$、粒子譜與質量排序。但流體方程只含能量動量守恆與狀態方程，並不告訴我們微觀上究竟是夸克膠子準粒子、強耦合的色場、還是近 $T_c$ 時的強子共振氣體在承載熵。弱耦合動理學理論可以從第一原理算出 $\eta/s$，卻在 $T\sim2T_c$ 給出偏大值；全息對偶（AdS/CFT）給出接近下限的 $\eta/s$，但對應的是 $\mathcal N=4$ 超對稱楊—米爾斯理論，不是 QCD。分歧的實質是：流體行為的普適性掩蓋了微觀機制，兩種圖像在現有觀測量上近乎簡併。打破簡併需要對微觀結構敏感的探針，例如噴注子結構的介質響應、重夸克擴散的溫度依賴、以及電磁輻射率的絕對歸一化。
Hydrodynamics works superbly but is agnostic about microscopic degrees of freedom; weak-coupling kinetics and holography bracket the truth from opposite sides, and only microscopically sensitive probes can break the degeneracy.

| 立場 View | 核心主張 Claim | 弱點 Weakness |
|---|---|---|
| 流體唯象 Hydro phenomenology | 守恆律加狀態方程足以描述軟觀測量 | 不解釋自由度與熱化機制 |
| 弱耦合動理學 Weak-coupling kinetics | 準粒子散射可算輸運係數 | $T\sim2T_c$ 時 $\eta/s$ 偏大、熱化太慢 |
| 全息強耦合 Holography | $\eta/s=1/(4\pi)$、快速熱化 | 理論不是 QCD，無禁閉與手徵對稱破缺的真實結構 |

### 分歧 2：初態是 Glauber 幾何漲落還是色玻璃凝聚飽和物理
Glauber 模型把核看成核子的集合，參與者與二元碰撞數由幾何決定，漲落來自核子位置；色玻璃凝聚（CGC）則強調小 $x$ 膠子密度飽和，初態是強經典色場（Glasma），漲落來自色荷構型，飽和動量標度 $Q_s$ 隨核大小與能量增長。兩者都能擬合多重數與 $v_2$，但對偏心率漲落譜、$v_n$ 之間的關聯、以及小系統（p+Pb 甚至 p+p）中流的起源給出不同預言。更尖銳的問題是：小系統中觀測到的類流信號究竟是真流體響應，還是初態動量關聯的贗象？這直接關係到「QGP 能否在質子碰撞中形成」這一概念邊界。判別手段包括多粒子累積量 $v_2\{4\}$ 的符號、流與多重數的標度關係、以及噴注淬火在小系統中的缺席與否。
Glauber geometry and CGC saturation both fit bulk data but differ in fluctuation spectra and in whether small-system flow is genuine hydrodynamics or initial-state momentum correlations.

### 分歧 3：溫度提取的「多溫度」矛盾
直接光子譜斜率給出有效溫度 $T_{\rm eff}\approx200$–$300$ MeV，粒子產額比給出化學凍結溫度約 156 MeV，夸克偶素序貫熔解給出的又是另一組溫度標度。三者不一致並非實驗錯誤，而是因為光子在整個演化中連續輻射、且受徑向流藍移增寬，斜率溫度是時空平均加流速修正的結果；產額比記錄強子化瞬間；夸克偶素記錄其形成時間與熔解溫度的競爭。分歧提醒我們：「QGP 的溫度」不是一個數，而是一條隨時間下降的曲線 $T(\tau)$，每個探針是這條曲線的不同加權積分。誰把單一溫度當作全部真相，誰就會在數據之間製造假矛盾。正確做法是把輻射率、流速場與凍結條件放進同一時空演化中做全局擬合。
Photon slopes, particle ratios and quarkonium melting quote different temperatures because each probe integrates the cooling history $T(\tau)$ with different weights; the contradiction dissolves in a full space-time model.

---

## 三、深度理解：10 個問題

1. **Bjorken 能量密度**：由橫能量產額估計初態能量密度時，$\tau_0$ 的不確定度如何傳播？為何 $\epsilon\propto1/\tau_0$ 使「初始溫度」永遠帶有形成時間的模型依賴？
2. **剪切黏度**：$\eta/s\approx0.1$ 為何被解讀為強耦合證據？弱耦合計算中 $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$ 的參數依賴說明了甚麼？
3. **流標度**：$v_n\propto\epsilon_n$ 的線性響應在甚麼條件下失效？非線性耦合（如 $v_4$ 含 $v_2^2$ 項）如何用來檢驗流體圖像？
4. **噴注能量損失**：碰撞損失與輻射損失對路徑長度 $L$ 的依賴有何不同（$L$ 對 $L^2$）？$\hat q$ 如何把介質密度與耦合打包成一個可測參數？
5. **HBT 干涉**：雙粒子關聯為何能量度源的時空尺寸？$R_{\rm out}\ne R_{\rm side}$ 透露了發射持續時間與膨脹的甚麼信息？
6. **重夸克擴散**：粲夸克既被壓低（$R_{AA}\approx0.4$）又參與集體流，這對空間擴散係數 $D_s$ 給出怎樣的雙重約束？
7. **夸克偶素序貫熔解**：色屏蔽半徑 $r_D\propto1/T$ 如何把束縛態尺寸排序轉化為溫度計？粲夸克再結合（regeneration）為何在 LHC 能量下污染 $J/\psi$ 溫度計？
8. **直接光子**：熱光子輻射率 $\propto T^4$ 量級的陡峭依賴為何使光子對早期高溫階段最敏感？徑向流藍移如何系統性抬高斜率溫度？
9. **狀態方程敏感性**：聲速 $c_s^2=dp/d\epsilon$ 在 $T_c$ 附近的極小值（約 0.15，低於共形值 1/3）如何影響膨脹加速度與流的建立時間？
10. **貝葉斯提取**：多觀測量聯合擬合中，初態模型、$\eta/s(T)$、$\zeta/s(T)$ 與 $T_{\rm switch}$ 的簡併方向如何被不同觀測量的敏感性差異打破？後驗寬度代表甚麼？

---

## Deep Dive 1：QCD 相圖與格點狀態方程

格點 QCD 把歐氏路徑積分離散到四維格點上，是目前唯一能從第一原理計算 $\mu_B=0$ 熱力學的方法。Bazavov 2014 等合作組給出的狀態方程顯示，壓強 $p/T^4$ 在 $T_c$ 附近快速上升但仍低於 Stefan–Boltzmann 自由氣體極限，痕量反常 $(\epsilon-3p)/T^4$ 出現峰值，標誌著共形對稱性的最大破缺。自由氣體極限可作量級錨點：

$$ \frac{p_{\rm SB}}{T^4}=\frac{\pi^2}{45}\left(16+\frac{21}{2}N_f\right) $$

其中 16 來自膠子的色與極化自由度，$N_f$ 為活躍夸克味數。實際壓強在 $T\approx2T_c$ 仍只有極限值的八成左右，說明相互作用修正不可忽略——這與強耦合液體圖像自洽。聲速由狀態方程微分得到：

$$ c_s^2=\frac{dp}{d\epsilon}=\frac{s}{T\,ds/dT} $$

它在 $T_c$ 附近降到約 0.15 的極小值，意味著介質在跨越區「變軟」：同樣的能量密度梯度產生更小的壓力梯度，膨脹加速變慢，系統在該溫區停留更久，體黏度效應與漲落信號都被放大。化學凍結的統計強子化模型把產額比擬合為大正則系綜，得到 $T_{\rm ch}\approx156$ MeV、$\mu_B\approx0$–$20$ MeV（RHIC/LHC 高能端），$\mu_S$ 與 $\mu_Q$ 由奇異數與電荷守恆決定而非自由參數。Andronic 2018 的系統擬合顯示凍結線在 $T$–$\mu_B$ 平面上緊貼格點跨越線，這一巧合暗示強子化與化學平衡的建立是同一物理過程。向大 $\mu_B$ 推進時格點方法受符號問題阻礙，只能靠泰勒展開與虛化學勢外推，臨界點搜尋因此必須依賴實驗的漲落觀測量：淨質子數分佈的峰度 $\kappa\sigma^2$ 在臨界點附近應出現非單調能量依賴，這正是 RHIC 能量掃描的核心測量。
Lattice QCD gives the equation of state at $\mu_B=0$; the softest point of $c_s^2$ near $T_c$ slows the expansion, and the coincidence of chemical freeze-out with the crossover line suggests hadronisation and chemical equilibration are one and the same process.

```mermaid
flowchart TD
    A[格點 QCD<br/>mu_B = 0] --> B[狀態方程 p(T), s(T)]
    B --> C[聲速 c_s^2 極小值<br/>約 0.15]
    C --> D[流體膨脹變慢<br/>跨越區停留更久]
    A --> E[跨越溫度<br/>T_c 約 156 MeV]
    E --> F[化學凍結線<br/>緊貼跨越線]
    G[大 mu_B: 符號問題] --> H[實驗漲落觀測<br/>淨質子累積量]
    H --> I[臨界點搜尋<br/>RHIC 能量掃描]
```

## Deep Dive 2：碰撞幾何、初態與漲落

Glauber 模型的輸入只有核密度分佈（Woods–Saxon 剖面）與核子—核子非彈性截面（$\sqrt{s_{NN}}=200$ GeV 時 $\sigma_{NN}\approx42$ mb，LHC 能量下約 64–70 mb；原筆記的 64 mb 對應 LHC 量級）。蒙特卡洛逐事件抽樣核子位置，判定參與者與二元碰撞數 $N_{\rm coll}$，由此得到初態能量密度剖面與各階偏心率：

$$ \epsilon_n e^{in\Phi_n}=-\frac{\langle r^n e^{in\phi}\rangle}{\langle r^n\rangle} $$

其中平均按能量密度加權。CGC 圖像則從飽和出發：小 $x$ 膠子佔據數大到重組與分裂平衡，飽和標度 $Q_s^2\propto A^{1/3}$，碰撞瞬間的強色場（Glasma）以經典楊—米爾斯方程演化，天然產生長程 rapidity 關聯（「嶺」結構）。IP-Glasma 模型把核子子結構漲落（熱點）也納入，能同時描述多重數漲落與流諧波關聯，是目前貝葉斯分析中表現最好的初態模型之一。關鍵判別量包括：$v_2$ 與 $v_3$ 的事件平面關聯、對稱累積量 $SC(4,2)$ 的符號、以及超中心碰撞中 $v_2/\epsilon_2$ 的標度。初態研究的方法論教訓是：平均幾何只決定 $v_2$ 的一半故事，漲落譜的形狀才是區分模型的指紋，正如只知道平均身高無法區分兩個族群。
Monte Carlo Glauber geometry and CGC saturation differ chiefly in their fluctuation spectra; symmetric cumulants and event-plane correlations are the fingerprints that discriminate between them.

```mermaid
flowchart LR
    A[核密度剖面<br/>Woods-Saxon] --> B{初態模型}
    B --> C[Glauber<br/>核子位置漲落]
    B --> D[CGC / Glasma<br/>色荷漲落與飽和]
    C --> E[偏心率譜<br/>epsilon_n 與 Phi_n]
    D --> E
    E --> F[流體響應]
    F --> G[v_n 譜與關聯<br/>SC(4,2), 事件平面]
    G -.判別模型.-> B
```

## Deep Dive 3：相對論黏性流體力學與集體流

流體力學的全部內容是能量動量守恆 $\partial_\mu T^{\mu\nu}=0$ 加上本構關係。理想流體的能動張量為：

$$ T^{\mu\nu}=(\epsilon+p)u^\mu u^\nu-p\,g^{\mu\nu} $$

黏性修正引入剪切應力 $\pi^{\mu\nu}$ 與體黏性壓強 $\Pi$，二階 Israel–Stewart 理論為它們寫下弛豫方程，避免一階 Navier–Stokes 的非因果傳播：

$$ \tau_\pi \dot\pi^{\langle\mu\nu\rangle}+\pi^{\mu\nu}=2\eta\sigma^{\mu\nu}+\cdots $$

其中 $\sigma^{\mu\nu}$ 是流速剪切張量，$\tau_\pi$ 是弛豫時間。Bjorken 1978 的縱向標度膨脹解給出最簡圖景：能量密度隨固有時 $\epsilon\propto\tau^{-4/3}$（理想氣體狀態方程），溫度 $T\propto\tau^{-1/3}$。橫向膨脹在此基礎上建立徑向流，粒子譜被藍移、呈現質量排序的斜率溫度；各向異性壓力梯度建立橢圓流。流諧波的定義是方位角傅里葉係數：

$$ v_n=\langle\cos[n(\phi-\Psi_n)]\rangle $$

黏度對 $v_n$ 的阻尼隨 $n$ 增大而增強，近似 $v_n\propto\epsilon_n\exp(-n^2\eta/s\times\text{const})$，這就是多諧波測量能提取 $\eta/s$ 的原因。粒子化階段用 Cooper–Frye 公式把流體場轉化為粒子譜：

$$ E\frac{dN}{d^3p}=\int_\Sigma p^\mu d\Sigma_\mu\, f(x,p) $$

凍結面 $\Sigma$ 的選取（等溫面 $T_{\rm switch}$）與黏性修正 $\delta f$ 的形式是系統不確定度的重要來源。Song 2011 的 VISH2+1 與後續 MUSIC 框架證明，含漲落初態的逐事件黏性流體能同時描述譜、$v_n$ 與 HBT 半徑，把 $\eta/s$ 約束在 0.1–0.2 區間。
Viscous hydrodynamics converts spatial anisotropy into flow harmonics with $n$-dependent viscous damping; event-by-event simulations with fluctuating initial conditions pin $\eta/s$ to roughly 0.1–0.2.

```mermaid
flowchart TD
    A[初態能量密度<br/>epsilon(x,y)] --> B[壓力梯度<br/>短軸更陡]
    B --> C[各向異性加速]
    C --> D[橢圓流 v2]
    B --> E[徑向膨脹]
    E --> F[譜藍移與質量排序]
    G[剪切黏度 eta/s] -.阻尼高階諧波.-> D
    H[狀態方程 c_s^2] -.控制加速效率.-> C
```

## Deep Dive 4：噴注淬火與 $\hat q$ 的層析學

硬部分子穿越介質的能量損失分兩類：碰撞（彈性）損失正比於路徑長度 $L$，輻射（非彈性）損失因 LPM 相干效應正比於 $L^2$，後者在高能時主導。Baier 1997 的 BDMPS 形式把輻射譜與介質參數 $\hat q$ 聯繫起來，$\hat q$ 定義為單位路徑的平均橫動量平方展寬：

$$ \hat q=\frac{\langle k_\perp^2\rangle}{L} $$

特徵輻射能量 $\omega_c=\tfrac12\hat q L^2$ 決定損失量級 $\Delta E\sim\alpha_s C_R\omega_c$，其中 $C_R$ 是部分子的色因子（膠子大於夸克，預言膠子噴注被淬火得更厲害）。核修正因子把壓低量化：

$$ R_{AA}(p_T)=\frac{dN^{AA}/dp_T}{\langle T_{AA}\rangle\, d\sigma^{pp}/dp_T} $$

$R_{AA}\approx0.2$ 意味著產額只剩無介質預期的五分之一。現代噴注子結構觀測量（軟滴 $z_g$、$\theta_g$、噴注形狀、碎裂函數比）進一步分辨能量損失的微觀機制：是單個硬分裂被介質改寫，還是軟輻射被相干抑制？介質響應——被噴注踢出的介質粒子形成的尾跡——甚至能讓「損失的能量去了哪裡」變成可測問題。JETSCAPE 2021 的貝葉斯分析用多種噴注與強子觀測量提取 $\hat q/T^3$ 的溫度依賴，發現其在 $T_c$ 附近增強，與強耦合圖像一致。方法論上，噴注物理的難點在於初態核效應（核部分子分佈函數）、能量損失漲落與介質演化的耦合，任何單一觀測量的解釋都必須放進完整事件生成器中檢驗。
Radiative loss grows as $L^2$ through LPM coherence and is packaged into $\hat q$; jet substructure and medium response now resolve not only how much energy is lost but where it goes.

```mermaid
flowchart LR
    A[硬散射<br/>高 pT 部分子] --> B[穿越 QGP]
    B --> C[碰撞損失<br/>正比 L]
    B --> D[輻射損失<br/>正比 L^2, LPM]
    C --> E[R_AA 約 0.2]
    D --> E
    D --> F[子結構改寫<br/>z_g, theta_g]
    B --> G[介質尾跡<br/>能量去向]
    E --> H[提取 qhat(T)]
    F --> H
```

## Deep Dive 5：重味、夸克偶素與電磁探針

重夸克的質量 $m_c\approx1.3$ GeV、$m_b\approx4.2$ GeV 遠大於介質溫度，它們在碰撞最初產生、之後以布朗運動方式在介質中擴散，朗之萬方程是其有效描述：

$$ \frac{dp_i}{dt}=-\eta_D p_i+\xi_i(t),\qquad \langle\xi_i(t)\xi_j(t')\rangle=\kappa\,\delta_{ij}\delta(t-t') $$

拖曳係數 $\eta_D$ 與動量擴散係數 $\kappa$ 由漲落—耗散關係聯繫，空間擴散係數 $D_s=T/(m\eta_D)$ 的唯象值 $2\pi T D_s\approx2$–$6$，接近全息預言，說明粲夸克與介質耦合之強出乎弱耦合預期。夸克偶素方面，色屏蔽使束縛勢在德拜半徑 $r_D\propto1/(gT)$ 處被截斷，半徑大於 $r_D$ 的態無法束縛，於是 $\psi'$、$\chi_c$ 先熔，$J/\psi$ 次之，$\Upsilon$ 家族按 3S、2S、1S 序貫壓低，LHC 數據與此排序一致；但 $J/\psi$ 在 LHC 還獲得粲夸克再結合的增益，必須用 $p_T$ 依賴與橢圓流把熔解與再生分開。電磁探針（直接光子、雙輕子）不參與強相互作用，一經產生便逃逸，攜帶產生時刻的溫度信息：熱光子輻射率陡峭依賴溫度，雙輕子不變質量譜的斜率不受徑向流藍移污染，是更乾淨的溫度計。Adare 2015 的 PHENIX 直接光子 $v_2$ 之謎——光子流大得像晚期產生、產額卻高得像早期產生——至今仍是檢驗預平衡與輻射率計算的試金石。
Heavy quarks diffuse almost as strongly as holography predicts; quarkonia melt in size order; photons and dileptons escape unscathed and carry the cleanest temperature information, with the direct-photon flow puzzle still unresolved.

```mermaid
flowchart TD
    A[QGP 介質] --> B[粲/底夸克擴散<br/>D_s 小, 參與流]
    A --> C[夸克偶素屏蔽<br/>序貫熔解]
    A --> D[熱光子輻射<br/>早期高溫敏感]
    A --> E[雙輕子輻射<br/>質量譜溫度計]
    B --> F[耦合強度]
    C --> G[溫度標度]
    D --> G
    E --> G
```

---

## 四、詳解 1：Bjorken 能量密度估計

Bjorken 1983 的估計假設縱向標度膨脹與橫向面積 $\pi R^2$ 內能量均勻分佈，初態能量密度為：

$$ \epsilon(\tau_0)=\frac{1}{\pi R^2\tau_0}\frac{dE_T}{dy} $$

取 Au+Au 200 GeV 中心碰撞 $dE_T/dy\approx500$ GeV、$R\approx6$ fm、$\tau_0\approx1$ fm/$c$，得 $\epsilon\approx4$–$5$ GeV/fm$^3$，已數倍於格點給出的跨越能量密度（約 0.5 GeV/fm$^3$ 量級）；LHC Pb+Pb 則高達約 15 GeV/fm$^3$ 以上。估計的軟肋是 $\tau_0$：若熱化在 0.2 fm/$c$ 已完成，$\epsilon$ 與初始溫度還要更高。因此 Bjorken 估計的正確讀法是下限論證——即使用最保守的形成時間，能量密度也遠超退禁閉門檻。溫度換算需經狀態方程 $\epsilon\propto T^4$（近似），故 $T$ 對 $\tau_0$ 的依賴只是四次方根，初始溫度約 300–500 MeV 的結論相對穩健。
The Bjorken estimate is a lower-bound argument: even with a conservative formation time, the energy density far exceeds the deconfinement threshold, and $T\propto\epsilon^{1/4}$ softens the $\tau_0$ dependence.

## 詳解 2：為何 $\eta/s\approx0.1$ 意味著強耦合

弱耦合動理學給出 $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$，$\alpha_s$ 越小、平均自由程越長、黏度越大；要在 $T\sim2T_c$ 得到 $\eta/s\approx0.1$，需要 $\alpha_s$ 大到微擾論失效。反之，Kovtun 2005 的全息計算在無限耦合極限給出 $\eta/s=1/(4\pi)\approx0.08$。實驗提取值貼近全息端而非微擾端，故稱 QGP 為強耦合液體。須注意 $1/(4\pi)$ 是猜想而非定理：高階曲率修正與各向異性系統中已有反例，正確表述是「接近量子下限量級」而非「飽和下限」。貝葉斯分析給出的 $\eta/s(T)$ 在 $T_c$ 附近有極小值、向高溫上升，與弱耦合預期定性一致，這條曲線的形狀比單點數值包含更多微觀信息。
Weak coupling makes $\eta/s$ large; the extracted value near $1/(4\pi)$ therefore signals strong coupling, with a minimum near $T_c$ rising at higher temperature.

## 詳解 3：流響應的線性與非線性

小偏心率時流體響應近似線性，$v_n=\kappa_n\epsilon_n$，響應係數 $\kappa_n$ 隨 $\eta/s$ 增大而減小、隨系統尺寸增大而增大。當 $\epsilon_2$ 很大（半中心碰撞）或考慮高階諧波時，非線性項出現：$v_4$ 含 $\kappa_{4,22}\epsilon_2^2$ 項，$v_5$ 含 $\epsilon_2\epsilon_3$ 耦合項。實驗上把線性與非線性部分分離後，非線性係數與流體預言吻合，是流體圖像的非平凡檢驗——初態動量關聯模型很難自然產生這種模式耦合。線性失效的另一標誌是 $v_2/\epsilon_2$ 隨中心度的變化，它同時受黏度、系統壽命與凍結條件影響，必須用完整模擬而非標度律解讀。
Linear response $v_n=\kappa_n\epsilon_n$ holds for small eccentricities; the measured nonlinear mode couplings, such as $\epsilon_2^2$ feeding $v_4$, are a non-trivial success of the hydrodynamic picture.

## 詳解 4：噴注能量損失與 $\hat q$

碰撞損失來自與介質粒子的彈性散射，$\Delta E_{\rm coll}\propto L$ 且對數依賴能量；輻射損失因形成時間內的相干疊加而 $\Delta E_{\rm rad}\propto\hat q L^2$，高能時主導。$\hat q$ 把介質的色電荷密度、耦合與屏蔽打包成單一輸運參數，唯象提取約為 $\hat q\sim1$–$5$ GeV$^2$/fm（依溫度與模型），比冷核物質大一個量級以上。路徑長度依賴的直接證據是高 $p_T$ 橢圓流：平面外路徑更長、壓低更強。能量損失漲落同樣重要：$R_{AA}$ 對「損失分佈的形狀」敏感而非只對平均值，表面發射偏倚使觀測到的噴注多來自介質邊緣，提取 $\hat q$ 時必須建模這一選擇效應。
Collisional loss scales as $L$, radiative loss as $\hat q L^2$; high-$p_T$ elliptic flow evidences the path-length dependence, and surface-emission bias must be modelled when extracting $\hat q$.

## 詳解 5：HBT 干涉與源尺寸

全同玻色子（如 $\pi^+\pi^+$）的雙粒子關聯函數 $C(q)$ 在小相對動量 $q$ 處因玻色—愛因斯坦統計而增強，增強峰的寬度反比於源尺寸，這就是 Hanbury Brown–Twiss 干涉。高斯參數化給出 $R_{\rm out}$（沿粒子對動量方向）、$R_{\rm side}$（垂直方向）與 $R_{\rm long}$（束流方向）三個半徑，典型值約 4–6 fm。$R_{\rm out}^2-R_{\rm side}^2$ 與發射持續時間平方相關；早期「HBT 之謎」是流體模型預言的發射時長遠大於數據，後來靠更硬的狀態方程、更早的熱化與黏性修正緩解。半徑隨粒子對橫質量 $m_T$ 下降是膨脹源的標誌：流速場使不同動量的粒子來自源的不同區域，有效均勻性區域縮小。HBT 因此同時量度凍結體積、壽命與流速剖面，是流體模型的時空校驗。
Two-pion correlations measure the freeze-out source size and emission duration; the $m_T$ dependence of the radii is a direct signature of collective expansion.

## 詳解 6：重夸克擴散的雙重約束

粲夸克 $R_{AA}\approx0.4$ 說明它損失了大量能量，$D$ 介子 $v_2$ 顯著非零說明它又被介質拖著一起流動；兩者合起來要求拖曳強、擴散慢，即 $2\pi T D_s\approx2$–$6$。若耦合弱，粲夸克應幾乎不損失也不流動；若完全熱化，$R_{AA}$ 的 $p_T$ 形狀又與數據不符。底夸克質量更大、拖曳更弱，$B$ 介子壓低較輕，質量排序與朗之萬圖像一致。$D_s$ 的溫度依賴是區分微觀機制的關鍵：微擾計算給出隨 $T$ 上升的 $D_s$，全息給出近常數的 $2\pi TD_s$，未來精確數據可望裁決。注意強子化階段的併合（coalescence）也會給 $D$ 介子額外的 $v_2$，提取 $D_s$ 時必須與強子化模型聯合擬合。
Charm quarks are both suppressed and flowing, forcing a small diffusion coefficient $2\pi TD_s\approx2$–$6$; its temperature dependence discriminates perturbative from holographic dynamics.

## 詳解 7：序貫熔解與再結合

色屏蔽圖像下，束縛態的熔解溫度與其半徑成反比：$\psi'$ 與 $\chi_c$ 在約 $1.1T_c$、$J/\psi$ 在約 $2T_c$ 量級、$\Upsilon(2S)$ 約 $1.5T_c$、$\Upsilon(1S)$ 約 $2.5T_c$ 以上才熔解（原筆記表格的量級）。$\Upsilon$ 家族因底夸克產額低、再結合可忽略，是最乾淨的序貫溫度計，CMS 數據顯示 3S 幾乎完全壓低、2S 強壓低、1S 部分壓低，與排序一致。$J/\psi$ 在 LHC 則有大量粲夸克對在強子化時再結合生成，低 $p_T$ 區產額被增益、且帶有集體流，必須把熔解與再生兩項同時建模；RHIC 能量下再生較弱，$J/\psi$ 壓低更接近純熔解圖像。現代處理用輸運方程同時描述解離與再生，速率由同一介質溫度歷史決定。
Upsilon sequential suppression is the cleanest thermometer; $J/\psi$ at the LHC mixes melting with regeneration and needs a transport treatment of both.

## 詳解 8：直接光子的早期敏感性與藍移

熱光子輻射率近似 $\propto T^4 e^{-E/T}$ 量級，對溫度指數敏感，儘管早期高溫階段時空體積小，其貢獻仍主導高 $E$ 區光子譜；斜率溫度 $T_{\rm eff}\approx200$–$300$ MeV 高於 $T_c$，正是早期輻射的證據。但徑向流使晚期光子藍移、譜變硬，斜率溫度被系統性抬高，必須用完整時空積分而非單溫擬合解讀。光子 $v_2$ 大是未解之謎：早期光子應幾乎無流，數據卻顯示與強子相近的 $v_2$，可能指向預平衡階段的強輻射、輻射率計算缺失的貢獻、或初態磁場效應。雙輕子質量譜斜率不受藍移影響，NA60 與 STAR 的低質量雙輕子結果給出與跨越溫度相容的平均溫度，是光子圖像的重要交叉檢驗。
Thermal photons are exponentially sensitive to early temperature, but radial flow blue-shifts their spectrum; the large photon $v_2$ remains an open puzzle, cross-checked by dilepton mass spectra.

## 詳解 9：狀態方程軟硬與膨脹動力學

聲速決定壓力波傳播與膨脹加速的效率：$c_s^2$ 在 $T_c$ 附近降至約 0.15，系統在跨越區「變軟」，徑向流建立變慢、壽命變長、HBT 半徑與流諧波的建立時間都被推遲。若誤用共形狀態方程 $c_s^2=1/3$，模型會高估加速、低估壽命，進而誤判 $\eta/s$。體黏度 $\zeta/s$ 預期在 $T_c$ 附近出現峰值，其效應（降低有效壓強、改變譜斜率）與軟狀態方程部分簡併，貝葉斯分析必須同時擬合兩者。格點狀態方程的不確定度目前已小於唯象提取的其他誤差源，它是整個流體框架最堅實的一塊基石；向有限 $\mu_B$ 延伸的狀態方程則仍是能量掃描分析的主要系統誤差。
The dip of $c_s^2$ near $T_c$ softens the expansion and lengthens the lifetime; bulk viscosity peaks in the same region and is partially degenerate with the soft equation of state.

## 詳解 10：貝葉斯全局分析的方法論

貝葉斯框架把模型參數 $\theta$（初態、$\eta/s(T)$ 節點、$\zeta/s(T)$、$T_{\rm switch}$ 等）與觀測量之間的昂貴模擬用高斯過程仿真器替代，再以馬爾可夫鏈蒙特卡洛抽樣後驗 $P(\theta|\text{data})$。Bernhard 2019 的分析用約二十個觀測量同時約束十餘參數，得到 $\eta/s(T)$ 與 $\zeta/s(T)$ 的可信區間，並證明不同觀測量確實打破簡併：多重數定歸一化、平均 $p_T$ 定體黏度與切換溫度、$v_n$ 譜定剪切黏度、HBT 定壽命。後驗寬度是「在給定模型框架內」的不確定度，不含框架本身錯誤（如初態模型類別）的系統誤差，因此模型比較（貝葉斯證據）與後驗預測檢驗同等重要。這套方法論已成為重離子唯象的標準，也反過來指導實驗：哪些新觀測量能最有效縮小後驗，就是下一個測量目標。
Bayesian inference with emulators turns dozens of observables into posterior constraints on $\eta/s(T)$ and $\zeta/s(T)$; posterior widths are conditional on the model framework, so model comparison matters as much as parameter estimation.

```mermaid
mindmap
  root((重離子物理))
    熱力學
      相圖與跨越
      格點狀態方程
      臨界點搜尋
    初態
      Glauber 幾何
      CGC 飽和
      逐事件漲落
    演化
      黏性流體
      集體流諧波
      凍結與級聯
    硬探針
      噴注淬火
      重夸克擴散
      夸克偶素熔解
    電磁探針
      直接光子
      雙輕子
```

---

## 五、深度總結與自學建議

五條主線收束如下。第一，QGP 是強耦合近完美流體，$\eta/s$ 接近量子下限量級，集體行為而非自由粒子軌道是正確的描述語言。第二，集體流諧波是初態幾何漲落的傅里葉指紋，線性與非線性響應同時檢驗初態模型與輸運係數。第三，硬探針提供層析信息：噴注的 $\hat q$、重夸克的 $D_s$、夸克偶素的序貫熔解從不同角度量度介質的密度、耦合與溫度。第四，格點 QCD 的狀態方程與 $T_c\approx156$ MeV 的跨越是整個框架的熱力學錨點，臨界點位置仍是開放問題。第五，貝葉斯全局分析把多階段級聯模型的不確定度量化，使「提取 QGP 性質」從定性敘事變成可證偽的統計推斷。

必讀文獻：Bjorken 1983 的能量密度估計、Kovtun 2005 的黏度下限、Song 2011 的逐事件黏性流體、Bernhard 2019 的貝葉斯提取、JETSCAPE 2021 的噴注分析。工具鏈建議：用 MUSIC 或 VISHNU 跑流體演化，用 JETSCAPE 做噴注—介質耦合，用 THERMINATOR 理解統計強子化。產出目標：親手用 $dE_T/dy$ 重算 Bjorken 能量密度、用公開的 $v_n$ 數據擬合響應係數 $\kappa_n$、並寫一頁說明光子 $v_2$ 之謎的可能出路。能把這三件事講清楚，就真正掌握了本課的心智模型，而不僅僅是記住了名詞。
In short: a strongly coupled liquid, flow as geometry fingerprint, hard probes as tomography, lattice thermodynamics as anchor, and Bayesian inference as the method that makes extraction falsifiable.

---

## 附錄：觀測量—物理量對照表

| 觀測量 Observable | 主要敏感量 Sensitivity | 典型標度 Typical scale |
|---|---|---|
| 多重數 $dN_{\rm ch}/d\eta$ | 初態熵、歸一化 | 中心 Pb+Pb 約 1600（LHC） |
| 平均橫動量 $\langle p_T\rangle$ | 徑向流、體黏度、切換溫度 | 隨中心度上升 |
| 橢圓流 $v_2$ | 偏心率、$\eta/s$ | 半中心約 0.05–0.1 |
| 三角流 $v_3$ | 漲落譜、$\eta/s$ | 約 0.02–0.04 |
| 高階諧波 $v_4,v_5$ | 黏性阻尼、非線性耦合 | 隨 $n$ 遞減 |
| 核修正因子 $R_{AA}$ | 噴注能量損失、$\hat q$ | 高 $p_T$ 約 0.2 |
| $D$ 介子 $R_{AA}$ 與 $v_2$ | 重夸克擴散 $D_s$ | $R_{AA}$ 約 0.4 |
| $\Upsilon$ 序貫壓低 | 溫度標度、屏蔽半徑 | 3S 幾乎完全壓低 |
| 直接光子譜與 $v_2$ | 早期溫度、輻射率 | $T_{\rm eff}$ 約 200–300 MeV |
| 雙輕子質量譜 | 平均溫度（無藍移） | 斜率對應跨越溫區 |
| HBT 半徑 | 凍結體積、壽命、流速剖面 | 約 4–6 fm |
| 淨質子累積量 | 臨界漲落、關聯長度 | 能量掃描非單調性 |
| 對稱累積量 $SC(4,2)$ | 初態漲落關聯 | 符號判別模型 |
| 噴注子結構 $z_g,\theta_g$ | 損失機制、相干效應 | 介質改寫分裂核 |

使用本表的方法是反向閱讀：給定一個想提取的物理量，先列出對它敏感的觀測量，再檢查這些觀測量對其他參數的敏感性是否正交；正交性越好，聯合擬合的簡併越弱。
Read the table backwards: for each quantity to extract, list its sensitive observables and check orthogonality against nuisance parameters.
