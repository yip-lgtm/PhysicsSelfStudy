# PHYS 3153 — Experimental Physics II 實驗物理（二）

> Phase 1 BSc Core | HKUST PHYS 3153 | Advanced Lab, Modern Experiments, Data Acquisition
> 進階實驗室、現代實驗與數據採集 · Bilingual deep-study notes 中英對照深度自學筆記

實驗物理（一）教你禮貌地唔信任一個數字；本課程教你建造值得信任嘅機器：
相敏偵測、真空、低溫、原子尺度探針，同自動化數據採集。

Experimental Physics I taught you to distrust a number politely;
this course teaches you to build the machine that earns trust:
phase-sensitive detection, vacuum, cryogenics, atomic-scale probes,
and automated data acquisition.

統一主題係環境控制：大多數現代實驗失敗唔係因為理論錯，而係震動、污染、
熱漂移或電磁干擾。

The unifying theme is environment control: most modern experiments fail
not from bad theory but from vibration, contamination, thermal drift,
or electromagnetic interference.

歷史錨點包括 Johnson 1928 熱噪聲、Dicke 1946 相敏輻射計、
Bloch 1946 與 Purcell 1946 核磁共振、Mössbauer 1958 無反衝伽馬共振、
London 1951 稀釋製冷構想，以及 Binnig 1982 與 Rohrer 嘅掃描穿隧顯微鏡。

Historical anchors include Johnson 1928 on thermal noise, Dicke 1946 on
phase-sensitive radiometry, Bloch 1946 and Purcell 1946 on NMR,
Mössbauer 1958 on recoilless gamma resonance, London 1951 on the dilution
idea, and Binnig 1982 with Rohrer on the scanning tunnelling microscope.

---

## 核心心智模型 Core Mental Models

### 核心心智模型 1：鎖相偵測 Lock-In Detection

如果你知訊號住喺邊個頻率，就拒絕聽其他地方：乘以參考訊號再低通濾波。

If you know the frequency at which your signal lives, refuse to listen
anywhere else: multiply by a reference and low-pass filter.

偵測窄帶以外嘅噪聲被拒絕，所以遠低於寬帶噪聲底嘅訊號都量得到。

Noise outside the narrow detection bandwidth is rejected, so a signal far
below the broadband noise floor becomes measurable.

相位都係資訊：同相與正交輸出分開吸收性同色散性響應。

Phase is information too: the in-phase and quadrature outputs separate
absorptive from dispersive response.

### 核心心智模型 2：真空即潔淨 Vacuum Is Cleanliness

壓力乘時間就係污染：$10^{-6}$ Torr 下殘餘氣體約一秒吸附一單層；
$10^{-10}$ Torr 下要幾個鐘。

Pressure times time is contamination: at $10^{-6}$ Torr a monolayer of
residual gas adsorbs in about a second; at $10^{-10}$ Torr it takes hours.

所以超高真空唔係為空而空，而係一塊喺實驗期間保持潔淨嘅表面。

Ultra-high vacuum is therefore not emptiness for its own sake but a clean
surface that stays clean for the duration of the experiment.

每個真空系統都係漏氣、放氣源同泵之間嘅談判；本底壓力就係佢哋嘅和解點。

Every vacuum system is a leak, an outgassing source, and a pump in
negotiation; the base pressure is where they settle.

### 核心心智模型 3：低溫即靜默 Cryogenics Is Quiet

冷卻抑制熱噪聲、凍結唔想要嘅激發、開啟量子 regime——超導、超流、相干量子位元。

Cooling suppresses thermal noise, freezes out unwanted excitations, and
opens quantum regimes — superconductivity, superfluidity, coherent qubits.

每低一個數量級溫度，功夫不成比例增加：液氮係一個杜瓦瓶、4.2 K 係低溫恆溫器、
10 mK 係連氣體處理系統嘅稀釋製冷機。

Each temperature decade costs disproportionately more effort:
liquid nitrogen is a dewar, 4.2 K is a cryostat, 10 mK is a dilution
refrigerator with a gas-handling system.

通常決定本底溫度嘅係漏熱，唔係製冷機功率。

Heat leaks, not refrigerator power, usually set the base temperature.

### 核心心智模型 4：探針即問題 Probe Is Question

STM 問電子態、AFM 問力、NMR 問局域磁環境、XPS 問表面化學；
揀探針就係揀容許大自然回答邊條問題。

STM asks about electronic states, AFM about force, NMR about local magnetic
environment, XPS about surface chemistry; choosing a probe is choosing
which question nature is allowed to answer.

解像度宣稱要講明限制因子：針尖半徑、震動、熱漂移，定係計數統計。

Resolution claims must name the limiting factor: tip radius, vibration,
thermal drift, or counting statistics.

### 核心心智模型 5：採集即實驗 Data Acquisition Is the Experiment

自動化唔係方便咁簡單；佢消除人手時序抖動、容許通宵平均、令程序可精確重複。

Automation is not convenience; it removes human timing jitter, enables
overnight averaging, and makes the procedure exactly repeatable.

原始數據、元數據同分析代碼係一個整體：唔見任何一部分，量度就無法審計。

Raw data, metadata, and analysis code are one object: lose any part and
the measurement cannot be audited.

---

## 根本分歧 Fundamental Disagreements

### 根本分歧 1：模擬對數碼 Analogue versus Digital

模擬前端喺動態範圍同頻寬交匯處仍然勝出：無論後面係乜，第一級放大器決定噪聲底。

Analogue front ends still win where dynamic range and bandwidth meet:
the first amplifier decides the noise floor whatever follows.

數碼處理贏在穩定、可編程，同埋精確重現模擬元件只能近似嘅濾波器。

Digital processing wins on stability, programmability, and exact
reproducibility of filters that analogue components only approximate.

現代答案係安靜嘅模擬前端餵俾一個早置、時鐘良好嘅數碼化器——爭論在於邊界放邊。

The modern answer is a quiet analogue front end feeding an early,
well-clocked digitiser — the argument is about where the boundary sits.

### 根本分歧 2：封閉對開放工具 Closed versus Open Tooling

LabVIEW 提供儀器驅動同技術員可維護嘅圖形數據流；Python 提供版本控制、函式庫同可攜性。

LabVIEW offers instrument drivers and a graphical dataflow that technicians
can maintain; Python offers version control, libraries, and portability.

封閉工具最強論點係支援：束流時間死線前驅動壞咗，有供應商答你。

The strongest closed argument is support: a vendor answers when a driver
breaks before a beamtime deadline.

開放工具最強論點係可審計：文字代碼可以 diff、測試、十年後仲行到；二進制圖表往往三樣都唔得。

The strongest open argument is auditability: text code diffs, tests, and
runs in ten years; binary diagrams often do none of these.

### 根本分歧 3：宏觀對微觀探針 Bulk versus Atomic Probes

宏觀探針平均 $10^{20}$ 個原子，俾出熱力學真相但冇空間細節。

Bulk probes average over $10^{20}$ atoms and give thermodynamic truth
with no spatial detail.

原子探針睇到個別缺陷同台階，但有風險好精確咁研究一平方納米嘅非代表性區域。

Atomic probes see individual defects and steps but risk studying an
unrepresentative square nanometre very precisely.

成熟嘅工作兩邊交叉驗證：光譜學睇系綜，顯微學睇機制。

Mature work cross-checks both: spectroscopy for the ensemble,
microscopy for the mechanism.

---

## 深度理解 Deep Understanding: Ten Questions

1. 對 SR830 級鎖相放大器，推導相對寬帶偵測嘅信噪比改善。
   For an SR830-class lock-in, derive the SNR improvement over wideband detection.
2. 點解低溫吸附泵對超高真空有效，佢又喺邊度失效？
   Why is cryopumping effective for UHV, and where does it fail?
3. 推導 STM 穿隧電流 $I\propto e^{-2\kappa L}$ 及其間隙靈敏度。
   Derive the STM tunnelling current $I\propto e^{-2\kappa L}$ and its gap sensitivity.
4. 點解 AFM 懸臂喺空氣中 $Q\sim10^3$、真空中 $10^5$？
   Why do AFM cantilevers have $Q\sim10^3$ in air but $10^5$ in vacuum?
5. 推導 NMR 拉莫爾頻率 $\omega=\gamma B_0$。
   Derive the NMR Larmor frequency $\omega=\gamma B_0$.
6. 由穆斯堡爾譜，異構體位移點樣報告化學狀態？
   From a Mössbauer spectrum, how does the isomer shift report chemical state?
7. 點解稀釋製冷機到毫開爾文，而泵抽 He-4 停喺約 1 K？
   Why does a dilution refrigerator reach millikelvin while pumped He-4 stops near 1 K?
8. 點解四極質譜儀解像度受限？
   Why is quadrupole mass-spectrometer resolution limited?
9. 設計一個帶實時繪圖同安全關機嘅 Python 數據採集管線。
   Design a Python DAQ pipeline with real-time plotting and safe shutdown.
10. 點解低訊號水平下法拉第籠同地迴路控制咁重要？
   Why do Faraday cages and ground-loop control matter at low signal levels?

---

## Deep Dive 1: Lock-In Amplifier 鎖相放大器

將輸入 $V_s\cos(\omega_0 t+\phi)$ 乘參考 $\cos(\omega_0 t)$；
乘積含直流項 $\tfrac{V_s}{2}\cos\phi$ 同低通濾波器移除嘅 $2\omega_0$ 項。

Multiply the input $V_s\cos(\omega_0 t+\phi)$ by a reference
$\cos(\omega_0 t)$; the product contains a DC term
$\tfrac{V_s}{2}\cos\phi$ plus a $2\omega_0$ term the low-pass filter removes.

其他頻率嘅噪聲混頻後變交流並平均走；只有 $\omega_0$ 附近濾波頻寬內嘅噪聲留低。

Noise at other frequencies becomes AC after mixing and averages away;
only noise within the filter bandwidth around $\omega_0$ survives.

$$V_{\text{out}} \propto V_s\cos\phi, \qquad
\Delta f_{\text{ENBW}} \sim \frac{1}{4\tau}\ \text{(single-pole, time constant }\tau)$$

時間常數 $\tau$ 越長，頻寬越窄、信噪比以 $\sqrt{\tau}$ 改善，代價係對真實變化反應慢。

Longer time constant $\tau$ narrows bandwidth and improves SNR as
$\sqrt{\tau}$, at the cost of slower response to real changes.

```mermaid
graph TD
    A["Input: small signal at f0 輸入 f0 小訊號"] --> B["Low-noise preamp 低噪聲前置放大"]
    B --> C["Mixer 混頻器"]
    D["Reference at f0 參考訊號"] --> C
    C -->|DC plus 2f0 直流加 2f0| E["Low-pass filter 低通濾波"]
    E -->|DC 直流| F["Output proportional to Vs cos phi 輸出正比 Vs cos phi"]
    G["Noise away from f0 偏離 f0 噪聲"] -->|Averaged out 被平均走| E
    D --> H["Quadrature reference 正交參考"]
    H --> I["Y channel: Vs sin phi Y 通道"]
```

雙相偵測同時記錄 $X=V_s\cos\phi$ 同 $Y=V_s\sin\phi$，
振幅 $R=\sqrt{X^2+Y^2}$ 唔受參考相位漂移影響。

Dual-phase detection records both $X=V_s\cos\phi$ and $Y=V_s\sin\phi$,
so amplitude $R=\sqrt{X^2+Y^2}$ is immune to reference phase drift.

Johnson 1928 定咗底線：溫度 $T$ 嘅電阻 $R$ 貢獻每根號赫茲 $\sqrt{4k_BTR}$ 嘅電壓噪聲密度。

Johnson 1928 set the floor: a resistor $R$ at temperature $T$ contributes
voltage noise density $\sqrt{4k_BTR}$ per root hertz.

## Deep Dive 2: Vacuum Technology 真空技術

| Regime  regime | Pressure 壓力 (Torr) | Pumps 泵 | Flow regime 流態 |
|---|---|---|---|
| Rough 粗真空 | $10^{2}$–$10^{-3}$ | Rotary vane, scroll 旋片、渦旋 | Viscous 黏滯流 |
| High vacuum 高真空 | $10^{-3}$–$10^{-7}$ | Turbomolecular, diffusion 渦輪分子、擴散 | Molecular 分子流 |
| UHV 超高真空 | $<10^{-9}$ | Ion, NEG, titanium sublimation 離子、吸氣劑、鈦昇華 | Molecular 分子流 |

渦輪分子泵係動量傳遞機器：高速葉片將分子踢向排氣口，
對重氣體壓縮比巨大，但對最輕最快嘅氫氣細好多。

A turbomolecular pump is a momentum-transfer machine: fast blades kick
molecules toward the exhaust, giving huge compression for heavy gases
but far less for hydrogen, the lightest and fastest molecule.

所以超高真空系統將渦輪泵配離子泵或吸氣劑處理氫氣，
而烘烤除氣——加熱腔體趕走吸附水——比泵嘅大小更重要。

That is why UHV systems pair a turbo with an ion pump or getter that
handles hydrogen, and why bakeout — heating the chamber to drive off
adsorbed water — matters more than pump size.

```mermaid
graph LR
    A["Chamber 腔體"] --> B["Turbomolecular pump 渦輪分子泵"]
    B --> C["Backing pump 前級泵"]
    A --> D["Ion pump 離子泵"]
    A --> E["Getter / sublimation 吸氣劑／昇華泵"]
    D --> F["UHV base pressure 超高真空本底"]
    E --> F
    A --> G["Bayard-Alpert gauge B-A 規"]
    A --> H["Residual gas analyser 殘餘氣體分析儀"]
    A --> I["Bakeout heaters 烘烤加熱器"]
```

平均自由程隨壓力下降而增長；超過腔體尺寸後分子喺壁之間直飛，
限制腔壓嘅係流導而非泵口抽速。

Mean free path grows as pressure falls; once it exceeds chamber dimensions,
molecules fly wall-to-wall and conductance, not pumping speed at the pump,
limits the chamber pressure.

## Deep Dive 3: Cryogenics 低溫技術

液氮沸點 77 K、液氦-4 沸點 4.2 K；泵抽氦浴降低蒸氣壓，可到約 1 K。

Liquid nitrogen boils at 77 K, liquid helium-4 at 4.2 K; pumping on the
helium bath lowers its vapour pressure and reaches about 1 K.

再低落去蒸氣壓指數崩塌，蒸發冷卻斷糧——稀釋製冷繞過嘅正係呢堵牆。

Below that, vapour pressure collapses exponentially, so evaporation
cooling starves — the wall that dilution refrigeration circumvents.

喺稀釋製冷機入面，He-3 原子跨越相界由濃相去稀相時吸熱，
好似冇蒸氣嘅蒸發。

In a dilution refrigerator, He-3 atoms crossing the phase boundary from
the concentrated to the dilute phase absorb heat, like evaporation
without a vapour.

$$\dot{Q} \approx 84\,\dot{n}_3\,T^2 \quad (\text{watts, with }\dot{n}_3\text{ in mol/s, }T\text{ in K})$$

約 10 mK 本底溫度係常規；核退磁可去到微開爾文，作專門研究。

Base temperatures near 10 mK are routine; nuclear demagnetisation
continues to microkelvin for specialised work.

```mermaid
graph TD
    A["Room temperature 300 K 室溫"] -->|Liquid nitrogen 液氮| B["77 K"]
    B -->|Liquid helium-4 液氦-4| C["4.2 K"]
    C -->|Pumped bath 泵抽氦浴| D["About 1 K 約 1 K"]
    D -->|He-3 evaporation He-3 蒸發| E["About 0.3 K 約 0.3 K"]
    E -->|Dilution 稀釋製冷| F["About 10 mK 約 10 mK"]
    F -->|Nuclear demagnetisation 核退磁| G["Microkelvin 微開爾文"]
```

Kapitza 電阻——液氦同固體之間嘅熱邊界電阻——喺低溫經常主導傳熱，
要用大面積燒結換熱器嚟預算。

Kapitza resistance — the thermal boundary resistance between liquid helium
and a solid — often dominates heat transfer at low temperature and must
be budgeted with large-area sintered exchangers.

## Deep Dive 4: Modern Probes 現代探針

STM 利用穿隧：電流對針尖–樣品間隙指數敏感，垂直靈敏度達皮米。

STM exploits tunnelling: current depends exponentially on tip–sample gap,
giving vertical sensitivity of picometres.

AFM 量懸臂撓度或頻移，感測皮牛頓起嘅力，絕緣體同導體都得。

AFM measures cantilever deflection or frequency shift, sensing forces from
piconewtons upward on insulators as well as conductors.

SEM 同 TEM 用電子光學睇形貌同繞射；NMR 經拉莫爾頻率嘅屏蔽讀化學環境；
XPS 射出芯電子，其結合能係元素指紋。

SEM and TEM use electron optics for morphology and diffraction;
NMR reads chemical environment through shielding of the Larmor frequency;
XPS ejects core electrons whose binding energies fingerprint elements.

$$E_B = h\nu - E_{\text{kinetic}} - \phi \qquad\text{(XPS binding energy 結合能)}$$

```mermaid
graph TD
    A["Question 問題"] --> B{"What must be seen? 要睇乜?"}
    B -->|Surface electronic states 表面電子態| C["STM"]
    B -->|Force and topography 力與形貌| D["AFM"]
    B -->|Morphology 形貌| E["SEM"]
    B -->|Atomic structure and diffraction 原子結構與繞射| F["TEM"]
    B -->|Chemical environment 化學環境| G["NMR"]
    B -->|Surface composition 表面成分| H["XPS"]
    C --> I["Needs conductor and UHV or clean surface 需導體與潔淨表面"]
    D --> J["Works in air and liquid 可喺空氣與液體工作"]
    G --> K["Bulk, non-destructive 宏觀、非破壞"]
    H --> L["Top few nanometres 表面數納米"]
```

震動隔離——氣浮台、彈簧懸吊、渦流阻尼——對 STM/AFM 唔係配件，而係儀器嘅一半。

Vibration isolation — pneumatic tables, spring suspension, eddy-current
damping — is not an accessory for STM/AFM but half the instrument.

## Deep Dive 5: Data Acquisition 數據採集

健全嘅 Python 採集管線分開採集、緩衝、顯示同儲存，
令慢磁碟或繪圖永遠唔會拖停硬件時鐘。

A sound Python DAQ pipeline separates acquisition, buffering, display, and
storage so a slow disk or plot never stalls the hardware clock.

觸發定義時間零點；預觸發緩衝捕捉引發觸發嘅事件本身，唔止係餘波。

Triggering defines time zero; pre-trigger buffering captures the event
that caused the trigger, not just its aftermath.

將原始計數連校準元數據存入 HDF5 等自描述格式；物理單位轉換喺分析做，唔喺採集做。

Store raw counts with calibration metadata in a self-describing format
such as HDF5; convert to physical units in analysis, not at acquisition.

```mermaid
graph LR
    A["Instrument 儀器"] -->|Driver 驅動| B["Acquisition thread 採集線程"]
    B --> C["Ring buffer 環形緩衝"]
    C --> D["Live plot 實時繪圖"]
    C --> E["HDF5 writer 寫入 HDF5"]
    B --> F["Watchdog and safe shutdown 看門狗與安全關機"]
    E --> G["Metadata: settings, time, calibration 元數據"]
    D --> H["Operator 實驗者"]
```

採樣服從 Nyquist 1928：採樣率高過最高頻率兩倍，數碼化前先做模擬抗混疊濾波。

Sampling obeys Nyquist 1928: sample above twice the highest frequency,
with analogue anti-alias filtering before digitisation.

將採集代碼同佢產生嘅數據一齊版本控制；未來嘅你係一個乜都唔記得嘅合作者。

Version-control the acquisition code with the data it produced;
future-you is a collaborator who has forgotten everything.

---

## 詳解 Solutions to the Ten Questions

### 詳解 1：鎖相信噪比改善推導

寬帶偵測容許正比於全輸入頻寬 $B_{\text{in}}$ 嘅噪聲功率；
鎖相偵測只容許輸出濾波器等效噪聲頻寬 $B_{\text{out}}\sim1/(4\tau)$。

Wideband detection admits noise power proportional to the full input
bandwidth $B_{\text{in}}$; lock-in detection admits only the equivalent
noise bandwidth of the output filter, $B_{\text{out}}\sim1/(4\tau)$.

$$\frac{\mathrm{SNR}_{\text{out}}}{\mathrm{SNR}_{\text{in}}}
= \sqrt{\frac{B_{\text{in}}}{B_{\text{out}}}}$$

$B_{\text{in}}=10$ kHz、$\tau=1$ s 時，振幅改善約 $\sqrt{10^4/0.25}=200$ 倍——
埋喺噪聲下 40 dB 嘅訊號浮現。

With $B_{\text{in}}=10$ kHz and $\tau=1$ s, the improvement is about
$\sqrt{10^4/0.25}=200$ in amplitude — signals buried 40 dB under noise emerge.

代價係時間：任何變化後輸出要幾個 $\tau$ 先穩定。

The price is time: the output needs several $\tau$ to settle after any change.

### 詳解 2：低溫吸附泵點解有效、邊度失效

低溫泵將氣體冷凝喺約 10–20 K 表面，並用同溫活性炭吸附氫同氦。

A cryopump condenses gases on surfaces held near 10–20 K and adsorbs
hydrogen and helium on activated charcoal cooled to similar temperatures.

嗰啲溫度下蒸氣壓低得驚人，所以抽速大，而且泵潔淨、無震動。

Vapour pressures at those temperatures are astronomically low, so pumping
speeds are large and the pump is clean and vibration-free.

佢嘅失效係飽和：冷凝層要加熱再生；氦只能靠吸附抽，永遠唔靠冷凝。

It fails by saturation: condensed layers must be regenerated by warming,
and helium is pumped only by adsorption, never by condensation.

吸附泵喺 77 K 用同一吸附原理，但好快飽和，單獨到唔到超高真空本底。

Sorption pumps share the adsorption idea at 77 K but saturate quickly and
cannot reach UHV base pressures alone.

### 詳解 3：STM 穿隧電流推導

喺高度 $\phi$ 嘅勢壘入面波函數以 $e^{-\kappa z}$ 衰減，
$\kappa=\sqrt{2m\phi}/\hbar$；電流正比於另一邊概率密度，衰減快一倍。

Inside a barrier of height $\phi$, the wavefunction decays as
$e^{-\kappa z}$ with $\kappa=\sqrt{2m\phi}/\hbar$; current, proportional
to probability density at the far side, decays twice as fast.

$$I \propto e^{-2\kappa L}, \qquad \kappa \approx 1\ \text{\AA}^{-1}\ \text{for }\phi\approx4\ \text{eV}$$

間隙 $L$ 增加 1 Å 電流約跌十倍——呢個既係分辨原子嘅靈敏度，
亦係震動控制咁苛刻嘅原因。

A 1 Å increase in gap $L$ cuts current roughly tenfold, which is both
the sensitivity that resolves atoms and the reason vibration control is brutal.

Binnig 1982 同 Rohrer 將呢個指數變成原子解像成像。

Binnig 1982 and Rohrer turned that exponential into atomic-resolution imaging.

### 詳解 4：AFM 懸臂 Q 值點解真空高好多

品質因子 $Q$ 量度儲存能量對每週期損失能量；喺空氣中周圍氣體嘅黏滯阻尼主導損失。

Quality factor $Q$ measures energy stored over energy lost per cycle;
in air, viscous damping from the surrounding gas dominates the loss.

抽走氣體後只剩內摩擦同支撐損失，$Q$ 由約 $10^3$ 升到 $10^5$ 或更高。

Removing the gas leaves only internal friction and support losses,
raising $Q$ from about $10^3$ to $10^5$ or beyond.

$$f_0 = \frac{1}{2\pi}\sqrt{\frac{k}{m_{\text{eff}}}}, \qquad
\Delta f \approx \frac{f_0}{2Q}\ \text{(frequency-shift sensitivity 頻移靈敏度)}$$

高 $Q$ 令力梯度靈敏度更銳但反應更慢，所以液體 AFM 故意接受低 $Q$。

High $Q$ sharpens force-gradient sensitivity but slows response,
so liquid AFM deliberately accepts low $Q$.

### 詳解 5：拉莫爾頻率推導

磁矩 $\boldsymbol{\mu}=\gamma\mathbf{S}$ 喺磁場 $\mathbf{B}_0$ 中受力矩
$\boldsymbol{\mu}\times\mathbf{B}_0$，所以繞場軸進動而唔係同場對齊。

A magnetic moment $\boldsymbol{\mu}=\gamma\mathbf{S}$ in field
$\mathbf{B}_0$ feels torque $\boldsymbol{\mu}\times\mathbf{B}_0$,
so it precesses about the field axis rather than aligning with it.

$$\frac{d\boldsymbol{\mu}}{dt} = \gamma\,\boldsymbol{\mu}\times\mathbf{B}_0
\;\Rightarrow\; \omega_0 = \gamma B_0$$

質子 $\gamma/2\pi=42.58$ MHz/T，所以 9.4 T 磁體喺約 400 MHz 共振——高解像 NMR 嘅工作點。

For protons $\gamma/2\pi = 42.58$ MHz/T, so a 9.4 T magnet resonates
near 400 MHz — the working point of high-resolution NMR.

Bloch 1946 同 Purcell 1946 各自獨立將呢種進動變成光譜學。

Bloch 1946 and Purcell 1946 independently turned this precession into spectroscopy.

### 詳解 6：穆斯堡爾異構體位移

異構體位移量度原子核處 s 電子密度；s 電子穿入原子核，所以化學狀態不同密度就不同。

The isomer shift measures s-electron density at the nucleus, which differs
between chemical states because s electrons penetrate the nucleus.

$$\delta \propto \left(|\psi_s(0)|^2_{\text{absorber}} - |\psi_s(0)|^2_{\text{source}}\right)
\left(R_e^2 - R_g^2\right)$$

Fe$^{2+}$ 對 Fe$^{3+}$、高自旋對低自旋，都令共振可量度咁位移，
所以譜線係氧化態同自旋態嘅指紋。

Fe$^{2+}$ versus Fe$^{3+}$, and high-spin versus low-spin, shift the
resonance measurably, so the spectrum fingerprints oxidation and spin state.

Mössbauer 1958 發現無反衝發射，令線寬窄到足以睇見呢種化學。

Mössbauer 1958 discovered the recoilless emission that makes the
linewidth narrow enough for this chemistry to be visible.

### 詳解 7：稀釋製冷點解到毫開爾文

泵抽 He-4 靠蒸發冷卻，但蒸氣壓隨 $1/T$ 指數下跌，
約 1 K 以下幾乎冇原子離開帶走熱量。

Pumped He-4 cools by evaporation, but vapour pressure falls exponentially
with $1/T$, so below about 1 K almost no atoms leave to carry heat away.

He-3 喺 He-4 中嘅稀相即使 $T\to0$ 仍係有限 He-3 濃度嘅費米液體，
所以跨相界嘅 He-3 喺任何溫度都繼續吸熱。

The dilute phase of He-3 in He-4 remains a Fermi liquid with finite
He-3 concentration even at $T\to0$, so He-3 crossing the phase boundary
keeps absorbing heat at any temperature.

製冷功率以 $T^2$ 縮放、漏熱大致恆定，兩者平衡實際定本底約 10 mK。

Cooling power scales as $T^2$ and heat leaks are roughly constant,
so their balance sets the base near 10 mK in practice.

London 1951 提出原理；工程實現用多咗十年。

London 1951 proposed the principle; engineering it took another decade.

### 詳解 8：四極質譜解像度點解受限

四極濾波器只俾喺射頻加直流場中軌道穩定嘅離子通過；穩定性取決於 $m/z$、電壓同頻率。

A quadrupole filter passes only ions whose trajectories are stable in the
combined RF and DC field; stability depends on $m/z$, voltage, and frequency.

解像度 $m/\Delta m$ 隨離子經歷嘅射頻週期數上升，所以慢離子同長桿有幫助，但透過率下跌。

Resolution $m/\Delta m$ rises with the number of RF cycles an ion
experiences, so slower ions and longer rods help, but transmission falls.

入口出口邊緣場、桿件不完美、空間電荷，將實際解像度封頂約 $10^3$，
遠低於 FT-ICR 約 $10^6$。

Fringe fields at entry and exit, rod imperfections, and space charge cap
practical resolution near $10^3$, far below FT-ICR values near $10^6$.

佢嘅優點係細、快、平——做殘餘氣體分析，唔係同位素比計量。

Its virtues are compactness, speed, and cost — residual gas analysis, not
isotope-ratio metrology.

### 詳解 9：Python 採集管線設計

分開線程：一個擁有儀器、將數據塊加時間戳放入環形緩衝；其他繪抽稀數據、寫 HDF5。

Separate threads: one owns the instrument and timestamps blocks into a
ring buffer; others plot decimated data and write HDF5.

將運行包喺 try/finally 入面，令加熱器、高壓、泵喺異常或中斷時去到安全狀態。

Wrap the run in try/finally so heaters, high voltage, and pumps reach a
safe state on exception or keyboard interrupt.

每個設定喺開始同變更時記為元數據；冇設定嘅圖只係裝飾。

Record every setting as metadata at start and on change; a plot without
settings is decoration.

```mermaid
graph TD
    A["Configure and record metadata 配置並記錄元數據"] --> B["Arm trigger 武裝觸發"]
    B --> C["Acquisition loop 採集迴圈"]
    C --> D{"Stop or fault? 停止或故障?"}
    D -->|No 否| C
    D -->|Yes 是| E["Safe shutdown 安全關機"]
    E --> F["Flush HDF5 and verify 刷寫並驗證 HDF5"]
    C --> G["Decimated live plot 抽稀實時圖"]
    C --> H["Ring buffer to writer 經環形緩衝去寫入器"]
```

### 詳解 10：法拉第籠與地迴路

封閉導體重新排列表面電荷，令內部電場對靜態同低頻外場消失。

A closed conductor rearranges surface charge so the interior electric
field vanishes for static and low-frequency external fields.

接縫、孔洞、穿籠電纜係常見洩漏；每條穿入導體都要濾波或保持屏蔽連續性。

Seams, apertures, and cables penetrating the cage are the usual leaks;
every penetrating conductor needs filtering or shielding continuity.

當兩條接地路徑圍住被市電磁通穿過嘅面積，地迴路就將 50/60 Hz 注入訊號參考。

Ground loops arise when two earth paths enclose area threaded by mains
magnetic flux, injecting 50/60 Hz into the signal reference.

單點接地、差分輸入、隔離放大器打破迴路同時保持安全接地完整——永遠唔好拆安全地。

Single-point grounding, differential inputs, and isolation amplifiers
break the loop while keeping safety earth intact — never lift safety earth.

```mermaid
graph TD
    A["External interference 外部干擾"] --> B["Faraday cage 法拉第籠"]
    B --> C{"Penetrations filtered? 穿入處有濾波?"}
    C -->|Yes 是| D["Quiet interior 安靜內部"]
    C -->|No 否| E["Leak through cables 經電纜洩漏"]
    D --> F["Single-point ground 單點接地"]
    F --> G["Differential measurement 差分量度"]
    G --> H["Low-noise result 低噪聲結果"]
    E --> I["Filter, shield, re-route 濾波、屏蔽、改走線"]
    I --> B
```

---

## 總結與自學建議 Summary and Study Route

1. 鎖相偵測用頻寬同時間買信噪比，賬目要誠實。
   Lock-in detection buys SNR with bandwidth and time, honestly accounted.
2. 超高真空係一塊對抗漏氣同放氣而維持嘅潔淨表面。
   UHV is a clean surface maintained against leaks and outgassing.
3. 稀釋製冷到毫開爾文，因為稀相永遠唔會空。
   Dilution refrigeration reaches millikelvin because the dilute phase never empties.
4. 探針回答佢被建造嚟問嘅問題；宏觀同原子視角要交叉驗證。
   Probes answer the question they are built to ask; cross-check bulk and atomic views.
5. 採集設計——緩衝、觸發、元數據、安全關機——係物理嘅一部分。
   DAQ design — buffering, triggering, metadata, safe shutdown — is part of the physics.

讀 Dunlap《實驗物理》同 Melissinos 與 Napolitano《現代物理實驗》，
同時讀你真正掂嘅每部儀器手冊。

Read Dunlap, *Experimental Physics*, and Melissinos and Napolitano,
*Experiments in Modern Physics*, alongside the manual of every instrument
you actually touch.

練習：寫一個鎖相模擬——將正弦波埋喺噪聲下 40 dB，再用混頻同濾波救返佢。

Practise by writing a lock-in simulation: bury a sine wave 40 dB under
noise and recover it by mixing and filtering.
