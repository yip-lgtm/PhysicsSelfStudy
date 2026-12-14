# PHYS 4090X — Directed Studies III 指導研究 III

> **HKUST PHYS 4090X Directed Studies III | BSc Physics elective**
> Supervised independent study: reading, derivation, problem-solving, mini-research
> 導師指導下的獨立研習：閱讀、推導、解題與小型研究
> **Bilingual deep-study file · 中英對照深度自學檔案**

Directed Studies 與 Capstone 的區別：Capstone 以產出（論文／答辯）為中心，Directed Studies 以學習過程為中心——在導師指導下深入一個課堂未覆蓋的專題，產出可以是閱讀報告、推導筆記、計算項目或小型實驗。原文模板把本課寫成泛泛物理口號，本重寫回到實質：如何選題、如何讀論文、如何做推導、如何用費曼技巧驗證理解、如何管理導師會議與進度。第三級（III）意味期望獨立性更高：學生應主導議程，導師是顧問而非講師。

The difference between Directed Studies and a Capstone is this: a Capstone centres on output (a thesis or defence), whereas Directed Studies centres on the learning process — going deep, under a supervisor's guidance, into a topic not covered in class, where the output may be a reading report, derivation notes, a computational project or a small experiment. The original template wrote this course as generic physics slogans; this rewrite returns to substance: how to choose a topic, how to read papers, how to carry out derivations, how to use the Feynman technique to verify understanding, and how to manage supervisor meetings and progress. Level III means a higher expectation of independence: the student should lead the agenda, and the supervisor is an adviser rather than a lecturer.

---

## Bilingual Concept Table 雙語概念表

| English | 中文 | Meaning 意義 |
|---|---|---|
| Directed / independent study | 指導／獨立研習 | Supervised self-directed learning 導師指導的自主學習 |
| Learning contract | 學習合約 | Agreed goals, outputs, assessment 約定目標、產出、評核 |
| Literature search | 文獻檢索 | Systematic finding of sources 系統尋找來源 |
| Primary source | 一手文獻 | Original paper 原始論文 |
| Review article | 綜述 | Synthesis of a field 領域綜合 |
| Derivation | 推導 | Step-by-step mathematical proof 逐步數學證明 |
| Feynman technique | 費曼技巧 | Teach simply to test understanding 以教代學驗證理解 |
| Worked example | 例題 | Fully solved problem 完整解題示例 |
| Problem set | 習題組 | Exercises testing mastery 檢驗掌握的練習 |
| Reading notes | 閱讀筆記 | Structured summary 結構化摘要 |
| Annotated bibliography | 註釋書目 | References with critical notes 附批判註釋的書目 |
| Supervisor meeting | 導師會議 | Progress and feedback 進度與反饋 |
| Milestone | 里程碑 | Dated checkpoint 有日期的檢查點 |
| Self-assessment | 自我評估 | Judging own mastery 判斷自身掌握 |
| Spaced repetition | 間隔重複 | Review at expanding intervals 擴大間隔複習 |
| Deliberate practice | 刻意練習 | Targeted weakness training 針對弱點訓練 |
| Research proposal | 研究計劃 | Question, method, timeline 問題、方法、時間表 |
| Academic integrity | 學術誠信 | Attribution, no plagiarism 歸屬、不抄襲 |
| Portfolio | 學習檔案 | Collected evidence of learning 學習證據集 |

---

## 1. Five Core Mental Models 五個核心心智模型

### Model 1 — Ownership of the agenda 議程自主
III 級學生帶問題與草稿來開會，不是帶空白來聽課。每次會議：上次目標、完成證據、卡點、下次目標。導師時間最寶貴，用在判斷與方向，不用在朗讀教材。
A level-III student comes to meetings with questions and drafts, not with a blank page to listen to a lecture. Every meeting covers: the previous goals, evidence of completion, sticking points, and the next goals. Supervisor time is most precious and should be used for judgement and direction, not for reading the textbook aloud.

### Model 2 — Read in layers 分層閱讀
三遍法（Keshav (2007)）：第一遍鳥瞰（標題、摘要、圖、結論），第二遍理解論證，第三遍重構推導並找漏洞。先綜述後一手，先經典後前沿。
The three-pass method (Keshav (2007)): the first pass is an overview (title, abstract, figures, conclusions), the second pass understands the argument, and the third pass reconstructs the derivation and looks for gaps. Read reviews before primary sources, and classics before the frontier.

### Model 3 — Derivation is understanding 推導即理解
能背公式不算懂；能從假設推導、指出每步近似、檢查量綱與極限，才算懂。量綱分析是最便宜的錯誤偵測器。
Being able to recite a formula does not count as understanding it; only when you can derive it from assumptions, point out the approximation at each step, and check dimensions and limits does it count as understanding. Dimensional analysis is the cheapest error detector.
$$[E]=ML^2T^{-2},\qquad E=\tfrac12mv^2\ \Rightarrow\ M(LT^{-1})^2=ML^2T^{-2}\ \checkmark \tag{1}$$

### Model 4 — Retrieval beats re-reading 提取勝於重讀
認知科學證據（Roediger & Karpicke (2006)）：主動回憶（做題、自測、講解）比重讀筆記更能長期保留。費曼技巧即提取練習的極致。
Evidence from cognitive science (Roediger & Karpicke (2006)) shows that active recall (doing problems, self-testing, explaining) retains material in the long term better than re-reading notes. The Feynman technique is retrieval practice taken to its extreme.

### Model 5 — Small, dated deliverables 小而有日期的交付物
把學期拆成每兩週一個可檢驗產出：筆記、推導、代碼、圖。進度以產出計，不以「讀了多少頁」計。
Break the term into a verifiable output every two weeks: notes, a derivation, code, a figure. Progress is counted in outputs, not in 'how many pages were read'.

```mermaid
mindmap
  root((Directed Studies III 指導研究))
    Contract 合約
      Goals 目標
      Assessment 評核
    Reading 閱讀
      Three passes 三遍法
      Notes 筆記
    Derivation 推導
      Dimensions 量綱
      Limits 極限
    Practice 練習
      Recall 回憶
      Feynman 費曼技巧
    Output 產出
      Report 報告
      Portfolio 檔案
```

---

## 2. Three Fundamental Disagreements 三個根本分歧

### Disagreement 1 — Breadth vs depth 廣度 vs 深度
- **Breadth 最強論點：** 本科階段應建立地圖，過早專精造成盲點；廣讀幫助選研究生方向。
- **Depth 最強論點：** 深度訓練遷移能力：真正推導過一個專題，學到的是方法；淺嘗輒止只剩名詞。
- **Synthesis：** T 型結構：一個專題挖深，周邊文獻掃廣；合約中明訂兩者比例。T-shaped: one deep topic, broad periphery.

**Breadth, strongest argument:** at undergraduate level one should build a map, since specialising too early creates blind spots; broad reading helps in choosing a postgraduate direction. **Depth, strongest argument:** depth trains transferable ability — truly deriving one topic teaches method, whereas skimming leaves only terminology. **Synthesis:** a T-shaped structure: dig deep into one topic and scan the surrounding literature broadly, with the proportion of the two stated explicitly in the contract.

### Disagreement 2 — Theory reading vs hands-on project 理論閱讀 vs 動手項目
- **Reading：** 成本低、覆蓋前沿、訓練批判閱讀，適合數學密集專題。
- **Hands-on：** 計算／實驗給即時反饋，暴露理解漏洞，產出可展示。
- **Synthesis：** 閱讀配最小可運行驗證：讀一篇論文，複現它一張圖。Reproduce one figure from every key paper.

**Reading:** low cost, covers the frontier, and trains critical reading, suiting mathematically intensive topics. **Hands-on:** computation or experiment gives immediate feedback, exposes gaps in understanding, and produces something displayable. **Synthesis:** pair reading with a minimal runnable verification: read a paper and reproduce one of its figures.

### Disagreement 3 — Supervisor-led vs student-led 導師主導 vs 學生主導
- **Supervisor-led：** 效率高、少走彎路、保證覆蓋核心。
- **Student-led：** 訓練獨立性與品味，正是 III 級目標；彎路本身是學習。
- **Synthesis：** 學生主導議程，導師設護欄：里程碑與評核標準由合約固定，路徑由學生選。Student drives, contract guards.

**Supervisor-led:** efficient, with fewer detours, and guarantees coverage of the core. **Student-led:** trains independence and taste, which is exactly the level-III goal; the detours themselves are learning. **Synthesis:** the student leads the agenda and the supervisor sets the guardrails: milestones and assessment standards are fixed by the contract, while the path is chosen by the student.

```mermaid
flowchart TD
    A[Interest 興趣] --> B{Supervisor expertise? 導師專長}
    B -->|Match 匹配| C[Draft learning contract 擬學習合約]
    B -->|No match 不匹配| D[Adjust topic or supervisor 調題或導師]
    D --> B
    C --> E[Milestones every 2 weeks 雙週里程碑]
    E --> F[Final portfolio 最終檔案]
```

---

## 3. Ten Deep Questions 十條深度問題

1. 學習合約如何寫才可評核而不僵化？
2. 三遍閱讀法每遍的產出是什麼？
3. 如何判斷一篇論文的結論是否被數據支持？
4. 推導中每步近似的適用條件如何記錄？
5. 量綱與極限檢查能抓到哪類錯誤、抓不到哪類？
6. 費曼講解卡住的地方如何定位知識漏洞？
7. 複現論文圖表時，差異來自物理、參數還是代碼？
8. 導師會議如何準備才高效？
9. 如何避免抄襲與過度依賴二手摘要？
10. 期末如何自我評估並規劃下一步？

In English: (1) How should a learning contract be written so that it is assessable without being rigid? (2) What is the output of each pass of the three-pass reading method? (3) How does one judge whether a paper's conclusions are supported by its data? (4) How should the conditions of validity of the approximation at each step of a derivation be recorded? (5) Which kinds of error can dimensional and limit checks catch, and which kinds can they not catch? (6) How do the places where a Feynman explanation stalls locate gaps in knowledge? (7) When reproducing a paper's figures, do differences come from the physics, the parameters, or the code? (8) How should one prepare for a supervisor meeting to make it efficient? (9) How does one avoid plagiarism and over-reliance on secondary summaries? (10) How does one self-assess at the end of term and plan the next step?

---

## 4. Five Deep Dives 五個深入探討

### Deep Dive 1 — The learning contract 學習合約
合約五要素：專題範圍、學習目標（可觀察動詞：推導、計算、比較、評估）、產出清單、里程碑日期、評核標準。Bloom 分類提醒：目標應超越「理解」，到應用、分析、評估。合約可修訂，但修訂要記錄理由——這本身是研究管理訓練。
The contract has five elements: the scope of the topic, learning goals (observable verbs: derive, compute, compare, evaluate), a list of outputs, milestone dates, and assessment standards. Bloom's taxonomy is a reminder that goals should go beyond 'understanding' to application, analysis and evaluation. The contract may be revised, but revisions must record their reasons — that itself is training in research management.

### Deep Dive 2 — Reading papers critically 批判閱讀論文
每篇筆記五欄：問題、方法、關鍵結果（連不確定度）、假設與限制、與我的專題關係。警惕：圖軸截斷、誤差棒缺失、選擇性報告、引用二手結論。經典論文（如 Einstein (1905) 光電效應；Noether (1918)）值得第三遍重構。
Notes on each paper have five columns: the question, the method, the key result (with its uncertainty), assumptions and limitations, and its relation to my topic. Watch out for: truncated figure axes, missing error bars, selective reporting, and citing secondary conclusions. Classic papers (such as Einstein (1905) on the photoelectric effect, and Noether (1918)) deserve a third-pass reconstruction.

```mermaid
sequenceDiagram
    participant St as Student 學生
    participant P as Paper 論文
    participant Sup as Supervisor 導師
    St->>P: Pass 1 overview 鳥瞰
    St->>P: Pass 2 argument 論證
    St->>P: Pass 3 reconstruct 重構推導
    St->>Sup: Notes + questions 筆記與問題
    Sup->>St: Critique 批判反饋
```

### Deep Dive 3 — Derivation discipline 推導紀律
推導筆記格式：目標、假設、每步依據（定義／定理／近似）、量綱檢查、極限檢查、特例驗算。例：諧振子能量量子化 $E_n=(n+\tfrac12)\hbar\omega$，極限 $\hbar\to0$ 間距消失回到連續譜 ✓；零點能 $\tfrac12\hbar\omega$ 不可約化，是量子簽名。
The format for derivation notes is: goal, assumptions, the basis for each step (definition, theorem or approximation), a dimensional check, a limit check, and a special-case verification. Example: the quantisation of harmonic-oscillator energy, $E_n=(n+\tfrac12)\hbar\omega$; in the limit $\hbar\to0$ the spacing vanishes and one returns to a continuous spectrum ✓; the zero-point energy $\tfrac12\hbar\omega$ cannot be reduced away and is a quantum signature.
$$E_n=\left(n+\frac12\right)\hbar\omega,\qquad \Delta E=\hbar\omega \tag{2}$$
驗算：$\omega=10^{14}\,\mathrm{rad/s}$，$\hbar\omega=1.054\times10^{-34}\times10^{14}=1.05\times10^{-20}\,\mathrm J\approx0.066\,\mathrm{eV}$ ✓。
Check: with $\omega=10^{14}\,\mathrm{rad/s}$, $\hbar\omega=1.054\times10^{-34}\times10^{14}=1.05\times10^{-20}\,\mathrm J\approx0.066\,\mathrm{eV}$ ✓.

```mermaid
gantt
    title Term plan 學期計劃（示意）
    dateFormat YYYY-MM-DD
    section Phase 階段
    Contract and survey 合約與綜覽 :2026-09-01, 21d
    Core reading 核心閱讀 :2026-09-22, 35d
    Derivation and reproduction 推導與複現 :2026-10-27, 35d
    Report writing 報告寫作 :2026-12-01, 21d
```

### Deep Dive 4 — Practice, recall and feedback 練習、回憶與反饋
刻意練習（Ericsson et al. (1993)）：針對弱點、即時反饋、略超舒適區。間隔重複排程可用遺忘曲線模型 $R=e^{-t/S}$（$S$ 為記憶強度）理解：複習間隔隨 $S$ 增大而拉長。
Deliberate practice (Ericsson et al. (1993)) means targeting weaknesses, with immediate feedback, slightly beyond the comfort zone. Spaced-repetition scheduling can be understood through the forgetting-curve model $R=e^{-t/S}$ (where $S$ is memory strength): the review interval stretches as $S$ grows.
$$R(t)=e^{-t/S} \tag{3}$$
驗算：$t=S\Rightarrow R=e^{-1}\approx0.37$ ✓。習題錯誤分類：概念、代數、量綱、近似——分類後針對性補強。
Check: $t=S\Rightarrow R=e^{-1}\approx0.37$ ✓. Classify exercise errors as conceptual, algebraic, dimensional or approximation errors — then strengthen each category in a targeted way.

```mermaid
stateDiagram-v2
    [*] --> Read 閱讀
    Read --> Derive 推導
    Derive --> Practice 練習
    Practice --> Teach 講解
    Teach --> Read: gaps found 發現漏洞
    Teach --> Portfolio 檔案: mastered 掌握
    Portfolio --> [*]
```

### Deep Dive 5 — Portfolio and assessment 學習檔案與評核
檔案含：合約、註釋書目、推導筆記、複現圖表、習題訂正、期末報告、反思。評核看過程證據與最終理解，不只看報告光鮮度。反思要具體：哪個概念曾誤解、如何修正、證據是什麼。
The portfolio contains: the contract, an annotated bibliography, derivation notes, reproduced figures, corrected exercises, the final report, and reflection. Assessment looks at process evidence and final understanding, not only at how polished the report is. Reflection must be specific: which concept was once misunderstood, how it was corrected, and what the evidence is.

```mermaid
classDiagram
    class LearningContract 學習合約 {
        +goals 目標
        +milestones 里程碑
        +assessment 評核
    }
    class Portfolio 學習檔案 {
        +notes 筆記
        +derivations 推導
        +report 報告
    }
    class Supervisor 導師
    LearningContract --> Portfolio : guides 指導
    Supervisor --> LearningContract : agrees 約定
```

```mermaid
pie title Effort allocation 投入分配（建議）
    "Reading 閱讀" : 35
    "Derivation 推導" : 30
    "Practice 練習" : 20
    "Writing 寫作" : 15
```

---

## 5. Ten Numbered Solutions 十條編號詳解

1. **合約可評核：** 目標用可觀察動詞加產出物，如「推導 X 並複現圖 3」，不用「了解 X」。
2. **三遍產出：** 一遍一句話主旨；二遍論證大綱；三遍重構推導加漏洞清單。
3. **結論檢驗：** 結論強度不得超過數據：看樣本、誤差、對照、替代解釋是否排除。
4. **近似記錄：** 每步標註近似名稱與小參數，如 $x\ll1$ 時 $\sin x\approx x$，誤差 $O(x^3)$。
5. **量綱極限：** 抓單位與標度錯誤；抓不到無量綱係數錯誤（如 $2\pi$ 因子），需特例驗算補足。
6. **費曼定位：** 講解卡住處即漏洞；回到原文補該環節，再講一次，直到流暢。
7. **複現差異：** 依次查參數、單位、邊界條件、數值收斂、物理假設；記錄差異本身是成果。
8. **會議準備：** 一頁紙：目標、證據、卡點、提議；提前寄給導師。
9. **學術誠信：** 引用一手來源、改寫不抄句、圖表註明出處；AI 輔助按課程規定披露。
10. **自我評估：** 對照合約逐項給證據，列未達項與下一步計劃；誠實評估是 III 級核心能力。

In English: (1) **An assessable contract:** goals use observable verbs plus an output, such as 'derive X and reproduce Figure 3', not 'understand X'. (2) **Three-pass outputs:** pass one, the gist in one sentence; pass two, an outline of the argument; pass three, a reconstructed derivation plus a list of gaps. (3) **Checking conclusions:** the strength of a conclusion must not exceed the data — look at the sample, the errors, the controls, and whether alternative explanations have been excluded. (4) **Recording approximations:** label each step with the name of the approximation and the small parameter, for example $\sin x\approx x$ when $x\ll1$, with error $O(x^3)$. (5) **Dimensions and limits:** these catch unit and scaling errors; they cannot catch errors in dimensionless coefficients (such as a $2\pi$ factor), which need special-case verification to cover. (6) **Feynman localisation:** where the explanation stalls is the gap; go back to the original text, repair that link, and explain again until it flows. (7) **Reproduction differences:** check in turn the parameters, units, boundary conditions, numerical convergence and physical assumptions; recording the difference is itself a result. (8) **Meeting preparation:** one page — goals, evidence, sticking points, proposals — sent to the supervisor in advance. (9) **Academic integrity:** cite primary sources, paraphrase rather than copying sentences, state the source of figures and tables, and disclose AI assistance as the course rules require. (10) **Self-assessment:** give evidence item by item against the contract, list unmet items and the next-step plan; honest assessment is a core level-III ability.

---

## 6. Scholars and References 學者與參考文獻

- Einstein, A. (1905). Über einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt. *Ann. Phys.* 17, 132.
- Noether, E. (1918). Invariante Variationsprobleme. *Nachr. Ges. Wiss. Göttingen*, 235.
- Bloom, B. S. et al. (1956). *Taxonomy of Educational Objectives*. Longmans.
- Ericsson, K. A. et al. (1993). The role of deliberate practice in the acquisition of expert performance. *Psychological Review* 100, 363.
- Roediger, H. L. & Karpicke, J. D. (2006). Test-enhanced learning. *Psychological Science* 17, 249.
- Keshav, S. (2007). How to read a paper. *ACM SIGCOMM Computer Communication Review* 37, 83.
- Feynman, R. P. et al. (1964). *The Feynman Lectures on Physics*. Addison-Wesley.

## 7. Study Checklist 學習清單
合約明確；三遍閱讀；推導連量綱極限檢查；主動回憶練習；雙週產出；檔案齊全。做到六項，獨立研習名副其實。
A clear contract; three-pass reading; derivations with dimensional and limit checks; active-recall practice; fortnightly outputs; a complete portfolio. Achieve these six and independent study lives up to its name.

---

## 8. Worked Examples 例題詳解（中英對照）

例題一示範推導紀律：由能量守恆推導單擺小角度週期。假設小角度 $\sin\theta\approx\theta$，運動方程 $\ddot\theta+(g/L)\theta=0$，解為簡諧，週期 $T=2\pi\sqrt{L/g}$。量綱檢查：$L/g$ 量綱為時間平方，開方為時間，正確。極限檢查：$L$ 增大週期增大，$g$ 增大週期減小，符合直覺。近似失效條件：角度大時週期變長，修正項約 $\theta_0^2/16$。一份合格推導筆記必須同時寫假設、量綱、極限與失效條件，缺一便不完整。

Example one demonstrates derivation discipline: deriving the small-angle pendulum period from energy or equations of motion. Assuming $\sin\theta\approx\theta$, the equation $\ddot\theta+(g/L)\theta=0$ gives harmonic motion with $T=2\pi\sqrt{L/g}$. Dimensional check: $L/g$ has dimensions of time squared, its root is time, correct. Limit checks: larger $L$ lengthens the period, larger $g$ shortens it, matching intuition. Failure condition: at large amplitude the period grows, with correction about $\theta_0^2/16$. A sound derivation note states assumptions, dimensions, limits and failure conditions together; missing any one is incomplete.

例題二是複現論文圖表的工作流。先記錄論文參數、單位與邊界條件，再寫最小代碼複現最簡單一圖，差異出現時依次排查參數、單位、數值收斂與物理假設。複現成功不是終點，而是理解的證據與延伸的起點：改一個參數預測新圖，再與理論或新數據比對，便由閱讀進入研究。

Example two is the workflow for reproducing a paper figure. First record parameters, units and boundary conditions, then write minimal code reproducing the simplest figure; when differences appear, check parameters, units, numerical convergence and physical assumptions in order. Successful reproduction is not the end but evidence of understanding and the start of extension: change one parameter, predict a new figure, compare with theory or new data, and reading becomes research.

例題三是費曼技巧的實際操作。選一個概念，用中學生能懂的語言寫一段講解，不許用術語本身解釋術語。卡住或含糊之處標記出來，回到教材補該環節，再重寫。兩輪之後仍含糊，說明概念尚未掌握，應帶具體問題去問導師，而非泛泛說不懂。講解文本可收入學習檔案作為過程證據。

Example three is the Feynman technique in practice. Choose a concept and explain it in language a school student could follow, without using the term to explain itself. Mark where you stall or blur, return to the text to repair that link, and rewrite. If still blurred after two rounds, the concept is not mastered; bring the specific gap to your supervisor rather than a vague confession. The explanation text belongs in the portfolio as process evidence.

## 9. Common Pitfalls 常見誤區（中英對照）

第一個誤區是把閱讀量當學習量。劃線、收藏與重讀給熟悉感，卻不保證能提取與應用。檢驗標準只有一個：合上書能否推導、解題與講解。學習時間應按提取練習比例分配，而非按頁數自我安慰。

The first pitfall is mistaking reading volume for learning. Highlighting, saving and re-reading give familiarity without guaranteeing retrieval or application. The only test is whether, book closed, you can derive, solve and explain. Allocate study time by retrieval practice, not by pages as self-consolation.

第二個誤區是會議無準備。帶著空白去見導師，浪費雙方時間，也顯得不尊重。每次會議一頁紙：目標、證據、卡點、提議，提前寄出。導師的回饋質量取決於你提供的材料質量。

The second pitfall is unprepared meetings. Arriving blank wastes both parties' time and signals disrespect. One page per meeting: goals, evidence, sticking points, proposals, sent in advance. Feedback quality depends on the material you provide.

第三個誤區是引用二手摘要冒充一手閱讀。綜述與教科書轉述可能簡化甚至誤傳；關鍵結論必須查原文，引用須標明實際讀過的來源。學術誠信不只是不抄襲，也包括不虛報閱讀。

The third pitfall is citing secondary summaries as if primary reading. Reviews and textbooks may simplify or even distort; key conclusions must be checked in the original, and citations must reflect sources actually read. Academic integrity includes not misreporting reading, not only not plagiarising.

## 10. Study Skills Evidence 學習科學證據（中英對照）

認知科學對學習方法的證據相當一致：提取練習與間隔重複效用高，劃線與重讀效用低。Roediger 與 Karpicke 二零零六年實驗顯示，測試組長期保留顯著優於重讀組，即使即時表現相近。間隔效應則說明把複習分散到多天優於集中一晚。指導研究應把這兩原則寫進學習合約：每週自測、舊題重做、講解錄音自評。

Evidence on study methods is consistent: retrieval practice and spaced repetition are highly effective, highlighting and re-reading weak. Roediger and Karpicke's 2006 experiments showed tested groups retaining far more long-term than re-reading groups despite similar immediate performance. The spacing effect shows distributed review beating single-night concentration. Directed studies should write both principles into the learning contract: weekly self-tests, redoing old problems, recorded explanations for self-review.

刻意練習的要點是針對弱點與即時反饋。習題錯誤分類後，弱點現形：概念錯補閱讀，代數錯補演算，量綱錯補檢查習慣，近似錯補適用條件。無分類的刷題只是重複已會的東西，進步緩慢。導師會議最有價值的用途之一，正是幫你分類錯誤並指出盲點。

Deliberate practice targets weaknesses with immediate feedback. Classifying exercise errors reveals weaknesses: conceptual errors need reading, algebraic errors need drill, dimensional errors need checking habits, approximation errors need validity conditions. Unclassified problem grinding repeats what you already know and progresses slowly. One of the most valuable uses of supervisor meetings is error classification and blind-spot identification.

## 11. Practice 練習（中英對照）

練習一：為你的專題寫一句可觀察的學習目標。範例：能推導某公式並複現原文圖三，誤差百分之五內。練習二：用三遍法讀一篇論文並交五欄筆記。練習三：選一概念寫費曼講解並標記卡點。練習四：分類最近十道錯題並寫補強計劃。四項完成，學習方法便由口號變習慣。

Exercise one: write one observable learning goal for your topic, for example deriving a formula and reproducing figure three of a paper within five percent. Exercise two: read one paper by the three-pass method and submit five-column notes. Exercise three: write a Feynman explanation of one concept, marking sticking points. Exercise four: classify your last ten errors and write a remediation plan. Completing all four turns study method from slogan into habit.

## 12. Further Reading 延伸閱讀（中英對照）

延伸閱讀：Keshav 如何讀論文短文實用性極高；Feynman 講義示範推導與直覺結合；Ericsson 刻意練習原文理解專家養成；Roediger 與 Karpicke 測試效應原文理解提取練習。方法文獻與物理文獻並讀，指導研究才名副其實。

Further reading: Keshav on how to read a paper is extremely practical; the Feynman Lectures model derivation joined with intuition; Ericsson on deliberate practice explains expert development; Roediger and Karpicke on the testing effect explains retrieval practice. Reading method literature alongside physics literature is what makes directed studies worthy of the name.

## 13. Choosing the Topic 選題方法（中英對照）

選題三個判準：興趣能維持一學期、導師能指導、資源可及。興趣不足會在中段放棄，導師不熟會令回饋空泛，資源不及會令計劃落空。選題前先讀一篇綜述確認專題邊界，再與導師討論收窄到可交付範圍。題目寧小勿大：小題做深的學習收益，遠勝大題淺嘗。

Three criteria govern topic choice: interest sustainable for a term, a supervisor able to guide, and accessible resources. Insufficient interest leads to mid-term abandonment, an unfamiliar supervisor gives hollow feedback, and inaccessible resources void the plan. Read one review first to confirm the topic boundary, then narrow with your supervisor to a deliverable scope. Prefer small over large: a small topic done deeply teaches far more than a large one skimmed.

若專題與未來研究方向相關，學習檔案可成為申請材料證據：推導筆記、複現圖表與報告展示獨立工作能力。保存過程證據因此不只是評核需要，也是個人學術檔案投資。每學期整理一次檔案，刪冗餘、補說明，未來的自己會感謝現在的紀律。

If the topic connects to future research directions, the portfolio becomes application evidence: derivation notes, reproduced figures and reports demonstrate independent work capacity. Preserving process evidence is therefore not only assessment need but investment in your academic record. Tidy the portfolio once per term, removing redundancy and adding explanations; your future self will thank present discipline.

指導研究的終極目標是學會自學任何專題的方法：定合約、分層閱讀、推導驗證、提取練習、產出交付。掌握這套方法後，新領域不再可怕，只是一次新的指導研究，而導師角色由他人轉為自己。這正是第三級課程的深意。

The ultimate goal of directed studies is learning how to self-teach any topic: set a contract, read in layers, verify by derivation, practise retrieval, deliver outputs. Once this method is mastered, new fields stop being frightening and become another directed study, with the supervisor role passing from others to yourself. That is the deeper meaning of a level-III course.

學期結束時回顧學習合約，逐項核對目標與證據，未達項寫明原因與補救計劃。這份回顧本身就是自我評估能力的展示，也是下一階段學習的起點。導師的最終回饋應針對方法而非只針對內容，因為方法遷移而內容更新。

At term end, review the learning contract item by item against evidence, stating reasons and remedies for unmet goals. This review itself demonstrates self-assessment ability and starts the next learning stage. Final supervisor feedback should address method, not only content, because method transfers while content updates.

還有一點常被忽略：休息與節奏是學習的一部分。間隔重複的證據同時說明，疲勞狀態下的長時間閱讀效率低且錯誤多。把學習排成專注短段加休息，總量不變而質量提升。紀律包括知道何時停下來，這與實驗物理中知道何時停止取數據同理。

One often-neglected point: rest and rhythm are part of learning. Spacing evidence also shows long fatigued reading is inefficient and error-prone. Scheduling study as focused short blocks with breaks keeps total time while raising quality. Discipline includes knowing when to stop, just as experimental physics includes knowing when to stop taking data.

因此，指導研究三的評核重點不在你讀了多少頁，而在你能否展示一條完整證據鏈：合約目標、閱讀筆記、推導驗證、練習訂正與最終產出互相對應。證據鏈完整，獨立學習能力便無可置疑。

Therefore assessment in Directed Studies III focuses not on pages read but on a complete evidence chain: contract goals, reading notes, derivation verification, corrected practice and final output corresponding to one another. With that chain complete, independent learning ability is beyond doubt.
