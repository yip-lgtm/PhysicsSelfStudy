# MSDM 5053 — Time Series Analysis 時間序列分析
> **HKUST MSDM_5053 | intermediate, requires prior physics + calculus 中級，需物理與微積分基礎**
> **Bilingual 深度自學檔案 · 中英對照**

時間序列分析研究依時間排序、彼此相依的觀測：股價、氣溫、地震波、
用電負荷、感測器訊號。與獨立同分布（i.i.d.）數據的根本差別是
**相依性即資訊**——過去對未來有預測力，而推論方法必須尊重時間順序。
原文點名的三大支柱是 **ARIMA、State space（狀態空間）、
Forecasting（預測）**：ARIMA 以差分與自相關建模，
狀態空間以隱藏狀態統一濾波與平滑，預測則是兩者的交付形式，
且必須附帶不確定性區間而非只有點估計。
Time series analysis turns temporal dependence from a nuisance
into the signal: the past is data about the future.

---

## 一、核心心智模型 Core Mental Models（5 個）

### 模型 1：平穩性是分析的前提 Stationarity First
弱平穩（weak stationarity）：均值、方差不隨時間變，
自共變異只依賴間隔（lag）不依賴絕對時間。
多數理論（自相關、譜密度、ARMA 估計）建立於此；
非平穩序列（趨勢、單位根）須先差分或去趨勢，
否則迴歸會出現偽相關（spurious regression）——
Granger 1974 與 Newbold 1974 證明兩個獨立隨機漫步迴歸
也會得到顯著 t 值。先檢驗平穩，再談模型。
Stationarity is the licence to learn from the past:
if the rules keep changing, history misleads.

### 模型 2：自相關刻畫記憶 Autocorrelation Is Memory
ACF（自相關函數）量度序列與自身落後版本的相關，
PACF（偏自相關）剔除中間落後的傳遞效應。
AR(p) 的 PACF 在 p 後截斷、MA(q) 的 ACF 在 q 後截斷，
這是 Box 1970 與 Jenkins 1970 模型識別法的核心圖像。
記憶的衰減速度決定可預測視野：短記憶（ARMA）指數衰減，
長記憶（分數差分）冪律衰減，單位根則永不衰減。
The ACF/PACF pair is the fingerprint of the generating process.

### 模型 3：衝擊的傳播 Impulse Propagation
把序列看成白噪聲衝擊（innovations）經線性濾波器的輸出：
每個衝擊的影響隨時間如何擴散、衰減或永久留存，
由移動平均表示（Wold 分解，Wold 1938）完整刻畫。
預測誤差方差隨視野增長的形狀、衝擊反應函數（IRF），
都是這張傳播圖的不同讀法。物理類比：格林函數——
系統對脈衝的反應決定一切響應。
Every stationary series is filtered noise; the filter is the model.

### 模型 4：隱藏狀態與觀測分離 Latent State vs Observation
狀態空間模型把「真實狀態」（位置、趨勢、季節成分、波動率）
與「帶噪觀測」分開，Kalman 1960 濾波遞迴地在預測與更新間交替：
先以動力學外推狀態，再以新觀測修正，權重（Kalman gain）
由兩者不確定性的相對大小決定。ARIMA、指數平滑、結構時間序列
皆可寫成狀態空間形式，一套演算法（濾波、平滑、似然）通吃。
Separate what evolves from what you measure; update by uncertainty.

### 模型 5：預測是分布不是點 Forecasts Are Distributions
合格的預測交付預測分布或區間：點預測 + 隨視野擴大的不確定性。
區間太窄（過度自信）與太寬（無用）同樣是失敗，
須以覆蓋率（coverage）與區間分數（interval score）回測校準。
多步預測的誤差累積、參數不確定性、模型不確定性、結構突變，
都是區間應包含的來源。決策者要的是「多壞可能發生」，
不只是「最可能發生什麼」。
A forecast without an interval is an opinion, not an analysis.

### 核心方程速覽 Key Equations

$$ \phi(B)(1-B)^d y_t = \theta(B)\,\varepsilon_t, \qquad \varepsilon_t \sim \text{WN}(0,\sigma^2) \qquad \text{(ARIMA(p,d,q), Box 1970)} $$

$$ \gamma(h) = \mathrm{Cov}(y_t, y_{t+h}), \qquad \rho(h) = \gamma(h)/\gamma(0) \qquad \text{(autocovariance and ACF 自共變異與自相關)} $$

$$ x_t = F x_{t-1} + w_t, \qquad y_t = H x_t + v_t \qquad \text{(state space 狀態空間：狀態方程 + 觀測方程)} $$

$$ K_t = P_{t|t-1} H^\top \left( H P_{t|t-1} H^\top + R \right)^{-1} \qquad \text{(Kalman 1960 gain 卡爾曼增益)} $$

$$ \sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2 \qquad \text{(GARCH(1,1), Bollerslev 1986)} $$

$$ f(\omega) = \frac{1}{2\pi} \sum_{h=-\infty}^{\infty} \gamma(h) e^{-i\omega h} \qquad \text{(spectral density 譜密度)} $$

---

## 二、根本分歧 Fundamental Disagreements（3 個）

### 分歧 1：差分 vs 去趨勢 Differencing vs Detrending
- 差分派（Box 1970 傳統）：趨勢多為隨機（單位根），差分後平穩；
  把隨機趨勢當確定趨勢去除，殘差仍非平穩、推論失效。
  Dickey 1979 與 Fuller 1979 的 ADF 檢驗是判別工具。
- 去趨勢派：許多序列趨勢是確定性的（技術進步、季節），
  差分會過度差分（overdifferencing）、引入不可逆 MA 結構、
  放大噪聲；趨勢平穩模型的外推更穩定。
- 綜合：單位根檢驗在近單位根時檢定力低（φ=0.98 與 1 難分），
  實務應比較兩種模型的樣本外預測，並注意 Perron 1989 的警告：
  結構突變會偽裝成單位根。

### 分歧 2：時域 vs 頻域 Time Domain vs Frequency Domain
- 時域派：ARIMA、狀態空間直接建模相依與預測，
  參數有動態解釋，工程與經濟預測的主流。
- 頻域派：譜分析把方差分解到各頻率，週期、季節、共振一目了然；
  物理訊號（振動、腦波、潮汐）中頻率即物理量，
  濾波設計（低通、高通、帶通）是頻域的母語。
- 綜合：兩者是傅立葉對偶，AR 譜估計等於參數化譜密度；
  選哪邊取決於問題問的是「下一步」還是「哪個週期主導」。

### 分歧 3：統計模型 vs 機器學習 Statistical vs Machine Learning
- 統計派：ARIMA/ETS/狀態空間參數少、可解釋、區間校準成熟；
  M 競賽（Makridakis 1982 起）反覆顯示簡單指數平滑
  在大量短序列上擊敗複雜方法，Hyndman 2018 的 ETS 框架集大成。
- ML 派：梯度提升、LSTM、Transformer 能吃多變量、外生特徵、
  非線性與跨序列共享（global models），零售與電力的大規模預測
  已由 ML 主導；代價是數據飢渴與區間校準需額外工程。
- 綜合：單序列短數據用統計模型；多序列、多特徵用 ML；
  混合式（統計模型出特徵、ML 出殘差修正）是實務常態。

---

## 三、深度理解 10 問 Ten Questions for Deep Understanding

1. 為何隨機漫步不可預測其水準、卻可預測其預測區間寬度？區間如何隨視野增長？
2. ACF 緩慢衰減可能源於單位根、長記憶或結構突變，如何區分三者？
3. AR(1) 係數 φ 接近 1 時，估計量為何向下偏（偏向平穩）？對預測有何後果？
4. 差分一次後 ACF 出現強負的 lag-1 相關，暗示什麼？過度差分的代價是什麼？
5. Kalman 增益在觀測噪聲極大／極小時各趨向何值？與指數平滑的 α 有何對應？
6. 為何波動率聚集（volatility clustering）使常數方差區間失效？GARCH 如何修復？
7. 共整合（cointegration）如何允許兩個非平穩序列有平穩的線性組合？誤差修正模型在說什麼？
8. Granger 因果為何只是預測意義的因果？舉一個 Granger 顯著但無真因果的例子。
9. 季節性差分與季節虛擬變量有何不同？何時該用哪個（確定 vs 隨機季節）？
10. 回測預測模型時，隨機切分 train/test 為何是災難？rolling-origin 評估如何設計？

---

## 四、Deep Dive 1：ARIMA 與 Box–Jenkins 方法論

Box 1970 與 Jenkins 1970 的三步循環：識別（看 ACF/PACF 定 p、q）、
估計（最大似然）、診斷（殘差應為白噪聲，Ljung 1978 與 Box 1978
的 Q 檢驗）。AR 部分刻畫慣性，MA 部分刻畫衝擊的短期傳播，
d 次差分處理隨機趨勢。Yule 1927 為太陽黑子提出 AR 模型，
Walker 1931 系統化 Yule–Walker 方程，是此傳統的源頭。
自動化選模以 AICc 最小為準（auto.arima），但診斷不可自動化：
殘差若仍有結構，模型就是錯的，分數再好也不可信。

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| White noise | 白噪聲 | Uncorrelated, constant variance | 無自相關、方差恆定 |
| Unit root | 單位根 | φ=1, shocks permanent | 衝擊永久留存 |
| Innovation | 新息 | One-step forecast error | 一步預測誤差 |
| Ljung–Box test | 殘差白噪聲檢驗 | Joint test of residual ACF | 聯合檢驗殘差自相關 |
| AICc | 修正 AIC | Small-sample model choice | 小樣本模型選擇準則 |

$$ y_t = c + \phi_1 y_{t-1} + \cdots + \phi_p y_{t-p} + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \cdots + \theta_q \varepsilon_{t-q} \qquad \text{(ARMA(p,q))} $$

```mermaid
graph TD
    A[原始序列 Raw series] --> B[平穩性檢驗 ADF test]
    B -->|非平穩| C[差分 Differencing]
    C --> B
    B -->|平穩| D[ACF/PACF 識別 p q]
    D --> E[最大似然估計 MLE]
    E --> F{殘差白噪聲? Residual check}
    F -->|否| D
    F -->|是| G[預測與區間 Forecast]
```

## 五、Deep Dive 2：狀態空間與 Kalman 濾波

狀態空間是統一框架：局部水準模型（local level）等價於
簡單指數平滑，局部線性趨勢加季節成分即結構時間序列
（Harvey 1989），ARIMA 亦有狀態空間表示。
Kalman 1960 濾波兩步遞迴：預測步以狀態方程外推均值與共變異，
更新步以新觀測按增益修正；平滑（smoothing）用全樣本
回溯估計歷史狀態，似然由預測誤差分解給出，供參數估計。
缺失值、多頻率數據、時變參數在此框架中自然處理——
這是它在導航、追蹤、宏觀經濟 nowcasting 中不可替代的原因。

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Filtering | 濾波 | State given data up to t | 用至今數據估狀態 |
| Smoothing | 平滑 | State given all data | 用全樣本估歷史狀態 |
| Kalman gain | 卡爾曼增益 | Weight on new observation | 新觀測的修正權重 |
| Structural model | 結構模型 | Trend + seasonal + irregular | 趨勢+季節+不規則分解 |
| Nowcasting | 即時預測 | Estimate current state, mixed freq. | 混合頻率估當前狀態 |

$$ \hat{x}_{t|t} = \hat{x}_{t|t-1} + K_t \left( y_t - H \hat{x}_{t|t-1} \right) \qquad \text{(Kalman update 更新步)} $$

```mermaid
graph TD
    A[狀態預測 Predict state] --> B[觀測到達 Observation]
    B --> C[計算新息 Innovation]
    C --> D[Kalman 增益加權修正 Update]
    D --> E[狀態估計與不確定性]
    E --> A
    E --> F[預測未來 Forecast]
```

## 六、Deep Dive 3：指數平滑、分解與季節性

Holt 1957 把平滑推廣到趨勢，Winters 1960 再加季節，
Holt–Winters 至今是商業預測的基準。Hyndman 2018 的 ETS
框架給指數平滑完整的狀態空間與似然基礎，使其可做模型選擇
與區間預測。分解（STL，Cleveland 1990）把序列拆成
趨勢、季節、餘項，是探索與異常偵測的第一步：
先看成分，再談模型。季節性處理的關鍵判斷是確定性
（固定季節型態，用虛擬變量）vs 隨機性（型態演化，用季節差分）。

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Exponential smoothing | 指數平滑 | Geometrically decaying weights | 幾何衰減的歷史權重 |
| ETS | 誤差-趨勢-季節框架 | State-space smoothing family | 指數平滑的狀態空間家族 |
| STL decomposition | STL 分解 | Trend/seasonal/remainder via loess | 以 loess 分解三成分 |
| Seasonal differencing | 季節差分 | y_t − y_{t−s} | 消除隨機季節性 |
| Damped trend | 阻尼趨勢 | Trend flattening over horizon | 趨勢隨視野趨平，防過度外推 |

$$ \ell_t = \alpha y_t + (1-\alpha)(\ell_{t-1} + b_{t-1}), \qquad \hat{y}_{t+h} = \ell_t + h b_t \qquad \text{(Holt 1957 linear trend)} $$

```mermaid
graph TD
    A[序列 Series] --> B[STL 分解 Decompose]
    B --> C[趨勢 Trend]
    B --> D[季節 Seasonal]
    B --> E[餘項 Remainder]
    C --> F[ETS / ARIMA 建模]
    D --> F
    E --> G[異常偵測 Anomaly check]
    F --> H[預測 Forecast]
```

## 七、Deep Dive 4：波動率、多變量與共整合

Engle 1982 ARCH 與 Bollerslev 1986 GARCH 刻畫波動率聚集：
大衝擊後波動持續高企，條件方差可預測而水準不可，
這是選擇權定價與風險管理（VaR）的地基。
多變量方面，VAR（Sims 1980）讓每個變量對所有變量的落後迴歸，
衝擊反應與 Granger 1969 因果檢驗由此而生；
Engle 1987 與 Granger 1987 共整合處理非平穩變量間的
長期均衡，誤差修正模型（ECM）把短期動態拉回長期關係。
Hamilton 1989 區制轉換模型允許參數隨隱藏狀態切換，
刻畫景氣循環的非對稱性。

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Volatility clustering | 波動率聚集 | Large moves follow large moves | 大波動後接大波動 |
| VAR | 向量自迴歸 | System of lagged regressions | 落後迴歸系統 |
| Cointegration | 共整合 | Stationary combo of I(1) series | 非平穩序列的平穩組合 |
| Error correction | 誤差修正 | Pull back to long-run relation | 拉回長期均衡 |
| Regime switching | 區制轉換 | Parameters switch by latent state | 參數隨隱藏狀態切換 |

$$ \Delta y_t = \alpha \left( y_{t-1} - \beta x_{t-1} \right) + \sum_i \gamma_i \Delta y_{t-i} + \varepsilon_t \qquad \text{(error correction model 誤差修正)} $$

```mermaid
graph TD
    A[多變量序列 Multivariate] --> B{各序列平穩? Stationary}
    B -->|是| C[VAR 建模]
    B -->|否 I(1)| D{共整合? Cointegrated}
    D -->|是| E[VECM 誤差修正]
    D -->|否| F[差分後 VAR]
    C --> G[衝擊反應與預測 IRF]
    E --> G
    F --> G
```

## 八、Deep Dive 5：預測實務與評估 Forecasting in Practice

預測流程的紀律：rolling-origin（擴展或滑動窗口）回測、
多視野分別評估、與天真基準（naive、季節 naive）比較
（MASE 以基準誤差為尺度）、區間覆蓋率校準、
預測組合（forecast combination，Bates 1969 與 Granger 1969：
平均多個模型通常勝過挑「最佳」單一模型）。
外生變量（天氣、價格、假期）以 ARIMAX／迴歸加 ARIMA 誤差納入，
但未來外生值本身要預測，誤差會傳播。結構突變監測
（CUSUM、滾動參數）決定模型何時該退役重估。
Hyndman 2018《Forecasting: Principles and Practice》
是此實務的標準參考。

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Rolling origin | 滾動起點回測 | Repeated out-of-sample evaluation | 重複樣本外評估 |
| MASE | 平均絕對縮放誤差 | Error relative to naive benchmark | 相對天真基準的誤差 |
| Forecast combination | 預測組合 | Average of model forecasts | 多模型預測平均 |
| Prediction interval | 預測區間 | Range for future observation | 未來觀測的可能範圍 |
| Structural break | 結構突變 | Parameters change abruptly | 參數突然改變 |

$$ \hat{y}_{t+h|t} \pm z_{1-\alpha/2}\, \sigma \sqrt{\sum_{j=0}^{h-1} \psi_j^2} \qquad \text{(h-step prediction interval 多步預測區間)} $$

```mermaid
graph TD
    A[歷史數據 History] --> B[Rolling-origin 切分]
    B --> C[多模型擬合 Fit models]
    C --> D[樣本外評估 Evaluate]
    D --> E[組合與校準 Combine]
    E --> F[正式預測 + 區間]
    F --> G[監測實際值 Monitor]
    G -->|突變或漂移| B
```

---

## 九、詳解 1：隨機漫步的預測區間
隨機漫步 y_{t+h}=y_t+Σ ε，點預測是 y_t（衝擊期望為零），
但預測誤差方差 = hσ²，區間半寬 ∝ √h 無界增長。
水準不可預測與不確定性可量化並不矛盾：前者說方向，
後者說擴散速度，如布朗運動的位置與均方位移。
平穩 AR(1) 的區間則收斂到無條件方差，有界——
區間形狀本身診斷了序列的記憶結構。
EN: Random-walk intervals widen as √h; stationary intervals
saturate. Interval shape diagnoses memory.

## 十、詳解 2：ACF 緩慢衰減的三種成因
單位根：ACF 近線性緩降、差分後乾淨。長記憶（d∈(0,0.5)）：
ACF 冪律衰減、譜密度在零頻發散但序列仍平穩。
結構突變：均值跳移使全樣本 ACF 虛高，分段後消失。
區分靠 ADF/KPSS 檢驗、分數差分估計與突變檢驗（Bai–Perron）
並用，且結論影響深遠：三者的長視野預測截然不同。
EN: Slow ACF decay may be a unit root, long memory, or breaks;
each implies a different long-horizon forecast.

## 十一、詳解 3：近單位根的估計偏差
AR(1) OLS 估計 φ̂ 在有限樣本向下偏（Hurwicz 偏差，
約 −(1+3φ)/n），φ=0.98、n=100 時偏至約 0.94，
半衰期由 34 期誤估為 11 期，長視野預測過快回歸均值。
中位數無偏估計與局部-單位根漸近（local-to-unity）
是修正工具；實務上應報告 φ 的信賴區間並做敏感度分析。
EN: Near-unit-root estimates are biased toward stationarity,
understating persistence and half-life.

## 十二、詳解 4：過度差分的訊號
平穩序列被差分後，MA 根被推到單位圓上（不可逆），
lag-1 自相關趨向 −0.5，方差放大。看到差分後強負 lag-1，
應懷疑原本已平穩或趨勢是確定性的。過度差分還毀掉
水準資訊，長視野預測錨點消失。原則：差分次數寧少勿多，
以 ADF 與 KPSS 交叉確認。
EN: A strong negative lag-1 after differencing signals
overdifferencing; difference as little as possible.

## 十三、詳解 5：Kalman 增益的極限
觀測噪聲 R→∞，增益→0：不信觀測，靠動力學外推。
R→0，增益使估計貼合觀測。局部水準模型穩態增益即
指數平滑 α，信噪比 q=σ²_η/σ²_ε 決定 α 大小：
狀態變得快或觀測很準，α 大、反應快；反之平滑遲鈍。
增益本質是「新資訊 vs 舊信念」的貝葉斯權重。
EN: The Kalman gain is a Bayesian weight on new information;
in steady state it equals the smoothing constant α.

## 十四、詳解 6：波動率聚集與區間
金融與能源價格的 |ε| 有強自相關：平靜與動盪成群出現。
常數 σ 區間在動盪期太窄、平靜期太寬，覆蓋率失真。
GARCH 讓 σ_t 隨近期衝擊更新，區間寬度自適應；
Engle 1982 的 ARCH 檢驗（殘差平方的自相關）是診斷起點。
注意 GARCH 預測的是方差不是方向，兩者不可混淆。
EN: GARCH makes interval width adaptive to recent shocks;
it forecasts variance, not direction.

## 十五、詳解 7：共整合與誤差修正
兩個 I(1) 序列若某線性組合平穩，稱共整合：它們共享
隨機趨勢、偏離只是暫時的（如現貨與期貨、消費與收入）。
ECM 中 α<0 的修正項把偏離拉回均衡，|α| 是調整速度。
忽略共整合而差分建模，會丟掉長期資訊；忽略非平穩
直接迴歸，則是偽迴歸。Engle 1987 與 Granger 1987
的兩步法、Johansen 1991 系統法是標準工具。
EN: Cointegration means shared stochastic trends with
temporary deviations, corrected at speed |α|.

## 十六、詳解 8：Granger 因果的邊界
Granger 1969 因果定義：x 的過去在 y 自身過去之外
還能改善 y 的預測。它是預測概念，不是干預概念：
冰淇淋銷量 Granger-導致溺水（共同原因為天氣），
禁止冰淇淋不會救人。真因果需要識別策略（工具變量、
自然實驗、結構模型），時間先後只是必要條件之一。
EN: Granger causality is predictive precedence, not
intervention causality; confounding survives it.

## 十七、詳解 9：確定 vs 隨機季節
季節型態固定（節日效應幅度穩定）用虛擬變量或傅立葉項，
參數少、預測穩；型態逐年演化（氣候、消費習慣漂移）
用季節差分或時變季節成分。誤用季節差分於確定季節
會引入季節單位根假象；誤用固定虛擬變量於演化季節
則殘差留季節結構。Hylleberg 1990 HEGY 檢驗專門判別。
EN: Fixed seasonal patterns take dummies; evolving patterns
take seasonal differencing. Test, do not assume.

## 十八、詳解 10：回測設計
隨機切分讓未來洩入訓練（自相關使相鄰點互為答案），
分數虛高。Rolling-origin：以多個起點逐次擴展訓練窗、
預測固定視野、只用過去評估未來，模擬真實部署。
還要防特徵洩漏（用修訂後數據、未來已知外生值），
並以多視野、多序列平均，避免挑選有利切分。
EN: Random splits leak the future through autocorrelation;
rolling-origin evaluation mimics real deployment.

---

## 參考文獻 References

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Yule 1927 | 1927 | Autoregressive model 自迴歸模型 |
| Wold 1938 | 1938 | Wold decomposition 移動平均表示 |
| Kalman 1960 | 1960 | Kalman filter 卡爾曼濾波 |
| Winters 1960 | 1960 | Seasonal exponential smoothing 季節指數平滑 |
| Granger 1969 | 1969 | Granger causality 格蘭傑因果 |
| Box 1970 | 1970 | ARIMA methodology（with Jenkins）Box–Jenkins 方法 |
| Dickey 1979 | 1979 | ADF unit-root test 單位根檢驗 |
| Engle 1982 | 1982 | ARCH model 自迴歸條件異方差 |
| Bollerslev 1986 | 1986 | GARCH 廣義 ARCH |
| Hamilton 1989 | 1989 | Regime-switching model 區制轉換 |
| Cleveland 1990 | 1990 | STL decomposition STL 分解 |
| Hyndman 2018 | 2018 | Forecasting principles 預測實務與 ETS |

## 深度總結 Deep Insights Summary

1. **平穩先行** — Stationarity first: 非平穩不處理，
   一切推論皆可疑。
2. **記憶即結構** — Memory is structure: ACF/PACF 與譜
   是過程的指紋。
3. **狀態與觀測分離** — Separate state from observation:
   Kalman 框架統一濾波、平滑與預測。
4. **區間即誠實** — Intervals are honesty:
   覆蓋率校準過的區間才是交付品。
5. **回測如部署** — Backtest as you deploy:
   rolling-origin、防洩漏、比基準。

**自學建議 Study plan**
- 必讀：Hyndman 2018《Forecasting: Principles and Practice》；
  Shumway & Stoffer《Time Series Analysis and Its Applications》。
- 工具：Python（statsmodels、pmdarima、NumPy、Matplotlib，原文建議）。
- 練習：取一條真實序列（用電量或股價），做 STL 分解、ADF 檢驗、
  auto-ARIMA 與 ETS，以 rolling-origin 比較 MASE 與區間覆蓋率。
- 產出：一份含點預測、80%/95% 區間與回測報告的完整預測專案。

---

## 附錄 A：數值算例 Worked Example——AR(1) 的預測與半衰期

設月度序列服從 AR(1)：y_t = 2 + 0.8·y_{t−1} + ε_t，σ=1。
無條件均值 μ=2/(1−0.8)=10，無條件方差 σ²/(1−φ²)=1/0.36≈2.78。
今月 y_t=14（高於均值 4），h 步預測
ŷ_{t+h}=μ+φ^h(y_t−μ)：h=1 得 13.2，h=3 得 12.05，h=6 得 11.05，
衝擊以半衰期 ln(0.5)/ln(0.8)≈3.1 個月消退一半。
預測誤差方差 σ²(1−φ^{2h})/(1−φ²)：h=1 為 1，
h=6 約 2.58，h→∞ 趨近 2.78——區間先擴後穩，
這正是平穩序列與隨機漫步（區間無界擴大）的分界。
若誤估 φ=0.95，半衰期變 13.5 個月，長視野預測嚴重偏高；
參數不確定性在近單位根時主導區間，必須入帳。
EN: AR(1) forecasts revert to the mean with half-life
ln(0.5)/ln(φ); interval width saturates at unconditional variance.

## 附錄 B：實務陷阱清單 Practical Pitfalls

- **隨機切分回測**：自相關使未來洩入訓練，分數虛高；
  一律 rolling-origin。
- **用修訂後數據**：宏觀數據會修訂，用最終版回測
  等於偷看未來；應使用當時可得的 vintage 數據。
- **忽略日曆效應**：工作日數、農曆新年、閏年使月度序列
  假性波動，建模前先做日曆調整。
- **差分過度**：見差分後強負 lag-1 仍繼續差分，
  毀掉水準資訊並放大噪聲。
- **只報點預測**：無區間的預測無法支持庫存與產能決策，
  區間還須回測覆蓋率校準。
- **挑選有利視野**：只報表現最好的預測步長；
  應全視野報告並與季節 naive 基準比較 MASE。
- **突變後不重估**：結構突變後舊參數持續誤導，
  需 CUSUM 監測與滾動窗口重估機制。

## 附錄 C：術語對照 Glossary

| English | 中文 | 一句話定義 |
|---|---|---|
| Stationarity | 平穩性 | 統計性質不隨時間改變 |
| Autocorrelation | 自相關 | 序列與自身落後的相關 |
| Innovation | 新息 | 不可預測的新衝擊 |
| Unit root | 單位根 | 衝擊永久留存的非平穩 |
| Seasonality | 季節性 | 固定週期的重複型態 |
| Prediction interval | 預測區間 | 未來觀測的可能範圍 |
| Backtesting | 回測 | 以歷史模擬部署評估 |
| Structural break | 結構突變 | 生成機制突然改變 |

## 附錄 D：與物理的連結 Links to Physics

時間序列是物理量測的母語：振盪器的衰減對應 AR(2) 的複根、
譜峰對應共振頻率、譜密度即功率譜、Kalman 濾波源於
阿波羅導航的狀態估計、隨機漫步即布朗運動的離散版。
把感測器序列當物理訊號讀——先問生成機制與時間尺度，
再選模型——是本課對物理背景學生的真正要求。
EN: AR(2) complex roots are damped oscillations, spectral
peaks are resonances, and the Kalman filter began in navigation.
