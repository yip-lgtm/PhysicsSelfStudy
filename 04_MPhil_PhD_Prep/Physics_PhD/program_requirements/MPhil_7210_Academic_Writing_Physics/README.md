# MPhil 7210 — Academic Writing for Physics

> MPhil/PhD Prep · Scientific writing, LaTeX, manuscript structure, peer-review response, thesis writing · 雙語深度自學檔案

物理學術寫作唔係將已經完成嘅研究「包裝」成文章，而係研究推理本身嘅一部分。當你被迫寫清楚研究問題、假設、量度方法、不確定度同結論邊界時，原本喺口頭討論入面靠默契掩蓋嘅邏輯缺口會即刻現形。因此，寫作訓練嘅核心唔係背誦格式，而係學識用文字、方程式、圖表同引用，令一個陌生但有專業背景嘅讀者可以重建你嘅推理鏈，並且判斷證據係咪足以支持主張。本章將論文同畢業論文嘅建築、段落邏輯、摘要、文獻綜合、編輯流程、學術誠信同 LaTeX 實務串連成一套可練習嘅工作系統。

Academic writing in physics is not packaging finished research into an article; it is part of research reasoning itself. When you are forced to state the research question, assumptions, measurement method, uncertainty, and the boundary of the conclusion clearly, logical gaps that oral discussion hides behind shared tacit knowledge become visible at once. The core of writing training is therefore not memorising formats, but learning to use prose, equations, figures, tables, and citations so that an unfamiliar yet professionally trained reader can reconstruct your chain of reasoning and judge whether the evidence supports the claim. This chapter connects the architecture of papers and theses, paragraph logic, abstracts, literature synthesis, editing workflow, academic integrity, and LaTeX practice into a trainable working system.

一篇好嘅物理文章要同時服務三類讀者：快速掃描嘅專家、逐段核查嘅審稿人、同埋幾年後想重現結果嘅研究者。專家先睇標題、摘要、圖同結論，決定值唔值得投入時間；審稿人會追問方法係咪完整、誤差係咪誠實、替代解釋有冇排除；重現者需要參數、版本、校準同數據處理細節。三者需求唔同，所以文章必須分層：摘要俾結論，圖表俾證據骨架，正文俾推理，方法同補充材料俾可重現細節。寫作時每加一句，都應該問佢服務邊一層，唔好將所有資訊塞入同一段。

A good physics article must serve three kinds of reader at once: the expert who scans quickly, the referee who checks paragraph by paragraph, and the researcher who may try to reproduce the result years later. The expert reads the title, abstract, figures, and conclusion first to decide whether the paper deserves time; the referee asks whether the method is complete, the errors are honest, and alternative explanations have been excluded; the reproducer needs parameters, versions, calibration, and data-processing details. Because these needs differ, the article must be layered: the abstract gives the conclusion, figures and tables give the evidential skeleton, the main text gives the reasoning, and the methods and supplementary material give reproducible detail. For every sentence you add, ask which layer it serves, and do not cram all information into one paragraph.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 寫作含義 Writing implication |
|---|---|---|
| 研究問題 | research question | 全文只回答一個可判定嘅問題 |
| 主張 | claim | 需要證據支持嘅句子，唔係口號 |
| 證據 | evidence | 數據、推導、模擬或引用 |
| 推理橋 | warrant | 連接證據同主張嘅物理理由 |
| 不確定度 | uncertainty | 統計與系統誤差必須分開交代 |
| 可重現性 | reproducibility | 參數、版本、校準足以重做 |
| 引言漏斗 | introduction funnel | 由大背景收窄到具體缺口 |
| 文獻缺口 | literature gap | 前人未解決而本文處理之處 |
| 主題句 | topic sentence | 段落第一句講明本段主張 |
| 段落邏輯 | paragraph logic | 一段一意，句句推進 |
| 摘要 | abstract | 問題、方法、結果、意義四要素 |
| 文獻綜合 | literature synthesis | 按論點組織，唔係逐篇摘要 |
| 引用風格 | citation style | 期刊指定格式要全篇一致 |
| 圖注 | figure caption | 脫離正文亦能獨立理解 |
| 表格設計 | table design | 精確數值比較，唔好重複圖 |
| 方程式敘事 | equation narration | 方程前交代目的，後解釋符號 |
| 主動語態 | active voice | 清楚交代邊個做咗咩 |
| 被動語態 | passive voice | 強調對象或程序時使用 |
| 同行評審 | peer review | 逐點回應，引用修改位置 |
| 剽竊 | plagiarism | 借用文字或想法必須歸屬 |
| 自我剽竊 | self-plagiarism | 重用自己舊文亦要披露 |
| 編輯流程 | editing workflow | 結構、邏輯、語言、格式分輪 |
| 版本控制 | version control | 追蹤修改，避免檔案混亂 |
| 學位論文 | thesis / dissertation | 展示獨立研究能力嘅長篇論證 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：寫作即思考 Writing Is Thinking

第一個心智模型係「寫作即思考」：你唔係先諗通晒先寫，而係靠寫去諗通。Zinsser (1988) 強調寫作係發現自己真正想講咩嘅過程；放喺物理研究入面，即係當你寫唔出「點解呢個近似成立」或者「呢個參數點解可以固定」時，問題通常唔係文筆，而係模型邊界未諗清楚。實務做法係早寫、寫短、寫俾自己睇嘅版本：研究開始時先寫一頁問題陳述，實驗中途寫方法草稿，數據未齊時先畫預期圖並寫圖注。咁樣寫作唔會堆到最後變成災難，而係沿途暴露風險。

The first mental model is that writing is thinking: you do not finish thinking and then write; you write in order to finish thinking. Zinsser (1988) stressed that writing is a process of discovering what you really mean, and in physics research this means that when you cannot write why an approximation holds or why a parameter may be fixed, the problem is usually not style but an unclear model boundary. In practice, write early, write short, and write versions for yourself: draft a one-page problem statement at the start, draft the methods during the experiment, and sketch the expected figure with its caption before the data are complete. Writing then exposes risk along the way instead of piling up into a disaster at the end.

### 心智模型二：一段一意 One Idea per Paragraph

第二個模型係「一段一意」：段落係科學思想嘅單位，每段只推進一個主張。Day (1998) 將科學論文視為有紀律嘅溝通工具，段落就係其中最基本嘅紀律單位。一段理想結構係主題句先講主張，跟住俾證據或推導，再解釋證據點解支持主張，最後用一句過渡去下一段。如果你一段入面同時講背景、方法、結果同意義，讀者唔知邊句係重點，審稿人亦難以逐點回應。檢查方法好簡單：遮住正文，只讀每段第一句，應該讀到一篇縮略版論文。

The second model is one idea per paragraph: the paragraph is the unit of scientific thought, and each paragraph advances a single claim. Day (1998) treated the scientific paper as a disciplined communication tool, and the paragraph is its most basic unit of discipline. An ideal paragraph opens with a topic sentence stating the claim, then gives evidence or derivation, then explains why the evidence supports the claim, and ends with a transition to the next paragraph. If one paragraph mixes background, method, result, and implication, the reader cannot tell what matters and the referee cannot respond point by point. The test is simple: hide the body and read only the first sentence of each paragraph; you should get a miniature version of the paper.

### 心智模型三：展示推理 Show Your Work

第三個模型係「展示推理」：每個數字要有不確定度，每個模型要有驗證，每個主張要有證據。物理寫作嘅可信度唔嚟自語氣肯定，而嚟自透明：你交代咗校準點做、系統誤差點估、邊啲數據被排除同點解、模擬用咩邊界條件，讀者先可以判斷結論有幾穩陣。相反，淨係寫「結果顯示顯著提升」而唔俾效應大小、信賴區間同對照條件，係將判斷責任推俾讀者。透明唔等於冗長；透明係將關鍵判斷點寫出嚟，令反駁可以針對具體位置。

The third model is to show your work: every number needs an uncertainty, every model needs validation, and every claim needs evidence. Credibility in physics writing comes not from a confident tone but from transparency: when you state how calibration was done, how systematic error was estimated, which data were excluded and why, and what boundary conditions the simulation used, the reader can judge how robust the conclusion is. Writing only that the result shows a significant improvement, without effect size, confidence interval, and control conditions, pushes the burden of judgement onto the reader. Transparency is not verbosity; it is exposing the key decision points so that criticism can target specific places.

### 心智模型四：結構先於文風 Structure before Style

第四個模型係「結構先於文風」：IMRaD 結構——引言、方法、結果、討論——唔係官僚格式，而係對應讀者處理資訊嘅順序。引言回答點解要做，方法回答點做，結果回答見到咩，討論回答咩意思。Swales (1990) 嘅體裁分析指出，學術文章嘅修辭步驟有穩定模式，例如引言要建立研究領地、指出缺口、佔據缺口。偏離結構唔係唔可以，理論論文同方法論文經常有唔同章節，但偏離要有理由，唔好因為寫到邊算邊而打亂讀者預期。

The fourth model is structure before style: the IMRaD structure of Introduction, Methods, Results, and Discussion is not bureaucratic formatting but matches the order in which readers process information. The introduction answers why the work was done, the methods how, the results what was seen, and the discussion what it means. The genre analysis of Swales (1990) showed that academic articles follow stable rhetorical moves, such as establishing a territory, identifying a niche, and occupying the niche in the introduction. Deviating from the structure is allowed, and theory or methods papers often use different sections, but deviation needs a reason; do not disturb reader expectations merely because you wrote in the order ideas occurred to you.

### 心智模型五：排版即專業訊號 Typesetting as a Professional Signal

第五個模型係「排版即專業訊號」：方程式、圖表、引用同參考文獻嘅質量，會被讀者當成思考質量嘅代理指標。Knuth (1984) 設計 TeX，正係因為數學排版嘅細節——間距、字體、編號、交叉引用——直接影響可讀性。一個符號前後不一致、圖軸冇單位、引用格式亂嘅稿件，就算物理正確，都會令審稿人懷疑作者做實驗時係咪同樣粗心。LaTeX 嘅價值唔係「睇落勁」，而係將編號、引用、目錄呢啲機械工作自動化，等你專注喺論證本身。

The fifth model is that typesetting is a professional signal: the quality of equations, figures, citations, and the bibliography is read as a proxy for the quality of thinking. Knuth (1984) designed TeX precisely because details of mathematical typesetting such as spacing, fonts, numbering, and cross-references directly affect readability. A manuscript with inconsistent symbols, unitless axes, and messy citation formats will make a referee suspect carelessness in the laboratory even if the physics is correct. The value of LaTeX is not looking impressive; it is automating mechanical work such as numbering, citations, and contents so that you can concentrate on the argument itself.

以下係一個說明性形式模型，唔係實證定律，而係用嚟提醒自己：可讀性同時受結構清晰度、證據密度同語言負荷影響。結構越清楚、關鍵證據越齊、句子負荷越低，讀者越容易重建推理。呢個模型嘅用途係編輯時做診斷：如果一段讀唔明，先判斷係結構問題、證據問題定句子問題，唔好一味改字眼。

The following is an illustrative formal model, not an empirical law, used as a reminder that readability depends jointly on structural clarity, evidence density, and language load. The clearer the structure, the more complete the key evidence, and the lower the sentence load, the easier it is for the reader to reconstruct the reasoning. Its use is diagnostic during editing: when a paragraph is unclear, decide whether the problem is structure, evidence, or sentences before merely changing words.

$$R_{\text{illustrative}} = \frac{S \times E}{1 + L}, \quad S=\text{structure},\ E=\text{evidence},\ L=\text{language load}$$

```mermaid
flowchart TD
    A[Research question] --> B[Introduction: gap and contribution]
    B --> C[Methods: reproducible procedure]
    C --> D[Results: evidence with uncertainty]
    D --> E[Discussion: meaning and limits]
    E --> F[Conclusion: answer the question]
    F --> A
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：被動語態定主動語態 Passive versus Active Voice

被動語態嘅最強論證係：科學結果應該獨立於做實驗嘅人，強調對象同程序可以避免將個人權威混入證據，例如「樣品被加熱至 300 K」焦點喺樣品狀態，邊個㩒掣唔重要。喺方法部分，程序可重現性比行動者身份重要，被動句亦令主語保持一致，方便逐項交代步驟。傳統物理期刊長期偏好被動，部分係出於呢種客觀性理想，唔純粹係習慣。

The strongest argument for the passive voice is that scientific results should be independent of the person who performed the experiment, and emphasising the object and procedure avoids mixing personal authority into the evidence; in a sentence such as the sample was heated to 300 K, the focus is the sample state and who pressed the button does not matter. In the methods section, procedural reproducibility matters more than the identity of the actor, and passive sentences keep the subject consistent while steps are listed. The traditional preference for the passive in physics journals partly reflects this ideal of objectivity rather than mere habit.

主動語態嘅最強論證係：清楚交代行動者先可以追究判斷責任，例如「我哋假設邊界條件係週期性」同「邊界條件被假設為週期性」相比，前者明示呢個係作者選擇，讀者可以質疑；後者好似假設係自然事實。現代期刊同寫作指南普遍接受甚至鼓勵主動語態，因為佢句子較短、責任較清、歧義較少。實務結論係按功能揀：方法步驟可用被動，假設、解釋同主張用主動，唔好全篇一刀切。

The strongest argument for the active voice is that naming the actor makes judgement accountable: compared with boundary conditions were assumed periodic, the sentence we assumed periodic boundary conditions makes clear that this is the authors' choice and invites scrutiny, whereas the passive makes the assumption sound like a natural fact. Modern journals and writing guides generally accept or encourage the active voice because sentences are shorter, responsibility is clearer, and ambiguity is lower. The practical conclusion is to choose by function: passive may suit method steps, while assumptions, interpretations, and claims suit the active; do not impose one voice on the whole paper.

### 根本分歧二：長篇完整定短篇精煉 Comprehensive versus Concise Papers

長篇完整嘅最強論證係：物理結果嘅可信度依賴細節，完整論文可以交代校準、系統誤差、替代模型同失敗嘗試，令專家真正評估同重現。好似 Physical Review 系列嘅長文，價值唔只係結論，而係成為領域嘅參考紀錄；短文省略嘅細節，日後可能要靠電郵追問作者先補得返。對於方法複雜或者爭議大嘅結果，完整性係科學責任，唔係冗長。

The strongest argument for the comprehensive paper is that credibility in physics depends on detail: a full article can report calibration, systematic errors, alternative models, and failed attempts so that specialists can genuinely evaluate and reproduce the work. A long article in the Physical Review family is valuable not only for its conclusion but as a reference record for the field; details omitted from a short paper may later be recoverable only by emailing the authors. For complex methods or contested results, completeness is a scientific duty rather than verbosity.

短篇精煉嘅最強論證係：讀者時間有限，逼作者揀出最重要結果，本身就係一種智力紀律；好似 Physical Review Letters 嘅短文格式，要求一篇文章只講一個清晰訊息，圖表同文字都要為呢個訊息服務。短唔等於淺，寫得好嘅短文推理密度極高，而且傳播快、引用廣。實務結論係先問期刊同讀者：突破性結果適合短文加補充材料，方法型或爭議型工作適合長文，兩者可以係同一研究嘅唔同層次。

The strongest argument for the concise paper is that reader time is limited and forcing authors to select the most important result is itself an intellectual discipline; the letter format of Physical Review Letters requires one clear message, with every figure and sentence serving that message. Short does not mean shallow, because a well-written letter has extremely high reasoning density and spreads quickly with wide citation. The practical conclusion is to ask about journal and audience first: a breakthrough suits a letter plus supplementary material, while methodological or contested work suits a full article, and the two can be different layers of the same research.

### 根本分歧三：預印本先行定期刊先行 Preprint First versus Journal First

預印本先行嘅最強論證係速度同優先權：將稿件放上 arXiv 可以即刻建立時間戳、俾同行提早俾意見、令冇期刊訂閱嘅人都可以讀。喺快速發展嘅領域，幾個月審稿延遲可能令結果過時，或者令其他團隊重複做同一工作。公開討論仲可以喺正式發表前發現錯誤，某種意義上係更大規模嘅同行評審。

The strongest argument for preprint first is speed and priority: posting on arXiv immediately establishes a timestamp, lets peers comment early, and makes the work readable by those without journal subscriptions. In fast-moving fields, a delay of several months in review can make results stale or lead other teams to duplicate the same work. Public discussion can also catch errors before formal publication, functioning in a sense as peer review at larger scale.

期刊先行嘅最強論證係質量把關同版本穩定：未經審稿嘅預印本可能有錯誤，媒體同非專家容易將佢當成定論；期刊審稿雖然慢，但提供獨立核查、編輯標準同正式引用版本。部分機構或合作協議亦可能對公開時間有要求，唔可以一概而論。實務結論係查清目標期刊嘅預印本政策同合作方協議，通常兩者並行——預印本公開、期刊審稿——係物理學界日益普遍嘅做法，但要清楚標示版本同更新紀錄。

The strongest argument for journal first is quality control and version stability: an unreviewed preprint may contain errors that media and non-specialists treat as settled conclusions, whereas journal review, though slow, provides independent checking, editorial standards, and a formal citable version. Some institutions or collaboration agreements may also impose requirements on disclosure timing, so no universal rule applies. The practical conclusion is to check the target journal's preprint policy and any collaboration agreement; running both in parallel, with a public preprint and journal review, is increasingly common in physics, provided versions and updates are clearly labelled.

## 十個深度問題 Ten Deep Questions

1. 一篇物理論文引言點樣由問題陳述、前人工作、缺口去到貢獻，逐步收窄？
1. How does a physics introduction narrow step by step from problem statement and prior work through the gap to the contribution?
2. 方法部分點解必須詳細到可以重現，最低報告標準應該包括咩？
2. Why must the methods section be detailed enough for replication, and what should minimum reporting standards include?
3. 結果部分點樣安排摘要統計、主要發現、輔助分析同穩健性檢查嘅次序？
3. How should a results section order summary statistics, the main finding, supporting analyses, and robustness checks?
4. 討論部分點解要喺理論脈絡入面解釋結果，而唔係重複描述發現？
4. Why must the discussion interpret results in the context of theory rather than merely describing the findings again?
5. 有效嘅圖注點解要脫離正文都可以獨立理解，應該包含邊啲元素？
5. Why should an effective figure caption stand alone without the main text, and which elements should it contain?
6. 回覆審稿人嘅信點樣逐點有系統咁處理每個關注，同時保持專業語氣？
6. How should a peer-review response letter address each reviewer concern systematically while keeping a professional tone?
7. 一份 LaTeX 稿件嘅參考文獻管理流程點樣設計，先至唔會引用錯亂？
7. How should the bibliography workflow for a LaTeX manuscript be designed so that citations never become tangled?
8. 學位論文點解需要同期刊文章唔同嘅結構，兩者讀者同目的有咩分別？
8. Why does a thesis need a different structure from a journal article, and how do their readers and purposes differ?
9. 一章物理論文點樣由理論、模型、方法、結果去到解釋咁組織先最有說服力？
9. How should a physics thesis chapter be organised from theory, model, and method to results and interpretation for maximum persuasiveness?
10. 圖表質量點樣影響論文接受機會，點樣用繪圖工具達到出版水平？
10. How does figure quality affect the chance of acceptance, and how can plotting tools be used to reach publication standard?

以上十條問題唔係考試題目，而係寫作前嘅檢查清單：如果你答唔出其中一條，通常代表稿件嗰一部分未諗清楚。建議每寫完一節就用對應問題自問一次，例如寫完結果就問自己主要發現係咪第一段已經講明，寫完圖注就遮住正文睇下圖注係咪獨立成立。將問題變成習慣，比起投稿前一次過大改有效得多，因為結構問題越早發現，修改成本越低。

These ten questions are not examination items but a pre-writing checklist: if you cannot answer one of them, that part of the manuscript is probably not yet thought through. After drafting each section, ask yourself the corresponding question; after the results, check whether the main finding is already stated in the first paragraph, and after writing a caption, cover the main text and see whether the caption stands alone. Turning the questions into a habit is far more effective than one large revision before submission, because structural problems are cheaper to fix the earlier they are found.

```mermaid
sequenceDiagram
    participant A as Author
    participant E as Editor
    participant R as Reviewers
    A->>E: Submit manuscript
    E->>R: Send for review
    R-->>E: Reports and recommendation
    E-->>A: Decision letter
    A->>E: Revised manuscript and response
    E-->>A: Accept or further revision
```

## Deep Dive 1：論文與學位論文架構 Paper and Thesis Architecture

期刊論文引言通常用五段漏斗：第一段俾大背景同問題重要性，第二段總結前人工作，第三段指出缺口或矛盾，第四段講本文做咩、用咩方法，第五段俾路線圖。物理引言有兩個額外要求：一係及早交代理論框架，必要時俾關鍵方程式，唔好令讀者估你用邊個模型；二係及早講主要結果，物理讀者習慣先知結論再睇證據，賣關子只會令人唔耐煩。引言唔係文獻綜述，引用要服務缺口論證，唔好將讀過嘅論文逐篇列出嚟充數。

A journal introduction usually follows a five-paragraph funnel: the first paragraph gives the broad context and importance of the problem, the second summarises prior work, the third identifies the gap or contradiction, the fourth states what this paper does and by what method, and the fifth gives a roadmap. Physics introductions have two extra requirements: state the theoretical framework early, with key equations if needed, so readers do not guess which model you use; and state the main result early, because physics readers expect the conclusion before the evidence and suspense only irritates them. The introduction is not a literature review, and citations must serve the gap argument rather than listing everything you have read.

方法部分嘅標準係「有能力嘅同行照住做可以重現」。實驗工作要交代樣品、儀器型號、校準程序、量度條件同樣本量；計算工作要交代演算法、程式版本、參數、初始條件同驗證方法。常見錯誤係寫「用標準方法處理」而唔俾引用或細節，或者俾咗參數但冇講點揀。記住方法唔係實驗日誌，唔使交代每一次失敗，但影響結果嘅選擇——例如數據篩選準則——必須披露，否則讀者無法判斷偏差。

The standard for the methods section is that a competent peer could reproduce the work by following it. Experimental work must report samples, instrument models, calibration procedures, measurement conditions, and sample size; computational work must report the algorithm, code version, parameters, initial conditions, and validation method. A common error is writing that data were processed by standard methods without citation or detail, or giving parameters without saying how they were chosen. Remember that methods are not a laboratory diary and need not report every failure, but choices that affect the result, such as data-selection criteria, must be disclosed or the reader cannot judge bias.

結果部分要先講頭條結果，再系統呈現證據。次序通常係：主要發現連效應大小同不確定度，之後係支持分析，最後係穩健性檢查，例如換子樣本、換模型設定、換分析方法結果係咪一致。切忌只報顯著性而唔報效應大小，因為樣本夠大時微小效應都可以顯著；亦切忌喺結果部分偷偷加入解釋，解釋留俾討論，結果只講見到咩。圖表要喺正文被引用同解讀，唔好掉低一幅圖唔講就跳去下一節。

The results section should state the headline result first and then present evidence systematically. A typical order is the main finding with effect size and uncertainty, then supporting analyses, and finally robustness checks such as whether the result survives different subsamples, model settings, or analysis methods. Never report significance without effect size, because with a large enough sample even a tiny effect can be significant, and never smuggle interpretation into the results; interpretation belongs in the discussion, while results state what was seen. Every figure and table must be cited and interpreted in the text rather than dropped in without comment before moving on.

討論部分嘅任務係回答「咩意思」：先用一段總結主要發現，跟住同理論同前人工作比較，解釋意外結果，承認局限，最後講更廣含義同未來工作。討論最常見嘅失敗係重複結果，或者過度宣稱——數據只支持特定條件下嘅結論，討論卻講到普遍定律。誠實嘅局限段落唔會削弱論文，反而顯示作者知道證據邊界；審稿人最唔信任嘅係完全冇局限、乜都完美嘅稿件。

The task of the discussion is to answer what it means: summarise the main findings in one paragraph, compare them with theory and prior work, explain unexpected results, acknowledge limitations, and close with broader implications and future work. The most common failures are repeating the results or overclaiming, where data support a conclusion only under specific conditions but the discussion speaks of a universal law. An honest limitations paragraph does not weaken a paper; it shows the authors know the boundary of their evidence, and referees distrust most the manuscript with no limitations in which everything is perfect.

學位論文同期刊文章嘅分別在於目的：期刊文章向領域報告一個結果，學位論文要向考官證明作者具備獨立研究能力。所以論文要展示文獻掌握、方法選擇理由、失敗嘗試嘅學習同長篇推導，呢啲喺期刊文章會被刪走。典型物理論文結構係引言、理論、方法、結果、討論、結論，章節長度視乎工作性質，唔好盲目跟頁數。寫作時間表要倒推：理論同方法章可以早寫，結果章隨數據累積寫，留足幾個月俾全稿修訂同答辯準備，唔好將寫作壓到最後一刻。

A thesis differs from a journal article in purpose: the article reports a result to the field, whereas the thesis must convince examiners that the author can conduct independent research. The thesis therefore displays command of the literature, reasons for method choices, lessons from failed attempts, and long derivations that a journal article would delete. A typical physics thesis runs introduction, theory, methods, results, discussion, and conclusion, with chapter lengths depending on the nature of the work rather than fixed page counts. Plan the writing schedule backwards: theory and methods chapters can be written early, results chapters as data accumulate, and several months must be reserved for full revision and defence preparation instead of compressing all writing into the final moment.

```mermaid
gantt
    title Thesis writing timeline
    dateFormat YYYY-MM-DD
    section Early
    Theory chapter draft :a1, 2026-01-01, 60d
    Methods chapter draft :a2, after a1, 45d
    section Middle
    Results chapters :a3, after a2, 90d
    section Late
    Full revision :a4, after a3, 60d
    Defence preparation :a5, after a4, 30d
```

## Deep Dive 2：段落邏輯與方程式、圖、表 Paragraph Logic, Equations, Figures, and Tables

段落邏輯嘅核心係句子之間嘅關係要明示。英文學術寫作常用已知到新知嘅資訊流：句子開頭接住上一句已知嘅嘢，句尾俾新資訊，下一句再接住。連接詞要準確使用，「然而」表示轉折、「因此」表示推論、「例如」表示舉例，亂用連接詞會令邏輯睇落成立其實唔成立。Hyland (2000) 指出學術寫作大量使用引導讀者嘅元話語，例如「值得注意」「總括而言」，呢啲詞唔係裝飾，而係幫讀者跟住論證地圖。

The core of paragraph logic is that relations between sentences must be explicit. English academic writing often uses a given-to-new information flow: a sentence opens by picking up what the previous sentence established, ends with new information, and the next sentence picks that up in turn. Connectives must be precise, with however marking contrast, therefore marking inference, and for example marking illustration; careless connectives make logic look valid when it is not. Hyland (2000) showed that academic writing makes heavy use of metadiscourse that guides the reader, such as it is worth noting and in summary, and these phrases are not decoration but help the reader follow the map of the argument.

方程式喺正文入面要當句子一部分咁寫：方程之前交代目的，例如「系統哈密頓量寫作」，方程之後逐個解釋符號同假設，唔好掉低一條公式就走。編號只俾之後會引用嘅方程，引用時用自動交叉引用而唔係手打編號。符號要全篇一致，同一字母唔好喺唔同章節代表唔同量；單位要用國際單位制，數值同單位之間留適當間距。推導長嘅時候，將關鍵步驟放正文、代數細節放附錄，讀者先可以跟住物理思路而唔係淹沒喺運算入面。

Equations in the main text should be written as part of sentences: before the equation state its purpose, as in the system Hamiltonian is written as, and after it explain each symbol and assumption rather than dropping a formula and moving on. Number only equations that will be cited later, and cite them with automatic cross-references instead of typed numbers. Symbols must be consistent throughout, with one letter never representing different quantities in different chapters; units should follow the International System with proper spacing between value and unit. For long derivations, put key steps in the main text and algebraic detail in an appendix so readers can follow the physical reasoning instead of drowning in manipulation.

圖嘅原則可以歸納為 Tufte (1983) 嘅數據墨水比：圖入面每一滴墨都應該承載資訊，裝飾性格線、三維效果、彩虹色階通常只會干擾。物理圖基本要求係軸有標籤同單位、數據點有誤差棒、多組數據有圖例、色階對色盲友善。圖注要獨立成立：講明畫咩、樣本或條件係咩、誤差棒代表咩、主要結論係咩。讀者經常先睇圖再決定睇唔睇正文，一幅自明嘅圖係最好嘅廣告。

Figure principles can be summarised by the data-ink ratio of Tufte (1983): every drop of ink in a figure should carry information, while decorative grids, three-dimensional effects, and rainbow colour scales usually only interfere. Basic requirements for physics figures are labelled axes with units, error bars on data points, legends for multiple datasets, and colour scales friendly to colour-blind readers. The caption must stand alone, stating what is plotted, what the sample or conditions are, what the error bars represent, and what the main conclusion is. Readers often look at figures before deciding whether to read the text, so a self-explanatory figure is the best advertisement.

表格同圖嘅分工係：圖展示趨勢同關係，表俾精確數值比較。表格設計要避免過多小數位，數值精度要同不確定度匹配；欄位標題要連單位；重要比較可以用粗體或註腳標示，但唔好用顏色做唯一區分。唔好將同一組數據同時用圖同表重複呈現，除非精確數值本身係重點。以下說明性模型提醒，圖表資訊價值取決於佢減少讀者幾多不確定性，而唔係塞入幾多數字。

Tables and figures divide labour as follows: figures show trends and relations, while tables give precise numerical comparison. Table design should avoid excessive decimal places, with numerical precision matched to the uncertainty; column headings should include units; and important comparisons may be marked with bold type or footnotes, but colour should never be the only distinction. Do not present the same dataset as both figure and table unless the exact values are themselves the point. The illustrative model below is a reminder that the information value of a display depends on how much reader uncertainty it removes, not on how many numbers are crammed in.

$$V_{\text{illustrative}} = \frac{\Delta U_{\text{reader}}}{T_{\text{reading}}}, \quad \Delta U=\text{uncertainty removed},\ T=\text{reading time}$$

| 展示方式 Display | 適合用途 Best use | 常見錯誤 Common error |
|---|---|---|
| 折線圖 Line plot | 連續變量趨勢 | 軸冇單位 |
| 散點圖 Scatter | 相關與擬合 | 冇誤差棒 |
| 熱圖 Heatmap | 二維參數空間 | 色階誤導 |
| 表格 Table | 精確數值比較 | 小數位過多 |
| 示意圖 Schematic | 裝置與流程 | 標籤太細 |

```mermaid
flowchart LR
    A[Raw data] --> B[Clean and calibrate]
    B --> C[Plot with uncertainty]
    C --> D[Caption that stands alone]
    D --> E[Interpret in main text]
    E --> F{Reader can verify claim}
    F -->|No| C
    F -->|Yes| G[Keep in manuscript]
```

## Deep Dive 3：摘要、文獻綜合與引用 Abstracts, Literature Synthesis, and Citation

摘要係全文被讀得最多嘅部分，結構要齊四要素：問題、方法、結果、意義。好摘要第一句講問題同缺口，第二句講方法，之後俾主要結果連數字同不確定度，最後一句講含義。切忌喺摘要寫正文冇嘅結論，亦切忌淨係寫「本文研究咗某問題並得到有趣結果」呢類冇資訊句子。摘要通常最後先寫，因為要等全文結論定咗先濃縮得到；寫完之後逐句核對，確保每個數字同主張都喺正文有出處。

The abstract is the most-read part of the paper and needs four elements: problem, method, result, and significance. A good abstract states the problem and gap in the first sentence, the method in the second, then the main result with numbers and uncertainty, and finally the implication. Never put conclusions in the abstract that are absent from the main text, and never write information-free sentences claiming only that an interesting result was obtained. The abstract is usually written last, because it can be condensed only once the conclusions are settled; afterwards, check sentence by sentence that every number and claim has a source in the main text.

文獻綜合唔係逐篇摘要，而係按論點組織前人工作。弱寫法係「甲做咗呢樣，乙做咗嗰樣，丙做咗另一樣」，讀者睇唔到邊個同意邊個、證據邊邊強。強寫法係先提出一個判斷，例如「現有量度喺低溫區一致，但高溫區出現系統性分歧」，跟住引用支持同反對嘅研究，最後指出分歧可能源於邊個假設。Glasman-Deal (2010) 強調科學寫作要俾讀者睇到作者嘅評價，而唔係中立搬運文獻。綜合嘅產出應該係一個缺口，順理成章引出本文貢獻。

Literature synthesis is not a series of summaries but organises prior work by argument. Weak writing reports that one group did this, another did that, and a third did something else, leaving the reader unable to see who agrees with whom or which evidence is stronger. Strong writing opens with a judgement, for example that existing measurements agree at low temperature but diverge systematically at high temperature, then cites supporting and opposing studies, and finally identifies which assumption may explain the divergence. Glasman-Deal (2010) stressed that scientific writing should show the author's evaluation rather than neutrally transporting the literature. The output of synthesis should be a gap that leads naturally to the contribution of the present paper.

引用有三個功能：歸屬、證據同定位。歸屬係俾返原作者功勞，證據係支持你嘅主張，定位係俾讀者搵得返原文。引用風格——數字制、作者年份制、腳註制——由期刊決定，作者責任係全篇一致同準確，唔好自己發明格式。引用要貼近主張，唔好一段尾堆十個引用令人唔知邊個支持邊句；亦唔好引用你冇讀過嘅二手描述，重要文獻要睇原文。Booth (2016) 等人喺研究寫作指南入面提醒，引用係同前人對話，唔係裝飾門面。

Citation serves three functions: attribution, evidence, and location. Attribution gives credit to the original authors, evidence supports your claim, and location lets the reader find the source. Citation style, whether numeric, author-year, or footnotes, is set by the journal, and the author's duty is consistency and accuracy throughout rather than inventing a format. Citations should sit close to the claim they support instead of piling ten references at the end of a paragraph so nobody knows which supports which sentence, and you should not cite second-hand descriptions of work you have not read; important literature must be read in the original. Booth (2016) and co-authors remind writers in their research guide that citation is a conversation with predecessors, not window dressing.

引用覆蓋可以用一個說明性形式模型嚟自我檢查：每個關鍵主張至少要有一個直接來源，每個方法選擇要有依據，每個數字要有出處。模型唔係要求引用越多越好，過度引用同樣有害，會掩蓋作者自己嘅判斷；目標係關鍵位置唔缺引用，無關位置唔堆引用。

Citation coverage can be self-checked with an illustrative formal model: every key claim needs at least one direct source, every method choice needs a justification, and every number needs a provenance. The model does not demand more citations without limit, because over-citation is also harmful and hides the author's own judgement; the goal is no missing citations at key points and no piled citations at irrelevant points.

$$C_{\text{illustrative}} = \frac{N_{\text{key claims with source}}}{N_{\text{key claims}}}, \quad \text{target } C \to 1 \text{ without padding}$$

```mermaid
mindmap
  root((Literature synthesis))
    Agreements
      Shared results
      Robust methods
    Disagreements
      Conflicting data
      Different assumptions
    Gaps
      Untested regime
      Missing uncertainty
    Contribution
      This paper
```

## Deep Dive 4：編輯流程與避免剽竊 Editing Workflow and Avoiding Plagiarism

編輯要分輪做，唔好一輪同時改結構、邏輯、語言同格式，因為改句子會掩蓋結構問題，改格式又浪費喺之後會刪嘅段落。建議次序係：第一輪結構，檢查章節同段落次序；第二輪邏輯，檢查主張同證據對應；第三輪語言，改句子長度同用詞；第四輪格式，處理引用、編號同期刊要求。Alley (1996) 強調科學寫作嘅清晰度嚟自反覆修訂，初稿嘅任務係將想法倒出嚟，唔係一次過完美。每一輪之間最好隔一段時間，或者俾同事讀，距離會令你睇到自己默認咗但冇寫出嚟嘅假設。

Editing should proceed in rounds rather than fixing structure, logic, language, and format at once, because sentence edits hide structural problems and formatting is wasted on paragraphs that will later be deleted. A recommended order is structure first, checking section and paragraph order; logic second, checking the match between claims and evidence; language third, fixing sentence length and word choice; and format fourth, handling citations, numbering, and journal requirements. Alley (1996) emphasised that clarity in scientific writing comes from repeated revision, and the job of a first draft is to get ideas out rather than to be perfect at once. Leave time between rounds or ask a colleague to read, because distance reveals assumptions you took for granted but never wrote down.

語言編輯有幾個高回報動作：刪走冗詞，例如將「由於以下事實」改成「因為」；將名詞化改返動詞，例如「進行量度」改「量度」；長句拆短，一句一個主要意思；術語前後一致，唔好為咗避免重複而換同義詞，科學寫作入面重複術語係清晰，唔係文筆差。Pinker (2014) 提醒寫作者要克服「知識詛咒」，即係假設讀者同你知得一樣多；每個縮寫第一次出現要全寫，每個符號要定義，正係對抗知識詛咒嘅具體做法。

Language editing has several high-return moves: delete redundant phrases, turning nominalisations back into verbs, splitting long sentences so each carries one main idea, and keeping terminology consistent instead of varying synonyms to avoid repetition, because in scientific writing repeating a term is clarity rather than poor style. Pinker (2014) warned writers against the curse of knowledge, the assumption that readers know as much as you do; spelling out every abbreviation at first use and defining every symbol are concrete defences against that curse.

剽竊嘅定義係將他人文字、想法、數據或結構當成自己嘅呈現，唔論有意定無意。避免方法係做筆記時就分清原文、轉述同自己想法，引用時俾足出處，轉述要真正用自己句式重組而唔係換幾個字。自我剽竊同樣要避免：重用自己已發表嘅文字、圖或數據，要披露並按期刊政策處理，學位論文引用自己論文亦要講明。唔肯定邊界時，寧可多引用、多披露，編輯同考官對誠實披露嘅容忍度遠高過對隱瞞嘅容忍度。

Plagiarism is presenting another person's words, ideas, data, or structure as your own, whether intentionally or not. Avoidance begins in note-taking, by separating quotation, paraphrase, and your own ideas, giving full sources when citing, and genuinely restructuring paraphrases in your own sentences rather than swapping a few words. Self-plagiarism must also be avoided: reusing your own published text, figures, or data requires disclosure and handling according to journal policy, and a thesis that draws on your own papers must say so. When the boundary is uncertain, cite and disclose more rather than less, because editors and examiners tolerate honest disclosure far more than concealment.

修訂收斂可以用說明性模型理解：每一輪編輯應該減少問題數量，但邊際收益遞減，去到某個位要停低投稿或交俾導師，唔好無限打磨。判斷停止點嘅標準係結構同邏輯問題已清，只剩口味問題；繼續改只會引入新錯誤。版本控制工具可以記錄每一輪修改，令你隨時回退，亦方便同合作者合併修改，唔使靠檔案名加日期加「最終版」嚟管理。

Revision convergence can be understood through an illustrative model: each editing round should reduce the number of problems, but with diminishing returns, and at some point you must stop and submit or hand the draft to your supervisor instead of polishing forever. The stopping criterion is that structural and logical problems are cleared and only matters of taste remain, since further changes only introduce new errors. Version control records each round of changes so you can roll back at any time and merge collaborators' edits, instead of managing files by appending dates and final-version labels to filenames.

$$P_{k+1}^{\text{illustrative}} = \alpha P_k, \quad 0<\alpha<1,\ k=\text{editing round}$$

```mermaid
stateDiagram-v2
    [*] --> Structure
    Structure --> Logic: order fixed
    Logic --> Language: claims matched
    Language --> Format: sentences clear
    Format --> Submission: checks passed
    Logic --> Structure: major gap found
    Submission --> [*]
```

## Deep Dive 5：LaTeX 實務與回覆審稿 LaTeX Practice and Responding to Reviewers

LaTeX 實務嘅核心係將內容同格式分開：你寫結構——章節、方程、圖、表、引用——模板負責外觀。投稿物理期刊常用期刊提供嘅文件類別，例如美國物理學會期刊嘅 REVTeX，唔好自己手調邊距同字體去模仿期刊版式。常用套件包括處理數學嘅 amsmath、插圖嘅 graphicx、超連結嘅 hyperref 同引用管理工具；套件唔係越多越好，每加一個都要知佢做咩，衝突嘅套件係編譯失敗嘅常見原因。

The core of LaTeX practice is separating content from format: you write structure such as sections, equations, figures, tables, and citations, while the template handles appearance. Physics submissions commonly use journal-supplied document classes such as REVTeX for American Physical Society journals, and you should not hand-tune margins and fonts to imitate journal layout. Common packages include amsmath for mathematics, graphicx for figures, hyperref for links, and citation-management tools; more packages are not better, because each addition should have a known purpose and package conflicts are a common cause of compilation failure.

參考文獻管理要用資料庫而唔係手打：用 BibTeX 或 biblatex 格式儲存條目，配合文獻管理軟件收集同去重，正文用引用鍵插入，格式由樣式檔自動產生。引用鍵要有規律，例如作者加年份加關鍵詞，方便自己記同合作者理解。投稿前檢查引用係咪全部解析、條目係咪齊全、預印本有冇更新成正式出版版本。手打參考文獻係錯誤溫床，一個字母錯就令讀者搵唔到原文。

Bibliography management should use a database rather than hand typing: store entries in BibTeX or biblatex format, collect and deduplicate them with reference-management software, insert citation keys in the text, and let the style file generate the format automatically. Citation keys should follow a pattern such as author plus year plus keyword so that you and collaborators can remember them. Before submission, check that every citation resolves, every entry is complete, and preprints have been updated to their formally published versions where applicable. Hand-typed bibliographies are a breeding ground for errors, and one wrong letter can prevent readers from finding the source.

以下程式碼示範一份物理稿件嘅骨架：文件類別、套件、方程、圖同引用點樣配合。重點唔係背誦指令，而係理解標籤同交叉引用點樣自動維護編號，令你插入新圖新方程時唔使手改全篇編號。圖檔優先用向量格式保存線條同文字，照片或熱圖先用高解析度點陣格式，檔名要表意，唔好用無意義編號堆滿資料夾。

The code below shows the skeleton of a physics manuscript: how the document class, packages, equations, figures, and citations fit together. The point is not memorising commands but understanding how labels and cross-references maintain numbering automatically, so inserting a new figure or equation does not require hand-editing numbers throughout. Figure files should prefer vector formats for lines and text, reserving high-resolution raster formats for photographs or heatmaps, and filenames should be meaningful rather than meaningless numbers filling a folder.

```latex
\documentclass[aps,prl,twocolumn]{revtex4-2}
\usepackage{amsmath,amssymb,graphicx,hyperref}
\begin{document}
\title{Temperature dependence of the reaction rate}
\author{A. Author}
\begin{abstract}
We measure the rate between 200 and 800 K and find
systematic deviation from the classical model.
\end{abstract}
\maketitle
\section{Introduction}
The rate follows Eq.~\eqref{eq:rate} in the classical limit.
\begin{equation}
  k(T) = A \exp\!\left(-\frac{E_a}{k_B T}\right)
  \label{eq:rate}
\end{equation}
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.9\linewidth]{fig-rate.pdf}
  \caption{\label{fig:rate}Measured rate versus temperature.
  Error bars show one standard deviation.}
\end{figure}
\bibliography{refs}
\end{document}
```

回覆審稿人係一種獨立文體：逐點引用原評語，表明同意定唔同意，講明改咗邊度，必要時引用修改後文字。同意就真改，唔好口頭同意但稿件冇變；唔同意就俾證據同理由，語氣保持專業，唔好攻擊審稿人。審稿人誤解你嘅地方，通常代表稿件寫得唔夠清楚，就算你有道理，都應該改寫嗰段令下一個讀者唔會同樣誤解。編輯睇回覆信嘅方式，係判斷作者係咪認真處理批評，呢封信寫得好壞可以直接影響接受與否。

Responding to reviewers is a genre of its own: quote each comment point by point, state whether you agree, say exactly what was changed and where, and quote the revised text when helpful. If you agree, actually make the change rather than agreeing verbally while the manuscript stays the same; if you disagree, give evidence and reasons in a professional tone without attacking the reviewer. Where a reviewer misunderstood you, the manuscript was usually unclear, and even if you are right you should rewrite that passage so the next reader does not misunderstand in the same way. Editors read the response letter to judge whether the authors took criticism seriously, and its quality can directly affect acceptance.

```mermaid
flowchart TD
    A[Reviewer comment] --> B{Agree}
    B -->|Yes| C[Revise manuscript]
    B -->|No| D[Prepare evidence]
    C --> E[Quote change and location]
    D --> F[Explain politely with citations]
    E --> G[Response letter]
    F --> G
    G --> H[Resubmit]
```

不確定度報告係物理寫作嘅試金石，以下說明性模型提醒統計同系統不確定度要分開交代再合成。只報統計誤差會令結果睇落比實際精確，審稿人會追問系統來源；合成方法同假設——例如獨立性——亦要講明，唔好俾一個冇出處嘅總誤差數字。

Uncertainty reporting is a touchstone of physics writing, and the illustrative model below is a reminder that statistical and systematic uncertainties must be reported separately before being combined. Reporting only statistical error makes results look more precise than they are and invites referee questions about systematic sources; the combination method and its assumptions, such as independence, must also be stated instead of giving a total error with no provenance.

$$\delta_{\text{tot}}^{\text{illustrative}} = \sqrt{\delta_{\text{stat}}^2 + \delta_{\text{sys}}^2}$$

## 詳細解答 Detailed Solutions

### 詳解 1：改寫空泛引言段落

原句「溫度影響反應速率，好多研究做過，我哋做咗新研究」嘅問題係冇具體背景、冇命名前人工作、冇缺口、冇貢獻。改寫要補齊四樣：先講溫度依賴點解重要，再講經典模型成功之處，跟住指出高溫區嘅系統性偏差，最後講本文模型同適用範圍。改寫練習嘅重點唔係加形容詞，而係加資訊：邊個模型、邊個溫區、邊種偏差、本文解決咩。每加一句都要問，呢句俾咗讀者咩新資訊。

The problem with the sentence stating that temperature affects reaction rates, many studies exist, and we did a new study is that it has no specific context, no named prior work, no gap, and no contribution. A rewrite must supply all four: why the temperature dependence matters, where the classical model succeeds, the systematic deviation at high temperature, and the model and range of applicability offered here. The point of the exercise is not adding adjectives but adding information: which model, which temperature range, what kind of deviation, and what this paper resolves. For every added sentence, ask what new information it gives the reader.

改寫示範：「反應速率嘅溫度依賴係大氣化學同燃燒模型嘅基礎。經典活化速率理論喺平衡條件下表現良好，但高溫實驗顯示系統性偏差，提示量子隧穿效應唔可以忽略。本文提出包含核隧穿修正嘅模型，並喺 200 至 800 K 範圍驗證其預測。」呢段每句都有功能，讀者即刻知問題、缺口同貢獻。練習時用自己研究題目寫一段同樣結構，寫完遮住正文，檢查三句係咪分別答到背景、缺口、貢獻。

A model rewrite reads: the temperature dependence of reaction rates underlies models in atmospheric chemistry and combustion; classical activated-rate theory performs well near equilibrium, but high-temperature experiments show systematic deviations suggesting that quantum tunnelling cannot be ignored; this paper proposes a model with a nuclear-tunnelling correction and validates its predictions between 200 and 800 K. Every sentence has a function, and the reader immediately knows the problem, gap, and contribution. As an exercise, write a paragraph with the same structure on your own topic, then check whether the three sentences answer background, gap, and contribution respectively.

### 詳解 2：設計引言漏斗大綱

俾定一個題目，設計引言大綱嘅方法係先寫五個段落嘅主題句，唔好一開始就寫全文。第一句講領域重要性，第二句總結前人共識，第三句指出矛盾或未測溫區，第四句講本文方法同主要結果，第五句講文章結構。主題句寫唔出，通常代表缺口未諗清楚，要返去讀文獻而唔係硬寫。大綱階段仲要決定邊啲引用放邊段，避免寫到一半先發現關鍵文獻冇位置。

Given a topic, the way to design an introduction outline is to write the five topic sentences first rather than drafting the whole text at once. The first states the importance of the field, the second summarises prior consensus, the third identifies a contradiction or untested regime, the fourth gives the method and main result of this paper, and the fifth outlines the article structure. If a topic sentence cannot be written, the gap is usually not yet clear and you should return to the literature instead of forcing prose. At the outline stage, also decide which citations belong in which paragraph so that key literature is not left homeless halfway through drafting.

練習：揀一篇你熟悉嘅論文，逆向工程佢引言，將每段壓縮成一句主題句，再判斷邊段係背景、邊段係缺口、邊段係貢獻。如果壓縮唔到，唔係你閱讀能力差，而可能係嗰段本身功能混亂——呢個判斷力正係編輯自己稿件時需要嘅。將逆向工程做十篇，你寫引言時自然會跟住漏斗走。

Exercise: choose a paper you know well and reverse-engineer its introduction by compressing each paragraph into one topic sentence, then judge which paragraph is background, which is the gap, and which is the contribution. If compression fails, the cause may be a functionally confused paragraph rather than weak reading on your part, and that judgement is exactly what you need when editing your own manuscript. After reverse-engineering ten papers, you will follow the funnel naturally when writing introductions.

### 詳解 3：方法部分最低報告清單

方法部分最低清單包括：研究對象或樣本、儀器或程式版本、關鍵參數同選擇理由、校準或驗證程序、數據篩選準則、樣本量同不確定度估計方法。寫完之後做「重現測試」：假設自己係外校研究者，淨係睇方法部分，列出你重做時會卡住嘅問題，逐條補返。卡住嘅問題通常係參數冇俾、版本冇講、篩選準則含糊，呢啲正係審稿人會問嘅。

A minimum checklist for the methods section includes the object or sample studied, instrument or code version, key parameters with reasons for their choice, calibration or validation procedures, data-selection criteria, sample size, and the method for estimating uncertainty. After drafting, run a replication test: imagine yourself as a researcher at another institution with only the methods section, list every point where you would get stuck, and fill each gap. Sticking points are usually missing parameters, unstated versions, or vague selection criteria, which are exactly what referees will ask about.

改寫練習：「數據用標準程序處理」改成「原始訊號先用參考儀器校準，之後以三倍標準差準則剔除異常點，剔除比例為百分之二，最後用最小二乘擬合提取參數」。改寫後每個步驟都可核查，讀者可以質疑準則但唔會唔知你做咗咩。透明唔保證正確，但唔透明連討論正確嘅機會都冇。

Rewrite exercise: change the claim that data were processed by standard procedures into a statement that raw signals were first calibrated against a reference instrument, outliers were then removed by a three-standard-deviation criterion removing two percent of points, and parameters were finally extracted by least-squares fitting. After the rewrite every step is checkable; readers may challenge the criteria but cannot wonder what you did. Transparency does not guarantee correctness, but opacity removes even the chance to discuss correctness.

### 詳解 4：結果次序與效應大小

結果部分次序嘅原則係由重要到次要、由主要到輔助：先頭條結果連效應大小同信賴區間，再支持分析，最後穩健性檢查。只報顯著性嘅問題係，顯著唔等於重要，大樣本可以令微不足道嘅效應顯著；效應大小先話俾讀者知物理上值唔值得關心。穩健性檢查唔係裝飾，佢回答「換個合理做法，結論仲喺唔喺度」，係說服懷疑者嘅關鍵證據。

The ordering principle for results runs from important to secondary and from primary to supporting: headline result with effect size and confidence interval first, then supporting analyses, and finally robustness checks. Reporting only significance is a problem because significant does not mean important, and a large sample can make a trivial effect significant; effect size tells the reader whether the result matters physically. Robustness checks are not decoration; they answer whether the conclusion survives a different reasonable procedure, which is the key evidence for persuading sceptics.

改寫練習：「結果顯著，證明方法有效」改成「處理組速率比對照組高百分之十八，九成半信賴區間為百分之九至百分之二十七，換用另一分析方法後估計為百分之十六」。改寫後讀者知效應有幾大、幾唔確定、幾穩健。練習時將自己結果段落入面每個「顯著」都換成效應大小加區間，睇下段落係咪即刻變得可信。

Rewrite exercise: change the claim that the result is significant and proves the method works into a statement that the treatment group rate exceeds the control by eighteen percent, with a ninety-five percent confidence interval from nine to twenty-seven percent, and that an alternative analysis gives sixteen percent. After the rewrite the reader knows how large the effect is, how uncertain it is, and how robust it is. As practice, replace every use of significant in your own results paragraph with an effect size plus interval and see whether the paragraph immediately becomes more credible.

### 詳解 5：討論唔重複結果

討論同結果嘅分工係：結果講見到咩，討論講咩意思。檢查方法係將討論每句分類，凡係純描述數據嘅句子應該搬返結果，討論只保留比較、解釋、局限同意義。討論開頭用一段總結發現係合理嘅，但之後要即刻進入同理論比較，唔好將結果逐項再講一次。意外結果要正面處理，提出可能解釋同點樣驗證，迴避只會令審稿人更懷疑。

The division of labour between discussion and results is that results state what was seen and discussion states what it means. A checking method is to classify every discussion sentence: purely descriptive sentences belong back in the results, while the discussion keeps only comparison, interpretation, limitations, and significance. Opening the discussion with one summary paragraph is reasonable, but it must move immediately into comparison with theory rather than recounting the results item by item. Unexpected results should be faced directly with possible explanations and ways to test them, because evasion only deepens referee suspicion.

改寫練習：「我哋量度到速率上升百分之十八」係結果句；「上升幅度大過經典模型預測，提示隧穿修正喺呢個溫區已經重要，但樣本量有限，未能排除表面效應」係討論句，因為佢比較、解釋同承認局限。練習時將自己討論段落逐句標籤，描述句比例太高就重寫。

Rewrite exercise: the statement that we measured an eighteen percent rate increase is a results sentence, whereas the statement that the increase exceeds the classical prediction, suggesting tunnelling corrections already matter in this range, although limited sample size cannot exclude surface effects, is a discussion sentence because it compares, interprets, and acknowledges a limitation. As practice, label each sentence in your own discussion paragraph and rewrite it if descriptive sentences dominate.

### 詳解 6：圖注重寫練習

弱圖注「圖一：結果」冇俾任何資訊。強圖注要包含四樣：畫咩量對咩量、條件或樣本係咩、誤差棒代表咩、主要結論係咩。改寫示範：「速率對溫度嘅量度，實線為包含隧穿修正嘅模型，虛線為經典模型；誤差棒為一個標準差；高溫區數據系統性高過經典預測。」讀者唔睇正文都知圖講咩、點解重要。圖注唔好重複軸標籤已經講咗嘅嘢，要補軸講唔到嘅條件同結論。

A weak caption that merely labels a figure as results gives no information. A strong caption contains four things: what quantity is plotted against what, what the conditions or sample are, what the error bars represent, and what the main conclusion is. A model rewrite states that the measured rate is plotted against temperature, the solid line is the model with tunnelling correction and the dashed line the classical model, error bars show one standard deviation, and high-temperature data lie systematically above the classical prediction. The reader knows what the figure shows and why it matters without the main text. Captions should not repeat what axis labels already say; they should add the conditions and conclusion that axes cannot convey.

圖本身嘅檢查清單包括軸標籤連單位、誤差棒、圖例、字體大小喺印刷尺寸下可讀、色階對色盲友善。練習：將一幅舊圖縮到期刊欄寬，列印出嚟睇標籤係咪讀到，讀唔到就加大字體同線寬。好多圖喺螢幕全屏好靚，縮到欄寬就變成一團墨，投稿前必須用最終尺寸檢查。

A checklist for the figure itself includes axis labels with units, error bars, a legend, font sizes readable at print size, and a colour scale friendly to colour-blind readers. Exercise: shrink an old figure to journal column width, print it, and check whether labels remain readable; if not, increase font size and line width. Many figures look beautiful full-screen but become a blob of ink at column width, so checking at final size before submission is essential.

### 詳解 7：回覆審稿人系統不確定度質疑

審稿人話「作者冇討論系統不確定度」，正確回覆唔係辯解，而係承認、補做、報告。回覆結構係：多謝指出，同意原稿不足，新增一節量化各系統來源，俾合成數值，講明圖表已更新。示範數字：校準不確定度百分之二、溫度穩定性百分之一、樣品製備百分之三，獨立假設下合成約百分之三點七。俾得出數字同方法，先證明你真係做咗，唔係寫幾句空話敷衍。

When a reviewer says the authors do not discuss systematic uncertainty, the correct response is not to argue but to acknowledge, do the work, and report it. The response structure thanks the reviewer, agrees the original was insufficient, adds a section quantifying each systematic source, gives the combined value, and states that figures have been updated. Example numbers are two percent from calibration, one percent from temperature stability, and three percent from sample preparation, combining to about three point seven percent under an independence assumption. Giving numbers and method proves the work was done rather than offering empty words.

語氣同證據同樣重要：唔好寫「審稿人誤解咗」，要寫「原稿表達唔清，我哋已改寫」。就算審稿人真係錯，都要用證據禮貌糾正，俾編輯睇到你專業。練習：揀一條你覺得唔公平嘅批評，寫一段回覆，要求自己唔用任何攻擊字眼，只用證據同修改位置說話。

Tone matters as much as evidence: do not write that the reviewer misunderstood; write that the original expression was unclear and has been rewritten. Even when a reviewer is genuinely wrong, correct the point politely with evidence so the editor sees professionalism. Exercise: choose a criticism you consider unfair and draft a response that uses no attacking language, speaking only through evidence and the location of changes.

### 詳解 8：摘要四要素改寫

弱摘要「本文研究反應速率，得到有趣結果，對未來研究有啟示」四要素全缺。改寫要逐要素補：問題係經典模型高溫區偏差，方法係量度加模型修正，結果係偏差幅度連不確定度，意義係燃燒模型需要修正。摘要字數有限，每句都要有資訊密度，刪走「有趣」「重要」呢類冇內容形容詞，換成數字同具體主張。寫完摘要，逐句對返正文，確保冇誇大。

A weak abstract claiming only that reaction rates were studied with interesting results and implications for future work lacks all four elements. The rewrite supplies each one: the problem is the classical model deviation at high temperature, the method is measurement plus model correction, the result is the deviation magnitude with uncertainty, and the significance is that combustion models need revision. Abstract word limits demand information density in every sentence, so delete content-free adjectives such as interesting and important and replace them with numbers and concrete claims. After drafting, check each sentence against the main text to ensure nothing is exaggerated.

練習：將自己一篇稿嘅摘要標籤四要素，缺邊樣補邊樣，之後數下有幾多個數字；冇數字嘅摘要通常代表結果未寫實。摘要最後寫、投稿前再寫一次，係好多有經驗作者嘅習慣，因為全文修訂後結論可能已經變咗。

Exercise: label the four elements in the abstract of one of your drafts, supply whichever is missing, and then count the numbers; an abstract without numbers usually means the result has not been made concrete. Writing the abstract last and rewriting it before submission is a habit of many experienced authors, because conclusions may have changed during revision of the full text.

### 詳解 9：文獻綜合由羅列變論證

羅列式文獻段落逐篇講邊個做咗咩，讀者要自己拼湊邊個同意邊個。論證式寫法先俾判斷，再分組引用：支持組、反對組、方法差異組，最後指出未解決分歧同本文位置。改寫關鍵係加評價句，例如「兩組量度喺低溫一致，分歧只出現喺高溫，提示問題出喺高溫假設而非量度本身」。評價句係作者聲音，冇評價就冇綜合，只有目錄。

A listing-style literature paragraph reports what each group did in turn, leaving readers to piece together who agrees with whom. An argumentative style gives a judgement first and then groups citations into supporting studies, opposing studies, and methodological differences, finally identifying the unresolved disagreement and the position of the present paper. The key to rewriting is adding evaluative sentences, for example that two sets of measurements agree at low temperature and diverge only at high temperature, suggesting the problem lies in a high-temperature assumption rather than the measurement itself. Evaluative sentences are the author's voice; without evaluation there is no synthesis, only a catalogue.

練習：揀五篇相關論文，畫一張表列出每篇方法、溫區、結論，再寫一段綜合，強制自己第一句係判斷而唔係作者名。寫唔出判斷，通常代表你未真正比較過五篇，要返去睇方法細節。綜合能力係文獻閱讀嘅產出，唔係閱讀量嘅產出。

Exercise: choose five related papers, tabulate each one's method, temperature range, and conclusion, then write a synthesis paragraph forcing the first sentence to be a judgement rather than an author name. If no judgement can be written, you probably have not genuinely compared the five papers and should return to their method details. Synthesis ability is the output of reading critically, not of reading volume.

### 詳解 10：LaTeX 與參考文獻工作流設計

穩健嘅 LaTeX 工作流包括：專案資料夾分章節、圖、參考文獻；引用用資料庫管理，引用鍵有規律；圖檔用表意檔名同向量格式；版本控制記錄每次修改；投稿前自動檢查未解析引用同缺失圖檔。工作流嘅目的係令機械錯誤——編號錯、引用斷、圖唔見——喺編譯階段暴露，唔好等審稿人發現。合作寫作時約定好引用鍵規律同檔案結構，合併衝突會少好多。

A robust LaTeX workflow includes a project folder separating chapters, figures, and bibliography; database-managed citations with patterned keys; meaningful figure filenames in vector formats; version control recording every change; and pre-submission checks for unresolved citations and missing figure files. The purpose is to expose mechanical errors such as wrong numbering, broken citations, and missing figures at compilation time rather than leaving them for referees to find. In collaborative writing, agreeing citation-key patterns and file structure in advance greatly reduces merge conflicts.

練習：為自己下一篇稿建立專案骨架，寫一個最小可編譯版本，包含一條方程、一幅圖、一個引用，確認交叉引用同參考文獻自動生成。骨架通咗之後先填內容，唔好寫完三萬字先發現模板有問題。工具熟練度係靠細專案累積，唔係靠投稿前一晚通宵。

Exercise: build a project skeleton for your next manuscript and write a minimal compilable version containing one equation, one figure, and one citation, confirming that cross-references and the bibliography generate automatically. Fill in content only after the skeleton works, rather than discovering template problems after writing thirty thousand words. Tool fluency accumulates through small projects, not through an all-night session before submission.

## 總結與自學建議 Summary and Self-Study Advice

本章嘅主線係：寫作即思考，結構先於文風，證據同不確定度要透明，圖表要獨立成立，引用要歸屬同定位，編輯要分輪，誠信冇捷徑。自學建議係每星期寫一節、每月俾同事讀一次、每篇稿投稿前用十條深度問題檢查一次。必讀材料包括 Zinsser (1988) 論寫作清晰、Day (1998) 論科學論文紀律、Glasman-Deal (2010) 論科學寫作句式、Alley (1996) 論科學寫作工藝。工具方面，LaTeX 加文獻管理加版本控制係物理寫作嘅基本裝備，越早熟練，之後每篇論文同畢業論文都受益。

The main thread of this chapter is that writing is thinking, structure precedes style, evidence and uncertainty must be transparent, figures and tables must stand alone, citations must attribute and locate, editing proceeds in rounds, and integrity has no shortcuts. Self-study advice is to write one section per week, have a colleague read your work monthly, and check every manuscript against the ten deep questions before submission. Essential reading includes Zinsser (1988) on clarity, Day (1998) on the discipline of the scientific paper, Glasman-Deal (2010) on scientific writing patterns, and Alley (1996) on the craft of scientific writing. For tools, LaTeX plus reference management plus version control is the basic equipment of physics writing, and fluency gained early benefits every later paper and the thesis itself.

```mermaid
pie title Weekly writing practice
    "Drafting new sections" : 40
    "Revising structure and logic" : 30
    "Figures and captions" : 15
    "Reading model papers" : 15
```

## References

- Alley, M. (1996). *The Craft of Scientific Writing* (3rd ed.). Springer.
- Booth, W. C., Colomb, G. G., Williams, J. M., Bizup, J., & FitzGerald, W. T. (2016). *The Craft of Research* (4th ed.). University of Chicago Press.
- Day, R. A. (1998). *How to Write and Publish a Scientific Paper* (5th ed.). Oryx Press.
- Glasman-Deal, H. (2010). *Science Research Writing for Non-Native Speakers of English*. Imperial College Press.
- Hyland, K. (2000). *Disciplinary Discourses: Social Interactions in Academic Writing*. Longman.
- Knuth, D. E. (1984). *The TeXbook*. Addison-Wesley.
- Pinker, S. (2014). *The Sense of Style*. Viking.
- Swales, J. M. (1990). *Genre Analysis: English in Academic and Research Settings*. Cambridge University Press.
- Tufte, E. R. (1983). *The Visual Display of Quantitative Information*. Graphics Press.
- Zinsser, W. (1988). *On Writing Well* (3rd ed.). Harper & Row.
