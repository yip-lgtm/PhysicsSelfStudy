# MSDM 6771 — MSc Physics Seminars

> **HKUST MSc Data-Driven Modeling core course | 1 credit | Official 2025–26 title: Data-Driven Modeling Seminars and Tutorials**
> **Deep Study Format · English / 繁體中文**

## 課程身分與內容邊界

HKUST 官方課程目錄將 MSDM 6771 列為 **Data-Driven Modeling Seminars and Tutorials**。這是 MSc in Data-Driven Modeling 的必修課，為期一年，研討會和小組教學安排在兩個常規學期。課程說明指出，活動讓學生接觸數據科學與業界議題，並加強學生與業界專家及教員的溝通。評核方式列為 PP、P 或 F。[1]

課程頁列出的教師為 Ding Pan、Junwei Liu、Tiezheng Qian、Kwok Yee Michael Wong、Yi Wang、Rui Zhang 和 Tian Wen Chen。[1] MSDM 6771 不等於 MSPY 6771；後者是 MSc Physics Seminars and Tutorials。[2] 本文依索引要求保留「MSc Physics Seminars」標題，但以下內容以數據驅動建模學生參與物理／數據科學研討會為學習情境。

官方課程頁沒有列出每場時長、出席次數、報告篇數或個別作業規格。本文的數值例子均為教學練習資料，不構成課程政策或實際研討會結果。[1]

## 可驗證的自學成果

完成本檔案後，學生能把研討會主張拆成問題、方法、資料、推論和結論；能指出每一段推論依賴的假設；能從圖表讀出變數、單位、基線和不確定度；能用 Python 檢查簡單統計量；並能提出一個與證據相關且可回答的問題。

**English.** These outcomes are study objectives derived from the published course purpose. They are not additional HKUST assessment requirements. The focus is evidence-based listening, quantitative interpretation, cross-disciplinary communication, and constructive discussion.

## 問題 1：5 個核心心智模型 (5MM)

### MM1 — 把 talk 還原成證據鏈

研究主張應能拆成「問題 → 方法 → 資料 → 推論 → 結論」。每個箭頭都含有可檢查的假設。例如探測器計數率可寫成 $N_{obs}=\epsilon\Phi t+B$，其中 $\epsilon$ 是效率、$\Phi$ 是通量、$t$ 是曝光時間、$B$ 是背景。只報 $N_{obs}=120$ counts/s，尚不能得出通量；需知道效率校準與背景估計。

**English.** Reconstruct the warrant behind each conclusion. A result is credible when the audience can see how measurement, calibration, model assumptions, and inference connect. Ask which link in the chain is most sensitive to a changed assumption.

### MM2 — 先問估計量和不確定度，再問顯著度

若估計值為 $\hat\theta=2.4$，標準誤為 $0.8$，則標準化比率 $z=\hat\theta/SE=3.0$。此比率本身不說明效應的重要性，也不驗證模型。Greenland 等人 (2016) 指出，$p$ 值須依指定統計模型和分析假設解讀；它不是虛無假設為真的機率。[5]

**English.** Ask for the effect size and uncertainty before interpreting a threshold. A small $p$ value does not identify which assumption may have failed, and statistical significance is not a measure of practical importance. [5]

### MM3 — 分數必須配上基線與測試設計

若基線 RMSE 是 0.20，新模型 RMSE 是 0.16，相對改善為 $(0.20-0.16)/0.20=20\%$。但這只描述選定測試集上的分數。要追問切分是否按時間、個體或儀器批次進行，並確認兩模型使用相同調參預算。資料洩漏會令測試分數偏樂觀。

**English.** A score is interpretable only relative to a baseline, split, and target population. Ask whether the held-out set resembles the intended deployment setting. A random split may test interpolation rather than transfer to a new instrument or time period.

### MM4 — 誤差有來源，計算會傳播誤差

對 $y=f(x)$，小誤差近似下有 $\sigma_y^2\approx[f'(x)]^2\sigma_x^2$。若 $y=ax$，則 $\sigma_y=|a|\sigma_x$。例如 $a=2.0$ m/s²，$x=1.50\pm0.05$ m，得 $y=3.00\pm0.10$ m²/s²。這只傳播 $x$ 的誤差；$a$ 的校準誤差與模型偏差仍須另計。

**English.** Identify whether uncertainty bars include measurement noise, calibration, sampling variability, or model inadequacy. Error propagation through a calculation does not automatically account for systematic bias.

### MM5 — 問答是研究回饋的一部分

Corwin、Prunuske 與 Seidel (2018) 將科學報告目標整理為學習、包容與回饋，並指出傳統問答容易由少數人主導。[3] 先重述主張，再指出關心的假設，最後提出單一可回答問題，可令提問既尊重講者又檢驗證據。Merton (1973) 對科學共同體規範的討論，亦把公開檢視視為知識活動的一部分。[4]

**English.** A seminar is a two-way feedback process. The audience tests clarity and inference; the speaker learns which assumptions need explanation or additional checks. Critique a claim or method, not a person.

## 問題 2：3 個根本分歧 (3DG)

### DG1 — 用門檻分類，還是完整報告估計值？

**Position A.** 預先指定的檢定和決策門檻能提供一致程序，尤其在研究設計明確時。門檻的價值是規則透明，而不是讓一個數字自行裁定真理。

**Position B.** 只報「顯著／不顯著」會遺失效果大小和精確度。Greenland 等人 (2016) 強調，不應將統計檢定作為推論的唯一依據。[5]

**Core tension.** 一致性與資訊保留如何平衡？可問講者：「效應量與區間是多少？分析計畫何時訂定？合理替代模型會否改變結論？」

### DG2 — 先鋪陳方法，還是先亮主要結果？

**Position A.** 先說研究問題、物理圖像和測量設計，讓跨領域聽眾理解結果的意義及適用範圍。

**Position B.** 先報主要發現可讓熟悉領域的聽眾快速看見新意，再補證據鏈。若圖軸或不確定度不明，這種安排可能造成誇大印象。

**Core tension.** 敘事效率和可檢驗性各有用途。Corwin 等人 (2018) 建議依目標和聽眾設計演講。[3] 聽者可自問：「未聽背景前，我能否正確描述圖中的比較？」

### DG3 — 物理先驗模型，還是通用資料模型？

**Position A.** 將對稱性、守恆律或邊界條件納入模型，可限制假設空間，提升樣本效率和可解釋性。若先驗物理結構不正確，模型也可能系統性偏差。

**Position B.** 通用模型有機會發現研究者未預期的模式，也較容易跨資料重用。有限資料下，它可能利用混淆變數，外推結果亦不必遵守物理約束。

**Core tension.** 歸納偏置和探索彈性如何比較？與其抽象地問哪派較佳，不如要求同資料切分的消融結果、守恆量殘差和外推測試。

## 問題 3：10 個深度問題 (10Q)

### Q1 — 聽到「準確度提高」先問什麼？

先確認指標定義、資料切分、基線和測試集數量。分類資料不平衡時，accuracy 可能被多數類主導；應同時查看混淆矩陣或符合任務的其他指標。再問改善是否在獨立資料上成立。單次測試分數不能證明可泛化。

**English.** Ask which metric, split, baseline, and test sample size were used. Then ask whether the gain survives an independent dataset or grouped split. The claim becomes meaningful only after its measurement is specified.

### Q2 — $3\sigma$ excess 等於發現嗎？

不等於。先釐清檢定統計量、背景模型、系統誤差和分析選擇是否事前指定。若掃描很多區間，局部顯著度不等同全域顯著度。詢問搜尋空間、試驗因子處理和獨立驗證計畫。$p$ 值應連同生成模型和分析流程理解。[5]

**English.** A $3\sigma$ local excess is evidence relative to a model, not automatically a discovery. Ask about the search procedure, systematic uncertainty, and independent confirmation.

### Q3 — 如何以中性方式追問資料洩漏？

先描述可能的資訊路徑，例如同一受試者的觀測同時出現在訓練集和測試集。再問切分單位是個體、儀器批次還是時間。可建議以群組切分重跑並比較分數。如此針對分析流程，而非指控研究者。

**English.** Name the suspected path by which test information could enter training. Ask how the split was defined and whether a grouped or chronological holdout changes the result.

### Q4 — 為什麼誤差棒必須命名？

標準差描述觀測散布；標準誤描述估計量的抽樣精確度；信賴區間依賴特定程序和假設。三者不同。追問誤差棒代表什麼、樣本量多少、是否含系統誤差，才可解讀兩組差距。

**English.** Standard deviation, standard error, and confidence interval answer different questions. Ask for the definition, sample size, and inclusion of systematic terms.

### Q5 — 何時能由相關性主張因果？

單有相關通常不足以識別因果效應。講者需交代干預或自然實驗、時間順序、混淆控制和識別假設。隨機化也須檢查依從性與外部效度。可問：「哪個替代因果圖也能產生這個關聯？」

**English.** Ask what design identifies the causal contrast and which assumptions support it. Predictive fit by itself does not show that intervening on an input changes the outcome.

### Q6 — 物理限制真的改善神經網路嗎？

需要與無限制基線比較，且保持資料切分、調參預算及計算資源相同。檢查守恆量殘差、外推區域誤差和消融結果。若只報訓練損失下降，不能證明獨立預測改善。

**English.** Request a controlled ablation and diagnostics tied to the claimed law. Compare held-out prediction and physical residuals, not only training loss.

### Q7 — 兩項實驗互相矛盾，從哪裡開始？

先把數值轉成相同物理量、單位、能區或樣本母體，再比較校準、選取條件和共同系統誤差。獨立近似高斯時可算 $z=(x_1-x_2)/\sqrt{\sigma_1^2+\sigma_2^2}$。若共享校準，須納入共變異數。

**English.** Put estimates on the same scale and compare uncertainty and shared systematics. State the independence assumption before combining errors.

### Q8 — 如何觀察演講是否照顧多元背景？

檢查術語是否定義、圖軸是否解釋、核心訊息是否清楚，以及問答是否容納澄清問題。Corwin 等人 (2018) 把學習、包容和回饋列為科學報告的設計目標。[3]

**English.** Look for signposting, legible figures, defined terms, and a Q&A format that welcomes clarification. Inclusion can be assessed through design and interaction.

### Q9 — 「可重現」究竟指什麼？

可能指重跑同一程式、用新樣本複製結果，或由不同分析者得到相同推論。先界定是哪一種，再確認資料、程式、執行環境、隨機種子和分析決策是否記錄。Goodman、Fanelli 與 Ioannidis (2016) 指出重現性術語有不同定義。[6]

**English.** Define the target as computational reproducibility, replication with new data, or inferential reproducibility. Then ask which materials and decisions are available to support it. [6]

### Q10 — 如何把研討會轉成下一步？

寫下一個連結自身研究的問題，指定一項可完成的行動，例如重讀方法、在公開資料上測試基線，或確認邊界條件。寫清楚來源和驗證標準。收集名片或術語並不等同研究計畫。

**English.** Turn interest into a bounded action with a source, a test, and a completion condition. A useful next step could be a replication, method comparison, or precise technical question.

## 五個深度探討 (5DD)

### Deep Dive 1 — 觀測、模型與解釋要分層

**中文。** 聽到「新模型證明材料發生相變」，可分三層記錄：直接觀測量、把觀測連到相變的模型、以及對機制的解釋。若只看到電阻下降，仍需排除接觸電阻或其他相。這種分層讓提問聚焦在哪項額外觀測能區分替代理論。

**English.** Separate observation, measurement model, and mechanistic interpretation. A resistivity drop is an observation; identifying a phase transition requires a model and competing explanations. Ask which additional observable would discriminate between them.

### Deep Dive 2 — 多重比較和選擇效應

**中文。** 若在許多頻率或時間窗尋找峰值，最顯眼的局部結果會受搜尋程序影響。不可用猜測的檢定數量乘上一個簡單修正，假裝完成全域推論。應問搜尋範圍如何定義、是否用模擬估算全域虛警率、分析流程是否事前固定。依觀察到的 $p$ 值挑選報告結果會扭曲解讀。[5]

**English.** The search process is part of the statistical model. Ask how many hypotheses and analysis choices were explored and how global error was calibrated. Simulation or a preregistered design may be more informative than an improvised correction.

### Deep Dive 3 — 驗證切分應反映使用情境

**中文。** 物理資料常有群聚、時間相關或儀器批次效應。隨機切分可能讓訓練和測試共享背景。若目標是預測下一次實驗，時間切分較合適；若目標是新儀器，應保留完整儀器批次作測試。未說明使用情境時，「泛化」沒有明確定義。

**English.** A validation split should imitate intended use. Random splitting tests interpolation among similar observations; holding out a run or instrument tests transfer. State the independence unit and deployment target before comparing model scores.

### Deep Dive 4 — 圖表要讓主張可檢驗

**中文。** 讀者應能辨認座標軸、單位、尺度、樣本數、誤差定義及比較條件。對數軸或截斷縱軸應說明。問答可請講者指出最支持結論的資料區域，以及不確定度最大的區域。這有助辨認差異是否主要由視覺尺度放大。

**English.** A figure should expose the comparison, not decorate the claim. Read axes, units, scale, sample count, and uncertainty before interpreting a trend. Ask which region is diagnostic and which is least constrained.

### Deep Dive 5 — 尊重提問仍可提出尖銳檢驗

**中文。** 先用一句話重述主張，再指出關心的假設，最後只問一個可回答問題。例如：「我理解此結果依賴週期邊界條件；若改成開放邊界，您預期哪個觀測量最先改變？」這比連問數題更可能得到可檢查的回覆。科學報告設計能改善回饋品質。[3]

**English.** Respectful wording does not weaken a technical challenge. Restate the claim, name the assumption, and ask one answerable question. The speaker can then respond to evidence rather than defend their intentions.

## 問題 4：10 個 worked solutions (10SL)

所有數值均為教學用練習資料，不代表 HKUST 課程規則或實際演講結果。每段程式可獨立以 `python3` 執行，只使用標準函式庫。

### 1. Solution — 標準化估計

1. 計算標準化估計並限定其解釋。
2. 先確認標準誤與估計值屬同一參數及同一模型。
3. 再說明標準化結果不能替代模型檢查。

**Prompt.** 偏差估計 $2.4$、標準誤 $0.8$，計算 $z$ 並解釋限制。

**Worked answer.** $z=2.4/0.8=3.0$。這不自動代表發現；還要檢查抽樣分布、模型和分析選擇。

```python
estimate, se = 2.4, 0.8
print(f"z = {estimate / se:.1f}")
```

### 2. Solution — RMSE 相對改善

2. 比較新模型與基線 RMSE。
4. 確認 RMSE 以相同目標變數單位計算。
5. 把相對改善限定於本次測試切分。

**Prompt.** 基線 RMSE 0.20，新模型 0.16，計算相對改善。

**Worked answer.** $(0.20-0.16)/0.20=20\%$。結論只適用指定測試資料；公平比較要固定切分和調參預算。

```python
baseline, model = 0.20, 0.16
print(f"improvement = {(baseline-model)/baseline:.0%}")
```

### 3. Solution — 均值標準誤

3. 計算樣本平均的標準誤。
6. 確認 n 指互相獨立的觀測次數。
7. 若有群聚或序列相關，改用相應標準誤。

**Prompt.** 25 次獨立量測的樣本標準差為 2.0，求標準誤。

**Worked answer.** $SE=s/\sqrt n=2/5=0.4$。若觀測有時間相關，獨立假設不成立，需採相應模型。

```python
import math
s, n = 2.0, 25
print(f"SE = {s/math.sqrt(n):.2f}")
```

### 4. Solution — 獨立估計的差

4. 合併獨立估計的不確定度。
8. 先確認兩估計的單位和目標參數一致。
9. 只在獨立近似下使用平方和合併誤差。

**Prompt.** $4.2\pm0.3$ 與 $3.6\pm0.4$，計算差值的標準化量。

**Worked answer.** 差值 $0.6$，合併標準誤 $0.5$，所以 $z=1.2$。若兩估計共享校準，須加入共變異數。

```python
import math
x1,s1,x2,s2 = 4.2,0.3,3.6,0.4
print((x1-x2)/math.sqrt(s1**2+s2**2))
```

### 5. Solution — 線性校準

5. 由校準資料求斜率和截距。
10. 先計算各資料點相對平均值的離差。
11. 將斜率與截距代回三個校準點驗算。

**Prompt.** 校準點 $(0,1),(1,3),(2,5)$，求 $y=ax+b$。

**Worked answer.** 點落在 $y=2x+1$，斜率為 2、截距為 1。實際校準還需估計量測誤差與模型偏差。

```python
x,y=[0,1,2],[1,3,5]
xm,ym=sum(x)/3,sum(y)/3
a=sum((u-xm)*(v-ym) for u,v in zip(x,y))/sum((u-xm)**2 for u in x)
print(a,ym-a*xm)
```

### 6. Solution — 比例誤差傳播

6. 傳播比例計算中的量測誤差。
12. 檢查乘數 a 的量綱和正負號。
13. 將 a 自身的不確定度列為另一個誤差來源。

**Prompt.** $x=1.50\pm0.05$ m，$y=2.0x$，求 $y$ 和 $x$ 傳入的誤差。

**Worked answer.** $y=3.00$ m，$\sigma_y=0.10$ m。比例因子的校準誤差尚未納入。

```python
x,sx,a=1.50,0.05,2.0
print(f"y={a*x:.2f} m; sigma={abs(a)*sx:.2f} m")
```

### 7. Solution — 樣本標準差與標準誤

7. 區分樣本標準差與均值標準誤。
14. 用 n−1 作樣本變異數的分母。
15. 均值標準誤再除以樣本數平方根。

**Prompt.** 數據 $[2,4,6]$，求平均、樣本標準差和均值標準誤。

**Worked answer.** 平均 4，樣本標準差 2，標準誤約 1.155。報告需說明誤差棒是哪一種。

```python
import math
x=[2.,4.,6.]; m=sum(x)/len(x)
s=math.sqrt(sum((v-m)**2 for v in x)/(len(x)-1))
print(m,s,s/math.sqrt(len(x)))
```

### 8. Solution — 基率與陽性預測值

8. 用 Bayes 定理計算陽性預測值。
16. 先列出陽性事件的先驗機率。
17. 再分別計算真陽性和假陽性的聯合機率。

**Prompt.** 假設先驗率 1%、靈敏度 90%、特異度 95%，求陽性後機率。

**Worked answer.** $0.9(0.01)/[0.9(0.01)+0.05(0.99)]\approx15.38\%$。這是教學假設，非實際物理實驗資料。

```python
p,sens,spec=0.01,0.90,0.95
post=sens*p/(sens*p+(1-spec)*(1-p))
print(f"P(H|+) = {post:.2%}")
```

### 9. Solution — 殘差均方根

9. 由殘差求均方根誤差。
18. 逐筆計算觀測值與預測值的殘差。
19. 先平方再平均，最後取平方根。

**Prompt.** 觀測 $[1.0,2.1,2.9]$，預測 $[1.2,1.9,3.1]$，求 RMSE。

**Worked answer.** 殘差為 $[-0.2,0.2,-0.2]$，RMSE 為 0.20。應再檢查殘差是否有結構。

```python
import math
obs,pred=[1.,2.1,2.9],[1.2,1.9,3.1]
r=math.sqrt(sum((a-b)**2 for a,b in zip(obs,pred))/len(obs))
print(f"RMSE={r:.2f}")
```

### 10. Solution — 小樣本模型比較

10. 以小樣本比較兩模型平均誤差。
20. 確認兩模型在相同觀測上配對比較。
21. 另以更多獨立測試資料估計差異的不確定度。

**Prompt.** A 誤差 $[0.10,0.20,0.30]$，B 誤差 $[0.20,0.25,0.35]$，計算平均差。

**Worked answer.** A 平均 0.20，B 約 0.267，B 高約 0.067。三筆資料不足以推論普遍優越，也未量化抽樣不確定性。

```python
A,B=[.10,.20,.30],[.20,.25,.35]
ma,mb=sum(A)/len(A),sum(B)/len(B)
print(f"A={ma:.3f}, B={mb:.3f}, B-A={mb-ma:.3f}")
```

## 問題 5：五個課程專屬 Mermaid 圖 (5MR)

### 圖 1 — 研討會主張的證據路徑

```mermaid
graph TD
    A[研究問題] --> B[測量量與 SI 單位]
    B --> C[樣本與資料]
    C --> D[模型假設]
    D --> E[估計量與不確定度]
    E --> F[物理解釋]
    F --> G[後續可檢驗測試]
    D --> H[替代模型檢查]
    H --> E
```

### 圖 2 — 從聽講到提問的分析流程

```mermaid
flowchart LR
    A[記下主張] --> B[定位圖表與單位]
    B --> C{假設清楚嗎}
    C -->|否| D[詢問模型或校準]
    C -->|是| E{誤差來源清楚嗎}
    E -->|否| F[詢問不確定度]
    E -->|是| G[整理一個可回答問題]
    D --> G
    F --> G
    G --> H[記錄答覆與下一步]
```

### 圖 3 — 學生參與研討會的狀態轉換

```mermaid
stateDiagram-v2
    [*] --> 預習
    預習 --> 聆聽: 帶入研究問題
    聆聽 --> 記錄: 主張和證據
    記錄 --> 提問準備: 核對單位與假設
    提問準備 --> 討論: 提出一個問題
    討論 --> 反思: 整理回饋
    聆聽 --> 反思: 記錄未解問題
    反思 --> 後續測試: 寫下驗證步驟
    後續測試 --> [*]
```

### 圖 4 — 跨領域研討會的角色與責任

```mermaid
classDiagram
    class Speaker {
      +state_claim()
      +show_method()
      +report_uncertainty()
    }
    class PhysicsAudience {
      +check_units()
      +check_conservation()
      +ask_boundary_question()
    }
    class DataAudience {
      +check_split()
      +check_baseline()
      +check_metric()
    }
    class Chair {
      +manage_time()
      +invite_clarification()
    }
    Speaker --> PhysicsAudience : explains physical model
    Speaker --> DataAudience : shares analysis
    PhysicsAudience --> Speaker : tests physical inference
    DataAudience --> Speaker : tests predictive claim
    Chair --> Speaker : allocates response time
```

### 圖 5 — 問答中的證據互動

```mermaid
sequenceDiagram
    participant S as Speaker
    participant A as Audience
    participant C as Chair
    S->>A: State question, units, and dataset
    S->>A: Show model and uncertainty
    A->>A: Compare claim with evidence
    A->>C: Request clarification
    C->>S: Invite a concise response
    S->>A: Explain assumption or limitation
    A->>S: Ask a testable follow-up
    S->>A: Identify next measurement or analysis
```

## References

[1]: https://researchportal.hkust.edu.hk/en/courses/2025-26-fall-msdm6771-data-driven-modeling-seminars-and-tutorials/ "HKUST 2025–26 Fall MSDM 6771 course description"
[2]: https://researchportal.hkust.edu.hk/en/courses/2025-26-fall-mspy6771-msc-physics-seminars-and-tutorials/ "HKUST 2025–26 Fall MSPY 6771 course description"
[3]: https://pmc.ncbi.nlm.nih.gov/articles/PMC6007782/ "Corwin, Prunuske, and Seidel, Scientific Presenting, 2018"
[4]: https://press.uchicago.edu/ucp/books/book/chicago/S/bo28451078.html "Merton, The Sociology of Science, 1973"
[5]: https://pmc.ncbi.nlm.nih.gov/articles/PMC4877414/ "Greenland et al., Statistical Tests, P Values, Confidence Intervals, and Power, 2016"
[6]: https://pmc.ncbi.nlm.nih.gov/articles/PMC4815467/ "Goodman, Fanelli, and Ioannidis, What Does Research Reproducibility Mean, 2016"
[7]: https://msdm.hkust.edu.hk/curriculum "HKUST MSc Data-Driven Modeling curriculum"
