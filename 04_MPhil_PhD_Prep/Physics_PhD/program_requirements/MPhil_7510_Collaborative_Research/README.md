# MPhil 7510 — Collaborative Research 協作研究

## 課程定位與學習目標 Course Orientation and Learning Goals

物理學早已不是孤獨天才在黑板前獨自完成全部工作的圖像。從粒子物理的探測器建造、天文巡天的望遠鏡與數據管線、凝聚態的樣品生長與同步輻射量測，到理論與計算團隊共同維護的程式碼庫，現代物理知識多半由分工明確、彼此依賴的人群生產。協作研究因此不是行政附屬品，而是研究方法本身的一部分：誰提出問題、誰擁有數據、誰能改程式、誰對結論負責，都會直接影響結果是否可信、是否可重現，以及年輕研究者能否獲得應有的學術能見度。

Physics is no longer well described by the image of a solitary genius completing every task alone at a blackboard. From detector construction in particle physics, telescopes and data pipelines in astronomical surveys, and sample growth and synchrotron measurements in condensed matter, to codebases maintained jointly by theory and computation groups, modern physical knowledge is mostly produced by people with distinct roles who depend on one another. Collaborative research is therefore not an administrative accessory but part of the research method itself: who frames the question, who holds the data, who may change the code, and who answers for the conclusion all directly affect whether a result is credible, reproducible, and whether early-career researchers receive the scholarly visibility they have earned.

本章不假裝提供任何一所大學的正式規章，也不把醫學期刊的作者規範機械地套用到所有物理合作。它的目標是建立一套可遷移的判斷框架：面對大型合作、跨學科團隊、共享程式與數據、作者排序、會議治理和衝突時，學生能先辨認結構，再選擇工具，最後把決定寫成可查核的紀錄。原文提到的團隊科學、作者資格、合作協議、溝通節奏與貢獻分類會被保留並深化，但與協作無關的力學與常數羅列則被移除，因為它們不能幫助讀者理解合作如何運作。

This chapter does not pretend to state the official regulations of any university, nor does it mechanically impose medical-journal authorship rules on every physics collaboration. Its aim is to build a transferable framework of judgement: when facing large collaborations, interdisciplinary teams, shared code and data, author ordering, meeting governance, and conflict, students should first identify the structure, then choose tools, and finally write decisions into auditable records. The original themes of team science, authorship, collaboration agreements, communication cadence, and contributor taxonomies are retained and deepened, while unrelated lists of mechanics formulae and constants are removed because they do not help readers understand how collaboration works.

完成本章後，讀者應能區分署名、致謝與貢獻聲明三種不同層次的承認；能為三位主要研究者、兩個機構的項目設計治理與溝通方案；能說明為何事前協議比事後爭辯便宜；能用版本控制、數據字典與獨立重跑來支持跨組可重現性；也能在不犧牲合作關係的前提下，為自己的貢獻建立證據。這些能力對研究型碩士與博士生尤其重要，因為論文題目往往嵌在導師、實驗室與外部夥伴共同擁有的更大工程之中。

After completing this chapter, readers should be able to distinguish three different levels of recognition: authorship, acknowledgement, and contribution statements. They should be able to design governance and communication for a project with three principal investigators at two institutions, explain why prior agreements are cheaper than later disputes, use version control, data dictionaries, and independent reruns to support reproducibility across groups, and build evidence for their own contributions without damaging collaborative relationships. These abilities matter especially for research master's and doctoral students, whose thesis topics are often embedded in a larger enterprise jointly held by supervisors, laboratories, and external partners.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English term | 本章用法 Working meaning |
|---|---|---|
| 大型合作 | large collaboration | 人數眾多、需正式治理與工作組分工的合作 |
| 工作組 | working group | 負責子系統、分析或校準的半自治小組 |
| 主要研究者 | principal investigator (PI) | 對項目方向、資源與交付負總責者 |
| 共同主要研究者 | co-PI | 共享智力領導與治理權的研究者 |
| 作者資格 | authorship | 以姓名承擔公開學術責任的資格 |
| 貢獻聲明 | contribution statement | 逐項記錄誰做了甚麼的說明 |
| 貢獻分類 | CRediT taxonomy | 十四種標準化貢獻角色 |
| 致謝 | acknowledgement | 對未達作者門檻之幫助的公開感謝 |
| 榮譽作者 | gift / honorary authorship | 未作實質貢獻卻被列為作者 |
| 幽靈作者 | ghost authorship | 作出實質貢獻卻被隱藏姓名 |
| 作者排序 | author ordering | 以次序傳遞貢獻或慣例訊號 |
| 字母排序 | alphabetical ordering | 以姓氏次序避免貢獻排名 |
| 通訊作者 | corresponding author | 負責投稿溝通與查詢回覆者 |
| 合作備忘錄 | memorandum of understanding | 記錄目標、角色與程序的框架文件 |
| 背景知識產權 | background IP | 合作開始前各方已擁有的權利 |
| 前景知識產權 | foreground IP | 合作期間新產生的成果權利 |
| 數據共享協議 | data-sharing agreement | 規範存取、使用、保存與再用條件 |
| 數據治理 | data governance | 決定數據品質、權限與生命週期的制度 |
| 數據字典 | data dictionary | 定義欄位、單位、缺失值與來源的文件 |
| 版本控制 | version control | 追蹤程式與文件變更歷史的系統 |
| 程式碼審查 | code review | 由同儕檢查變更正確性與可讀性 |
| 可重現性 | reproducibility | 他人用相同材料得到相同結果的能力 |
| 盲分析 | blind analysis | 在揭盲前隱藏關鍵結果以減偏倚 |
| 內部審查 | internal review | 發表前由合作內部獨立檢查 |
| 會議節奏 | meeting cadence | 固定會議的頻率、目的與出席者設計 |
| 決策紀錄 | decision log | 保存決定、理由與負責人的紀錄 |
| 衝突解決 | conflict resolution | 以程序處理分歧而非訴諸權力 |
| 跨學科團隊 | interdisciplinary team | 不同學科方法與語言並存的團隊 |
| 學術能見度 | career visibility | 貢獻被同行看見與正確歸屬的程度 |
| 搭便車 | free-riding | 共享成果卻未承擔相稱工作 |
| 協調成本 | coordination cost | 溝通、等待與整合所耗的時間 |
| 出口管制 | export control | 對受管制技術跨境轉移的法律限制 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：合作是放大器，也是摩擦來源 Mental Model 1: Collaboration as Amplifier and Source of Friction

第一個心智模型把合作看成同時具有增益與損耗的放大器。團隊能匯集互補技能、儀器、樣本、理論洞見與計算資源，使單一實驗室無法企及的問題變得可解；Wuchty et al. (2007)對大量論文的分析顯示，團隊作者論文在許多領域逐漸佔主導且通常獲得較高引用，Jones et al. (2008)亦指出跨機構合作日益普遍。然而人數增加也帶來溝通路徑、等待時間與責任稀釋，若沒有介面設計，放大器就會變成噪聲源。

The first mental model treats collaboration as an amplifier with both gain and loss. Teams pool complementary skills, instruments, samples, theoretical insight, and computing resources, making problems tractable that no single laboratory could reach; Wuchty, Jones, and Uzzi (2007), analysing a large body of papers, showed that team-authored work has become dominant in many fields and typically attracts more citations, and Jones, Wuchty, and Uzzi (2008) likewise documented the rise of multi-institution collaboration. Yet adding people also adds communication paths, waiting time, and diluted responsibility, so without deliberate interface design the amplifier becomes a source of noise.

因此正確的問題不是「團隊越大越好嗎」，而是「新增成員帶來的新能力，是否超過他帶來的協調成本」。小型理論合作可能靠每週黑板討論就足夠；千人級探測器合作則必須把工作切成子系統、校準、重建、物理分析等工作組，並以介面文件與里程碑連接。規模本身不是美德，規模與治理的匹配才是。

The right question is therefore not whether bigger teams are always better, but whether the new capability brought by an additional member exceeds the coordination cost that member introduces. A small theory collaboration may thrive on weekly blackboard discussion, whereas a thousand-person detector collaboration must divide work into subsystems, calibration, reconstruction, and physics-analysis groups connected by interface documents and milestones. Scale itself is not a virtue; the match between scale and governance is.

### 心智模型二：署名是責任契約，不只是獎勵 Mental Model 2: Authorship as a Contract of Responsibility

第二個心智模型把作者名單看成責任契約，而不只是獎勵清單。名字出現在論文上，意味著此人願意為工作的整體誠信公開站台，至少能說明自己的貢獻、知道誰負責其他部分，並在出現質疑時配合調查。國際醫學期刊編輯委員會的四項條件——實質貢獻、撰寫或關鍵修訂、核准最終版本、同意承擔責任——是醫學出版的標準；物理學許多大型合作採用不同的集體署名規則，但「無責任則無署名」與「有實質貢獻不應被隱藏」這兩個原則仍然通用。

The second mental model treats the author list as a contract of responsibility rather than merely a list of rewards. A name on a paper means that person is willing to stand publicly behind the integrity of the work, can at least explain their own contribution, knows who is responsible for the other parts, and will cooperate if questions arise. The four conditions of the International Committee of Medical Journal Editors — substantial contribution, drafting or critical revision, approval of the final version, and agreement to be accountable — are the standard in medical publishing; many large physics collaborations use different collective-authorship rules, but the principles that there should be no authorship without responsibility and no hiding of substantial contributors remain general.

把署名理解為契約，就能看清兩種對稱的失德：榮譽作者把未作實質貢獻者放上名單，稀釋了責任；幽靈作者把真正做事者藏起來，逃避了責任。兩者都破壞讀者追溯「誰能回答這個問題」的能力，也傷害年輕研究者的履歷，因為外界無法分辨名單中誰真正完成了核心工作。

Understanding authorship as a contract reveals two symmetric failures: honorary authorship places someone without substantial contribution on the list and dilutes responsibility, while ghost authorship hides the person who actually did the work and evades responsibility. Both destroy the reader's ability to trace who can answer a given question, and both harm early-career researchers' records because outsiders cannot tell who on the list truly performed the core work.

### 心智模型三：事前協議是便宜的保險 Mental Model 3: Prior Agreements as Cheap Insurance

第三個心智模型把合作協議看成在關係良好時購買的便宜保險。項目開始時大家樂觀、記憶一致，談數據存取、發表審查期、學生論文使用權與知識產權歸屬幾乎不花成本；等到結果出現、經費緊縮或有人離職後才談，同樣的條款會被解讀為不信任與搶功。協議的價值不在於預測所有未來，而在於預先決定「出現分歧時用甚麼程序處理」，使爭議從人格對抗轉化為程序問題。

The third mental model treats a collaboration agreement as cheap insurance bought while relations are good. At the start of a project everyone is optimistic and memories agree, so discussing data access, publication review periods, students' thesis-use rights, and intellectual-property ownership costs almost nothing; if the same terms are negotiated only after results appear, funding tightens, or someone leaves, they will be read as distrust and credit-grabbing. The value of an agreement is not that it predicts every future event, but that it decides in advance which procedure will handle disagreement, converting disputes from personal confrontation into procedural questions.

一份實用的協議通常涵蓋目標與範圍、角色與決策權、數據與程式的存取和保存、發表與署名原則、背景與前景知識產權、保密與出口管制、學生權益、退出與終止安排，以及爭議升級路徑。它不必冗長，但必須具體到能回答「誰可以在甚麼時候，把甚麼交給誰」。若某條款寫得含糊到兩邊都能宣稱自己獲勝，它就沒有完成保險的功能。

A practical agreement usually covers aims and scope, roles and decision rights, access to and retention of data and code, publication and authorship principles, background and foreground intellectual property, confidentiality and export control, student rights, exit and termination arrangements, and the escalation path for disputes. It need not be long, but it must be specific enough to answer who may give what to whom, and when. If a clause is so vague that both sides can claim victory, it has not performed its insurance function.

### 心智模型四：溝通節奏決定團隊健康 Mental Model 4: Communication Cadence Determines Team Health

第四個心智模型把會議與訊息節奏看成團隊的循環系統。溝通太少，子組會在錯誤假設上工作數週；溝通太多，所有人被會議與即時訊息切碎，深度工作消失。健康的節奏通常分層：小組頻繁同步進度與阻塞，大組較少但正式地對齊方向與里程碑，書面紀錄則承載不需即時討論的資訊。判斷節奏是否合適的標準不是會議數量，而是問題被發現的延遲與決策被遺忘的頻率。

The fourth mental model treats meeting and messaging cadence as the team's circulatory system. With too little communication, subgroups work for weeks on false assumptions; with too much, everyone is fragmented by meetings and instant messages and deep work disappears. A healthy cadence is usually layered: small groups synchronise frequently on progress and blockers, the whole collaboration aligns less often but formally on direction and milestones, and written records carry information that needs no live discussion. The test of a cadence is not the number of meetings but the delay before problems are discovered and the frequency with which decisions are forgotten.

書面異步溝通在跨時區合作中尤其關鍵。把決定寫進決策紀錄、把分析狀態寫進共享筆記、把程式變更寫進提交訊息，等於讓不在場的人也能追上進度，並在日後爭議時提供事實基礎。口頭共識若沒有紀錄，幾個月後就會變成三種互相矛盾的回憶，這在作者與貢獻爭議中屢見不鮮。

Written asynchronous communication is especially critical in collaborations spanning time zones. Writing decisions into a decision log, analysis status into shared notes, and code changes into commit messages lets absent members catch up and provides a factual basis if disputes arise later. Verbal consensus without a record becomes, a few months later, three mutually contradictory memories, a pattern seen repeatedly in authorship and contribution disputes.

### 心智模型五：信用是結構問題，需要標準語言 Mental Model 5: Credit Is Structural and Needs a Standard Language

第五個心智模型指出，信用分配困難多半不是因為人品差，而是因為結構缺乏語言。當貢獻只有「作者或非作者」兩個格子，建造儀器三年的人、寫出核心演算法的人與提出關鍵想法的人被迫擠進同一標籤，爭議自然產生。Brand et al. (2015)介紹的 CRediT 分類提供十四種角色——構思、方法、軟件、驗證、形式分析、調查、資源、數據整理、原稿撰寫、審閱編輯、視覺化、監督、項目管理、經費取得——讓貢獻可以被逐項記錄，而非被名單次序含糊暗示。

The fifth mental model observes that credit disputes usually arise not from bad character but from a structure lacking language. When contribution has only two boxes, author or non-author, the person who built an instrument for three years, the person who wrote the core algorithm, and the person who supplied the key idea are forced into the same label, and conflict follows naturally. The CRediT taxonomy introduced by Brand and colleagues (2015) provides fourteen roles — conceptualisation, methodology, software, validation, formal analysis, investigation, resources, data curation, original-draft writing, review and editing, visualisation, supervision, project administration, and funding acquisition — so contributions can be recorded item by item instead of being vaguely implied by list order.

標準語言不能自動解決價值判斷：十四種角色中哪種最重要，仍取決於領域與具體工作。但它把爭論從「你不尊重我」轉化為「這項工作屬於哪個角色、證據在哪裡」，這正是可談判、可審查的層次。對學生而言，定期用這套語言記錄自己的角色，也是日後寫推薦信請求、求職陳述與論文致謝時的素材庫。

A standard language cannot automatically settle value judgements: which of the fourteen roles matters most still depends on the field and the specific work. But it converts the argument from "you do not respect me" into "which role does this work belong to, and where is the evidence", which is the level at which negotiation and review are possible. For students, regularly recording their roles in this language also builds the material they will later need for reference-letter requests, job statements, and thesis acknowledgements.

```mermaid
flowchart TD
    A[合作形成 Collaboration forms] --> B{規模與依賴 Scale and dependency}
    B -->|小團隊 Small team| C[輕量慣例 Lightweight norms]
    B -->|大型合作 Large collaboration| D[工作組與治理 Working groups and governance]
    C --> E[共享紀錄 Shared records]
    D --> E
    E --> F[可查核貢獻 Auditable contributions]
    F --> G[公平署名與能見度 Fair credit and visibility]
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：大型合作對小團隊 Fundamental Disagreement 1: Large Collaboration versus Small Team

支持大型合作的最強論證是問題本身的尺度：粒子對撞機、引力波干涉儀與大型巡天望遠鏡的建造和運行需要數百至數千人的專長，任何小團隊都無法獨立完成，集體署名因此誠實反映了知識生產方式。大型合作還能維持長期基礎設施、統一校準與內部審查，使結果在發表前已被眾多獨立小組交叉檢查，可靠性高於單一實驗室的匆忙宣稱。

The strongest argument for large collaboration is the scale of the problem itself: building and operating particle colliders, gravitational-wave interferometers, and large survey telescopes requires the expertise of hundreds to thousands of people, which no small team could supply alone, so collective authorship honestly reflects how the knowledge was produced. Large collaborations also sustain long-lived infrastructure, unified calibration, and internal review, so results are cross-checked by many independent subgroups before publication, giving higher reliability than a single laboratory's hasty claim.

支持小團隊的最強論證是責任與速度：兩至五人的合作中，每個人的貢獻清晰可見，決策只需一次討論，錯誤能迅速追溯到源頭，年輕研究者的名字也不會淹沒在千人名單中。小團隊更容易嘗試高風險想法，因為失敗的成本低、轉向快；許多概念突破正來自這種敏捷，而非委員會式的共識生產。

The strongest argument for small teams is accountability and speed: in a collaboration of two to five people, each person's contribution is clearly visible, decisions need a single discussion, errors can be traced quickly to their source, and a young researcher's name is not drowned in a list of a thousand. Small teams also try high-risk ideas more readily because failure is cheap and pivoting is fast; many conceptual breakthroughs come from this agility rather than from committee-style consensus production.

兩邊其實回答不同問題：大型合作解決「無人能獨力建造的儀器」問題，小團隊解決「需要快速迭代的想法」問題。成熟的物理學生態同時需要兩者，並在兩者之間流動——在大型合作中學習工程紀律與審查文化，在小團隊中練習獨立判斷與完整擁有一個問題。判斷某個項目應採哪種形態，要看瓶頸是資本與人力規模，還是想法的新穎性與迭代速度。

The two sides actually answer different questions: large collaborations solve the problem of instruments nobody can build alone, while small teams solve the problem of ideas needing rapid iteration. A mature physics ecosystem needs both, with people moving between them — learning engineering discipline and review culture in large collaborations, and practising independent judgement and complete ownership of a problem in small teams. Deciding which form a project should take depends on whether the bottleneck is capital and workforce scale, or novelty of ideas and iteration speed.

### 根本分歧二：共同領導對分包關係 Fundamental Disagreement 2: Co-Leadership versus Subcontracting

主張共同主要研究者模式的人認為，當兩個機構各自帶來不可替代的智力貢獻——例如一邊提供探測器技術、另一邊提供理論模型——治理權與署名權就應對等分享，經費也應直接撥付各機構。對等地位能激勵雙方投入最優秀的人員與想法，避免一方淪為單純的服務供應商，只交付規格書上的項目而不關心科學問題本身。

Advocates of the co-principal-investigator model argue that when two institutions each bring an irreplaceable intellectual contribution — one supplying detector technology, the other the theoretical model, for example — governance and authorship rights should be shared equally and funding should flow directly to each institution. Equal standing motivates both sides to commit their best people and ideas, and prevents one side from becoming a mere service vendor delivering specification items without caring about the scientific question itself.

主張分包模式的人則強調問責清晰：單一領導機構對資助者負全責，分包方交付定義明確的成果，付款與里程碑掛鈎，管理成本低。當工作確實是標準化服務——例如按規格加工零件或提供計算時數——硬套共同領導只會製造雙頭決策與責任模糊，反而傷害項目。

Advocates of subcontracting emphasise clear accountability: a single lead institution answers fully to the funder, subcontractors deliver well-defined outputs, payment is tied to milestones, and management cost stays low. When the work genuinely is a standardised service — machining parts to specification or providing computing hours, for instance — forcing a co-leadership structure only creates two-headed decisions and blurred responsibility, harming the project.

分歧的關鍵在於貢獻的性質而非禮貌：若夥伴的判斷會改變科學方向，他就是共同領導者；若夥伴的交付可被規格完整描述並驗收，他就是分包方。最常見的錯誤是名義上稱共同領導、實際上按分包管理，或反之，兩種錯位都會在署名與經費談判時爆發。

The key to the disagreement is the nature of the contribution, not politeness: if a partner's judgement can change the scientific direction, that partner is a co-leader; if the partner's deliverable can be completely described by specification and verified on delivery, that partner is a subcontractor. The most common error is calling someone a co-leader in name while managing them as a subcontractor, or the reverse, and both mismatches explode during authorship and funding negotiations.

### 根本分歧三：信用應如何排序 Fundamental Disagreement 3: How Credit Should Be Ordered

支持字母排序與集體署名的最強論證是它消除了零和競爭：當貢獻難以比較、且所有成員都通過合作的資格門檻時，按姓氏排列或以合作名稱署名能讓團隊專注於科學而非名次談判。粒子物理大型合作長期採用這種做法，正是因為探測器建造者的貢獻與分析者的貢獻不存在可信的共同量尺。

The strongest argument for alphabetical ordering and collective authorship is that it removes zero-sum competition: when contributions are hard to compare and every member has passed the collaboration's qualification threshold, ordering by surname or signing with the collaboration name lets the team focus on science rather than rank negotiation. Large particle-physics collaborations have long used this approach precisely because there is no credible common scale on which a detector builder's contribution and an analyst's contribution can be weighed.

支持貢獻加權排序的最強論證是訊號價值：招聘與晉升委員會需要分辨誰主導了工作，第一作者與通訊作者位置在許多領域承載了真實資訊，完全抹平次序等於把判讀成本轉嫁給外界，並可能掩蓋搭便車。對學生而言，能否成為第一作者往往直接影響下一階段的機會，制度若不承認這一點，就是假裝平等。

The strongest argument for contribution-weighted ordering is signal value: hiring and promotion committees need to tell who led the work, first- and corresponding-author positions carry real information in many fields, and flattening order completely merely shifts the interpretation cost onto outsiders while potentially hiding free-riding. For students, whether they can become first author often directly affects their next opportunity, and a system that refuses to acknowledge this is only pretending to be equal.

折衷方案是把次序與貢獻聲明分工：次序保留領域慣例的訊號，貢獻聲明提供逐項證據，推薦信再補上脈絡解釋。三者同時存在時，字母排序的合作也能讓內部貢獻被外界看見，貢獻排序的論文也不會只剩名次而無事實。爭議的真正敵人不是任何一種排序，而是排序規則在工作完成後才被臨時發明。

The compromise is to divide labour between order and contribution statements: order preserves the signal of field convention, the contribution statement supplies itemised evidence, and reference letters add contextual interpretation. When all three coexist, even alphabetically ordered collaborations can make internal contributions visible to outsiders, and contribution-ordered papers retain facts beyond mere rank. The true enemy in these disputes is not any particular ordering scheme, but ordering rules invented only after the work is done.

```mermaid
sequenceDiagram
    participant A as 機構甲 Institution A
    participant B as 機構乙 Institution B
    participant S as 學生 Student
    A->>B: 提出合作框架 Propose framework
    B->>A: 確認角色與數據權 Confirm roles and data rights
    A->>S: 明確論文題目範圍 Define thesis scope
    S->>A: 定期報告進度 Report progress
    B->>S: 提供方法審查 Provide methods review
    A->>B: 共同審閱稿件 Joint manuscript review
```

## 十個深度問題 Ten Deep Questions

1. 三位主要研究者、兩個機構的項目，應如何設計治理結構與溝通計劃，才能兼顧決策速度與對等參與？

   How should a project with three principal investigators at two institutions design its governance and communication plan to balance decision speed with equal participation?

2. 為甚麼 CRediT 十四種角色的分類，比「作者名單加腳註」更能支持公平的信用分配？

   Why does the fourteen-role CRediT taxonomy support fairer credit allocation than an author list plus a footnote?

3. 兩所大學與一家企業共同產生發明時，背景與前景知識產權應如何劃分與授權？

   When two universities and a company jointly produce an invention, how should background and foreground intellectual property be divided and licensed?

4. 為甚麼國際合作需要出口管制與數據跨境審查，即使研究本身看似純學術？

   Why does international collaboration require export-control and cross-border data review even when the research looks purely academic?

5. 嵌在大型合作中的學生，應如何確保論文題目、數據使用權與發表時機受到保護？

   How should a student embedded in a large collaboration ensure that their thesis topic, data-use rights, and publication timing are protected?

6. 為甚麼作者爭議是合作中最常見的衝突，而它往往在工作完成後才爆發？

   Why are authorship disputes the most common collaboration conflict, and why do they usually erupt only after the work is finished?

7. 醫學的 ICMJE 四項條件與物理大型合作的集體署名規則有何異同，各自的理據是甚麼？

   How do medicine's four ICMJE conditions differ from collective-authorship rules in large physics collaborations, and what justifies each?

8. 多站點實驗應如何統一校準、數據格式與品質檢查，才能讓跨組結果可比較？

   How should multi-site experiments unify calibration, data formats, and quality checks so that results across groups remain comparable?

9. 為甚麼團隊科學訓練日益被研究生課程強調，它補足了傳統學徒制訓練的甚麼缺口？

   Why is team-science training increasingly emphasised in graduate programmes, and what gap in traditional apprenticeship training does it fill?

10. 面對千人級合作如引力波或對撞機實驗，個人應如何理解署名資格、內部審查與自身能見度？

    In a thousand-person collaboration such as a gravitational-wave or collider experiment, how should an individual understand authorship qualification, internal review, and their own visibility?


## Deep Dive 1：作者資格、貢獻聲明與致謝的邊界 Deep Dive 1: Boundaries of Authorship, Contribution, and Acknowledgement

作者資格的判斷應從「此人是否對知識主張負有不可替代的責任」出發，而不是從職級、經費來源或實驗室歸屬出發。提出核心想法、設計方法、建造關鍵儀器、完成決定性分析、寫出使論證成立的文本，都是實質貢獻的常見形態；單純提供常規服務、例行量測、行政支援或經費，通常更適合致謝或貢獻聲明，除非該工作同時包含智力判斷並影響結論。

Judging authorship should start from whether the person bears irreplaceable responsibility for the knowledge claim, not from rank, funding source, or laboratory affiliation. Proposing the core idea, designing the method, building a key instrument, performing the decisive analysis, and writing the text that makes the argument stand are common forms of substantial contribution; merely providing routine services, standard measurements, administrative support, or funding usually fits acknowledgement or a contribution statement better, unless that work also involved intellectual judgement affecting the conclusion.

程式貢獻是物理合作中最常被低估的一類。寫出被全組依賴的模擬、重建或分析程式，選擇演算法並驗證其正確性，與建造硬體在知識生產上並無本質差別；若此人再參與解讀結果、審閱稿件並核准發表，便完全有理由列為作者。反之，若程式工作是按明確規格實現已知方法且作者不參與解讀，貢獻聲明中的軟件角色加上致謝可能更準確。關鍵在於智力判斷的深度，而非工作媒介是程式碼還是金屬。

Software contribution is among the most underestimated categories in physics collaborations. Writing the simulation, reconstruction, or analysis code on which the whole group depends, choosing algorithms and validating their correctness, differs in no essential way from building hardware as knowledge production; if that person also helps interpret results, reviews the manuscript, and approves publication, authorship is fully justified. Conversely, if the programming implemented a known method to a clear specification without participation in interpretation, a software role in the contribution statement plus acknowledgement may be more accurate. The key is the depth of intellectual judgement, not whether the medium is code or metal.

下圖把判斷流程畫成決策樹，但要提醒：決策樹是討論工具，不是自動裁決機。大型合作常以資格門檻取代逐篇判斷——成員完成一定服務工作並通過審查後，名字自動出現在合作論文上——這與醫學逐篇四條件模式不同，卻同樣試圖把「責任與貢獻」連結。學生加入任何合作時，第一件應查清的事就是該合作採用哪一種署名制度，以及自己何時、如何取得資格。

The diagram below draws the judgement as a decision tree, with a warning: a decision tree is a discussion tool, not an automatic adjudicator. Large collaborations often replace per-paper judgement with a qualification threshold — after completing defined service work and passing review, a member's name appears automatically on collaboration papers — which differs from medicine's per-paper four-condition model yet likewise tries to link responsibility with contribution. The first thing a student should clarify on joining any collaboration is which authorship system it uses, and when and how they will qualify.

```mermaid
flowchart TD
    A{實質智力貢獻 Substantial intellectual contribution?} -->|否 No| B[致謝 Acknowledgement]
    A -->|是 Yes| C{撰寫或關鍵修訂 Drafting or critical revision?}
    C -->|否 No| D[邀請參與修訂 Invite to revise]
    D --> E{願意參與 Willing to engage?}
    E -->|否 No| F[貢獻聲明 Contribution statement]
    E -->|是 Yes| G{核准並承擔責任 Approve and accept accountability?}
    C -->|是 Yes| G
    G -->|否 No| F
    G -->|是 Yes| H[列為作者 Authorship]
```

形式化地說（以下模型僅為示意 illustrative），可把第 $i$ 位成員的貢獻寫成多維向量，而非單一分數，因為構思、軟件與儀器建造不可通約。署名門檻因此應是向量條件：至少在一個核心維度達到實質水平，並同時滿足責任條件。把貢獻壓成單一數字看似客觀，實際上把價值判斷藏進權重裡，反而更不透明。

Formally speaking (the following model is illustrative only), member $i$'s contribution can be written as a multidimensional vector rather than a single score, because conceptualisation, software, and instrument building are incommensurable. The authorship threshold should therefore be a vector condition: reaching a substantial level in at least one core dimension while simultaneously satisfying the responsibility conditions. Compressing contribution into one number looks objective but actually hides value judgements inside the weights, making it less transparent.

$$\mathbf{c}_i = (c_i^{\text{idea}},\, c_i^{\text{method}},\, c_i^{\text{software}},\, c_i^{\text{data}},\, c_i^{\text{writing}}), \qquad \text{author}_i = \mathbb{1}\!\left[\max_k c_i^{k} \ge \tau\right] \cdot \mathbb{1}\!\left[\text{accountable}_i\right] \quad \text{(illustrative)}$$

## Deep Dive 2：工作組、治理與會議設計 Deep Dive 2: Working Groups, Governance, and Meeting Design

大型合作的治理本質上是把「誰能決定甚麼」寫清楚。常見層級包括合作發言人或項目領導、執行委員會、物理或技術協調人、各工作組召集人，以及負責發表與署名事務的委員會。每一層的權限應有書面定義：工作組決定技術細節，協調人裁決跨組介面衝突，執行層決定資源分配與對外承諾。當權限不清時，會議就會變成權力試探，決策在會後被私下推翻。

Governance in a large collaboration is essentially writing down who may decide what. Common layers include the collaboration spokesperson or project leader, an executive board, physics or technical coordinators, conveners of each working group, and committees responsible for publication and authorship matters. Each layer's authority should be defined in writing: working groups decide technical details, coordinators adjudicate cross-group interface conflicts, and the executive layer decides resource allocation and external commitments. When authority is unclear, meetings become power probes and decisions get privately overturned afterwards.

工作組的切分應沿著介面最少、依賴最清楚的邊界進行，例如探測器子系統、校準、事件重建、模擬、特定物理頻道分析。切分太粗，組內協調爆炸；切分太細，跨組介面爆炸。好的切分讓多數日常決定能在組內完成，只把真正影響他組的變更升級處理，並以介面文件記錄數據格式、版本與責任人。

Working groups should be divided along boundaries with the fewest interfaces and clearest dependencies, such as detector subsystems, calibration, event reconstruction, simulation, and specific physics-channel analyses. Divisions that are too coarse make intra-group coordination explode; divisions that are too fine make cross-group interfaces explode. A good division lets most daily decisions be made inside the group, escalates only changes that genuinely affect other groups, and records data formats, versions, and responsible persons in interface documents.

會議設計遵循同樣的分層邏輯：小組站會處理進度與阻塞，技術深挖會處理方法爭議，全體會議處理方向與里程碑，年度會議處理長期規劃與人事。每場會議應有議程、主持人、決策紀錄與行動項目；沒有決策或資訊增量的會議應改為書面更新。判斷會議健康的簡單測試是：會後每位出席者能否說出「決定了甚麼、誰負責、何時完成」。

Meeting design follows the same layered logic: small stand-ups handle progress and blockers, technical deep-dives handle method disputes, plenary meetings handle direction and milestones, and annual meetings handle long-term planning and personnel. Every meeting should have an agenda, a chair, a decision record, and action items; meetings with no decision or information gain should become written updates. A simple test of meeting health is whether every attendee can afterwards state what was decided, who is responsible, and by when.

協調成本隨人數的增長可用示意模型理解：若每對成員都需直接溝通，溝通路徑數隨人數平方增長，這正是階層與工作組存在的理由——把全連通網絡改造成樹狀與介面式網絡。模型不是要精確預測，而是提醒管理者：新增成員的邊際成本取決於他被連接到網絡的方式，好的介面設計能把平方增長壓回接近線性。

The growth of coordination cost with headcount can be understood through an illustrative model: if every pair of members must communicate directly, the number of communication paths grows with the square of the headcount, which is exactly why hierarchies and working groups exist — to convert a fully connected network into a tree-like, interface-based network. The model is not meant to predict precisely, but to remind managers that the marginal cost of a new member depends on how they are connected to the network, and good interface design can press quadratic growth back towards linear.

$$P(n) = \frac{n(n-1)}{2}, \qquad C_{\text{coord}} \approx \alpha P(n) \;\xrightarrow{\text{working groups}}\; \alpha' n \log n \quad \text{(illustrative)}$$

```mermaid
flowchart TD
    L[合作領導 Collaboration leadership] --> E[執行委員會 Executive board]
    E --> P[物理協調 Physics coordination]
    E --> T[技術協調 Technical coordination]
    E --> U[發表委員會 Publication committee]
    P --> W1[分析工作組 Analysis groups]
    T --> W2[探測器工作組 Detector groups]
    T --> W3[軟件與計算 Software and computing]
    U --> R[內部審查 Internal review]
    W1 --> R
    W2 --> R
    W3 --> R
```

## Deep Dive 3：程式與數據共享、可重現性 Deep Dive 3: Code and Data Sharing, and Reproducibility

跨組可重現性是協作研究最容易被口號化、也最值得工程化的部分。最低標準包括：程式進入版本控制且有可讀的提交訊息；數據有字典說明欄位、單位、校準版本與缺失值處理；分析環境被記錄或容器化；關鍵圖表能由單一指令從原始或中間數據重新生成；隨機種子被固定並寫明。這些做法看似瑣碎，卻決定了半年後另一組人能否驗證你的結果，還是只能相信你的記憶。

Reproducibility across groups is the part of collaborative research most easily reduced to a slogan and most worth engineering properly. Minimum standards include: code under version control with readable commit messages; a data dictionary specifying fields, units, calibration versions, and missing-value handling; the analysis environment recorded or containerised; key figures regenerable by a single command from raw or intermediate data; and random seeds fixed and documented. These practices look trivial, yet they decide whether another group can verify your result six months later or must simply trust your memory.

程式碼審查在合作中扮演雙重角色：它既是品質控制，也是知識傳播與信用證據。審查者學習了被審程式的設計，被審者獲得改進意見，審查紀錄則證明誰在何時做了甚麼判斷。健康的審查文化批評程式而非人格，區分「必須修正的錯誤」與「風格偏好」，並對新成員的第一批提交給予教學式回饋而非冷漠退回。

Code review plays a dual role in collaboration: it is both quality control and a vehicle for knowledge spread and credit evidence. Reviewers learn the design of the code they examine, authors receive improvement suggestions, and the review record proves who made which judgement when. A healthy review culture criticises code rather than persons, distinguishes errors that must be fixed from style preferences, and gives teaching-style feedback on newcomers' first submissions instead of cold rejection.

數據共享的障礙往往不是技術而是權利與誘因：數據生產者擔心被搶先發表，使用者擔心格式混亂與文件缺失，機構擔心合規風險。解法是把共享寫進協議——存取分級、禁運期（embargo）、引用與致謝要求、保存責任——並為數據整理工作本身給予信用，因為沒有人會長期免費維護他人使用的數據集。CRediT 的數據整理角色正是為此而設。

Obstacles to data sharing are usually about rights and incentives rather than technology: data producers fear being scooped, users fear chaotic formats and missing documentation, and institutions fear compliance risk. The solution is to write sharing into the agreement — access tiers, embargo periods, citation and acknowledgement requirements, retention responsibilities — and to give credit for data-curation work itself, because nobody will maintain a dataset for others' use for free indefinitely. The data-curation role in CRediT exists precisely for this purpose.

盲分析與內部審查是大型物理合作對可重現性的制度回應：分析者在揭盲前凍結選擇標準，避免無意識地調參數迎合期望結果；獨立審查組重跑關鍵步驟，檢查系統誤差評估是否完整。這些制度成本高昂，只在結果重要且偏倚風險大時值得，但其精神——先承諾程序、再看結果——值得任何規模的團隊借用，例如在看測試集表現前先寫下模型選擇規則。

Blind analysis and internal review are large physics collaborations' institutional response to reproducibility: analysts freeze selection criteria before unblinding, avoiding unconscious tuning towards expected results, and independent review groups rerun key steps and check whether systematic-uncertainty evaluation is complete. These institutions are expensive and worth it only when results matter and bias risk is high, but their spirit — commit to the procedure before seeing the result — is worth borrowing at any scale, for example by writing down model-selection rules before looking at test-set performance.

```mermaid
stateDiagram-v2
    [*] --> Draft: 提出分析 Proposal
    Draft --> Review: 內部審查 Internal review
    Review --> Draft: 要求修改 Revisions requested
    Review --> Frozen: 凍結選擇 Freeze selections
    Frozen --> Unblinded: 揭盲 Unblind
    Unblinded --> Published: 發表 Publish
    Published --> Archived: 歸檔數據與程式 Archive data and code
    Archived --> [*]
```

可重現性的示意模型可寫成條件機率的乘積：結果能被重現，要求數據、程式、環境與文件四者同時可用，任何一環缺失都會使整體機率大幅下降。這解釋了為何「程式還在某人筆電裡」是合作的單點故障，也說明投資文件與歸檔的回報是乘法性的而非加法性的。

An illustrative model of reproducibility can be written as a product of conditional probabilities: a result can be reproduced only if data, code, environment, and documentation are simultaneously available, and the loss of any one factor sharply reduces the overall probability. This explains why "the code is still on someone's laptop" is a single point of failure for a collaboration, and why investment in documentation and archiving pays multiplicative rather than additive returns.

$$P(\text{reproduce}) = P(\text{data}) \cdot P(\text{code} \mid \text{data}) \cdot P(\text{environment} \mid \text{code}) \cdot P(\text{docs} \mid \text{environment}) \quad \text{(illustrative)}$$


## Deep Dive 4：衝突、知識產權與跨學科張力 Deep Dive 4: Conflict, Intellectual Property, and Interdisciplinary Tension

合作衝突大致分三類：事實衝突（數據或方法誰對）、利益衝突（署名、經費、題目歸屬）與價值衝突（甚麼問題值得做、風險容忍度多高）。三類需要不同解法：事實衝突靠共同重跑與獨立驗證，利益衝突靠事前協議與第三方調解，價值衝突靠領導決策或分道揚鑣。把利益衝突偽裝成事實衝突來打，是最耗損團隊的做法，因為表面在爭方法，實際在爭信用，任何技術證據都無法平息。

Collaboration conflicts fall roughly into three kinds: factual conflicts (whose data or method is right), interest conflicts (authorship, funding, topic ownership), and value conflicts (which problems are worth doing and how much risk to tolerate). The three need different remedies: factual conflicts are settled by joint reruns and independent verification, interest conflicts by prior agreements and third-party mediation, and value conflicts by leadership decision or parting ways. Disguising an interest conflict as a factual one is the most corrosive move, because the surface argument is about method while the real stake is credit, and no technical evidence can settle it.

知識產權談判的核心區分是背景與前景：各方帶入合作的既有專利、程式與 know-how 歸原主所有並授權合作使用；合作期間新產生的發明則按協議約定的比例、發明人歸屬與機構政策處理，企業夥伴通常要求優先授權或保密審查期。學生應特別確認自己的論文發表權不會被無限期保密條款吞沒——合理的審查期以週或月計，無期限的否決權則應在簽約前就被挑戰。

The core distinction in intellectual-property negotiation is background versus foreground: pre-existing patents, code, and know-how that each party brings into the collaboration remain the owner's property and are licensed for collaborative use, while inventions created during the collaboration are handled according to agreed shares, inventor attribution, and institutional policy, with industry partners typically requesting preferential licensing or a confidentiality review period. Students should especially confirm that their right to publish a thesis will not be swallowed by an indefinite confidentiality clause — a reasonable review period is measured in weeks or months, whereas an unlimited veto should be challenged before signing.

跨學科團隊的張力多來自語言與證據標準的差異：物理學家說「模型」可能指可計算的方程，生物學家可能指概念圖，工程師可能指實體原型；統計顯著、機制解釋與實用性能在不同學科的權重也不同。Uzzi et al. (2013)發現高影響力工作常來自常規與非典型知識組合的混合，說明跨界確有回報，但回報的前提是團隊投入翻譯成本——共享詞彙表、共同的數據表示、互相參加對方的組會——否則跨學科只剩名義。

Tension in interdisciplinary teams mostly comes from differences in language and evidence standards: when physicists say "model" they may mean computable equations, biologists a conceptual diagram, engineers a physical prototype, and statistical significance, mechanistic explanation, and practical performance carry different weights across fields. Uzzi and colleagues (2013) found that high-impact work often mixes conventional and atypical knowledge combinations, showing that crossing boundaries does pay, but the payoff requires investing in translation costs — shared glossaries, common data representations, attending each other's group meetings — otherwise interdisciplinarity remains only nominal.

國際合作再加一層合規維度：某些探測器技術、程式與數據可能受出口管制，個人資料跨境傳輸受隱私法規約束，資助條件可能限制與特定機構的合作。這些審查不是官僚刁難，而是法律責任的邊界；研究者應在項目設計期就諮詢機構的研究合規單位，而不是在論文投稿或設備出貨前才發現問題。把合規寫進協議與時間表，是保護學生與夥伴雙方的成熟做法。

International collaboration adds a compliance dimension: some detector technologies, code, and data may be subject to export control, cross-border transfer of personal data is constrained by privacy law, and funding conditions may restrict collaboration with particular institutions. These reviews are not bureaucratic obstruction but boundaries of legal responsibility; researchers should consult their institution's research-compliance office during project design rather than discovering problems before manuscript submission or equipment shipment. Writing compliance into the agreement and the timeline is the mature way to protect both students and partners.

```mermaid
flowchart TD
    A[衝突出現 Conflict arises] --> B{類型 Type?}
    B -->|事實 Factual| C[共同重跑與獨立驗證 Joint rerun and verification]
    B -->|利益 Interest| D[查協議與調解 Check agreement and mediate]
    B -->|價值 Value| E[領導決策或分工 Leadership decision or split]
    C --> F[記錄結論 Record outcome]
    D --> F
    E --> F
    F --> G[更新協議 Update agreement]
```

## Deep Dive 5：學生的能見度、職業資本與退出 Deep Dive 5: Student Visibility, Career Capital, and Exit

對研究型學生而言，合作既是保護傘也是放大鏡：大型項目提供數據、儀器與共同作者網絡，但個人貢獻若不被記錄，就會在求職市場上蒸發。建立能見度的方法不是搶功，而是留痕——在工作組會議做報告並保存投影片，在程式庫留下可讀的提交與審查紀錄，主動撰寫內部技術筆記並取得編號，定期與導師確認自己的貢獻清單。這些痕跡在日後轉化為推薦信的具體事例與面試時的故事。

For research students, collaboration is both umbrella and magnifying glass: large projects provide data, instruments, and co-author networks, but personal contributions that go unrecorded evaporate in the job market. The way to build visibility is not credit-grabbing but leaving traces — presenting at working-group meetings and keeping the slides, leaving readable commits and review records in the codebase, volunteering to write internal technical notes and obtaining note numbers, and periodically confirming one's contribution list with the supervisor. These traces later become concrete examples in reference letters and stories in interviews.

職業資本還包括可攜帶的技能與關係：學會跨組溝通、審查他人程式、主持會議、寫協議與調解分歧，這些能力在學術與工業研發中同樣稀缺。Katz and Martin (1997)早已指出研究合作的定義與動機遠比共同署名豐富，包括取得設備、學習方法與建立聲譽；學生若只把合作看成論文生產線，就會錯過它作為訓練場的價值。反過來說，若合作只消耗學生時間而不給予技能、署名或題目所有權，學生有理由重新談判。

Career capital also includes portable skills and relationships: learning to communicate across groups, review others' code, chair meetings, write agreements, and mediate disagreements are abilities equally scarce in academia and industrial research. Katz and Martin (1997) long ago pointed out that the definition and motives of research collaboration go far beyond co-authorship, including access to equipment, learning methods, and building reputation; students who see collaboration only as a paper-production line miss its value as a training ground. Conversely, if a collaboration only consumes a student's time without giving skills, authorship, or topic ownership, the student has grounds to renegotiate.

退出與交接是合作倫理的最後一課：離開項目時應交還或歸檔數據與程式、寫交接文件、說明未完成工作的狀態，並確認離開後自己對已完成工作的署名權利與數據使用權。合作方也應在協議中預先寫明退出條款，避免把學生的人身自由當作項目保險。乾淨的退出保護雙方聲譽，因為物理學界很小，今天的夥伴就是明天的審稿人與招聘委員。

Exit and handover are the final lesson of collaboration ethics: when leaving a project, one should return or archive data and code, write handover documentation, state the condition of unfinished work, and confirm one's authorship rights and data-use rights for completed work after departure. Collaborations should likewise write exit terms into the agreement in advance, rather than treating a student's personal freedom as project insurance. A clean exit protects both sides' reputations, because physics is a small world and today's partner is tomorrow's referee and hiring-committee member.

學術能見度的累積可用示意模型表示為貢獻、證據與傳播的乘積：再大的貢獻，若無證據記錄或無人傳播，外界感知接近零；反之，善於展示小貢獻的人可能獲得不成比例的信用。模型提醒學生三者都要經營，也提醒導師與合作領導：制度應讓證據自動產生，例如貢獻聲明與內部筆記編號，而不是依賴個人自我宣傳的技巧。

The accumulation of scholarly visibility can be represented by an illustrative model as the product of contribution, evidence, and dissemination: however large the contribution, if there is no recorded evidence or nobody disseminates it, external perception approaches zero, while someone skilled at displaying small contributions may gain disproportionate credit. The model reminds students to cultivate all three factors, and reminds supervisors and collaboration leaders that institutions should make evidence arise automatically — through contribution statements and numbered internal notes, for example — rather than depending on individuals' self-promotion skills.

$$V_i = C_i \times E_i \times D_i \qquad \text{(illustrative: visibility = contribution $\times$ evidence $\times$ dissemination)}$$

```mermaid
timeline
    title 學生在合作中的成長 Student growth in a collaboration
    入門 Onboarding : 讀協議與文件 Read agreement and docs
    入門 Onboarding : 完成資格任務 Qualification task
    成長 Growth : 工作組報告 Group presentations
    成長 Growth : 程式審查 Code review
    主導 Leading : 擁有分析題目 Own an analysis topic
    主導 Leading : 撰寫內部筆記 Internal notes
    轉換 Transition : 論文與發表 Thesis and papers
    轉換 Transition : 交接與退出 Handover and exit
```


## 十個深度問題詳解 Detailed Solutions to the Ten Deep Questions

### 詳解 1：三位主要研究者、兩機構的治理設計 Solution 1: Governance for Three PIs at Two Institutions

先把決策分成三層：科學方向與資源分配由三位主要研究者組成的指導委員會以共識或多數決處理，並寫明僵局時的裁決方式，例如輪值主席加外部諮詢；技術介面由各工作組召集人決定，跨組衝突升級至協調人；日常執行由項目經理或輪值聯絡人追蹤里程碑。兩機構之間簽署備忘錄，涵蓋經費流向、數據與程式存取、署名原則、學生權益與退出條款，使治理不依賴個人關係。

First divide decisions into three layers: scientific direction and resource allocation are handled by a steering committee of the three principal investigators by consensus or majority, with a written tie-breaking method such as a rotating chair plus external advice; technical interfaces are decided by working-group conveners, with cross-group conflicts escalated to a coordinator; daily execution is tracked against milestones by a project manager or rotating contact person. The two institutions sign a memorandum covering funding flows, data and code access, authorship principles, student rights, and exit terms, so governance does not depend on personal relationships.

溝通計劃與治理層級對齊：工作組每週同步進度與阻塞，指導委員會每月檢視里程碑與風險，全體每季對齊方向並更新決策紀錄，所有決定寫入共享文件而非只留在會議口頭。學生在兩個機構各有一名明確的日常指導者，避免「兩個老闆等於沒有老闆」。這套設計的檢驗標準是：任何成員被問到某項決定由誰作出、依據甚麼，都能在十分鐘內找到紀錄。

The communication plan aligns with the governance layers: working groups synchronise weekly on progress and blockers, the steering committee reviews milestones and risks monthly, the whole project aligns direction and updates the decision log quarterly, and all decisions are written into shared documents rather than left as meeting talk. Each student has one clearly named day-to-day supervisor at each institution, avoiding the trap where two bosses mean no boss. The test of the design is that any member, asked who made a given decision and on what basis, can find the record within ten minutes.

### 詳解 2：CRediT 為何優於名單加腳註 Solution 2: Why CRediT Beats a List plus Footnote

作者名單加腳註的問題是資訊量太低且格式不統一：腳註文字自由書寫，無法被資料庫索引、無法跨論文比較，也常被期刊版面壓縮或刪除。CRediT 把貢獻拆成十四種標準角色，使「軟件」「數據整理」「驗證」等傳統上隱形的勞動變成可查詢的結構化資料，資助機構與招聘委員會可以據此辨認不同類型的專長。

The problem with an author list plus footnote is low information content and non-uniform format: footnote text is free-form, cannot be indexed by databases, cannot be compared across papers, and is often compressed or dropped by journal layout. CRediT decomposes contribution into fourteen standard roles, turning traditionally invisible labour such as software, data curation, and validation into queryable structured data from which funders and hiring committees can recognise different kinds of expertise.

它同時改變談判的性質：爭議從「我應不應該在名單上」擴展為「我的角色記錄是否準確」，後者有證據可查、粒度更細，也讓未達作者門檻但貢獻真實的人獲得正式記錄。當然 CRediT 不能替代署名判斷，也不能量化每個角色的份量，但作為共同語言，它把信用分配從印象政治推向證據政治，這正是 Brand et al. (2015)推廣此分類的初衷。

It also changes the nature of negotiation: disputes expand from whether someone should be on the list to whether their recorded roles are accurate, the latter being checkable against evidence, finer-grained, and giving formal recognition to people whose contributions are real but below the authorship threshold. CRediT of course cannot replace authorship judgement or quantify the weight of each role, but as a shared language it moves credit allocation from impression politics towards evidence politics, which was exactly the intention of Brand and colleagues (2015) in promoting the taxonomy.

### 詳解 3：兩校一企的知識產權結構 Solution 3: IP Structure for Two Universities and a Company

第一步是盤點背景知識產權：各方列出帶入項目的專利、程式、數據與專有技術，確認所有權與授權範圍，避免日後把舊成果誤認為新發明。第二步約定前景知識產權：合作期間產生的發明按發明人所屬機構與貢獻比例共有或歸一方所有並授權他方，企業夥伴通常取得優先談判授權的權利與有限保密審查期，學術方保留研究與教學使用權及發表權。

The first step is inventorying background intellectual property: each party lists the patents, code, data, and proprietary technology it brings into the project and confirms ownership and licence scope, avoiding later confusion of old results with new inventions. The second step agrees foreground intellectual property: inventions arising during the collaboration are co-owned according to inventors' institutions and contribution shares, or owned by one party and licensed to the others, with the industry partner typically receiving a preferential right to negotiate a licence and a limited confidentiality review period, while the academic parties retain research and teaching use and publication rights.

學生條款必須單獨寫明：論文提交與公開答辯的權利、保密審查的最長期限、以及若企業決定申請專利時論文延遲公開的上限。所有條款應由各機構的技術轉移或研究辦公室審閱，因為個別研究者通常無權代表機構讓渡權利。協議簽署前先做這件事的成本是幾次會議，事後補做的成本可能是一項無法發表的論文。

Student clauses must be written explicitly: the right to submit and publicly defend the thesis, the maximum confidentiality-review period, and the cap on delayed thesis release if the company decides to file a patent. All terms should be reviewed by each institution's technology-transfer or research office, because individual researchers usually have no authority to assign institutional rights. Doing this before signing costs a few meetings; doing it afterwards may cost an unpublishable thesis.

### 詳解 4：國際合作為何需要出口管制審查 Solution 4: Why International Collaboration Needs Export-Control Review

出口管制的對象不只是武器成品，也包括可用於軍事或雙用途的技術、軟件與技術資料，某些高性能探測器、雷射、計算與加密技術都可能在清單上。把受管制技術資料傳給境外夥伴、在會議上口頭分享、甚至讓特定國籍人員存取實驗室系統，在部分司法管轄區都可能構成「視同出口」。純學術動機不能豁免法律責任，這是研究者最常誤解的一點。

Export control covers not only finished weapons but also technology, software, and technical data usable for military or dual-use purposes, and certain high-performance detectors, lasers, computing, and encryption technologies may be on the lists. Sending controlled technical data to overseas partners, sharing it verbally at meetings, or even letting persons of particular nationalities access laboratory systems can constitute a "deemed export" in some jurisdictions. Purely academic motivation does not exempt legal responsibility, which is the point researchers most often misunderstand.

實務做法是在項目設計期向機構合規單位申報合作夥伴、技術內容與數據流向，取得分類判斷與必要的許可，並把審查節點寫進時間表與協議。數據跨境還涉及個人資料保護與資助條件，兩者應一併檢查。提前審查通常只增加文書工作，事後被發現違規則可能導致罰款、資助終止與個人責任，兩者成本完全不對稱。

In practice, teams should declare partners, technical content, and data flows to the institutional compliance office during project design, obtain classification judgements and any necessary licences, and write review checkpoints into the timeline and agreement. Cross-border data also implicates personal-data protection and funding conditions, which should be checked together. Early review usually adds only paperwork, whereas a later-discovered violation can bring fines, funding termination, and personal liability — the costs are entirely asymmetric.

### 詳解 5：保護合作中學生的論文權益 Solution 5: Protecting a Student's Thesis Rights in a Collaboration

保護的起點是題目界定：學生與導師及合作領導書面確認論文題目的範圍、預期數據來源、以及該題目在合作內部是否被保留給學生一段合理時間，避免同一分析被資深成員搶先完成。接著確認數據與程式使用權在學生畢業或離開後如何延續、內部審查對論文章節的適用方式、以及發表時機的協調規則，例如論文公開與合作論文投稿的先後安排。

Protection starts with topic definition: the student, supervisor, and collaboration leadership confirm in writing the thesis topic's scope, expected data sources, and whether the topic is reserved for the student within the collaboration for a reasonable period, preventing the same analysis from being completed first by a senior member. Next they confirm how data and code use rights continue after graduation or departure, how internal review applies to thesis chapters, and the coordination rules for publication timing, such as the ordering of thesis release and collaboration-paper submission.

學生自己也要經營證據：保存分析筆記、報告投影片與程式提交紀錄，定期與導師核對貢獻清單，並在合作會議中主動報告進度，使題目所有權成為公開事實而非私下默契。若出現題目被侵佔或署名被稀釋的跡象，應先用書面紀錄與導師溝通，再循合作的申訴或調解程序升級，而不是沉默到畢業前才爆發。

Students must also cultivate their own evidence: keep analysis notes, presentation slides, and code-commit records, check the contribution list with the supervisor regularly, and proactively report progress in collaboration meetings so that topic ownership becomes public fact rather than private understanding. If signs appear of topic encroachment or diluted authorship, the student should first communicate with the supervisor using the written record, then escalate through the collaboration's appeal or mediation procedure, rather than staying silent until just before graduation.


### 詳解 6：作者爭議為何最常見且最晚爆發 Solution 6: Why Authorship Disputes Are Common and Late

作者爭議常見，是因為署名同時承載信用、責任與職業機會三種價值，而貢獻本身又難以客觀量測：想法、勞動、資源與寫作之間沒有共同貨幣，每個人都傾向高估自己那一份。它最晚爆發，則因為工作進行中大家專注於解決問題，署名被視為「以後再說」的行政事項；等結果成形、論文價值變得具體，排序與名單的每一格都突然有了價格，談判也從合作模式切換成分配模式。

Authorship disputes are common because authorship carries three values at once — credit, responsibility, and career opportunity — while contribution itself is hard to measure objectively: ideas, labour, resources, and writing have no common currency, and everyone tends to overvalue their own share. They erupt late because during the work everyone focuses on solving problems and authorship is treated as an administrative matter for later; once results take shape and the paper's value becomes concrete, every slot in the order and list suddenly has a price, and negotiation switches from cooperation mode to allocation mode.

預防之道是把署名討論提前並常態化：項目開始時約定原則與排序慣例，中途以貢獻聲明草稿記錄角色，投稿前留出正式確認期並設申訴路徑。即使最終名單與初期預期不同，有紀錄的演變也比投稿前夜的突襲容易接受。導師在此負有特殊責任，因為學生在權力不對等下很難主動提出署名要求。

The prevention is to move authorship discussion earlier and make it routine: agree principles and ordering conventions at the project's start, record roles in draft contribution statements along the way, and leave a formal confirmation period with an appeal path before submission. Even if the final list differs from early expectations, a documented evolution is easier to accept than an ambush on the night before submission. Supervisors bear special responsibility here, because students under power asymmetry find it hard to raise authorship claims themselves.

### 詳解 7：ICMJE 與物理集體署名的異同 Solution 7: ICMJE versus Physics Collective Authorship

相同點在於兩者都試圖連結貢獻與責任、排斥純榮譽署名，並要求署名者能為工作站台。不同點在於單位與時機：ICMJE 以單篇論文為單位，要求每位作者同時滿足實質貢獻、撰寫或修訂、核准、承擔責任四項條件；物理大型合作以成員資格為單位，成員完成資格任務、持續參與合作運作後，名字出現在合作論文上，即使未直接參與該篇分析的寫作。

The similarity is that both try to link contribution with responsibility, reject purely honorary authorship, and require signatories to stand behind the work. The difference lies in unit and timing: the ICMJE takes the single paper as the unit and requires every author to satisfy all four conditions of substantial contribution, drafting or revision, approval, and accountability, whereas large physics collaborations take membership as the unit, so that after completing qualification tasks and continuing to participate in the collaboration's operation, a member's name appears on collaboration papers even without directly joining that paper's analysis or writing.

各自的理據來自知識生產方式的差異：臨床研究中每篇論文的責任可追溯到具體個人，逐篇審查可行；探測器合作中每篇論文都依賴數千人多年建造與維護的基礎設施，逐篇排除建造者反而失真。理解這一點，學生就不會用一套標準嘲笑另一套，而是先問「這個領域的知識是如何被生產的」，再判斷署名制度是否誠實反映了那個過程。跨領域合作時，兩套制度的接縫正是協議必須事先寫明之處。

Each rationale comes from a different mode of knowledge production: in clinical research, responsibility for each paper is traceable to specific individuals and per-paper review is feasible, whereas in detector collaborations every paper depends on infrastructure built and maintained by thousands over years, so excluding builders paper by paper would be the distortion. Understanding this, students will not mock one system with the other's standard but will first ask how knowledge in this field is produced, then judge whether the authorship system honestly reflects that process. In cross-disciplinary work, the seam between the two systems is exactly what the agreement must specify in advance.

### 詳解 8：多站點實驗的數據品質統一 Solution 8: Unifying Data Quality across Multi-Site Experiments

統一的第一層是定義：共同的數據字典、單位、時間戳格式、校準常數版本與缺失值編碼，使不同站點產生的檔案能被同一套程式讀取。第二層是校準：共享參考樣本或標準源、定期交叉量測、把站點間偏差量化為系統誤差的一部分，而非假設所有儀器天然一致。第三層是品質檢查：自動化監測圖與警報、異常數據的標記而非刪除、以及品質決策的書面紀錄。

The first layer of unification is definition: a common data dictionary, units, timestamp formats, calibration-constant versions, and missing-value codes, so files from different sites can be read by the same code. The second layer is calibration: shared reference samples or standard sources, periodic cross-measurements, and quantifying inter-site deviations as part of the systematic uncertainty rather than assuming all instruments naturally agree. The third layer is quality checking: automated monitoring plots and alarms, flagging rather than deleting anomalous data, and written records of quality decisions.

組織上需要一名跨站點的數據協調角色與定期的校準會議，負責仲裁格式變更並公告版本。任何站點私自改變格式或校準而不通知，都是對全體的可重現性攻擊。把這套制度想成多站點臨床試驗的物理版並不誇張：結論的可信度上限，由最弱站點的數據紀律決定。

Organisationally this needs a cross-site data-coordination role and regular calibration meetings to arbitrate format changes and announce versions. Any site privately changing formats or calibration without notice is attacking everyone's reproducibility. Thinking of this system as the physics version of a multi-site clinical trial is no exaggeration: the ceiling on the conclusion's credibility is set by the data discipline of the weakest site.

### 詳解 9：團隊科學訓練補足的缺口 Solution 9: The Gap Team-Science Training Fills

傳統學徒制訓練擅長傳授單一實驗室的技藝與品味，卻很少系統教授跨組協調、協議談判、衝突調解、數據治理與信用記錄，因為這些能力在導師自己的養成過程中多半靠摸索。結果是學生技術上合格，卻在第一次大型合作中因不懂署名慣例、會議政治或程式審查禮儀而吃虧，這些虧本可避免。

Traditional apprenticeship training excels at transmitting a single laboratory's craft and taste, but rarely teaches cross-group coordination, agreement negotiation, conflict mediation, data governance, and credit recording systematically, because supervisors themselves mostly learned these abilities by trial and error. The result is students who are technically qualified yet suffer in their first large collaboration from not knowing authorship conventions, meeting politics, or code-review etiquette — losses that were avoidable.

團隊科學訓練把這些隱性知識顯性化：用案例練習署名談判、用模板練習寫合作備忘錄、用模擬會議練習主持與記錄。它不能替代真實經驗，但能讓學生在代價低的環境先犯錯。對研究生課程而言，投資這類訓練的回報是更少的爭議、更快的上手速度，以及學生畢業後在工業與學術團隊中的即戰力。

Team-science training makes this tacit knowledge explicit: practising authorship negotiation with cases, drafting collaboration memoranda from templates, and rehearsing chairing and record-keeping in simulated meetings. It cannot replace real experience, but it lets students make mistakes first in a low-cost environment. For graduate programmes, the return on such training is fewer disputes, faster onboarding, and graduates who are immediately effective in industrial and academic teams.

### 詳解 10：在千人級合作中理解署名與能見度 Solution 10: Authorship and Visibility in a Thousand-Person Collaboration

先理解制度：查清資格任務的內容與期限、署名名單的產生方式、內部審查流程、以及分析題目的申請與保留規則。引力波與對撞機合作的論文名單雖長，但內部人人都知道誰主導了哪個分析、誰維護了哪個子系統，這種內部聲譽是真實的職業貨幣，只是需要透過報告、筆記與推薦信翻譯給外界。

First understand the system: clarify the content and deadline of qualification tasks, how the author list is generated, the internal review process, and the rules for proposing and reserving analysis topics. Author lists in gravitational-wave and collider collaborations are long, but insiders all know who led which analysis and who maintains which subsystem; this internal reputation is real career currency, it just needs translating for outsiders through talks, notes, and reference letters.

再經營個人位置：選擇一個能完整擁有的分析或技術題目，在工作組中定期報告，爭取會議演講與內部筆記編號，並與兩三位能具體描述你貢獻的資深成員建立工作關係。不要把千人名單視為埋沒，而視為需要主動導航的聲譽市場；同時保持一份合作外的個人作品或技能，避免履歷完全依賴單一集體的節奏。Abbott et al. (2016) 與 Aad et al. (2012)的合作論文正是這種集體署名的著名例子，名單背後是多年基礎設施勞動的誠實記錄。

Then cultivate your personal position: choose an analysis or technical topic you can own completely, report regularly in the working group, seek conference talks and internal-note numbers, and build working relationships with two or three senior members who can describe your contribution concretely. Do not treat the thousand-person list as burial but as a reputation market requiring active navigation, and meanwhile maintain personal work or skills outside the collaboration so your record does not depend entirely on one collective's pace. The collaboration papers of Abbott and colleagues (2016) and Aad and colleagues (2012) are famous examples of such collective authorship, with the list honestly recording years of infrastructure labour behind it.

## 總結與自學檢查 Summary and Self-Study Check

協作研究的核心判斷可以壓縮成五句話：規模要與治理匹配，署名是責任契約，協議要在關係良好時簽，溝通節奏決定問題被發現的速度，信用需要標準語言與證據。學生若能在加入任何團隊的第一個月問清署名制度、數據權利、會議與決策方式、自己的題目邊界與退出條款，就已避開了大多數可避免的合作傷害。

The core judgements of collaborative research compress into five sentences: scale must match governance, authorship is a contract of responsibility, agreements should be signed while relations are good, communication cadence determines how fast problems are discovered, and credit needs a standard language plus evidence. A student who, in the first month of joining any team, clarifies the authorship system, data rights, meeting and decision methods, the boundaries of their own topic, and the exit terms has already avoided most avoidable collaboration harm.

自學檢查的方法是拿自己正在參與或即將參與的一個合作，逐項寫下：成員與角色、決策層級、數據與程式的存放位置、署名規則、自己的貢獻證據、以及若明天離開需要交接甚麼。寫不出來的項目就是需要向導師或合作領導詢問的清單。這份清單本身，就是本章從知識轉化為行動的證據。

A self-study check is to take a collaboration you are in or about to join and write down, item by item: members and roles, decision layers, where data and code live, authorship rules, evidence of your own contributions, and what you would need to hand over if you left tomorrow. Items you cannot write become the list of questions for your supervisor or collaboration leadership. That list itself is the evidence that this chapter has turned from knowledge into action.

```mermaid
gitGraph
    commit id: "init agreement"
    branch analysis
    commit id: "add calibration"
    commit id: "freeze selection"
    checkout main
    merge analysis id: "internal review passed"
    commit id: "archive release"
```

## References 參考文獻

- Abbott, B. P., et al. (2016). Observation of Gravitational Waves from a Binary Black Hole Merger. *Physical Review Letters*, 116, 061102.
- Aad, G., et al. (2012). Observation of a New Particle in the Search for the Standard Model Higgs Boson with the ATLAS Detector at the LHC. *Physics Letters B*, 716, 1–29.
- Brand, A., Allen, L., Altman, M., Hlava, M., & Scott, J. (2015). Beyond Authorship: Attribution, Contribution, Collaboration, and Credit. *Learned Publishing*, 28, 151–155.
- International Committee of Medical Journal Editors (2023). *Recommendations for the Conduct, Reporting, Editing, and Publication of Scholarly Work in Medical Journals*.
- Jones, B. F., Wuchty, S., & Uzzi, B. (2008). Multi-University Research Teams: Shifting Impact, Geography, and Stratification in Science. *Science*, 322, 1259–1262.
- Katz, J. S., & Martin, B. R. (1997). What Is Research Collaboration? *Research Policy*, 26, 1–18.
- Merton, R. K. (1968). The Matthew Effect in Science. *Science*, 159, 56–63.
- Uzzi, B., Mukherjee, S., Stringer, M., & Jones, B. (2013). Atypical Combinations and Scientific Impact. *Science*, 342, 468–472.
- Wuchty, S., Jones, B. F., & Uzzi, B. (2007). The Increasing Dominance of Teams in Production of Knowledge. *Science*, 316, 1036–1039.
