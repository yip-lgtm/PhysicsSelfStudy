# MPhil 7710 — Peer Review Practice 同行評審實務

同行評審不是一場尋找完美論文的儀式，而是一套在不確定性之下分配信任、發現錯誤與改善論證的社會技術系統。研究者把尚未完全穩固的知識交給同儕檢查，編輯根據有限的報告作決定，讀者再依據期刊、方法、數據與後續重現結果調整信心。理解這條鏈，研究生便能同時做好作者、審稿人與讀者三種角色。
Peer review is not a ritual for finding perfect papers; it is a sociotechnical system for allocating trust, detecting error, and improving arguments under uncertainty. Researchers submit still-fragile knowledge to peers, editors decide from limited reports, and readers calibrate confidence using the journal, methods, data, and later replication. Understanding this chain helps a graduate student act well as author, reviewer, and reader.

本章保留原稿的核心主題：審稿報告結構、建設性批評、編輯流程、偏見、審稿人認可與期刊指標；同時刪去與主題無關的物理常數式填充，並補上統計、圖表、程式碼、數據、保密、利益衝突與回覆審稿意見等實務內容。所有形式模型只作教學示意，不代表任何期刊的官方規則，實際投稿必須查閱目標期刊與所屬機構的現行指引。
This chapter retains the original core topics—review structure, constructive criticism, editorial process, bias, reviewer recognition, and journal metrics—while removing unrelated physics-constant filler and adding practice on statistics, figures, code, data, confidentiality, conflicts of interest, and responding to reviews. All formal models are illustrative teaching devices, not official rules of any journal; actual submissions require checking the current guidance of the target journal and one's institution.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 實務判準 Practical criterion |
|---|---|---|
| 同行評審 | Peer review | 由具相關專長者檢查主張與證據是否相稱 |
| 審稿報告 | Referee report | 摘要、優點、主要問題、次要問題、建議 |
| 桌拒 | Desk rejection | 未送外審即由編輯退稿，常涉範圍與優先次序 |
| 單盲 | Single-blind review | 審稿人知作者，作者不知審稿人 |
| 雙盲 | Double-blind review | 雙方身份原則上互不知曉 |
| 開放評審 | Open peer review | 身份、報告或過程的某部分公開 |
| 主要問題 | Major issue | 影響結論可信度，必須處理 |
| 次要問題 | Minor issue | 影響清晰度或呈現，未必改變結論 |
| 建設性批評 | Constructive criticism | 指出位置、理由、後果與可行修法 |
| 利益衝突 | Conflict of interest | 個人、財務或競爭關係可能影響判斷 |
| 保密 | Confidentiality | 未公開稿件與想法不得挪用或外洩 |
| 統計功效 | Statistical power | 在真效應存在時偵測到它的機率 |
| 多重比較 | Multiple comparisons | 多次檢驗提高假陽性機會 |
| 選擇性報告 | Selective reporting | 只呈現有利分析或結果 |
| 可重現性 | Reproducibility | 同數據與程式碼可得相同結果 |
| 可複製性 | Replicability | 新數據支持相近結論 |
| 數據可用性 | Data availability | 讀者能取得並理解支撐數據 |
| 程式碼審查 | Code review | 檢查邏輯、版本、環境與測試 |
| 圖表誠信 | Figure integrity | 軸、誤差、影像處理不誤導 |
| 編輯決定 | Editorial decision | 編輯整合報告、範圍與期刊優先次序 |
| 修訂回覆 | Response to reviewers | 逐點說明接受、修改或有理反駁 |
| 申訴 | Appeal | 以具體事實錯誤或程序問題請求重議 |
| 審稿人疲勞 | Reviewer fatigue | 邀請過多、時間不足造成延遲與淺評 |
| 掠奪性期刊 | Predatory journal | 以收費為主而缺乏真實品質控制 |
| 預印本 | Preprint | 正式評審前公開的稿件版本 |
| 註冊報告 | Registered report | 結果出現前先評審問題與方法 |
| 審稿認可 | Reviewer recognition | 以紀錄或致謝確認無償勞動 |
| 接受率 | Acceptance rate | 接受數除以某期間決定或投稿數 |
| 引用指標 | Citation metric | 引用計數的摘要，不等於單篇品質 |
| 研究倫理 | Research ethics | 誠信、同意、署名與責任的規範 |

上表的作用不是背誦名詞，而是建立檢查順序：先問主張是否重要，再問證據是否足以支持，然後問方法、統計、圖表與材料是否透明，最後才評文字是否清楚。次序倒置時，審稿人容易花大量篇幅挑錯字，卻放過會推翻結論的設計缺陷。
The table is not for memorising terms; it sets an inspection order. Ask first whether the claim matters, then whether the evidence supports it, then whether methods, statistics, figures, and materials are transparent, and only finally whether the prose is clear. Reversing this order leads reviewers to spend pages on typos while missing a design flaw that overturns the conclusion.

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：評審是錯誤過濾器，不是真理證書 Mental Model 1: A Filter, Not a Certificate

同行評審能攔截一部分明顯的方法錯誤、邏輯跳躍與過度宣稱，卻不能保證數據真實、分析無誤或結論永久成立。把「已發表」理解為通過一輪有噪聲的檢查，而非獲得真理印章，讀者便會繼續查看樣本、效應量、限制與後續研究，作者也不會把接受通知誤當成無須再回應質疑。
Peer review intercepts some obvious methodological errors, logical leaps, and overclaims, but it cannot guarantee that data are genuine, analyses are error-free, or conclusions will endure. Treating publication as passing one noisy inspection rather than receiving a stamp of truth leads readers to keep examining samples, effect sizes, limitations, and follow-up work, and stops authors from treating acceptance as immunity from questions.

這個模型也解釋為何優秀審稿人要分辨「致命問題」與「可改善問題」。若核心量測無效、比較組不存在或推論與設計不匹配，修飾文字不能挽救；若只是缺少敏感度分析、圖註不清或討論過度延伸，作者通常可以在修訂中補強。
This model also explains why good reviewers distinguish fatal problems from improvable ones. If the central measurement is invalid, no comparison group exists, or the inference does not match the design, polishing prose cannot rescue the paper; if a sensitivity analysis is missing, a caption is unclear, or the discussion overreaches, authors can usually strengthen the revision.

### 心智模型二：主張與證據必須成比例 Mental Model 2: Claims Must Match Evidence

每篇論文都可拆成主張、證據、推理橋樑與適用範圍四部分。審稿人的基本工作是檢查橋樑是否承載得起主張：相關性設計不能自動支持因果語言，小樣本不能支持精確的普遍結論，單一數據集上的模型表現也不能證明跨場景穩健。
Every paper can be decomposed into claim, evidence, inferential bridge, and scope. The reviewer's basic job is to test whether the bridge can carry the claim: a correlational design does not automatically support causal language, a small sample cannot support precise universal conclusions, and performance on one dataset does not prove robustness across settings.

當證據不足時，不一定只能拒稿；縮小主張、承認限制、補做關鍵分析或把結論改為探索性發現，往往比要求作者完成不可能的新研究更公平。建設性評審的核心，正是提出能讓主張與證據重新對齊的最短路徑。
Insufficient evidence does not always require rejection; narrowing the claim, acknowledging limitations, adding a key analysis, or reframing conclusions as exploratory is often fairer than demanding an impossible new study. Constructive review proposes the shortest path that realigns claim and evidence.

### 心智模型三：審稿是給編輯的決策備忘錄 Mental Model 3: A Decision Memo for the Editor

審稿報告有兩位讀者：需要據此決定的編輯，以及需要據此修改的作者。給編輯的保密評語應說明新穎性、重要性、風險與建議強度；給作者的意見則應具體、可執行並避免人身評價。把兩者混在一起，會令作者看不到真正理由，或令編輯得不到坦率判斷。
A review has two readers: the editor who must decide and the authors who must revise. Confidential comments to the editor should explain novelty, importance, risk, and strength of recommendation; comments to authors should be specific, actionable, and free of personal judgement. Mixing the two can hide the real reasons from authors or deprive the editor of candid judgement.

因此報告開頭的一段摘要非常關鍵。它向編輯證明審稿人讀懂論文，也為作者建立共同事實基礎：研究問題是什麼、方法是什麼、主要發現是什麼、最大的保留是什麼。若摘要已誤解論文，後續批評再尖銳也缺乏說服力。
The opening summary is therefore crucial. It shows the editor that the reviewer understood the paper and establishes shared facts for the authors: the question, the method, the main finding, and the largest reservation. If the summary already misunderstands the paper, later criticism lacks persuasive force however sharp it sounds.

### 心智模型四：偏見是系統噪聲，要用程序降低 Mental Model 4: Bias as System Noise

聲望、機構、性別、語言、國籍、學術流派與結果方向都可能影響評價，即使審稿人主觀上自認公平。Lee et al. (2013) 對同行評審偏見的綜述提醒我們，偏見不只來自惡意，也來自熟悉度、確認偏誤與社會網絡。承認噪聲存在，才會設計遮盲、結構化表格、利益衝突申報與編輯校準等程序。
Prestige, institution, gender, language, nationality, school of thought, and direction of results can all influence evaluation even when reviewers believe themselves fair. The review of bias in peer review by Lee et al. (2013) reminds us that bias arises not only from malice but also from familiarity, confirmation bias, and social networks. Acknowledging noise motivates procedures such as blinding, structured forms, conflict disclosure, and editorial calibration.

降低偏見的實用方法是先按準則評分再形成總體印象，並為每個負面判斷寫出可核查的文本證據。若批評只能寫成「感覺不夠重要」或「作者似乎不熟悉領域」，便應停下來檢查這是證據不足，還是身份線索在代替證據。
A practical way to reduce bias is to score against criteria before forming a global impression and to attach checkable textual evidence to every negative judgement. If a criticism can only be phrased as a feeling that the work is unimportant or that the authors seem unfamiliar with the field, pause and ask whether evidence is missing or identity cues are substituting for evidence.

### 心智模型五：評審勞動是公共品，需要可持續分配 Mental Model 5: Reviewing as a Public Good

每位作者都希望別人快速而仔細地審自己的稿，但審稿時間由個人承擔、收益卻分散給整個學科，這形成典型的公共品問題。邀請過載、截止期不切實際、缺乏認可與重複審查同一稿件，都會造成延遲與淺薄報告。把審稿視為學術公民責任，同時也要學會及時婉拒不合適邀請。
Every author wants others to review their manuscript quickly and carefully, yet reviewing time is borne individually while benefits are dispersed across the field—a classic public-goods problem. Excess invitations, unrealistic deadlines, lack of recognition, and repeated review of the same manuscript cause delay and shallow reports. Treat reviewing as academic citizenship, while also learning to decline unsuitable invitations promptly.

可持續的做法包括只接受自己有專長且能按時完成的邀請、向編輯推薦替代人選、把報告寫得可重用於修訂判斷，並利用 ORCID 或期刊紀錄保存貢獻。拒絕不合適邀請不是失禮；拖延數週後交出敷衍報告才是對作者與編輯的不尊重。
Sustainable practice includes accepting only invitations within one's expertise that can be completed on time, suggesting alternative reviewers, writing reports reusable for judging revisions, and recording contributions through ORCID or journal systems. Declining an unsuitable invitation is not rude; delaying for weeks and then submitting a perfunctory report disrespects authors and editors.

```mermaid
flowchart TD
    A[收到邀請 Invitation] --> B{專長與時間是否合適?}
    B -->|否 No| C[及時婉拒並推薦人選]
    B -->|是 Yes| D[檢查利益衝突與保密]
    D --> E[通讀並寫摘要]
    E --> F[檢查主張與證據]
    F --> G[檢查方法統計圖表]
    G --> H[分主要與次要問題]
    H --> I[提出建議與理由]
    I --> J[提交報告]
```

上圖強調順序：先決定自己是否適任，再投入閱讀；先理解論文，再批評細節。許多差劣報告並非源於知識不足，而是源於在錯誤階段作了決定，例如未讀完方法便因標題或作者身份形成結論。
The diagram stresses order: decide whether you are the right reviewer before investing in reading, and understand the paper before criticising details. Many poor reports stem not from lack of knowledge but from deciding at the wrong stage, such as concluding from the title or author identity before finishing the methods.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：遮盲還是公開身份 Fundamental Disagreement 1: Blinding versus Open Identity

支持雙盲的最強論證是：身份線索與科學證據無關，卻能觸發聲望、機構與人口特徵偏見；遮去作者身份可迫使審稿人回到文本本身，特別保護早期職業研究者與非主流機構。即使遮盲不完美，只要降低身份信號的顯著性，便可能改善公平。
The strongest argument for double-blind review is that identity cues are irrelevant to scientific evidence yet trigger prestige, institutional, and demographic bias; hiding author identity forces attention back to the text and especially protects early-career researchers and less prominent institutions. Even imperfect blinding may improve fairness by reducing the salience of identity signals.

支持公開身份的最強論證是：匿名會削弱問責，讓草率、敵意或利益衝突的報告難以追蹤；公開審稿人與報告可提高禮貌、透明與學習價值，也讓審稿勞動獲得信用。Tennant et al. (2017) 討論開放評審時指出，開放有多種形式，不能把「公開一切」與「完全匿名」視為僅有選項。
The strongest argument for open identity is that anonymity weakens accountability and makes careless, hostile, or conflicted reports hard to trace; publishing reviewer names and reports can improve civility, transparency, and learning while crediting reviewing labour. Tennant et al. (2017), discussing open peer review, note that openness takes many forms and that publishing everything versus complete anonymity are not the only options.

成熟的折衷是按風險選工具：投稿階段可用雙盲降低身份偏見，發表後公開匿名化或具名報告供學習，編輯則始終知道身份並負責處理衝突。關鍵不是口號，而是每種安排實際改變了誰的行為、誰承擔風險。
A mature compromise selects tools by risk: double-blind review at submission to reduce identity bias, published anonymised or signed reports after publication for learning, and editors who always know identities and manage conflicts. The key is not the slogan but how each arrangement changes behaviour and who bears the risk.

```mermaid
quadrantChart
    title Blinding and Transparency Trade-offs
    x-axis Low transparency --> High transparency
    y-axis Low accountability --> High accountability
    quadrant-1 Open signed reports
    quadrant-2 Editor-known identities
    quadrant-3 Fully anonymous
    quadrant-4 Published anonymous reports
    Double-blind: [0.25, 0.45]
    Single-blind: [0.35, 0.55]
    Open reports: [0.85, 0.85]
    Published anonymous: [0.70, 0.50]
```

象限圖只是幫助討論的示意，不是測量結果。它提醒我們透明度與問責並非同一維度：公開報告內容可以提高透明度，即使不公開姓名；編輯知道身份也可以提供問責，即使作者不知道。
The quadrant chart is a discussion aid, not a measurement. It reminds us that transparency and accountability are different dimensions: publishing report content can raise transparency without publishing names, and editor knowledge of identity can provide accountability even when authors do not know.

### 根本分歧二：出版前把關還是出版後評論 Fundamental Disagreement 2: Pre-publication Gatekeeping versus Post-publication Review

支持出版前評審的最強論證是：錯誤一旦進入文獻便會被引用、進入政策與媒體，事後更正往往追不上傳播速度；出版前把關能在傷害擴大前要求補分析、改主張或拒絕明顯不可靠的工作。對臨床、工程安全與公共政策相關研究，這種預防價值尤其高。
The strongest argument for pre-publication review is that once errors enter the literature they get cited and reach policy and media, while corrections rarely catch up with spread; gatekeeping before publication can demand added analyses, revised claims, or rejection of clearly unreliable work before harm expands. This preventive value is especially high for clinical, engineering-safety, and public-policy research.

支持出版後評論的最強論證是：出版前把關集中權力於少數編輯與審稿人，容易壓抑新穎、跨學科或挑戰主流的想法，也造成長延遲；預印本與開放評論讓更多專家更快檢驗工作，證據隨時間累積而非由一次決定定生死。物理學長期使用預印本，正顯示快速流通與正式評審可以並存。
The strongest argument for post-publication commentary is that pre-publication gatekeeping concentrates power in a few editors and reviewers, can suppress novel, interdisciplinary, or paradigm-challenging ideas, and causes long delays; preprints and open commentary let more experts test work sooner, with evidence accumulating over time rather than one decision settling everything. Physics' long use of preprints shows rapid circulation and formal review can coexist.

兩者並非互斥：預印本負責速度與開放檢驗，期刊評審負責結構化檢查與版本認證，出版後更正與複製研究負責長期修正。研究生應學會標示自己引用的是哪個版本，以及該版本經過何種檢查。
The two are not mutually exclusive: preprints provide speed and open scrutiny, journal review provides structured checking and version certification, and post-publication correction and replication provide long-term repair. Graduate students should learn to state which version they cite and what checking that version has undergone.

### 根本分歧三：審稿人應是守門人還是共同改進者 Fundamental Disagreement 3: Gatekeeper versus Co-improver

守門人觀點的最強論證是：期刊版面與讀者注意力有限，若審稿人只提溫和建議而不作取捨，低品質或增量工作會淹沒文獻；明確拒絕能保護讀者時間，也迫使作者在投稿前自我審查。沒有門檻，期刊的品牌信號便失去意義。
The strongest gatekeeper argument is that journal space and reader attention are finite; if reviewers offer only gentle suggestions without making choices, low-quality or incremental work floods the literature. Clear rejection protects reader time and forces authors to self-screen before submitting. Without a threshold, a journal's brand signal loses meaning.

共同改進者觀點的最強論證是：多數稿件的價值不是黑白分明，審稿人的專長若只用於否決便浪費了改善機會；具體建議能把有潛力的研究推向可靠結論，也培養下一代研究者。Smith (2006) 批評傳統評審的缺陷時，仍承認其在改善論文與偵測錯誤上的作用，問題在於如何設計得更好。
The strongest co-improver argument is that most manuscripts are not clearly black or white, and reviewer expertise used only for veto wastes the chance to improve; specific suggestions can push promising research toward reliable conclusions and train the next generation. Smith (2006), while criticising flaws of traditional review, still recognised its role in improving papers and detecting errors; the question is how to design it better.

實務答案是角色隨階段而變：對不可挽救或明顯不合範圍的稿件要果斷守門，對可挽救且重要的稿件要投入改進，對介乎兩者之間的稿件則清楚說明取捨條件。最差的做法是口頭鼓勵、實際否決，讓作者不知道真正障礙。
In practice the role varies by stage: be a decisive gatekeeper for unsalvageable or clearly out-of-scope work, invest in improvement for salvageable and important work, and state the deciding conditions clearly for cases in between. The worst approach is verbal encouragement combined with an actual veto, leaving authors ignorant of the real obstacle.

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> DeskRejected: out of scope or below threshold
    Submitted --> UnderReview: sent to referees
    UnderReview --> MajorRevision: salvageable but serious gaps
    UnderReview --> MinorRevision: sound with small fixes
    UnderReview --> Rejected: fatal or low priority
    UnderReview --> Accepted: ready
    MajorRevision --> UnderReview: revised manuscript
    MinorRevision --> Accepted: checks passed
    DeskRejected --> [*]
    Rejected --> [*]
    Accepted --> Published
    Published --> Corrected: post-publication scrutiny
```

狀態圖顯示決定不是終點：大修會回到評審，發表後仍可更正。理解狀態轉換，作者便不會把大修理解為變相接受，也不會把拒稿理解為對研究者能力的永久判決。
The state diagram shows decisions are not endpoints: major revision returns to review, and published work can still be corrected. Understanding state transitions stops authors from reading major revision as disguised acceptance or rejection as a permanent verdict on their ability.

## 十個深度問題 Ten Deep Questions

以下十個深度問題構成全章的練習骨架；每一題都在後文有編號詳解。先獨立作答再看詳解，特別注意自己是否能提出可核查的證據，而非只表達偏好。
The following ten deep questions form the practice skeleton of this chapter; each has a numbered detailed solution later. Answer independently before reading the solutions, and notice whether you can offer checkable evidence rather than mere preference.

深度問題一：如何設計一份既能幫助編輯決定、又能幫助作者修訂的審稿報告結構？
Deep Question 1: How should a referee report be structured to help both the editor decide and the authors revise?

深度問題二：為什麼越來越多期刊要求專門的統計審查，而不能只依賴領域專家順便檢查？
Deep Question 2: Why do more journals require dedicated statistical review instead of relying on domain experts to check statistics in passing?

深度問題三：面對小樣本、多重檢驗與疑似 p 值操弄的稿件，如何寫出嚴厲但建設性的批評？
Deep Question 3: Faced with a small sample, multiple testing, and suspected p-hacking, how does one write criticism that is firm yet constructive?

深度問題四：桌拒為何不等於質量判決，作者應如何解讀並決定下一步？
Deep Question 4: Why is desk rejection not a quality verdict, and how should authors interpret it and decide next steps?

深度問題五：修訂稿未完整回應先前意見時，第二輪審稿應如何處理，避免無限拉鋸？
Deep Question 5: When a revision incompletely answers earlier comments, how should a second-round review proceed without endless tug-of-war?

深度問題六：利益衝突申報為何是強制要求，哪些關係必須申報或迴避？
Deep Question 6: Why is conflict-of-interest disclosure mandatory, and which relationships require disclosure or recusal?

深度問題七：接受、小修、大修、拒稿與拒稿後重投有何實質分別？
Deep Question 7: What substantively distinguishes acceptance, minor revision, major revision, rejection, and reject-and-resubmit?

深度問題八：當你認為論文應被接受時，如何寫出有說服力而非空泛讚美的支持報告？
Deep Question 8: When you believe a paper should be accepted, how do you write a persuasive supporting report rather than empty praise?

深度問題九：審稿人疲勞為何是系統問題，個人與期刊各能做什麼？
Deep Question 9: Why is reviewer fatigue a system problem, and what can individuals and journals each do?

深度問題十：期刊接受率與拒稿率如何計算，為何不能直接用來判斷單篇論文質量？
Deep Question 10: How are journal acceptance and rejection rates calculated, and why can they not directly judge a single paper's quality?

```mermaid
mindmap
  root((Peer Review))
    Claims
      Importance
      Novelty
      Scope
    Evidence
      Design
      Statistics
      Figures
    Transparency
      Data
      Code
      Materials
    Ethics
      Confidentiality
      Conflicts
      Bias
    Process
      Editor decision
      Revision
      Appeal
```

心智圖把評審拆成五個互相牽連的分支。任何一支嚴重失效都可能改變決定：再新穎的主張若證據薄弱仍不可靠，再嚴謹的方法若涉及未申報衝突仍損害信任。
The mind map splits review into five connected branches. Serious failure in any one can change the decision: a novel claim with weak evidence remains unreliable, and rigorous methods with an undisclosed conflict still damage trust.

## 形式模型 Formal Models

以下模型全部標示為教學示意，參數不是任何期刊的實測值。它們的用途是把直覺變成可討論的量：先驗信念如何被報告更新、樣本量如何影響功效、審稿人一致性如何量化、接受率如何定義。
All models below are labelled illustrative for teaching; parameters are not measurements from any journal. Their purpose is to turn intuition into discussable quantities: how prior belief is updated by reports, how sample size affects power, how reviewer agreement is quantified, and how acceptance rate is defined.

貝葉斯更新示意模型把編輯對稿件可靠性的信念寫成後驗機率；審稿報告越一致且越具診斷力，後驗移動越大。此式提醒我們，兩份互相抄襲或共享同一盲點的報告，證據價值低於兩份獨立報告。
An illustrative Bayesian model writes the editor's belief in a manuscript's reliability as a posterior probability; the more consistent and diagnostic the reports, the larger the posterior shift. The equation reminds us that two reports copying each other or sharing one blind spot carry less evidential value than two independent reports.

$$P(\text{reliable}\mid\text{reports}) = \frac{P(\text{reports}\mid\text{reliable})\,P(\text{reliable})}{P(\text{reports})} \quad \text{(illustrative)}$$

功效示意模型顯示，在效應量與變異固定時，增大樣本量提高偵測真效應的機率；審稿人要求補樣本前，應先檢查效應量估計是否合理、量測噪聲能否降低、設計能否改為配對或重複量測。
An illustrative power model shows that, with effect size and variance fixed, larger samples raise the probability of detecting a true effect; before demanding more samples, reviewers should check whether the effect-size estimate is sensible, measurement noise can be reduced, or the design can become paired or repeated-measures.

$$1-\beta = P(\text{reject }H_0 \mid \text{true effect } \delta, n, \sigma) \quad \text{(illustrative)}$$

審稿人一致性可用 Cohen kappa 示意量化，它扣除偶然一致；但低一致性不必然代表某位審稿人錯誤，也可能反映準則含糊、專長互補或稿件處於邊界。編輯的任務是理解分歧來源，而非機械平均分數。
Reviewer agreement can be illustratively quantified with Cohen's kappa, which corrects for chance agreement; but low agreement does not necessarily mean a reviewer is wrong—it may reflect vague criteria, complementary expertise, or a borderline manuscript. The editor's task is to understand the source of disagreement, not mechanically average scores.

$$\kappa = \frac{p_o - p_e}{1 - p_e} \quad \text{(illustrative)}$$

接受率的定義看似簡單，分母選擇卻改變含義：以投稿數為分母包含桌拒，以送審數為分母只看外審後結果，以某年決定數為分母則混入跨年稿件。比較期刊時必須先對齊定義，否則數字只是修辭。
The acceptance-rate definition looks simple, but the denominator changes its meaning: submissions include desk rejections, manuscripts sent for review show only post-review outcomes, and decisions in a year mix manuscripts across years. Comparing journals requires aligning definitions first; otherwise numbers are mere rhetoric.

$$\text{Acceptance rate} = \frac{N_{\text{accepted}}}{N_{\text{denominator}}} \quad \text{(illustrative; define denominator)}$$


## Deep Dive 1：評估主張、方法與新穎性 Evaluating Claims, Methods, and Novelty

第一遍閱讀應只做三件事：用一句話寫出作者主張、用一句話寫出證據、用一句話寫出主張成立的條件。若寫不出來，可能是論文結構不清，也可能是審稿人尚未理解；先重讀摘要、圖表與結論，再決定批評方向。把理解檢查放在批評之前，是專業審稿與隨意評論的分界。
A first read should do only three things: state the authors' claim in one sentence, the evidence in one sentence, and the conditions under which the claim holds in one sentence. If you cannot, either the paper is unclear or you have not yet understood it; reread the abstract, figures, and conclusion before choosing a line of criticism. Checking understanding before criticising separates professional review from casual commentary.

新穎性要相對於明確文獻判斷，而非相對於審稿人的記憶。提出「已有研究做過」時，應給出具體文獻與差異：是問題相同、方法相同、數據相同，還是結論相同？若只是主題相近，作者可能仍有增量貢獻；若核心結果已被更強設計證實，新穎性便有限。
Novelty must be judged against explicit literature, not reviewer memory. When claiming prior work exists, cite specific papers and the difference: same question, same method, same data, or same conclusion? If only the topic is similar, an incremental contribution may remain; if the core result was already shown with a stronger design, novelty is limited.

方法檢查要追蹤因果鏈：研究設計能否識別目標效應、量測是否有效、對照是否公平、混雜因素如何處理、缺失數據如何處理、分析是否預先指定。物理與工程稿件還要檢查校準、不確定度傳播、邊界條件與數值收斂；這些不是形式細節，而是結果能否成立的地基。
Method checking follows the causal chain: can the design identify the target effect, is measurement valid, is the comparison fair, how are confounders handled, how is missing data treated, and was the analysis pre-specified? Physics and engineering manuscripts also require checks of calibration, uncertainty propagation, boundary conditions, and numerical convergence; these are not formalities but the foundation on which results stand.

```mermaid
sequenceDiagram
    participant A as Author
    participant E as Editor
    participant R1 as Reviewer 1
    participant R2 as Reviewer 2
    A->>E: Submit manuscript
    E->>E: Desk check scope and format
    E->>R1: Invitation with deadline
    E->>R2: Invitation with deadline
    R1-->>E: Report and recommendation
    R2-->>E: Report and recommendation
    E->>A: Decision letter
    A->>E: Revision and point-by-point response
    E->>R1: Check whether concerns are resolved
    R1-->>E: Second-round assessment
    E->>A: Final decision
```

時序圖顯示編輯是資訊樞紐：審稿人通常不直接聯絡作者，所有澄清都經編輯轉達。這保護匿名與程序，也意味著報告必須自足，不能假設作者能追問你的意思。
The sequence diagram shows the editor as information hub: reviewers normally do not contact authors directly, and all clarification passes through the editor. This protects anonymity and procedure, and means reports must be self-contained; do not assume authors can ask what you meant.

## Deep Dive 2：統計、圖表與不確定度 Statistics, Figures, and Uncertainty

統計審查的第一問不是 p 值是否小於某門檻，而是估計的對象是否清楚：效應量多大、不確定區間多寬、樣本代表誰、模型假設是否合理。只報告顯著性而不報告效應量與區間，讀者無法判斷結果在實務或理論上是否重要。
The first statistical question is not whether a p-value crosses a threshold but whether the estimand is clear: how large is the effect, how wide is the uncertainty interval, whom does the sample represent, and are model assumptions plausible? Reporting significance without effect size and interval leaves readers unable to judge practical or theoretical importance.

多重比較、靈活分析與選擇性報告會膨脹假陽性。審稿人應查看是否預註冊、主要結果是否事前指定、探索性分析是否標明、校正方法是否與檢驗族相符。提出疑慮時要描述可觀察的跡象，例如多個接近門檻的結果、方法章節與結果章節不一致，而非直接指控作者造假。
Multiple comparisons, flexible analysis, and selective reporting inflate false positives. Reviewers should check pre-registration, whether primary outcomes were specified in advance, whether exploratory analyses are labelled, and whether corrections match the family of tests. Raise concerns by describing observable signs—many results near a threshold, inconsistencies between methods and results—rather than directly accusing authors of fraud.

圖表是論證的一部分，不是裝飾。檢查座標軸是否截斷而誤導、誤差棒代表標準差還是標準誤或信賴區間、樣本量是否標示、影像是否經非線性調整、顏色是否對色盲讀者可辨、圖註是否自足。要求作者提供原始數據點疊加圖，往往比爭論平均值更能揭示分佈與異常值。
Figures are part of the argument, not decoration. Check whether truncated axes mislead, whether error bars show standard deviation, standard error, or confidence interval, whether sample sizes are stated, whether images received nonlinear adjustment, whether colours are distinguishable for colour-blind readers, and whether captions are self-contained. Asking for raw data points overlaid on summaries often reveals distribution and outliers better than arguing about means.

不確定度要分清隨機與系統來源。重複量測可降低隨機噪聲，卻不能消除校準偏差或模型誤設；審稿意見若只要求「多做幾次」，可能完全錯過主要誤差來源。好的批評會指出哪一項不確定度主導結論，以及哪種檢查能把它界定下來。
Uncertainty must separate random and systematic sources. Repetition reduces random noise but cannot remove calibration bias or model misspecification; a review that only demands more repetitions may miss the dominant error source entirely. Good criticism identifies which uncertainty dominates the conclusion and which check can bound it.

```mermaid
flowchart LR
    A[原始數據 Raw data] --> B[清理與排除 Cleaning]
    B --> C[模型假設 Assumptions]
    C --> D[估計與區間 Estimate]
    D --> E[敏感度分析 Sensitivity]
    E --> F[圖表呈現 Figures]
    F --> G[結論措辭 Wording]
    B -.-> H[排除理由是否預先指定?]
    C -.-> I[假設是否檢查?]
    E -.-> J[結論是否穩健?]
```

這條流水線的每一步都可能引入選擇。審稿人沿線追問「這一步若改合理替代方案，結論還在嗎」，便能系統地發現脆弱點，而非只盯最後的 p 值。
Every step in this pipeline can introduce selection. Asking along the line whether the conclusion survives a reasonable alternative at each step systematically exposes fragility, instead of fixating on the final p-value.

## Deep Dive 3：程式碼、數據與可重現性 Code, Data, and Reproducibility

現代物理與計算研究中，程式碼就是方法的一部分。審稿人未必能重跑全部計算，但至少應檢查版本、隨機種子、環境依賴、輸入數據來源、參數設定與輸出對應關係。若論文聲稱開源卻只給無法執行的片段，透明度主張便不成立。
In modern physics and computational research, code is part of the method. Reviewers may not rerun every computation, but should at least check version, random seeds, environment dependencies, input data provenance, parameter settings, and mapping from outputs to figures. If a paper claims openness but provides only non-executable fragments, the transparency claim fails.

數據審查要問四件事：數據從哪來、誰有權使用、清理步驟是否記錄、隱私與倫理限制如何處理。不能公開的數據應說明限制理由與申請途徑；能公開的數據應有持久識別碼與資料字典，否則「可向作者索取」往往隨時間失效。
Data review asks four things: where data came from, who may use them, whether cleaning steps are recorded, and how privacy and ethics constraints are handled. Data that cannot be public need stated reasons and an access route; public data need persistent identifiers and a data dictionary, because availability on request often decays over time.

審查程式碼時，優先看會改變科學結論的邏輯：單位換算、索引偏移、訓練與測試洩漏、邊界條件、收斂判準、隨機分割。格式與命名只屬次要問題。把有限時間用在高風險邏輯上，是程式碼審查的專業判斷。
When reviewing code, prioritise logic that changes scientific conclusions: unit conversion, index offsets, train-test leakage, boundary conditions, convergence criteria, and random splits. Formatting and naming are minor. Spending limited time on high-risk logic is the professional judgement in code review.

若期刊要求數據與程式碼可用性聲明，審稿人應核對聲明與實際連結是否一致。連結失效、倉庫為空、版本與論文不符，都是可在修訂中修正但必須指出的問題；它們也反映作者的品質控制是否可靠。
If a journal requires data and code availability statements, reviewers should verify that statements match actual links. Dead links, empty repositories, and version mismatches are fixable in revision but must be flagged; they also signal whether author quality control is reliable.

```mermaid
graph TD
    A[論文主張 Claim] --> B[圖表 Figures]
    B --> C[分析程式碼 Analysis code]
    C --> D[處理後數據 Processed data]
    D --> E[原始數據 Raw data]
    C --> F[環境與版本 Environment]
    E --> G[量測與校準 Measurement]
    F --> H[可重跑? Rerunnable?]
    G --> I[不確定度 Uncertainty]
```

這張溯源圖要求每個主張都能一路追溯到原始量測。任何一環斷裂，讀者便只能信任作者而不能核查；同行評審的價值正在於把信任轉化為可核查性。
This provenance graph requires every claim to trace back to raw measurement. A break anywhere forces readers to trust authors without checking; the value of peer review lies in converting trust into checkability.


## Deep Dive 4：保密、倫理與偏見控制 Confidentiality, Ethics, and Bias Control

未發表稿件是作者託付給評審系統的私有智力成果。審稿人不得把其中的想法、數據或方法用於自己的研究，不得在未經編輯許可下分享給同事或學生，也不得利用審稿延遲競爭對手。即使稿件最終被拒，保密義務仍然存在，因為作者並未因此放棄其成果。
An unpublished manuscript is private intellectual work entrusted to the review system. Reviewers must not use its ideas, data, or methods in their own research, share it with colleagues or students without editorial permission, or exploit review to delay competitors. Confidentiality persists even after rejection, because authors have not thereby abandoned their work.

若需要請學生或合作者協助審稿，必須先取得編輯同意，並確保協助者同樣受保密與衝突規範約束，貢獻也應按期刊政策申報。把稿件隨手轉發給研究組討論，即使出於教學目的，也可能違反保密。
If a student or collaborator will help with a review, obtain editor consent first, ensure the helper is bound by the same confidentiality and conflict rules, and declare the contribution according to journal policy. Casually forwarding a manuscript to a research group, even for teaching, may breach confidentiality.

利益衝突包括財務關係、共同作者關係、師生關係、同一機構、直接競爭、親密私人關係與強烈學術對立。判斷標準不是「我相信自己公正」，而是「知情的第三方會否合理懷疑公正」。有疑慮時向編輯申報，由編輯決定迴避或繼續，遠勝自行隱瞞。
Conflicts include financial ties, coauthorship, mentor relationships, shared institution, direct competition, close personal relationships, and intense scholarly rivalry. The test is not whether you believe yourself fair but whether an informed third party would reasonably doubt fairness. Disclosing doubt to the editor, who decides on recusal, is far better than concealment.

懷疑造假、抄襲或影像操弄時，審稿人的角色是向編輯報告具體觀察，而非自行調查或公開指控。保存證據位置、描述不一致之處、避免接觸作者對質，讓編輯按出版倫理程序處理；這同時保護作者的正當程序與舉報者。
When suspecting fabrication, plagiarism, or image manipulation, the reviewer's role is to report concrete observations to the editor, not to investigate alone or accuse publicly. Preserve locations of evidence, describe inconsistencies, and avoid confronting authors, letting the editor follow publication-ethics procedures; this protects both authors' due process and the reporter.

偏見控制需要具體動作：先寫準則清單、逐項找證據、檢查批評是否對知名作者也會提出、把語言問題與科學問題分開。非母語作者的英文不流暢不等於科學薄弱；可以建議語言編輯，但不應以文法瑕疵代替科學判斷。
Bias control requires concrete actions: write criteria first, seek evidence item by item, ask whether the same criticism would be made of a famous author, and separate language problems from scientific problems. Non-native English fluency does not equal weak science; suggest language editing if needed, but do not substitute grammar flaws for scientific judgement.

```mermaid
flowchart TD
    A[收到稿件] --> B{有利益衝突?}
    B -->|明顯衝突| C[向編輯申報並迴避]
    B -->|不確定| D[向編輯申報等待指示]
    B -->|無| E[保密閱讀]
    E --> F{發現倫理疑慮?}
    F -->|是| G[保密報告編輯附證據位置]
    F -->|否| H[按準則撰寫報告]
    H --> I[提交後刪除或按政策保存]
```

流程圖的重點是升級路徑：衝突與倫理問題都交給編輯，而非審稿人私下解決。程序正義不是官僚，而是讓每個決定都有可追溯的負責人。
The flowchart's point is the escalation path: conflicts and ethics concerns go to the editor rather than being settled privately by the reviewer. Procedural justice is not bureaucracy; it gives every decision a traceable owner.

## Deep Dive 5：回覆審稿、編輯決定與申訴 Responding, Decisions, and Appeals

作者回覆審稿意見時，最有效的結構是逐點引用、逐點回應、標示修改位置。同意的意見要說明改了什麼；不同意的意見要給證據與理由，而非只說「我們認為原稿正確」。禮貌不是軟弱，它讓編輯能專注於科學分歧而非情緒衝突。
The most effective author response quotes each comment, replies point by point, and marks where changes were made. For accepted points, state what changed; for disagreed points, give evidence and reasons rather than merely asserting the original was correct. Politeness is not weakness; it lets the editor focus on scientific disagreement rather than emotional conflict.

修訂策略要分清必須改、可以改與不能改。必須改的是影響結論可信度的問題；可以改的是澄清與補充；不能改的要解釋限制並相應縮小主張。若審稿人要求不可能的新實驗，作者應說明為何現有證據加限制聲明已足夠，或提出可行的替代分析。
Revision strategy distinguishes must-fix, can-fix, and cannot-fix items. Must-fix items affect credibility of conclusions; can-fix items are clarifications and additions; cannot-fix items require explaining limits and narrowing claims accordingly. If a reviewer demands an impossible new experiment, authors should explain why existing evidence plus stated limitations suffices, or propose a feasible alternative analysis.

編輯決定是整合判斷：審稿人提供專長證據，編輯還要考慮期刊範圍、讀者、版面、專題平衡與風險。兩份正面報告不保證接受，一份負面報告也不必然導致拒絕；作者解讀決定信時，應看編輯親自強調的理由，而非只數票數。
Editorial decisions are integrative judgements: reviewers supply expert evidence, while editors also weigh journal scope, readership, space, thematic balance, and risk. Two positive reports do not guarantee acceptance and one negative report does not necessarily cause rejection; authors should read the reasons the editor personally emphasises rather than merely counting votes.

申訴只適用於可證明的事實錯誤、程序不公或未申報衝突影響決定等情況，不適用於單純不同意學術判斷。好的申訴信短、具體、附證據，並提出明確請求，例如請編輯重新考慮某項誤讀或邀請額外審稿人。情緒化長信通常削弱而非增強說服力。
Appeals suit demonstrable factual errors, procedural unfairness, or undisclosed conflicts affecting the decision, not mere disagreement with scholarly judgement. A good appeal is short, specific, evidence-based, and makes a clear request, such as reconsidering a misreading or inviting an additional reviewer. Emotional long letters usually weaken rather than strengthen persuasion.

```mermaid
gantt
    title Typical Review Timeline Illustrative
    dateFormat YYYY-MM-DD
    section Editorial
    Desk check           :a1, 2026-01-01, 7d
    Reviewer invitation  :a2, after a1, 10d
    section Review
    First-round review   :b1, after a2, 28d
    Editor decision      :b2, after b1, 7d
    section Revision
    Author revision      :c1, after b2, 45d
    Second-round check   :c2, after c1, 21d
```

甘特圖的時間只是示意，不同期刊與學科差異很大。它的教學價值在於顯示延遲累積的位置：邀請審稿人失敗、作者修訂緩慢與第二輪重審都可能比第一輪閱讀本身更耗時。
The Gantt durations are illustrative and vary greatly by journal and field. Its teaching value is showing where delay accumulates: failed reviewer invitations, slow author revision, and second-round re-review can each take longer than the first reading itself.

審稿認可制度如 ORCID 紀錄與期刊致謝，把無償勞動變得可見，但認可不能取代合理工作量。若機構在晉升與評估中完全不計審稿貢獻，研究者便被迫在公民責任與個人產出之間取捨，系統最終會以延遲與淺評付出代價。
Recognition systems such as ORCID records and journal acknowledgements make unpaid labour visible, but recognition cannot substitute for reasonable workload. If institutions ignore reviewing in promotion and evaluation, researchers must choose between civic duty and personal output, and the system eventually pays through delay and shallow reports.


## 詳解 Detailed Solutions

### 詳解 1：審稿報告結構

一份標準報告包含四部分：一段摘要、編號的主要問題、編號的次要問題、給編輯的建議與保密評語。摘要用三至五句交代問題、方法、發現與總體評價；主要問題逐項寫明位置、問題、為何重要與建議修法；次要問題集中處理圖註、術語與格式；建議必須與前文理由一致。
A standard report has four parts: a summary paragraph, numbered major issues, numbered minor issues, and a recommendation with confidential comments to the editor. The summary states question, method, finding, and overall assessment in three to five sentences; each major issue gives location, problem, why it matters, and suggested fix; minor issues collect captions, terminology, and formatting; the recommendation must match the preceding reasons.

模擬開頭可以這樣寫：「作者以低溫量測研究某材料的相變，報告在某溫度附近出現異常。實驗設計大致合理，數據呈現清楚；主要保留是校準不確定度未傳播到相變溫度估計，且與先前文獻的差異未充分討論。」這段同時證明理解、指出優點與預告核心問題。
A mock opening might read: the authors study a material's phase transition with low-temperature measurements and report an anomaly near a stated temperature; the design is broadly sound and presentation clear, while the main reservations are that calibration uncertainty is not propagated into the transition-temperature estimate and differences from prior literature are under-discussed. This proves understanding, notes strengths, and previews core problems.

主要問題的寫法要避免只有結論沒有路徑。差的寫法是「統計分析不充分」；好的寫法是「第 7 頁以多次 t 檢驗比較六組而未校正，假陽性風險上升；請改用預先指定的整體模型並報告效應量與信賴區間，或說明校正方法。」後者讓作者知道改什麼、為何改、改到什麼程度。
Major issues must not give conclusions without a path. A poor version says statistical analysis is insufficient; a good version notes that page 7 uses multiple t-tests across six groups without correction, raising false-positive risk, and asks for a pre-specified omnibus model with effect sizes and confidence intervals or a stated correction method. The latter tells authors what to change, why, and to what standard.

最後檢查一致性：若主要問題都是可修訂的澄清，建議不應是拒稿；若核心設計無法支持主張，建議不應是小修。編輯最信任理由與建議互相支撐的報告。
Finally check consistency: if major issues are all fixable clarifications, the recommendation should not be rejection; if the core design cannot support the claim, it should not be minor revision. Editors trust reports whose reasons and recommendation support each other.

### 詳解 2：為何需要統計專門審查

領域專家熟悉現象，卻未必熟悉現代統計的陷阱：多層模型、缺失數據機制、測量誤差、因果識別、多重性與模型選擇偏差。統計審查者能檢查分析是否與設計匹配、假設是否驗證、結果是否被選擇性報告，這些問題常決定結論是否可信。
Domain experts know the phenomenon but may not know modern statistical traps: multilevel models, missing-data mechanisms, measurement error, causal identification, multiplicity, and model-selection bias. Statistical reviewers check whether analysis matches design, assumptions are verified, and results are selectively reported—issues that often decide credibility.

統計審查也保護作者。早期發現功效不足或模型誤設，作者可在修訂中補分析或縮小主張，避免發表後被公開質疑與更正。把統計檢查視為敵意，是誤解了它的功能；它與儀器校準一樣，是品質控制的一部分。
Statistical review also protects authors. Catching low power or model misspecification early lets authors add analyses or narrow claims in revision, avoiding public challenge and correction after publication. Treating statistical checking as hostility misunderstands its function; like instrument calibration, it is part of quality control.

理想安排是統計審查者與領域審稿人並行，而非事後補簽。編輯在邀請時便應判斷稿件的統計複雜度：簡單描述性研究未必需要專門審查，涉及因果推斷、預測模型或多中心數據的稿件則應優先安排。
The ideal is statistical review in parallel with domain review, not as an afterthought signature. Editors should judge statistical complexity at invitation: simple descriptive work may not need specialist review, while causal inference, prediction models, or multicentre data should be prioritised.

### 詳解 3：小樣本與疑似 p 值操弄

面對每組十二人、效應量中等、多個結果剛好跨過顯著門檻的稿件，審稿人應先陳述可觀察事實，再提出要求，而非指控動機。模擬意見：「主要問題一：樣本量未附功效依據，在所聲稱效應量下估計不精確；請報告效應量與信賴區間，並把結論改為初步證據，或提供預註冊的主要結果與完整分析清單。」
Faced with twelve participants per group, a moderate effect, and several results just crossing significance, reviewers should state observable facts and make requests rather than accuse motives. A mock comment: major issue one—the sample lacks a power rationale and estimates are imprecise at the claimed effect size; please report effect sizes with confidence intervals, reframe conclusions as preliminary, or provide the pre-registered primary outcome and full analysis list.

建設性修法包括：標明探索性分析、校正多重比較、報告所有量測結果、做敏感度分析、公開數據與程式碼供核查。若作者無法補樣本，縮小主張與承認不確定性是誠實的出路；堅持強結論而拒絕透明，則是編輯應認真看待的警號。
Constructive fixes include labelling exploratory analyses, correcting multiple comparisons, reporting all measured outcomes, running sensitivity analyses, and sharing data and code for checking. If authors cannot add samples, narrowing claims and admitting uncertainty is the honest route; insisting on strong conclusions while refusing transparency is a warning sign editors should take seriously.

語氣上用「這些模式與選擇性報告一致，也可能有其他解釋」代替「作者操弄 p 值」。前者邀請作者以證據回應，後者把討論變成動機審判，既不公平也難以推進修訂。
In tone, say these patterns are consistent with selective reporting but may have other explanations, instead of accusing authors of manipulating p-values. The former invites an evidence-based reply; the latter turns discussion into a trial of motives, which is unfair and stalls revision.

### 詳解 4：解讀桌拒

桌拒通常表示編輯認為稿件不符合期刊範圍、優先次序、讀者興趣或基本格式要求，未必經過深入科學評估。頂尖綜合期刊桌拒大量技術上正確但影響力判斷不足的稿件；專門期刊桌拒則可能只是主題不合。把桌拒讀成「研究沒有價值」，是過度推論。
Desk rejection usually means the editor judged the manuscript outside scope, priority, reader interest, or basic format requirements, without deep scientific assessment. Leading general journals desk-reject many technically correct papers judged insufficiently impactful; specialist journals may desk-reject purely for topic mismatch. Reading desk rejection as proof the research is worthless over-infers.

作者應從決定信提取三類資訊：範圍理由、質量或新穎性理由、格式或倫理理由。範圍理由指向換期刊；新穎性理由指向重寫定位與補文獻；格式理由最容易修正。若信件只有套話，可禮貌詢問主要原因，但不要期待編輯提供完整外審。
Authors should extract three kinds of information from the decision letter: scope reasons, quality or novelty reasons, and format or ethics reasons. Scope reasons point to a different journal; novelty reasons point to reframing and added literature; format reasons are easiest to fix. If the letter is boilerplate, politely ask the main reason without expecting a full external review.

下一步策略是預先準備期刊梯隊：第一選擇、相近範圍的第二選擇、專門期刊的第三選擇，並在投稿前按各刊範圍調整標題、摘要與討論重點。梯隊規劃把桌拒從情緒打擊變成流程中的預期分支。
The next-step strategy is a prepared journal ladder: first choice, similar-scope second choice, specialist third choice, adjusting title, abstract, and discussion emphasis to each scope before submitting. Ladder planning turns desk rejection from an emotional blow into an expected branch in the process.

### 詳解 5：第二輪審稿處理未完整回應

第二輪審稿的核心問題只有一個：先前的主要疑慮是否已解決。審稿人應逐項對照原意見、作者回覆與修訂文本，標示已解決、部分解決、未解決三類，並說明未解決者為何仍影響結論。不要在第二輪突然提出大量全新要求，除非修訂引入了新錯誤。
Second-round review has one core question: have earlier major concerns been resolved? Reviewers should compare each original comment, author reply, and revised text, marking resolved, partly resolved, or unresolved, and explain why unresolved items still affect conclusions. Do not suddenly raise many new demands in round two unless the revision introduced new errors.

模擬意見：「原主要問題二要求傳播校準不確定度；修訂稿在附錄新增估計，但主文結論仍使用未含系統誤差的區間。請把擴大後的不確定度反映在摘要與結論，或解釋為何主文區間已包含該來源。」這種寫法精確指出落差位置與可接受的解決方式。
A mock comment: original major issue two asked for propagation of calibration uncertainty; the revision adds an estimate in the appendix, but main-text conclusions still use intervals excluding systematic error—please reflect the enlarged uncertainty in abstract and conclusion, or explain why main intervals already include that source. This pinpoints the gap and acceptable resolutions.

若作者有理有據地反駁原意見，審稿人應大方承認並撤回要求。堅持錯誤的原意見只會損害報告可信度；承認被說服反而顯示判斷以證據為準。編輯也應在第二輪設定明確終點，避免無限修訂消耗雙方。
If authors rebut an original comment with good evidence, reviewers should gracefully concede and withdraw the demand. Insisting on a mistaken comment damages report credibility; admitting persuasion shows evidence-based judgement. Editors should also set a clear endpoint in round two to avoid endless revision exhausting both sides.


### 詳解 6：利益衝突申報與迴避

申報之所以強制，是因為衝突影響判斷的方式常不自覺，讀者與編輯也無法從報告文本反推審稿人的關係網絡。申報把私人資訊轉化為程序資訊，讓編輯能決定迴避、增加審稿人或在知情下繼續。隱瞞本身，即使報告內容公正，也會在事後摧毀信任。
Disclosure is mandatory because conflicts often influence judgement unconsciously, and editors and readers cannot infer a reviewer's relationship network from report text. Disclosure converts private information into procedural information, letting editors recuse, add reviewers, or proceed with knowledge. Concealment itself, even if the report was fair, destroys trust afterwards.

必須申報的典型情況包括：近期共同作者、同一機構或實驗室、師生與指導關係、財務持股或顧問關係、正在競爭同一問題或同一經費、親密私人關係、以及與作者有公開爭議。不同期刊對「近期」的年數定義不同，應查閱該刊指引而非憑記憶。
Typical disclosable situations include recent coauthorship, shared institution or laboratory, mentor relationships, financial holdings or consultancy, direct competition on the same problem or funding, close personal relationships, and public disputes with authors. Journals define recency differently in years; check that journal's guidance rather than relying on memory.

迴避不是懲罰，而是保護所有人：保護作者免於偏頗、保護審稿人免於嫌疑、保護編輯決定的正當性。婉拒時只需簡短說明存在衝突，不必向作者透露細節，因為邀請與迴避都屬保密程序。
Recusal is not punishment but protection for everyone: authors from bias, reviewers from suspicion, and editorial decisions' legitimacy. A brief statement that a conflict exists suffices when declining; details need not reach authors because invitations and recusals are confidential procedure.

### 詳解 7：五種編輯決定的分別

接受表示稿件在科學與呈現上已達期刊標準，通常只剩製作流程。小修表示結論基本成立，需要澄清、補圖註或小分析，編輯可能不再送外審。大修表示問題重要但可挽救，修訂後通常再送審稿人核查，且不保證接受。
Acceptance means the manuscript meets journal standards scientifically and in presentation, leaving mainly production. Minor revision means conclusions basically stand and clarifications, caption fixes, or small analyses are needed, possibly without re-review. Major revision means problems are important but salvageable; the revision usually returns to reviewers and acceptance is not guaranteed.

拒稿表示編輯判斷稿件不適合該刊，原因可能是致命缺陷、增量有限或範圍不合，作者應轉投他刊。拒稿後重投是介乎大修與拒稿之間的決定：現稿不接受，但若完成實質新工作，可作為新稿重新考慮，通常需要新的投稿程序與可能的新審稿人。
Rejection means the editor judges the manuscript unsuitable for that journal, due to fatal flaws, limited increment, or scope mismatch; authors should submit elsewhere. Reject-and-resubmit sits between major revision and rejection: the current version is not accepted, but substantial new work may be reconsidered as a new submission, usually with a new process and possibly new reviewers.

作者最常誤讀的是大修：它不是「接近接受」，而是「值得再看一次」。修訂時應按最嚴格的主要問題優先處理，並在回覆信中誠實標示哪些要求已完成、哪些以替代方式處理。把大修當小修敷衍，是第二輪被拒的常見原因。
Authors most often misread major revision: it means worth another look, not nearly accepted. Prioritise the strictest major issues and state honestly in the response which demands are completed and which are handled by alternatives. Treating major revision as minor and responding perfunctorily commonly causes second-round rejection.

### 詳解 8：寫有說服力的支持報告

強力支持不是堆疊形容詞，而是給編輯可引用的理由：問題為何重要、方法為何比先前工作更可信、結果改變了什麼理解、限制為何不推翻結論。模擬句：「本文首次在同一裝置上同時量測兩個過去只能分開估計的量，消除了跨實驗校準差異；這使結論的不確定度主要來自統計而非系統來源，是實質進步。」
Strong support is not stacked adjectives but quotable reasons for the editor: why the question matters, why the method is more credible than prior work, what understanding the result changes, and why limitations do not overturn conclusions. A mock sentence: this paper first measures on one apparatus two quantities previously estimated separately, eliminating cross-experiment calibration differences, so uncertainty is now mainly statistical rather than systematic—a substantive advance.

即使支持接受，也應指出可改進之處：討論可更清楚界定適用範圍、某圖可加原始數據點、某文獻應補引。這顯示支持來自檢查而非偏袒，也幫助作者把好論文改得更好。完全沒有保留的報告反而令編輯懷疑審稿人是否仔細閱讀。
Even when supporting acceptance, note improvements: the discussion could delimit scope more clearly, a figure could add raw data points, a reference should be cited. This shows support comes from checking rather than favouritism and helps authors improve a good paper. A report with no reservations makes editors doubt whether the reviewer read carefully.

支持報告還應預先回應可能的反對：若另一位審稿人可能質疑樣本代表性，說明為何在本研究問題下代表性足夠，或承認限制但解釋其不影響核心主張。替編輯完成權衡，是支持報告的最高價值。
A supporting report should pre-empt likely objections: if another reviewer might question sample representativeness, explain why it suffices for this question, or concede the limitation while showing it does not affect the core claim. Doing the weighing for the editor is the highest value of a supporting report.

### 詳解 9：審稿人疲勞的系統成因

疲勞來自供需失衡：投稿量增長、每稿邀請多位審稿人、編輯集中邀請知名學者、截止期短、認可不足，而審稿又與教學、經費與自身研究競爭時間。個人再勤奮也無法彌補結構性超載；把延遲歸咎於個別審稿人懶惰，會錯過真正的槓桿點。
Fatigue comes from supply-demand imbalance: growing submissions, several reviewers invited per paper, editors concentrating invitations on famous scholars, short deadlines, weak recognition, and competition with teaching, funding, and one's own research. Individual diligence cannot offset structural overload; blaming lazy reviewers misses the real leverage points.

期刊層面的對策包括擴大審稿人庫、納入受訓的早期職業研究者、減少不必要的重審、轉稿時附帶既有報告、提供合理截止期與認可紀錄。作者層面的對策是投稿前自我審查、選對期刊減少無效外審、並在自己受邀時及時回覆接受或婉拒。
Journal-level remedies include widening the reviewer pool, including trained early-career researchers, reducing unnecessary re-review, transferring existing reports with manuscripts, and offering reasonable deadlines with recognition records. Author-level remedies are self-screening before submission, choosing the right journal to reduce futile review, and replying promptly to invitations whether accepting or declining.

個人層面要建立審稿預算：例如每月固定上限、只接受專長吻合的邀請、用結構化模板提高效率、把審稿排入日曆而非靠記憶。預算不是自私，而是讓承諾的每一份報告都達到應有質量。
Individually, set a reviewing budget: a monthly cap, only invitations matching expertise, structured templates for efficiency, and calendar scheduling rather than memory. A budget is not selfish; it ensures every promised report meets proper quality.

### 詳解 10：接受率的計算與誤用

接受率等於接受數除以分母，分母可以是投稿數、送審數或某期間決定數，三者給出不同數字。舉例而言，一百篇投稿、五十篇桌拒、五十篇送審、十篇接受：以投稿計接受率為百分之十，以送審計為百分之二十。引用接受率而不說明分母與期間，幾乎沒有資訊價值。
Acceptance rate equals acceptances divided by a denominator that may be submissions, manuscripts sent for review, or decisions in a period, yielding different numbers. For example, one hundred submissions, fifty desk rejections, fifty sent for review, ten acceptances: the rate is ten percent of submissions but twenty percent of reviewed manuscripts. Quoting a rate without denominator and period carries almost no information.

接受率還受投稿自我選擇影響：聲望高的期刊吸引大量嘗試性投稿，分母膨脹壓低比率；小眾專門期刊投稿者自我篩選嚴格，比率可能較高但不代表標準較低。用接受率推斷單篇論文質量，是把群體統計誤用到個體的典型錯誤。
Acceptance rates also reflect submission self-selection: prestigious journals attract many speculative submissions, inflating denominators and lowering rates; niche specialist journals have strongly self-screened submitters and may show higher rates without lower standards. Inferring a single paper's quality from acceptance rate is a classic error of applying group statistics to an individual.

更合理的期刊評估要看編輯政策、審稿質量、數據與程式碼要求、更正紀錄、讀者群與文章本身的方法。指標可以輔助選刊策略，卻不能代替閱讀。研究生若能對每篇引用說出其設計與限制，便已勝過只看期刊品牌的讀者。
Sounder journal assessment examines editorial policy, review quality, data and code requirements, correction record, readership, and the article's own methods. Metrics can assist submission strategy but cannot replace reading. A graduate student who can state the design and limitations of every cited paper already outperforms readers who only look at journal brand.

```mermaid
flowchart TD
    A[100 submissions] --> B[50 desk rejected]
    A --> C[50 sent for review]
    C --> D[40 rejected after review]
    C --> E[10 accepted]
    E --> F[10 percent of submissions]
    E --> G[20 percent of reviewed]
```

漏斗圖把分母問題視覺化：同一個分子，兩個都正確的百分比，敘事效果卻完全不同。審稿與選刊討論中先問分母，是基本的量化素養。
The funnel visualises the denominator problem: one numerator, two correct percentages, entirely different narrative effects. Asking about the denominator first in review and journal-choice discussions is basic quantitative literacy.

## 模擬審稿練習 Mock Referee Exercise

假設一篇稿件聲稱某新材料在室溫下表現異常導電，證據是一條電阻隨溫度下降的曲線與單一樣品量測。合格的審稿意見不會先爭論結論是否令人興奮，而會問：接觸電阻如何排除、樣品是否重複製備、量測電流是否造成加熱、原始數據是否提供、與已知材料的比較是否公平。
Suppose a manuscript claims anomalous room-temperature conductivity in a new material, evidenced by one resistance-versus-temperature curve from a single sample. A competent review will not first debate whether the conclusion is exciting; it will ask how contact resistance was excluded, whether samples were independently prepared, whether measurement current caused heating, whether raw data are provided, and whether comparison with known materials is fair.

模擬主要問題：「單一樣品的結果無法區分材料性質與製備偶然性；請提供多個獨立樣品的量測與樣品間變異，或把主張縮小為單一樣品觀察並標明初步性質。」這條意見同時給出補證據與縮主張兩條出路，作者可按資源選擇。
A mock major issue: a single sample cannot distinguish material property from preparation accident; please provide measurements from multiple independently prepared samples with between-sample variation, or narrow the claim to a single-sample observation labelled preliminary. This offers two exits—more evidence or smaller claim—letting authors choose by resources.

這個練習的教訓適用於所有領域：異常主張需要異常嚴格的替代解釋排除。審稿人的工作不是澆冷水，而是確保興奮程度與證據強度成比例；若證據後來補齊，同一位審稿人應樂於轉為支持。
The lesson applies across fields: extraordinary claims require unusually strict exclusion of alternative explanations. The reviewer's job is not to dampen enthusiasm but to keep excitement proportional to evidence strength; if evidence is later supplied, the same reviewer should gladly become a supporter.

## 學習檢查清單 Study Checklist

投稿前用審稿人眼光檢查自己的稿：主張一句話能否說清、主要圖表是否自足、方法能否重現、限制是否誠實、數據與程式碼連結是否有效。把自己當第一位審稿人，是減少大修與拒稿最便宜的方法。
Before submitting, inspect your manuscript with reviewer eyes: can the claim be stated in one sentence, are main figures self-contained, can methods be reproduced, are limitations honest, and do data and code links work? Being your own first reviewer is the cheapest way to reduce major revisions and rejections.

受邀審稿時先檢查專長、衝突與時間，再按摘要、主要問題、次要問題、建議的結構寫作，並在提交前重讀一遍刪除人身評價與含糊要求。每一條批評都應能回答：位置在哪、為何重要、怎樣算改好。
When invited to review, check expertise, conflicts, and time first, then write in summary, major issues, minor issues, and recommendation structure, rereading before submission to delete personal judgements and vague demands. Every criticism should answer where it is, why it matters, and what counts as fixed.

收到審稿意見時先冷靜分類：必須改、可以改、需要反駁。逐點回覆、標示修改位置、對合理批評表示感謝、對不合理要求給證據。把修訂當作第二次展示專業的機會，而非與匿名對手辯論。
When receiving reviews, calmly classify must-fix, can-fix, and rebut items. Reply point by point, mark change locations, thank reviewers for fair criticism, and answer unreasonable demands with evidence. Treat revision as a second chance to display professionalism, not a debate with anonymous opponents.

## References

- Bornmann, L. (2011). Scientific peer review. Annual Review of Information Science and Technology, 45, 197–245.
- Jefferson, T., Alderson, P., Wager, E., & Davidoff, F. (2002). Effects of editorial peer review: A systematic review. JAMA, 287(21), 2784–2786.
- Lee, C. J., Sugimoto, C. R., Zhang, G., & Cronin, B. (2013). Bias in peer review. Journal of the American Society for Information Science and Technology, 64(1), 2–17.
- Smith, R. (2006). Peer review: A flawed process at the heart of science and journals. Journal of the Royal Society of Medicine, 99(4), 178–182.
- Tennant, J. P., Dugan, J. M., Graziotin, D., et al. (2017). A multi-disciplinary perspective on emergent and future innovations in peer review. F1000Research, 6, 1151.
- Godlee, F., Gale, C. R., & Martyn, C. N. (1998). Effect on the quality of peer review of blinding reviewers and asking them to sign their reports. JAMA, 280(3), 237–240.

