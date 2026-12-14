# PHYS 4058 — Information Physics 資訊物理

> HKUST PHYS 4058 | Phase 1 BSc Elective | Information theory meets thermodynamics, quantum mechanics and gravity

本課研究一個看似簡單、後果卻極深遠的命題：資訊是物理的。資訊不是漂浮在物質之上的抽象符號，它必須寫在某個物理載體上，例如電壓、磁化方向、自旋狀態、光子偏振或分子位置。既然載體服從熱力學、量子力學與廣義相對論，記錄、複製、傳輸、壓縮與擦除資訊便都有物理代價與物理上限。蘭道爾原理、香農容量、霍列沃界與黑洞面積律，表面上分屬計算、通訊、量子力學與引力，骨子裡卻在回答同一條問題：一個物理系統究竟能承載、處理與遺忘多少資訊？

This course studies a claim that sounds simple but has far-reaching consequences: information is physical. Information is not an abstract symbol floating above matter; it must be written on some physical carrier, such as a voltage, a magnetisation direction, a spin state, a photon polarisation, or the position of a molecule. Because carriers obey thermodynamics, quantum mechanics and general relativity, recording, copying, transmitting, compressing and erasing information all carry physical costs and physical limits. The Landauer principle, Shannon capacity, the Holevo bound and the black-hole area law appear to belong to computing, communication, quantum mechanics and gravity respectively, yet underneath they answer one question: how much information can a physical system hold, process and forget?

學習本課的方法，是把每條公式都讀成一本賬。熵是賬目中的不確定度，溫度是換算不確定度與能量的匯率，通道容量是噪聲之下仍能可靠傳輸的最高速率，黑洞視界面積則是引力容許的最大賬本頁面。當你能說清一條公式中每個符號對應哪個物理操作、賬在哪一步結算、哪個假設一旦放寬結論便失效，你才算真正掌握了它。本檔案保留原稿的五個核心主題與十條問題，刪除與本課無關的曝光公式，補回貝肯斯坦—霍金熵中的玻爾茲曼常數，並把每個概念擴展到可以驗算、可以辯論、可以設計實驗的深度。

The way to study this course is to read every formula as a ledger. Entropy is the uncertainty entered in the ledger, temperature is the exchange rate converting uncertainty into energy, channel capacity is the highest rate that remains reliable under noise, and a black hole horizon area is the largest ledger page gravity permits. You have truly mastered a formula only when you can say which physical operation each symbol corresponds to, at which step the account is settled, and which assumption, if relaxed, would break the conclusion. This file keeps the original five core themes and ten questions, removes an unrelated impressions formula, restores the Boltzmann constant in the Bekenstein-Hawking entropy, and expands every concept to a depth at which it can be checked numerically, debated, and turned into an experiment.

---

## 0. 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning 意義 |
|---|---|---|
| Shannon entropy | 香農熵 | 隨機變量不確定度的量度，單位為比特 |
| Mutual information | 互資訊 | 知道一個變量後，另一個變量不確定度的減少量 |
| Relative entropy | 相對熵 | 兩個概率分布可區分程度的量度 |
| Channel capacity | 通道容量 | 通道在噪聲下可靠傳輸速率的理論上限 |
| Additive white Gaussian noise | 加性高斯白噪聲 | 功率譜平坦、振幅服從高斯分布的噪聲模型 |
| Landauer principle | 蘭道爾原理 | 擦除一比特至少向環境耗散 \(k_BT\ln 2\) 熱量 |
| Maxwell's demon | 麥克斯韋妖 | 假想能分選分子、看似違反第二定律的智能存在 |
| Szilard engine | 西拉德引擎 | 以單分子與一比特量度資訊做功的思想實驗 |
| Reversible computing | 可逆計算 | 邏輯上可逆、原則上無耗散下限的計算方式 |
| Logical irreversibility | 邏輯不可逆性 | 多個輸入映射到同一輸出、資訊被丟棄的操作 |
| Von Neumann entropy | 馮諾伊曼熵 | 量子態混合程度與缺失資訊的量度 |
| Entanglement entropy | 糾纏熵 | 子系統因與外界糾纏而呈現的熵 |
| Reduced density matrix | 約化密度矩陣 | 對其餘子系統取偏跡後得到的狀態描述 |
| No-cloning theorem | 不可克隆定理 | 未知量子態不能被完美複製 |
| Holevo bound | 霍列沃界 | 量子態可傳遞古典資訊量的上限 |
| Superdense coding | 超密編碼 | 以預先共享糾纏，用一量子比特傳兩古典比特 |
| Quantum teleportation | 量子傳送 | 以糾纏與兩古典比特傳輸未知量子態 |
| Bekenstein-Hawking entropy | 貝肯斯坦—霍金熵 | 黑洞熵正比於視界面積而非體積 |
| Hawking radiation | 霍金輻射 | 黑洞因量子效應發出的近熱性輻射 |
| Holographic principle | 全息原理 | 區域資訊量由邊界面積而非體積決定 |
| Information paradox | 資訊悖論 | 黑洞蒸發是否摧毀資訊所引發的矛盾 |
| Page curve | 佩奇曲線 | 么正蒸發下輻射熵先升後降的預言曲線 |
| Island formula | 島嶼公式 | 半經典引力中計算輻射熵並重現佩奇曲線的方法 |
| Kolmogorov complexity | 柯爾莫哥洛夫複雜度 | 生成某字串所需的最短程式長度 |
| Algorithmic information | 演算法資訊 | 以壓縮與程式長度定義的資訊量 |
| Jarzynski equality | 賈辛斯基等式 | 非平衡功分布與平衡自由能差的精確關係 |
| Crooks fluctuation theorem | 克魯克斯漲落定理 | 正向與反向過程功分布之間的比值關係 |
| Stochastic thermodynamics | 隨機熱力學 | 在單條隨機軌跡層面定義熱、功與熵的理論 |
| Feedback control | 回饋控制 | 以量度資訊調控系統，把資訊轉化為功 |
| Quantum error correction | 量子糾錯 | 以多體糾纏編碼保護量子資訊免於退相干 |
| Threshold theorem | 閾值定理 | 物理誤差率低於閾值時可任意延長量子計算 |
| Surface code | 表面碼 | 二維晶格上、閾值相對較高的拓撲糾錯碼 |
| It from bit | 萬物源於比特 | Wheeler 主張物理實在源於二元資訊選擇 |
| Decoherence | 退相干 | 系統與環境糾纏使量子相干性在局域上消失 |
| Planck length | 普朗克長度 | 由 \(\hbar\)、\(G\)、\(c\) 組成的長度尺度，約 \(1.616\times10^{-35}\) 米 |

---

## 1. 五個核心心智模型 Five Core Mental Models

### 心智模型一：擦除有價，計算的物理底線

Landauer (1961) 指出，邏輯不可逆操作必然伴隨熵增。所謂擦除，是把兩種可能的邏輯狀態映射到同一種狀態，例如不論記憶格原來是 0 還是 1，都把它重置為 0。這一步丟棄了一比特資訊，系統的資訊熵減少 \(k_B\ln 2\)；為了不違反熱力學第二定律，環境的熵必須至少增加同等數量，在溫度 \(T\) 下即至少耗散 \(k_BT\ln 2\) 熱量。室溫 300 K 時此值約為 \(2.87\times10^{-21}\) 焦耳，即 0.0179 電子伏特，遠小於今日晶片每步操作的實際耗能，所以它是原理邊界而非眼前的工程瓶頸。

Landauer (1961) showed that logically irreversible operations necessarily produce entropy. Erasure means mapping two possible logical states onto one, for example resetting a memory cell to 0 regardless of whether it previously held 0 or 1. That step discards one bit of information and reduces the information entropy of the system by \(k_B\ln 2\); to avoid violating the second law of thermodynamics, the entropy of the environment must increase by at least the same amount, which at temperature \(T\) means dissipating at least \(k_BT\ln 2\) of heat. At room temperature, 300 K, this is about \(2.87\times10^{-21}\) joules, or 0.0179 electronvolts, far below the actual energy cost per operation in modern chips, so it is a boundary of principle rather than an immediate engineering bottleneck.

$$Q_{\min}=k_BT\ln 2,\qquad k_B=1.380649\times10^{-23}\ {\rm J\,K^{-1}}$$

這個模型的力量在於它把「忘記」變成可量度的物理過程。只要你能在任何裝置中找到多對一的邏輯映射，你便能預言最低熱耗散，並追問實際裝置額外耗散在哪裡：是電阻發熱、充放電、控制電路，還是為了糾錯而擦除的綜合徵資訊。Bérut (2012) 與合作者以膠體粒子在雙阱勢中的位置編碼一比特，實驗量得擦除的平均耗散在慢速極限趨近蘭道爾界，證明這不是哲學口號，而是可在實驗室核對的賬目。反過來說，任何聲稱「免費擦除」的設計，必然在某處藏了未入賬的熵。

The power of this model is that it turns forgetting into a measurable physical process. Wherever you can find a many-to-one logical mapping in a device, you can predict a minimum heat dissipation and then ask where the extra dissipation of a real device goes: resistive heating, charging and discharging, control circuitry, or syndrome information erased during error correction. Bérut (2012) and collaborators encoded one bit in the position of a colloidal particle in a double-well potential and measured the average erasure dissipation approaching the Landauer bound in the slow limit, proving that this is not a philosophical slogan but an account that can be checked in the laboratory. Conversely, any design claiming free erasure must be hiding unaccounted entropy somewhere.

### 心智模型二：妖的賬本必須把資訊載體算進去

Maxwell (1871) 想像一個小妖守在隔板小門旁，只讓快分子往一邊走、慢分子往另一邊走，於是兩邊自發形成溫差，可以提取功，看似違反第二定律。這個思想實驗困擾物理學逾百年，關鍵不在妖是否聰明，而在系統邊界劃在哪裡。Szilard (1929) 把問題縮到單分子引擎，顯示一比特量度資訊恰好可以換取 \(k_BT\ln 2\) 的功；Bennett (1982) 則指出量度與回饋本身可以設計成可逆，真正的代價在於妖必須擦除記憶才能完成循環，擦除的蘭道爾代價恰好抵銷所提取的功。

Maxwell (1871) imagined a demon guarding a small door in a partition, letting fast molecules pass one way and slow molecules the other, so that a temperature difference forms spontaneously and work can be extracted, apparently violating the second law. This thought experiment troubled physics for over a century, and the key is not how clever the demon is but where the system boundary is drawn. Szilard (1929) reduced the problem to a single-molecule engine and showed that one bit of measurement information can be exchanged for exactly \(k_BT\ln 2\) of work; Bennett (1982) then pointed out that measurement and feedback can themselves be designed reversibly, and that the real cost is that the demon must erase its memory to complete the cycle, with the Landauer cost of erasure exactly cancelling the extracted work.

因此第二定律並未被推翻，而是被推廣：當資訊載體被納入系統，總熵仍然不減。這個模型教你面對任何「永動機式」的資訊主張時，先問三條問題：資訊存在哪裡、記憶如何重置、重置的熱排到哪裡。現代的資訊熱機實驗，例如 Toyabe (2010) 以回饋控制把量度資訊轉化為電功，正是沿著這條思路把妖從悖論變成可量度的能量轉換裝置，並驗證廣義第二定律中互資訊一項的定量角色。

The second law is therefore not overturned but generalised: once the information carrier is included in the system, total entropy still does not decrease. This model teaches you, when facing any perpetual-motion style claim about information, to ask three questions first: where is the information stored, how is the memory reset, and where does the heat of resetting go? Modern information heat-engine experiments, such as the feedback control of Toyabe (2010) converting measurement information into electrical work, follow exactly this line of thought, turning the demon from a paradox into a measurable energy-conversion device and verifying quantitatively the mutual-information term in the generalised second law.

```mermaid
flowchart TD
    A["Gas molecules 氣體分子"] --> B["Demon measures speed 妖量度速度"]
    B --> C["Memory records bits 記憶記錄比特"]
    C --> D["Sorting creates gradient 分選形成溫差"]
    D --> E["Work extracted 提取功"]
    E --> F{"Memory erased? 是否擦除記憶"}
    F -->|"Yes 是"| G["Landauer heat paid 付出蘭道爾熱"]
    F -->|"No 否"| H["Memory grows without bound 記憶無限增長"]
    G --> I["No net violation 不違反第二定律"]
```

### 心智模型三：熵是缺失的資訊，宏觀量是壓縮摘要

Shannon (1948) 定義的熵 \(H=-\sum_i p_i\log_2 p_i\) 與 Boltzmann 的熵 \(S=k_B\ln\Omega\) 形式相同，並非巧合。兩者都量度同一件事：在已知宏觀約束之下，微觀狀態還剩下多少不確定。Jaynes (1957) 以最大熵原理把統計力學重建為資訊推論：在只知道平均能量等約束時，最不偏倚的概率分布就是使熵最大的分布，由此導出玻爾茲曼分布與熱力學關係。溫度、壓強、化學勢這些宏觀量，可以理解為對天文數字般微觀資訊的壓縮摘要，摘要丟棄的細節正是熵所記錄的缺失資訊。

The entropy defined by Shannon (1948), \(H=-\sum_i p_i\log_2 p_i\), has the same form as Boltzmann entropy \(S=k_B\ln\Omega\), and this is no coincidence. Both measure the same thing: given the known macroscopic constraints, how much uncertainty remains about the microscopic state. Jaynes (1957) rebuilt statistical mechanics as information inference through the maximum entropy principle: when only constraints such as mean energy are known, the least biased probability distribution is the one maximising entropy, from which the Boltzmann distribution and thermodynamic relations follow. Macroscopic quantities such as temperature, pressure and chemical potential can be understood as compressed summaries of an astronomical amount of microscopic information, and the detail discarded by the summary is exactly the missing information recorded by entropy.

$$H(X)=-\sum_i p_i\log_2 p_i,\qquad S=-k_B\sum_i p_i\ln p_i,\qquad I(X;Y)=H(X)-H(X\mid Y)$$

這個模型也劃清了香農熵與熱力學熵的關係：前者以比特計、依賴概率模型，後者以焦耳每開爾文計、依賴物理微觀狀態的計數，兩者之間由 \(k_B\ln 2\) 換算，前提是概率分布確實對應物理狀態的佔據。把一比特資訊擦除之所以要付熱，正是因為資訊熵與熱力學熵在載體上是同一本賬的兩種貨幣。理解這一點，你便不會把「資訊」與「能量」對立起來，而會問每種操作在兩種貨幣之間如何兌換、匯率由哪個溫度決定。

This model also clarifies the relation between Shannon entropy and thermodynamic entropy: the former is counted in bits and depends on a probability model, the latter is counted in joules per kelvin and depends on counting physical microstates, and the two are converted by \(k_B\ln 2\) provided the probability distribution genuinely corresponds to occupation of physical states. Erasing one bit costs heat precisely because information entropy and thermodynamic entropy are two currencies of the same ledger kept on the carrier. Once this is understood, you stop opposing information to energy and instead ask how each operation exchanges between the two currencies, and which temperature sets the exchange rate.

### 心智模型四：量子資訊不可複製，卻可以糾纏

量子資訊與古典資訊的根本差別，在於量子態可以處於疊加、量度會擾動系統，而且未知量子態不可克隆，Wootters (1982) 與 Dieks (1982) 分別證明了這一點。糾纏使整體的資訊多於部分之和：一個雙量子比特純糾纏態整體完全確定，馮諾伊曼熵為零，但單獨看任何一邊都是完全混合的，熵為一比特。這種「資訊存在關聯之中、而非個體之中」的結構，是量子傳送、超密編碼與量子糾錯的共同根源，也是古典直覺最容易出錯的地方。

The fundamental difference between quantum and classical information is that quantum states can exist in superposition, measurement disturbs the system, and an unknown quantum state cannot be cloned, as Wootters (1982) and Dieks (1982) each proved. Entanglement makes the information of the whole exceed the sum of its parts: a pure entangled state of two qubits is completely definite as a whole, with zero von Neumann entropy, yet either side viewed alone is completely mixed, with one bit of entropy. This structure, in which information resides in correlations rather than in the individual parts, is the common root of quantum teleportation, superdense coding and quantum error correction, and it is exactly where classical intuition most easily goes wrong.

$$S(\rho)=-\operatorname{Tr}(\rho\ln\rho),\qquad \rho_A=\operatorname{Tr}_B\rho_{AB},\qquad S_A=-\operatorname{Tr}(\rho_A\ln\rho_A)$$

量子糾錯的巧妙之處，是繞過不可克隆而非違反它。Shor (1995) 證明可以把一個邏輯量子比特編碼進多個物理量子比特的糾纏態，只量度錯誤的綜合徵而不量度數據本身，於是既知道錯在哪裡，又不塌縮所保護的疊加。閾值定理進一步保證：只要物理誤差率低於某個閾值，邏輯誤差便可隨碼距增大而指數壓低，任意長的量子計算在原則上可行。資訊在這裡不是被複製備份，而是被分散到多體關聯中，任何局域噪聲都偷不走完整的它。

The ingenuity of quantum error correction is that it circumvents no-cloning rather than violating it. Shor (1995) showed that one logical qubit can be encoded into an entangled state of many physical qubits, measuring only the error syndrome and not the data itself, so that one learns where the error is without collapsing the protected superposition. The threshold theorem further guarantees that provided the physical error rate lies below a threshold, the logical error can be suppressed exponentially by increasing the code distance, making arbitrarily long quantum computation possible in principle. Information here is not backed up by copying; it is dispersed into many-body correlations so that no local noise can steal it whole.

```mermaid
mindmap
  root((Quantum Information 量子資訊))
    Entropy 熵
      Von Neumann entropy
      Entanglement entropy
      Mutual information
    Limits 限制
      No-cloning
      Holevo bound
      Measurement disturbance
    Protection 保護
      Error-correcting codes
      Threshold theorem
      Surface code
    Resources 資源
      Entanglement distillation
      Teleportation
      Superdense coding
```

### 心智模型五：引力給資訊設上限，邊界決定容量

Bekenstein (1973) 論證黑洞必須帶有正比於視界面積的熵，否則把物質丟進黑洞便能令宇宙總熵減少；Hawking (1975) 計算出黑洞輻射溫度，從而定出熵的精確係數：面積除以四倍普朗克面積。面積律的含義遠超黑洞本身：任一區域能容納的資訊有上限，而且上限由邊界面積而非體積決定，這正是 't Hooft (1993) 與 Susskind (1995) 提出的全息原理。場論按體積數自由度會遠遠超支，引力卻說賬本只有邊界那麼大。

Bekenstein (1973) argued that a black hole must carry entropy proportional to its horizon area, otherwise dropping matter into it could decrease the total entropy of the universe; Hawking (1975) computed the black hole radiation temperature and thereby fixed the exact coefficient of the entropy: area divided by four times the Planck area. The area law means far more than black holes themselves: the information any region can contain has an upper bound, and that bound is set by boundary area rather than volume, which is exactly the holographic principle proposed by 't Hooft (1993) and Susskind (1995). Counting field-theory degrees of freedom by volume would vastly overspend, while gravity insists the ledger is only as large as its boundary.

$$S_{\rm BH}=k_B\frac{A}{4\ell_P^2},\qquad \ell_P=\sqrt{\frac{\hbar G}{c^3}}\approx1.616\times10^{-35}\ {\rm m},\qquad T_H=\frac{\hbar c^3}{8\pi GMk_B}$$

AdS/CFT 對偶為全息原理提供了具體實現：一個引力理論與其邊界上的共形場論精確等價，體內的資訊完整編碼在邊界上。Ryu (2006) 與 Takayanagi (2006) 的公式把邊界區域的糾纏熵等同於體內極小曲面的面積，顯示幾何本身可以由糾纏結構讀出。這個模型因此是全課的制高點：它把資訊、熵、糾纏與時空幾何放進同一條等式，也使黑洞資訊悖論成為檢驗量子引力理論的試金石，任何候選理論都必須在這本賬上結清。

The AdS/CFT duality gives the holographic principle a concrete realisation: a gravitational theory is exactly equivalent to a conformal field theory on its boundary, with bulk information completely encoded on that boundary. The formula of Ryu (2006) and Takayanagi (2006) equates the entanglement entropy of a boundary region with the area of a minimal surface in the bulk, showing that geometry itself can be read off from entanglement structure. This model is therefore the high ground of the whole course: it places information, entropy, entanglement and spacetime geometry in a single equation, and it makes the black hole information paradox a touchstone for theories of quantum gravity, since any candidate theory must settle this ledger.

---

## 2. 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：資訊是基本的還是衍生的？

基本論的最強論點是，資訊在多個彼此獨立的領域都表現得像原初概念：擦除的熱代價不依賴載體細節，黑洞熵只數面積不數物質種類，量子糾錯與時空幾何在全息對偶中互相翻譯。若資訊只是衍生描述，這些普適性便難以解釋。衍生論的最強論點則是，資訊永遠需要物理載體與編碼約定，香農熵依賴你選擇的概率模型與粗粒化方式，脫離載體談「資訊本身」容易犯範疇錯誤，把賬目誤認為實物。

The strongest argument for information being fundamental is that it behaves like a primitive concept in several independent domains: the heat cost of erasure does not depend on carrier details, black hole entropy counts area rather than kinds of matter, and quantum error correction and spacetime geometry translate into each other in holographic duality. If information were merely a derived description, these universalities would be hard to explain. The strongest argument for the derived view is that information always requires a physical carrier and an encoding convention, Shannon entropy depends on your chosen probability model and coarse-graining, and talking about information itself apart from carriers risks a category error, mistaking the ledger for the goods.

目前的操作層面共識是：資訊處理受物理定律約束，這一點已有實驗支持；本體論層面則未決。對學生而言，重要的不是急於站隊，而是分清哪句主張可以檢驗。說「擦除一比特至少耗散 \(k_BT\ln 2\)」可以檢驗，說「宇宙本質上是資訊」則需要先定義何謂本質、何種觀測能推翻它。能把綱領性口號翻譯成可檢驗命題，正是這場分歧訓練出的核心能力。

The current operational consensus is that information processing is constrained by physical law, and this is experimentally supported; the ontological question remains open. For a student, what matters is not rushing to take sides but distinguishing which claims can be tested. Saying that erasing one bit dissipates at least \(k_BT\ln 2\) is testable, whereas saying the universe is fundamentally information first requires defining what fundamental means and which observation could refute it. Translating programmatic slogans into testable propositions is the core skill this disagreement trains.

### 根本分歧二：「萬物源於比特」還是「萬物源於量子比特」？

Wheeler (1990) 提出「it from bit」，主張物理實在源於二元選擇與觀測者的提問，每個物理量最終都追溯到是與否的答案。量子版本則反駁：基本單位不應是古典比特而是量子比特，因為疊加與糾纏比二元選擇更基本，古典比特只是退相干後的近似，時空本身或由糾纏網絡湧現。兩種說法都帶有綱領色彩，差別在於量子版本能連接到具體模型，例如張量網絡如何以糾纏結構重建幾何。

Wheeler (1990) proposed it from bit, arguing that physical reality arises from binary choices and the questions observers ask, with every physical quantity ultimately tracing back to yes-or-no answers. The quantum version replies that the basic unit should not be the classical bit but the qubit, because superposition and entanglement are more fundamental than binary choice, the classical bit is merely an approximation after decoherence, and spacetime itself may emerge from entanglement networks. Both slogans are programmatic, but the quantum version connects to concrete models, such as how tensor networks reconstruct geometry from entanglement structure.

裁決這場分歧的方法，不是比較口號的感染力，而是看哪個綱領能產出新的定量預言。全息糾纏熵公式、島嶼公式重現佩奇曲線，都是量子資訊語言在引力問題中給出可核對計算的例子；相對地，純粹的比特綱領至今較少產出同等精確的結果。但這不證明量子比特是終極實在，只證明它目前是更有生產力的研究語言。保持這種「以產出論綱領」的態度，可以避免把物理學變成形而上學投票。

The way to adjudicate this disagreement is not to compare the rhetorical appeal of slogans but to see which programme produces new quantitative predictions. The holographic entanglement entropy formula and the island formula reproducing the Page curve are examples of quantum-information language delivering checkable calculations in gravitational problems; the purely classical bit programme has so far produced fewer results of comparable precision. That does not prove the qubit is ultimate reality, only that it is currently the more productive research language. Keeping this attitude of judging programmes by output prevents physics from turning into a metaphysical vote.

### 根本分歧三：全息原理是字面真理還是有效類比？

字面論的最強論點是，在 AdS/CFT 中邊界場論與體引力理論是精確對偶而非比喻：同一個物理系統有兩種完整描述，面積律與糾纏熵公式給出定量預言並通過多重一致性檢驗。在這個框架內，全息是定理級的結構。謹慎論的最強論點是，我們的宇宙近似 de Sitter 空間而非 anti-de Sitter 空間，dS 全息至今沒有同等成熟、被廣泛接受的對偶理論，把 AdS 中的結論直接推廣到真實宇宙，證據鏈並不完整。

The strongest argument for the literal view is that in AdS/CFT the boundary field theory and the bulk gravitational theory are exactly dual rather than metaphorically related: one physical system admits two complete descriptions, and the area law and entanglement entropy formulas give quantitative predictions that pass multiple consistency checks. Within that framework holography is a theorem-level structure. The strongest argument for caution is that our universe is approximately de Sitter rather than anti-de Sitter space, dS holography still lacks an equally mature and widely accepted dual theory, and extending AdS conclusions directly to the real universe leaves the chain of evidence incomplete.

現況因此是分層的：在 AdS 框架內全息是字面真理，對真實宇宙則是活躍的研究問題。學生應學會標明每條全息主張的適用域：它是在哪種漸近結構、哪種能量條件、哪個近似層級下證明的。資訊悖論的近年進展，例如 Penington (2020) 以島嶼處方計算輻射熵，正是在可控模型中逐步擴大全息賬目的適用範圍，而不是一舉宣佈問題終結。這種分層表述，是成熟物理論證的標誌。

The current situation is therefore layered: within the AdS framework holography is literally true, while for the real universe it is an active research question. Students should learn to state the domain of validity of every holographic claim: under which asymptotic structure, which energy conditions, and at which level of approximation it was proved. Recent progress on the information paradox, such as the island prescription of Penington (2020) for computing radiation entropy, expands the reach of the holographic ledger step by step in controlled models rather than declaring the problem closed at a stroke. Such layered statement is the mark of mature physical argument.

---

## 3. 十條深度問題 Ten Deep Questions

1. 深度問題一：由麥克斯韋妖與西拉德引擎推導蘭道爾代價，並指出熵在哪一步產生。Deep question one: derive the Landauer cost from Maxwell's demon and the Szilard engine, identifying exactly where entropy is produced.
2. 深度問題二：為何黑洞熵正比於面積而非體積，這對區域資訊容量有何含義？Deep question two: why is black hole entropy proportional to area rather than volume, and what does this imply for the information capacity of a region?
3. 深度問題三：黑洞資訊悖論為何重要，佩奇曲線如何判別不同的解法？Deep question three: why does the black hole information paradox matter, and how does the Page curve discriminate between proposed resolutions?
4. 深度問題四：給定雙量子比特糾纏態，計算糾纏熵並解釋整體與部分的熵關係。Deep question four: given a two-qubit entangled state, compute its entanglement entropy and explain the entropy relation between whole and parts.
5. 深度問題五：為何可逆計算原則上沒有能量下限，實際工程障礙又是甚麼？Deep question five: why does reversible computing have no energy lower bound in principle, and what are the practical engineering obstacles?
6. 深度問題六：為何柯爾莫哥洛夫複雜度在一般情況下不可計算？Deep question six: why is Kolmogorov complexity uncomputable in general?
7. 深度問題七：由香農定理推導並應用通道容量公式，討論功率與頻寬的互換。Deep question seven: derive and apply the Shannon channel capacity formula, discussing the trade-off between power and bandwidth.
8. 深度問題八：量子糾錯為何需要多個物理量子比特來編碼一個邏輯量子比特？Deep question eight: why does quantum error correction need many physical qubits to encode one logical qubit?
9. 深度問題九：香農熵與馮諾伊曼熵的關係與差別是甚麼，量度基底扮演甚麼角色？Deep question nine: what is the relation and difference between Shannon entropy and von Neumann entropy, and what role does the measurement basis play?
10. 深度問題十：由漲落定理推導賈辛斯基等式，並說明單分子實驗如何驗證它。Deep question ten: derive the Jarzynski equality from a fluctuation theorem and explain how single-molecule experiments verify it.

每條深度問題都要求三層答案：先給出公式與推導，再給出數量級驗算，最後指出假設與適用邊界。只背公式而不能驗算，考試中會在單位與數量級上失分；只能驗算而說不清假設，面對變體問題便會套錯模型。建議你先遮住後文的詳解，限時寫出自己的三層答案，再對照檢查遺漏了哪一層。資訊物理的題目往往計算不難，難在劃清系統邊界與賬目歸屬，這正是反覆練習的價值所在。

Each deep question demands a three-layer answer: first the formula and its derivation, then an order-of-magnitude numerical check, and finally the assumptions and domain of validity. Memorising formulas without numerical checks loses marks on units and magnitudes, while computing without stating assumptions leads to applying the wrong model to variant problems. Cover the solutions later in this file, write your own three-layer answer under time pressure, and then compare to see which layer you omitted. Problems in information physics are often computationally easy; the difficulty lies in drawing the system boundary and assigning the ledger entries correctly, which is exactly what repeated practice trains.

---

## 4. 五個 Deep Dive Five Deep Dives

### Deep Dive 1：蘭道爾原理與麥克斯韋妖的完整結算

西拉德引擎把妖的問題壓縮到最小：盒中只有一個分子，插入隔板後分子在左或右，妖量度它在哪一邊，得到一比特資訊，然後把隔板當活塞，讓分子等溫膨脹到整個盒子，提取功 \(W=k_BT\ln 2\)。循環看似免費把熱變成功，漏洞在於妖的記憶此時記錄了分子原來的位置，記憶格處於與分子相關的狀態；要讓引擎回到起點重複運作，必須擦除這比特記憶，擦除至少耗散 \(k_BT\ln 2\) 熱量。淨功因此不為正，第二定律得救，而熵的產生精確定位在擦除一步。

The Szilard engine compresses the demon problem to its minimum: a box contains a single molecule, a partition is inserted so the molecule is on the left or the right, the demon measures which side it is on and gains one bit of information, then uses the partition as a piston and lets the molecule expand isothermally to fill the box, extracting work \(W=k_BT\ln 2\). The cycle seems to convert heat into work for free, but the loophole is that the demon's memory now records where the molecule was, so the memory cell is correlated with the molecule; to return the engine to its starting point and repeat, that bit must be erased, dissipating at least \(k_BT\ln 2\) of heat. Net work is therefore not positive, the second law is saved, and entropy production is located precisely at the erasure step.

Bennett (1982) 的進一步貢獻，是證明量度本身不必耗散：把空白記憶格與被量度系統做可逆的受控操作，可以在不產生熵的情況下建立關聯，代價集中於最終的擦除。這一點改變了計算的物理圖像：耗散不是計算的必然伴隨物，而是丟棄資訊的代價。實驗方面，Bérut (2012) 等人以光阱中的膠體粒子實現雙阱一比特記憶，量得擦除耗散隨操作變慢而趨近蘭道爾界；後續的資訊熱機實驗則從另一方向驗證，量度資訊確實能按廣義第二定律預言的數量轉化為功。

The further contribution of Bennett (1982) was to prove that measurement itself need not dissipate: a reversible controlled operation between a blank memory cell and the measured system can establish correlation without producing entropy, with the cost concentrated in the final erasure. This changed the physical picture of computation: dissipation is not an inevitable companion of computing but the price of discarding information. Experimentally, Bérut (2012) and collaborators realised a double-well one-bit memory with a colloidal particle in an optical trap and measured erasure dissipation approaching the Landauer bound as the operation slowed; later information heat-engine experiments verified from the other direction that measurement information really can be converted into work in the amount predicted by the generalised second law.

$$W_{\rm ext}\le k_BT\,I,\qquad \langle W\rangle\ge \Delta F-k_BT I$$

```mermaid
sequenceDiagram
    participant M as Molecule 分子
    participant D as Demon memory 妖的記憶
    participant E as Environment 環境
    M->>D: Measurement 量度位置
    D->>M: Feedback expansion 回饋膨脹做功
    D->>E: Erasure heat 擦除耗散熱量
    Note over D,E: Cost at least kT ln2 代價至少 kT ln2
```

### Deep Dive 2：黑洞資訊、面積律與佩奇曲線

先做數量級：太陽質量黑洞的史瓦西半徑約 2.95 公里，視界面積約 \(1.09\times10^8\) 平方米；普朗克面積 \(\ell_P^2\) 約 \(2.61\times10^{-70}\) 平方米，於是 \(S/k_B=A/(4\ell_P^2)\) 約為 \(1.0\times10^{77}\)，換算成比特約 \(1.5\times10^{77}\) 比特。這個數字大得驚人，卻遠小於按體積以場論模式計數會得到的自由度，顯示引力對資訊容量的限制極為嚴格。與此同時，太陽質量黑洞的霍金溫度只有約 \(6\times10^{-8}\) 開爾文，遠低於宇宙微波背景溫度，所以它目前吸收的輻射比發出的還多，蒸發是極遙遠未來的事。

Start with magnitudes: a solar-mass black hole has a Schwarzschild radius of about 2.95 kilometres and a horizon area of about \(1.09\times10^8\) square metres; the Planck area \(\ell_P^2\) is about \(2.61\times10^{-70}\) square metres, so \(S/k_B=A/(4\ell_P^2)\) is about \(1.0\times10^{77}\), or roughly \(1.5\times10^{77}\) bits. This number is enormous, yet far smaller than the degrees of freedom obtained by counting field-theory modes by volume, showing how severely gravity restricts information capacity. At the same time, the Hawking temperature of a solar-mass black hole is only about \(6\times10^{-8}\) kelvin, far below the cosmic microwave background temperature, so it currently absorbs more radiation than it emits and evaporation belongs to the extremely distant future.

悖論的結構是三方衝突：廣義相對論給出視界的因果結構，落入的資訊似乎無法逃出；半經典計算給出近熱性的霍金輻射，熱輻射不攜帶細節資訊；量子力學要求演化么正，純態不能變成混合態。三者至多兩者能原封不動地成立。Page (1993) 指出判別標準：若蒸發是么正的，輻射的糾纏熵必須先隨蒸發上升，在佩奇時間後轉而下降，最終回到零，這就是佩奇曲線。近年島嶼公式與蟲洞鞍點的計算，在可控的半經典模型中重現了這條曲線，顯示半經典引力本身已內含資訊釋出的機制，但完整量子引力的微觀解釋仍是開放問題。

The paradox is a three-way conflict: general relativity gives the causal structure of the horizon, so infalling information seems unable to escape; semiclassical calculation gives near-thermal Hawking radiation, and thermal radiation carries no detailed information; quantum mechanics requires unitary evolution, so a pure state cannot become a mixed state. At most two of the three can survive unchanged. Page (1993) identified the discriminating criterion: if evaporation is unitary, the entanglement entropy of the radiation must first rise as evaporation proceeds, then turn and fall after the Page time, finally returning to zero, which is the Page curve. Recent calculations using the island formula and wormhole saddles have reproduced this curve in controlled semiclassical models, showing that semiclassical gravity itself contains a mechanism for information release, although the full microscopic explanation in quantum gravity remains open.

```mermaid
flowchart TD
    A["Matter falls in 物質落入"] --> B["Black hole mass M 黑洞質量"]
    B --> C["Hawking radiation 霍金輻射"]
    C --> D["Radiation entropy rises 輻射熵上升"]
    D --> E{"Page time reached 到達佩奇時間"}
    E -->|"Unitary 么正"| F["Entropy falls 資訊釋出"]
    E -->|"Thermal only 純熱性"| G["Entropy stays high 資訊遺失"]
    F --> H["Pure final state 最終純態"]
```

### Deep Dive 3：量子熵、糾纏與退相干

貝爾態 \(|\Phi^+\rangle=(|00\rangle+|11\rangle)/\sqrt{2}\) 是理解量子熵的最小例子。整體是純態，馮諾伊曼熵為零，表示對整體沒有缺失資訊；但對第二個量子比特取偏跡後，第一個量子比特的約化態是 \(\rho_A=I/2\)，熵為 \(\ln 2\)，即一比特。整體比部分更確定，這在古典概率中不可能：古典系統中整體的不確定度不會小於部分的。這個反直覺的熵關係正是糾纏的指紋，也解釋了為何量子資訊的賬目必須以密度矩陣而非概率向量來記。

The Bell state \(|\Phi^+\rangle=(|00\rangle+|11\rangle)/\sqrt{2}\) is the smallest example for understanding quantum entropy. The whole is a pure state with zero von Neumann entropy, meaning no information about the whole is missing; but after tracing out the second qubit, the reduced state of the first is \(\rho_A=I/2\) with entropy \(\ln 2\), that is, one bit. The whole is more definite than its parts, which is impossible in classical probability, where the uncertainty of the whole cannot be less than that of a part. This counterintuitive entropy relation is the fingerprint of entanglement, and it explains why quantum information accounts must be kept with density matrices rather than probability vectors.

退相干則說明古典世界如何從量子賬目中浮現：系統與環境糾纏後，相位資訊流入環境的巨大自由度，局域觀測者只能看到對角化的混合態，干涉條紋消失。資訊並未被摧毀，而是被分散到難以追蹤的關聯中，這與擦除時資訊轉入環境熱熵是同一主題的變奏。互資訊、相對熵與糾纏度量共同構成量子資訊的熵工具箱，選擇哪個量度取決於你問的是可傳輸的古典資訊、可蒸餾的糾纏，還是兩個狀態的可區分性。

Decoherence explains how the classical world emerges from the quantum ledger: after the system entangles with its environment, phase information flows into the environment's vast degrees of freedom, local observers see only a diagonal mixed state, and interference fringes disappear. Information is not destroyed but dispersed into correlations that are practically untrackable, a variation on the same theme as information passing into environmental thermal entropy during erasure. Mutual information, relative entropy and entanglement measures together form the entropy toolbox of quantum information, and which measure to choose depends on whether you are asking about transmissible classical information, distillable entanglement, or the distinguishability of two states.

$$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt{2}},\qquad \rho_A=\frac{I}{2},\qquad S_A=\ln 2$$

### Deep Dive 4：通道容量、噪聲與霍列沃界

Shannon (1948) 的通道編碼定理是資訊論的基石：只要傳輸速率低於通道容量 \(C\)，就存在編碼使誤差概率任意小；速率高於 \(C\)，則任何編碼都無法可靠傳輸。對加性高斯白噪聲通道，容量公式為 \(C=B\log_2(1+S/N)\)，其中 \(B\) 是頻寬、\(S/N\) 是訊噪比。驗算一例：頻寬 1 兆赫、訊噪比 15（約 11.8 分貝）時，\(C=10^6\times\log_2 16=4\) 兆比特每秒。若訊噪比降到 3，容量降為 2 兆比特每秒，顯示容量對訊噪比只有對數依賴，提高功率的回報迅速遞減。

The channel coding theorem of Shannon (1948) is the cornerstone of information theory: provided the transmission rate is below the channel capacity \(C\), codes exist making the error probability arbitrarily small; above \(C\), no code can transmit reliably. For the additive white Gaussian noise channel the capacity is \(C=B\log_2(1+S/N)\), where \(B\) is bandwidth and \(S/N\) is the signal-to-noise ratio. Check an example: with bandwidth 1 megahertz and signal-to-noise ratio 15, about 11.8 decibels, \(C=10^6\times\log_2 16=4\) megabits per second. If the signal-to-noise ratio falls to 3, capacity falls to 2 megabits per second, showing that capacity depends only logarithmically on signal-to-noise ratio and returns on increased power diminish rapidly.

$$C=B\log_2\left(1+\frac{S}{N}\right),\qquad \chi=S(\bar\rho)-\sum_i p_i S(\rho_i),\qquad I_{\rm acc}\le\chi$$

量子通道的對應上限是 Holevo (1973) 證明的霍列沃界：以量子態編碼古典資訊時，可提取的互資訊不超過霍列沃量 \(\chi\)，其推論是 \(n\) 個量子比特在沒有預先共享糾纏時至多傳遞 \(n\) 比特古典資訊。超密編碼看似突破此界，用一量子比特傳兩比特，但它消耗了預先共享的一對糾纏態，總賬目仍然平衡。這個對比教訓深刻：量子資源的價值必須連同它消耗的糾纏一起入賬，單看傳輸的那一比特會得出錯誤的「免費午餐」結論。

The corresponding limit for quantum channels is the Holevo bound proved by Holevo (1973): when classical information is encoded in quantum states, the accessible mutual information cannot exceed the Holevo quantity \(\chi\), whose corollary is that \(n\) qubits can transmit at most \(n\) bits of classical information without pre-shared entanglement. Superdense coding appears to break this bound by sending two bits with one qubit, but it consumes a pre-shared entangled pair, so the total ledger still balances. The lesson of this contrast is deep: the value of a quantum resource must be accounted together with the entanglement it consumes, and looking only at the transmitted qubit yields a false free-lunch conclusion.

```mermaid
flowchart LR
    A["Source 信源"] --> B["Encoder 編碼器"]
    B --> C["Noisy channel 噪聲通道"]
    C --> D["Decoder 解碼器"]
    D --> E["Receiver 接收者"]
    C -.-> F["Capacity limit C 容量上限"]
    F -.-> D
```

### Deep Dive 5：資訊熱力學與漲落定理

在宏觀系統中第二定律幾乎絕對成立，但在單分子與奈米尺度，熱與功的漲落與平均值同量級，熵偶爾真的會減少，妖的領地正是這個漲落世界。Jarzynski (1997) 發現一條精確等式，把任意快速非平衡過程中功的指數平均與平衡自由能差連起來；Crooks (1999) 的漲落定理更給出正向與反向功分布的完整比值。這些結果不是第二定律的例外，而是它的精細化：對指數平均取對數並用 Jensen 不等式，熟悉的 \(\langle W\rangle\ge\Delta F\) 立即重現。

In macroscopic systems the second law holds almost absolutely, but at single-molecule and nanometre scales fluctuations of heat and work are comparable to their means, entropy occasionally really does decrease, and the demon's territory is exactly this fluctuating world. Jarzynski (1997) discovered an exact equality connecting the exponential average of work in an arbitrarily fast nonequilibrium process to the equilibrium free-energy difference; the fluctuation theorem of Crooks (1999) gives the full ratio of forward and reverse work distributions. These results are not exceptions to the second law but its refinement: taking the logarithm of the exponential average and applying Jensen's inequality immediately recovers the familiar \(\langle W\rangle\ge\Delta F\).

$$\left\langle e^{-W/(k_BT)}\right\rangle=e^{-\Delta F/(k_BT)},\qquad \frac{P_F(W)}{P_R(-W)}=e^{(W-\Delta F)/(k_BT)}$$

實驗上，光鑷拉伸單個 RNA 或 DNA 分子、重複量度功的分布，已能由非平衡數據回收平衡自由能差，這條等式現已成為單分子生物物理的常規工具。隨機熱力學把這套語言推廣到單條軌跡：每條軌跡有自己的熱、功與熵產生，漲落定理約束它們的概率。回饋控制再進一步，把量度所得的互資訊寫進廣義第二定律，資訊正式成為與熱、功同列的熱力學資源，妖的故事在一百五十年後以定量科學的形式落幕，又以新問題的形式重新開始。

Experimentally, stretching a single RNA or DNA molecule with optical tweezers and repeatedly measuring the work distribution now recovers equilibrium free-energy differences from nonequilibrium data, and this equality has become a routine tool of single-molecule biophysics. Stochastic thermodynamics extends this language to individual trajectories: each trajectory has its own heat, work and entropy production, and fluctuation theorems constrain their probabilities. Feedback control goes one step further, writing the mutual information gained by measurement into the generalised second law, so information formally becomes a thermodynamic resource alongside heat and work. The demon's story closes after a hundred and fifty years in the form of quantitative science, and reopens in the form of new questions.

```mermaid
stateDiagram-v2
    [*] --> EquilibriumA
    EquilibriumA --> DrivenForward: protocol changes
    DrivenForward --> EquilibriumB: relaxation
    EquilibriumB --> DrivenReverse: reverse protocol
    DrivenReverse --> EquilibriumA: relaxation
```

---

## 5. 十條編號詳解 Ten Numbered Solutions

### 詳解 1：蘭道爾代價的推導與定位

擦除把兩種等概率邏輯狀態映射到一種，資訊熵減少一比特，即系統熵減少 \(k_B\ln 2\)。第二定律要求環境熵增至少補償這一減少，等溫條件下以熱耗散實現，於是 \(Q\ge k_BT\ln 2\)。代入 300 K 得 \(1.381\times10^{-23}\times300\times0.693\approx2.87\times10^{-21}\) 焦耳。熵產生定位在擦除一步，量度與回饋膨脹都可設計為可逆，這正是 Bennett (1982) 結算妖的賬本的要點，也是答題時必須明說的定位，否則推導只是公式默寫。

Erasure maps two equally probable logical states onto one, reducing information entropy by one bit, that is, reducing the system entropy by \(k_B\ln 2\). The second law requires the environmental entropy increase to at least compensate this decrease, realised isothermally as heat dissipation, giving \(Q\ge k_BT\ln 2\). Substituting 300 K yields \(1.381\times10^{-23}\times300\times0.693\approx2.87\times10^{-21}\) joules. Entropy production is located at the erasure step, while measurement and feedback expansion can both be designed reversibly, which is the crux of how Bennett (1982) settled the demon's ledger and the localisation that must be stated explicitly in an answer, otherwise the derivation is mere formula recitation.

### 詳解 2：面積律的論證與含義

若黑洞熵正比於體積，我們可以把高熵物質丟進黑洞、令其在視界內消失，從而令宇宙總熵任意減少，違反廣義第二定律。Bekenstein (1973) 由此論證黑洞熵必須由視界面積給出，Hawking (1975) 以輻射溫度定出係數四分之一。含義是區域的最大資訊量由邊界面積以普朗克單位計量，遠小於場論按體積計數的自由度，暗示量子引力的自由度結構與普通場論根本不同，全息原理正是把這一暗示提升為綱領。

If black hole entropy were proportional to volume, we could throw high-entropy matter into a black hole, let it disappear behind the horizon, and thereby decrease the total entropy of the universe arbitrarily, violating the generalised second law. Bekenstein (1973) argued from this that black hole entropy must be given by horizon area, and Hawking (1975) fixed the coefficient at one quarter using the radiation temperature. The implication is that the maximum information in a region is measured by its boundary area in Planck units, far less than the degrees of freedom counted by volume in field theory, suggesting that the degree-of-freedom structure of quantum gravity differs fundamentally from ordinary field theory, and the holographic principle elevates exactly this suggestion into a programme.

### 詳解 3：資訊悖論的重要性與佩奇判據

悖論的重要性在於它同時觸及三根支柱：廣義相對論的視界因果結構、量子力學的么正性、半經典輻射的熱性，至多兩者能原封不動成立，所以它不是枝節問題而是理論一致性的試金石。佩奇曲線提供判別標準：任何聲稱解決悖論的方案，都必須算出輻射熵先升後降並最終歸零的曲線，否則只是把資訊藏進了未交代的地方。島嶼公式在可控模型中給出這條曲線，是近年最實質的進展，但把它推廣為完整量子引力的微觀圖像仍未完成，答題時應分清已證明的與仍屬猜想的。

The paradox matters because it touches three pillars at once: the horizon causal structure of general relativity, the unitarity of quantum mechanics, and the thermality of semiclassical radiation, of which at most two can survive unchanged, so it is not a side issue but a touchstone of theoretical consistency. The Page curve provides the discriminating criterion: any claimed resolution must compute a radiation entropy that first rises, then falls, and finally returns to zero, otherwise it has merely hidden the information somewhere unaccounted. The island formula delivers this curve in controlled models and is the most substantial recent progress, but extending it into a complete microscopic picture of quantum gravity is unfinished, and an answer should separate what is proved from what remains conjecture.

### 詳解 4：糾纏熵的計算

貝爾態的密度矩陣對第二個量子比特取偏跡，得到約化態 \(\rho_A=\mathrm{diag}(1/2,1/2)\)，於是 \(S_A=-\tfrac12\ln\tfrac12-\tfrac12\ln\tfrac12=\ln 2\)，以比特計為一。意義在於單獨看子系統 A 完全隨機，但 A 與 B 的量度結果完全相關，資訊儲存在關聯而非個體之中。作為對照，乘積態的約化態是純態，糾纏熵為零；部分糾纏態的熵介乎兩者之間，隨糾纏程度單調變化，所以糾纏熵是純雙體態糾纏量的合格度量。

Tracing the Bell-state density matrix over the second qubit gives the reduced state \(\rho_A=\mathrm{diag}(1/2,1/2)\), so \(S_A=-\tfrac12\ln\tfrac12-\tfrac12\ln\tfrac12=\ln 2\), one bit when counted in bits. The meaning is that subsystem A alone looks completely random, yet measurement outcomes on A and B are perfectly correlated, with information stored in the correlations rather than in the individuals. By contrast, the reduced state of a product state is pure with zero entanglement entropy, and partially entangled states have entropy between these extremes varying monotonically with the degree of entanglement, which is why entanglement entropy is a valid measure of entanglement for pure bipartite states.

### 詳解 5：可逆計算為何無下限、又為何不免費

邏輯可逆門例如 Toffoli 門是輸入到輸出的一對一映射，不丟棄資訊，因此不觸發蘭道爾代價；Bennett (1973) 證明任何計算都可以嵌入可逆計算，額外成本是時間與記憶體而非必然的熱耗散。實際障礙有三：噪聲與誤差校正終究要擦除綜合徵資訊，控制電路與時鐘分發本身耗散能量，速度與可靠度之間存在取捨，操作越慢越接近可逆極限卻越不實用。結論是原則下限為零不等於工程上免費，答題時把「原則」與「實際」分開陳述才算完整。

Logically reversible gates such as the Toffoli gate are one-to-one mappings from inputs to outputs and discard no information, so they do not trigger the Landauer cost; Bennett (1973) proved that any computation can be embedded in reversible computation, with extra cost in time and memory rather than inevitable heat dissipation. There are three practical obstacles: noise and error correction ultimately require erasing syndrome information, control circuitry and clock distribution dissipate energy themselves, and there is a trade-off between speed and reliability, since slower operation approaches the reversible limit but becomes less useful. The conclusion is that a zero bound in principle does not mean free in engineering, and a complete answer states the principle and the practice separately.

### 詳解 6：柯爾莫哥洛夫複雜度為何不可計算

Kolmogorov (1965) 定義字串 \(x\) 的複雜度 \(K(x)\) 為能在通用計算機上輸出 \(x\) 的最短程式長度，它把「隨機」定義為「不可壓縮」。若 \(K\) 可計算，便可寫一個程式搜尋並輸出第一個複雜度大於 \(n\) 的字串，而這個程式本身只需約 \(\log_2 n\) 比特來描述 \(n\)，當 \(n\) 夠大時程式長度小於 \(n\)，與它輸出的字串複雜度大於 \(n\) 矛盾，這是 Berry 悖論的形式化。因此 \(K\) 一般不可計算，我們只能給出上界：任何具體的壓縮程式都證明 \(K(x)\) 不超過其長度，卻永遠不能證明已找到最短者。

Kolmogorov (1965) defined the complexity \(K(x)\) of a string \(x\) as the length of the shortest programme that outputs \(x\) on a universal computer, defining randomness as incompressibility. If \(K\) were computable, one could write a programme that searches for and outputs the first string whose complexity exceeds \(n\), yet that programme itself needs only about \(\log_2 n\) bits to describe \(n\), so for large \(n\) the programme is shorter than \(n\), contradicting the claim that its output has complexity greater than \(n\); this is a formalisation of the Berry paradox. Hence \(K\) is uncomputable in general, and we can only give upper bounds: any concrete compression programme proves \(K(x)\) does not exceed its length, but we can never prove the shortest has been found.

### 詳解 7：通道容量的應用與功率頻寬互換

沿用 Deep Dive 4 的驗算：頻寬 1 兆赫、訊噪比 15 時容量為 4 兆比特每秒；訊噪比降至 3 時容量為 2 兆比特每秒。若總功率固定而頻寬不斷加大，噪聲功率隨頻寬增長，容量趨於上限 \((S/N_0)\log_2 e\)，其中 \(N_0\) 是噪聲功率譜密度，顯示功率與頻寬可以互換但有極限，頻寬再大也不能突破功率決定的天花板。反過來在頻寬受限時，提高功率只有對數回報，這解釋了為何現代通訊系統寧可擴展頻寬與多天線，也不無止境地提高發射功率。

Continuing the check from Deep Dive 4: with bandwidth 1 megahertz and signal-to-noise ratio 15 the capacity is 4 megabits per second, and with signal-to-noise ratio 3 it is 2 megabits per second. If total power is fixed while bandwidth grows without bound, noise power grows with bandwidth and capacity approaches the limit \((S/N_0)\log_2 e\), where \(N_0\) is the noise power spectral density, showing that power and bandwidth can be traded but only up to a limit, beyond which no amount of bandwidth breaks the ceiling set by power. Conversely, when bandwidth is the constraint, increasing power yields only logarithmic returns, which explains why modern communication systems prefer expanding bandwidth and multiple antennas over endlessly raising transmit power.

### 詳解 8：量子糾錯為何需要多個物理量子比特

不可克隆定理禁止把未知量子態複製成備份，量度又會塌縮疊加，古典糾錯的兩大工具在量子世界同時失效。解法是把一個邏輯量子比特編碼進多個物理量子比特的糾纏態，只量度錯誤綜合徵而不量度數據本身，於是知道錯的種類與位置卻不讀取被保護的資訊。五量子比特碼是能糾正任意單量子比特錯誤的最小完美碼，表面碼則以二維晶格與約百分之一量級的閾值（依噪聲模型而異）換取實驗可行性。閾值定理保證物理誤差率低於閾值時，邏輯誤差可隨碼距指數壓低，代價是物理量子比特數目隨之增長。

The no-cloning theorem forbids copying an unknown quantum state as a backup, and measurement collapses superposition, so the two main tools of classical error correction fail simultaneously in the quantum world. The solution is to encode one logical qubit into an entangled state of many physical qubits and measure only the error syndrome, not the data itself, thereby learning the type and location of errors without reading the protected information. The five-qubit code is the smallest perfect code correcting any single-qubit error, while the surface code trades a two-dimensional lattice and a threshold of order one percent, depending on the noise model, for experimental feasibility. The threshold theorem guarantees that when the physical error rate is below threshold, logical error can be suppressed exponentially with code distance, at the price of a growing number of physical qubits.

### 詳解 9：香農熵與馮諾伊曼熵的關係

當密度矩陣是對角的、即沒有相干疊加時，馮諾伊曼熵化為本徵值分布的香農熵，兩者完全一致。一般量子態的馮諾伊曼熵不大於在任一基底量度所得結果分布的香農熵，等號在量度基底恰為本徵基底時成立，因為量度丟棄了相位資訊、增加了不確定度。差別的根源是量子相干性攜帶額外資訊，而量度基底的選擇決定你能提取其中多少，霍列沃界正是把這一提取上限量化。答題時若只說「一個古典、一個量子」而不提本徵基底與相位，答案只完成了一半。

When the density matrix is diagonal, that is, when there is no coherent superposition, von Neumann entropy reduces to the Shannon entropy of the eigenvalue distribution and the two coincide exactly. For a general quantum state, von Neumann entropy is no greater than the Shannon entropy of measurement outcomes in any basis, with equality when the measurement basis is exactly the eigenbasis, because measurement discards phase information and increases uncertainty. The root of the difference is that quantum coherence carries extra information, and the choice of measurement basis determines how much of it you can extract, with the Holevo bound quantifying exactly this extraction limit. An answer that merely says one is classical and the other quantum, without mentioning eigenbasis and phase, is only half complete.

### 詳解 10：由漲落定理推導賈辛斯基等式

從 Crooks (1999) 關係 \(P_F(W)=P_R(-W)e^{(W-\Delta F)/(k_BT)}\) 出發，對正向功 \(W\) 積分左邊的指數平均：\(\langle e^{-W/(k_BT)}\rangle\) 等於對 \(P_R(-W)e^{-\Delta F/(k_BT)}\) 的積分，而反向分布歸一化使積分等於一，於是得到 Jarzynski (1997) 等式。實驗上以光鑷或原子力顯微鏡重複拉伸單分子、量度功分布，再驗證指數平均給出的自由能差與平衡量度一致。要注意指數平均由罕見的低功軌跡主導，取樣不足會系統性高估自由能差，這是實驗設計必須交代的統計陷阱。

Starting from the relation of Crooks (1999), \(P_F(W)=P_R(-W)e^{(W-\Delta F)/(k_BT)}\), integrate the exponential average over forward work \(W\): \(\langle e^{-W/(k_BT)}\rangle\) equals the integral of \(P_R(-W)e^{-\Delta F/(k_BT)}\), and normalisation of the reverse distribution makes that integral equal to one, yielding the equality of Jarzynski (1997). Experimentally, a single molecule is stretched repeatedly with optical tweezers or an atomic force microscope, the work distribution is measured, and the free-energy difference from the exponential average is checked against equilibrium measurements. Note that the exponential average is dominated by rare low-work trajectories, so insufficient sampling systematically overestimates the free-energy difference, a statistical trap that experimental design must address.

---

## 6. 數量級速查與常見誤解

把全課的關鍵數字放在同一張桌上，數量級本身就是論證。蘭道爾代價在 300 K 約 \(2.87\times10^{-21}\) 焦耳，約為熱能 \(k_BT\) 的 0.693 倍；太陽質量黑洞熵約 \(10^{77}\) 比特量級，霍金溫度約 \(6\times10^{-8}\) 開爾文；頻寬 1 兆赫、訊噪比 15 的通道容量為 4 兆比特每秒；貝爾態糾纏熵恰為一比特。這些數字跨越六十多個數量級卻由同一套熵語言描述，提醒你資訊物理的普適性正來自賬目形式相同，而非物理尺度相近。考試中先寫數量級再寫精確值，可以及早發現單位錯誤。

Placing the key numbers of the whole course on one table, the orders of magnitude are themselves an argument. The Landauer cost at 300 K is about \(2.87\times10^{-21}\) joules, about 0.693 times the thermal energy \(k_BT\); a solar-mass black hole has entropy of order \(10^{77}\) bits and Hawking temperature about \(6\times10^{-8}\) kelvin; a channel of bandwidth 1 megahertz and signal-to-noise ratio 15 has capacity 4 megabits per second; the entanglement entropy of a Bell state is exactly one bit. These numbers span more than sixty orders of magnitude yet are described by one language of entropy, reminding you that the universality of information physics comes from the shared form of the ledger, not from similar physical scales. In an exam, writing the order of magnitude before the precise value catches unit errors early.

常見誤解一是「量度必然耗散」，事實上量度可以可逆，代價在擦除。誤解二是「糾纏能即時傳訊」，事實上糾纏只給出關聯，傳送與超密編碼都仍需要古典通訊或預先共享的資源入賬。誤解三是「黑洞熵巨大所以資訊容量無限」，事實上面積律恰恰給出有限上限。誤解四是「可逆計算免費」，事實上糾錯與控制仍要付賬。逐一拆解這些誤解時，用的都是同一招：把系統邊界劃完整，把每一比特的去向追蹤到底。

A common misconception is that measurement necessarily dissipates, whereas measurement can be reversible and the cost lies in erasure. A second is that entanglement allows instant signalling, whereas entanglement provides only correlations, and teleportation and superdense coding still require classical communication or pre-shared resources to be accounted. A third is that huge black hole entropy means unlimited information capacity, whereas the area law gives precisely a finite upper bound. A fourth is that reversible computing is free, whereas error correction and control still have to be paid for. Dismantling each misconception uses the same move: draw the system boundary completely and track where every bit goes.

```mermaid
timeline
    title Milestones in Information Physics 資訊物理里程碑
    1871 : Maxwell demon
    1929 : Szilard engine
    1948 : Shannon information theory
    1961 : Landauer principle
    1973 : Bekenstein entropy and Holevo bound
    1975 : Hawking radiation
    1982 : Bennett resolves the demon
    1993 : Page curve
    1995 : Shor error correction
    2012 : Landauer bound verified
```

自學路徑建議按三個階段推進：先以 Cover (2006) 與 Thomas (2006) 的資訊論教材打好香農熵、互資訊與通道容量的基礎，並親手驗算本檔案的通道例子；再讀 Nielsen (2000) 與 Chuang (2000) 的量子計算教材中關於熵、糾纏與糾錯的章節，配合貝爾態計算；最後進入黑洞資訊與全息的綜述，把面積律、佩奇曲線與島嶼公式連成一條敘事。Lloyd (2006) 的普及著作可作全程的直覺陪讀。每完成一個階段，回到十條深度問題重寫答案，檢查三層結構是否齊全，這比多讀一章更能暴露理解的漏洞。

A self-study path works best in three stages: first build foundations in Shannon entropy, mutual information and channel capacity from the information theory text of Cover (2006) and Thomas (2006), checking the channel examples in this file by hand; then read the chapters on entropy, entanglement and error correction in the quantum computation text of Nielsen (2000) and Chuang (2000), alongside the Bell-state calculation; finally enter reviews of black hole information and holography, connecting the area law, the Page curve and the island formula into one narrative. The popular book by Lloyd (2006) serves as an intuitive companion throughout. After each stage, return to the ten deep questions and rewrite your answers, checking whether the three-layer structure is complete, which exposes gaps in understanding better than reading one more chapter.

- [ ] 能驗算蘭道爾代價與通道容量 Can verify the Landauer cost and channel capacity numerically
- [ ] 能計算貝爾態糾纏熵並解釋約化態 Can compute Bell-state entanglement entropy and explain reduced states
- [ ] 能陳述面積律、資訊悖論三方衝突與佩奇判據 Can state the area law, the three-way paradox conflict and the Page criterion
- [ ] 能區分香農熵、馮諾伊曼熵與霍列沃界 Can distinguish Shannon entropy, von Neumann entropy and the Holevo bound
- [ ] 能由漲落定理推導賈辛斯基等式 Can derive the Jarzynski equality from a fluctuation theorem
- [ ] 能為每條主張標明適用域與假設 Can state the domain of validity and assumptions of every claim

---

## 7. 綜合：同一本賬的五種讀法

回顧全課，五個心智模型其實是同一本賬的五種讀法。蘭道爾原理讀的是擦除的價格，妖的結算讀的是系統邊界的劃法，熵作為缺失資訊讀的是宏觀摘要丟棄了甚麼，量子糾纏讀的是資訊如何藏進關聯，全息原理讀的是引力容許的賬本上限。當你在新問題中認出這五種讀法之一，你便知道該用哪條公式、該把邊界劃在哪裡、該追蹤哪一比特的去向。這種模式識別能力，正是資訊物理作為一門課而非五個孤立專題的價值。

Looking back over the course, the five mental models are five readings of the same ledger. The Landauer principle reads the price of erasure, the demon's settlement reads how the system boundary is drawn, entropy as missing information reads what a macroscopic summary discards, quantum entanglement reads how information hides in correlations, and the holographic principle reads the ledger limit gravity permits. When you recognise one of these five readings in a new problem, you know which formula to use, where to draw the boundary, and which bit to track. This pattern-recognition ability is exactly the value of information physics as one course rather than five isolated topics.

最後提醒一個研究態度：資訊物理的歷史顯示，最深刻的進展往往來自把思想實驗認真到底。妖從悖論變成實驗裝置，黑洞熵從類比變成精確係數，漲落定理從「第二定律的例外」變成它的精細化，每一步都是因為有人追問賬目中一比特的去向並拒絕接受含糊的答案。帶著這種追問走出本課，你面對任何新理論都可以問同一條問題：資訊在哪裡、代價由誰付、上限由甚麼決定。能回答這三問的理論，才算把賬結清。

A final note on research attitude: the history of information physics shows that the deepest progress often comes from taking a thought experiment completely seriously. The demon turned from paradox into experimental device, black hole entropy from analogy into an exact coefficient, and fluctuation theorems from apparent exceptions to the second law into its refinement, each step because someone asked where one bit in the ledger goes and refused a vague answer. Carrying this questioning beyond the course, you can ask the same of any new theory: where is the information, who pays the cost, and what sets the limit? A theory that can answer these three questions has truly settled its accounts.

---

## References

- Bekenstein, J. D. (1973). Black holes and entropy. *Physical Review D*, 7, 2333-2346.
- Bennett, C. H. (1973). Logical reversibility of computation. *IBM Journal of Research and Development*, 17, 525-532.
- Bennett, C. H. (1982). The thermodynamics of computation: a review. *International Journal of Theoretical Physics*, 21, 905-940.
- Bérut, A., Arakelyan, A., Petrosyan, A., Ciliberto, S., Dillenschneider, R., & Lutz, E. (2012). Experimental verification of Landauer's principle linking information and thermodynamics. *Nature*, 483, 187-189.
- Cover, T. M., & Thomas, J. A. (2006). *Elements of Information Theory* (2nd ed.). Wiley.
- Crooks, G. E. (1999). Entropy production fluctuation theorem and the nonequilibrium work relation for free energy differences. *Physical Review E*, 60, 2721-2726.
- Dieks, D. (1982). Communication by EPR devices. *Physics Letters A*, 92, 271-272.
- Hawking, S. W. (1975). Particle creation by black holes. *Communications in Mathematical Physics*, 43, 199-220.
- Holevo, A. S. (1973). Bounds for the quantity of information transmitted by a quantum communication channel. *Problems of Information Transmission*, 9, 177-183.
- Jarzynski, C. (1997). Nonequilibrium equality for free energy differences. *Physical Review Letters*, 78, 2690-2693.
- Jaynes, E. T. (1957). Information theory and statistical mechanics. *Physical Review*, 106, 620-630.
- Kolmogorov, A. N. (1965). Three approaches to the quantitative definition of information. *Problems of Information Transmission*, 1, 1-7.
- Landauer, R. (1961). Irreversibility and heat generation in the computing process. *IBM Journal of Research and Development*, 5, 183-191.
- Lloyd, S. (2006). *Programming the Universe*. Knopf.
- Maxwell, J. C. (1871). *Theory of Heat*. Longmans, Green and Co.
- Nielsen, M. A., & Chuang, I. L. (2000). *Quantum Computation and Quantum Information*. Cambridge University Press.
- Page, D. N. (1993). Information in black hole radiation. *Physical Review Letters*, 71, 3743-3746.
- Penington, G. (2020). Entanglement wedge reconstruction and the information paradox. *Journal of High Energy Physics*, 2020, 002.
- Ryu, S., & Takayanagi, T. (2006). Holographic derivation of entanglement entropy from the anti-de Sitter space/conformal field theory correspondence. *Physical Review Letters*, 96, 181602.
- Shannon, C. E. (1948). A mathematical theory of communication. *Bell System Technical Journal*, 27, 379-423.
- Shor, P. W. (1995). Scheme for reducing decoherence in quantum computer memory. *Physical Review A*, 52, R2493-R2496.
- Susskind, L. (1995). The world as a hologram. *Journal of Mathematical Physics*, 36, 6377-6396.
- Szilard, L. (1929). On the decrease of entropy in a thermodynamic system by the intervention of intelligent beings. *Zeitschrift für Physik*, 53, 840-856.
- 't Hooft, G. (1993). Dimensional reduction in quantum gravity. arXiv:gr-qc/9310026.
- Toyabe, S., Sagawa, T., Ueda, M., Muneyuki, E., & Sano, M. (2010). Experimental demonstration of information-to-energy conversion and validation of the generalized Jarzynski equality. *Nature Physics*, 6, 988-992.
- Wheeler, J. A. (1990). Information, physics, quantum: the search for links. In *Complexity, Entropy, and the Physics of Information*. Addison-Wesley.
- Wootters, W. K., & Zurek, W. H. (1982). A single quantum cannot be cloned. *Nature*, 299, 802-803.
