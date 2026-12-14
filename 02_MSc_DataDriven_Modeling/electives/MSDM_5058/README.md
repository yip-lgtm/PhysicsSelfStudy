# MSDM 5058 Information Science 資訊科學

> HKUST MSDM_5058 | intermediate, requires prior physics + calculus
> Bilingual 深度自學檔案 · 中英對照：Retrieval 資訊檢索、Recommendation 推薦系統、NLP 自然語言處理
> A bilingual in-depth self-study file, in Chinese and English side by side: Retrieval, Recommendation systems, and NLP (natural language processing).
> 核心問題：在資訊過載下，如何以可量測的方式把「對的資訊」送到「對的人」面前——並證明它真的對。
> Core question: under information overload, how can the "right information" be delivered to the "right person" in a measurable way — and how can it be proved that it really is right?

## 核心心智模型 Core Mental Models（5）

### 1. Relevance is latent and graded 相關性是潛在且分級的
中文：相關性不是文件本身的屬性，而是查詢、文件、使用者與情境之間的潛在分級關係；系統只能估計它，永遠不能直接觀測。

English: Relevance is not a property of a document but a latent, graded relation among query, document, user and context; systems estimate it, never observe it directly.

同一文件對「查定義」與「查最新進展」相關性完全不同；點擊只是相關性的有偏代理（位置偏差、標題黨）。

The same document can have completely different relevance for "looking up a definition" and for "looking up the latest developments"; a click is only a biased proxy for relevance (position bias, clickbait headlines).

物理類比：相關性如潛變量，需要測量模型——判斷集（qrels）、點擊模型、人工評分各有噪聲結構。

Physics analogy: relevance is like a latent variable and requires a measurement model — judgment sets (qrels), click models, and human ratings each have their own noise structure.

設計含義：先定義相關性的操作標準（主題相關？滿足意圖？新鮮度？），再談算法；定義不清，指標再高也無意義。

Design implication: first define the operational standard for relevance (topical relevance? satisfying the intent? freshness?), and only then discuss algorithms; if the definition is unclear, however high the metric, it is meaningless.

### 2. Ranking under uncertainty 不確定性下的排序
中文：檢索與推薦本質是排序問題：在不確定性下按期望效用排序，並在利用已知相關性與探索未知偏好之間取捨。

English: Retrieval and recommendation are ranking problems: order items by expected utility under uncertainty, balancing exploitation of known relevance with exploration to learn preferences.

使用者注意力集中在前幾名，排序損失應按位置加權（DCG 的折扣正是注意力衰減的模型）。

User attention is concentrated on the top few results, so ranking loss should be weighted by position (the discount in DCG is precisely a model of attention decay).

探索—利用權衡與多臂老虎機（bandit）同構：不探索就永遠學不到新物品／新興趣，純探索則犧牲當下體驗。

The exploration–exploitation trade-off is isomorphic to a multi-armed bandit: without exploration one never learns about new items or new interests, while pure exploration sacrifices the immediate experience.

離線指標只測利用，探索價值要在線上長期實驗中才看得見——這是離線／線上指標鴻溝的根源之一。

Offline metrics measure only exploitation; the value of exploration becomes visible only in long-term online experiments — this is one source of the offline/online metric gap.

### 3. Representation bridges vocabulary gap 表示跨越詞彙鴻溝
中文：使用者與作者用詞不同時，精確詞匹配失效（詞彙鴻溝 vocabulary mismatch）；稠密嵌入把查詢與文件放進共享語義空間，以相似度近似相關性。

English: Exact term matching fails when users and authors use different words; dense embeddings place queries and documents in a shared semantic space where similarity approximates relevance.

稀疏表示（BM25）精確、可解釋、擅長專有名詞；稠密表示擅長同義與意圖泛化，但可能「語義漂移」到主題相近卻答非所問。

Sparse representations (BM25) are exact, interpretable, and good at proper nouns; dense representations are good at synonyms and intent generalization, but may "drift semantically" to topically similar material that does not answer the question.

現代系統是混合檢索（hybrid）：兩路召回融合，再以交叉編碼器（cross-encoder）精排——召回求全、精排求準。

Modern systems use hybrid retrieval: two retrieval channels are fused for recall, then a cross-encoder reranks them — recall aims for completeness, reranking for accuracy.

嵌入空間的幾何即歸納偏置：餘弦相似度假設方向即語義，訓練目標決定幾何結構。

The geometry of the embedding space is the inductive bias: cosine similarity assumes that direction is meaning, and the training objective determines the geometric structure.

### 4. Feedback loops shape the data 回饋迴路塑造數據
中文：系統決定使用者看到什麼，點擊再訓練下一代模型，因此日誌反映的是舊策略而非真實偏好——選擇偏差與熱門放大隨之而來。

English: The system decides what users see; clicks then train the next model, so logs reflect the previous policy, not ground-truth preference — selection bias and popularity amplification follow.

熱門物品被推薦→更多點擊→更熱門，長尾被餓死；這是正回饋動力學，如同物理的失穩模態，需要顯式阻尼（去偏、多樣性約束、探索流量）。

Popular items are recommended → get more clicks → become more popular, while the long tail starves; this is positive-feedback dynamics, like an unstable mode in physics, and needs explicit damping (debiasing, diversity constraints, exploration traffic).

離線評估在有偏日誌上進行會系統性高估舊策略的相似模型；逆傾向加權（IPS）與隨機探索日誌是校正工具。

Offline evaluation on biased logs systematically overestimates models similar to the old policy; inverse propensity weighting (IPS) and randomized exploration logs are correction tools.

問任何推薦指標前先問：這批數據是誰的策略生成的？

Before asking about any recommendation metric, first ask: whose policy generated this batch of data?

### 5. Language as distributional signal 語言即分布信號
中文：NLP 的根基是分布假設——出現在相似上下文的詞意義相似；在大規模語料上預訓練把它放大為上下文表示。

English: NLP rests on the distributional hypothesis — words occurring in similar contexts have similar meanings — scaled up by pretraining on massive corpora into contextual representations.

從詞袋、詞嵌入（word2vec）到 Transformer 語言模型，演化主線是上下文窗口與參數規模的擴大，以及表示由靜態變動態（一詞多義由上下文消歧）。

From bag of words and word embeddings (word2vec) to Transformer language models, the main line of evolution is the expansion of context window and parameter scale, and representations changing from static to dynamic (polysemy is disambiguated by context).

語言模型的下一個 token 預測是自監督信號：無需標註即可學語法、事實與推理模式的統計影子。

Next-token prediction in a language model is a self-supervised signal: without labels it can learn the statistical shadow of grammar, facts, and reasoning patterns.

邊界：分布信號給出的是「像不像人話」的概率，不是真值；幻覺正是分布模型在事實維度的失效模式。

Boundary: a distributional signal gives the probability of "sounding like human language," not truth; hallucination is precisely the failure mode of a distributional model on the factual dimension.

## 根本分歧 Fundamental Disagreements（3）

### 分歧一：稀疏詞彙檢索 vs 稠密語義檢索
稀疏派最強論點：BM25 在域外、專有名詞、精確匹配場景仍難被擊敗，可解釋、可調試、無需 GPU；許多「稠密勝出」結論依賴域內訓練數據。

Strongest sparse argument: BM25 is still hard to beat out of domain, for proper nouns, and in exact-match settings; it is interpretable, debuggable, and needs no GPU; many conclusions that "dense wins" depend on in-domain training data.

稠密派最強論點：語義泛化解決詞彙鴻溝，多語言與意圖查詢上差距數量級；隨著蒸餾與量化，成本差距縮小。

Strongest dense argument: semantic generalization solves the vocabulary gap, and the gap is orders of magnitude for multilingual and intent queries; with distillation and quantization, the cost gap is narrowing.

裁決方式：混合檢索已是工程共識；分歧實為資源配置——標註數據與算力投向哪一路的邊際收益更高。

How to adjudicate: hybrid retrieval is already the engineering consensus; the disagreement is really about resource allocation — whether labelled data and compute invested in which channel give the higher marginal return.

### 分歧二：個人化 vs 多樣性／資訊健康
個人化派：按預測點擊／停留排序最大化使用者顯性滿意與平台指標，偏好是使用者自己的選擇。

Personalization side: ranking by predicted clicks/dwell time maximizes users' explicit satisfaction and platform metrics; preferences are the user's own choice.

多樣性派：純個人化製造過濾泡（filter bubble）與回音室，短期點擊與長期福祉、資訊生態健康背離；系統有責任注入多樣性與新鮮度。

Diversity side: pure personalization creates filter bubbles and echo chambers, and short-term clicks diverge from long-term well-being and the health of the information ecosystem; the system has a responsibility to inject diversity and freshness.

裁決方式：看目標函數的時間尺度——短期互動指標支持個人化，長期留存與信任指標常支持適度多樣性；這是價值選擇，不只是技術問題。

How to adjudicate: look at the time scale of the objective function — short-term interaction metrics support personalization, while long-term retention and trust metrics often support moderate diversity; this is a value choice, not only a technical problem.

### 分歧三：大模型端到端 vs 模組化流水線
端到端派：大型語言模型以檢索增強生成（RAG）或直接生成回答取代傳統檢索—排序流水線，理解與生成統一。

End-to-end side: large language models, through retrieval-augmented generation (RAG) or by directly generating answers, replace the traditional retrieval–ranking pipeline, unifying understanding and generation.

模組派：流水線每一級可獨立評估、除錯、加約束（權限、時效、來源引用）；端到端黑箱的幻覺與不可控在企業／醫療場景不可接受。

Modular side: each stage of a pipeline can be independently evaluated, debugged, and constrained (permissions, timeliness, source citation); the hallucination and uncontrollability of an end-to-end black box are unacceptable in enterprise/medical settings.

裁決方式：看錯誤成本與可審計要求；高風險場景模組化＋引用溯源，低風險場景端到端體驗優先。

How to adjudicate: look at the cost of errors and the auditability requirements; in high-risk settings use modularity plus citation provenance, and in low-risk settings prioritize the end-to-end experience.

## 深度理解問題 Deep Understanding Questions（10）

1. BM25 的詞頻飽和與文件長度歸一化各解決什麼問題？參數 $k_1$、$b$ 的極限行為是什麼？
   What problem does each of BM25's term-frequency saturation and document-length normalization solve? What is the limiting behaviour of the parameters $k_1$ and $b$?
2. 為什麼召回率與精確率不能同時最大化？在檢索與推薦中兩者的成本結構有何不同？
   Why cannot recall and precision be maximized simultaneously? How do their cost structures differ in retrieval and in recommendation?
3. 協同過濾的矩陣分解為何能預測未見評分？冷啟動時它為何失效，有哪些補救？
   Why can matrix factorization in collaborative filtering predict unseen ratings? Why does it fail at cold start, and what remedies are there?
4. 點擊數據的位置偏差如何污染排序學習？如何用傾向模型校正？
   How does position bias in click data contaminate learning to rank? How can it be corrected with a propensity model?
5. 雙塔模型（two-tower）為何能大規模召回卻不如交叉編碼器精確？這是表達力與計算結構的什麼取捨？
   Why can a two-tower model perform recall at large scale yet be less accurate than a cross-encoder? What trade-off between expressiveness and computational structure is this?
6. NDCG 的折扣與增益設計編碼了什麼使用者行為假設？與 MAP、MRR 的適用場景差異？
   What user-behaviour assumptions are encoded in NDCG's discount and gain design? How do its suitable scenarios differ from those of MAP and MRR?
7. 詞嵌入的類比運算（king−man+woman≈queen）反映了什麼幾何結構？它的失敗案例說明什麼？
   What geometric structure does the analogy arithmetic of word embeddings (king−man+woman≈queen) reflect? What do its failure cases show?
8. RAG 中檢索失敗與生成失敗如何區分診斷？chunk 大小如何影響兩者？
   In RAG, how can retrieval failure and generation failure be distinguished and diagnosed? How does chunk size affect each of them?
9. 推薦系統的熱門偏差如何由回饋迴路放大？去偏方法（IPS、雙塔去偏、多樣性重排）各在哪一環介入？
   How is popularity bias in a recommender system amplified by feedback loops? At which stage does each debiasing method (IPS, two-tower debiasing, diversity reranking) intervene?
10. 離線指標提升而線上指標下降的常見原因有哪些？如何設計線上實驗（A/B、交織 interleaving）驗證？
   What are the common reasons for offline metrics rising while online metrics fall? How should online experiments (A/B, interleaving) be designed to verify this?

## Deep Dive 1：Retrieval 資訊檢索基礎

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Inverted index 倒排索引 | 詞→文件列表 | 快速召回 | 更新成本 |
| TF-IDF 詞頻逆文件頻率 | 詞重要性加權 | 經典相關性基線 | 無語義 |
| BM25 概率檢索 | Okapi BM25 | 稀疏檢索主力 | 詞彙鴻溝 |
| Dense retrieval 稠密檢索 | 向量近鄰搜尋 | 語義泛化 | 需訓練數據 |
| Reranking 精排 | 交叉編碼器 | 準確率天花板 | 計算昂貴 |

BM25 評分方程（Robertson 1994 的概率檢索框架）：

The BM25 scoring equation (Robertson's 1994 probabilistic retrieval framework):

$$\mathrm{score}(q,d)=\sum_{t\in q}\mathrm{IDF}(t)\cdot\frac{f(t,d)(k_1+1)}{f(t,d)+k_1\left(1-b+b\frac{|d|}{\mathrm{avgdl}}\right)}$$

中文解讀：分子使詞頻收益飽和（出現 10 次不是 1 次的 10 倍相關）；分母按文件長度懲罰，避免長文件靠堆詞勝出；IDF 讓稀有詞權重高。

Interpretation (in Chinese): the numerator makes the return on term frequency saturate (appearing 10 times is not 10 times as relevant as appearing once); the denominator penalizes by document length, preventing long documents from winning by piling up words; IDF gives rare terms high weight.

Salton 1975 的向量空間模型與 Sparck Jones 1972 的 IDF 是稀疏檢索的雙柱；Karpukhin 2020 的 DPR 證明稠密雙塔在開放域問答召回上超越 BM25。

Salton's 1975 vector space model and Sparck Jones's 1972 IDF are the two pillars of sparse retrieval; Karpukhin's 2020 DPR proved that a dense two-tower model surpasses BM25 in open-domain question-answering recall.

評估鐵律：召回級看 Recall@k，精排級看 NDCG@k；混用指標會誤判瓶頸在哪一級。

Iron rule of evaluation: at the recall stage look at Recall@k, at the reranking stage look at NDCG@k; mixing up metrics misjudges which stage the bottleneck is in.

```mermaid
graph LR
    A[查詢 Query] --> B[稀疏召回 BM25]
    A --> C[稠密召回 向量ANN]
    B --> D[融合 Fusion RRF]
    C --> D
    D --> E[交叉編碼器精排]
    E --> F[結果 + 引用溯源]
```

## Deep Dive 2：Recommendation 推薦系統

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Collaborative filtering 協同過濾 | 行為相似性 | 無需內容特徵 | 冷啟動、稀疏 |
| Matrix factorization 矩陣分解 | 潛因子模型 | 可擴展個人化 | 隱式回饋需改造 |
| Content-based 內容推薦 | 特徵匹配 | 冷啟動友好 | 驚喜度低 |
| Two-tower 雙塔 | 使用者/物品塔 | 十億級召回 | 交互表達弱 |
| Bandit 老虎機 | 探索利用 | 線上學習 | 樣本效率 |

矩陣分解預測方程（Koren 2009 的 Netflix Prize 路線）：

The matrix-factorization prediction equation (Koren's 2009 Netflix Prize route):

$$\hat{r}_{ui}=\mu+b_u+b_i+p_u^{\top}q_i,\qquad \min\sum_{(u,i)\in\mathcal{K}}\left(r_{ui}-\hat{r}_{ui}\right)^2+\lambda\left(\lVert p_u\rVert^2+\lVert q_i\rVert^2\right)$$

中文解讀：使用者與物品各學一個潛向量，內積即偏好匹配；偏置項吸收「嚴格評分者」與「普遍好評物品」的全局效應；正則化對抗稀疏過擬合。

Interpretation (in Chinese): users and items each learn a latent vector, and the inner product is the preference match; the bias terms absorb the global effects of "strict raters" and "universally well-rated items"; regularization counters sparse overfitting.

隱式回饋（點擊、停留）沒有負樣本，需負採樣或加權損失（Hu 2008 的 WMF）；排序損失（BPR，Rendle 2009）直接優化成對排序，與推薦的排序本質對齊。

Implicit feedback (clicks, dwell time) has no negative samples, so it needs negative sampling or a weighted loss (Hu's 2008 WMF); a ranking loss (BPR, Rendle 2009) directly optimizes pairwise ranking, aligning with the ranking essence of recommendation.

工業架構是漏斗：召回（多路）→ 粗排 → 精排 → 重排（多樣性／規則），每一級在候選量與模型複雜度間取捨。

The industrial architecture is a funnel: recall (multiple channels) → coarse ranking → fine ranking → reranking (diversity/rules), with each stage trading off candidate volume against model complexity.

```mermaid
graph TD
    A[十億物品庫] --> B[多路召回 協同/內容/熱門]
    B --> C[粗排 輕量模型]
    C --> D[精排 深度交互模型]
    D --> E[重排 多樣性與規則]
    E --> F[曝光與回饋日誌]
    F -->|去偏後回流| B
```

## Deep Dive 3：NLP 自然語言處理與語言模型

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Tokenization 分詞 | 子詞切分 BPE | 處理未見詞 | 語言間不公平 |
| Word embedding 詞嵌入 | 靜態向量 | 語義幾何 | 一詞多義不分 |
| Transformer 語言模型 | 上下文表示 | 預訓練遷移 | 幻覺、成本 |
| Fine-tuning 微調 | 任務適配 | 少標註高性能 | 災難性遺忘 |
| RAG 檢索增強生成 | 外部知識注入 | 時效與溯源 | 檢索品質瓶頸 |

語言模型目標與注意力（Vaswani 2017；Devlin 2019 的 BERT 掩碼路線對照自回歸路線）：

The language-model objective and attention (Vaswani 2017; Devlin's 2019 BERT masked route contrasted with the autoregressive route):

$$\mathcal{L}=-\sum_{t=1}^{T}\log p_\theta(x_t\mid x_{<t}),\qquad \mathrm{Attn}(Q,K,V)=\mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V$$

中文解讀：自回歸目標把「理解語言」化約為逐 token 預測；掩碼目標（BERT）用雙向上下文，擅長理解任務但不能直接生成。

Interpretation (in Chinese): the autoregressive objective reduces "understanding language" to token-by-token prediction; the masked objective (BERT) uses bidirectional context and is good at understanding tasks but cannot generate directly.

Mikolov 2013 的 word2vec 證明淺層預測即可學出語義幾何；規模化後表示由靜態變上下文相關，消歧自動發生。

Mikolov's 2013 word2vec proved that shallow prediction alone can learn semantic geometry; after scaling up, representations change from static to context-dependent, and disambiguation happens automatically.

評估陷阱：困惑度（perplexity）低不等於事實正確；事實性、校準、拒答行為需要獨立評估集。

Evaluation trap: low perplexity does not mean factual correctness; factuality, calibration, and refusal behaviour need independent evaluation sets.

```mermaid
graph LR
    A[原始語料] --> B[子詞分詞 BPE]
    B --> C[預訓練 語言建模]
    C --> D{任務類型}
    D -->|理解| E[微調分類/抽取]
    D -->|生成| F[指令微調 + RAG]
    F --> G[引用與事實核查]
```

## Deep Dive 4：Evaluation 評估與實驗科學

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Precision/Recall 精確率召回率 | 集合指標 | 召回級診斷 | 忽略排序 |
| NDCG 歸一化折扣增益 | 分級排序指標 | 精排級主力 | 依賴判斷集 |
| A/B test 線上實驗 | 因果效應估計 | 決策金標準 | 週期長、流量成本 |
| Interleaving 交織實驗 | 同使用者對比 | 靈敏度高 | 實現複雜 |
| IPS 逆傾向加權 | 去偏離線評估 | 日誌校正 | 方差大 |

NDCG 定義：

Definition of NDCG:

$$\mathrm{DCG@k}=\sum_{i=1}^{k}\frac{2^{\mathrm{rel}_i}-1}{\log_2(i+1)},\qquad \mathrm{NDCG@k}=\frac{\mathrm{DCG@k}}{\mathrm{IDCG@k}}$$

中文解讀：增益 $2^{\mathrm{rel}}-1$ 強調高相關文件；對數折扣編碼注意力隨位置衰減；除以理想排序歸一化到 $[0,1]$。

Interpretation (in Chinese): the gain $2^{\mathrm{rel}}-1$ emphasizes highly relevant documents; the logarithmic discount encodes attention decaying with position; dividing by the ideal ranking normalizes it to $[0,1]$.

Joachims 2005 證明點擊受位置偏差強烈影響，直接把點擊當相關性標籤會學到「排前面」而非「相關」。

Joachims 2005 proved that clicks are strongly affected by position bias, and directly treating clicks as relevance labels learns "being ranked first" rather than "being relevant."

離線—線上鴻溝的解法是分層驗證：離線篩選→交織快測→A/B 確認→長期留存監控，每層回答不同問題。

The solution to the offline–online gap is layered validation: offline screening → interleaving quick test → A/B confirmation → long-term retention monitoring, with each layer answering a different question.

```mermaid
graph TD
    A[離線評估 NDCG/Recall] --> B{顯著提升?}
    B -->|否| C[回頭改模型]
    B -->|是| D[交織實驗快測]
    D --> E[A/B 線上實驗]
    E --> F{短期與長期指標一致?}
    F -->|否| G[查回饋迴路與多樣性]
    F -->|是| H[全量上線 + 監控]
```

## Deep Dive 5：Bias, Privacy, Frontiers 偏差、隱私與前沿

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Popularity bias 熱門偏差 | 長尾餓死 | 需去偏介入 | 與準確率權衡 |
| Filter bubble 過濾泡 | 資訊窄化 | 多樣性重排 | 定義難量測 |
| Differential privacy 差分隱私 | 噪聲保護 | 隱私保證 | 效用損失 |
| Federated learning 聯邦學習 | 數據不出端 | 合規訓練 | 通信與異質性 |
| Multimodal retrieval 多模態檢索 | 圖文聯合嵌入 | 跨模態搜尋 | 對齊數據稀缺 |

差分隱私的定義方程（Dwork 2006）：

The defining equation of differential privacy (Dwork 2006):

$$\Pr[\mathcal{M}(D)\in S]\le e^{\varepsilon}\Pr[\mathcal{M}(D')\in S]+\delta$$

中文解讀：相鄰數據集 $D,D'$（差一條記錄）輸出分布幾乎不可區分，$\varepsilon$ 越小保護越強、效用代價越大。

Interpretation (in Chinese): the output distributions of neighbouring datasets $D,D'$ (differing by one record) are almost indistinguishable; the smaller $\varepsilon$ is, the stronger the protection and the greater the utility cost.

資訊科學的社會維度不是附加題：排序即權力分配——誰被看見、誰被埋沒，由目標函數決定，必須可審計。

The social dimension of information science is not an optional extra: ranking is the allocation of power — who is seen and who is buried is decided by the objective function, and it must be auditable.

前沿：個人化檢索與隱私的共存、生成式檢索（直接生成文件標識）、以及以使用者長期福祉為目標的排序學習。

Frontiers: the coexistence of personalized retrieval and privacy, generative retrieval (directly generating document identifiers), and learning to rank with users' long-term well-being as the objective.

```mermaid
graph TD
    A[排序目標函數] --> B[曝光分配]
    B --> C[點擊與行為日誌]
    C --> D{去偏與隱私處理}
    D -->|IPS/DP/多樣性| E[訓練數據]
    D -->|無處理| F[偏差放大]
    E --> A
    F --> A
```

## 詳解 1：BM25 參數的極限行為
$k_1\to 0$ 時詞頻項趨於常數，退化為二值匹配；$k_1\to\infty$ 時趨於線性詞頻，堆詞可無限加分。

When $k_1\to 0$, the term-frequency term tends to a constant and degenerates to binary matching; when $k_1\to\infty$, it tends to linear term frequency, and piling up words can add points without limit.

$b=0$ 關閉長度歸一化，長文件佔便宜；$b=1$ 完全歸一化，短文件佔便宜；典型 $b\approx0.75$ 是經驗折衷。

$b=0$ turns off length normalization and long documents gain the advantage; $b=1$ is full normalization and short documents gain the advantage; the typical $b\approx0.75$ is an empirical compromise.

調參應在驗證查詢集上做，且注意查詢長度分布改變時最優參數漂移。

Tuning should be done on a validation query set, and note that the optimal parameters drift when the query-length distribution changes.

## 詳解 2：精確率—召回率取捨
排序列表越長，召回單調不減、精確率通常下降；閾值選擇即成本函數選擇。

The longer the ranked list, the more recall monotonically does not decrease while precision usually falls; choosing a threshold is choosing a cost function.

檢索中漏檢（法律、醫療文獻）成本高，偏重召回；推薦中曝光位稀缺，偏重前列精確率。

In retrieval, missed detections (legal, medical literature) are costly, so recall is emphasized; in recommendation, exposure slots are scarce, so precision at the top is emphasized.

用 PR 曲線而非單點比較系統，並按業務成本選工作點，而非默認 F1。

Compare systems with a PR curve rather than a single point, and choose the operating point according to business cost rather than defaulting to F1.

## 詳解 3：矩陣分解與冷啟動
潛因子把「喜歡科幻」這類未命名維度從共現行為中學出，未見組合由向量內積外推。

Latent factors learn unnamed dimensions such as "likes science fiction" from co-occurrence behaviour, and unseen combinations are extrapolated by the inner product of vectors.

新使用者／新物品無行為，向量無從估計——冷啟動。補救：內容特徵映射到潛空間、熱門兜底、主動詢問偏好、探索流量收集早期信號。

New users/new items have no behaviour, so their vectors cannot be estimated — cold start. Remedies: map content features into the latent space, fall back on popularity, actively ask about preferences, and use exploration traffic to collect early signals.

混合模型（因子分解機 Rendle 2010）把特徵交互與潛因子統一，是冷啟動的標準解法。

Hybrid models (factorization machines, Rendle 2010) unify feature interactions and latent factors and are the standard solution for cold start.

## 詳解 4：位置偏差校正
點擊概率 ≈ 相關性 × 檢視概率（位置決定）；排第一的結果即使不相關也有高點擊。

Click probability ≈ relevance × examination probability (determined by position); the result ranked first gets high clicks even if it is not relevant.

傾向模型估計每個位置的檢視概率，訓練時以逆傾向加權（IPS），或用雙模型（position as feature，訓練時給位置、預測時置零）。

A propensity model estimates the examination probability of each position; during training use inverse propensity weighting (IPS), or use a dual model (position as feature: give the position during training and set it to zero at prediction).

驗證校正是否有效：隨機交換位置的實驗中，校正後模型應對位置不敏感。

To verify whether the correction works: in an experiment that randomly swaps positions, the corrected model should be insensitive to position.

## 詳解 5：雙塔 vs 交叉編碼器
雙塔把查詢與文件獨立編碼，文件向量可離線預計算、ANN 索引，查詢時只算一個向量——快但交互只剩內積。

A two-tower model encodes query and document independently; document vectors can be precomputed offline and ANN-indexed, and at query time only one vector is computed — fast, but the interaction is reduced to an inner product.

交叉編碼器讓查詢與文件逐 token 交互，表達力強，但每對都要前向計算，只能精排少量候選。

A cross-encoder lets query and document interact token by token and is highly expressive, but every pair requires a forward computation, so it can only rerank a small number of candidates.

這是典型的計算結構取捨：可預計算性換表達力，漏斗架構正是把兩者串聯。

This is a typical computational-structure trade-off: precomputability in exchange for expressiveness, and the funnel architecture is precisely what chains the two together.

## 詳解 6：NDCG 與其他指標
MRR 只看第一個相關結果的位置，適合導航型查詢；MAP 對二值相關的精確率曲線平均，適合文獻檢索。

MRR looks only at the position of the first relevant result and suits navigational queries; MAP averages the precision curve for binary relevance and suits literature retrieval.

NDCG 支援分級相關與位置折扣，適合網頁／推薦排序；增益函數與折扣形狀應匹配真實注意力數據。

NDCG supports graded relevance and position discount and suits web/recommendation ranking; the gain function and discount shape should match real attention data.

指標選擇即使用者模型選擇：先寫下使用者如何瀏覽，再選編碼該行為的指標。

Choosing a metric is choosing a user model: first write down how the user browses, then choose the metric that encodes that behaviour.

## 詳解 7：詞嵌入類比與其失敗
類比成立因為訓練目標使共現差異在向量空間近似線性：性別、時態等關係呈一致方向。

Analogies hold because the training objective makes co-occurrence differences approximately linear in vector space: relations such as gender and tense appear as consistent directions.

失敗案例（刻板印象類比、罕見詞類比）暴露嵌入繼承語料偏見且幾何並非嚴格線性。

Failure cases (stereotype analogies, rare-word analogies) expose that embeddings inherit corpus bias and that the geometry is not strictly linear.

結論：嵌入是統計影子而非語義理論；用它做下游特徵有效，用它做語義論證需謹慎。

Conclusion: an embedding is a statistical shadow, not a theory of meaning; using it as a downstream feature is effective, but using it for semantic argument requires caution.

## 詳解 8：RAG 故障診斷
先測檢索：黃金段落是否進了 top-k（Recall@k）；進了但答錯是生成問題，沒進是檢索問題。

First test retrieval: did the gold passage enter the top-k (Recall@k)? If it entered but the answer is wrong, it is a generation problem; if it did not enter, it is a retrieval problem.

chunk 太小丟上下文、太大稀釋相關性且浪費窗口；重疊切分與父子 chunk 是常用折衷。

A chunk that is too small loses context, and one that is too large dilutes relevance and wastes the window; overlapping segmentation and parent–child chunks are common compromises.

生成側對策：要求引用段落、拒答無據問題、以檢索分數門控生成。

Countermeasures on the generation side: require cited passages, refuse to answer questions without evidence, and gate generation by the retrieval score.

## 詳解 9：熱門偏差的介入點
數據層：IPS 加權、負採樣按熱門度校正；模型層：雙塔中解耦熱門特徵；排序層：多樣性／新鮮度重排（MMR）。

Data layer: IPS weighting and correcting negative sampling by popularity; model layer: decoupling popularity features in the two towers; ranking layer: diversity/freshness reranking (MMR).

每一層介入的代價不同：數據層影響訓練分布，排序層直接犧牲短期點擊換生態健康。

The cost of intervening at each layer differs: the data layer affects the training distribution, while the ranking layer directly sacrifices short-term clicks in exchange for ecosystem health.

量測長尾曝光份額與目錄覆蓋率，否則去偏無從驗證。

Measure the long-tail exposure share and catalogue coverage, otherwise debiasing cannot be verified.

## 詳解 10：離線升、線上降
常見原因：離線日誌偏差使指標高估、線上延遲／介面變化、指標定義不一致、新奇效應（novelty effect）短期波動。

Common reasons: offline log bias makes the metric an overestimate, online latency/interface changes, inconsistent metric definitions, and short-term fluctuations from the novelty effect.

交織實驗在同一使用者內對比兩排序，靈敏度比 A/B 高一個量級，適合排序微調；A/B 回答留存與收入等使用者級問題。

An interleaving experiment compares two rankings within the same user and is an order of magnitude more sensitive than A/B, suiting ranking fine-tuning; A/B answers user-level questions such as retention and revenue.

實驗紀律：預註冊主要指標、算好樣本量、跑滿週期（避開週效應）、同時監控護欄指標。

Experimental discipline: pre-register the primary metric, compute the sample size properly, run for a full cycle (avoiding weekly effects), and monitor guardrail metrics at the same time.

## 學者與里程碑 Scholars and Milestones

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Sparck Jones 1972 | 1972 | IDF 逆文件頻率 |
| Salton 1975 | 1975 | 向量空間模型 |
| Robertson 1994 | 1994 | BM25 概率檢索 |
| Joachims 2005 | 2005 | 點擊位置偏差實證 |
| Dwork 2006 | 2006 | 差分隱私 |
| Hu 2008 | 2008 | 隱式回饋加權矩陣分解 |
| Koren 2009 | 2009 | 矩陣分解推薦綜述 |
| Mikolov 2013 | 2013 | word2vec 詞嵌入 |
| Vaswani 2017 | 2017 | Transformer |
| Karpukhin 2020 | 2020 | DPR 稠密段落檢索 |

## 總結與自學路線 Summary and Study Route

1. 相關性是潛變量：先定義、再量測、後優化；點擊不是真值。
   Relevance is a latent variable: define it first, then measure it, then optimize it; clicks are not truth.
2. 檢索漏斗（召回→精排）與推薦漏斗同構：可預計算性與表達力的分工。
   The retrieval funnel (recall → reranking) and the recommendation funnel are isomorphic: a division of labour between precomputability and expressiveness.
3. 回饋迴路使數據成為策略的產物；去偏與探索是系統健康的阻尼器。
   Feedback loops make data a product of the policy; debiasing and exploration are the dampers of system health.
4. NLP 的分布假設由預訓練放大；RAG 把參數知識與外部知識分工，引用溯源是可信前提。
   NLP's distributional hypothesis is amplified by pretraining; RAG divides labour between parametric knowledge and external knowledge, and citation provenance is the prerequisite for trustworthiness.
5. 自學產出：以 BM25＋稠密混合檢索建一個小型問答系統，完整走離線評估→交織→模擬線上實驗的驗證鏈。
   Self-study output: build a small question-answering system with BM25 plus dense hybrid retrieval, and go through the complete validation chain of offline evaluation → interleaving → simulated online experiment.
6. 工具：Python、scikit-learn、FAISS、PyTorch；數據集可用 MS MARCO、MovieLens 做檢索與推薦雙實驗。
   Tools: Python, scikit-learn, FAISS, PyTorch; datasets such as MS MARCO and MovieLens can be used for the dual retrieval and recommendation experiments.

## 工作範例 Worked Examples（手算與量級估算）

### 範例一：BM25 手算一例
語料 $10^6$ 文件，詞「量子」出現在 $10^3$ 文件：$\mathrm{IDF}=\log(10^6/10^3)=\log 1000\approx6.9$（自然對數）。

Corpus of $10^6$ documents, the term "quantum" appears in $10^3$ documents: $\mathrm{IDF}=\log(10^6/10^3)=\log 1000\approx6.9$ (natural logarithm).

某文件長度為平均的 2 倍、詞頻 $f=3$，取 $k_1=1.2$、$b=0.75$：詞頻項 $=3\times2.2/(3+1.2\times(0.25+0.75\times2))=6.6/(3+2.1)\approx1.29$。

A document is twice the average length, with term frequency $f=3$; taking $k_1=1.2$ and $b=0.75$: the term-frequency term $=3\times2.2/(3+1.2\times(0.25+0.75\times2))=6.6/(3+2.1)\approx1.29$.

該詞貢獻約 $6.9\times1.29\approx8.9$；若詞頻增至 10，詞頻項升至約 $22/(10+2.1)\approx1.82$，貢獻僅增至 12.6——飽和效應量化可見。

That term contributes about $6.9\times1.29\approx8.9$; if the term frequency rises to 10, the term-frequency term rises to about $22/(10+2.1)\approx1.82$, and the contribution rises only to 12.6 — the saturation effect is quantitatively visible.

中文要點：堆砌關鍵詞收益遞減是公式內建的反作弊機制；長度懲罰使短而專的文件勝過長而散的文件。

Key point (in Chinese): the diminishing return on piling up keywords is an anti-cheating mechanism built into the formula; the length penalty makes short, focused documents beat long, diffuse ones.

查詢多詞時逐詞相加，稀有詞主導排序——這解釋了為何查詢中加入專有名詞能劇烈改變結果。

For a multi-term query, terms are added one by one and rare terms dominate the ranking — this explains why adding a proper noun to a query can drastically change the results.

### 範例二：NDCG 手算一例
排序前五相關性等級 $[3,2,3,0,1]$：增益 $2^{\mathrm{rel}}-1$ 為 $[7,3,7,0,1]$。

The relevance grades of the top five in the ranking are $[3,2,3,0,1]$: the gains $2^{\mathrm{rel}}-1$ are $[7,3,7,0,1]$.

DCG $=7/1+3/1.58+7/2+0/2.32+1/2.58\approx7+1.90+3.5+0+0.39=12.79$。
理想排序 $[3,3,2,1,0]$ 的 IDCG $\approx7+4.43+1.5+0.43+0=13.36$，NDCG $\approx0.957$。

The ideal ranking $[3,3,2,1,0]$ has IDCG $\approx7+4.43+1.5+0.43+0=13.36$, and NDCG $\approx0.957$.

把等級 0 的文件與等級 1 交換位置，NDCG 提升至約 0.98——前列位置的錯誤代價最大，這正是折扣設計的意圖。

Swapping the positions of the grade-0 document and the grade-1 document raises NDCG to about 0.98 — errors in top positions cost the most, which is exactly the intent of the discount design.

中文要點：NDCG 對前列敏感、對尾部寬容，與使用者注意力分布匹配；報告時必須註明截斷 $k$。

Key point (in Chinese): NDCG is sensitive at the top and tolerant in the tail, matching the user attention distribution; the truncation $k$ must be stated when reporting it.

### 範例三：矩陣分解的稀疏度算術
使用者 $10^6$、物品 $10^5$、互動 $10^8$ 條：矩陣密度 $=10^8/10^{11}=0.1\%$，每使用者平均 100 條互動。

Users $10^6$, items $10^5$, interactions $10^8$: matrix density $=10^8/10^{11}=0.1\%$, with an average of 100 interactions per user.

潛維 64 時參數約 $(10^6+10^5)\times64\approx7\times10^7$，與互動數同量級——正則化與負採樣不是可選項，是生存條件。

With latent dimension 64, the parameters number about $(10^6+10^5)\times64\approx7\times10^7$, the same order of magnitude as the number of interactions — regularization and negative sampling are not options but conditions for survival.

冷物品（互動少於 5 條）向量估計方差大，內容特徵與熱門先驗必須介入。

Cold items (fewer than 5 interactions) have large variance in their vector estimates, so content features and a popularity prior must intervene.

中文要點：推薦的根本困難是極端稀疏下的統計估計；一切架構創新都要回答「如何借統計強度」。

Key point (in Chinese): the fundamental difficulty of recommendation is statistical estimation under extreme sparsity; every architectural innovation must answer "how to borrow statistical strength."

借力方式：特徵共享（內容、類別）、序列建模（借歷史行為）、預訓練嵌入（借外部語料）。

Ways to borrow strength: feature sharing (content, categories), sequence modelling (borrowing historical behaviour), and pretrained embeddings (borrowing external corpora).

### 範例四：A/B 實驗樣本量估算
基線點擊率 10%，要檢測 0.2 個百分點的提升（相對 2%），顯著性 5%、功效 80%。

Baseline click-through rate 10%; to detect an improvement of 0.2 percentage points (a relative 2%), with significance 5% and power 80%.

每組樣本約 $n\approx16\,p(1-p)/\delta^2=16\times0.09/0.000004=360{,}000$ 使用者。

The sample per group is about $n\approx16\,p(1-p)/\delta^2=16\times0.09/0.000004=360{,}000$ users.

日流量 10 萬時需約一週；這決定了迭代節奏與「小改動不值得測」的決策邊界。

With daily traffic of 100,000, about one week is needed; this determines the iteration pace and the decision boundary for "a small change is not worth testing."

中文要點：實驗設計先算樣本量再談想法；功效不足的實驗產出的是噪聲而非知識。

Key point (in Chinese): in experimental design, compute the sample size before discussing ideas; an underpowered experiment produces noise, not knowledge.

交織實驗靈敏度更高，適合排序微調；使用者級指標（留存）仍需 A/B。

Interleaving experiments are more sensitive and suit ranking fine-tuning; user-level metrics (retention) still need A/B.

### 範例五：RAG 召回上限算術
黃金段落 Recall@5 為 80% 時，即使生成器完美，答案正確率上限也是 80% 加上參數記憶的偶然命中。

When gold-passage Recall@5 is 80%, even if the generator is perfect, the ceiling on answer accuracy is also 80% plus accidental hits from parametric memory.

把 Recall@5 提升到 90% 的收益，通常大於把生成模型換大一號——先量測瓶頸在哪一級。

The gain from raising Recall@5 to 90% is usually greater than that from switching to a generator one size larger — first measure which stage the bottleneck is in.

chunk 切分、嵌入模型、混合檢索、查詢改寫都是召回級槓桿；提示工程是生成級槓桿。

Chunk segmentation, the embedding model, hybrid retrieval, and query rewriting are all recall-stage levers; prompt engineering is a generation-stage lever.

中文要點：系統優化先做誤差預算分解（error budget），把資源投向最大誤差項。

Key point (in Chinese): in system optimization, first decompose the error budget and invest resources in the largest error term.

評估集必須含「無答案」查詢，否則拒答行為無從量測，幻覺率被系統性低估。

The evaluation set must contain "no-answer" queries, otherwise refusal behaviour cannot be measured and the hallucination rate is systematically underestimated.

## 常見誤解與澄清 Common Misconceptions

1. 「點擊率高就是相關」——位置偏差與標題黨使點擊成為有偏代理；相關性需要獨立判斷集校準。
   "A high click-through rate means relevant" — position bias and clickbait headlines make clicks a biased proxy; relevance needs calibration against an independent judgment set.
2. 「稠密檢索全面取代 BM25」——專有名詞、代碼、數字查詢上稀疏仍勝；混合檢索是工程共識而非過渡方案。
   "Dense retrieval completely replaces BM25" — sparse retrieval still wins on proper nouns, code, and numeric queries; hybrid retrieval is the engineering consensus, not a transitional scheme.
3. 「推薦越個人化越好」——過度個人化壓縮探索與多樣性，長期留存與資訊健康受損；目標函數的時間尺度決定答案。
   "The more personalized the recommendation, the better" — excessive personalization compresses exploration and diversity, damaging long-term retention and information health; the time scale of the objective function decides the answer.
4. 「大模型記得事實所以不用檢索」——參數記憶無時效、無溯源、不可更新；RAG 的價值在可審計與可更新，不只是準確率。
   "A large model remembers facts, so retrieval is unnecessary" — parametric memory has no timeliness, no provenance, and cannot be updated; the value of RAG lies in auditability and updatability, not only accuracy.
5. 「離線指標漲了就能上線」——日誌偏差、延遲、介面互動都會使線上結果背離；分層驗證鏈不可跳級。
   "If offline metrics rise, it can go online" — log bias, latency, and interface interactions can all make online results diverge; the layered validation chain cannot skip levels.
6. 「嵌入相似等於語義相同」——相似度受訓練目標塑造，對否定、數字、實體替換常不敏感；關鍵場景需精排模型複核。
   "Embedding similarity equals semantic sameness" — similarity is shaped by the training objective and is often insensitive to negation, numbers, and entity substitution; critical settings need a reranking model to recheck.

## 實驗與評估清單 Evaluation Checklist

- 判斷集（qrels）要報告標註規範、標註者一致性與查詢抽樣方式；無規範的相關性不可重現。
  The judgment set (qrels) must report the labelling guidelines, inter-annotator agreement, and query sampling method; relevance without guidelines is not reproducible.
- 召回級與精排級指標分開報告，瓶頸定位先於模型改進。
  Report recall-stage and reranking-stage metrics separately; locating the bottleneck comes before improving the model.
- 線上實驗預註冊主要指標與護欄指標，跑滿完整週期以避開週效應與新奇效應。
  Pre-register the primary metric and guardrail metrics for online experiments, and run a full cycle to avoid weekly effects and the novelty effect.
- 監控長尾曝光份額、目錄覆蓋率與新物品冷啟動成功率，防止生態餓死。
  Monitor the long-tail exposure share, catalogue coverage, and the cold-start success rate of new items, to prevent ecosystem starvation.
- 隱私審查：日誌保留期限、差分隱私預算、使用者刪除請求的傳播路徑，設計期而非事後補。
  Privacy review: log retention period, differential-privacy budget, and the propagation path for user deletion requests — at design time, not as an afterthought.
- 失敗案例庫：持續收集檢索失敗、推薦冒犯、生成幻覺的實例，作為回歸測試集。
  Failure-case library: continuously collect instances of retrieval failure, offensive recommendation, and generation hallucination, as a regression test set.
