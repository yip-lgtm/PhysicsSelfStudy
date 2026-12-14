# MSPY 6810 — Heavy Ion Collision Physics 重離子碰撞物理

> MSc Physics Elective | HKUST MSPY 6810 | Quark-gluon plasma, relativistic heavy-ion collisions, collective phenomena, QGP probes
> 理學碩士物理選修｜夸克—膠子等離子體、相對論性重離子碰撞、集體現象與 QGP 探針
> Bilingual deep self-study notes · 中英對照深度自學檔案

本課研究的問題可以濃縮成一句話：當兩個原子核以接近光速相撞，普通強子物質被壓縮加熱到色禁閉失效時，形成的夸克—膠子等離子體（quark-gluon plasma, QGP）究竟是甚麼狀態的物質？它不是課本想像中自由夸克與膠子的稀薄氣體，而是一種在約 $10^{-23}$ 秒內迅速膨脹、冷卻、強子化的強耦合液體。實驗上我們永遠不能直接「看見」它，只能從末態數以千計的強子、光子、輕子對與噴注反推其溫度、黏度、狀態方程與輸運係數。這種由末態反推初態與中間態的逆問題，正是本課的智力核心：每一個觀測量都是一次帶噪聲的層析掃描，物理學家的任務是把幾十種探針拼成自洽的時空圖像。
The question studied in this course can be condensed into one sentence: when two atomic nuclei collide at close to the speed of light and ordinary hadronic matter is compressed and heated until colour confinement fails, what state of matter is the resulting quark-gluon plasma (quark-gluon plasma, QGP)? It is not the dilute gas of free quarks and gluons imagined in textbooks, but a strongly coupled liquid that expands, cools and hadronises rapidly within about $10^{-23}$ seconds. Experimentally we can never directly "see" it; we can only infer its temperature, viscosity, equation of state and transport coefficients from the thousands of hadrons, photons, lepton pairs and jets in the final state. This inverse problem of inferring the initial and intermediate states from the final state is precisely the intellectual core of this course: every observable is a noisy tomographic scan, and the physicist's task is to assemble dozens of probes into a self-consistent space-time picture.

學習路線建議分四層：第一層是 QCD 熱力學與相圖，知道 $T_c\approx156$ MeV 的跨越（crossover）是甚麼意思；第二層是碰撞幾何與初態，理解參與者偏心率如何播下集體流的種子；第三層是相對論黏性流體力學，理解壓力梯度如何把空間各向異性轉化為動量各向異性；第四層是硬探針，包括噴注淬火、重夸克擴散、夸克偶素熔解與電磁輻射，它們在不同時間尺度上取樣介質。四層缺一不可：沒有狀態方程，流體模型無從閉合；沒有初態漲落，三角流 $v_3$ 無法解釋；沒有硬探針，流體圖像便缺乏獨立驗證。

The recommended learning route is divided into four layers: the first layer is QCD thermodynamics and the phase diagram, knowing what the crossover at $T_c\approx156$ MeV means; the second layer is collision geometry and the initial state, understanding how participant eccentricity sows the seeds of collective flow; the third layer is relativistic viscous hydrodynamics, understanding how pressure gradients convert spatial anisotropy into momentum anisotropy; the fourth layer is hard probes, including jet quenching, heavy-quark diffusion, quarkonium melting and electromagnetic radiation, which sample the medium on different time scales. All four layers are indispensable: without an equation of state, a hydrodynamic model cannot be closed; without initial-state fluctuations, triangular flow $v_3$ cannot be explained; without hard probes, the hydrodynamic picture lacks independent verification.

---

## 一、核心心智模型（5 個）

### 模型 1：QGP 是強耦合近完美流體，不是弱耦合氣體
**QGP is a strongly coupled near-perfect fluid, not a weakly coupled gas.**

早期微擾 QCD 圖像預期在 $T\gg\Lambda_{\rm QCD}$ 時耦合 $\alpha_s$ 變小，QGP 應像氣體一樣自由膨脹，橢圓流 $v_2$ 應該很小。但 RHIC 在 2005 年公布的結果恰恰相反：$v_2$ 大到接近理想流體力學的上限，意味著介質在約 1 fm/$c$ 內已達到局域平衡、平均自由程極短。Kovtun (2005) 由 AdS/CFT 提出 $\eta/s\ge 1/(4\pi)\approx0.08$ 的猜想下限，而唯象提取給出 $\eta/s\approx0.1$–$0.2$，即剪切黏度與熵密度之比接近量子下限。用日常語言說，這滴「夸克湯」流動得比水更順滑，是已知最完美的液體之一。這個模型改變了整個領域的研究範式：問題不再是「有沒有集體行為」，而是「黏度隨溫度如何變化、體黏度峰值在哪裡」。
The early perturbative QCD picture expected that at $T\gg\Lambda_{\rm QCD}$ the coupling $\alpha_s$ becomes small, the QGP should expand freely like a gas, and elliptic flow $v_2$ should be very small. But the results announced by RHIC in 2005 were exactly the opposite: $v_2$ was large, close to the upper limit of ideal hydrodynamics, meaning that the medium had already reached local equilibrium within about 1 fm/$c$ and its mean free path was extremely short. Kovtun (2005), from AdS/CFT, proposed the conjectured lower bound $\eta/s\ge 1/(4\pi)\approx0.08$, while phenomenological extraction gives $\eta/s\approx0.1$–$0.2$, that is, the ratio of shear viscosity to entropy density is close to the quantum lower bound. In everyday language, this drop of "quark soup" flows more smoothly than water and is one of the most perfect liquids known. This model changed the research paradigm of the whole field: the question is no longer "is there collective behaviour", but "how does the viscosity vary with temperature, and where is the bulk-viscosity peak".

注意「完美」不等於「無黏度」：$\eta/s$ 的溫度依賴、體黏度 $\zeta/s$ 在 $T_c$ 附近的峰值、以及二階輸運係數都會在精確數據中留下指紋。把 QGP 想成液體，是為了提醒自己：集體模（聲波、擴散）比單粒子軌道更適合描述它的演化，正如描述水波不需要追蹤每個水分子。

Note that "perfect" does not mean "inviscid": the temperature dependence of $\eta/s$, the peak of the bulk viscosity $\zeta/s$ near $T_c$, and second-order transport coefficients all leave fingerprints in precision data. Thinking of the QGP as a liquid is a reminder to oneself: collective modes (sound waves, diffusion) are more suitable than single-particle orbits for describing its evolution, just as describing water waves does not require tracking every water molecule.

### 模型 2：集體流是初態幾何的流體響應，是最靈敏的「形狀記憶」
**Collective flow is the hydrodynamic response to initial geometry.**

非中心碰撞中，兩個核的重疊區呈杏仁形，短軸方向壓力梯度更大，物質被更猛烈地推向平面內，於是末態粒子方位角分佈出現 $\cos2\phi$ 調制，即橢圓流 $v_2$。更一般地，初態能量密度的 $n$ 階偏心率 $\epsilon_n$ 經流體響應轉化為 $n$ 階流諧波 $v_n$，小偏心率時近似線性。三角流 $v_3$ 尤其關鍵：平均幾何對 $v_3$ 的貢獻為零，它完全來自逐事件的核子位置漲落，實驗卻測到清晰的 $v_3$，證明漲落真實存在且流體響應近乎線性。這就像把一滴墨水的初始形狀編碼進它擴散後的圖案——流諧波是初態的傅里葉指紋。
In a non-central collision, the overlap region of the two nuclei is almond-shaped, the pressure gradient is larger along the short axis, and matter is pushed more violently in-plane, so the azimuthal distribution of final-state particles shows a $\cos2\phi$ modulation, namely elliptic flow $v_2$. More generally, the $n$-th-order eccentricity $\epsilon_n$ of the initial energy density is converted through the hydrodynamic response into the $n$-th-order flow harmonic $v_n$, approximately linearly for small eccentricity. Triangular flow $v_3$ is especially crucial: the average geometry contributes zero to $v_3$, it comes entirely from event-by-event nucleon-position fluctuations, yet experiments measure a clear $v_3$, proving that the fluctuations really exist and that the hydrodynamic response is nearly linear. This is like encoding the initial shape of a drop of ink into the pattern after it diffuses — the flow harmonics are the Fourier fingerprints of the initial state.

因此流數據同時約束三件事：初態模型（Glauber 還是色玻璃凝聚）、狀態方程的軟硬、以及黏度造成的阻尼。高階諧波 $v_4,v_5$ 對黏度更敏感，因為短波長結構被黏性抹平得更快；這正是多諧波聯合擬合能分離初態與輸運的原因。

Flow data therefore simultaneously constrain three things: the initial-state model (Glauber or colour glass condensate), the softness or hardness of the equation of state, and the damping caused by viscosity. Higher harmonics $v_4,v_5$ are more sensitive to viscosity, because short-wavelength structures are smoothed out faster by viscosity; this is precisely why joint multi-harmonic fits can separate the initial state from transport.

### 模型 3：硬探針是介質的層析針，噴注重構能量損失
**Hard probes are tomographic needles: jets, heavy quarks and quarkonia sample the medium.**

碰撞最初的硬散射產生高橫動量部分子，它們穿越 QGP 時以碰撞與輻射方式損失能量，末態強子產額被壓低，核修正因子 $R_{AA}\approx0.2$（LHC 上 $p_T\approx10$ GeV 的帶電強子）。噴注淬火參數 $\hat q$ 量度單位路徑長度上的橫動量展寬，唯象值約為每飛米數 GeV$^2$ 量級，遠高於冷核物質。重夸克（粲、底）因質量大、形成時間與輻射死錐效應而損失較少，卻仍顯示 $R_{AA}(D)\approx0.4$ 並參與集體流，說明它們與介質強耦合、擴散係數 $D_s$ 很小。夸克偶素則像一組不同尺寸的溫度計：束縛越鬆、半徑越大的態（$\psi'$、$\Upsilon(2S)$）越早被色屏蔽熔解，緊湊的 $\Upsilon(1S)$ 存活最久，這就是「序貫熔解」。
Hard scattering at the very beginning of the collision produces high-transverse-momentum partons; as they traverse the QGP they lose energy by collisional and radiative means, final-state hadron yields are suppressed, and the nuclear modification factor is $R_{AA}\approx0.2$ (charged hadrons at $p_T\approx10$ GeV at the LHC). The jet-quenching parameter $\hat q$ measures the transverse-momentum broadening per unit path length, with a phenomenological value of the order of several GeV$^2$ per femtometre, far higher than in cold nuclear matter. Heavy quarks (charm, bottom), because of their large mass, formation time and the radiative dead-cone effect, lose less, yet still show $R_{AA}(D)\approx0.4$ and participate in collective flow, showing that they are strongly coupled to the medium and that the diffusion coefficient $D_s$ is small. Quarkonia are like a set of thermometers of different sizes: more loosely bound states of larger radius ($\psi'$, $\Upsilon(2S)$) are melted earlier by colour screening, and the compact $\Upsilon(1S)$ survives longest; this is "sequential melting".

層析比喻的要點在於路徑長度依賴：平面外噴注穿越更厚的介質、損失更多，於是高 $p_T$ 粒子也帶有 $v_2$。把 $R_{AA}$、噴注子結構、重味流與夸克偶素壓低放在一起，才能把「介質有多密、多熱、耦合多強」三個問題分開回答。

The point of the tomography metaphor lies in the path-length dependence: out-of-plane jets traverse a thicker medium and lose more, so high-$p_T$ particles also carry $v_2$. Only by putting $R_{AA}$, jet substructure, heavy-flavour flow and quarkonium suppression together can the three questions "how dense is the medium, how hot is it, and how strong is the coupling" be answered separately.

### 模型 4：QCD 相圖由溫度與重子化學勢兩軸組織，臨界點是未解之謎
**The QCD phase diagram is organised by temperature and baryon chemical potential.**

格點 QCD 在 $\mu_B=0$ 處給出明確結論：禁閉—退禁閉不是一級相變，而是平滑跨越，贗臨界溫度 $T_c\approx156$ MeV，手徵對稱性近似恢復與退禁閉在同一溫區發生。沿 $\mu_B$ 軸向右，許多模型預言跨越線終止於一個二階臨界點，之後是一級相變線；但臨界點位置至今未定，原筆記寫的 $\mu_B\sim100$ MeV 只能視為模型猜測的量級，RHIC 能量掃描（Beam Energy Scan）正用淨質子漲落的高階累積量尋找它。化學凍結溫度 $T_{\rm ch}\approx156$ MeV 與 $T_c$ 幾乎重合，意味著強子產額在強子化瞬間即被「凍結」，之後只有彈性散射改變動量譜。
Lattice QCD at $\mu_B=0$ gives a clear conclusion: confinement–deconfinement is not a first-order phase transition but a smooth crossover, with pseudo-critical temperature $T_c\approx156$ MeV, and the approximate restoration of chiral symmetry and deconfinement occur in the same temperature region. Moving to the right along the $\mu_B$ axis, many models predict that the crossover line terminates at a second-order critical point, after which there is a first-order transition line; but the position of the critical point is still undetermined, the $\mu_B\sim100$ MeV written in the original notes can only be regarded as the order of magnitude of a model guess, and the RHIC Beam Energy Scan is searching for it using high-order cumulants of net-proton fluctuations. The chemical freeze-out temperature $T_{\rm ch}\approx156$ MeV almost coincides with $T_c$, meaning that hadron yields are "frozen" at the moment of hadronisation, and afterwards only elastic scattering changes the momentum spectra.

理解相圖要分清三條線：跨越線（熱力學量快速變化但解析）、化學凍結線（產額固定）、動力學凍結線（動量譜固定，$T_{\rm fo}\approx100$ MeV）。三者不重合，恰恰記錄了系統從 QGP 到自由強子的冷卻歷史。

To understand the phase diagram one must distinguish three lines: the crossover line (thermodynamic quantities change rapidly but analytically), the chemical freeze-out line (yields fixed), and the kinetic freeze-out line (momentum spectra fixed, $T_{\rm fo}\approx100$ MeV). That the three do not coincide precisely records the cooling history of the system from QGP to free hadrons.

### 模型 5：整個碰撞是多階段級聯，每階段有專屬的有效理論
**A collision is a multi-stage cascade, each stage governed by its own effective theory.**

現代唯象框架（如 JETSCAPE、MUSIC 加強子級聯）把演化切成五段：初態（Glauber 或 IP-Glasma 給出能量密度與流速剖面）→ 預平衡（約 0.1–1 fm/$c$，動理學理論或 Glasma 場演化）→ 黏性流體力學（約 1–10 fm/$c$）→ 強子化與粒子化（Cooper–Frye 凍結面抽樣）→ 強子級聯（UrQMD/SMASH 的再散射與共振衰變）。每一段的近似都必須在交界處守恆能量動量與守恆荷。這個級聯圖像的價值在於把「模型不確定度」定位到具體階段：初態漲落譜、預平衡時長、$\eta/s(T)$ 曲線、切換溫度 $T_{\rm switch}$ 各自影響不同的觀測量組合，貝葉斯分析正是利用這種可分離性同時提取多個參數並給出後驗不確定度。
Modern phenomenological frameworks (such as JETSCAPE, and MUSIC plus a hadronic cascade) cut the evolution into five stages: initial state (Glauber or IP-Glasma gives the energy-density and flow-velocity profiles) $\rightarrow$ pre-equilibrium (about 0.1–1 fm/$c$, kinetic theory or Glasma field evolution) $\rightarrow$ viscous hydrodynamics (about 1–10 fm/$c$) $\rightarrow$ hadronisation and particlisation (Cooper–Frye freeze-out-surface sampling) $\rightarrow$ hadronic cascade (UrQMD/SMASH rescattering and resonance decays). The approximation in each stage must conserve energy-momentum and conserved charges at the interfaces. The value of this cascade picture lies in locating "model uncertainty" in a specific stage: the initial fluctuation spectrum, the pre-equilibrium duration, the $\eta/s(T)$ curve and the switching temperature $T_{\rm switch}$ each affect different combinations of observables, and Bayesian analysis precisely uses this separability to extract multiple parameters simultaneously and give posterior uncertainties.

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
The success of hydrodynamics is indisputable: it simultaneously describes $v_2$, $v_3$, particle spectra and mass ordering. But the hydrodynamic equations contain only energy-momentum conservation and the equation of state; they do not tell us whether microscopically it is quark-gluon quasiparticles, strongly coupled colour fields, or a hadron resonance gas near $T_c$ that carries the entropy. Weak-coupling kinetic theory can calculate $\eta/s$ from first principles, yet at $T\sim2T_c$ it gives too large a value; the holographic dual (AdS/CFT) gives $\eta/s$ close to the lower bound, but corresponds to $\mathcal N=4$ supersymmetric Yang–Mills theory, not QCD. The essence of the disagreement is that the universality of fluid behaviour masks the microscopic mechanism, and the two pictures are nearly degenerate on existing observables. Breaking the degeneracy requires probes sensitive to microscopic structure, for example the medium response in jet substructure, the temperature dependence of heavy-quark diffusion, and the absolute normalisation of the electromagnetic emission rate.

| 立場 View | 核心主張 Claim | 弱點 Weakness |
|---|---|---|
| 流體唯象 Hydro phenomenology | 守恆律加狀態方程足以描述軟觀測量 | 不解釋自由度與熱化機制 |
| 弱耦合動理學 Weak-coupling kinetics | 準粒子散射可算輸運係數 | $T\sim2T_c$ 時 $\eta/s$ 偏大、熱化太慢 |
| 全息強耦合 Holography | $\eta/s=1/(4\pi)$、快速熱化 | 理論不是 QCD，無禁閉與手徵對稱破缺的真實結構 |

### 分歧 2：初態是 Glauber 幾何漲落還是色玻璃凝聚飽和物理
Glauber 模型把核看成核子的集合，參與者與二元碰撞數由幾何決定，漲落來自核子位置；色玻璃凝聚（CGC）則強調小 $x$ 膠子密度飽和，初態是強經典色場（Glasma），漲落來自色荷構型，飽和動量標度 $Q_s$ 隨核大小與能量增長。兩者都能擬合多重數與 $v_2$，但對偏心率漲落譜、$v_n$ 之間的關聯、以及小系統（p+Pb 甚至 p+p）中流的起源給出不同預言。更尖銳的問題是：小系統中觀測到的類流信號究竟是真流體響應，還是初態動量關聯的贗象？這直接關係到「QGP 能否在質子碰撞中形成」這一概念邊界。判別手段包括多粒子累積量 $v_2\{4\}$ 的符號、流與多重數的標度關係、以及噴注淬火在小系統中的缺席與否。
The Glauber model views a nucleus as a collection of nucleons, the participants and the number of binary collisions are determined by geometry, and fluctuations come from nucleon positions; the colour glass condensate (CGC), by contrast, emphasises small-$x$ gluon-density saturation, the initial state is a strong classical colour field (Glasma), fluctuations come from colour-charge configurations, and the saturation momentum scale $Q_s$ grows with nuclear size and energy. Both can fit multiplicity and $v_2$, but they give different predictions for the eccentricity fluctuation spectrum, for correlations among the $v_n$, and for the origin of flow in small systems (p+Pb and even p+p). The sharper question is: is the flow-like signal observed in small systems a genuine hydrodynamic response, or an artefact of initial-state momentum correlations? This bears directly on the conceptual boundary of "can a QGP form in proton collisions". Discriminating means include the sign of the multi-particle cumulant $v_2\{4\}$, the scaling relation between flow and multiplicity, and the presence or absence of jet quenching in small systems.

### 分歧 3：溫度提取的「多溫度」矛盾
直接光子譜斜率給出有效溫度 $T_{\rm eff}\approx200$–$300$ MeV，粒子產額比給出化學凍結溫度約 156 MeV，夸克偶素序貫熔解給出的又是另一組溫度標度。三者不一致並非實驗錯誤，而是因為光子在整個演化中連續輻射、且受徑向流藍移增寬，斜率溫度是時空平均加流速修正的結果；產額比記錄強子化瞬間；夸克偶素記錄其形成時間與熔解溫度的競爭。分歧提醒我們：「QGP 的溫度」不是一個數，而是一條隨時間下降的曲線 $T(\tau)$，每個探針是這條曲線的不同加權積分。誰把單一溫度當作全部真相，誰就會在數據之間製造假矛盾。正確做法是把輻射率、流速場與凍結條件放進同一時空演化中做全局擬合。
The slope of the direct-photon spectrum gives an effective temperature $T_{\rm eff}\approx200$–$300$ MeV, particle yield ratios give a chemical freeze-out temperature of about 156 MeV, and quarkonium sequential melting gives yet another set of temperature scales. That the three are inconsistent is not an experimental error, but because photons radiate continuously throughout the evolution and are broadened by the radial-flow blue shift, the slope temperature is the result of a space-time average plus a flow-velocity correction; yield ratios record the moment of hadronisation; quarkonia record the competition between their formation time and melting temperature. The disagreement reminds us: "the temperature of the QGP" is not a number but a curve $T(\tau)$ decreasing with time, and each probe is a different weighted integral of this curve. Whoever treats a single temperature as the whole truth will manufacture false contradictions among the data. The correct approach is to put the emission rate, the flow-velocity field and the freeze-out conditions into the same space-time evolution and perform a global fit.

---

## 三、深度理解：10 個問題

1. **Bjorken 能量密度**：由橫能量產額估計初態能量密度時，$\tau_0$ 的不確定度如何傳播？為何 $\epsilon\propto1/\tau_0$ 使「初始溫度」永遠帶有形成時間的模型依賴？
   **Bjorken energy density**: when estimating the initial energy density from the transverse-energy yield, how does the uncertainty in $\tau_0$ propagate? Why does $\epsilon\propto1/\tau_0$ make the "initial temperature" always carry a model dependence on the formation time?
2. **剪切黏度**：$\eta/s\approx0.1$ 為何被解讀為強耦合證據？弱耦合計算中 $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$ 的參數依賴說明了甚麼？
   **Shear viscosity**: why is $\eta/s\approx0.1$ interpreted as evidence of strong coupling? What does the parameter dependence $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$ in weak-coupling calculations indicate?
3. **流標度**：$v_n\propto\epsilon_n$ 的線性響應在甚麼條件下失效？非線性耦合（如 $v_4$ 含 $v_2^2$ 項）如何用來檢驗流體圖像？
   **Flow scaling**: under what conditions does the linear response $v_n\propto\epsilon_n$ fail? How can nonlinear coupling (for example the $v_4$ term containing $v_2^2$) be used to test the hydrodynamic picture?
4. **噴注能量損失**：碰撞損失與輻射損失對路徑長度 $L$ 的依賴有何不同（$L$ 對 $L^2$）？$\hat q$ 如何把介質密度與耦合打包成一個可測參數？
   **Jet energy loss**: how do collisional loss and radiative loss differ in their dependence on path length $L$ ($L$ versus $L^2$)? How does $\hat q$ package the medium density and coupling into a single measurable parameter?
5. **HBT 干涉**：雙粒子關聯為何能量度源的時空尺寸？$R_{\rm out}\ne R_{\rm side}$ 透露了發射持續時間與膨脹的甚麼信息？
   **HBT interferometry**: why can two-particle correlations measure the space-time size of the source? What information does $R_{\rm out}\ne R_{\rm side}$ reveal about the emission duration and the expansion?
6. **重夸克擴散**：粲夸克既被壓低（$R_{AA}\approx0.4$）又參與集體流，這對空間擴散係數 $D_s$ 給出怎樣的雙重約束？
   **Heavy-quark diffusion**: the charm quark is both suppressed ($R_{AA}\approx0.4$) and participates in collective flow; what double constraint does this give on the spatial diffusion coefficient $D_s$?
7. **夸克偶素序貫熔解**：色屏蔽半徑 $r_D\propto1/T$ 如何把束縛態尺寸排序轉化為溫度計？粲夸克再結合（regeneration）為何在 LHC 能量下污染 $J/\psi$ 溫度計？
   **Quarkonium sequential melting**: how does the colour-screening radius $r_D\propto1/T$ convert the ordering of bound-state sizes into a thermometer? Why does charm-quark regeneration contaminate the $J/\psi$ thermometer at LHC energies?
8. **直接光子**：熱光子輻射率 $\propto T^4$ 量級的陡峭依賴為何使光子對早期高溫階段最敏感？徑向流藍移如何系統性抬高斜率溫度？
   **Direct photons**: why does the steep dependence of the thermal-photon emission rate, of order $\propto T^4$, make photons most sensitive to the early high-temperature stage? How does the radial-flow blue shift systematically raise the slope temperature?
9. **狀態方程敏感性**：聲速 $c_s^2=dp/d\epsilon$ 在 $T_c$ 附近的極小值（約 0.15，低於共形值 1/3）如何影響膨脹加速度與流的建立時間？
   **Equation-of-state sensitivity**: how does the minimum of the speed of sound $c_s^2=dp/d\epsilon$ near $T_c$ (about 0.15, below the conformal value 1/3) affect the expansion acceleration and the flow build-up time?
10. **貝葉斯提取**：多觀測量聯合擬合中，初態模型、$\eta/s(T)$、$\zeta/s(T)$ 與 $T_{\rm switch}$ 的簡併方向如何被不同觀測量的敏感性差異打破？後驗寬度代表甚麼？
   **Bayesian extraction**: in joint multi-observable fits, how are the degeneracy directions among the initial-state model, $\eta/s(T)$, $\zeta/s(T)$ and $T_{\rm switch}$ broken by the differing sensitivities of different observables? What does the posterior width represent?

---

## Deep Dive 1：QCD 相圖與格點狀態方程

格點 QCD 把歐氏路徑積分離散到四維格點上，是目前唯一能從第一原理計算 $\mu_B=0$ 熱力學的方法。Bazavov (2014) 等合作組給出的狀態方程顯示，壓強 $p/T^4$ 在 $T_c$ 附近快速上升但仍低於 Stefan–Boltzmann 自由氣體極限，痕量反常 $(\epsilon-3p)/T^4$ 出現峰值，標誌著共形對稱性的最大破缺。自由氣體極限可作量級錨點：

Lattice QCD discretises the Euclidean path integral onto a four-dimensional lattice and is currently the only method that can calculate $\mu_B=0$ thermodynamics from first principles. The equation of state given by Bazavov (2014) and other collaborations shows that the pressure $p/T^4$ rises rapidly near $T_c$ but remains below the Stefan–Boltzmann free-gas limit, and the trace anomaly $(\epsilon-3p)/T^4$ exhibits a peak, marking the maximal breaking of conformal symmetry. The free-gas limit can serve as an order-of-magnitude anchor:

$$ \frac{p_{\rm SB}}{T^4}=\frac{\pi^2}{45}\left(16+\frac{21}{2}N_f\right) $$

其中 16 來自膠子的色與極化自由度，$N_f$ 為活躍夸克味數。實際壓強在 $T\approx2T_c$ 仍只有極限值的八成左右，說明相互作用修正不可忽略——這與強耦合液體圖像自洽。聲速由狀態方程微分得到：

Here 16 comes from the colour and polarisation degrees of freedom of the gluons, and $N_f$ is the number of active quark flavours. The actual pressure at $T\approx2T_c$ is still only about eighty percent of the limiting value, showing that interaction corrections cannot be ignored — self-consistent with the strongly coupled liquid picture. The speed of sound is obtained by differentiating the equation of state:

$$ c_s^2=\frac{dp}{d\epsilon}=\frac{s}{T\,ds/dT} $$

它在 $T_c$ 附近降到約 0.15 的極小值，意味著介質在跨越區「變軟」：同樣的能量密度梯度產生更小的壓力梯度，膨脹加速變慢，系統在該溫區停留更久，體黏度效應與漲落信號都被放大。化學凍結的統計強子化模型把產額比擬合為大正則系綜，得到 $T_{\rm ch}\approx156$ MeV、$\mu_B\approx0$–$20$ MeV（RHIC/LHC 高能端），$\mu_S$ 與 $\mu_Q$ 由奇異數與電荷守恆決定而非自由參數。Andronic (2018) 的系統擬合顯示凍結線在 $T$–$\mu_B$ 平面上緊貼格點跨越線，這一巧合暗示強子化與化學平衡的建立是同一物理過程。向大 $\mu_B$ 推進時格點方法受符號問題阻礙，只能靠泰勒展開與虛化學勢外推，臨界點搜尋因此必須依賴實驗的漲落觀測量：淨質子數分佈的峰度 $\kappa\sigma^2$ 在臨界點附近應出現非單調能量依賴，這正是 RHIC 能量掃描的核心測量。
It falls near $T_c$ to a minimum of about 0.15, meaning that the medium "softens" in the crossover region: the same energy-density gradient produces a smaller pressure gradient, the expansion acceleration slows, the system stays longer in that temperature region, and bulk-viscosity effects and fluctuation signals are both amplified. The statistical hadronisation model of chemical freeze-out fits yield ratios as a grand-canonical ensemble, obtaining $T_{\rm ch}\approx156$ MeV and $\mu_B\approx0$–$20$ MeV (at the high-energy end of RHIC/LHC), while $\mu_S$ and $\mu_Q$ are determined by strangeness and charge conservation rather than being free parameters. The systematic fits of Andronic (2018) show that the freeze-out line in the $T$–$\mu_B$ plane closely hugs the lattice crossover line; this coincidence suggests that hadronisation and the establishment of chemical equilibrium are the same physical process. When pushing to large $\mu_B$, the lattice method is hindered by the sign problem and can only rely on Taylor expansion and imaginary-chemical-potential extrapolation, so the critical-point search must depend on experimental fluctuation observables: the kurtosis $\kappa\sigma^2$ of the net-proton number distribution should show a non-monotonic energy dependence near the critical point, and this is precisely the core measurement of the RHIC beam-energy scan.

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

The inputs of the Glauber model are only the nuclear density distribution (a Woods–Saxon profile) and the nucleon–nucleon inelastic cross section (at $\sqrt{s_{NN}}=200$ GeV, $\sigma_{NN}\approx42$ mb; at LHC energies, about 64–70 mb; the 64 mb of the original notes corresponds to the LHC order of magnitude). Monte Carlo sampling draws nucleon positions event by event and determines the participants and the number of binary collisions $N_{\rm coll}$, thereby obtaining the initial energy-density profile and the eccentricities of each order:

$$ \epsilon_n e^{in\Phi_n}=-\frac{\langle r^n e^{in\phi}\rangle}{\langle r^n\rangle} $$

其中平均按能量密度加權。CGC 圖像則從飽和出發：小 $x$ 膠子佔據數大到重組與分裂平衡，飽和標度 $Q_s^2\propto A^{1/3}$，碰撞瞬間的強色場（Glasma）以經典楊—米爾斯方程演化，天然產生長程 rapidity 關聯（「嶺」結構）。IP-Glasma 模型把核子子結構漲落（熱點）也納入，能同時描述多重數漲落與流諧波關聯，是目前貝葉斯分析中表現最好的初態模型之一。關鍵判別量包括：$v_2$ 與 $v_3$ 的事件平面關聯、對稱累積量 $SC(4,2)$ 的符號、以及超中心碰撞中 $v_2/\epsilon_2$ 的標度。初態研究的方法論教訓是：平均幾何只決定 $v_2$ 的一半故事，漲落譜的形狀才是區分模型的指紋，正如只知道平均身高無法區分兩個族群。
Here the average is weighted by the energy density. The CGC picture, by contrast, starts from saturation: small-$x$ gluon occupation numbers are large enough that recombination and splitting balance, the saturation scale satisfies $Q_s^2\propto A^{1/3}$, and the strong colour field (Glasma) at the moment of collision evolves by the classical Yang–Mills equations, naturally producing long-range rapidity correlations (the "ridge" structure). The IP-Glasma model also includes nucleon-substructure fluctuations (hot spots) and can simultaneously describe multiplicity fluctuations and flow-harmonic correlations; it is currently one of the best-performing initial-state models in Bayesian analyses. Key discriminating quantities include the event-plane correlations of $v_2$ and $v_3$, the sign of the symmetric cumulant $SC(4,2)$, and the scaling of $v_2/\epsilon_2$ in ultracentral collisions. The methodological lesson of initial-state research is that the average geometry determines only half the story of $v_2$; the shape of the fluctuation spectrum is the fingerprint that distinguishes models, just as knowing only the average height cannot distinguish two populations.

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

The entire content of hydrodynamics is energy-momentum conservation, $\partial_\mu T^{\mu\nu}=0$, plus constitutive relations. The energy-momentum tensor of an ideal fluid is:

$$ T^{\mu\nu}=(\epsilon+p)u^\mu u^\nu-p\,g^{\mu\nu} $$

黏性修正引入剪切應力 $\pi^{\mu\nu}$ 與體黏性壓強 $\Pi$，二階 Israel–Stewart 理論為它們寫下弛豫方程，避免一階 Navier–Stokes 的非因果傳播：

Viscous corrections introduce the shear stress $\pi^{\mu\nu}$ and the bulk viscous pressure $\Pi$; second-order Israel–Stewart theory writes relaxation equations for them, avoiding the acausal propagation of first-order Navier–Stokes:

$$ \tau_\pi \dot\pi^{\langle\mu\nu\rangle}+\pi^{\mu\nu}=2\eta\sigma^{\mu\nu}+\cdots $$

其中 $\sigma^{\mu\nu}$ 是流速剪切張量，$\tau_\pi$ 是弛豫時間。Bjorken (1978) 的縱向標度膨脹解給出最簡圖景：能量密度隨固有時 $\epsilon\propto\tau^{-4/3}$（理想氣體狀態方程），溫度 $T\propto\tau^{-1/3}$。橫向膨脹在此基礎上建立徑向流，粒子譜被藍移、呈現質量排序的斜率溫度；各向異性壓力梯度建立橢圓流。流諧波的定義是方位角傅里葉係數：

Here $\sigma^{\mu\nu}$ is the flow-velocity shear tensor and $\tau_\pi$ is the relaxation time. The longitudinal scaling-expansion solution of Bjorken (1978) gives the simplest picture: the energy density varies with proper time as $\epsilon\propto\tau^{-4/3}$ (for an ideal-gas equation of state), and the temperature as $T\propto\tau^{-1/3}$. On this basis, transverse expansion builds up radial flow, particle spectra are blue-shifted and show mass-ordered slope temperatures, and anisotropic pressure gradients build up elliptic flow. The flow harmonics are defined as azimuthal Fourier coefficients:

$$ v_n=\langle\cos[n(\phi-\Psi_n)]\rangle $$

黏度對 $v_n$ 的阻尼隨 $n$ 增大而增強，近似 $v_n\propto\epsilon_n\exp(-n^2\eta/s\times\text{const})$，這就是多諧波測量能提取 $\eta/s$ 的原因。粒子化階段用 Cooper–Frye 公式把流體場轉化為粒子譜：

The damping of $v_n$ by viscosity strengthens as $n$ increases, approximately $v_n\propto\epsilon_n\exp(-n^2\eta/s\times\text{const})$, and this is why multi-harmonic measurements can extract $\eta/s$. The particlisation stage uses the Cooper–Frye formula to convert the fluid fields into particle spectra:

$$ E\frac{dN}{d^3p}=\int_\Sigma p^\mu d\Sigma_\mu\, f(x,p) $$

凍結面 $\Sigma$ 的選取（等溫面 $T_{\rm switch}$）與黏性修正 $\delta f$ 的形式是系統不確定度的重要來源。Song (2011) 的 VISH2+1 與後續 MUSIC 框架證明，含漲落初態的逐事件黏性流體能同時描述譜、$v_n$ 與 HBT 半徑，把 $\eta/s$ 約束在 0.1–0.2 區間。
The choice of the freeze-out surface $\Sigma$ (the isothermal surface $T_{\rm switch}$) and the form of the viscous correction $\delta f$ are important sources of systematic uncertainty. The VISH2+1 framework of Song (2011) and the subsequent MUSIC framework proved that event-by-event viscous hydrodynamics with a fluctuating initial state can simultaneously describe spectra, $v_n$ and HBT radii, constraining $\eta/s$ to the interval 0.1–0.2.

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

硬部分子穿越介質的能量損失分兩類：碰撞（彈性）損失正比於路徑長度 $L$，輻射（非彈性）損失因 LPM 相干效應正比於 $L^2$，後者在高能時主導。Baier (1997) 的 BDMPS 形式把輻射譜與介質參數 $\hat q$ 聯繫起來，$\hat q$ 定義為單位路徑的平均橫動量平方展寬：

The energy loss of hard partons traversing the medium is of two types: collisional (elastic) loss is proportional to the path length $L$, radiative (inelastic) loss, because of the LPM coherence effect, is proportional to $L^2$, and the latter dominates at high energy. The BDMPS formalism of Baier (1997) relates the radiation spectrum to the medium parameter $\hat q$, where $\hat q$ is defined as the average transverse-momentum-squared broadening per unit path:

$$ \hat q=\frac{\langle k_\perp^2\rangle}{L} $$

特徵輻射能量 $\omega_c=\tfrac12\hat q L^2$ 決定損失量級 $\Delta E\sim\alpha_s C_R\omega_c$，其中 $C_R$ 是部分子的色因子（膠子大於夸克，預言膠子噴注被淬火得更厲害）。核修正因子把壓低量化：

The characteristic radiation energy $\omega_c=\tfrac12\hat q L^2$ determines the magnitude of the loss, $\Delta E\sim\alpha_s C_R\omega_c$, where $C_R$ is the parton's colour factor (larger for a gluon than for a quark, predicting that gluon jets are quenched more strongly). The nuclear modification factor quantifies the suppression:

$$ R_{AA}(p_T)=\frac{dN^{AA}/dp_T}{\langle T_{AA}\rangle\, d\sigma^{pp}/dp_T} $$

$R_{AA}\approx0.2$ 意味著產額只剩無介質預期的五分之一。現代噴注子結構觀測量（軟滴 $z_g$、$\theta_g$、噴注形狀、碎裂函數比）進一步分辨能量損失的微觀機制：是單個硬分裂被介質改寫，還是軟輻射被相干抑制？介質響應——被噴注踢出的介質粒子形成的尾跡——甚至能讓「損失的能量去了哪裡」變成可測問題。JETSCAPE (2021) 的貝葉斯分析用多種噴注與強子觀測量提取 $\hat q/T^3$ 的溫度依賴，發現其在 $T_c$ 附近增強，與強耦合圖像一致。方法論上，噴注物理的難點在於初態核效應（核部分子分佈函數）、能量損失漲落與介質演化的耦合，任何單一觀測量的解釋都必須放進完整事件生成器中檢驗。
$R_{AA}\approx0.2$ means that the yield is only one fifth of the no-medium expectation. Modern jet-substructure observables (soft-drop $z_g$, $\theta_g$, jet shape, fragmentation-function ratios) further resolve the microscopic mechanism of energy loss: is a single hard splitting rewritten by the medium, or is soft radiation coherently suppressed? The medium response — the wake formed by medium particles kicked by the jet — can even make "where did the lost energy go" a measurable question. The Bayesian analysis of JETSCAPE (2021) used multiple jet and hadron observables to extract the temperature dependence of $\hat q/T^3$, finding it enhanced near $T_c$, consistent with the strong-coupling picture. Methodologically, the difficulty of jet physics lies in the coupling of initial-state nuclear effects (nuclear parton distribution functions), energy-loss fluctuations and medium evolution; the interpretation of any single observable must be tested in a complete event generator.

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

The heavy-quark masses $m_c\approx1.3$ GeV and $m_b\approx4.2$ GeV are far greater than the medium temperature; they are produced at the very beginning of the collision and afterwards diffuse in the medium in the manner of Brownian motion, for which the Langevin equation is the effective description:

$$ \frac{dp_i}{dt}=-\eta_D p_i+\xi_i(t),\qquad \langle\xi_i(t)\xi_j(t')\rangle=\kappa\,\delta_{ij}\delta(t-t') $$

拖曳係數 $\eta_D$ 與動量擴散係數 $\kappa$ 由漲落—耗散關係聯繫，空間擴散係數 $D_s=T/(m\eta_D)$ 的唯象值 $2\pi T D_s\approx2$–$6$，接近全息預言，說明粲夸克與介質耦合之強出乎弱耦合預期。夸克偶素方面，色屏蔽使束縛勢在德拜半徑 $r_D\propto1/(gT)$ 處被截斷，半徑大於 $r_D$ 的態無法束縛，於是 $\psi'$、$\chi_c$ 先熔，$J/\psi$ 次之，$\Upsilon$ 家族按 3S、2S、1S 序貫壓低，LHC 數據與此排序一致；但 $J/\psi$ 在 LHC 還獲得粲夸克再結合的增益，必須用 $p_T$ 依賴與橢圓流把熔解與再生分開。電磁探針（直接光子、雙輕子）不參與強相互作用，一經產生便逃逸，攜帶產生時刻的溫度信息：熱光子輻射率陡峭依賴溫度，雙輕子不變質量譜的斜率不受徑向流藍移污染，是更乾淨的溫度計。Adare (2015) 的 PHENIX 直接光子 $v_2$ 之謎——光子流大得像晚期產生、產額卻高得像早期產生——至今仍是檢驗預平衡與輻射率計算的試金石。
The drag coefficient $\eta_D$ and the momentum diffusion coefficient $\kappa$ are related by the fluctuation–dissipation relation, and the phenomenological value of the spatial diffusion coefficient $D_s=T/(m\eta_D)$, namely $2\pi T D_s\approx2$–$6$, is close to the holographic prediction, showing that the coupling of the charm quark to the medium is stronger than weak-coupling expectations. For quarkonia, colour screening truncates the binding potential at the Debye radius $r_D\propto1/(gT)$; states with radius larger than $r_D$ cannot bind, so $\psi'$ and $\chi_c$ melt first, $J/\psi$ next, and the $\Upsilon$ family is sequentially suppressed in the order 3S, 2S, 1S, with LHC data consistent with this ordering; but the $J/\psi$ at the LHC also gains from charm-quark recombination, and the $p_T$ dependence and elliptic flow must be used to separate melting from regeneration. Electromagnetic probes (direct photons, dileptons) do not participate in the strong interaction; once produced they escape, carrying the temperature information of the production moment: the thermal-photon emission rate depends steeply on temperature, and the slope of the dilepton invariant-mass spectrum is not contaminated by the radial-flow blue shift, making it a cleaner thermometer. The PHENIX direct-photon $v_2$ puzzle of Adare (2015) — photon flow as large as if produced late, yet a yield as high as if produced early — remains a touchstone for testing pre-equilibrium and emission-rate calculations.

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

Bjorken (1983) 的估計假設縱向標度膨脹與橫向面積 $\pi R^2$ 內能量均勻分佈，初態能量密度為：

The estimate of Bjorken (1983) assumes longitudinal scaling expansion and a uniform energy distribution within the transverse area $\pi R^2$; the initial energy density is:

$$ \epsilon(\tau_0)=\frac{1}{\pi R^2\tau_0}\frac{dE_T}{dy} $$

取 Au+Au 200 GeV 中心碰撞 $dE_T/dy\approx500$ GeV、$R\approx6$ fm、$\tau_0\approx1$ fm/$c$，得 $\epsilon\approx4$–$5$ GeV/fm$^3$，已數倍於格點給出的跨越能量密度（約 0.5 GeV/fm$^3$ 量級）；LHC Pb+Pb 則高達約 15 GeV/fm$^3$ 以上。估計的軟肋是 $\tau_0$：若熱化在 0.2 fm/$c$ 已完成，$\epsilon$ 與初始溫度還要更高。因此 Bjorken 估計的正確讀法是下限論證——即使用最保守的形成時間，能量密度也遠超退禁閉門檻。溫度換算需經狀態方程 $\epsilon\propto T^4$（近似），故 $T$ 對 $\tau_0$ 的依賴只是四次方根，初始溫度約 300–500 MeV 的結論相對穩健。
Taking central Au+Au collisions at 200 GeV, with $dE_T/dy\approx500$ GeV, $R\approx6$ fm and $\tau_0\approx1$ fm/$c$, one obtains $\epsilon\approx4$–$5$ GeV/fm$^3$, already several times the crossover energy density given by the lattice (of the order of about 0.5 GeV/fm$^3$); LHC Pb+Pb reaches as high as about 15 GeV/fm$^3$ or more. The weak point of the estimate is $\tau_0$: if thermalisation was already completed at 0.2 fm/$c$, $\epsilon$ and the initial temperature would be even higher. The correct reading of the Bjorken estimate is therefore as a lower-bound argument — even using the most conservative formation time, the energy density far exceeds the deconfinement threshold. Converting to temperature requires the equation of state $\epsilon\propto T^4$ (approximately), so the dependence of $T$ on $\tau_0$ is only a fourth root, and the conclusion of an initial temperature of about 300–500 MeV is relatively robust.

## 詳解 2：為何 $\eta/s\approx0.1$ 意味著強耦合

弱耦合動理學給出 $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$，$\alpha_s$ 越小、平均自由程越長、黏度越大；要在 $T\sim2T_c$ 得到 $\eta/s\approx0.1$，需要 $\alpha_s$ 大到微擾論失效。反之，Kovtun (2005) 的全息計算在無限耦合極限給出 $\eta/s=1/(4\pi)\approx0.08$。實驗提取值貼近全息端而非微擾端，故稱 QGP 為強耦合液體。須注意 $1/(4\pi)$ 是猜想而非定理：高階曲率修正與各向異性系統中已有反例，正確表述是「接近量子下限量級」而非「飽和下限」。貝葉斯分析給出的 $\eta/s(T)$ 在 $T_c$ 附近有極小值、向高溫上升，與弱耦合預期定性一致，這條曲線的形狀比單點數值包含更多微觀信息。
Weak-coupling kinetics gives $\eta/s\sim1/(\alpha_s^2\ln\alpha_s^{-1})$: the smaller $\alpha_s$, the longer the mean free path and the larger the viscosity; to obtain $\eta/s\approx0.1$ at $T\sim2T_c$ requires $\alpha_s$ so large that perturbative theory fails. Conversely, the holographic calculation of Kovtun (2005) in the infinite-coupling limit gives $\eta/s=1/(4\pi)\approx0.08$. The experimentally extracted value is close to the holographic end rather than the perturbative end, hence the QGP is called a strongly coupled liquid. Note that $1/(4\pi)$ is a conjecture, not a theorem: counterexamples already exist in higher-curvature corrections and anisotropic systems, so the correct statement is "close to the order of the quantum lower bound", not "saturating the lower bound". The $\eta/s(T)$ given by Bayesian analyses has a minimum near $T_c$ and rises towards high temperature, qualitatively consistent with the weak-coupling expectation; the shape of this curve contains more microscopic information than a single-point value.

## 詳解 3：流響應的線性與非線性

小偏心率時流體響應近似線性，$v_n=\kappa_n\epsilon_n$，響應係數 $\kappa_n$ 隨 $\eta/s$ 增大而減小、隨系統尺寸增大而增大。當 $\epsilon_2$ 很大（半中心碰撞）或考慮高階諧波時，非線性項出現：$v_4$ 含 $\kappa_{4,22}\epsilon_2^2$ 項，$v_5$ 含 $\epsilon_2\epsilon_3$ 耦合項。實驗上把線性與非線性部分分離後，非線性係數與流體預言吻合，是流體圖像的非平凡檢驗——初態動量關聯模型很難自然產生這種模式耦合。線性失效的另一標誌是 $v_2/\epsilon_2$ 隨中心度的變化，它同時受黏度、系統壽命與凍結條件影響，必須用完整模擬而非標度律解讀。
For small eccentricity the hydrodynamic response is approximately linear, $v_n=\kappa_n\epsilon_n$, and the response coefficient $\kappa_n$ decreases as $\eta/s$ increases and increases as the system size increases. When $\epsilon_2$ is very large (semi-central collisions) or higher harmonics are considered, nonlinear terms appear: $v_4$ contains a $\kappa_{4,22}\epsilon_2^2$ term, and $v_5$ contains an $\epsilon_2\epsilon_3$ coupling term. Experimentally, after separating the linear and nonlinear parts, the nonlinear coefficients agree with hydrodynamic predictions, a nontrivial test of the hydrodynamic picture — initial-state momentum-correlation models can hardly produce such mode coupling naturally. Another sign of the failure of linearity is the centrality dependence of $v_2/\epsilon_2$, which is simultaneously affected by viscosity, system lifetime and freeze-out conditions and must be interpreted with complete simulations rather than scaling laws.

## 詳解 4：噴注能量損失與 $\hat q$

碰撞損失來自與介質粒子的彈性散射，$\Delta E_{\rm coll}\propto L$ 且對數依賴能量；輻射損失因形成時間內的相干疊加而 $\Delta E_{\rm rad}\propto\hat q L^2$，高能時主導。$\hat q$ 把介質的色電荷密度、耦合與屏蔽打包成單一輸運參數，唯象提取約為 $\hat q\sim1$–$5$ GeV$^2$/fm（依溫度與模型），比冷核物質大一個量級以上。路徑長度依賴的直接證據是高 $p_T$ 橢圓流：平面外路徑更長、壓低更強。能量損失漲落同樣重要：$R_{AA}$ 對「損失分佈的形狀」敏感而非只對平均值，表面發射偏倚使觀測到的噴注多來自介質邊緣，提取 $\hat q$ 時必須建模這一選擇效應。
Collisional loss comes from elastic scattering with medium particles, $\Delta E_{\rm coll}\propto L$, and depends logarithmically on energy; radiative loss, because of coherent superposition within the formation time, satisfies $\Delta E_{\rm rad}\propto\hat q L^2$ and dominates at high energy. $\hat q$ packages the medium's colour-charge density, coupling and screening into a single transport parameter, with a phenomenological extraction of about $\hat q\sim1$–$5$ GeV$^2$/fm (depending on temperature and model), more than an order of magnitude larger than in cold nuclear matter. Direct evidence for the path-length dependence is high-$p_T$ elliptic flow: the out-of-plane path is longer and the suppression stronger. Energy-loss fluctuations are equally important: $R_{AA}$ is sensitive to the "shape of the loss distribution", not only to its mean, and surface-emission bias makes the observed jets come mostly from the edge of the medium, so extracting $\hat q$ must model this selection effect.

## 詳解 5：HBT 干涉與源尺寸

全同玻色子（如 $\pi^+\pi^+$）的雙粒子關聯函數 $C(q)$ 在小相對動量 $q$ 處因玻色—愛因斯坦統計而增強，增強峰的寬度反比於源尺寸，這就是 Hanbury Brown–Twiss 干涉。高斯參數化給出 $R_{\rm out}$（沿粒子對動量方向）、$R_{\rm side}$（垂直方向）與 $R_{\rm long}$（束流方向）三個半徑，典型值約 4–6 fm。$R_{\rm out}^2-R_{\rm side}^2$ 與發射持續時間平方相關；早期「HBT 之謎」是流體模型預言的發射時長遠大於數據，後來靠更硬的狀態方程、更早的熱化與黏性修正緩解。半徑隨粒子對橫質量 $m_T$ 下降是膨脹源的標誌：流速場使不同動量的粒子來自源的不同區域，有效均勻性區域縮小。HBT 因此同時量度凍結體積、壽命與流速剖面，是流體模型的時空校驗。
The two-particle correlation function $C(q)$ of identical bosons (for example $\pi^+\pi^+$) is enhanced at small relative momentum $q$ because of Bose–Einstein statistics, and the width of the enhancement peak is inversely proportional to the source size; this is Hanbury Brown–Twiss interferometry. A Gaussian parametrisation gives three radii, $R_{\rm out}$ (along the pair-momentum direction), $R_{\rm side}$ (the perpendicular direction) and $R_{\rm long}$ (the beam direction), with typical values of about 4–6 fm. $R_{\rm out}^2-R_{\rm side}^2$ is related to the square of the emission duration; the early "HBT puzzle" was that the emission duration predicted by hydrodynamic models was far larger than the data, later alleviated by a stiffer equation of state, earlier thermalisation and viscous corrections. That the radii decrease with pair transverse mass $m_T$ is a signature of an expanding source: the flow-velocity field makes particles of different momenta come from different regions of the source, and the effective homogeneity region shrinks. HBT therefore simultaneously measures the freeze-out volume, the lifetime and the flow-velocity profile, and is a space-time check of the hydrodynamic model.

## 詳解 6：重夸克擴散的雙重約束

粲夸克 $R_{AA}\approx0.4$ 說明它損失了大量能量，$D$ 介子 $v_2$ 顯著非零說明它又被介質拖著一起流動；兩者合起來要求拖曳強、擴散慢，即 $2\pi T D_s\approx2$–$6$。若耦合弱，粲夸克應幾乎不損失也不流動；若完全熱化，$R_{AA}$ 的 $p_T$ 形狀又與數據不符。底夸克質量更大、拖曳更弱，$B$ 介子壓低較輕，質量排序與朗之萬圖像一致。$D_s$ 的溫度依賴是區分微觀機制的關鍵：微擾計算給出隨 $T$ 上升的 $D_s$，全息給出近常數的 $2\pi TD_s$，未來精確數據可望裁決。注意強子化階段的併合（coalescence）也會給 $D$ 介子額外的 $v_2$，提取 $D_s$ 時必須與強子化模型聯合擬合。
Charm $R_{AA}\approx0.4$ shows that it has lost a large amount of energy, and a significantly nonzero $D$-meson $v_2$ shows that it is also dragged by the medium to flow together with it; together these require strong drag and slow diffusion, that is, $2\pi T D_s\approx2$–$6$. If the coupling were weak, charm should almost neither lose energy nor flow; if it were fully thermalised, the $p_T$ shape of $R_{AA}$ would not match the data. The bottom quark has a larger mass and weaker drag, $B$-meson suppression is lighter, and the mass ordering is consistent with the Langevin picture. The temperature dependence of $D_s$ is the key to distinguishing microscopic mechanisms: perturbative calculations give $D_s$ rising with $T$, holography gives a nearly constant $2\pi TD_s$, and future precision data are expected to adjudicate. Note that coalescence in the hadronisation stage also gives $D$ mesons extra $v_2$, so extracting $D_s$ must be jointly fitted with a hadronisation model.

## 詳解 7：序貫熔解與再結合

色屏蔽圖像下，束縛態的熔解溫度與其半徑成反比：$\psi'$ 與 $\chi_c$ 在約 $1.1T_c$、$J/\psi$ 在約 $2T_c$ 量級、$\Upsilon(2S)$ 約 $1.5T_c$、$\Upsilon(1S)$ 約 $2.5T_c$ 以上才熔解（原筆記表格的量級）。$\Upsilon$ 家族因底夸克產額低、再結合可忽略，是最乾淨的序貫溫度計，CMS 數據顯示 3S 幾乎完全壓低、2S 強壓低、1S 部分壓低，與排序一致。$J/\psi$ 在 LHC 則有大量粲夸克對在強子化時再結合生成，低 $p_T$ 區產額被增益、且帶有集體流，必須把熔解與再生兩項同時建模；RHIC 能量下再生較弱，$J/\psi$ 壓低更接近純熔解圖像。現代處理用輸運方程同時描述解離與再生，速率由同一介質溫度歷史決定。
In the colour-screening picture, the melting temperature of a bound state is inversely proportional to its radius: $\psi'$ and $\chi_c$ melt at about $1.1T_c$, $J/\psi$ at of the order of about $2T_c$, $\Upsilon(2S)$ at about $1.5T_c$, and $\Upsilon(1S)$ only above about $2.5T_c$ (the orders of magnitude in the original notes' table). Because the bottom-quark yield is low and recombination is negligible, the $\Upsilon$ family is the cleanest sequential thermometer; CMS data show 3S almost completely suppressed, 2S strongly suppressed and 1S partially suppressed, consistent with the ordering. The $J/\psi$ at the LHC has many charm-quark pairs recombining at hadronisation to form it, so the low-$p_T$ yield is enhanced and carries collective flow, and the melting and regeneration terms must be modelled simultaneously; at RHIC energy regeneration is weaker and $J/\psi$ suppression is closer to the pure melting picture. The modern treatment uses transport equations to describe dissociation and regeneration simultaneously, with rates determined by the same medium temperature history.

## 詳解 8：直接光子的早期敏感性與藍移

熱光子輻射率近似 $\propto T^4 e^{-E/T}$ 量級，對溫度指數敏感，儘管早期高溫階段時空體積小，其貢獻仍主導高 $E$ 區光子譜；斜率溫度 $T_{\rm eff}\approx200$–$300$ MeV 高於 $T_c$，正是早期輻射的證據。但徑向流使晚期光子藍移、譜變硬，斜率溫度被系統性抬高，必須用完整時空積分而非單溫擬合解讀。光子 $v_2$ 大是未解之謎：早期光子應幾乎無流，數據卻顯示與強子相近的 $v_2$，可能指向預平衡階段的強輻射、輻射率計算缺失的貢獻、或初態磁場效應。雙輕子質量譜斜率不受藍移影響，NA60 與 STAR 的低質量雙輕子結果給出與跨越溫度相容的平均溫度，是光子圖像的重要交叉檢驗。
The thermal-photon emission rate is approximately of order $\propto T^4 e^{-E/T}$ and is exponentially sensitive to temperature; although the space-time volume of the early high-temperature stage is small, its contribution still dominates the photon spectrum in the high-$E$ region, and a slope temperature $T_{\rm eff}\approx200$–$300$ MeV higher than $T_c$ is precisely evidence of early emission. But radial flow blue-shifts late photons and hardens the spectrum, so the slope temperature is systematically raised and must be interpreted with a complete space-time integral rather than a single-temperature fit. The large photon $v_2$ is an unresolved puzzle: early photons should have almost no flow, yet the data show a $v_2$ similar to that of hadrons, which may point to strong emission in the pre-equilibrium stage, missing contributions in emission-rate calculations, or initial magnetic-field effects. The dilepton mass-spectrum slope is unaffected by the blue shift, and the low-mass dilepton results of NA60 and STAR give an average temperature compatible with the crossover temperature, an important cross-check of the photon picture.

## 詳解 9：狀態方程軟硬與膨脹動力學

聲速決定壓力波傳播與膨脹加速的效率：$c_s^2$ 在 $T_c$ 附近降至約 0.15，系統在跨越區「變軟」，徑向流建立變慢、壽命變長、HBT 半徑與流諧波的建立時間都被推遲。若誤用共形狀態方程 $c_s^2=1/3$，模型會高估加速、低估壽命，進而誤判 $\eta/s$。體黏度 $\zeta/s$ 預期在 $T_c$ 附近出現峰值，其效應（降低有效壓強、改變譜斜率）與軟狀態方程部分簡併，貝葉斯分析必須同時擬合兩者。格點狀態方程的不確定度目前已小於唯象提取的其他誤差源，它是整個流體框架最堅實的一塊基石；向有限 $\mu_B$ 延伸的狀態方程則仍是能量掃描分析的主要系統誤差。
The speed of sound determines the efficiency of pressure-wave propagation and expansion acceleration: $c_s^2$ falls near $T_c$ to about 0.15, the system "softens" in the crossover region, radial flow builds up more slowly, the lifetime is longer, and the HBT radii and the flow-harmonic build-up times are both delayed. If a conformal equation of state with $c_s^2=1/3$ were mistakenly used, the model would overestimate the acceleration and underestimate the lifetime, thereby misjudging $\eta/s$. The bulk viscosity $\zeta/s$ is expected to peak near $T_c$, and its effects (lowering the effective pressure, changing spectrum slopes) are partially degenerate with the soft equation of state, so Bayesian analyses must fit both simultaneously. The uncertainty of the lattice equation of state is currently smaller than other error sources in phenomenological extraction, and it is the most solid cornerstone of the whole hydrodynamic framework; the equation of state extended to finite $\mu_B$ remains the main systematic error in beam-energy-scan analyses.

## 詳解 10：貝葉斯全局分析的方法論

貝葉斯框架把模型參數 $\theta$（初態、$\eta/s(T)$ 節點、$\zeta/s(T)$、$T_{\rm switch}$ 等）與觀測量之間的昂貴模擬用高斯過程仿真器替代，再以馬爾可夫鏈蒙特卡洛抽樣後驗 $P(\theta|\text{data})$。Bernhard (2019) 的分析用約二十個觀測量同時約束十餘參數，得到 $\eta/s(T)$ 與 $\zeta/s(T)$ 的可信區間，並證明不同觀測量確實打破簡併：多重數定歸一化、平均 $p_T$ 定體黏度與切換溫度、$v_n$ 譜定剪切黏度、HBT 定壽命。後驗寬度是「在給定模型框架內」的不確定度，不含框架本身錯誤（如初態模型類別）的系統誤差，因此模型比較（貝葉斯證據）與後驗預測檢驗同等重要。這套方法論已成為重離子唯象的標準，也反過來指導實驗：哪些新觀測量能最有效縮小後驗，就是下一個測量目標。
The Bayesian framework replaces the expensive simulations between model parameters $\theta$ (initial state, $\eta/s(T)$ nodes, $\zeta/s(T)$, $T_{\rm switch}$, etc.) and observables with a Gaussian-process emulator, and then samples the posterior $P(\theta|\text{data})$ by Markov chain Monte Carlo. The analysis of Bernhard (2019) used about twenty observables to constrain more than ten parameters simultaneously, obtained credible intervals for $\eta/s(T)$ and $\zeta/s(T)$, and proved that different observables do indeed break the degeneracies: multiplicity fixes the normalisation, mean $p_T$ fixes the bulk viscosity and switching temperature, the $v_n$ spectrum fixes the shear viscosity, and HBT fixes the lifetime. The posterior width is the uncertainty "within a given model framework" and does not include the systematic error of the framework itself being wrong (for example the initial-state model class), so model comparison (Bayesian evidence) and posterior predictive checks are equally important. This methodology has become standard in heavy-ion phenomenology and in turn guides experiment: whichever new observable can most effectively shrink the posterior is the next measurement target.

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

The five main threads converge as follows. First, the QGP is a strongly coupled near-perfect fluid, $\eta/s$ is close to the order of the quantum lower bound, and collective behaviour rather than free-particle orbits is the correct descriptive language. Second, collective flow harmonics are Fourier fingerprints of initial-geometry fluctuations, and the linear and nonlinear responses simultaneously test the initial-state model and the transport coefficients. Third, hard probes provide tomographic information: the $\hat q$ of jets, the $D_s$ of heavy quarks and the sequential melting of quarkonia measure the medium density, coupling and temperature from different angles. Fourth, the lattice QCD equation of state and the crossover at $T_c\approx156$ MeV are the thermodynamic anchor of the whole framework, and the position of the critical point remains an open question. Fifth, Bayesian global analysis quantifies the uncertainties of the multi-stage cascade model, turning "extracting QGP properties" from a qualitative narrative into falsifiable statistical inference.

必讀文獻：Bjorken (1983) 的能量密度估計、Kovtun (2005) 的黏度下限、Song (2011) 的逐事件黏性流體、Bernhard (2019) 的貝葉斯提取、JETSCAPE (2021) 的噴注分析。工具鏈建議：用 MUSIC 或 VISHNU 跑流體演化，用 JETSCAPE 做噴注—介質耦合，用 THERMINATOR 理解統計強子化。產出目標：親手用 $dE_T/dy$ 重算 Bjorken 能量密度、用公開的 $v_n$ 數據擬合響應係數 $\kappa_n$、並寫一頁說明光子 $v_2$ 之謎的可能出路。能把這三件事講清楚，就真正掌握了本課的心智模型，而不僅僅是記住了名詞。
Essential reading: the energy-density estimate of Bjorken (1983), the viscosity bound of Kovtun (2005), the event-by-event viscous hydrodynamics of Song (2011), the Bayesian extraction of Bernhard (2019), and the jet analysis of JETSCAPE (2021). Toolchain recommendations: use MUSIC or VISHNU to run hydrodynamic evolution, use JETSCAPE for jet–medium coupling, and use THERMINATOR to understand statistical hadronisation. Output goals: personally recalculate the Bjorken energy density using $dE_T/dy$, fit the response coefficients $\kappa_n$ using public $v_n$ data, and write one page explaining possible ways out of the photon $v_2$ puzzle. Being able to explain these three things clearly means truly mastering the mental model of this course, rather than merely remembering terms.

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
The method for using this table is to read it backwards: given a physical quantity one wants to extract, first list the observables sensitive to it, then check whether these observables' sensitivities to other parameters are orthogonal; the better the orthogonality, the weaker the degeneracy in a joint fit.

## Key Concepts (Bilingual)

| Term | English note |
|---|---|
| Quark-gluon plasma (QGP) | Strongly coupled near-perfect fluid formed when colour confinement fails |
| Crossover temperature $T_c$ | About 156 MeV at $\mu_B=0$ from lattice QCD |
| Elliptic flow $v_2$ | Azimuthal anisotropy from the almond-shaped overlap geometry |
| Triangular flow $v_3$ | Harmonic arising from event-by-event fluctuations |
| Shear viscosity $\eta/s$ | Extracted at about 0.1-0.2, near the $1/(4\pi)$ scale |
| Jet quenching $\hat q$ | Transverse-momentum broadening per unit path length |
| Nuclear modification factor $R_{AA}$ | About 0.2 for high-$p_T$ charged hadrons at the LHC |
| Sequential melting | Quarkonium suppression ordered by size and binding |
| Chemical freeze-out | Hadron yields fixed near $T_{\rm ch}\approx156$ MeV |
| Bayesian inference | Posterior constraints from joint multi-observable fits |

## References

- Bjorken (1978) — longitudinal scaling expansion.
- Bjorken (1983) — energy-density estimate.
- Baier (1997) — BDMPS formalism for radiative energy loss.
- Kovtun (2005) — viscosity bound from AdS/CFT.
- Song (2011) — event-by-event viscous hydrodynamics.
- Bazavov (2014) — lattice QCD equation of state.
- Adare (2015) — PHENIX direct-photon $v_2$.
- Andronic (2018) — systematic chemical freeze-out fits.
- Bernhard (2019) — Bayesian extraction.
- JETSCAPE (2021) — jet analysis.
