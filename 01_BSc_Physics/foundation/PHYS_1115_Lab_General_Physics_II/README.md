# PHYS 1115 — Lab for General Physics II

## 課程定位與學習目標 Course Orientation and Learning Goals

這門實驗課是普通物理二的伴隨實驗，核心不是把講義公式再抄一次，而是學會在真實儀器、有限解像度、噪聲與系統誤差之中，設計量測、記錄原始數據、估計不確定度，並判斷結果是否真的支持某個物理模型。電磁學實驗通常包括歐姆定律、RC 與 RL 暫態、RLC 共振、磁場量測與示波器操作；光學部分則常見透鏡成像、干涉、繞射與偏振等主題，實際項目應以當學期實驗手冊為準。

This laboratory accompanies General Physics II, and its purpose is not to copy lecture formulas again but to learn how to design measurements, record raw data, estimate uncertainty, and judge whether results genuinely support a physical model amid real instruments, finite resolution, noise, and systematic error. Electromagnetism experiments commonly include Ohm's law, RC and RL transients, RLC resonance, magnetic-field measurement, and oscilloscope operation; optics topics often include lens imaging, interference, diffraction, and polarization, while the actual set should follow the current laboratory manual.

實驗能力可以分成四層：第一是安全與操作，能正確接線、設定電源限流、使用電表與示波器；第二是量測設計，知道量甚麼、量多少次、用甚麼範圍與取樣方式；第三是數據分析，能作圖、擬合、傳播誤差並檢查殘差；第四是科學溝通，能寫出讓別人可以重現、可以質疑、也可以改進的實驗報告。四層缺一不可，只會按儀器按鈕並不等於做物理。

Laboratory competence has four layers: first, safety and operation, including correct wiring, power-supply current limiting, and use of meters and oscilloscopes; second, measurement design, knowing what to measure, how many times, and with what ranges and sampling; third, data analysis, including plotting, fitting, error propagation, and residual checks; fourth, scientific communication, writing a report that others can reproduce, challenge, and improve. All four layers matter, and merely pressing instrument buttons is not doing physics.

本檔案保留原稿的主要主題：電路量測、校準、誤差傳播、物理擬合、報告標準、模擬與數碼電表之爭、二線與四線量測、快速檢查與嚴謹量測、歐姆定律、RC 電路、RLC 共振、磁場量測與示波器熟練度，同時修正原稿中與本課無關或過於籠統的公式堆砌。普朗克常數、光速與薛定諤方程並非本實驗課的核心判準，把它們當作裝飾只會掩蓋真正要學的量測推理。

This file preserves the original topics: circuit measurement, calibration, error propagation, fitting to physics, reporting standards, analogue versus digital meters, two-wire versus four-wire measurement, quick checks versus rigorous measurement, Ohm's law, RC circuits, RLC resonance, magnetic-field measurement, and oscilloscope proficiency, while removing unrelated or overly generic formula padding. Planck's constant, the speed of light, and Schrödinger's equation are not the core criteria of this laboratory, and using them as decoration only hides the measurement reasoning that must be learned.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 符號 Symbol | 單位 Unit | 實驗意義 Laboratory meaning |
|---|---|---|---|---|
| 電壓 | Voltage / potential difference | $V$ | volt, V | 兩點之間的電勢差，必須說明參考點 |
| 電流 | Current | $I$ | ampere, A | 單位時間通過截面的電荷，電流表須串聯 |
| 電阻 | Resistance | $R$ | ohm, $\Omega$ | 線性元件中 $V/I$，也可能是微分電阻 $dV/dI$ |
| 電功率 | Electric power | $P=VI$ | watt, W | 能量轉換速率，須同時考慮電壓與電流不確定度 |
| 電容 | Capacitance | $C$ | farad, F | $Q=CV$，決定 RC 時間常數與儲能 |
| 電感 | Inductance | $L$ | henry, H | 磁通鏈與電流之比，決定 RL 時間常數 |
| 時間常數 | Time constant | $\tau$ | second, s | 指數衰減到 $1/e$ 的特徵時間 |
| 阻抗 | Impedance | $Z$ | ohm, $\Omega$ | 交流電壓與電流的複數比，含相位 |
| 電抗 | Reactance | $X$ | ohm, $\Omega$ | 電容或電感造成的頻率相依阻礙 |
| 共振頻率 | Resonant frequency | $f_0$ | hertz, Hz | RLC 電抗互相抵消的頻率 |
| 品質因數 | Quality factor | $Q$ | dimensionless | 共振尖銳程度，約為 $f_0/\Delta f$ |
| 磁場 | Magnetic field | $B$ | tesla, T | 霍爾探頭與線圈量測的目標量 |
| 霍爾電壓 | Hall voltage | $V_H$ | volt, V | 載流子受磁力偏轉產生的橫向電壓 |
| 校準 | Calibration | — | — | 用已知參考建立儀器讀數與真值關係 |
| 系統誤差 | Systematic error | — | 同量測量 | 重複量測不會平均掉的偏差來源 |
| 隨機誤差 | Random error | $\sigma$ | 同量測量 | 重複量測散布，可用統計方法估計 |
| 標準不確定度 | Standard uncertainty | $u$ 或 $\sigma$ | 同量測量 | 以標準差尺度表達的不確定度 |
| 誤差傳播 | Error propagation | $\sigma_f$ | 同函數值 | 由輸入不確定度推導輸出不確定度 |
| 最小二乘擬合 | Least-squares fit | $\chi^2$ | dimensionless | 使加權殘差平方和最小的參數估計 |
| 殘差 | Residual | $r_i$ | 同數據量 | 數據減模型，檢查模型是否漏掉結構 |
| 觸發 | Trigger | — | — | 示波器在指定電平與斜率開始掃描 |
| 耦合方式 | Coupling | AC/DC | — | 示波器輸入是否阻隔直流分量 |
| 接地 | Grounding | GND | — | 建立共同參考電勢並控制回流路徑 |
| 屏蔽 | Shielding | — | — | 導電層減少電磁干擾耦合 |
| 四線量測 | Four-wire / Kelvin sensing | — | ohm, $\Omega$ | 分開載流與感壓引線以消除引線電阻 |
| 焦距 | Focal length | $f$ | metre, m | 透鏡成像實驗的主要待測量 |
| 繞射角 | Diffraction angle | $\theta$ | radian, rad | 光柵方程中決定波長的幾何量 |
| 波長 | Wavelength | $\lambda$ | metre, m | 干涉與繞射實驗推導的光學量 |
| 偏振 | Polarization | — | — | 電場振盪方向，馬呂斯定律的對象 |
| 有效數字 | Significant figures | — | — | 傳達量測精度的數字位數約定 |

上表不是背誦清單，而是一張檢查表：每次實驗開始前，應能說出待測量、單位、預期數量級、主要誤差來源，以及哪一個量是直接讀數、哪一個量是經模型推導出來的。很多報告的錯誤並非算術錯誤，而是把推導量當成直接量測，或忘記說明參考點、範圍與儀器設定，令結果無法被檢查。

The table is not a memorization list but a checklist: before each experiment, you should state the measurand, its unit, its expected order of magnitude, the main error sources, and which quantities are direct readings versus model-derived results. Many report errors are not arithmetic errors but treating a derived quantity as directly measured, or omitting the reference point, range, and instrument settings so that the result cannot be checked.

## 核心方程總覽 Core Equations at a Glance

歐姆定律只在適用條件下成立：對溫度近似不變的線性電阻，電壓與電流成正比；對二極管、燈絲或半導體元件，電流電壓關係可以高度非線性，此時「電阻」必須區分弦電阻 $V/I$ 與微分電阻 $dV/dI$。把所有元件都硬套一條直線，是初學者最常見的模型誤用。

Ohm's law holds only under suitable conditions: for a linear resistor at approximately constant temperature, voltage is proportional to current; for a diode, filament, or semiconductor device, the current-voltage relation can be highly nonlinear, so chordal resistance $V/I$ must be distinguished from differential resistance $dV/dI$. Forcing every component onto a straight line is a common beginner's model error.

$$V = IR, \qquad P = VI = I^2R = \frac{V^2}{R}$$

RC 充電與放電、RL 電流建立與衰減都由一階微分方程控制，其解是指數函數；RLC 串聯電路則是二階系統，出現共振與相位變化。理解這些方程的來源，比記住最終公式更重要，因為接線方式一變，符號、初值與穩態就可能完全不同。

RC charging and discharging and RL current rise and decay are governed by first-order differential equations whose solutions are exponentials; a series RLC circuit is a second-order system exhibiting resonance and phase change. Understanding where these equations come from matters more than memorizing final formulas, because changing the wiring can completely change signs, initial values, and steady states.

$$V_C(t)=V_0\left(1-e^{-t/RC}\right), \qquad I_L(t)=\frac{V_0}{R}\left(1-e^{-Rt/L}\right)$$

$$Z=\sqrt{R^2+\left(\omega L-\frac{1}{\omega C}\right)^2}, \qquad f_0=\frac{1}{2\pi\sqrt{LC}}$$

誤差傳播的一般形式來自多變量泰勒展開：若函數 $f(x,y)$ 的輸入不確定度彼此獨立，輸出方差約為各偏導數平方乘輸入方差之和；若輸入相關，則必須加入協方差項，不能假裝所有誤差都獨立。這一點在用同一儀器、同一校準或同一溫度條件量測多個量時尤其重要。

The general form of error propagation comes from a multivariable Taylor expansion: if the input uncertainties of $f(x,y)$ are independent, the output variance is approximately the sum of squared partial derivatives times input variances; if inputs are correlated, covariance terms must be included rather than pretending all errors are independent. This matters especially when several quantities share one instrument, one calibration, or one temperature condition.

$$\sigma_f^2=\left(\frac{\partial f}{\partial x}\right)^2\sigma_x^2+\left(\frac{\partial f}{\partial y}\right)^2\sigma_y^2+2\frac{\partial f}{\partial x}\frac{\partial f}{\partial y}\mathrm{Cov}(x,y)$$

```mermaid
mindmap
  root((General Physics II Lab))
    Circuits
      Ohm law
      RC and RL transients
      RLC resonance
    Measurement
      Voltage current resistance
      Oscilloscope
      Four-wire sensing
    Fields and Optics
      Hall probe
      Lens imaging
      Diffraction grating
    Analysis
      Calibration
      Uncertainty propagation
      Fitting and residuals
    Communication
      Lab notebook
      Report with units
      Reproducibility
```

## 安全與實驗室紀律 Safety and Laboratory Discipline

安全原則不能由本檔案代替正式實驗手冊或導師指示：不同實驗室的電源、激光、強磁場與高壓設備規格不同，學生必須遵守當場張貼與口頭說明的規則。一般而言，接線或改線前先關閉或降低電源輸出，檢查極性與短路風險，設定合理的電流上限，確認電表檔位與插孔正確，並在通電前請同組同學交叉檢查一次。

Safety principles in this file cannot replace the official laboratory manual or instructor directions: power supplies, lasers, strong magnets, and high-voltage equipment differ between laboratories, and students must follow the rules posted and explained on site. In general, switch off or reduce the supply before wiring or rewiring, check polarity and short-circuit risks, set a sensible current limit, confirm meter ranges and sockets, and have a partner cross-check the circuit before energizing it.

電容器在斷電後仍可能儲存電荷，電感在電流被突然切斷時可能產生高電壓尖峰，電阻與燈泡在過載時會發熱；這些都不是抽象警告，而是能量守恆的直接後果。拆線前應按手冊指示放電或等待，移動光學元件時避免直視激光束，處理玻璃透鏡與光柵時避免指紋與刮傷，因為污染既是安全問題也是數據品質問題。

Capacitors can retain charge after power is removed, inductors can produce voltage spikes when current is interrupted abruptly, and resistors and lamps heat up under overload; these are not abstract warnings but direct consequences of energy conservation. Discharge or wait as instructed before dismantling, avoid looking directly into laser beams when moving optics, and avoid fingerprints and scratches on lenses and gratings, because contamination is both a safety issue and a data-quality issue.

良好的紀律還包括即時記錄：原始讀數、單位、儀器編號或型號、量程、環境條件、異常現象與改線原因都應寫在實驗當下，而不是回家憑記憶補寫。被刪去的數據點必須留下理由，例如接觸不良或讀數未穩定；無理由刪點會令擬合看似漂亮，卻破壞科學可信度。

Good discipline also means contemporaneous recording: raw readings, units, instrument identity or model, ranges, environmental conditions, anomalies, and reasons for rewiring should be written during the session, not reconstructed from memory at home. Any excluded data point needs a stated reason, such as poor contact or an unsettled reading; deleting points without justification makes a fit look beautiful while destroying scientific credibility.

```mermaid
flowchart TD
    A[Read manual and identify hazards] --> B[Inspect cables and components]
    B --> C[Wire with supply off]
    C --> D[Set voltage and current limit]
    D --> E[Partner cross-check polarity and ranges]
    E --> F{Safe to energize?}
    F -->|No| C
    F -->|Yes| G[Raise output gradually]
    G --> H[Record raw data and settings]
    H --> I[Reduce output before rewiring]
    I --> J[Discharge capacitors as instructed]
```


## 五個核心心智模型 Five Core Mental Models

### 心智模型一：電路量測是介入，不是旁觀 Mental Model 1: Circuit Measurement Is Intervention, Not Observation

電壓表並非理想的無限電阻，電流表也並非理想的零電阻；把它們接入電路，就改變了被測電路本身。電壓表輸入電阻若與被測電阻同數量級，讀數會被分壓效應拉低；電流表的負擔電壓若不可忽略，串聯後會改變電流與元件工作點。因此量測設計的第一問不是「讀數是多少」，而是「儀器接入後，電路還是不是原來那個電路」。

A voltmeter is not an ideal infinite resistance and an ammeter is not an ideal zero resistance; connecting them changes the circuit being measured. If a voltmeter's input resistance is comparable to the resistance under test, voltage division pulls the reading down; if an ammeter's burden voltage is not negligible, inserting it changes the current and the operating point. The first design question is therefore not "what is the reading" but "after connecting the instrument, is this still the original circuit".

示波器探頭同樣有輸入電容與電阻，十倍探頭通常以較高輸入阻抗與較低電容換取信號衰減，並擴展可量測電壓範圍；若探頭補償未調好，方波邊沿會過衝或圓鈍，學生可能誤以為電路本身有振鈴。理解探頭模型，能分辨哪些波形特徵屬於待測系統，哪些屬於量測鏈。

An oscilloscope probe likewise has input capacitance and resistance; a ten-times probe usually trades signal attenuation for higher input impedance, lower capacitance, and a wider voltage range, and if probe compensation is misadjusted, square-wave edges overshoot or round off so students may blame the circuit for ringing. Understanding the probe model separates waveform features belonging to the system from those belonging to the measurement chain.

$$V_{\text{meas}}=V_{\text{true}}\frac{R_{\text{in}}}{R_{\text{in}}+R_{\text{source}}}$$

### 心智模型二：校準把讀數變成量測 Mental Model 2: Calibration Turns Readings into Measurements

校準是用已知參考建立「顯示值到物理量」的映射，並估計這映射的不確定度；只按零點歸零並不等於完整校準，因為增益誤差、非線性、溫度漂移與遲滯都可能存在。霍爾探頭、光感測器、溫度計與力感測器都需要校準曲線，而且校準範圍應覆蓋實際量測範圍，外推通常比內插危險得多。

Calibration uses a known reference to establish the mapping from displayed value to physical quantity and to estimate the uncertainty of that mapping; merely zeroing an instrument is not full calibration, because gain error, nonlinearity, temperature drift, and hysteresis may all remain. Hall probes, light sensors, thermometers, and force sensors all need calibration curves, and the calibration range should cover the measurement range because extrapolation is usually far more dangerous than interpolation.

校準還包含時間維度：實驗開始與結束各量一次參考點，可以檢查漂移；若兩次參考讀數差異已大於目標不確定度，中間數據就必須降級處理或重新量測。把校準當成實驗前的一次性儀式，會錯過漂移這個最常見的系統誤差來源。

Calibration also has a time dimension: measuring a reference point at both the start and end checks drift, and if the two reference readings differ by more than the target uncertainty, the intervening data must be downgraded or remeasured. Treating calibration as a one-time ritual before the experiment misses drift, one of the most common systematic-error sources.

### 心智模型三：不確定度是結果的一部分 Mental Model 3: Uncertainty Is Part of the Result

一個沒有不確定度的數值只是讀數，不是完整的量測結果；例如電阻寫成 $100.0\ \Omega$ 與 $100.0\pm0.3\ \Omega$ 傳達完全不同的資訊，前者暗示精度卻不說明依據，後者允許別人判斷它與標稱值、理論值或其他組結果是否一致。報告中應區分標準不確定度、擴展不確定度與最大誤差界限，不能把三者混用。

A number without uncertainty is only a reading, not a complete measurement result; writing resistance as $100.0\ \Omega$ versus $100.0\pm0.3\ \Omega$ conveys very different information, because the former implies precision without stating its basis while the latter lets others judge consistency with nominal values, theory, or other groups. Reports should distinguish standard uncertainty, expanded uncertainty, and maximum error bounds rather than mixing them.

隨機誤差可由重複量測散布估計，系統誤差則要靠校準、換方法、換儀器、反轉極性或改變幾何來暴露。增加重複次數只能壓低平均值的隨機不確定度，壓不掉校準偏差；這正是「量很多次」不能代替「量得正確」的原因。

Random error can be estimated from the scatter of repeated measurements, whereas systematic error must be exposed through calibration, changing method or instrument, reversing polarity, or altering geometry. More repetitions only reduce the random uncertainty of the mean and cannot remove calibration bias, which is why measuring many times cannot substitute for measuring correctly.

$$\sigma_{\bar{x}}=\frac{s}{\sqrt{N}}, \qquad s=\sqrt{\frac{\sum_{i=1}^{N}(x_i-\bar{x})^2}{N-1}}$$

### 心智模型四：擬合是把數據與模型對質 Mental Model 4: Fitting Confronts Data with a Model

擬合不是按軟件按鈕求一條線，而是提出模型、估計參數、檢查殘差，並問模型是否遺漏了物理。直線擬合 $V=IR+V_0$ 中，截距 $V_0$ 若顯著非零，可能來自電表零偏、熱電勢或接觸電勢；指數擬合的殘差若呈系統彎曲，可能表示有第二個時間常數或基線漂移。殘差圖往往比相關係數更能揭露問題。

Fitting is not pressing a software button to obtain a line; it is proposing a model, estimating parameters, examining residuals, and asking whether physics has been omitted. In a linear fit $V=IR+V_0$, a significantly nonzero intercept may come from meter offset, thermal electromotive force, or contact potential; systematically curved residuals in an exponential fit may indicate a second time constant or baseline drift. A residual plot often reveals more than a correlation coefficient.

選擇擬合形式應由物理推導決定：RC 放電應擬合指數加基線，光柵波長應由角度方程推導，RLC 共振應擬合完整阻抗或電流響應，而不是只挑最高點讀頻率。若為了得到漂亮數字而任意加多項式階數，參數會失去物理意義，報告也無法解釋每個參數代表甚麼。

The fit form should follow from physical derivation: RC discharge should be fitted as an exponential plus baseline, grating wavelength derived from the angle equation, and RLC resonance fitted to the full impedance or current response rather than merely reading the highest point. Adding polynomial terms arbitrarily for prettier numbers strips parameters of physical meaning and leaves the report unable to explain what each parameter represents.

$$\chi^2=\sum_{i=1}^{N}\left(\frac{y_i-f(x_i)}{\sigma_i}\right)^2$$

### 心智模型五：報告標準是可重現性 Mental Model 5: Reporting Standards Mean Reproducibility

好的實驗報告讓一位未在場的讀者能重建實驗：目的、原理、裝置、步驟、原始數據、分析方法、不確定度來源、結果與討論缺一不可。圖表必須有標題、軸名、單位、誤差棒說明與圖注；表格必須交代量程與有效數字；結論必須回應最初問題，而不是只寫「誤差來自人為因素」這類無法驗證的空話。

A good laboratory report lets an absent reader reconstruct the experiment: aim, principle, apparatus, procedure, raw data, analysis method, uncertainty sources, results, and discussion are all required. Figures need titles, axis names, units, error-bar definitions, and captions; tables need ranges and significant-figure conventions; conclusions must answer the original question rather than offering unverifiable phrases such as blaming human error.

「人為誤差」不是誤差分析，除非能指出具體機制，例如視差、反應時間、讀數未穩定或接線接觸不良，並估計其大小與方向。科學寫作的紀律在於把每個判斷綁回證據：哪個數據支持、哪個檢查排除、哪個假設仍未驗證，都應寫得清楚。

"Human error" is not error analysis unless a specific mechanism is identified, such as parallax, reaction time, reading before settling, or poor contact, with its size and direction estimated. Scientific writing discipline binds every judgment to evidence: which data support it, which check excludes alternatives, and which assumption remains untested should all be explicit.

```mermaid
sequenceDiagram
    participant S as Student
    participant C as Circuit
    participant M as Meter or Scope
    participant N as Notebook
    S->>C: Wire and set current limit
    S->>M: Choose range and coupling
    M->>C: Loading changes operating point
    C-->>M: Signal with noise and drift
    M-->>S: Reading plus resolution limit
    S->>N: Record raw value units settings
    S->>S: Estimate uncertainty and check residuals
```

## 量測設計通則 General Principles of Measurement Design

量測前先做數量級估計：預期電壓是毫伏還是伏特、電流是微安還是安培、時間常數是毫秒還是秒、磁場是微特斯拉還是毫特斯拉。數量級估計能及早發現檔位錯誤、單位換算錯誤與接線錯誤；若預期 RC 時間常數約一秒而波形在微秒尺度變化，問題多半在元件值、時基或觸發設定，而不是新物理。

Estimate orders of magnitude before measuring: whether voltage is millivolts or volts, current microamps or amperes, time constant milliseconds or seconds, and magnetic field microtesla or millitesla. Such estimates catch range, unit-conversion, and wiring errors early; if the expected RC time constant is about one second but the waveform changes on microsecond scales, the problem is likely component values, time base, or trigger settings rather than new physics.

取樣策略應覆蓋模型最敏感的區域：指數衰減要在早期密取、晚期疏取或用對數時間取樣；共振曲線要在峰附近加密、遠離峰處疏取；直線關係要在自變量兩端與中間都有點，才能同時約束斜率與截距。只在狹窄範圍量測再外推，是不確定度被低估的常見原因。

Sampling should cover where the model is most sensitive: exponential decay needs dense early points and sparser or logarithmically spaced late points; resonance curves need dense points near the peak and sparser points far away; linear relations need points at both ends and the middle to constrain slope and intercept together. Measuring only in a narrow range and extrapolating is a common cause of underestimated uncertainty.

控制變量與對照檢查同樣重要：量磁場時要記錄背景場與探頭方向，量光強時要遮蔽環境光或量暗讀數，量電阻時要注意自熱效應使阻值隨功率漂移。每次只改一個主要變量、並在系列量測中穿插參考點重測，是分辨真趨勢與儀器漂移的基本方法。

Controls and checks matter equally: record background field and probe orientation when measuring magnetic fields, shield ambient light or measure a dark reading for light intensity, and watch self-heating drift of resistance with power. Changing one main variable at a time and interleaving repeated reference points through a series is the basic way to separate real trends from instrument drift.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：模擬電表與數碼電表誰更可信 Fundamental Disagreement 1: Analogue versus Digital Meters

支持模擬電表的最強論證是：指針的連續運動能即時顯示趨勢、過衝、振盪與接觸不良，學生能看見量測量如何隨時間變化，而不只是跳動的數字；在調零、找峰值與觀察緩慢漂移時，模擬表頭的方向感往往比數碼讀數更直觀，也迫使學生理解量程與刻度。

The strongest argument for analogue meters is that continuous needle motion shows trends, overshoot, oscillation, and poor contact in real time, so students see how a quantity evolves rather than watching jumping digits; for nulling, peak finding, and slow drift, needle direction is often more intuitive than a digital readout and forces understanding of ranges and scales.

支持數碼電表的最強論證是：數碼表通常輸入阻抗高、解像度高、讀數不易有視差，並能提供自動量程、保持讀數與數據傳輸，減少抄錄錯誤；其不確定度規格也較容易量化，例如以讀數百分比加字數表示。結論不是二選一，而是按任務選工具：看趨勢用模擬思維，取精確數值用數碼儀器，並在報告中說明選擇理由。

The strongest argument for digital meters is that they usually offer high input impedance, high resolution, little parallax, autoranging, hold functions, and data transfer, reducing transcription errors; their uncertainty specifications are also easier to quantify, for example as a percentage of reading plus counts. The conclusion is not either-or but choosing by task: analogue thinking for trends, digital instruments for precise values, with the choice justified in the report.

### 根本分歧二：二線量測是否足夠 Fundamental Disagreement 2: Is Two-Wire Measurement Enough

支持二線量測的最強論證是簡單快速：對阻值遠大於引線與接觸電阻的元件，例如千歐級電阻，零點幾歐姆的引線誤差相對可忽略，額外接線反而增加接錯與接觸不良的機會。教學實驗時間有限，若目標只是驗證歐姆定律的線性關係，二線法配合合理誤差估計已能達成學習目標。

The strongest argument for two-wire measurement is simplicity and speed: for components whose resistance far exceeds lead and contact resistance, such as kilohm resistors, a fraction of an ohm of lead error is relatively negligible, while extra wiring adds chances of mistakes and poor contact. With limited teaching time, if the goal is only verifying the linearity of Ohm's law, two-wire measurement with sensible error estimates meets the learning objective.

支持四線量測的最強論證是原理上消除引線壓降：載流引線負責送電流，感壓引線幾乎不取電流，因此感壓端量到的正是元件兩端電壓；對毫歐級分流器、超導轉變或金屬電阻率量測，二線法的誤差可以大於被測量本身。判斷標準是比較引線電阻與目標相對不確定度，而不是憑習慣決定。

The strongest argument for four-wire measurement is that it eliminates lead voltage drops in principle: current leads carry the current while sense leads draw almost none, so the sense terminals measure exactly the component voltage; for milliohm shunts, superconducting transitions, or metal resistivity, two-wire error can exceed the measurand itself. The criterion is comparing lead resistance with the target relative uncertainty, not deciding by habit.

```mermaid
flowchart LR
    A[Current source] --> B[Force lead]
    B --> C[Device under test]
    C --> D[Force return]
    E[Sense plus] --> C
    F[Sense minus] --> C
    E --> G[High impedance voltmeter]
    F --> G
    G --> H[Voltage without lead drop]
```

### 根本分歧三：快速檢查與嚴謹量測的取捨 Fundamental Disagreement 3: Quick Checks versus Rigorous Measurement

支持快速檢查的最強論證是探索效率：正式量測前先粗掃參數、看波形形狀、確認數量級與接線正確，可以避免花一小時精確量測錯誤的電路；科學研究本身也包含探索階段，先知道現象在哪裡，才談得上精密量測。沒有快速檢查的嚴謹，只是精確地量錯東西。

The strongest argument for quick checks is exploratory efficiency: roughly scanning parameters, viewing waveform shapes, and confirming orders of magnitude and wiring before formal measurement avoids spending an hour precisely measuring the wrong circuit; research itself includes exploration, and one must locate the phenomenon before precision makes sense. Rigor without quick checks is merely measuring the wrong thing precisely.

支持嚴謹量測的最強論證是結論強度：只有預先規劃取樣、校準、重複次數、不確定度預算與異常處理規則，結果才能與理論或其他組作有意義比較；事後挑數據、改模型、補理由會引入確認偏差。成熟做法是分兩階段並明確標記：探索數據用於設計，確認數據用於結論，兩者不能混為一談。

The strongest argument for rigorous measurement is strength of conclusion: only with planned sampling, calibration, repetition, uncertainty budget, and anomaly rules can results be meaningfully compared with theory or other groups; selecting data, changing models, and inventing reasons afterwards introduces confirmation bias. The mature approach has two clearly labelled stages: exploratory data for design and confirmatory data for conclusions, never conflated.

## 十個深度問題 Ten Deep Questions

以下十題對應原稿的深度問題並加以深化，每題都要求推導、估計或設計判斷，而不是背誦定義；詳解在後文逐題給出，閱讀時應先自己嘗試，再對照計算與檢查方法。

The following ten questions correspond to the original deep questions, deepened so each demands derivation, estimation, or design judgment rather than recited definitions; detailed solutions follow later, and readers should attempt each first before comparing calculations and checks.

1. 給定電壓表與電流表讀數，如何推導功率 $P=VI$ 的不確定度，並判斷哪一項主導誤差預算？
2. 為甚麼四線量測對低電阻重要，甚麼條件下二線量測仍可接受？
3. 給定示波器波形，如何由每格時間與每格電壓推導頻率與振幅及其不確定度？
4. 為甚麼 RL 電路的時間常數是 $\tau=L/R$，電阻增大時電流建立反而更快還是更慢？
5. 為甚麼電容器在直流穩態等效為開路，漏電流與介電吸收如何破壞這個理想圖像？
6. 給定 RLC 串聯電路，如何推導共振頻率與品質因數，並由帶寬量測 $Q$？
7. 為甚麼接地對低噪聲量測重要，接地環路如何把干擾引入信號？
8. 給定霍爾探頭，如何由霍爾電壓推導磁場，並處理零偏與溫度漂移？
9. 為甚麼電源電流上限設定重要，它如何同時保護元件與改變量測結果？
10. 為甚麼屏蔽電纜對高頻與微弱信號重要，屏蔽層接地方式為甚麼不能隨意？

The ten questions in English are as follows, covering power uncertainty, four-wire sensing, oscilloscope reading, RL time constants, capacitor steady state, RLC resonance, grounding, Hall probes, current limiting, and shielding.

1. Given voltmeter and ammeter readings, how is the uncertainty of power $P=VI$ derived, and which term dominates the error budget?
2. Why is four-wire measurement important for low resistance, and when is two-wire measurement still acceptable?
3. Given an oscilloscope trace, how are frequency and amplitude with uncertainties derived from time-per-division and volts-per-division?
4. Why is the RL time constant $\tau=L/R$, and does larger resistance make current rise faster or slower?
5. Why is a capacitor an open circuit in DC steady state, and how do leakage and dielectric absorption spoil this ideal picture?
6. Given a series RLC circuit, how are resonant frequency and quality factor derived, and how is $Q$ measured from bandwidth?
7. Why does grounding matter for low-noise measurement, and how do ground loops inject interference into signals?
8. Given a Hall probe, how is magnetic field derived from Hall voltage while handling offset and temperature drift?
9. Why does the power-supply current limit matter, and how can it both protect components and alter measurement results?
10. Why do shielded cables matter for high-frequency and weak signals, and why must shield grounding be deliberate?

```mermaid
stateDiagram-v2
    [*] --> Explore
    Explore --> Design: phenomenon located
    Design --> Calibrate: ranges and sampling planned
    Calibrate --> Measure: reference checked
    Measure --> Analyse: raw data recorded
    Analyse --> Measure: residuals show structure
    Analyse --> Report: uncertainty budget complete
    Report --> [*]
```


## 五個深度探討 Five Deep Dives

### Deep Dive 1：歐姆定律驗證與電阻表徵 Deep Dive 1: Ohm's Law Verification and Resistor Characterization

歐姆定律實驗的正確做法不是只量一組電壓電流再相除，而是掃描多個工作點、作 $V$ 對 $I$ 圖、擬合斜率，並檢查截距與殘差。斜率法能平均隨機誤差，截距能暴露零偏，殘差彎曲能顯示自熱或非線性；同時應把斜率結果與電阻標稱值及容差比較，注意標稱容差是製造規格，不是量測不確定度。

The correct Ohm's law experiment does not measure one voltage-current pair and divide; it scans many operating points, plots $V$ against $I$, fits the slope, and checks intercept and residuals. The slope averages random error, the intercept exposes offset, and curved residuals reveal self-heating or nonlinearity; the slope should also be compared with the nominal value and tolerance, noting that nominal tolerance is a manufacturing specification, not measurement uncertainty.

自熱是精細之處：功率 $P=I^2R$ 使電阻升溫，阻值隨溫度係數漂移，於是高電流點系統性偏離直線。對策包括降低電流、縮短通電時間、正反掃描比較遲滯，或把溫度效應寫進模型；報告若只說「圖線大致成直線」，就浪費了數據中關於熱效應的資訊。

Self-heating is the subtlety: power $P=I^2R$ warms the resistor and its value drifts with its temperature coefficient, so high-current points deviate systematically from the line. Countermeasures include lower current, shorter energizing time, comparing upward and downward sweeps for hysteresis, or modelling the thermal effect; a report saying only that the graph is roughly straight wastes the thermal information in the data.

$$R=\frac{\Delta V}{\Delta I}, \qquad \frac{\Delta R}{R}\approx\alpha\Delta T$$

工程連結在於電阻表徵：分壓器、電流感測電阻與加熱元件都需要知道阻值隨電流與溫度的變化，而不是只有室溫標稱值。實驗中學到的斜率、截距、殘差三件套，正是日後表徵任何感測器的基本語言。

The engineering link is resistor characterization: voltage dividers, current-sense resistors, and heating elements all require knowing how resistance varies with current and temperature, not only a room-temperature nominal value. The slope-intercept-residual trio learned here is the basic language for characterizing any sensor later.

### Deep Dive 2：RC 暫態與時間常數 Deep Dive 2: RC Transients and the Time Constant

RC 實驗應同時用三種方法求時間常數並互相核對：由充電曲線讀取達到最終值 $1-1/e\approx63.2\%$ 的時間、對 $\ln(1-V/V_0)$ 作直線擬合求斜率 $-1/\tau$、以及用元件標稱值計算 $RC$ 預測。三者一致才令人信服；若不一致，要追查電容容差、示波器輸入電阻並聯效應、或電源內阻串聯效應。

An RC experiment should determine the time constant three ways and cross-check them: reading the time to reach $1-1/e\approx63.2\%$ of the final value, fitting a straight line to $\ln(1-V/V_0)$ with slope $-1/\tau$, and predicting $RC$ from nominal component values. Agreement among all three is convincing; disagreement should trigger investigation of capacitor tolerance, oscilloscope input resistance in parallel, or supply internal resistance in series.

對數線性化雖方便，卻會改變誤差權重：接近穩態時 $1-V/V_0$ 很小，微小電壓誤差被對數放大，晚期點在擬合中被過度強調。更嚴謹的做法是非線性最小二乘直接擬合指數加基線，並以殘差檢查；教學上兩種方法都應試，並比較參數與不確定度如何改變。

Logarithmic linearization is convenient but changes error weighting: near steady state $1-V/V_0$ is small, tiny voltage errors are amplified by the logarithm, and late points are overemphasized in the fit. The more rigorous approach is nonlinear least squares fitting the exponential plus baseline directly, checked with residuals; pedagogically both methods should be tried and their parameters and uncertainties compared.

$$V(t)=V_\infty+\left(V(0)-V_\infty\right)e^{-t/\tau}, \qquad \tau=R_{\text{eq}}C$$

工程上 RC 網絡是低通濾波器、積分器與定時電路的基礎，其截止頻率 $f_c=1/(2\pi RC)$ 把時域時間常數與頻域響應連起來。理解暫態與頻率響應是同一系統的兩種看法，是從電路實驗走向信號處理的關鍵一步。

In engineering, RC networks underpin low-pass filters, integrators, and timing circuits, and the cutoff frequency $f_c=1/(2\pi RC)$ connects the time-domain constant with frequency response. Seeing transient and frequency response as two views of one system is the key step from circuit laboratory toward signal processing.

### Deep Dive 3：RLC 共振、帶寬與品質因數 Deep Dive 3: RLC Resonance, Bandwidth, and Quality Factor

RLC 共振實驗應掃描頻率並記錄電流或電阻電壓的振幅與相位，找出峰值頻率、半功率點與帶寬，而不是只報一個最高讀數。串聯共振時電感與電容電抗抵消，阻抗最小且等於電阻，電流與電源電壓同相；離開共振，阻抗上升且相位偏向電感性或電容性，這些都應在數據中呈現。

An RLC resonance experiment should sweep frequency and record amplitude and phase of current or resistor voltage, locating the peak frequency, half-power points, and bandwidth rather than reporting only a maximum reading. At series resonance inductive and capacitive reactances cancel, impedance is minimum and equal to resistance, and current is in phase with supply voltage; away from resonance impedance rises and phase becomes inductive or capacitive, all of which should appear in the data.

品質因數 $Q$ 同時描述能量儲存與損耗之比、共振峰尖銳程度與相位變化速率；高 $Q$ 電路選頻能力強但對元件容差與溫度漂移敏感，低 $Q$ 電路穩定但選擇性差。量測 $Q$ 時要注意信號源內阻與電感繞組電阻都會增加總電阻，令實測 $Q$ 低於用標稱電阻計算的值，這不是實驗失敗而是模型需要擴充。

The quality factor $Q$ simultaneously describes stored-to-lost energy ratio, resonance sharpness, and rate of phase change; high-$Q$ circuits select frequency strongly but are sensitive to component tolerance and temperature drift, while low-$Q$ circuits are stable but unselective. When measuring $Q$, source internal resistance and inductor winding resistance both add to total resistance, making measured $Q$ lower than the nominal-resistor prediction, which is not experimental failure but a model needing extension.

$$Q=\frac{f_0}{\Delta f}=\frac{1}{R}\sqrt{\frac{L}{C}}, \qquad \Delta f=f_2-f_1$$

```mermaid
flowchart TD
    A[Sweep frequency slowly] --> B[Record amplitude and phase]
    B --> C[Locate peak f0]
    C --> D[Find half power points f1 f2]
    D --> E[Bandwidth Delta f]
    E --> F[Q equals f0 over Delta f]
    F --> G[Compare with L C R prediction]
    G --> H{Agreement within uncertainty?}
    H -->|No| I[Include source and winding resistance]
    H -->|Yes| J[Report resonance parameters]
```

### Deep Dive 4：磁場量測與霍爾探頭 Deep Dive 4: Magnetic-Field Measurement and the Hall Probe

霍爾效應來自磁場對運動載流子的洛倫茲力：電流沿探頭流動時，載流子被推向一側，橫向電荷積累建立電場，直到電場力與磁力平衡，於是橫向霍爾電壓正比於電流與磁場、反比於載流子濃度與厚度。符號取決於載流子電荷正負，因此霍爾量測還能判斷半導體是 n 型還是 p 型。

The Hall effect arises from the Lorentz force on moving charge carriers: as current flows through the probe, carriers are pushed sideways and transverse charge accumulation builds an electric field until electric and magnetic forces balance, making Hall voltage proportional to current and magnetic field and inversely proportional to carrier density and thickness. Its sign depends on carrier charge, so Hall measurement can also distinguish n-type from p-type semiconductors.

實作上霍爾探頭必須校準、定向並扣除零偏：探頭平面與磁場的夾角決定有效分量 $B\cos\theta$，背景地磁場與附近鐵磁物件會加偏移，溫度會改變靈敏度。反轉電流或磁場方向取差，可以消除不隨反轉改變的偏移電壓，這是差分量測思想的典型應用。

In practice a Hall probe must be calibrated, oriented, and offset-corrected: the angle between probe plane and field sets the effective component $B\cos\theta$, background geomagnetic field and nearby ferromagnetic objects add offsets, and temperature changes sensitivity. Reversing current or field direction and taking differences cancels offsets that do not reverse, a classic application of differential measurement.

$$V_H=\frac{IB}{nqd}, \qquad B=\frac{V_H nqd}{I}$$

工程連結包括磁力計、電流感測、位置編碼與無刷馬達換相；這些應用都依賴同一件事：把微弱橫向電壓可靠地轉換成磁場資訊，並控制偏移與漂移。實驗中學到的校準與反轉技巧，正是感測器工程的日常。

Engineering links include magnetometers, current sensing, position encoding, and brushless-motor commutation; all depend on reliably converting a weak transverse voltage into magnetic-field information while controlling offset and drift. The calibration and reversal techniques learned here are daily practice in sensor engineering.

### Deep Dive 5：示波器熟練度與光學量測 Deep Dive 5: Oscilloscope Proficiency and Optical Measurement

示波器熟練度包括觸發電平與斜率、AC 與 DC 耦合、每格電壓與時間、探頭衰減倍率、頻寬限制與數學通道；其中最易犯的錯誤是探頭倍率與儀器設定不一致，令所有電壓差十倍卻不自知。每次量測前應以已知信號或探頭補償輸出核對刻度，把儀器設定寫進紀錄，而不是只保存一張沒有標註的波形截圖。

Oscilloscope proficiency includes trigger level and slope, AC and DC coupling, volts and time per division, probe attenuation, bandwidth limiting, and math channels; the easiest mistake is mismatching probe factor and instrument setting so every voltage is wrong by ten times unnoticed. Before measuring, verify scaling with a known signal or probe-compensation output and record instrument settings rather than saving only an unannotated waveform screenshot.

光學實驗與電學實驗共享同一量測邏輯：透鏡成像用物距像距方程求焦距，要處理透鏡厚度與光軸對準；光柵繞射用 $d\sin\theta=m\lambda$ 求波長，要處理零級位置、角度零偏與級次判斷；偏振實驗驗證馬呂斯定律 $I=I_0\cos^2\theta$，要扣除背景光與檢偏器漏光。換了物理領域，不變的是校準、零偏、殘差與不確定度。

Optical experiments share the same measurement logic as electrical ones: lens imaging uses object and image distances to find focal length while handling lens thickness and optical-axis alignment; grating diffraction uses $d\sin\theta=m\lambda$ for wavelength while handling zero-order position, angle offset, and order identification; polarization verifies Malus's law $I=I_0\cos^2\theta$ while subtracting background light and polarizer leakage. The physics domain changes, but calibration, offset, residuals, and uncertainty remain.

$$\frac{1}{f}=\frac{1}{d_o}+\frac{1}{d_i}, \qquad d\sin\theta=m\lambda, \qquad I=I_0\cos^2\theta$$

```mermaid
graph LR
    A[Signal or light source] --> B[Sensor or probe]
    B --> C[Amplifier or optics]
    C --> D[Digitizer or screen]
    D --> E[Scale calibration]
    E --> F[Trigger or alignment]
    F --> G[Raw record with settings]
    G --> H[Fit and uncertainty]
```


## 十題詳解 Ten Detailed Solutions

### 詳解 1：功率不確定度傳播 Solution 1: Power Uncertainty Propagation

設電壓 $V=5.00\pm0.02\ \text{V}$、電流 $I=0.200\pm0.002\ \text{A}$，且兩者不確定度獨立，則功率 $P=VI=1.000\ \text{W}$；偏導數為 $\partial P/\partial V=I$ 與 $\partial P/\partial I=V$，代入傳播公式得電流項貢獻 $V\sigma_I=0.010\ \text{W}$、電壓項貢獻 $I\sigma_V=0.004\ \text{W}$，合成 $\sigma_P=\sqrt{0.010^2+0.004^2}\approx0.011\ \text{W}$，故 $P=1.000\pm0.011\ \text{W}$。

Suppose voltage is $V=5.00\pm0.02\ \text{V}$ and current is $I=0.200\pm0.002\ \text{A}$ with independent uncertainties, so power is $P=VI=1.000\ \text{W}$; the partial derivatives are $\partial P/\partial V=I$ and $\partial P/\partial I=V$, giving a current-term contribution $V\sigma_I=0.010\ \text{W}$ and a voltage-term contribution $I\sigma_V=0.004\ \text{W}$, combined as $\sigma_P=\sqrt{0.010^2+0.004^2}\approx0.011\ \text{W}$, hence $P=1.000\pm0.011\ \text{W}$.

相對形式更能看出主導項：電壓相對不確定度為 $0.4\%$、電流為 $1.0\%$，合成約 $1.08\%$，電流項主導預算；若要改進結果，應先換更準確電流量程或增加電流重複量測，而不是把電壓讀到更多小數位。這就是不確定度預算的用途：指出下一步投資哪裡最有效。

The relative form reveals the dominant term: voltage relative uncertainty is $0.4\%$ and current is $1.0\%$, combining to about $1.08\%$ with current dominating the budget; improving the result means first using a better current range or more current repetitions, not reading voltage to more decimal places. That is the purpose of an uncertainty budget: showing where the next improvement pays most.

$$\left(\frac{\sigma_P}{P}\right)^2=\left(\frac{\sigma_V}{V}\right)^2+\left(\frac{\sigma_I}{I}\right)^2$$

### 詳解 2：四線量測的定量判準 Solution 2: Quantitative Criterion for Four-Wire Measurement

設引線加接觸電阻合計 $0.20\ \Omega$，二線法量 $10\ \text{k}\Omega$ 電阻時相對誤差約 $0.20/10000=0.002\%$，通常可忽略；量 $0.50\ \Omega$ 分流器時相對誤差達 $40\%$，結果完全不可用。四線法把感壓點移到元件端子，感壓引線電流近乎零，其壓降近乎零，於是量到的電壓只來自元件本身。

Suppose lead plus contact resistance totals $0.20\ \Omega$; two-wire measurement of a $10\ \text{k}\Omega$ resistor then has relative error about $0.20/10000=0.002\%$, usually negligible, whereas measuring a $0.50\ \Omega$ shunt gives $40\%$ relative error and a useless result. Four-wire sensing moves voltage taps to the component terminals, sense-lead current is nearly zero so its voltage drop is nearly zero, and the measured voltage comes only from the component itself.

判準可以寫成：若引線電阻小於目標相對不確定度乘被測電阻的約三分之一，二線法可接受；否則用四線法，或先短路量引線電阻再扣除，但扣除法受接觸狀態變化限制。報告應寫明用了哪種接法與理由，而不是只給阻值。

The criterion can be stated as follows: if lead resistance is below roughly one third of target relative uncertainty times the resistance under test, two-wire measurement is acceptable; otherwise use four-wire sensing, or measure lead resistance by shorting and subtract it, though subtraction is limited by changing contact conditions. Reports should state the wiring method and its justification, not only the resistance value.

$$R_{\text{two-wire}}=R_{\text{device}}+R_{\text{leads}}+R_{\text{contacts}}$$

### 詳解 3：示波器頻率與振幅 Solution 3: Oscilloscope Frequency and Amplitude

設示波器每格時間為 $0.20\ \text{ms/div}$，一個週期佔 $5.0\pm0.1$ 格，則週期 $T=1.00\pm0.02\ \text{ms}$，頻率 $f=1/T=1000\ \text{Hz}$，相對不確定度與週期相同為 $2\%$，故 $f=1000\pm20\ \text{Hz}$；量多個週期再除以週期數，可以把讀格誤差攤薄，是提高頻率精度的簡單方法。

Suppose the time base is $0.20\ \text{ms/div}$ and one period spans $5.0\pm0.1$ divisions, so the period is $T=1.00\pm0.02\ \text{ms}$ and frequency is $f=1/T=1000\ \text{Hz}$ with the same $2\%$ relative uncertainty, giving $f=1000\pm20\ \text{Hz}$; measuring several periods and dividing by their number spreads the division-reading error and is a simple way to improve frequency precision.

設每格電壓為 $0.50\ \text{V/div}$、波形峰峰值佔 $6.0\pm0.1$ 格，則峰峰電壓 $V_{pp}=3.00\pm0.05\ \text{V}$，正弦波振幅為其一半 $1.50\pm0.03\ \text{V}$，有效值再除以 $\sqrt{2}$ 得約 $1.06\ \text{V}$。報告必須分清峰值、峰峰值與有效值，混用三者是交流量測最常見的因子錯誤。

Suppose vertical scale is $0.50\ \text{V/div}$ and peak-to-peak span is $6.0\pm0.1$ divisions, so peak-to-peak voltage is $V_{pp}=3.00\pm0.05\ \text{V}$, sinusoidal amplitude is half of that, $1.50\pm0.03\ \text{V}$, and root-mean-square value is a further division by $\sqrt{2}$, about $1.06\ \text{V}$. Reports must distinguish peak, peak-to-peak, and RMS values, because confusing them is the most common factor error in AC measurement.

$$f=\frac{1}{T}, \qquad V_{\text{rms}}=\frac{V_{\text{peak}}}{\sqrt{2}}\ \text{for a sine wave}$$

### 詳解 4：RL 時間常數 Solution 4: RL Time Constant

串聯 RL 電路方程為 $V_0=IR+L\,dI/dt$，穩態電流為 $V_0/R$，暫態部分按 $\exp(-Rt/L)$ 衰減，故時間常數 $\tau=L/R$；電阻增大時穩態電流變小，但指數衰減更快，電流更早接近其較小的穩態值。直覺上電阻越大，能量以焦耳熱耗散越快，磁場能量建立與釋放的特徵時間越短。

The series RL equation is $V_0=IR+L\,dI/dt$, steady current is $V_0/R$, and the transient decays as $\exp(-Rt/L)$, so the time constant is $\tau=L/R$; larger resistance gives smaller steady current but faster exponential decay, so current approaches its smaller steady value sooner. Intuitively, larger resistance dissipates energy as Joule heat faster, shortening the characteristic time for magnetic energy to build or release.

數值例：$L=10\ \text{mH}$、$R=100\ \Omega$ 時 $\tau=0.10\ \text{ms}$，約 $5\tau=0.50\ \text{ms}$ 後電流達穩態 $99\%$ 以上；若電阻改為 $10\ \Omega$，$\tau=1.0\ \text{ms}$，建立慢十倍但穩態電流大十倍。設計繼電器或電磁鐵驅動時，這個速度與電流的取捨必須同時考慮。

Numerically, $L=10\ \text{mH}$ with $R=100\ \Omega$ gives $\tau=0.10\ \text{ms}$, and after about $5\tau=0.50\ \text{ms}$ current exceeds $99\%$ of steady state; with $R=10\ \Omega$, $\tau=1.0\ \text{ms}$, rise is ten times slower but steady current ten times larger. Designing relay or electromagnet drives requires considering this speed-current trade-off together.

$$I(t)=\frac{V_0}{R}\left(1-e^{-t/\tau}\right), \qquad \tau=\frac{L}{R}$$

### 詳解 5：電容器直流穩態 Solution 5: Capacitor in DC Steady State

理想電容器電流為 $I=C\,dV/dt$，直流穩態時電壓不再變化，$dV/dt=0$，故電流為零，等效開路；充電過程中電流只在電壓改變時流動，能量以電場形式儲存 $U=\tfrac12CV^2$。這解釋了電容耦合能阻隔直流、傳遞交流變化，也解釋了為甚麼量電容電壓時電壓表輸入電阻會令它緩慢放電。

An ideal capacitor has current $I=C\,dV/dt$, and in DC steady state voltage no longer changes so $dV/dt=0$, current is zero, and it acts as an open circuit; during charging current flows only while voltage changes, with energy stored in the electric field as $U=\tfrac12CV^2$. This explains why capacitive coupling blocks DC while passing AC changes, and why a voltmeter's input resistance slowly discharges a capacitor being measured.

真實電容器有漏電阻與介電吸收：漏電流使穩態電流不完全為零，介電吸收使放電後電壓部分回復。精密量測中要在模型裡加並聯漏電阻，並規定充電與等待時間；安全上則要假設電容器仍帶電，按手冊放電後才觸碰端子。

Real capacitors have leakage resistance and dielectric absorption: leakage makes steady current not exactly zero, and dielectric absorption makes voltage partially recover after discharge. Precision measurement adds a parallel leakage resistance to the model and specifies charging and waiting times; for safety, assume the capacitor remains charged and discharge it as instructed before touching terminals.

$$I=C\frac{dV}{dt}, \qquad U=\frac{1}{2}CV^2$$


### 詳解 6：RLC 共振與品質因數 Solution 6: RLC Resonance and Quality Factor

串聯 RLC 阻抗為 $Z=R+j(\omega L-1/\omega C)$，共振條件是虛部為零，即 $\omega_0L=1/(\omega_0C)$，得 $\omega_0=1/\sqrt{LC}$ 與 $f_0=1/(2\pi\sqrt{LC})$；此時阻抗最小、電流最大、相位為零。半功率點是電流降至峰值 $1/\sqrt{2}$ 的兩個頻率，其間隔 $\Delta f$ 給出 $Q=f_0/\Delta f$。

Series RLC impedance is $Z=R+j(\omega L-1/\omega C)$, and resonance requires the imaginary part to vanish, $\omega_0L=1/(\omega_0C)$, giving $\omega_0=1/\sqrt{LC}$ and $f_0=1/(2\pi\sqrt{LC})$; impedance is then minimum, current maximum, and phase zero. Half-power points are the two frequencies where current falls to $1/\sqrt{2}$ of peak, and their separation $\Delta f$ gives $Q=f_0/\Delta f$.

數值例：$L=10\ \text{mH}$、$C=0.10\ \mu\text{F}$ 時 $f_0\approx5.03\ \text{kHz}$；若總電阻 $R=50\ \Omega$，$Q=(1/R)\sqrt{L/C}\approx6.3$，帶寬約 $0.80\ \text{kHz}$。若實測帶寬明顯較寬，應檢查信號源內阻、電感繞組電阻與電容等效串聯電阻是否被漏計。

Numerically, $L=10\ \text{mH}$ and $C=0.10\ \mu\text{F}$ give $f_0\approx5.03\ \text{kHz}$; with total resistance $R=50\ \Omega$, $Q=(1/R)\sqrt{L/C}\approx6.3$ and bandwidth is about $0.80\ \text{kHz}$. If measured bandwidth is clearly wider, check whether source internal resistance, inductor winding resistance, and capacitor equivalent series resistance were omitted.

$$f_0=\frac{1}{2\pi\sqrt{LC}}, \qquad Q=\frac{f_0}{\Delta f}$$

### 詳解 7：接地與接地環路 Solution 7: Grounding and Ground Loops

接地建立共同參考電勢並為回流電流提供受控路徑；若兩台儀器各自接地又以信號線相連，接地線與信號線圍成環路，環路面積內的交變磁通感應出電動勢，市電頻率干擾便串入信號，表現為波形上的週期噪聲。單點接地、縮小環路面積、使用差分輸入或隔離放大器，都是切斷或減小這條干擾路徑的方法。

Grounding establishes a common reference potential and a controlled return path; if two instruments are separately earthed and also joined by a signal cable, earth leads and signal leads form a loop, changing magnetic flux through the loop area induces an electromotive force, and mains-frequency interference enters the signal as periodic waveform noise. Single-point grounding, minimizing loop area, differential inputs, and isolation amplifiers all break or shrink this interference path.

安全接地與信號接地不能混為一談：保護接地是故障時保護人身安全的路徑，絕不能為了降噪而隨意拆除；降噪應靠正確的信號接法、屏蔽與差分量測，並遵守實驗室指示。分不清兩者，既會得到噪聲數據，也可能造成危險。

Protective earthing and signal grounding must not be confused: protective earth is the fault path that protects people and must never be removed casually to reduce noise; noise reduction should come from correct signal wiring, shielding, and differential measurement under laboratory instruction. Confusing the two yields noisy data and possible danger.

$$\mathcal{E}=-\frac{d\Phi_B}{dt}$$

### 詳解 8：霍爾電壓求磁場 Solution 8: Magnetic Field from Hall Voltage

設霍爾探頭已校準，靈敏度為 $S=25\ \text{mV/mT}$，量得霍爾電壓 $V_H=125\ \text{mV}$，零場偏移為 $5\ \text{mV}$，則校正後電壓為 $120\ \text{mV}$，磁場 $B=120/25=4.8\ \text{mT}$；若靈敏度不確定度 $2\%$、電壓不確定度 $1\ \text{mV}$，相對合成約 $\sqrt{2\%^2+(1/120)^2}\approx2.2\%$，故 $B=4.8\pm0.1\ \text{mT}$，還要另計探頭角度誤差。

Suppose a calibrated Hall probe has sensitivity $S=25\ \text{mV/mT}$, measured Hall voltage is $V_H=125\ \text{mV}$, and zero-field offset is $5\ \text{mV}$; corrected voltage is $120\ \text{mV}$ and field is $B=120/25=4.8\ \text{mT}$; with $2\%$ sensitivity uncertainty and $1\ \text{mV}$ voltage uncertainty, combined relative uncertainty is about $\sqrt{2\%^2+(1/120)^2}\approx2.2\%$, so $B=4.8\pm0.1\ \text{mT}$, with probe-angle error still to be included.

反轉法能進一步消偏：在正負磁場或正負電流下各量一次，取差的一半作為真信號，取和的一半估計偏移；若兩次偏移估計不一致，說明漂移正在發生，應縮短量測間隔或重新校準。探頭方向也要記錄，因為霍爾元件只感測垂直於其平面的磁場分量。

Reversal further cancels offset: measure under positive and negative field or current, take half the difference as true signal and half the sum as offset estimate; inconsistent offset estimates reveal drift and call for shorter measurement intervals or recalibration. Probe orientation must also be recorded because a Hall element senses only the field component perpendicular to its plane.

$$B=\frac{V_H-V_{\text{offset}}}{S}, \qquad B_{\text{sensed}}=B\cos\theta$$

### 詳解 9：電源電流上限 Solution 9: Power-Supply Current Limit

電流上限把電源由恆壓源變成受保護的能量來源：短路或接錯時，電流被限制在設定值，元件與導線的發熱功率 $I^2R$ 受控，保險絲與元件損壞風險下降。設定原則是略高於電路正常工作電流、遠低於元件與導線可承受電流，並在通電前完成，而不是出事後才想起。

A current limit turns a supply from a constant-voltage source into a protected energy source: under short circuit or miswiring, current is capped at the set value, heating power $I^2R$ in components and wires is controlled, and risks to fuses and components fall. The setting principle is slightly above normal operating current and far below what components and wires can tolerate, set before energizing rather than remembered after an incident.

但限流也會改變量測：若上限設得太低，電源進入恆流模式，輸出電壓被拉低，電路工作點完全不同，學生可能把限流造成的波形削頂誤認為元件非線性。因此紀錄中要寫明電壓與限流設定，波形異常時先檢查電源是否在限流指示狀態。

Current limiting can also alter measurement: if the limit is set too low, the supply enters constant-current mode, output voltage collapses, the operating point changes completely, and students may mistake limit-induced clipping for component nonlinearity. Records should therefore state voltage and current-limit settings, and abnormal waveforms should first prompt checking whether the supply is indicating current limit.

$$P_{\text{fault}}\le V_{\text{set}}I_{\text{limit}}$$

### 詳解 10：屏蔽電纜與高頻干擾 Solution 10: Shielded Cables and High-Frequency Interference

屏蔽層以導電外皮包圍信號導體，外界電場在屏蔽層感應電荷與電流，減少耦合到芯線的干擾；同軸電纜同時控制特性阻抗與回流路徑，使高頻信號傳輸可預測。對微弱信號，屏蔽減少市電與開關電源耦合；對高頻信號，屏蔽與正確端接減少反射與輻射。

A shield surrounds the signal conductor with a conductive sheath so external electric fields induce charge and current in the shield, reducing interference coupled to the core; coaxial cable also controls characteristic impedance and return path, making high-frequency transmission predictable. For weak signals shielding reduces mains and switching-supply coupling; for high-frequency signals shielding with correct termination reduces reflection and radiation.

屏蔽接地方式要按頻率與系統設計決定：低頻微弱信號常單端接地以避免接地環路，高頻系統常多點或兩端接地以保持屏蔽連續性；隨意把屏蔽當信號回線、或讓屏蔽懸空，都可能令屏蔽變成天線。報告中應說明電纜類型與接地方式，特別是噪聲成為主要誤差時。

Shield grounding depends on frequency and system design: low-frequency weak signals often use single-end grounding to avoid ground loops, while high-frequency systems often use multipoint or both-end grounding to maintain shield continuity; casually using the shield as signal return or leaving it floating can turn it into an antenna. Reports should state cable type and grounding arrangement, especially when noise is a leading error source.

```mermaid
pie title Typical Uncertainty Budget Example
    "Current reading" : 55
    "Voltage reading" : 15
    "Calibration drift" : 20
    "Temperature effect" : 10
```

## 數據分析工作流程 Data Analysis Workflow

分析應從檢查原始數據開始：單位是否一致、數量級是否合理、有無抄錄錯誤、異常點是否有紀錄理由；然後作圖看形狀，再決定擬合模型，擬合後看殘差與參數不確定度，最後把結果與預測或標稱值作帶不確定度的比較。跳過作圖直接擬合，等於放棄最便宜的錯誤偵測工具。

Analysis starts by checking raw data: consistent units, plausible orders of magnitude, transcription errors, and documented reasons for anomalies; then plot to see shape, choose a fit model, examine residuals and parameter uncertainties after fitting, and finally compare with predictions or nominal values including uncertainty. Skipping plotting and fitting directly abandons the cheapest error-detection tool.

加權擬合應使用每個點的不確定度：誤差棒大的點權重低，誤差棒小的點權重高；若軟件給出的參數不確定度遠小於數據散布暗示的程度，通常是輸入誤差被低估。約化卡方 $\chi^2_\nu$ 接近一表示模型與誤差估計大致相容，遠大於一表示模型不足或誤差低估，遠小於一表示誤差高估或過度擬合。

Weighted fitting should use each point's uncertainty: points with large error bars receive low weight and precise points high weight; if software parameter uncertainties are far smaller than data scatter suggests, input errors were probably underestimated. Reduced chi-square $\chi^2_\nu$ near one means model and error estimates are broadly compatible, far above one means inadequate model or underestimated errors, and far below one means overestimated errors or overfitting.

$$\chi^2_\nu=\frac{\chi^2}{N-p}$$

有效數字應由不確定度決定：不確定度通常保留一至兩位有效數字，結果小數位與不確定度對齊，例如 $4.80\pm0.11\ \text{mT}$ 而不是 $4.80327\pm0.11\ \text{mT}$。多寫小數位不會增加資訊，只會暴露作者不懂量測精度。

Significant figures follow uncertainty: uncertainty usually keeps one or two significant figures and the result's decimal places align with it, for example $4.80\pm0.11\ \text{mT}$ rather than $4.80327\pm0.11\ \text{mT}$. Extra decimal places add no information and only reveal misunderstanding of measurement precision.

## 實驗報告範本結構 Laboratory Report Structure

報告可按以下順序組織：標題與摘要、目的、理論原理、裝置與步驟、原始數據、分析與圖表、不確定度預算、結果、討論、結論與參考文獻。摘要應給出主要結果與不確定度，討論應解釋與預測的差異並提出可驗證的改進，而不是重複結果數字。

A report can follow this order: title and abstract, aim, theory, apparatus and procedure, raw data, analysis and figures, uncertainty budget, results, discussion, conclusion, and references. The abstract should give main results with uncertainties, and discussion should explain differences from prediction and propose testable improvements rather than repeating result numbers.

圖注要能獨立成立：說明量的是甚麼、條件是甚麼、誤差棒代表甚麼、擬合線的模型與參數是甚麼。表格要交代單位、量程與重複次數；原始數據應保留，不要只交處理後平均值，因為平均會掩蓋漂移與異常。

Captions should stand alone: what was measured, under what conditions, what error bars represent, and what model and parameters the fit line shows. Tables should state units, ranges, and repetition counts; raw data should be retained rather than only processed means, because averaging hides drift and anomalies.

## 常見錯誤清單 Common Error Checklist

最常見的錯誤包括：電流表並聯造成短路、電壓表串聯令電路不通、探頭倍率設定錯誤、把峰峰值當振幅、單位毫與微混淆、擬合直線不看截距、刪點不給理由、以及結論只寫人為誤差。每次實驗結束前用這份清單自查五分鐘，往往能救回整組數據。

The most common errors include connecting an ammeter in parallel causing a short, a voltmeter in series opening the circuit, wrong probe-factor settings, treating peak-to-peak as amplitude, confusing milli and micro units, fitting lines without checking intercepts, deleting points without reasons, and concluding with only human error. A five-minute self-check against this list before leaving often rescues an entire data set.

第二類錯誤是概念性的：把標稱容差當量測不確定度、把相關係數高當模型正確、把重複量測多當系統誤差小、把軟件輸出小數位當精度。這些錯誤不會令儀器冒煙，卻會令結論站不住腳，是報告評分中最值得警惕的部分。

A second class of errors is conceptual: treating nominal tolerance as measurement uncertainty, high correlation as proof of a correct model, many repetitions as small systematic error, and software decimal places as precision. These errors do not make instruments smoke, but they make conclusions untenable and deserve the most vigilance in report assessment.

## 總結與自學建議 Summary and Self-Study Advice

這門課的收穫可以濃縮為一句話：物理量測是模型、儀器與不確定度的共同產物。歐姆定律、RC 與 RL 暫態、RLC 共振、霍爾效應與光學方程提供模型，電表、示波器與探頭提供介入方式，校準、誤差傳播、擬合與殘差提供可信度判斷，報告則把一切變成可重現的公共知識。

The yield of this course condenses into one sentence: physical measurement is the joint product of model, instrument, and uncertainty. Ohm's law, RC and RL transients, RLC resonance, the Hall effect, and optical equations supply models; meters, oscilloscopes, and probes supply the intervention; calibration, error propagation, fitting, and residuals supply credibility judgments; and the report turns everything into reproducible public knowledge.

自學時建議配合一本量測與誤差分析教材、一本電子學實用參考與當學期實驗手冊，並在每次實驗後重做一次不確定度預算：哪一項主導、下次如何改進、改進後預期不確定度是多少。把這種反思寫進實驗筆記，進步會比多做十道公式題更明顯。

For self-study, combine a measurement and error-analysis text, a practical electronics reference, and the current laboratory manual, and after each experiment redo the uncertainty budget: which term dominates, how to improve next time, and what uncertainty improvement is expected. Writing this reflection into the notebook produces more progress than ten extra formula exercises.

## References 參考文獻

- Ohm (1827), *Die galvanische Kette, mathematisch bearbeitet* — 歐姆定律的原始著作。Ohm's original work on the galvanic circuit.
- Kirchhoff (1845), on the passage of electric currents through plane conductors — 電路節點與迴路規則的來源。Source of circuit node and loop rules.
- Maxwell (1865), "A Dynamical Theory of the Electromagnetic Field" — 電磁場理論的奠基論文。Foundational paper of electromagnetic field theory.
- Hall (1879), "On a New Action of the Magnet on Electric Currents" — 霍爾效應的發現報告。Report of the Hall effect discovery.
- Taylor (1997), *An Introduction to Error Analysis* — 誤差傳播與不確定度表達的標準入門教材。Standard introductory text on error propagation and uncertainty.
- Bevington (2003), *Data Reduction and Error Analysis for the Physical Sciences*, with Robinson — 擬合與數據分析的經典參考。Classic reference on fitting and data analysis, co-authored with Robinson.
- Horowitz (2015), *The Art of Electronics*, with Hill, third edition — 實用電子量測與電路設計參考。Practical reference on electronic measurement and circuit design, co-authored with Hill.
- Hughes (2010), *Measurements and their Uncertainties*, with Hase — 量測不確定度的教學專著。Teaching monograph on measurement uncertainty, co-authored with Hase.
- Young (2012), *University Physics with Modern Physics*, with Freedman — 普通物理二電磁學與光學的課程教材。Course text for electromagnetism and optics in General Physics II, co-authored with Freedman.

