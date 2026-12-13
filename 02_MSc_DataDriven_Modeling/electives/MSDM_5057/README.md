# MSDM — Business Literacy
# 數據驅動建模碩士 — 商業素養

> HKUST MSDM_5057 | introductory level, no prerequisites beyond high-school physics
> 香港科技大學 MSDM_5057 | 入門級，無先修要求
> Bilingual study file · 中英對照深度自學檔案

本課俾數據與建模背景的學生補上商業語言：財務（finance）講錢的時間價值，
市場營銷（marketing）講顧客點解買，策略（strategy）講企業點樣長期贏。
識建模唔識商業，模型就答唔中決策者真正問的問題。
This course gives data and modelling students the language of business:
finance prices time, marketing explains why customers buy, and strategy
explains how firms win durably. Modelling without business literacy
answers questions no decision-maker asked.

---

## 核心心智模型 Core Mental Models

### 模型 1：金錢有時間價值 Money has a time value

- 今日一元值過明日一元，因為今日的錢可投資生息。
- 折現（discounting）把未來現金流換算成現值，先可比較。
- 折現率反映機會成本同風險，唔係隨意揀的數字。
- Sharpe 1964 的資本資產定價模型把風險同預期回報掛鉤。
- 中文要點：所有財務決策本質係跨時間交換。
- English point: every finance decision is an exchange across time.
- 失敗模式：比較名義金額，忽略到賬時間同風險。

### 模型 2：會計係企業的量測系統 Accounting is a measurement system

- 損益表量度一段期間的表現，資產負債表量度某一刻的狀態。
- 現金流量表追蹤真金白銀，同利潤可以背道而馳。
- 利潤係意見，現金係事實：應計制含估計，現金唔講大話。
- Drucker 1954 強調量測先於管理，無數字無管理。
- 中文要點：三張表互相制衡，單睇一張必被誤導。
- English point: the three statements check each other; read all three.
- 建模連結：財務比率就係企業的特徵工程。

### 模型 3：顧客價值先於產品 Customer value before product

- 顧客買的係問題的解決，唔係功能清單。
- Kotler 1967《Marketing Management》奠定現代營銷框架。
- 市場細分（segmentation）承認唔同顧客要唔同價值主張。
- 定位（positioning）係喺顧客心智中佔一個清晰位置。
- 中文要點：營銷係創造需求理解，唔係推銷庫存。
- English point: marketing creates understanding of demand, not push.
- 失敗模式：功能堆疊，價值主張講唔清一句。

### 模型 4：競爭優勢來自結構 Advantage comes from structure

- Porter 1980 五力模型分析行業盈利能力的結構來源。
- Porter 1985 價值鏈拆解企業邊啲活動創造差異或成本優勢。
- 優勢要可持續，必須難模仿：品牌、網絡、規模、轉換成本。
- Christensen 1997 指出顛覆往往來自低端或新市場切入。
- 中文要點：策略係選擇唔做咩，同選擇做咩同等重要。
- English point: strategy is choosing what not to do.
- 失敗模式：乜客都接、乜功能都做，資源攤薄無優勢。

### 模型 5：單位經濟學決定生死 Unit economics decide survival

- 每個顧客賺幾多、獲取成本幾多，決定商業模式成立與否。
- 顧客終身價值 CLV 必須大過獲客成本 CAC，先有增長意義。
- 邊際貢獻覆蓋固定成本的銷量點，叫損益平衡點。
- 增長唔能修復負單位經濟學，只會放大虧損。
- 中文要點：先證明一單賺錢，再談規模。
- English point: prove one sale profitable before chasing scale.
- 建模連結：CLV 同流失率模型係數據科學的主場。

---

## 形式模型 Formal Models

淨現值 Net present value（投資決策核心）：

$$NPV = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

$CF_t$ 係第 $t$ 期現金流，$r$ 係折現率。$NPV>0$ 即創造價值。
內部回報率 IRR 係令 $NPV=0$ 的 $r$，同資金成本比較。

資本資產定價模型 CAPM（Sharpe 1964）：

$$E[R_i] = R_f + \beta_i \big(E[R_m] - R_f\big)$$

$\beta_i$ 量度資產對市場的敏感度，系統性風險先有補償。

加權平均資本成本 WACC：

$$WACC = \frac{E}{V}R_e + \frac{D}{V}R_d(1-\tau)$$

股權同債務成本按市值權重混合，$\tau$ 係稅率，利息可扣稅。
Modigliani 1958 定理指出，完美市場下資本結構唔影響企業價值。

損益平衡銷量 Break-even quantity：

$$Q^* = \frac{F}{P - v}$$

$F$ 固定成本，$P$ 售價，$v$ 單位變動成本。分母係單位邊際貢獻。

需求價格彈性 Price elasticity of demand：

$$\varepsilon = \frac{\Delta Q / Q}{\Delta P / P}$$

$|\varepsilon|>1$ 彈性需求，減價增收入；反之加價增收入。

顧客終身價值 Customer lifetime value（簡化版）：

$$CLV = \frac{m \cdot r_{\text{ret}}}{1 + d - r_{\text{ret}}} - CAC$$

$m$ 係每期邊際利潤，$r_{\text{ret}}$ 留存率，$d$ 折現率。
留存率微升，CLV 大幅上升，係訂閱生意的數學核心。

---

## 根本分歧 Fundamental Tensions

### 分歧 1：股東價值 vs 持份者價值 Shareholder vs stakeholder value

- 股東派：企業目標係最大化長期股東回報，指標清晰。
- 持份者派：員工、顧客、社會同股東同等重要。
- 支持股東派：單一目標先可問責，多目標等於無目標。
- 支持持份者派：忽視社會成本的利潤不可持續，監管終會找數。
- 折衷實務：以長期股東價值為綱，外部性內部化入成本。
- 中文要點：分歧在時間尺度，短期股價同長期價值唔同。
- English point: the dispute is largely about time horizon.

### 分歧 2：增長 vs 盈利 Growth versus profitability

- 增長派：先佔市場，規模效應同網絡效應後到。
- 盈利派：無盈利增長係燒錢買收入，資本市場轉向即死。
- 支持增長：贏家通吃市場，第二名價值近零。
- 支持盈利：單位經濟學未通，增長只放大虧損。
- 判準：CLV/CAC 比值同回本期，唔係收入增速本身。
- 中文要點：增長係手段，價值創造先係目的。
- English point: growth is a means; value creation is the end.

### 分歧 3：計劃 vs 適應 Planning versus adaptation

- 計劃派：Ansoff 1957 的增長矩陣主張系統化戰略規劃。
- 適應派：環境不確定，策略係不斷試錯的湧現過程。
- Christensen 1997 顯示好公司因聽主流顧客而錯失顛覆。
- 支持計劃：資本密集行業唔規劃即浪費。
- 支持適應：科技行業計劃半年即過期。
- 折衷：方向規劃、路徑適應，季度覆盤修正。
- 中文要點：計劃係假設，要用數據更新。
- English point: a plan is a hypothesis to update with data.

---

## 深度理解 10 問 Ten Deep-Understanding Questions

1. 為何 NPV 優於 IRR 做投資判準？多重 IRR 幾時出現？
2. 利潤同現金流點解可以長期背離？邊啲行業最明顯？
3. $\beta$ 量度咩風險？點解非系統性風險無補償？
4. 市場細分同定位如何影響定價權？
5. 五力模型如何解釋航空業長期低利、軟件業長期高利？
6. 顛覆式創新點解令在位者理性地選擇唔跟進？
7. CLV/CAC 比值幾多先健康？回本期點解同等重要？
8. 彈性估計如何用於定價實驗設計？
9. 債務融資點解平過股權，又點解唔能無限加槓桿？
10. 數據模型如何嵌入預算同績效管理，而非只做報告？

---

## Deep Dive 1：財務報表 Financial Statements

三張表 Three statements：

| Statement 報表 | Question 回答問題 | Key line 關鍵行 |
|---|---|---|
| Income 損益表 | 賺唔賺錢 | Net income 淨利 |
| Balance sheet 資產負債表 | 有咩、欠咩 | Equity 股東權益 |
| Cash flow 現金流量表 | 現金去邊 | Operating CF 營運現金流 |

- 會計恆等式：資產 = 負債 + 股東權益，永遠平衡。
- 應計制：收入喺賺取時確認，唔係收錢時。
- 折舊把資本開支攤入多年損益，現金早已付出。
- 關鍵比率：毛利率、淨利率、ROE、流動比率、負債權益比。
- 杜邦分解：ROE = 淨利率 × 資產周轉率 × 財務槓桿。
- 紅旗：利潤升但營運現金流跌，應收賬急增。

```mermaid
graph TD
    A[Revenue 收入] --> B[Gross profit 毛利]
    B --> C[Operating profit 營運利潤]
    C --> D[Net income 淨利]
    D --> E[Retained earnings 留存收益]
    E --> F[Equity 股東權益]
    G[Cash flow 現金流] --> H[Cash balance 現金結餘]
    H --> I[Assets 資產]
    F --> I
```

---

## Deep Dive 2：投資與融資 Investment and Financing

- 資本預算：NPV、IRR、回本期三工具，NPV 為主判準。
- 資金成本：WACC 係投資門檻回報率 hurdle rate。
- 融資選擇：債務平但有破產成本，股權貴但無強制還款。
- Modigliani 1958：無稅無摩擦時資本結構無關；現實中稅盾
  同破產成本拉鋸出最優槓桿。
- 股息 vs 回購：兩者都係回報股東，稅務同訊號效應不同。
- 風險管理：分散投資消除非系統性風險，$\beta$ 決定補償。

```mermaid
graph TD
    A[Project 項目] --> B[Forecast cash flows 預測現金流]
    B --> C[Discount at WACC 以資金成本折現]
    C --> D{NPV positive 淨現值正?}
    D -->|Yes 是| E[Invest 投資]
    D -->|No 否| F[Reject or redesign 否決或重設計]
    E --> G[Monitor actuals 追蹤實際]
    G --> B
```

- 敏感度分析：折現率同終值假設最影響 NPV，要做情境測試。
- 終值常佔 NPV 大半，增長率假設必須保守交代。

---

## Deep Dive 3：市場營銷 Marketing Fundamentals

- STP：細分 Segmentation、目標 Targeting、定位 Positioning。
- 4P：產品 Product、價格 Price、渠道 Place、推廣 Promotion。
- Kotler 1967 框架至今仍係營銷課程骨幹。
- 品牌係降低顧客決策成本的信任資產，可量化為溢價。
- 漏斗思維：認知 → 考慮 → 購買 → 留存 → 推薦。
- 數字營銷令每步可量度：CAC、轉化率、留存曲線。
- 定價係最被低估的利潤槓桿：價格升 1% 利潤升幅遠超銷量升 1%。

```mermaid
graph LR
    A[Awareness 認知] --> B[Consideration 考慮]
    B --> C[Purchase 購買]
    C --> D[Retention 留存]
    D --> E[Advocacy 推薦]
    E --> A
```

- A/B 測試把營銷主張變成可驗證假設，係建模者的切入點。
- 彈性估計要控制混雜因素，唔好把季節性當價格效應。

---

## Deep Dive 4：策略分析 Strategy Analysis

Porter 1980 五力 Five forces：

- 現有競爭者 rivalry：行業集中度、增長率、退出壁壘。
- 新進入者威脅：規模經濟、品牌、渠道、法規壁壘。
- 替代品威脅：性價比替代方案，如視像會議替代商務旅行。
- 買方議價力：買方集中、轉換成本低則壓價。
- 供方議價力：供應商集中、投入品獨特則抬價。

價值鏈與定位 Value chain and positioning：

- Porter 1985：活動分為主要與支援，優勢源於活動配置。
- 三種通用策略：成本領先、差異化、聚焦，忌夾在中間。
- Ansoff 1957 矩陣：市場滲透、產品開發、市場開發、多元化，
  風險依次上升。
- Christensen 1997：顛覆者由低端切入，沿性能軌跡上攻。

```mermaid
graph TD
    A[Industry profit pool 行業利潤池] --> B[Rivalry 競爭強度]
    A --> C[Entrants 新進入者]
    A --> D[Substitutes 替代品]
    A --> E[Buyer power 買方力量]
    A --> F[Supplier power 供方力量]
    B --> G[Firm strategy 企業策略]
    C --> G
    D --> G
    E --> G
    F --> G
```

---

## Deep Dive 5：單位經濟學與數據決策 Unit Economics and Data

- 核心指標：CAC、CLV、回本期、毛利率、流失率 churn。
- 健康訂閱生意經驗法則：CLV/CAC 大於 3，回本期少於 12 個月。
- 留存曲線形狀決定 CLV：指數衰減定趨平，估值差天共地。
- 同期群分析 cohort analysis 分開新舊顧客行為，避免平均誤導。
- 預算管理：預測、實際、差異分析三步循環。
- 績效指標要防博弈：指標變目標即失效，係 Goodhart 定律。
- 數據團隊價值：把模型輸出接上決策同損益，唔止出報告。

```mermaid
graph TD
    A[Acquire customer 獲客] --> B[CAC 獲客成本]
    B --> C[Serve and retain 服務與留存]
    C --> D[Margin per period 每期邊際利潤]
    D --> E[CLV 終身價值]
    E --> F{CLV over CAC 健康?}
    F -->|Yes 是| G[Scale up 擴大投入]
    F -->|No 否| H[Fix retention or pricing 修留存或定價]
    H --> C
```

損益平衡圖的數據讀法 Reading break-even：

$$Profit(Q) = (P - v)Q - F$$

斜率係單位邊際貢獻，截距係固定成本；斜率太細，
銷量要天文數字先平衡，模式本身有問題。

---

## 詳解 1：NPV 優於 IRR Why NPV Beats IRR

- NPV 直接量度價值增量，單位係錢，可加總比較。
- IRR 係比率，細項目高 IRR 可能創造更少總價值。
- 現金流多次變號時 IRR 可有多個解甚至無解。
- 再投資假設：IRR 假設中途現金以 IRR 再投資，常不現實。
- 互斥項目規模不同時，兩判準可給相反結論，以 NPV 為準。
- 中文要點：決策目標係價值金額，唔係百分比。
- English point: the goal is value in currency, not a percentage.

## 詳解 2：利潤與現金 Profit versus Cash

- 賒銷確認收入未收錢，利潤升、現金唔升。
- 折舊減利潤唔減現金；資本開支減現金唔即時減利潤。
- 存貨積壓食現金，損益表未必即時反映。
- 高增長公司常利潤正但現金負，營運資金隨規模膨脹。
- 判讀法：營運現金流長期低於淨利，質素存疑。
- 中文要點：破產死於無現金，唔係無利潤。
- English point: firms die from no cash, not from no profit.

## 詳解 3：Beta 與系統性風險 Beta and Systematic Risk

- $\beta$ 量度資產回報對市場回報的敏感度。
- 非系統性風險可分散消除，市場唔會為可消除風險付費。
- 系統性風險影響全市場，無法分散，故有風險溢價。
- $\beta$ 大於 1 放大市場波動，細於 1 起緩衝作用。
- 估計 $\beta$ 用回歸，窗口選擇影響結果，要交代。
- 中文要點：回報補償的是不可分散的風險。
- English point: only undiversifiable risk earns a premium.

## 詳解 4：細分、定位與定價權 Segmentation and Pricing Power

- 細分令企業對唔同支付意願顧客提供唔同版本同價格。
- 清晰定位降低比價壓力，差異化支持溢價。
- 無定位產品被迫價格競爭，毛利被五力擠壓。
- 版本設計要防套利：平版唔能完全替代貴版。
- 中文要點：定價權來自被感知的獨特價值。
- English point: pricing power comes from perceived unique value.
- 數據應用：用聚類做細分，用實驗驗證支付意願。

## 詳解 5：五力解釋行業盈利 Five Forces in Action

- 航空業：競爭激烈、買方比價易、替代品多、固定成本高。
- 軟件業：邊際成本近零、轉換成本高、網絡效應強。
- 結構決定利潤池大小，管理質素決定分到幾多。
- 策略選擇行業同定位，唔好只諗執行效率。
- 中文要點：先選戰場，再談打法。
- English point: choose the battlefield before the tactics.
- Porter 1980 框架至今仍係行業分析起點。

## 詳解 6：顛覆的理性陷阱 The Innovator's Dilemma

- Christensen 1997：好公司聽主流顧客，拒絕低毛利新市場。
- 顛覆產品初期性能差、毛利低，理性評估下應放棄。
- 但性能軌跡上升，最終滿足主流需求並以低成本勝出。
- 解法：獨立單位經營顛覆業務，唔受主流指標綁架。
- 中文要點：失敗源於做對所有傳統正確的事。
- English point: failure came from doing everything traditionally right.
- 數據警號：低端市場增長率同性能改善率。

## 詳解 7：CLV/CAC 與回本期 CLV, CAC and Payback

- CLV/CAC 大於 3 係經驗健康線，細於 1 即每客虧損。
- 回本期量度現金回收速度，決定增長所需融資量。
- 比值好但回本慢，現金流仍可斷裂。
- CAC 要計全成本：廣告、銷售薪酬、工具攤分。
- CLV 要用邊際利潤唔係收入，否則高估。
- 中文要點：比值看價值，回本看生存。
- English point: the ratio measures value; payback measures survival.

## 詳解 8：彈性與定價實驗 Elasticity Experiments

- 隨機價格實驗直接估計因果彈性，優於觀察數據回歸。
- 分組要防顧客察覺差別定價引發公平爭議。
- 彈性隨時間變：短期剛性，長期顧客找到替代品變彈性。
- 交叉彈性量度產品間替代或互補關係。
- 定價決策比較邊際收入同邊際成本，唔係只看收入。
- 中文要點：彈性係局部量度，唔好外推太遠。
- English point: elasticity is local; do not extrapolate far.

## 詳解 9：槓桿的邊界 Limits of Leverage

- 債務成本低：利息扣稅、債權人風險低於股東。
- 槓桿放大股東回報，亦放大虧損同破產概率。
- Modigliani 1958 基準下，稅盾同破產成本決定最優點。
- 現金流穩定行業可承受高槓桿，波動行業要保守。
- 契約條款 covenants 限制企業行動，係隱性成本。
- 中文要點：平的資金附帶脆弱性。
- English point: cheap funding carries fragility with it.

## 詳解 10：模型嵌入管理 Embedding Models in Management

- 預測模型要接預算流程：邊個用、幾時用、錯了點算。
- 差異分析把預測誤差拆成價格、銷量、組合效應。
- 指標設計防博弈：配對指標互相制衡。
- 決策日誌記錄模型建議同實際決策，事後覆盤。
- 價值量度：模型改變了邊個決策、值幾多錢。
- 中文要點：無決策連結的模型係裝飾品。
- English point: a model without a decision link is decoration.
- Drucker 1954 的量測管理觀在此落地。

---

## 實作推演 Worked Practice：一間公司的三表勾稽與決策數字

### 迷你案例：三張報表如何互相咬合 A three-statement mini case

用一間虛構但數字自洽的公司走一遍三表。損益表：
營收一千、銷貨成本六百、毛利四百（毛利率四成）、
營運費用二百五十、息稅前利潤一百五十、利息三十、
稅前一百二十、稅率兩成稅額二十四、淨利九十六
（淨利率百分之九點六）。資產負債表：現金八十、
應收帳款一百五十、存貨二百、廠房設備五百七十，
資產總計一千；應付帳款一百二十、短期借款八十、
長期借款三百、股東權益五百，負債加權益同為一千。
流動比率等於流動資產四百三十除以流動負債二百，
約二點一五，短期償債表面健康；但存貨佔流動資產
近半，若存貨滯銷，比率會高估流動性，
這就是為什麼分析師還要看速動比率（扣除存貨後
約一點一五）。單一比率永遠不夠，必須問分子裡
裝的是什麼。

現金流量表揭示利潤與現金的差距：淨利九十六，
加回非現金的折舊六十，減去營運資金佔用
（應收增加三十、存貨增加四十、應付增加二十，
淨佔用五十），營運現金流一百零六；
資本開支一百四十，投資現金流負一百四十；
新增借款五十、派息十六，融資現金流正三十四。
三者相加為零，現金餘額不變，與資產負債表的
現金八十勾稽一致。這個小案例濃縮了財務素養的
核心直覺：公司賺九十六卻要靠借錢才夠付資本開支，
因為增長本身吃現金。許多高增長公司倒閉不是
因為不賺錢，而是因為營運資金與資本開支的現金
需求跑贏了融資能力。English summary: profit is an
opinion, cash is a fact; growth consumes cash through
receivables, inventory and capex even when margins look fine.

| 項目 Item | 金額 Amount | 讀法 Reading |
|---|---|---|
| 營收 Revenue | 1,000 | 規模基準 |
| 毛利 Gross profit | 400 | 毛利率 40% |
| 淨利 Net income | 96 | 淨利率 9.6% |
| 營運現金流 Operating CF | 106 | 高於淨利，折舊加回 |
| 資本開支 Capex | −140 | 擴張吃現金 |
| 現金淨變動 Net cash change | 0 | 靠融資補齊缺口 |

### 杜邦分解：股東回報從哪裡來 DuPont decomposition

股東權益回報率（ROE）等於淨利九十六除以權益五百，
即百分之十九點二，看似優秀。杜邦分解
（DuPont analysis，源自杜邦公司一九一零年代的
內部管理系統）把它拆成三個乘數：

$$\text{ROE} = \frac{\text{淨利}}{\text{營收}} \times \frac{\text{營收}}{\text{資產}} \times \frac{\text{資產}}{\text{權益}} = 9.6\% \times 1.0 \times 2.0 = 19.2\%$$

三個乘數分別是淨利率（賺錢能力）、資產周轉率
（用資產的效率）、財務槓桿（借錢的程度）。
本例 ROE 有一半來自槓桿二倍：若公司不用借款、
全靠權益，ROE 只剩百分之九點六。分解的價值在於
診斷：兩間 ROE 同為兩成的公司，一間靠高毛利、
一間靠高槓桿，風險完全不同，前者是護城河，
後者是定時炸彈。二零零八年金融危機前，
許多銀行的 ROE 正是槓桿堆出來的，
資產端一打折，權益即被吞噬。數據建模者做
企業風險模型時，把 ROE 拆開餵給模型，
遠勝於只餵一個總數。

### 淨現值數字例 NPV in numbers

投資案：期初投入一百，未來三年每年回收四十。
不考慮時間價值，總回收一百二十，看似賺二十，
回本期兩年半。但以一成折現率計，三年回收的
現值分別約三十六點四、三十三點一、三十點一，
合計九十九點五，淨現值約負零點五，
按淨現值準則應拒絕。若折現率降至百分之八，
現值合計約一百零三點一，淨現值轉正。
這個例子說明三件事：第一，回本期忽略時間價值
與回本後的現金流，會誤判；第二，結論對折現率
敏感，折現率不是技術參數而是機會成本的判斷；
第三，內部回報率（IRR）就是使淨現值為零的
折現率，本例約百分之九點七，低於一成門檻，
與淨現值結論一致。Brealey 與 Myers 的教科書
數十年來強調淨現值優先，正因為它直接量度
「財富增加了多少」，而非比率幻覺。

$$\text{NPV} = -100 + \frac{40}{1.10} + \frac{40}{1.10^2} + \frac{40}{1.10^3} \approx -0.5$$

折現率本身由加權平均資本成本（WACC）決定。
例：股權佔六成、股權成本一成二；債務佔四成、
利率百分之五、稅率兩成五，稅後債務成本
百分之三點七五。WACC 等於零點六乘一成二
加零點四乘三點七五，即百分之八點七。
債務看似便宜，但加槓桿會推高股權成本與
財務困境風險，Modigliani 與 Miller 1958 的
資本結構定理正是這場拉鋸的理論起點：
在完美市場槓桿不創造價值，現實中的稅盾
與困境成本才使最優槓桿存在。

### 損益平衡與安全邊際 Break-even and margin of safety

單位經濟學的另一個基本功是損益平衡點。
固定成本三十萬、售價五百、單位變動成本三百，
單位貢獻邊際二百，損益平衡銷量等於
三十萬除以二百，即一千五百件。若實際銷量
二千件，安全邊際為五百件、即兩成五：
銷量跌兩成五以內仍不虧。這個數字直接轉化為
管理問題：需求波動的標準差若接近兩成五，
公司其實站在懸崖邊。經營槓桿（operating leverage）
量化了這種敏感度：固定成本佔比越高，
銷量小幅變動對利潤的放大倍數越大。
航空與半導體是高經營槓桿的典型，
景氣好時利潤暴增、差時巨虧；
軟件業邊際成本近零，規模效應更極端。
建模時把固定與變動成本分開，情境分析才有意義；
把總成本除以銷量做單位成本，會在銷量變動時
系統性誤判。

### 彈性與定價實驗的算術 Elasticity arithmetic

價格彈性 $\varepsilon = \frac{\Delta Q/Q}{\Delta P/P}$。
若加價一成、銷量跌一成半，彈性為負一點五，
收入變動約為一點一乘零點八五，即跌百分之六點五，
加價反而減收；但利潤未必同向，因為銷量跌
同時省下變動成本，必須用貢獻邊際而非收入判斷。
這正是定價實驗要量測的東西：不是問卷裡的
「願意付多少」，而是真實交易中價格變動的
因果效應。實務上用隨機分流（A/B test）控制
季節與客群混雜，並預先登記主要指標，
避免事後挑選有利數字。Kahneman 與 Tversky 1979
的前景理論提醒我們，顧客對加價的感受
（損失厭惡）強於對減價的喜悅，
所以同幅度的加價與減價反應不對稱，
彈性估計要分方向做。

### 顧客終身價值的級數推導 CLV as a geometric series

顧客終身價值（CLV）把留存率與折現寫進一條級數。
設每位顧客每年貢獻邊際 $m$、年留存率 $r$、
折現率 $d$，則期望價值為各年「邊際乘存活機率
再折現」之和，化簡為閉式：

$$\text{CLV} = \sum_{t=1}^{\infty} \frac{m\, r^{t}}{(1+d)^{t}} = \frac{m\, r}{1 + d - r}$$

代入邊際二百、留存率零點八、折現率零點一：
CLV 等於二百乘零點八除以零點三，約五百三十三。
若獲客成本（CAC）為一百五十，CLV 與 CAC 之比
約三點六，一般視為健康；若比值低於一，
每買一個顧客就虧一次，增長越快死得越快。
公式同時指出三個槓桿：提高邊際、提高留存、
降低獲客成本，其中留存的槓桿最非線性——
留存率由零點八升到零點九，CLV 由五百三十三
跳到一千，近乎翻倍。這解釋了為什麼訂閱制企業
把流失率（churn）視為第一指標：
分母 $1+d-r$ 對 $r$ 極度敏感。
Reichheld 1996 的忠誠度研究正是這條算術的
管理學版本。

### 五力評分實例 Five forces, scored

把 Porter 1979 五力框架量化成評分表，
以香港超市業為例（五分代表力量最強、
對盈利最不利）：現有競爭者對抗四分
（兩大集團加折扣店與網購夾擊）、買方議價力
三分（顧客轉換成本低但價格透明）、
供應商議價力二分（大集團採購規模壓價）、
新進入者威脅二分（租金與物流門檻高）、
替代品威脅三分（餐廳、外賣、便利店分流）。
總分十四分屬中高壓行業，盈利靠規模與
自有品牌而非定價權。評分表的價值不在分數本身，
而在迫使分析者為每股力量寫出證據；
沒有證據的分數只是意見。數據建模者可把
五力各維度轉成可量測代理變數——市佔率集中度、
轉換成本、毛利率走勢——讓策略框架與數據接軌。

```mermaid
flowchart TD
    A[損益表 利潤] --> D[權益變動]
    B[資產負債表 存量] --> D
    C[現金流量表 現金] --> B
    A --> C
    D --> B
```

---


### 現金轉換週期 Cash conversion cycle

把三表數字再推一步可得現金轉換週期：
應收天數等於應收一百五十除以營收一千乘三百六十五，
約五十五天；存貨天數等於存貨二百除以銷貨成本六百
乘三百六十五，約一百二十二天；應付天數等於
應付一百二十除以六百乘三百六十五，約七十三天。
週期等於五十五加一百二十二減七十三，約一百零四天：
公司要先墊付三個多月的現金，才收回銷售款項。
存貨天數一百二十二天是明顯警號，遠高於一般零售
或製造的健康區間，指向滯銷或備貨過多。
改善槓桿按金額排序：存貨每減十天釋放約十六點四
現金（六百除以三百六十五乘十），應收每減十天
釋放約二十七點四。談判延長應付天數雖釋放現金，
卻把壓力轉嫁供應商，長期可能換來價格上調
或斷供風險。這組算術把「營運資金管理」由口號
變成可排序的行動清單，也是數據團隊做現金流
預測模型時最先要建的特徵：三個天數的走勢
比利潤走勢更早預警流動性危機。


## 深度總結 Deep Insights Summary

1. 時間價值係財務地基：折現令跨期比較成為可能。
   Time value is the foundation; discounting enables comparison.
2. 三張報表互制衡：利潤、狀態、現金缺一不可。
   The three statements check each other.
3. 顧客價值先於產品：細分同定位創造定價權。
   Customer value and positioning create pricing power.
4. 結構決定盈利：五力同價值鏈解釋優勢來源。
   Structure explains where profits pool.
5. 單位經濟學定生死：CLV 大過 CAC 先值得增長。
   Unit economics decide whether growth helps or kills.

## 參考文獻 References

- Drucker 1954, The Practice of Management, Harper and Row.
- Ansoff 1957, Strategies for diversification, Harvard Business Review.
- Modigliani 1958, The cost of capital, American Economic Review, with Miller.
- Sharpe 1964, Capital asset prices, Journal of Finance.
- Kotler 1967, Marketing Management, Prentice Hall.
- Porter 1980, Competitive Strategy, Free Press.
- Porter 1985, Competitive Advantage, Free Press.
- Christensen 1997, The Innovator's Dilemma, Harvard Business School Press.

## 自學建議 Study Advice

- 必讀：Porter 1980 五力章節；Christensen 1997 首三章。
- 練習：揀一間上市公司讀三張報表，計五個比率。
- 工具：試算表建 NPV 同 CLV 模型，做敏感度分析。
- 產出：一頁單位經濟學分析，附假設同情境測試。
