# MPhil 7610 — Open Science（開放科學）

## 導論：物理學為甚麼特別適合談開放

物理學長期依賴共享的儀器、共享的理論語言與可公開檢驗的推導，因此開放科學對物理研究者而言並非外加的行政要求，而是把既有學術習慣制度化。從 arXiv 預印本、公開的探測器校準資料，到可重跑的模擬程式碼，開放的對象逐步由論文成品擴展至產生結論的整個證據鏈。當讀者只能看到圖表而不能取得資料、程式與參數設定時，他們可以欣賞結論，卻難以判斷結論對分析選擇有多敏感；反之，當證據鏈可檢查，批評便能針對具體假設、程式錯誤或統計處理，而不流於印象之爭。

Physics has long depended on shared instruments, a shared theoretical language, and publicly checkable derivations, so open science is not an external administrative burden for physicists but an institutionalisation of existing scholarly habits. From arXiv preprints and public detector-calibration data to rerunnable simulation code, the object of openness has expanded from the finished paper to the whole chain of evidence that produced its conclusions. When readers see only figures, without data, code, or parameter settings, they can admire a conclusion but cannot judge how sensitive it is to analytic choices; when the evidence chain is inspectable, criticism can target specific assumptions, coding errors, or statistical treatments rather than impressions.

開放並不等於毫無條件地把所有檔案上載。真正成熟的開放實踐包含四個判斷：甚麼應該公開、何時公開、以何種授權公開，以及公開後他人能否實際理解與重用。個人資料、受合約限制的合作組資料、未完成校準的原始訊號、可能被誤用的雙用途細節，都可能需要受控存取或延遲釋放；但限制應該有理由、有期限、有審查機制，而不是以「資料未整理好」作為無限期封存的藉口。本章因此同時討論開放的收益與風險，並把每一項主張放回可驗證的機制之中。

Openness does not mean uploading every file unconditionally. Mature open practice involves four judgements: what should be shared, when, under what licence, and whether others can actually understand and reuse it afterwards. Personal data, collaboration data under agreement, uncalibrated raw signals, and potentially misusable dual-use details may require controlled access or delayed release; yet restrictions should have a reason, a time limit, and a review mechanism, rather than using "the data are not tidy yet" as an excuse for indefinite withholding. This chapter therefore discusses both the benefits and the risks of openness, and ties every claim back to a checkable mechanism.

本章的學習目標是建立一套可操作的決策框架：投稿前如何選擇預印本與期刊路線，實驗或模擬開始前如何寫資料管理計劃，分析期間如何保存版本與隨機種子，發表時如何為資料與軟件取得持久識別碼，以及面對資助者要求、合作組規範與被搶先發表的憂慮時如何權衡。這些技能表面上屬於研究管理，實質上直接影響科學結論的可信度；一個不能被重跑的結果，即使圖表漂亮，也只完成了科學論證的一半。

The learning goal of this chapter is an operational decision framework: how to choose preprint and journal routes before submission, how to write a data management plan before an experiment or simulation begins, how to preserve versions and random seeds during analysis, how to obtain persistent identifiers for data and software at publication, and how to weigh funder requirements, collaboration rules, and fears of being scooped. These skills look like research management, but they directly affect the credibility of scientific conclusions; a result that cannot be rerun, however beautiful its figures, has completed only half of a scientific argument.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 操作含義 Operational meaning |
|---|---|---|
| 開放科學 | Open science | 公開論文、資料、程式、方法與評審過程的總稱 Umbrella term for open papers, data, code, methods, and review |
| 開放取用 | Open access (OA) | 讀者可免費合法閱讀並再利用論文 Free, lawful reading and reuse of a paper |
| 金色開放取用 | Gold OA | 論文在開放期刊發表，常收文章處理費 Published in an OA journal, often with an APC |
| 綠色開放取用 | Green OA | 作者把手稿存入知識庫或預印本伺服器 Author deposits a manuscript in a repository or preprint server |
| 鑽石開放取用 | Diamond OA | 作者與讀者均不付費，由機構資助 Neither author nor reader pays; institutionally funded |
| 混合式期刊 | Hybrid journal | 訂閱期刊提供付費開放選項 Subscription journal offering a paid OA option |
| 文章處理費 | Article processing charge (APC) | 為開放發表支付的費用 Fee paid for open publication |
| 預印本 | Preprint | 未經同行評審而公開的手稿 Public manuscript before peer review |
| 註冊報告 | Registered report | 資料收集前先評審研究設計 Design reviewed before data collection |
| 預註冊 | Preregistration | 事先記錄假設、樣本與分析計劃 Advance record of hypotheses, sample, and analysis plan |
| 開放資料 | Open data | 可自由存取、使用與再分發的資料 Data freely accessible, usable, and redistributable |
| 開放程式碼 | Open code | 附授權公開的分析或模擬程式碼 Public analysis or simulation code with a licence |
| 可重現性 | Reproducibility | 同資料同方法得到同結果 Same data and methods give the same results |
| 可複製性 | Replicability | 新資料同方法得到一致結論 New data and similar methods give consistent conclusions |
| 可重複性 | Repeatability | 同團隊同設備重測結果一致 Same team and setup obtain consistent results |
| FAIR 原則 | FAIR principles | 可尋找、可存取、可互通、可重用 Findable, Accessible, Interoperable, Reusable |
| 後設資料 | Metadata | 描述資料內容、來源與條件的資料 Data describing content, provenance, and conditions |
| 持久識別碼 | Persistent identifier (PID) | 長期穩定的物件標識，如 DOI Long-lived object identifier such as a DOI |
| 數位物件識別碼 | Digital Object Identifier (DOI) | 可解析至落地頁的持久連結 Persistent link resolving to a landing page |
| 資料知識庫 | Data repository | 保存並提供資料存取的平台 Platform preserving and serving data |
| 資料管理計劃 | Data management plan (DMP) | 規劃資料生命週期的文件 Document planning the data life cycle |
| 授權條款 | Licence | 規定他人可如何使用作品的法律條款 Legal terms governing reuse |
| 知識共享 | Creative Commons (CC) | 常用的內容授權家族 Common family of content licences |
| 著作人格權歸屬 | Attribution | 使用時須標示原作者 Credit to the original creator is required |
| 禁止商業使用 | Non-commercial (NC) | 不得作商業用途 No commercial use permitted |
| 相同方式分享 | Share-alike (SA) | 衍生作品須以相同授權釋出 Derivatives must use the same licence |
| 寬鬆授權 | Permissive licence | 如 MIT、Apache，限制較少 Few restrictions, e.g. MIT and Apache |
| 著作傳授權 | Copyleft licence | 如 GPL，衍生作品須保持開放 Derivatives must remain open, e.g. GPL |
| 版本控制 | Version control | 追蹤檔案變更歷史，如 Git Tracking file history, e.g. Git |
| 容器化 | Containerisation | 打包程式與依賴環境，如 Docker Packaging code with dependencies, e.g. Docker |
| 隨機種子 | Random seed | 固定隨機數序列以便重跑 Fixing a random sequence for reruns |
| 出版偏倚 | Publication bias | 陽性結果較易被發表的傾向 Positive results are more likely to be published |
| 搶先發表 | Scooping | 競爭者先發表相同發現 A competitor publishes the same finding first |
| 禁運期 | Embargo | 公開前的一段延遲期 Delay period before release |
| 受控存取 | Controlled access | 經申請與審核後才可取得資料 Access only after application and review |
| 資助者要求 | Funder mandate | 資助機構對開放的規定 Funder rules requiring openness |
| 研究者識別碼 | ORCID iD | 區分同名研究者的持久編號 Persistent identifier distinguishing researchers |
| 軟件引用 | Software citation | 如引用論文般引用程式碼 Citing code as one cites a paper |
| 負面結果 | Negative result | 未支持假設或未偵測到效應的結果 Result not supporting a hypothesis or detecting no effect |
| 開放同行評審 | Open peer review | 評審者身分或報告公開 Identities or reports in review are public |

## 五個核心心智模型

### 心智模型一：證據鏈而非成品

第一個心智模型是把科學產出看成證據鏈，而非只有論文成品。結論的可信度取決於鏈上最弱的一環：儀器校準若未記錄、篩選條件若未說明、程式版本若無法確定，即使統計顯著性很高，讀者仍無法排除系統性錯誤。開放資料與程式碼的價值，正在於把這些原本隱藏的環節變成可檢查的物件；Wilkinson et al. (2016) 提出 FAIR 原則時，強調的正是機器與人類都能找到、理解並重用資料，而非單純把檔案放上網絡。

The first mental model treats scientific output as a chain of evidence rather than only a finished paper. Credibility depends on the weakest link in that chain: if instrument calibration is unrecorded, selection criteria are unstated, or the code version cannot be determined, readers cannot rule out systematic error however high the statistical significance. The value of open data and code lies in turning these hidden links into inspectable objects; when Wilkinson et al. (2016) proposed the FAIR principles, they stressed that both machines and humans should be able to find, understand, and reuse data, not merely that files sit somewhere online.

因此，寫論文時應反過來問：若一位有能力的同行想推翻我的結論，她需要哪些材料？答案通常包括原始或處理後資料、分析程式、參數檔、環境說明、校準常數的來源，以及被排除資料的理由。把這份清單在研究開始時就建立，成本遠低於投稿後被評審者追問時才補救；這也是資料管理計劃應在實驗設計階段撰寫、而非結案時應付式填寫的原因。

When writing a paper, therefore, ask in reverse: if a competent peer wanted to overturn my conclusion, what materials would she need? The answer usually includes raw or processed data, analysis code, parameter files, environment specifications, the provenance of calibration constants, and reasons for excluded data. Building that list at the start of a project costs far less than reconstructing it after reviewers ask; this is why a data management plan belongs in the design stage rather than being filled in perfunctorily at the end.

### 心智模型二：優先權來自時間戳，而非保密

第二個心智模型是：學術優先權主要由可驗證的時間戳建立，而非由保密建立。預印本伺服器記錄投稿日期與版本歷史，使作者能在同行評審完成前公開宣示「我們在此時已得到此結果」；Ginsparg (2011) 回顧 arXiv 的發展時指出，物理學界早已習慣以預印本作為主要溝通渠道，期刊發表則承擔認證與歸檔功能。保密固然避免被看見，卻也無法證明自己先完成；一旦競爭者發表，保密者反而處於被動。

The second mental model is that scholarly priority is established mainly by a verifiable timestamp, not by secrecy. A preprint server records submission dates and version history, allowing authors to declare publicly, before peer review ends, "we had this result at this time"; reviewing the development of arXiv, Ginsparg (2011) noted that physicists had long used preprints as the primary communication channel, with journal publication serving certification and archiving. Secrecy avoids being seen, but it cannot prove who finished first; once a competitor publishes, the secretive party is the one on the defensive.

當然，時間戳不是萬能護盾：若預印本內容含糊、關鍵推導缺失，日後主張優先權時說服力有限；若研究涉及專利、合作組保密協議或受試者資料，公開時機更須受合約與倫理約束。正確的推論不是「永遠立即公開」，而是「把公開當作建立優先權的工具，並在需要延遲時用預註冊、受控存取或分階段釋放來管理風險」。

A timestamp is not an all-purpose shield, of course: if a preprint is vague or omits the key derivation, later priority claims carry little weight; if patents, collaboration confidentiality agreements, or participant data are involved, timing must respect contracts and ethics. The correct inference is not "always publish immediately" but "treat disclosure as a tool for establishing priority, and when delay is needed, manage the risk with preregistration, controlled access, or staged release."

### 心智模型三：可重現是最低標準，可複製是更高標準

第三個心智模型區分三個常被混用的概念。可重現性指用同一資料與同一方法能得到同一數值結果，主要檢驗計算是否正確、記錄是否完整；可複製性指用新收集的資料與相近方法得到一致結論，檢驗現象是否穩健；可重複性則指同一團隊以同一設備重測得到一致讀數。Nosek et al. (2015) 在《Science》提出的透明度準則，把資料、程式與材料公開視為讓他人至少能完成第一層檢驗的基礎設施。

The third mental model distinguishes three often-confused concepts. Reproducibility means the same data and methods yield the same numerical results, testing whether computation is correct and records complete; replicability means newly collected data with similar methods yield consistent conclusions, testing whether the phenomenon is robust; repeatability means the same team with the same apparatus obtains consistent readings. The transparency guidelines proposed by Nosek et al. (2015) in Science treat public data, code, and materials as the infrastructure that lets others perform at least the first level of checking.

這三層標準的成本與意義不同，不能互相替代。一篇論文完全可重現，只證明作者的程式確實由其資料算出其圖表，不證明資料本身無偏倚，也不證明效應在其他實驗室存在；反之，一項效應被多次複製，即使原始分析細節已佚失，科學社群對現象的信心仍可很高。成熟的讀者會問：這篇論文通過了哪一層檢驗？而成熟的作者會明說自己提供了哪一層的材料。

The three levels differ in cost and meaning and cannot substitute for one another. A fully reproducible paper only proves that the author's code indeed produced the figures from the data; it does not prove the data were unbiased or that the effect exists in other laboratories. Conversely, an effect replicated many times can command high confidence even if the original analysis details are lost. A mature reader asks which level of checking a paper has passed, and a mature author states plainly which level of materials they have provided.

### 心智模型四：開放的邊際成本低，封閉的邊際成本高

第四個心智模型是經濟學的：數位檔案複製的邊際成本接近零，而每位研究者重新收集相同資料、重寫相同程式的成本卻很高。公開一份光譜資料或一個校準程式庫，額外成本主要是整理、寫文件與選擇授權；封閉它，則使後來者要麼重複勞動，要麼放棄原本可做的分析。Hampton et al. (2015) 討論生態學資料共享時指出，資料重用能產生原研究未預見的新問題，這種「未預見的重用」正是開放最難量化、卻可能最大的收益。

The fourth mental model is economic: the marginal cost of copying a digital file is near zero, whereas each researcher recollecting the same data or rewriting the same code is expensive. Sharing a spectroscopic dataset or a calibration library costs mainly curation, documentation, and licence choice; withholding it forces successors either to duplicate labour or to abandon analyses that would otherwise be possible. Discussing ecological data sharing, Hampton et al. (2015) noted that reuse generates new questions the original study never foresaw, and such unforeseen reuse is the hardest benefit of openness to quantify yet possibly the largest.

但邊際成本低不代表總成本為零。整理資料、去識別化、維護知識庫、回答重用者問題都需要人力，而這些人力若不被計入研究經費與學術評價，開放要求便會變成對個人時間的無償徵用。因此討論資助者要求時，必須同時討論誰付整理與保存的錢、學術評價是否承認資料與軟件貢獻；只談義務不談資源，是開放政策最常見的設計缺陷。

Low marginal cost does not mean zero total cost, however. Curating data, de-identifying records, maintaining repositories, and answering reusers' questions all take labour, and if that labour is not counted in research budgets and academic evaluation, openness requirements become an unpaid levy on individual time. Discussions of funder mandates must therefore also address who pays for curation and preservation and whether evaluation recognises data and software contributions; demanding obligations without resources is the most common design flaw in open-science policy.

### 心智模型五：信任來自可檢查性，而非權威

第五個心智模型是認識論的：科學信任應來自可檢查性，而非來自作者或期刊的權威。Baker (2016) 在《Nature》報道的調查顯示，許多研究者認為學界存在可重現性危機，且親身經歷過未能重現他人或自己結果的情況；這類調查是自我報告，不能直接量度錯誤率，卻清楚顯示「相信已發表即正確」的默認態度正在鬆動。開放實踐提供的不是保證，而是讓錯誤更容易被發現、被定位、被修正的機制。

The fifth mental model is epistemological: scientific trust should come from checkability, not from the authority of authors or journals. The survey reported by Baker (2016) in Nature showed that many researchers believed there was a reproducibility crisis and had personally failed to reproduce others' or their own results; such a survey is self-reported and cannot directly measure error rates, but it clearly shows the default attitude of "published means correct" is loosening. Open practice offers not a guarantee but a mechanism by which errors are more easily found, located, and corrected.

這也解釋了為何開放與嚴謹是同一件事的兩面：預註冊限制事後挑選假設的自由，開放程式讓統計錯誤無所遁形，公開資料使異常值處理可被審視。當這些機制缺席時，讀者只能訴諸權威；當它們在場時，初學者也能提出有根據的質疑。對 MPhil 研究者而言，學會讓自己的工作可被檢查，既是科學訓練，也是職業保護——日後若結論受質疑，完整的記錄是最有力的辯護。

This also explains why openness and rigour are two sides of one coin: preregistration limits the freedom to pick hypotheses after seeing results, open code leaves statistical errors nowhere to hide, and public data make outlier handling examinable. When these mechanisms are absent, readers can only appeal to authority; when they are present, even a beginner can raise a grounded objection. For an MPhil researcher, learning to make one's work checkable is both scientific training and professional protection — if a conclusion is later challenged, a complete record is the strongest defence.

## 三個根本分歧

### 根本分歧一：預印本速度優先，還是註冊報告嚴謹優先

支持預印本的一方最強論證是速度與優先權：在快速移動的領域，同行評審動輒數月至一年，若成果必須等期刊接受才公開，整個社群的後續工作都被延遲，而且作者無法證明完成時間。物理學的經驗顯示，預印本並未摧毀同行評審，反而形成「先公開溝通、後期刊認證」的雙層系統，讀者清楚知道預印本未經評審，並以相應的謹慎程度引用。對理論推導、儀器方法等可由讀者自行驗算的工作，公開本身就是最有效的審查。

The strongest argument for preprints is speed and priority: in fast-moving fields peer review takes months to a year, and if results must wait for journal acceptance, the whole community's follow-up work is delayed while authors cannot prove when they finished. Experience in physics shows preprints did not destroy peer review but created a two-layer system of "public communication first, journal certification later," where readers know a preprint is unreviewed and cite it with corresponding caution. For theoretical derivations and instrument methods that readers can verify themselves, disclosure itself is the most effective review.

支持註冊報告的一方最強論證是消除結果偏倚：當期刊在看到結果前先評審研究設計，並原則上承諾設計合格便發表，作者便無須為了得到「顯著」結果而事後調整假設、篩選變量或選擇性報告。Chambers (2013) 等人倡議註冊報告，正是針對假設檢驗型研究中「陽性結果才值得發表」的扭曲誘因。對探索性物理分析而言，完全預註冊未必可行，但對確認性檢驗——例如預先定義訊號區、盲分析、固定統計程序——其邏輯同樣適用。

The strongest argument for registered reports is the removal of outcome bias: when a journal reviews the study design before seeing results and commits in principle to publish if the design is sound, authors need not adjust hypotheses, select variables, or report selectively to obtain a "significant" result. Chambers (2013) and others advocated registered reports precisely against the distorted incentive in hypothesis-testing research that only positive results are worth publishing. Full preregistration may not suit exploratory physics analysis, but for confirmatory tests — predefining a signal region, blind analysis, fixing the statistical procedure — the same logic applies.

兩者其實不在同一軸線上競爭：預印本回答「何時公開」，註冊報告回答「何時承諾發表與鎖定設計」。一個研究完全可以先預註冊設計、完成後上載預印本、再投稿期刊；把兩者視為互斥，往往源於把「開放」誤解為單一動作。真正的取捨在於研究性質：探索性工作需要靈活，過早鎖定設計會扼殺發現；確認性工作需要約束，過度靈活會製造假陽性。判斷自己處於哪一端，是研究設計的核心能力。

The two do not really compete on the same axis: preprints answer "when to disclose," registered reports answer "when to commit to publication and lock the design." A study can preregister its design, post a preprint on completion, and then submit to a journal; treating them as mutually exclusive usually stems from mistaking "openness" for a single act. The real trade-off concerns the nature of the research: exploratory work needs flexibility, and locking the design too early kills discovery; confirmatory work needs constraint, and excess flexibility manufactures false positives. Judging which end one is on is a core research-design skill.

### 根本分歧二：資料全面開放，還是受控存取

全面開放一方最強論證是重用價值與公平：公開資助產生的資料若被鎖在原團隊手中，後來者——尤其資源較少的機構與發展中地區研究者——被迫重複收集或放棄研究，科學的累積性受損。Piwowar et al. (2018) 分析開放取用文獻的規模與引用，顯示開放版本的可得性已成常態而非例外；資料層面亦然，知識庫與持久識別碼的基礎設施使「技術上做不到」越來越不是藉口。開放還使資料品質接受社群檢驗，錯誤校準與標註問題更早暴露。

The strongest argument for full openness is reuse value and equity: if publicly funded data are locked in the original team's hands, successors — especially researchers at less-resourced institutions and in developing regions — must recollect data or abandon studies, damaging the cumulative character of science. Analysing the scale and citation of open-access literature, Piwowar et al. (2018) showed that open versions have become the norm rather than the exception; the same holds for data, where repository and persistent-identifier infrastructure makes "technically impossible" an ever weaker excuse. Openness also subjects data quality to community scrutiny, exposing calibration and labelling errors earlier.

受控存取一方最強論證是傷害預防：涉及個人資料、瀕危物種位置、雙用途技術細節或大型合作組共同擁有的資料，全面公開可能造成真實傷害或違反協議。物理學中，合作組資料通常由成員共同貢獻探測器建造與運行，單一成員未經授權公開原始資料，既不公平也可能釋出未校準、易被誤讀的訊號。受控存取透過申請、數據使用協議與安全環境，在保留重用可能性的同時管理風險；FAIR 原則中的 Accessible 本來就容許認證與授權程序，並非要求人人無條件下載。

The strongest argument for controlled access is harm prevention: data involving personal information, endangered-species locations, dual-use technical details, or jointly owned collaboration data can cause real harm or breach agreements if fully released. In physics, collaboration data rest on members' shared contributions to building and operating a detector; unauthorised release of raw data by one member is both unfair and liable to spread uncalibrated, easily misread signals. Controlled access manages risk through applications, data-use agreements, and secure environments while preserving reuse; the Accessible in FAIR explicitly permits authentication and authorisation procedures and never required unconditional download by everyone.

務實的共識是「盡可能開放，必要時受控」：元資料幾乎永遠應公開，讓人知道資料存在；資料本體按風險分級；限制須寫明理由、申請途徑與覆核期限。最差的做法是兩極化——要麼把敏感資料裸放上網，要麼以風險為名把一切封存。分級思維把爭論由價值口號轉化為可審查的具體判斷：這份資料公開後，誰可能受害、概率多大、緩解措施是否足夠？

The pragmatic consensus is "as open as possible, as closed as necessary": metadata should almost always be public so people know the data exist; the data themselves are tiered by risk; restrictions must state reasons, application routes, and review deadlines. The worst approach is polarisation — either dumping sensitive data online or sealing everything in the name of risk. Tiered thinking converts the debate from value slogans into examinable judgements: if these data are released, who might be harmed, with what probability, and are mitigations sufficient?

### 根本分歧三：寬鬆授權擴散優先，還是著作傳授權保持開放

寬鬆授權一方最強論證是採用率：MIT 與 Apache 2.0 等授權幾乎不限制商業使用與衍生作品封閉化，因此企業與其他研究團隊願意把程式庫納入自己的產品與流程，軟件的影響力隨之擴大。對希望成為事實標準的科學計算程式庫而言，被廣泛採用本身就是貢獻；過嚴的授權可能使潛在使用者轉向替代品，程式碼反而無人維護。Smith et al. (2016) 討論軟件引用原則時亦強調，軟件是學術產出，應被引用與承認——而承認的前提是有人使用。

The strongest argument for permissive licences is adoption: licences such as MIT and Apache 2.0 barely restrict commercial use or closed derivatives, so companies and other research teams willingly incorporate the library into their products and workflows, and the software's influence grows accordingly. For a scientific-computing library hoping to become a de facto standard, wide adoption is itself the contribution; an overly strict licence may drive potential users to alternatives, leaving the code unmaintained. Discussing software citation principles, Smith et al. (2016) likewise stressed that software is a scholarly output that should be cited and credited — and credit presupposes users.

著作傳授權一方最強論證是防止圈地：GPL 等授權要求衍生作品以相同條款釋出，確保公開資助產生的程式碼不會被改良後封閉販賣、使原社群反而要付費使用自己的遺產。對基礎設施型軟件與社群共同維護的工具，這種互惠條款能維持貢獻者之間的公平，並保證任何使用者都能檢查與修改自己依賴的程式。內容授權方面，CC-BY-SA 的相同方式分享條款出於同一邏輯：開放應該是可延續的，而非一次性贈予後被封存。

The strongest argument for copyleft is preventing enclosure: licences such as the GPL require derivatives to be released under the same terms, ensuring publicly funded code is not improved, closed, and sold back so that the original community pays to use its own heritage. For infrastructure software and community-maintained tools, this reciprocity sustains fairness among contributors and guarantees that every user can inspect and modify code they depend on. For content, the share-alike clause of CC-BY-SA follows the same logic: openness should be self-perpetuating, not a one-time gift that can then be enclosed.

選擇授權前必須先弄清三件事：誰擁有版權（個人、僱主還是資助者）、依賴的程式庫授權是否相容、以及目標是最大擴散還是保證互惠。沒有授權的公開程式碼在法律上並非「自由使用」，而是保留所有權利，他人原則上無權複製修改；這是初學者最常見的誤解。把授權檔放進知識庫根目錄、並在論文中說明，是成本最低而法律意義最大的開放動作之一。

Before choosing a licence, three things must be clarified: who owns the copyright (the individual, the employer, or the funder), whether dependency licences are compatible, and whether the goal is maximum diffusion or guaranteed reciprocity. Public code without a licence is not legally "free to use" but all-rights-reserved, so others in principle may not copy or modify it; this is the most common beginner misunderstanding. Placing a licence file in the repository root and stating it in the paper is one of the cheapest open actions with the largest legal significance.

## 十個深度問題

1. FAIR 四個字母如何分別落實到一份光譜量測資料集？哪一項最常被誤解？ / How do the four FAIR letters each apply to a spectroscopic dataset, and which is most often misunderstood?
2. 為甚麼程式碼授權重要？MIT、GPL、Apache 與 CC 授權各自適合甚麼對象？ / Why does code licensing matter, and what is each of MIT, GPL, Apache, and CC suited for?
3. 資料集含個人資料時，開放與私隱保護如何同時成立？ / When a dataset contains personal information, how can openness and privacy protection hold simultaneously?
4. 註冊報告與預註冊如何減少出版偏倚與事後假設挑選？ / How do registered reports and preregistration reduce publication bias and post hoc hypothesis selection?
5. 開放取用的引用優勢證據有多強？混雜因素如何影響因果推論？ / How strong is the evidence for an open-access citation advantage, and how do confounders affect causal inference?
6. DOI 與後設資料標準如何使資料可被尋找與正確引用？ / How do DOIs and metadata standards make data findable and correctly citable?
7. 為甚麼 GitHub 知識庫還需要 Zenodo 等服務的 DOI 才能穩定引用？ / Why does a GitHub repository still need a DOI from a service such as Zenodo for stable citation?
8. 為一項實驗物理計劃設計資料管理計劃，應包含哪些決策與責任分配？ / What decisions and responsibilities should a data management plan for an experimental physics project contain?
9. 負面結果為甚麼值得發表？不發表會如何扭曲文獻的效應量估計？ / Why are negative results worth publishing, and how does not publishing them distort effect-size estimates in the literature?
10. ORCID 如何解決同名作者混淆，並與資料、軟件引用連結？ / How does ORCID resolve author-name ambiguity and connect to data and software citation?

```mermaid
flowchart TD
    A[研究構想 Research idea] --> B{確認性還是探索性? Confirmatory or exploratory?}
    B -->|確認性 Confirmatory| C[預註冊設計 Preregister design]
    B -->|探索性 Exploratory| D[記錄探索日誌 Keep exploration log]
    C --> E[收集資料 Collect data]
    D --> E
    E --> F[版本控制分析 Version-controlled analysis]
    F --> G[資料與程式存入知識庫 Deposit data and code]
    G --> H[取得 DOI Obtain DOIs]
    H --> I[上載預印本 Post preprint]
    I --> J[投稿期刊 Submit to journal]
    J --> K[公開評審與修正 Public review and revision]
```

上圖把開放實踐嵌入研究生命週期，而非在投稿前才臨時補做。每一步都產生可保存的物件：預註冊記錄、原始資料、分析程式、知識庫 DOI、預印本版本。這些物件彼此以持久識別碼連結，形成可追溯的證據鏈；任何一環缺失，後來者重建研究過程的成本便急劇上升。對研究團隊而言，把流程圖貼在實驗室牆上，比在結案報告中追認開放承諾有效得多。

The diagram embeds open practice in the research life cycle rather than bolting it on before submission. Each step produces a preservable object: a preregistration record, raw data, analysis code, repository DOIs, preprint versions. Linked by persistent identifiers, these objects form a traceable evidence chain; if any link is missing, the cost for successors to reconstruct the research process rises sharply. For a research team, posting this flow chart on the laboratory wall is far more effective than retrospectively affirming openness commitments in a final report.

## Deep Dive 1：開放取用光譜與預印本工作流程

開放取用不是單一模式，而是一個光譜。金色開放取用指論文發表在開放期刊、讀者免費、成本通常以文章處理費形式由作者或資助者承擔；綠色開放取用指作者把手稿版本存入預印本伺服器或機構知識庫，成本近乎零但版本與授權須留意期刊政策；鑽石開放取用由機構或學會資助出版，作者與讀者均不付費，物理學的例子包括 SciPost 等社群主導期刊；混合式期刊則在訂閱模式上加付費開放選項，常被批評為機構同時付訂閱費與處理費的「雙重收費」風險。SCOAP³ 這類聯盟模式把高能物理期刊的訂閱費轉為開放出版資助，顯示光譜的另一端是集體議價而非個人付費。

Open access is not a single model but a spectrum. Gold OA means the paper appears in an open journal, free to readers, with costs usually borne by authors or funders as article processing charges; green OA means authors deposit a manuscript version in a preprint server or institutional repository at near-zero cost, though version and licence must respect journal policy; diamond OA is funded by institutions or societies so neither author nor reader pays, with community-led physics journals such as SciPost as examples; hybrid journals add a paid open option atop subscriptions and are often criticised for the "double dipping" risk of institutions paying both subscription and processing fees. Consortium models such as SCOAP³ convert high-energy-physics subscription spending into open-publishing support, showing that the far end of the spectrum is collective bargaining rather than individual payment.

選擇路線時應同時考慮四個變量：資助者與機構的要求、期刊的學術聲譽與讀者群、處理費的金額與來源、手稿版本的存檔權利。只看影響因子而忽略授權條款，可能導致論文雖「開放閱讀」卻不能合法再用於教學或文本挖掘；只看處理費便宜而忽略期刊品質，則可能把成果送進掠奪性期刊。Tennant et al. (2016) 綜述開放科學的學術、經濟與社會影響時強調，開放的收益高度依賴實施方式，而非標籤本身。

Choosing a route requires weighing four variables together: funder and institutional requirements, the journal's scholarly reputation and readership, the size and source of processing charges, and archiving rights for manuscript versions. Looking only at impact factor while ignoring licence terms can yield a paper that is free to read but not legally reusable for teaching or text mining; looking only at cheap charges while ignoring journal quality can send work to a predatory outlet. Reviewing the academic, economic, and societal impacts of open science, Tennant et al. (2016) stressed that benefits depend heavily on how openness is implemented, not on the label itself.

```mermaid
flowchart LR
    A[完成手稿 Manuscript ready] --> B{資助者要求? Funder mandate?}
    B -->|要求即時開放 Immediate OA required| C[金色或鑽石期刊 Gold or diamond journal]
    B -->|容許存檔版本 Archiving allowed| D[預印本加期刊 Preprint plus journal]
    C --> E[確認 CC 授權 Confirm CC licence]
    D --> E
    E --> F[連結資料與程式 DOI Link data and code DOIs]
    F --> G[公開傳播 Disseminate openly]
```

預印本工作流程在物理學已高度成熟：準備原始檔與圖表、選擇學科分類、提交後經基本審核公開、其後以新版本更新並在期刊接受後註明正式引用。關鍵紀律有三：第一，公開前確認合作者同意與資料授權無衝突；第二，版本更新時寫明變更，避免讀者引用已被修正的錯誤數字；第三，預印本中連結資料與程式的持久識別碼，使證據鏈在第一天就完整。做到這三點，預印本不只是搶時間的工具，而是研究記錄的公開骨幹。

The preprint workflow in physics is highly mature: prepare source files and figures, choose a subject category, pass basic screening to go public, update with new versions, and note the formal citation after journal acceptance. Three disciplines matter: first, confirm co-author agreement and data-licence compatibility before posting; second, document changes in each version so readers do not cite superseded numbers; third, link data and code persistent identifiers in the preprint so the evidence chain is complete from day one. With these in place, a preprint is not merely a speed tool but the public backbone of the research record.

引用優勢的證據需要謹慎解讀。Eysenbach (2006) 報告開放取用論文引用較多，其後大量研究得到方向相近但幅度不一的結果；然而作者傾向把較強的論文開放、開放論文較早可得、以及學科差異，都是混雜因素，不能把相關直接讀成因果。對個人決策而言，較穩健的理由是可及性本身：無法訂閱期刊的讀者、跨學科研究者與公眾能讀到成果，這一點不依賴引用倍數的精確值。把開放辯護建立在可及性與可檢查性上，比建立在「引用翻倍」上更經得起證據檢驗。

Evidence for a citation advantage needs careful reading. Eysenbach (2006) reported that open-access papers were cited more, and many later studies found similar directions with varying magnitudes; yet authors tending to open their stronger papers, earlier availability of open papers, and disciplinary differences are all confounders, so correlation cannot be read directly as causation. For personal decisions, the sturdier justification is accessibility itself: readers without subscriptions, cross-disciplinary researchers, and the public can read the work, which does not depend on the exact citation multiplier. Defending openness on accessibility and checkability withstands evidence scrutiny better than defending it on "doubled citations."

## Deep Dive 2：FAIR 資料與資料知識庫

FAIR 原則由 Wilkinson et al. (2016) 提出，四個字母各有可操作的含義。可尋找（Findable）要求資料有持久識別碼與豐富後設資料，並被索引於可搜尋的資源；可存取（Accessible）要求以標準協議取得資料或至少取得後設資料，即使資料本身受控，後設資料也應長期可得；可互通（Interoperable）要求使用共享詞彙與格式，使資料能與其他資料集整合；可重用（Reusable）要求清楚的授權、來源記錄與符合學科標準的描述。注意 FAIR 不等於開放：受控存取的資料完全可以 FAIR，裸放在個人網頁、無後設資料的開放檔案則可能既不 FAIR 也不真正可用。

The FAIR principles, proposed by Wilkinson et al. (2016), give each letter an operational meaning. Findable requires a persistent identifier, rich metadata, and indexing in a searchable resource; Accessible requires retrieval by standard protocols of the data or at least the metadata, which should remain available even if the data are controlled; Interoperable requires shared vocabularies and formats so datasets can be integrated; Reusable requires a clear licence, provenance records, and description meeting disciplinary standards. Note that FAIR is not synonymous with open: controlled-access data can be fully FAIR, while an open file dumped on a personal webpage without metadata may be neither FAIR nor genuinely usable.

以光譜量測為例落實 FAIR：為資料集取得 DOI，後設資料寫明儀器型號、校準日期、波長範圍、單位、樣本製備與量測條件；檔案用 CSV 或 HDF5 等開放格式，欄位附資料字典；單位採用標準表示，變量命名與學科慣例一致；授權選 CC-BY 並附建議引用格式；同時連結相關論文、程式與前一版資料的識別碼。這套做法的成本主要是量測當下多花數分鐘記錄，而非事後數週考古——FAIR 的精髓是把記錄嵌入產生資料的流程。

Applying FAIR to spectroscopic measurements looks like this: obtain a DOI for the dataset; record instrument model, calibration date, wavelength range, units, sample preparation, and measurement conditions in the metadata; use open formats such as CSV or HDF5 with a data dictionary for each column; express units in standard form and name variables by disciplinary convention; choose a CC-BY licence with a suggested citation format; and link identifiers of related papers, code, and earlier data versions. The cost is mainly a few extra minutes of recording at measurement time rather than weeks of archaeology afterwards — the essence of FAIR is embedding documentation in the process that generates the data.

```mermaid
mindmap
  root((FAIR 資料 FAIR Data))
    Findable 可尋找
      DOI 持久識別碼
      豐富後設資料 Rich metadata
      被索引 Indexed
    Accessible 可存取
      標準協議 Standard protocol
      認證授權 Authentication
      後設資料常存 Metadata persists
    Interoperable 可互通
      開放格式 Open formats
      共享詞彙 Shared vocabularies
      單位標準 Unit standards
    Reusable 可重用
      清楚授權 Clear licence
      來源記錄 Provenance
      學科標準 Community standards
```

選擇知識庫時應考慮學科專用與通用兩類。學科知識庫通常有專門的後設資料標準與社群審核，資料更容易被同行發現與整合；通用知識庫如 Zenodo、figshare 接受各類物件、發放 DOI、與 GitHub 整合方便，適合程式碼快照與跨學科資料。Reichman et al. (2011) 討論資料共享挑戰時指出，長期保存需要制度與經費承諾，而非僅靠個人網頁；因此把資料放進有保存政策、格式遷移計劃與繼承安排的知識庫，是對未來讀者的基本責任。

Repository choice spans disciplinary and general-purpose options. Disciplinary repositories usually enforce specialised metadata standards and community curation, making data easier for peers to discover and integrate; general repositories such as Zenodo and figshare accept diverse objects, issue DOIs, and integrate conveniently with GitHub, suiting code snapshots and cross-disciplinary data. Discussing data-sharing challenges, Reichman et al. (2011) noted that long-term preservation needs institutional and funding commitments rather than personal webpages; depositing data in a repository with a preservation policy, format-migration plan, and succession arrangements is a basic responsibility to future readers.

下面用一個說明性的形式模型量化 FAIR 完整度。此模型僅作教學示範，並非任何機構的官方評分；它提醒我們，任何一維為零都會拖垮整體可用性，正如證據鏈的弱環邏輯。

The following illustrative formal model quantifies FAIR completeness. It is a teaching device only, not any institution's official score; it reminds us that a zero in any dimension drags down overall usability, just like the weak-link logic of an evidence chain.

$$U_{\mathrm{FAIR}} = \left( F \cdot A \cdot I \cdot R \right)^{1/4}, \qquad 0 \le F, A, I, R \le 1 \quad \text{(illustrative model)}$$

幾何平均的含義是：把已達九成的可尋找性再提升一成，收益遠小於把為零的可重用性（例如完全沒有授權說明）補起來。實務上應先做「零分項檢查」：有沒有 DOI？有沒有授權？有沒有資料字典？有沒有單位？這四個問題答完，資料的可用性已跨過最陡峭的那段提升曲線，之後才是精修後設資料的邊際改善。

The geometric mean implies that improving already-strong findability by a tenth gains far less than fixing zero reusability, such as having no licence statement at all. In practice, run a "zero-item check" first: is there a DOI, a licence, a data dictionary, and units? Answering those four questions carries usability over the steepest part of the improvement curve; refining metadata afterwards is marginal gain.

## Deep Dive 3：可重現研究流水線

可重現流水線把「我電腦上跑得出」變成「任何人在合理時間內跑得出」。其組成包括版本控制的程式碼、鎖定版本的依賴清單、固定隨機種子、容器或環境規格、輸入資料的持久識別碼，以及一條由原始資料到圖表的自動化路徑。Stodden (2010) 等人早期倡議把程式碼與資料視為論文的一部分，正是因為文字描述的方法往往不足以重建計算：參數的預設值、函式庫版本差異、甚至排序的穩定性，都可能改變結果。

A reproducible pipeline turns "it runs on my machine" into "anyone can run it within a reasonable time." Its components include version-controlled code, a dependency list with locked versions, fixed random seeds, a container or environment specification, persistent identifiers for input data, and an automated path from raw data to figures. Early advocates such as Stodden (2010) urged treating code and data as part of the paper precisely because textual method descriptions rarely suffice to reconstruct a computation: parameter defaults, library-version differences, and even sort stability can change results.

```mermaid
sequenceDiagram
    participant R as 研究者 Researcher
    participant G as Git 知識庫 Repository
    participant Z as Zenodo
    participant P as 預印本 Preprint server
    participant J as 期刊 Journal
    R->>G: 提交程式與環境規格 Commit code and environment
    R->>G: 標記版本 v1.0 Tag release v1.0
    G->>Z: 封存快照並發放 DOI Archive snapshot, issue DOI
    R->>P: 上載手稿並連結 DOI Post manuscript linking DOIs
    R->>J: 投稿並申報資料可用性 Submit with data availability statement
    J-->>R: 評審意見 Reviewer reports
    R->>G: 修正並標記 v1.1 Fix and tag v1.1
```

實務清單可以很具體：程式碼放在 Git 知識庫，重要版本打標籤並封存到 Zenodo 取得 DOI；依賴以 requirements 檔或環境檔鎖定，必要時附容器映像；分析筆記本由頭到尾可一鍵重跑，隨機種子寫死並記錄；輸入資料以 DOI 引用而非「向作者索取」；圖表由程式直接輸出而非人手修飾數值。每一項都不難，難在堅持；把清單寫進團隊的投稿前檢查表，讓它成為習慣而非英雄行為。

The practical checklist can be concrete: code in a Git repository with important versions tagged and archived to Zenodo for a DOI; dependencies locked in a requirements or environment file, with a container image if needed; analysis notebooks rerunnable end-to-end at one click, with random seeds fixed and recorded; input data cited by DOI rather than "available from the authors on request"; figures output directly by code rather than hand-edited numbers. None of these is hard individually; the difficulty is persistence, so write the checklist into the team's pre-submission routine and make it habit rather than heroism.

用說明性模型表達重現概率：假設流水線有若干環節，每環節被完整記錄的概率為 p_i，則整體可重現概率近似為各環節概率的乘積。這個形式模型僅作教學示範，說明為何「大部分都記錄了」仍然脆弱。

An illustrative model expresses reproducibility probability: if a pipeline has several links and each is completely documented with probability p_i, overall reproducibility is approximately the product of the link probabilities. This formal model is a teaching device showing why "mostly documented" remains fragile.

$$P_{\mathrm{repro}} \approx \prod_{i=1}^{n} p_i, \qquad \text{e.g. } 0.9^{10} \approx 0.35 \quad \text{(illustrative model)}$$

十個環節各有九成把握，整體只剩約三成半；這解釋了為何自動化與封存快照如此重要——它們把許多環節的 p_i 推近一。反過來說，評審或讀者重跑失敗時，逐環節排查（資料版本？依賴版本？種子？參數？）比爭論結論對錯更有效率，因為失敗通常定位在某個具體環節。

Ten links each at ninety percent confidence leave only about thirty-five percent overall; this explains why automation and archived snapshots matter so much — they push many p_i values close to one. Conversely, when a reviewer or reader fails to rerun an analysis, checking link by link (data version? dependency version? seed? parameters?) is more efficient than arguing about whether the conclusion is right, because failure usually localises to a specific link.

軟件引用是流水線的另一面：使用者應引用所用程式的版本與 DOI，作者應提供引用檔說明如何引用。Smith et al. (2016) 提出的軟件引用原則包括重要性、可引用性與持久性，其精神是讓軟件貢獻進入學術獎勵系統。對 MPhil 研究者而言，為自己的分析程式取得 DOI 並在論文中引用，既方便他人重跑，也使這份勞動在履歷上可見。

Software citation is the other side of the pipeline: users should cite the version and DOI of code they used, and authors should provide a citation file explaining how. The software citation principles of Smith et al. (2016) include importance, citability, and persistence, aiming to bring software contributions into the academic reward system. For an MPhil researcher, obtaining a DOI for one's analysis code and citing it in the paper both helps others rerun the work and makes that labour visible on a CV.

## Deep Dive 4：授權、版權與資助者要求

授權選擇先分清對象：論文與圖表是內容，常用 Creative Commons 授權；程式碼是軟件，常用 MIT、Apache 2.0、GPL 等授權；資料集介乎兩者，CC0 或 CC-BY 常見。把 CC 授權套在程式碼上並非完全不可，但 CC 條款未處理軟件特有的專利與原始碼分發問題，學界一般建議程式碼用專門的軟件授權。反之，把 GPL 套在論文上亦不合適，因為論文的「衍生」概念與軟件不同。

Licence choice starts by distinguishing objects: papers and figures are content, usually under Creative Commons licences; code is software, usually under MIT, Apache 2.0, GPL, and similar licences; datasets sit between, commonly CC0 or CC-BY. Applying a CC licence to code is not impossible, but CC terms do not address software-specific patent and source-distribution issues, so the community generally recommends dedicated software licences for code. Conversely, applying the GPL to a paper is unsuitable because the notion of a derivative work differs for text.

| 授權 Licence | 適用對象 Applies to | 歸屬 Attribution | 商業使用 Commercial | 衍生條件 Derivative terms |
|---|---|---|---|---|
| CC-BY | 論文、圖表、資料 Papers, figures, data | 必須 Required | 允許 Allowed | 無相同授權要求 No share-alike |
| CC0 | 資料、後設資料 Data, metadata | 不要求 Not required | 允許 Allowed | 無限制 No restrictions |
| CC-BY-NC | 內容 Content | 必須 Required | 禁止 Prohibited | 不得商業使用 No commercial use |
| CC-BY-SA | 內容 Content | 必須 Required | 允許 Allowed | 相同授權 Share-alike |
| MIT | 程式碼 Code | 保留版權聲明 Keep notice | 允許 Allowed | 無限制 No restrictions |
| Apache 2.0 | 程式碼 Code | 保留聲明並註明變更 Keep notice, state changes | 允許 Allowed | 含專利授權 Includes patent grant |
| GPL-3.0 | 程式碼 Code | 保留聲明 Keep notice | 允許 Allowed | 衍生須以 GPL 釋出 Derivatives under GPL |

「非商業」條款看似保護作者，實則製造大量灰色地帶：大學與企業合作的研究、收費課程的教材、附廣告的科學部落格，算不算商業使用往往無定論，結果是謹慎的重用者乾脆不用。許多資助者因此要求 CC-BY 而非 CC-BY-NC，以確保成果能被教學、產業與政策廣泛再用。選擇授權時應問：我真正想阻止的是甚麼行為？若答案是「不標示出處」，CC-BY 已足夠；若答案是「被封閉圈地」，相同方式分享或著作傳授權更對症。

The non-commercial clause looks protective but creates large grey areas: university–industry collaborative research, materials for fee-charging courses, and science blogs carrying advertisements may or may not count as commercial, so cautious reusers simply abstain. Many funders therefore require CC-BY rather than CC-BY-NC to ensure outputs can be widely reused in teaching, industry, and policy. When choosing a licence, ask what behaviour you truly want to prevent: if the answer is "use without credit," CC-BY suffices; if it is "closed enclosure," share-alike or copyleft fits better.

資助者要求在一般層面上呈現共同方向：公開資助的研究成果應開放取用、資料應按 FAIR 原則管理、資料管理計劃應在申請階段提交、處理費或保存成本可列入預算。但各資助者與機構的具體條款——開放期限、指定授權、知識庫要求、例外程序——差異甚大，且會隨時間修訂；本章只作一般性描述，研究者必須查閱自己資助協議與機構政策的現行文本，不能以教科書內容代替合規判斷。把合規檢查放在投稿前而非接受後，是避免被迫撤回或重簽授權的關鍵。

Funder mandates share a common direction in general terms: publicly funded outputs should be openly accessible, data managed by FAIR principles, data management plans submitted at application stage, and processing or preservation costs budgeted. But specific terms — embargo limits, required licences, repository requirements, exception procedures — vary greatly among funders and institutions and are revised over time; this chapter describes only the general picture, and researchers must consult the current text of their own funding agreement and institutional policy rather than substituting textbook content for compliance judgement. Checking compliance before submission rather than after acceptance is key to avoiding forced withdrawal or licence renegotiation.

```mermaid
stateDiagram-v2
    [*] --> Draft: 撰寫手稿 Drafting
    Draft --> Checked: 核對資助與授權 Check funder and licence
    Checked --> Preprint: 上載預印本 Post preprint
    Preprint --> Submitted: 投稿期刊 Submit
    Submitted --> Revision: 評審後修正 Revise after review
    Revision --> Submitted: 再投稿 Resubmit
    Submitted --> Accepted: 接受 Accept
    Accepted --> Published: 開放發表 Publish openly
    Published --> Archived: 存檔並連結 DOI Archive with DOIs
    Archived --> [*]
```

版權歸屬亦須先弄清：在許多僱傭與資助安排下，作品版權可能屬於僱主或受協議約束，作者個人未必有權單獨決定授權。學生研究者尤其應在項目開始時確認：論文與程式的版權屬誰、機構知識庫的存檔要求為何、合作組或企業夥伴有否優先審閱期。這些問題在成果出現後才問，往往伴隨利益衝突；事前以書面確認，是對所有合作者的保護。

Copyright ownership must also be clarified first: under many employment and funding arrangements, copyright may belong to the employer or be constrained by agreement, so individual authors may not have sole authority to choose a licence. Student researchers especially should confirm at project start who owns copyright in papers and code, what the institutional repository requires, and whether collaboration or industry partners hold a prior review period. Asking these questions only after results appear invites conflicts of interest; confirming them in writing beforehand protects all collaborators.

## Deep Dive 5：預註冊、負面結果與被搶先的風險管理

預註冊是在看到結果前把假設、主要結局變量、樣本量與分析方法記錄在有時間戳的平台上，其作用是區分確認性檢驗與探索性發現。Nosek et al. (2018) 論證預註冊能提高研究可信度，因為它使「事後編造事先假設」變得可偵測；Munafò et al. (2017) 提出的科學宣言亦把預註冊、開放資料與複製研究列為改善研究實踐的組合拳。物理學的盲分析傳統與此同源：在揭盲前固定篩選與統計程序，避免分析者被期望訊號牽引。

Preregistration records hypotheses, primary outcome variables, sample size, and analysis methods on a timestamped platform before seeing results, distinguishing confirmatory tests from exploratory discovery. Nosek et al. (2018) argued that preregistration improves credibility because it makes hypothesizing after results are known detectable; the manifesto of Munafò et al. (2017) likewise listed preregistration, open data, and replication as a combined programme for improving research practice. The blind-analysis tradition in physics shares this lineage: fixing selection and statistical procedures before unblinding prevents analysts from being led by the expected signal.

預註冊不等於禁止探索。探索性分析是發現新現象的主要途徑，問題只在於把探索中偶然顯著的結果包裝成事先預測的確認。誠實的做法是分層報告：預註冊的確認性檢驗照計劃報告，無論結果如何；探索性發現標明為探索，並以新資料或留出樣本驗證。這種分層使讀者能正確校準證據強度，也保護作者免於「釣魚式分析」的指控。

Preregistration does not forbid exploration. Exploratory analysis is the main route to discovering new phenomena; the problem is only packaging an accidentally significant exploratory result as a prior prediction. Honest practice reports in layers: preregistered confirmatory tests are reported as planned whatever the outcome; exploratory findings are labelled exploratory and validated on new data or a holdout sample. This layering lets readers calibrate evidential strength correctly and protects authors from accusations of fishing expeditions.

負面結果的發表與此緊密相連。若只有陽性結果進入文獻，後設分析估計的效應量會系統性偏高，後來者會重複已失敗的路線，資源被浪費在死胡同上。Miguel et al. (2014) 在社會科學脈絡呼籲透明與開放，包括報告所有檢驗結果；物理學中「未偵測到新粒子而給出排除上限」的傳統，本身就是負面結果具科學價值的典範——上限約束了理論空間，與發現同樣推進知識。

Publishing negative results is tightly connected. If only positive results enter the literature, meta-analytic effect estimates are systematically inflated and successors repeat failed routes, wasting resources on dead ends. Miguel et al. (2014), in a social-science context, called for transparency and openness including reporting all test outcomes; in physics, the tradition of "no new particle detected, exclusion limit reported" is itself a model of negative results having scientific value — limits constrain theoretical space and advance knowledge just as discoveries do.

```mermaid
flowchart TD
    A[提出假設 State hypothesis] --> B[預註冊分析計劃 Preregister analysis plan]
    B --> C[收集或揭盲資料 Collect or unblind data]
    C --> D{結果支持假設? Result supports hypothesis?}
    D -->|支持 Yes| E[報告確認性結果 Report confirmatory result]
    D -->|不支持 No| F[報告負面結果與上限 Report negative result and limits]
    E --> G[開放資料與程式 Open data and code]
    F --> G
    G --> H[探索性後續分析標明性質 Label exploratory follow-ups]
```

被搶先發表（scooping）是研究者對開放最常見的憂慮，需要分清真實風險與想像風險。真實風險存在於競爭激烈的熱門題目、資料一旦公開他人可迅速完成相同分析、而原作者尚未建立優先權記錄的情況；緩解方法包括先上載預印本或預註冊建立時間戳、資料分階段釋放、與合作者簽訂使用協議。想像風險則是高估他人對自己未整理資料的興趣與速度——多數資料集被重用的速度遠慢於作者恐懼的程度，而封閉造成的引用與合作損失卻是即時的。

Being scooped is researchers' most common worry about openness, and real risk must be separated from imagined risk. Real risk exists in fiercely competitive hot topics where released data let others quickly complete the same analysis before the original author has established a priority record; mitigations include posting a preprint or preregistration first to set a timestamp, staged data release, and data-use agreements with collaborators. Imagined risk overestimates others' interest in and speed with one's uncurated data — most datasets are reused far more slowly than authors fear, while the citation and collaboration losses from closure are immediate.

用說明性模型表達開放時機的取捨：延遲公開的收益是降低被搶先概率，成本是延遲社群回饋與引用累積；最優時機取決於兩條曲線的相對斜率。此模型僅作教學示範，不含任何經驗參數。

An illustrative model expresses the timing trade-off: delaying release benefits by lowering scoop probability and costs by delaying community feedback and citation accrual; the optimal timing depends on the relative slopes of the two curves. This model is a teaching device containing no empirical parameters.

$$V(t) = B_{\mathrm{feedback}}(t) - p_{\mathrm{scoop}}(t)\, L_{\mathrm{priority}}, \qquad t^{*} = \arg\max_t V(t) \quad \text{(illustrative model)}$$

實務上多數物理研究的最優解靠近「儘早預印本、資料隨論文開放」一端，因為預印本本身已建立優先權，資料開放帶來的回饋與引用通常大於殘餘風險；例外是涉及專利申請、合作組協議或敏感資料的情況，此時延遲應有明確期限與書面理由。把決策寫進資料管理計劃並與導師、合作者事先共識，可避免成果出現後因恐懼而無限期拖延。

In practice, the optimum for most physics research lies near "preprint early, data open with the paper," because the preprint itself establishes priority and the feedback and citations from open data usually outweigh residual risk; exceptions involve patent filings, collaboration agreements, or sensitive data, where delay should have a clear deadline and written justification. Writing the decision into the data management plan with prior agreement from supervisors and collaborators prevents indefinite postponement driven by fear once results appear.

## 詳解部分：十個深度問題的詳細解答

### 詳解 1

FAIR 落實到光譜資料集可逐項檢查：可尋找要求 DOI 與含儀器、樣本、波長範圍的後設資料並被索引；可存取要求以標準協議下載或申請，後設資料在資料受控時仍公開；可互通要求開放格式、標準單位與共享詞彙，使資料能與其他光譜庫合併；可重用要求 CC 授權、校準來源與資料字典。最常被誤解的是可存取——許多人以為 FAIR 要求人人免費下載，其實它容許認證與授權程序，核心是存取條件清楚且可執行，而非無條件開放。

Applying FAIR to a spectroscopic dataset can be checked item by item: Findable requires a DOI, metadata covering instrument, sample, and wavelength range, and indexing; Accessible requires download or application by standard protocol, with metadata public even when data are controlled; Interoperable requires open formats, standard units, and shared vocabularies so the data can merge with other spectral libraries; Reusable requires a CC licence, calibration provenance, and a data dictionary. Accessible is the most misunderstood: many think FAIR demands free download for everyone, but it permits authentication and authorisation; the core is that access conditions are clear and executable, not unconditional openness.

### 詳解 2

程式碼授權重要，因為公開可見不等於合法可用：無授權時版權保留，他人複製修改原則上侵權，謹慎的機構與企業會避用。MIT 寬鬆簡短，適合希望最大擴散的程式庫；Apache 2.0 同樣寬鬆但含專利授權與變更註明，適合產業參與的項目；GPL 以著作傳要求衍生作品保持開放，適合重視互惠的基礎設施軟件；CC 授權為內容設計，未處理軟件專利與原始碼問題，一般不建議用於程式碼，但適合論文、圖表與資料。選擇前還要核對依賴授權相容性與版權歸屬。

Code licensing matters because public visibility is not legal usability: without a licence, copyright is reserved, copying and modification are in principle infringing, and cautious institutions and companies will avoid the code. MIT is permissive and short, suiting libraries seeking maximum diffusion; Apache 2.0 is equally permissive but adds a patent grant and change notices, suiting industry-involved projects; the GPL uses copyleft to keep derivatives open, suiting infrastructure software that values reciprocity; CC licences are designed for content and do not address software patents or source code, so they are generally not recommended for code but suit papers, figures, and data. Dependency-licence compatibility and copyright ownership must also be checked first.

### 詳解 3

含個人資料的資料集要同時滿足開放與私隱，靠的是分級與去識別化：直接識別符移除、準識別符泛化或擾動、罕見組合抑制，並評估再識別風險；無法安全公開的個體層級資料改為受控存取，申請者簽數據使用協議並在安全環境分析；後設資料與彙總統計則可公開。具體法律義務因司法管轄區而異，研究者須諮詢機構的資料保護與倫理審查單位，本章不提供法律意見。關鍵原則是：私隱風險管理的是「如何開放」，而非自動推出「完全不開放」。

A dataset containing personal information satisfies openness and privacy together through tiering and de-identification: removing direct identifiers, generalising or perturbing quasi-identifiers, suppressing rare combinations, and assessing re-identification risk; individual-level data that cannot be safely released move to controlled access, with applicants signing data-use agreements and analysing in secure environments; metadata and aggregate statistics can be public. Specific legal obligations vary by jurisdiction, and researchers must consult their institution's data-protection and ethics-review units; this chapter offers no legal advice. The key principle is that privacy risk governs how to open, not an automatic conclusion of not opening at all.

### 詳解 4

註冊報告與預註冊減少出版偏倚的機制是切斷「結果決定發表」的連結：期刊在結果出現前評審設計並原則上承諾發表，陰性結果因此有同等發表機會；預註冊固定主要假設與分析，使事後挑選顯著結果、更換結局變量或隱瞞未報告檢驗變得可偵測。兩者不能消除所有偏倚——設計本身的缺陷、執行偏差仍在——但它們把最常見的扭曲誘因移除。對物理學，盲分析與預先定義訊號區是同一邏輯的本土版本。

Registered reports and preregistration reduce publication bias by severing the link between results and publication: journals review the design before results exist and commit in principle to publish, giving negative outcomes an equal chance; preregistration fixes primary hypotheses and analyses, making post hoc selection of significant results, outcome switching, or hidden tests detectable. Neither removes all bias — design flaws and execution deviations remain — but they remove the most common distorting incentives. In physics, blind analysis and predefined signal regions are the local version of the same logic.

### 詳解 5

開放取用引用優勢的證據方向大致一致、幅度不一，且因果推論受混雜困擾：作者可能把較好的論文開放（選擇偏倚）、開放版本較早出現而累積更多引用時間（時間偏倚）、學科與期刊差異同時影響開放率與引用率。Eysenbach (2006) 的早期報告與 Piwowar et al. (2018) 的大規模分析都顯示開放版本與較高引用相關，但相關不等於「付處理費便買到引用」。決策上應把引用視為可能收益而非保證，並以可及性、資助合規與社群回饋作為主要理由；若要估算經濟價值，須明說假設並做敏感度分析。

Evidence for an open-access citation advantage is broadly consistent in direction, variable in magnitude, and confounded for causal inference: authors may open their better papers (selection bias), open versions appear earlier and accrue more citation time (time bias), and disciplinary and journal differences affect both openness and citation rates. The early report of Eysenbach (2006) and the large-scale analysis of Piwowar et al. (2018) both show open versions associated with higher citation, but association is not "paying a charge buys citations." Decisions should treat citations as a possible benefit, not a guarantee, resting mainly on accessibility, funder compliance, and community feedback; any economic valuation must state assumptions and include sensitivity analysis.

### 詳解 6

DOI 是持久識別碼，解析至描述物件的落地頁，即使檔案實際位置遷移，引用連結仍有效；後設資料則提供題名、作者、日期、授權、相關物件等結構化描述，使搜尋引擎與知識庫能索引與互連。兩者結合，資料才從「某個網址上的檔案」變成可引用、可發現、可追溯版本的學術物件。引用資料時應引用 DOI 與版本號，而非只寫知識庫首頁；作者亦應確保落地頁的後設資料在資料更新後同步維護。

A DOI is a persistent identifier resolving to a landing page describing the object, so citation links survive file migrations; metadata provide structured description — title, authors, date, licence, related objects — enabling search engines and repositories to index and interlink. Together they turn data from "a file at some URL" into a citable, discoverable, version-traceable scholarly object. Data citations should give the DOI and version number, not merely a repository homepage, and authors should keep landing-page metadata synchronised after updates.

### 詳解 7

GitHub 知識庫適合協作開發，但分支、改名、刪除與平台政策使它不適合作為長期引用錨點：今天的連結明天可能指向完全不同的程式狀態。Zenodo 等封存服務把某個標籤版本的快照固定保存並發放 DOI，使論文引用的程式版本永遠可取回，與 GitHub 的持續開發並行不悖。做法是開發在 GitHub、發表時打標籤並封存、論文引用封存 DOI；這樣既保留協作便利，又取得學術引用所需的持久性。

A GitHub repository suits collaborative development, but branches, renames, deletions, and platform policy make it a poor long-term citation anchor: today's link may point to a completely different code state tomorrow. Archiving services such as Zenodo freeze a tagged snapshot and issue a DOI, so the code version cited in a paper remains retrievable forever, in parallel with continued GitHub development. The practice is to develop on GitHub, tag and archive at publication, and cite the archive DOI in the paper, keeping collaborative convenience and scholarly persistence together.

### 詳解 8

實驗物理的資料管理計劃應在設計階段回答：將產生哪些資料（原始訊號、校準、處理後資料、模擬輸出）與估計體量；格式與後設資料標準為何；儲存與備份安排、誰負責品質檢查；哪些資料開放、哪些受控、禁運期多長與理由；知識庫與持久識別碼的選擇；授權條款；保存年限與經費來源；以及團隊成員離開時的交接責任。計劃的價值不在文件本身，而在迫使團隊在成本最低時做決定，並在資助申請、倫理審查與投稿時提供一致說法。

A data management plan for experimental physics should answer at the design stage: what data will be produced (raw signals, calibration, processed data, simulation output) and their estimated volume; which formats and metadata standards apply; storage and backup arrangements and who checks quality; which data are open, which controlled, embargo length and justification; repository and persistent-identifier choices; licence terms; retention period and funding source; and handover responsibilities when team members leave. The plan's value lies not in the document itself but in forcing decisions when they are cheapest and providing a consistent account for funding applications, ethics review, and submission.

### 詳解 9

負面結果值得發表，因為文獻是集體記憶：若失敗路線不被記錄，每一代研究者都要重付探索成本；若只有陽性結果被報告，後設分析的效應量被高估，理論會被虛假證據支撐，後續實驗的樣本量計算亦被誤導。物理學的排除上限傳統證明，設計嚴謹的「未偵測」能約束參數空間、排除模型，與發現同具資訊量。發表負面結果的前提是方法可信與檢驗力足夠——設計粗糙的陰性結果資訊量低，這正是註冊報告先審設計的價值所在。

Negative results deserve publication because the literature is collective memory: if failed routes go unrecorded, each generation repays the exploration cost; if only positive results are reported, meta-analytic effect sizes are inflated, theories are propped up by false evidence, and sample-size calculations for follow-up experiments are misled. The exclusion-limit tradition in physics proves that a well-designed non-detection constrains parameter space and rules out models, carrying as much information as a discovery. The precondition is credible methods and adequate power — a sloppily designed negative result carries little information, which is exactly why registered reports review design first.

### 詳解 10

ORCID 為每位研究者提供持久的唯一識別碼，解決同名混淆、姓名變更與跨機構移動造成的歸屬問題：論文、資料集、軟件與資助記錄都可連結到同一 iD，機構與資助者據此自動彙整產出，減少人手填表與誤認。對開放科學而言，ORCID 是證據鏈的人員節點——資料與程式的貢獻者以 iD 標識，引用與承認才能準確流向貢獻者，包括不寫論文但維護資料與軟件的團隊成員。研究者應維護自己的 ORCID 記錄並在投稿、存檔時使用。

ORCID provides each researcher a persistent unique identifier, resolving attribution problems from name ambiguity, name changes, and institutional moves: papers, datasets, software, and funding records can all link to one iD, letting institutions and funders aggregate outputs automatically and reducing manual form-filling and misattribution. For open science, ORCID is the people node of the evidence chain — contributors to data and code identified by iD so citation and credit flow accurately, including team members who maintain data and software without writing papers. Researchers should maintain their ORCID record and use it in submission and archiving.

## 總結：把開放變成日常紀律

本章的主線可以濃縮為一句話：讓證據鏈的每一環都可被找到、檢查與重用，並以授權與時間戳管理風險。預印本建立優先權，FAIR 使資料可用，可重現流水線使結論可驗算，授權使重用合法，預註冊與負面結果發表使文獻不被結果偏倚扭曲，資助者要求則把這些實踐由個人美德變成制度常態。每一項單獨看都不宏大，合起來卻改變了科學錯誤被發現的速度。

The chapter's thread condenses into one sentence: make every link of the evidence chain findable, checkable, and reusable, and manage risk with licences and timestamps. Preprints establish priority, FAIR makes data usable, reproducible pipelines make conclusions verifiable, licences make reuse lawful, preregistration and negative-result publication keep the literature from outcome-bias distortion, and funder mandates turn these practices from personal virtue into institutional norm. Each item alone is modest; together they change the speed at which scientific errors are found.

對 MPhil 研究者的具體行動清單是：項目開始時寫資料管理計劃並確認版權與合作協議；分析全程用版本控制並固定隨機種子；投稿前上載預印本、為資料與程式取得 DOI 並選好授權；論文中寫明資料與程式可用性聲明並引用所用軟件；維護 ORCID 記錄連結所有產出。這些動作的總成本以小時計，收益卻貫穿整個研究生涯——可被檢查的工作更容易被信任、被引用、被合作者接續。

The concrete action list for an MPhil researcher is: write a data management plan and confirm copyright and collaboration agreements at project start; use version control and fixed random seeds throughout analysis; post a preprint before submission and obtain DOIs and licences for data and code; include data and code availability statements in the paper and cite software used; and maintain an ORCID record linking all outputs. The total cost is measured in hours, while the benefits span a whole research career — checkable work is more easily trusted, cited, and built upon by collaborators.

最後提醒證據紀律：本章引用的引用優勢、危機調查等結果均為特定研究設計下的發現，解讀時須留意混雜與自我報告限制；資助與法律條款因機構與司法管轄區而異，須查閱現行文本。開放科學的精神恰恰是這種紀律的延伸——主張要附證據，證據要可檢查，檢查的結果要能修正主張。能把這套紀律用在自己身上的人，才真正學會了這一課。

A final note on evidential discipline: the citation-advantage and crisis-survey findings cited here come from specific study designs and must be read with confounding and self-report limitations in mind; funding and legal terms vary by institution and jurisdiction and require consulting current texts. The spirit of open science is precisely an extension of this discipline — claims come with evidence, evidence is checkable, and checking can revise claims. Those who can apply this discipline to themselves have truly learned the lesson.

## References

- Baker, M. (2016). 1,500 scientists lift the lid on reproducibility. *Nature*, 533, 452–454.
- Chambers, C. D. (2013). Registered Reports: A new publishing initiative at Cortex. *Cortex*, 49(3), 609–610.
- Eysenbach, G. (2006). Citation advantage of open access articles. *PLOS Biology*, 4(5), e157.
- Ginsparg, P. (2011). ArXiv at 20. *Nature*, 476, 145–147.
- Hampton, S. E., Anderson, S. S., Bagby, S. C., et al. (2015). The Tao of open science for ecology. *Ecosphere*, 6(7), 120.
- Miguel, E., Camerer, C., Casey, K., et al. (2014). Promoting transparency in social science research. *Science*, 343(6166), 30–31.
- Munafò, M. R., Nosek, B. A., Bishop, D. V. M., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour*, 1, 0021.
- Nosek, B. A., Alter, G., Banks, G. C., et al. (2015). Promoting an open research culture. *Science*, 348(6242), 1422–1425.
- Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018). The preregistration revolution. *Proceedings of the National Academy of Sciences*, 115(11), 2600–2606.
- Piwowar, H., Priem, J., Larivière, V., et al. (2018). The state of OA: A large-scale analysis of the prevalence and impact of Open Access articles. *PeerJ*, 6, e4375.
- Reichman, O. J., Jones, M. B., & Schildhauer, M. P. (2011). Challenges and opportunities of open data in ecology. *Science*, 331(6018), 703–705.
- Smith, A. M., Katz, D. S., Niemeyer, K. E., et al. (2016). Software citation principles. *PeerJ Computer Science*, 2, e86.
- Stodden, V. (2010). Reproducible research: Addressing the need for data and code sharing in computational science. *Computing in Science & Engineering*, 12(5), 8–12.
- Tennant, J. P., Waldner, F., Jacques, D. C., et al. (2016). The academic, economic and societal impacts of Open Access: An evidence-based review. *F1000Research*, 5, 632.
- Wilkinson, M. D., Dumontier, M., Aalbersberg, I. J., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018.
