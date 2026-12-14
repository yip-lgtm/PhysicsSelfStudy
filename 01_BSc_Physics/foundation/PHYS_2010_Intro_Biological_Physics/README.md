# PHYS 2010 — Intro to Biological Physics 生物物理導論

> Phase 1 BSc Foundation | HKUST PHYS 2010 | Physics of life, soft matter, biophysics

生物物理學研究生命系統如何服從物理定律，同時利用熱漲落、化學自由能與自組織結構完成複製、運動、感知與訊號傳遞。它不是把細胞縮小成一台普通機器，而是承認細胞處於溫暖、潮濕、黏稠而且充滿噪聲的環境，分子每秒受到無數碰撞，任何功能都必須在隨機性之中可靠運作。本課程以尺度與能量為主線，連接擴散、聚合物、膜、分子馬達、神經電訊號、生物力學與成像方法。

Biological physics asks how living systems obey physical law while using thermal fluctuations, chemical free energy, and self-organized structure to replicate, move, sense, and signal. It does not shrink a cell into an ordinary machine; instead it recognizes that cells are warm, wet, viscous, and noisy, with molecules colliding incessantly, so every function must operate reliably amid randomness. This course follows length and energy scales through diffusion, polymers, membranes, molecular motors, neural signals, biomechanics, and imaging.

學習生物物理最重要的方法，是先做數量級估算，再決定需要哪一種模型。一個蛋白質約數納米，一個細菌約一微米，一根軸突可以長達一米；同樣是運輸，納米尺度由擴散主導，細胞尺度可能需要馬達，器官尺度則需要血流。能量方面，室溫熱能約為每莫耳二點五千焦，ATP 水解在細胞條件下釋放數十千焦每莫耳，足以推動構象變化，卻遠低於共價鍵斷裂所需能量，因此生命主要靠非共價作用與可逆構象切換運作。

The most important method in biological physics is to estimate orders of magnitude before choosing a model. A protein is a few nanometres across, a bacterium is about a micrometre, and an axon can extend for a metre; transport is therefore diffusive at nanometre scales, may require motors across a cell, and needs blood flow at organ scales. Energetically, room-temperature thermal energy is about $2.5\ \mathrm{kJ\,mol^{-1}}$, while ATP hydrolysis under cellular conditions releases tens of kilojoules per mole, enough to drive conformational change but far below covalent-bond breaking, so life relies mainly on noncovalent interactions and reversible conformational switching.

本檔案保留原課程的核心主題，包括軟物質、隨機行走、自組裝、能量尺度與長度尺度，並補上可計算的例子。讀者應把每個公式看成一個可檢驗的預測：改變溫度、黏度、濃度、膜張力或離子梯度時，觀測量應如何改變？若模型不能給出方向與數量級，它便只是名詞；若模型能同時解釋單分子軌跡、整體力學與突變效應，它才接近物理解釋。

This file retains the original core themes—soft matter, random walks, self-assembly, energy scales, and length scales—and adds calculable examples. Treat every equation as a testable prediction: when temperature, viscosity, concentration, membrane tension, or an ion gradient changes, how should the observable change? A model that gives neither direction nor magnitude is only vocabulary; a model that jointly explains single-molecule trajectories, bulk mechanics, and mutation effects approaches a physical explanation.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 尺度或公式 Scale / formula | 物理意義 Physical meaning |
|---|---|---|---|
| 熱能 | thermal energy | $k_BT\approx4.1\ \mathrm{pN\,nm}$ at $300\ \mathrm{K}$ | 分子噪聲與可逆結合的能量單位 |
| 擴散係數 | diffusion coefficient | $D=k_BT/(6\pi\eta r)$ | 隨機運動擴散快慢 |
| 均方位移 | mean-squared displacement | $\langle x^2\rangle=2Dt$ in 1D | 隨機行走距離隨時間平方根增長 |
| 持久長度 | persistence length | DNA $\ell_p\approx50\ \mathrm{nm}$ | 聚合物方向記憶的長度 |
| 回轉半徑 | radius of gyration | $R_g\sim bN^\nu$ | 聚合物線團的典型大小 |
| 蠕蟲鏈模型 | worm-like chain | bending energy $\propto \ell_p$ | 描述 DNA 等半柔性鏈 |
| 疏水效應 | hydrophobic effect | water entropy gain | 推動膜與蛋白質摺疊自組裝 |
| 脂質雙層 | lipid bilayer | thickness $\approx4$–$5\ \mathrm{nm}$ | 細胞邊界與電容絕緣層 |
| 膜彎曲能 | membrane bending energy | Helfrich form | 決定囊泡形狀與內吞成本 |
| 膜張力 | membrane tension | energy per area | 控制孔洞、形變與力感測通道 |
| 滲透壓 | osmotic pressure | $\Pi=RTc$ dilute limit | 水跨膜流動的驅動力 |
| 化學勢 | chemical potential | $\mu=\mu^\circ+k_BT\ln c$ | 濃度差轉化為自由能差 |
| 奈恩斯特電位 | Nernst potential | $V=(k_BT/ze)\ln(c_{out}/c_{in})$ | 單一離子的平衡電位 |
| 靜息膜電位 | resting potential | typically $-40$ to $-80\ \mathrm{mV}$ | 泵與選擇性通道共同維持 |
| 動作電位 | action potential | Hodgkin–Huxley dynamics | 可再生、長距離傳播的電脈衝 |
| 離子通道電導 | channel conductance | $I=g(V-V_{rev})$ | 電壓驅動離子電流 |
| 分子馬達 | molecular motor | kinesin step $\approx8\ \mathrm{nm}$ | 化學能轉化為定向機械功 |
| ATP 水解 | ATP hydrolysis | cellular $\Delta G$ tens of $\mathrm{kJ\,mol^{-1}}$ | 細胞主要能量貨幣之一 |
| 失速力 | stall force | kinesin $\sim5$–$7\ \mathrm{pN}$ | 馬達不能再前進的外力 |
| 低雷諾數 | low Reynolds number | $Re=\rho vL/\eta\ll1$ | 黏性壓倒慣性，運動即停 |
| 扇貝定理 | scallop theorem | reciprocal motion gives no net swim | 低雷諾數游泳必須非互易 |
| 細胞骨架 | cytoskeleton | actin, microtubules, intermediate filaments | 力學支撐、運輸軌道與形變 |
| 黏彈性 | viscoelasticity | modulus depends on frequency | 細胞同時像液體與固體 |
| 剪切稀化 | shear thinning | viscosity falls with shear rate | 血液在快速流動時較易流動 |
| 自由能地形 | free-energy landscape | funnel picture | 蛋白質摺疊路徑與陷阱 |
| 詳細平衡 | detailed balance | equilibrium transition symmetry | 無淨循環流的平衡判據 |
| 主動物質 | active matter | energy input at unit scale | 鳥群、細菌與細胞骨架的集體運動 |
| 隨機熱力學 | stochastic thermodynamics | fluctuation relations | 小系統功、熱與熵的統計 |
| 單分子測量 | single-molecule measurement | optical tweezers, FRET | 直接看見步進與構象漲落 |
| 超解析成像 | super-resolution imaging | PALM, STORM, STED | 突破光學衍射極限定位分子 |
| 冷凍電鏡 | cryo-electron microscopy | near-atomic structures | 觀察大分子複合體結構 |
| 生物力學 | biomechanics | stress, strain, lever arms | 肌肉、骨骼與組織的力學 |
| 估算 | order-of-magnitude estimate | Fermi calculation | 在詳細模型前檢查可行性 |

## 尺度地圖 Scale Map

```mermaid
mindmap
  root((Biological Physics))
    Length
      Angstrom atoms
      Nanometre proteins
      Micrometre cells
      Millimetre tissues
      Metre organisms
    Energy
      kBT thermal
      ATP hydrolysis
      Photon eV
      Covalent bonds
    Dynamics
      Diffusion
      Motors
      Action potentials
      Blood flow
    Structure
      Polymers
      Membranes
      Cytoskeleton
      Organs
```

上圖不是分類裝飾，而是一張選擇近似方法的地圖。原子尺度需要量子化學，蛋白質構象可用統計力學與分子動力學，細胞形變可用連續介質力學，器官血流則可用流體力學；跨尺度問題的困難在於，微觀參數如結合常數與馬達步長，必須正確傳遞到宏觀模型，否則再精細的數值模擬也只是把錯誤假設算得更準確。

The map is not decorative classification but a guide to choosing approximations. Atomic scales need quantum chemistry, protein conformations use statistical mechanics and molecular dynamics, cell deformation can use continuum mechanics, and organ blood flow uses fluid mechanics. The difficulty in multiscale problems is transferring microscopic parameters such as binding constants and motor step sizes correctly into macroscopic models; otherwise even a refined simulation merely computes wrong assumptions more accurately.

## 心智模型一：熱噪聲不是背景，而是演員

第一個心智模型是把熱漲落視為主動參與者。蛋白質結合、DNA 解旋、離子通道開關與馬達步進都不是在真空中沿確定軌跡發生，而是在熱浴中被隨機踢動，靠自由能地形的斜坡與選擇性穩定來產生淨方向。布朗運動因此既是噪聲來源，也是探索構象空間的引擎；沒有熱運動，分子找不到結合位點，酶也難以跨越反應屏障。

The first mental model treats thermal fluctuations as active participants. Protein binding, DNA unwinding, ion-channel gating, and motor stepping do not follow deterministic trajectories in vacuum; molecules are randomly kicked by a heat bath, and net direction emerges from slopes and selective stabilization in a free-energy landscape. Brownian motion is thus both a noise source and the engine that explores conformational space; without it, molecules would not find binding sites and enzymes would struggle to cross reaction barriers.

$$k_BT=(1.380649\times10^{-23}\ \mathrm{J\,K^{-1}})(300\ \mathrm{K})\approx4.14\times10^{-21}\ \mathrm{J}\approx4.1\ \mathrm{pN\,nm}$$

這個數值解釋了生物力的典型大小：把一個分子拉動一納米並做約四皮牛頓乘納米的功，便已與熱能同量級，所以單分子實驗常用皮牛頓力。相反，宏觀機器的一牛頓力對單個分子而言巨大無比，足以撕裂非共價結構；細胞因此使用大量弱作用力並行工作，以冗餘換取可靠性。

This number explains typical biological forces: pulling a molecule one nanometre against about four piconewtons does work comparable to thermal energy, so single-molecule experiments use piconewton forces. By contrast, one newton applied to a single molecule is enormous and would tear noncovalent structure apart; cells therefore use many weak interactions in parallel, exchanging redundancy for reliability.

## 心智模型二：擴散快在短距離，慢在長距離

第二個心智模型是擴散的時間隨距離平方增長。氧氣穿過幾微米細胞幾乎瞬間完成，蛋白質在細菌內尋找 DNA 位點也可行，但若只靠擴散把訊號送過一米長的神經，時間將長得不可接受。生命因此形成分層運輸：短距離用擴散，中距離用馬達沿細胞骨架行走，長距離用神經電脈衝與血液對流。

The second mental model is that diffusion time grows with distance squared. Oxygen crossing a few micrometres is almost instant and a protein can find a DNA site inside a bacterium, but diffusion alone over a metre-long nerve would take an unacceptable time. Life therefore layers transport: diffusion for short distances, motors walking on cytoskeletal tracks for intermediate distances, and neural electrical pulses plus blood convection for long distances.

$$\langle r^2\rangle = 6Dt \quad \text{(three dimensions)},\qquad t\sim \frac{L^2}{6D}$$

擴散沒有方向偏好，卻能靠濃度梯度產生淨通量，因為高濃度區隨機離開的分子比低濃度區更多。菲克定律描述的正是這種統計不對稱，而不是分子知道目的地。細胞訊號傳遞若需要方向性與速度，便要加入主動運輸、局部產生與降解、或把反應物預先定位在支架蛋白上。

Diffusion has no directional preference, yet a concentration gradient produces net flux because more molecules randomly leave a high-concentration region than enter it. Fick's law describes this statistical asymmetry, not molecules knowing their destination. When signalling needs direction and speed, cells add active transport, localized production and degradation, or pre-position reactants on scaffold proteins.

## 心智模型三：自組裝是自由能最小化，不是藍圖施工

第三個心智模型是自組裝由自由能而非外在藍圖控制。磷脂分子在水中形成雙層，不是因為有人逐個擺放，而是疏水尾巴避開水、親水頭部接觸水，使整個系統自由能下降。病毒衣殼、微管與蛋白質複合體也利用可逆弱作用力，讓錯誤結合可以解開重試，從而在噪聲中達成高保真結構。

The third mental model is that self-assembly is controlled by free energy rather than an external blueprint. Phospholipids form a bilayer in water not because anyone places them one by one, but because hydrophobic tails avoid water while hydrophilic heads contact it, lowering total free energy. Viral capsids, microtubules, and protein complexes likewise use reversible weak interactions so incorrect binding can undo and retry, achieving high-fidelity structure amid noise.

$$\Delta G=\Delta H-T\Delta S,\qquad P_i\propto e^{-G_i/(k_BT)}$$

自組裝的關鍵常在熵：疏水分子聚集時，周圍水分子被釋放並獲得更多構型自由度，系統總熵可以上升。只看分子本身變得有序，會誤以為違反熱力學第二定律；把水、離子與環境一併計算，總自由能下降才是正確判據。溫度、鹽濃度與酸鹼度改變時，組裝平衡也隨之移動，這正是實驗可調控之處。

Entropy is often the key to self-assembly: when hydrophobic molecules aggregate, surrounding water is released and gains configurational freedom, so total entropy can rise. Looking only at the molecules becoming ordered falsely suggests a violation of the second law; including water, ions, and environment, total free-energy decrease is the correct criterion. Temperature, salt, and pH shift the assembly equilibrium, which is exactly what experiments can tune.

## 心智模型四：細胞是遠離平衡的主動物質

第四個心智模型是細胞不是平衡態軟材料，而是持續消耗化學能的主動物質。離子泵維持濃度梯度，馬達拉動細胞骨架，聚合與解聚不斷重塑網絡，於是細胞能爬行、分裂並維持形狀。若切斷能量供應，許多結構不會立刻消失，但方向性運輸、膜電位與主動應力會逐步衰減，最終趨向平衡。

The fourth mental model is that a cell is not an equilibrium soft material but active matter continuously consuming chemical energy. Ion pumps maintain gradients, motors pull the cytoskeleton, and polymerization with depolymerization remodels networks, allowing cells to crawl, divide, and maintain shape. Cutting off energy does not instantly erase every structure, but directed transport, membrane potential, and active stress decay toward equilibrium.

主動系統可以違反詳細平衡，出現持續循環流，例如 ATP 驅動的構象循環。平衡統計力學仍提供局部工具，如玻爾茲曼權重與線性響應的起點，但不能直接預測淨通量與集體運動。判斷一個模型是否合理，首先要問能量從哪裡輸入、熵在哪裡排出，以及時間反演對稱是否被打破。

Active systems can violate detailed balance and sustain cyclic fluxes, such as ATP-driven conformational cycles. Equilibrium statistical mechanics still supplies local tools, including Boltzmann weights and starting points for linear response, but it cannot directly predict net flux or collective motion. To judge a model, first ask where energy enters, where entropy leaves, and whether time-reversal symmetry is broken.

## 心智模型五：結構、動力學與功能必須一起解釋

第五個心智模型是結構、動力學與功能不可分開。冷凍電鏡給出的靜態結構能顯示結合口袋，卻不能單獨告訴我們通道開關速率；單分子軌跡能顯示步進與停留時間，卻需要結構來解釋哪個結構域在移動；突變實驗把兩者連起來，若改變一個殘基同時改變結構穩定性、動力學與生理功能，機制推論才更可信。

The fifth mental model is that structure, dynamics, and function cannot be separated. A static cryo-EM structure reveals a binding pocket but not channel gating rates; a single-molecule trajectory shows steps and dwell times but needs structure to identify which domain moves; mutation experiments connect them, and a mechanism is more credible when changing one residue alters stability, dynamics, and physiological function together.

因此生物物理的證據鏈通常跨越方法：成像定位，力譜測量，電生理記錄電流，基因突變改變參數，數學模型預測新條件下的行為。任何單一技術都有盲點，熒光標記可能擾動蛋白質，體外緩衝液不等於細胞質，平均測量會掩蓋稀有但重要的狀態。好的研究設計會主動尋找能推翻自己模型的那個實驗。

Evidence in biological physics therefore usually crosses methods: imaging localizes, force spectroscopy measures, electrophysiology records current, mutations change parameters, and mathematical models predict behaviour under new conditions. Every technique has blind spots—fluorescent labels can perturb proteins, in vitro buffer is not cytoplasm, and ensemble averages hide rare but important states. Good experimental design actively seeks the experiment that could refute its own model.

## 根本分歧一：還原論與整體論誰更能解釋生命

還原論最強的論證是，許多生物功能已能由分子機制精確預測：離子通道的選擇性可由孔道結構與靜電學解釋，馬達步長與微管蛋白二聚體尺寸吻合，血紅蛋白氧結合曲線可由協同構象模型描述。當參數能在體外量測並預測突變效應時，還原論不是哲學偏好，而是可操作的因果鏈，能指導藥物設計與合成生物學。

The strongest reductionist argument is that many biological functions are now predicted precisely from molecular mechanisms: ion-channel selectivity follows pore structure and electrostatics, motor step size matches tubulin dimer dimensions, and haemoglobin oxygen binding follows cooperative conformational models. When parameters measured in vitro predict mutation effects, reductionism is not a philosophical preference but an operational causal chain guiding drug design and synthetic biology.

整體論最強的論證是，細胞功能常由網絡反饋、空間組織與歷史狀態決定，同一分子在不同濃度、位置與機械環境中可產生相反效果。癌症、胚胎發育與神經網絡學習都顯示，列出零件不等於理解系統；湧現行為需要動力系統、資訊論與多尺度模型。成熟的生物物理不是二選一，而是明確指出在哪個尺度上，還原參數足以預測整體行為。

The strongest holistic argument is that cell function is often set by network feedback, spatial organization, and history, so the same molecule can have opposite effects at different concentrations, locations, and mechanical environments. Cancer, embryonic development, and neural learning show that listing parts is not understanding a system; emergent behaviour needs dynamical systems, information theory, and multiscale models. Mature biological physics does not choose one side, but specifies at which scale reduced parameters suffice to predict system behaviour.

## 根本分歧二：平衡模型與主動物質模型

平衡模型最強的論證是其簡潔與普適性：只要系統接近平衡，玻爾茲曼分布、自由能與漲落耗散關係便能同時預測平均值與噪聲大小。膜形狀、聚合物線團、蛋白質結合與膠體相行為都曾被平衡理論成功描述，而且參數少、不易過擬合。若實驗時間尺度內能量輸入可忽略，引入主動項只會增加不可辨識的自由度。

The strongest case for equilibrium models is simplicity and universality: near equilibrium, Boltzmann distributions, free energy, and fluctuation–dissipation relations predict both averages and noise. Membrane shapes, polymer coils, protein binding, and colloidal phases have all been described successfully by equilibrium theory with few parameters and little overfitting. If energy input is negligible on the experimental timescale, adding active terms only introduces unidentifiable degrees of freedom.

主動物質模型最強的論證是，活細胞刻意維持梯度與循環流，平衡模型會預測錯誤的方向性，例如離子不應持續逆梯度積累、細胞骨架不應自發產生持續應力、細菌群體不應形成定向流。ATP 消耗量、熵產生率與違反漲落耗散關係的程度可以量測主動性。爭議的實質不是哪套理論更優美，而是對每個問題量測能量輸入是否改變結論。

The strongest case for active-matter models is that living cells deliberately maintain gradients and cyclic fluxes, so equilibrium models predict the wrong directionality: ions should not keep accumulating uphill, cytoskeletons should not generate persistent stress spontaneously, and bacterial collectives should not form directed flows. ATP consumption, entropy production, and violations of fluctuation–dissipation relations can measure activity. The real dispute is not which theory is prettier, but whether energy input changes the conclusion for each problem.

## 根本分歧三：連續介質與離散分子描述

連續介質描述最強的論證是，它用少量材料參數預測大尺度行為：膜的彎曲剛度與張力可預測囊泡形狀，組織的彈性模量可預測傷口閉合，血液黏度可預測血管壓降。當觀測尺度遠大於分子且漲落被平均掉時，追蹤每個原子既昂貴又不增加預測力，連續模型反而更能揭示標度律。

The strongest case for continuum description is that few material parameters predict large-scale behaviour: membrane bending rigidity and tension predict vesicle shapes, tissue elastic moduli predict wound closure, and blood viscosity predicts vascular pressure drops. When observations are far above molecular scales and fluctuations average out, tracking every atom is expensive and adds no predictive power, while continuum models reveal scaling laws.

離散分子描述最強的論證是，關鍵事件常由單個分子決定：一個通道打開可觸發神經元，一個突變可改變酶活性，一次馬達脫軌可中斷貨物運輸。連續模型會把這些事件平滑掉，無法解釋噪聲、稀有狀態與藥物特異性。現代做法是混合模型，遠處用連續介質、關鍵區域用分子細節，並用實驗驗證界面參數是否一致。

The strongest case for discrete molecular description is that key events are often decided by single molecules: one channel opening can trigger a neuron, one mutation can change enzyme activity, and one motor detachment can halt cargo transport. Continuum models smooth these events away and cannot explain noise, rare states, or drug specificity. Modern practice is hybrid—continuum far away, molecular detail in key regions—with experiments checking whether interface parameters agree.

```mermaid
flowchart TD
    A[Observe biological phenomenon] --> B{Length scale?}
    B -->|Nanometre| C[Molecular / stochastic model]
    B -->|Micrometre| D[Active soft matter]
    B -->|Millimetre and above| E[Continuum mechanics]
    C --> F{Energy input important?}
    D --> F
    E --> F
    F -->|No| G[Equilibrium free energy]
    F -->|Yes| H[Nonequilibrium / active model]
    G --> I[Test by perturbation]
    H --> I
    I -->|Prediction fails| A
    I -->|Prediction holds| J[Refine parameters]
```

## 深度問題 Deep Questions

1. 為什麼 DNA 的持久長度約五十納米，遠大於其約二納米直徑，而單鏈 DNA 卻柔軟得多？ / Why is the persistence length of DNA about $50\ \mathrm{nm}$, far larger than its roughly $2\ \mathrm{nm}$ diameter, while single-stranded DNA is much more flexible?
2. 如何由自由能地形解釋蛋白質摺疊既快速又可能被錯誤摺疊陷阱困住？ / How does a free-energy landscape explain why protein folding can be both fast and trapped by misfolded states?
3. 為什麼磷脂在水中自組裝成雙層，而不是形成實心油滴或完全分散？ / Why do phospholipids self-assemble into a bilayer in water rather than forming a solid oil drop or dispersing completely?
4. 為什麼細菌游泳處於低雷諾數，互易的開合動作不能產生淨位移？ / Why is bacterial swimming at low Reynolds number, and why can reciprocal opening-and-closing motion produce no net displacement?
5. 如何由離子梯度、通道電導與反轉電位推導離子電流，並解釋選擇性？ / How do ion gradients, channel conductance, and reversal potential determine ion current and selectivity?
6. 為什麼肌肉收縮與驅動蛋白運輸都需要 ATP 循環，而不是 ATP 只提供一次能量？ / Why do muscle contraction and kinesin transport need an ATP cycle rather than ATP supplying energy only once?
7. 為什麼血液是剪切稀化流體，這對微循環與血管疾病模型有何影響？ / Why is blood shear-thinning, and how does that affect microcirculation and vascular disease models?
8. 如何由 Hodgkin–Huxley 方程理解動作電位的閾值、全或無性與不應期？ / How do the Hodgkin–Huxley equations explain threshold, all-or-none behaviour, and the refractory period of action potentials?
9. 為什麼蛋白質摺疊的構象搜尋看似不可能，卻能在細胞中於毫秒至秒尺度完成？ / Why does conformational search in protein folding look impossible yet finish in milliseconds to seconds in cells?
10. 為什麼 $k_BT\approx4\ \mathrm{pN\,nm}$ 同時設定了分子力、結合親和力與測量噪聲的尺度？ / Why does $k_BT\approx4\ \mathrm{pN\,nm}$ set the scale for molecular forces, binding affinity, and measurement noise at once?

這些問題的共同點，是每個答案都必須同時給出機制、公式與數量級。只說疏水效應造成雙層並不完整，還要說明頭部面積、尾巴體積與曲率如何決定聚集體形狀；只說動作電位由鈉鉀通道造成也不完整，還要說明正反饋、失活與鉀外流的時間次序如何形成閾值與不應期。深度問題訓練的是把名詞轉化為可計算因果鏈。

What these questions share is that every answer must give mechanism, equations, and magnitudes together. Saying the hydrophobic effect makes bilayers is incomplete without explaining how headgroup area, tail volume, and curvature set aggregate shape; saying sodium and potassium channels cause action potentials is incomplete without the timing of positive feedback, inactivation, and potassium efflux that creates threshold and refractoriness. Deep questions train the conversion of vocabulary into calculable causal chains.

```mermaid
sequenceDiagram
    participant ATP as ATP
    participant Motor as Kinesin motor
    participant Track as Microtubule
    participant Cargo as Cargo
    Motor->>Track: bind strongly
    ATP->>Motor: ATP binding
    Motor->>Motor: neck-linker docking
    Motor->>Cargo: forward step about 8 nm
    Motor->>Motor: hydrolysis and phosphate release
    Motor->>Track: trailing head detaches
    Note over Motor,Cargo: chemical cycle rectifies Brownian motion
```

## Deep Dive 1：聚合物、DNA 與蛋白質摺疊

聚合物物理從理想鏈開始：自由連接鏈把分子看成許多獨立片段，末端距平方隨片段數線性增長，因此典型大小隨片段數平方根增長。真實鏈有排除體積，片段不能佔據同一位置，線團會膨脹，標度指數由二分之一增至約零點五八八。這個看似抽象的指數可由散射實驗量測，也影響 DNA 在細胞核中的佔據體積與接觸概率。

Polymer physics begins with the ideal chain: a freely jointed chain treats the molecule as many independent segments, so mean-squared end-to-end distance grows linearly with segment number and typical size grows as its square root. Real chains have excluded volume—segments cannot occupy the same place—so coils swell and the scaling exponent rises from one half to about $0.588$. This apparently abstract exponent is measurable by scattering and affects the volume DNA occupies in the nucleus and its contact probabilities.

$$R_g \sim bN^\nu,\qquad \nu=\tfrac12\ \text{ideal},\quad \nu\approx0.588\ \text{self-avoiding in 3D}$$

DNA 是半柔性聚合物，雙螺旋的鹼基堆積與骨架剛性使方向相關性維持約五十納米，稱為持久長度。短於此長度時 DNA 像彈性棒，長於此長度時逐漸彎曲成線團；把 DNA 包進病毒衣殼或核小體需要付出彎曲能，必須由蛋白質結合或靜電作用補償。單鏈 DNA 缺乏穩定雙螺旋堆積，持久長度只有約一至二納米量級，依序列與鹽條件而變，因此柔軟得多。

DNA is a semiflexible polymer whose base stacking and backbone stiffness preserve directional correlation over about $50\ \mathrm{nm}$, the persistence length. Shorter than this it behaves like an elastic rod; longer, it gradually bends into a coil. Packaging DNA into a viral capsid or nucleosome costs bending energy that protein binding or electrostatics must repay. Single-stranded DNA lacks stable duplex stacking and has a persistence length of only about one to two nanometres depending on sequence and salt, so it is far more flexible.

蠕蟲鏈模型把彎曲能寫成曲率平方的積分，持久長度越大，彎曲越昂貴。光鑷拉伸單條 DNA 的力—伸長曲線可用此模型擬合，得到持久長度與輪廓長度；當力升至約六十五皮牛頓時，雙鏈 DNA 會出現明顯的過拉伸轉變，顯示模型在高力下需要加入結構變化。好的模型不僅擬合曲線，也要指出自己在哪裡失效。

The worm-like chain model writes bending energy as an integral of squared curvature; larger persistence length means costlier bending. Force–extension curves from optical tweezers pulling single DNA molecules fit this model to extract persistence and contour lengths. Near about $65\ \mathrm{pN}$, double-stranded DNA shows a pronounced overstretching transition, showing that the model needs structural change at high force. A good model not only fits curves but states where it fails.

$$E_{bend}=\frac{k_BT\ell_p}{2}\int_0^L \left|\frac{d\hat{t}}{ds}\right|^2 ds$$

蛋白質摺疊則是異聚物問題：序列決定不同殘基的相互作用，天然態通常是自由能漏斗底部附近的一組構象，而不是單一剛性座標。漏斗圖像解釋了 Levinthal 悖論，因為鏈不需要隨機搜尋所有構象，局部結構形成與疏水塌縮會逐步縮小搜尋空間。然而漏斗中也可能有陷阱與錯誤摺疊，分子伴侶與降解系統因此成為細胞蛋白質穩態的一部分。

Protein folding is a heteropolymer problem: sequence sets residue interactions, and the native state is usually an ensemble near the bottom of a free-energy funnel rather than one rigid coordinate. The funnel picture resolves Levinthal's paradox because the chain need not randomly search all conformations; local structure formation and hydrophobic collapse progressively narrow the search. But funnels can contain traps and misfolded states, so chaperones and degradation systems are part of cellular proteostasis.

## Deep Dive 2：膜、自組裝與細胞邊界

磷脂是兩親分子，親水頭部與疏水尾巴使它在水中面臨衝突：頭部想接觸水，尾巴想避開水。雙層同時滿足兩者，頭部朝外、尾巴朝內，並能封閉成囊泡以消除暴露邊緣。聚集體形狀可用堆積參數粗略理解，頭部面積、尾巴體積與長度決定分子偏好球形膠束、圓柱或近平面雙層。

Phospholipids are amphiphiles whose hydrophilic heads and hydrophobic tails conflict in water: heads want water contact, tails want to avoid it. A bilayer satisfies both, heads outward and tails inward, and can close into a vesicle to eliminate exposed edges. Aggregate shape can be understood roughly through a packing parameter, where headgroup area, tail volume, and tail length determine whether molecules prefer spherical micelles, cylinders, or near-planar bilayers.

膜不是靜止牆壁，而是二維流體：脂質可在同一葉層快速側向擴散，蛋白質漂移、聚集或被細胞骨架限制，膽固醇調節流動性與厚度。流體鑲嵌模型強調膜的動態性，後來的研究再補上脂筏、曲率、相分離與主動重塑。藥物遞送脂質體正是利用自組裝與膜融合或內吞，把貨物送入細胞。

A membrane is not a static wall but a two-dimensional fluid: lipids diffuse laterally within a leaflet, proteins drift, cluster, or are corralled by the cytoskeleton, and cholesterol tunes fluidity and thickness. The fluid mosaic model emphasized this dynamics, and later work added lipid rafts, curvature, phase separation, and active remodelling. Drug-delivery liposomes exploit exactly this self-assembly plus membrane fusion or endocytosis to carry cargo into cells.

膜形狀由彎曲剛度、張力、壓力差與自發曲率競爭決定。Helfrich 能量把彎曲成本寫成平均曲率與高斯曲率的函數，能解釋囊泡形狀、紅血球雙凹盤與內吞凹陷的能量代價。蛋白質如 BAR 結構域可感測或誘導曲率，肌動蛋白聚合提供推力，於是純物理的膜彈性與主動細胞骨架共同完成形變。

Membrane shape is set by competition among bending rigidity, tension, pressure difference, and spontaneous curvature. Helfrich energy writes bending cost as a function of mean and Gaussian curvature, explaining vesicle shapes, the red-cell biconcave disc, and the cost of endocytic invagination. Proteins such as BAR domains sense or induce curvature and actin polymerization supplies pushing force, so passive membrane elasticity and the active cytoskeleton deform the cell together.

$$E_{Helfrich}=\int \left[\frac{\kappa}{2}(2H-C_0)^2+\bar{\kappa}K+\sigma\right]dA$$

膜同時是電學元件：疏水核心阻擋離子，厚度約四至五納米卻能承受數十毫伏電壓，換算電場高達每米千萬伏量級。離子通道提供選擇性通路，泵利用 ATP 建立梯度，於是膜既是化學邊界也是電容與電池。理解神經訊號前，必須先理解這層薄膜如何儲存電荷與化學勢。

The membrane is also an electrical component: its hydrophobic core blocks ions, and a thickness of only about four to five nanometres sustains tens of millivolts, corresponding to fields of order ten million volts per metre. Ion channels provide selective pathways and pumps use ATP to build gradients, so the membrane is simultaneously a chemical boundary, a capacitor, and a battery. Understanding neural signals requires first understanding how this thin film stores charge and chemical potential.

```mermaid
stateDiagram-v2
    [*] --> Dispersed: lipids in water
    Dispersed --> Micelle: high curvature preference
    Dispersed --> BilayerSheet: cylindrical packing
    BilayerSheet --> Vesicle: edge energy drives closure
    Vesicle --> Fused: fusion proteins / triggers
    Vesicle --> Endocytosed: curvature plus actin
    Fused --> [*]
    Endocytosed --> [*]
```

## Deep Dive 3：擴散、運輸與低雷諾數游泳

擴散源於隨機碰撞，愛因斯坦關係把擴散係數連到遷移率與熱能，斯托克斯定律再把遷移率連到球形粒子在黏性流體中的阻力。粒子越小、溫度越高、黏度越低，擴散越快。細胞質不是稀溶液，擁擠與結合會使有效擴散變慢且可能呈次擴散，因此體外量到的擴散係數不能未經修正搬進細胞。

Diffusion arises from random collisions; the Einstein relation connects the diffusion coefficient to mobility and thermal energy, and Stokes' law connects mobility to drag on a sphere in a viscous fluid. Smaller particles, higher temperature, and lower viscosity mean faster diffusion. Cytoplasm is not a dilute solution—crowding and binding slow effective diffusion and can make it subdiffusive—so in vitro diffusion coefficients cannot be transferred into cells without correction.

$$D=\frac{k_BT}{6\pi\eta r},\qquad \mathbf{J}=-D\nabla c$$

菲克定律描述通量正比於濃度梯度負方向，連續性方程再給出擴散方程。反應—擴散系統可形成圖案，如胚胎發育中的形態發生素梯度與圖靈圖案；關鍵在於產生、降解與擴散速率的平衡決定長度尺度。局部降解能把廣泛產生的訊號限制在小範圍，支架與相分離也能改變有效濃度。

Fick's law states that flux is proportional to the negative concentration gradient, and the continuity equation then gives the diffusion equation. Reaction–diffusion systems can form patterns, such as morphogen gradients and Turing patterns in development; the balance of production, degradation, and diffusion sets the length scale. Local degradation confines a broadly produced signal, while scaffolds and phase separation change effective concentrations.

當距離增大，擴散時間以平方增長，主動運輸便變得必要。驅動蛋白沿微管把囊泡送往細胞外圍，動力蛋白多往中心運輸，肌球蛋白沿肌動蛋白工作；這些馬達把 ATP 循環轉化為定向步進，避免貨物只靠隨機行走。運輸系統的可靠性來自多馬達合作、軌道極性與貨物調節，而不是單一馬達永不脫軌。

As distance grows, diffusion time grows quadratically and active transport becomes necessary. Kinesins carry vesicles toward the cell periphery along microtubules, dyneins mostly transport toward the centre, and myosins work along actin; these motors convert ATP cycles into directed stepping so cargo need not rely on random walks. Reliability comes from multiple motors cooperating, track polarity, and cargo regulation, not from a single motor never detaching.

細菌游泳處於低雷諾數，慣性可忽略，停止推動便幾乎立刻停止，沒有滑行。扇貝定理指出，互易運動在這種環境不能產生淨位移，因為時間反演後軌跡重演；細菌用旋轉螺旋鞭毛、真核纖毛用非對稱擺動來打破互易性。微型機器人與藥物載體若要在體液中游泳，也必須遵守同一物理限制。

Bacterial swimming is at low Reynolds number, where inertia is negligible and motion stops almost immediately when thrust stops, with no coasting. The scallop theorem states that reciprocal motion cannot produce net displacement in this regime because reversing time retraces the path; bacteria use rotating helical flagella and eukaryotic cilia use asymmetric beating to break reciprocity. Microrobots and drug carriers swimming in body fluids must obey the same physical constraint.

$$Re=\frac{\rho vL}{\eta}$$

## Deep Dive 4：分子馬達、肌肉與細胞骨架力學

分子馬達是把化學循環與機械步進耦合的酶。驅動蛋白每水解一個 ATP 大致前進八納米，與微管蛋白二聚體重複長度相符；肌球蛋白在肌肉中以橫橋循環拉動肌動蛋白，單頭力約數皮牛頓，許多頭並行產生宏觀張力。馬達不是靠 ATP 爆炸推一把，而是靠構象狀態改變結合親和力與槓桿臂角度，整流布朗運動。

Molecular motors are enzymes coupling a chemical cycle to mechanical stepping. Kinesin advances roughly eight nanometres per ATP hydrolysed, matching the tubulin dimer repeat; myosin pulls actin through a cross-bridge cycle in muscle, each head producing a few piconewtons while many heads in parallel generate macroscopic tension. Motors do not work by an ATP explosion pushing once; conformational states change binding affinity and lever-arm angle, rectifying Brownian motion.

$$W_{step}\approx F_{stall}d,\qquad \eta_{motor}\sim\frac{F d}{|\Delta G_{ATP}|}$$

若失速力約六皮牛頓、步長八納米，單步機械功約四十八皮牛頓納米，與細胞條件下 ATP 自由能的量級相近，顯示馬達效率可以很高，但實際效率依負載與速度而變。接近失速時速度趨近零，功率也趨近零；無負載時速度快但做功少。討論效率必須同時指定力、速度與 ATP 消耗速率，否則百分比沒有意義。

If stall force is about $6\ \mathrm{pN}$ and step size $8\ \mathrm{nm}$, mechanical work per step is about $48\ \mathrm{pN\,nm}$, comparable to ATP free energy under cellular conditions, showing motors can be highly efficient, though actual efficiency depends on load and speed. Near stall, velocity and hence power approach zero; unloaded, speed is high but work is small. Efficiency claims must specify force, velocity, and ATP consumption rate together, or a percentage is meaningless.

細胞骨架提供軌道與力學網絡。肌動蛋白絲有極性並可快速聚合，微管有動態不穩定性，隔膜絲提供抗拉強度；交聯蛋白把絲連成網絡，使細胞呈現頻率依賴的黏彈性。短時間拉伸像彈性固體，長時間則因重塑而流動，這種時間尺度分離讓細胞既能維持形狀又能遷移與分裂。

The cytoskeleton provides tracks and a mechanical network. Actin filaments are polar and polymerize rapidly, microtubules show dynamic instability, and intermediate filaments provide tensile strength; crosslinkers connect filaments into networks giving frequency-dependent viscoelasticity. On short timescales cells respond like elastic solids, while over long times remodelling lets them flow—a separation of timescales letting cells maintain shape yet migrate and divide.

生物力學把分子力放大到組織尺度。肌肉的力—長度與力—速度關係、骨骼的槓桿與應力集中、血管壁的拉普拉斯定律，都可用力學分析並指導康復與假肢設計。可是活組織會生長、重塑並感測力，材料參數本身隨負載歷史改變；把組織當被動材料只是第一近似，力生物學研究正是補上細胞如何把力轉成生化訊號。

Biomechanics scales molecular force up to tissues. Muscle force–length and force–velocity relations, skeletal levers and stress concentrations, and Laplace's law for vessel walls can all be analysed mechanically to guide rehabilitation and prosthesis design. But living tissue grows, remodels, and senses force, so material parameters change with loading history; treating tissue as passive material is only a first approximation, and mechanobiology studies how cells convert force into biochemical signals.

```mermaid
graph LR
    A[ATP binding] --> B[Conformational change]
    B --> C[Power stroke / step]
    C --> D[Hydrolysis]
    D --> E[Phosphate release]
    E --> F[Detachment or reset]
    F --> A
    C --> G[Mechanical work]
    D --> H[Heat dissipation]
```

## Deep Dive 5：神經、離子通道與生物成像

神經元膜電位由離子梯度與選擇性通透性共同決定。鈉鉀泵把鈉排出、鉀帶入，靜息時膜對鉀較通透，膜電位因此接近鉀平衡電位但不完全等於它。奈恩斯特方程給出單一離子的平衡電位，Goldman 方程則在多離子通透下加權，解釋靜息電位為何介於不同離子的平衡電位之間。

Neuronal membrane potential is set jointly by ion gradients and selective permeability. The sodium–potassium pump expels sodium and imports potassium, and at rest the membrane is more permeable to potassium, so potential lies near but not exactly at the potassium equilibrium potential. The Nernst equation gives one ion's equilibrium potential, while the Goldman equation weights multiple permeabilities, explaining why resting potential lies between different ions' equilibrium potentials.

$$V_{Nernst}=\frac{k_BT}{ze}\ln\frac{c_{out}}{c_{in}},\qquad I=g(V-V_{rev})$$

動作電位是主動、可再生的電脈衝。去極化打開電壓門控鈉通道，鈉內流造成更多去極化，形成正反饋；隨後鈉通道失活、鉀通道打開，鉀外流使膜復極化。Hodgkin–Huxley 模型用門控變量描述這些電導的時間依賴性，成功預測波形與傳播，成為計算神經科學的基石。髓鞘降低電容與漏電，使訊號在郎飛結之間跳躍傳導而加速。

The action potential is an active, regenerative electrical pulse. Depolarization opens voltage-gated sodium channels, sodium influx causes more depolarization in positive feedback; then sodium channels inactivate and potassium channels open, potassium efflux repolarizing the membrane. The Hodgkin–Huxley model describes these time-dependent conductances with gating variables, successfully predicting waveform and propagation and becoming a foundation of computational neuroscience. Myelin lowers capacitance and leak, letting signals jump between nodes of Ranvier and travel faster.

$$C_m\frac{dV}{dt}=I_{ext}-\bar{g}_{Na}m^3h(V-V_{Na})-\bar{g}_{K}n^4(V-V_K)-g_L(V-V_L)$$

成像方法決定我們能看見哪個尺度。光學顯微鏡受衍射限制，約二百納米量級，熒光標記提供分子特異性；超解析方法利用單分子定位或受激發射損耗突破衍射極限。電子顯微鏡解析度更高，卻通常需要固定或冷凍樣品；冷凍電鏡可在近天然狀態解析大分子複合體。選擇方法時要同時考慮解析度、時間速度、活細胞相容性與標記擾動。

Imaging methods decide which scale we can see. Optical microscopy is diffraction-limited to roughly two hundred nanometres, with fluorescent labels providing molecular specificity; super-resolution methods use single-molecule localization or stimulated emission depletion to beat the diffraction limit. Electron microscopy reaches higher resolution but usually needs fixed or frozen samples; cryo-EM resolves macromolecular complexes in near-native states. Choosing a method means weighing resolution, speed, live-cell compatibility, and label perturbation together.

單分子力譜與熒光共振能量轉移補上動力學資訊。光鑷可拉伸 DNA 與蛋白質並量測皮牛頓力，磁鑷可施加扭矩研究拓撲，FRET 用供體與受體距離改變的熒光效率報告構象變化。這些方法把平均結構轉化為軌跡、停留時間與自由能差，正是生物物理區別於純結構描述之處。

Single-molecule force spectroscopy and fluorescence resonance energy transfer add dynamical information. Optical tweezers stretch DNA and proteins while measuring piconewton forces, magnetic tweezers apply torque to study topology, and FRET reports conformational change through distance-dependent fluorescence efficiency. These methods convert average structure into trajectories, dwell times, and free-energy differences—exactly where biological physics goes beyond purely structural description.

```mermaid
flowchart LR
    A[Resting potential] --> B{Stimulus above threshold?}
    B -->|No| A
    B -->|Yes| C[Na channels open]
    C --> D[Rapid depolarization]
    D --> E[Na inactivation]
    E --> F[K channels open]
    F --> G[Repolarization]
    G --> H[Refractory period]
    H --> A
```

## 細胞統計物理與噪聲 Statistical Physics of Cells

細胞內許多分子拷貝數很低，基因表達因此有固有噪聲：轉錄以爆發形式發生，蛋白質數目在同基因細胞間差異顯著。噪聲不全是缺陷，它可產生表型多樣性、幫助群體應對環境變化，也可被反饋與冗餘抑制。量測噪聲時要區分內在噪聲與外在噪聲，前者來自同一基因的隨機反應，後者來自細胞間共享環境差異。

Many molecules exist in low copy numbers inside cells, so gene expression is intrinsically noisy: transcription occurs in bursts and protein numbers vary markedly among genetically identical cells. Noise is not purely a defect—it can generate phenotypic diversity, help populations survive environmental change, and be suppressed by feedback and redundancy. Measuring noise requires separating intrinsic noise from stochastic reactions of one gene and extrinsic noise from shared cellular environment differences.

化學主方程描述分子數機率如何隨反應事件演化，Gillespie 演算法可精確抽樣這類隨機軌跡。當拷貝數大時，確定性微分方程足夠；當拷貝數小或系統接近閾值時，隨機性可改變命運，例如噬菌體溶原與裂解的選擇。模型選擇因此取決於拷貝數與非線性強度，而不是研究者偏好。

The chemical master equation describes how probabilities of molecule numbers evolve with reaction events, and the Gillespie algorithm samples such stochastic trajectories exactly. With large copy numbers, deterministic differential equations suffice; with small numbers or near thresholds, stochasticity can change fate, as in phage lysogeny versus lysis. Model choice therefore depends on copy number and nonlinearity, not researcher preference.

隨機熱力學把功、熱與熵推廣到小系統與單條軌跡，漲落定理指出負熵產生軌跡不是不可能，只是機率被指數抑制。這為分子馬達效率與資訊處理成本提供嚴格框架，也提醒我們第二定律是統計陳述。麥克斯韋妖與資訊熱力學進一步顯示，量測、記憶與擦除都與能量成本相連。

Stochastic thermodynamics extends work, heat, and entropy to small systems and single trajectories; fluctuation theorems state that negative entropy-production trajectories are not impossible, only exponentially suppressed. This gives a rigorous frame for motor efficiency and information-processing costs and reminds us the second law is statistical. Maxwell's demon and information thermodynamics further show that measurement, memory, and erasure all carry energetic costs.

```mermaid
pie title Energy budget comparison in pN nm
    "Thermal kBT" : 4
    "Motor step work" : 48
    "ATP cellular free energy" : 80
    "Visible photon" : 400
```

## 詳解 1：DNA 持久長度與彎曲能估算

雙鏈 DNA 的鹼基堆積與糖磷酸骨架限制局部彎曲，方向相關性衰減長度約五十納米；單鏈 DNA 缺乏穩定堆積，持久長度約一至二納米。把長度為一百五十鹼基對、約五十一納米的 DNA 繞核小體彎曲半徑約五納米的圓弧，用蠕蟲鏈能量估算，彎曲成本約為持久長度乘長度再除以二倍半徑平方，乘上熱能，得到約五十一乘五十除以五十，約五十一倍熱能。這說明核小體形成必須靠組蛋白與 DNA 的多處靜電及氫鍵作用補償，單靠 DNA 自發彎曲不可能。

Base stacking and the sugar-phosphate backbone restrict local bending in double-stranded DNA, giving a directional correlation length of about $50\ \mathrm{nm}$; single-stranded DNA lacks stable stacking and has a persistence length of roughly one to two nanometres. Bending about $51\ \mathrm{nm}$ of DNA around a nucleosome radius of about $5\ \mathrm{nm}$, the worm-like chain estimate gives cost near $\ell_p L/(2R^2)$ times $k_BT$, about $50\times51/(2\times25)\approx51\,k_BT$. Nucleosome formation must therefore be repaid by many histone–DNA electrostatic and hydrogen-bonding contacts; spontaneous DNA bending alone cannot do it.

$$E_{bend}\approx\frac{k_BT\ell_p L}{2R^2}\approx51\,k_BT$$

## 詳解 2：蛋白質摺疊漏斗與 Levinthal 悖論

若一百個殘基每個有三種構象，總數為三的一百次方，約五乘十的四十七次方，逐一搜尋不可能。漏斗地形中，局部螺旋與摺疊片先形成，疏水殘基塌縮降低自由能並限制後續搜尋，鏈沿多條路徑下坡而非隨機枚舉。若摺疊時間為一毫秒，過渡態屏障可用速率公式反推，嘗試頻率取每秒一百萬次時，屏障約為熱能乘以一千的自然對數，約七倍熱能，數量級合理。錯誤摺疊陷阱則是漏斗側壁的局部極小，逃逸需要熱漲落或分子伴侶主動重塑。

If each of one hundred residues had three conformations, the total would be $3^{100}\approx5\times10^{47}$, impossible to search exhaustively. In a funnel landscape, local helices and sheets form first and hydrophobic collapse lowers free energy while constraining later search, so the chain descends along many paths rather than enumerating randomly. For folding in one millisecond with an attempt frequency of $10^6\ \mathrm{s^{-1}}$, the barrier inferred from rate theory is $k_BT\ln(1000)\approx7\,k_BT$, a reasonable magnitude. Misfolded traps are local minima on the funnel wall, escaped by thermal fluctuation or chaperone-driven remodelling.

$$k=k_0 e^{-\Delta G^\ddagger/(k_BT)},\qquad \Delta G^\ddagger=k_BT\ln\frac{k_0}{k}$$

## 詳解 3：脂質雙層自組裝與臨界膠束濃度

磷脂尾巴暴露於水會迫使水分子形成較有序的水合層，熵成本高；聚集後尾巴互相接觸、水被釋放，總自由能下降。頭部面積約零點七平方納米、尾巴體積與長度使堆積參數接近一，偏好近平面雙層而非高曲率膠束。雙層邊緣暴露疏水尾巴，線張力驅使片層封閉成囊泡；封閉要付彎曲能，卻消除邊緣能，囊泡越大邊緣節省越占優勢。臨界膠束濃度反映單體化學勢與聚集體化學勢相等，濃度低於此值時單體占優，高於此值多餘分子進入聚集體。

Exposing lipid tails to water forces water into more ordered hydration layers at high entropic cost; aggregation lets tails contact each other and releases water, lowering total free energy. A headgroup area near $0.7\ \mathrm{nm^2}$ with typical tail volume and length gives a packing parameter near one, favouring near-planar bilayers over high-curvature micelles. Bilayer edges expose hydrophobic tails, so line tension drives sheets to close into vesicles; closure costs bending energy but removes edge energy, and larger vesicles favour closure more. The critical micelle concentration marks equality of monomer and aggregate chemical potentials; below it monomers dominate, above it extra molecules enter aggregates.

$$\mu_{monomer}=\mu^\circ+k_BT\ln c,\qquad \mu_{monomer}=\mu_{aggregate}\ \text{at CMC}$$

## 詳解 4：細菌低雷諾數與扇貝定理

取細菌長度二微米、速度二十微米每秒、水密度一千公斤每立方米、黏度一毫帕秒，雷諾數等於密度乘速度乘長度除以黏度，約四乘十的負五次方，遠小於一。黏性力完全主導，流場方程近似線性且時間可逆，互易開合在去程與回程產生相反位移而抵消。旋轉螺旋鞭毛的運動不是互易的，旋轉方向反轉會反轉推力；細菌以順時針與逆時針切換造成翻滾與直行，實現趨化搜尋。

For a bacterium of length $2\ \mathrm{\mu m}$ swimming at $20\ \mathrm{\mu m\,s^{-1}}$ in water of density $1000\ \mathrm{kg\,m^{-3}}$ and viscosity $1\ \mathrm{mPa\,s}$, the Reynolds number is $\rho vL/\eta\approx4\times10^{-5}$, far below one. Viscous forces dominate completely, the flow equations are nearly linear and time-reversible, and reciprocal opening and closing produce cancelling displacements. A rotating helical flagellum is non-reciprocal, and reversing rotation reverses thrust; bacteria switch rotation direction to tumble and run, enabling chemotactic search.

$$Re=\frac{(1000)(2\times10^{-5})(2\times10^{-6})}{10^{-3}}=4\times10^{-5}$$

## 詳解 5：離子通道電流與反轉電位

單通道電導取二十皮西門子，膜電位負七十毫伏、反轉電位零毫伏時，電流等於電導乘電壓差，約負一點四皮安，負號表示內向電流。換算離子通量，電流除以基本電荷，約每秒八百七十萬個單價離子，顯示單一通道已能快速改變局部離子濃度。選擇性來自孔道中脫水成本與配位氧原子的補償平衡，鉀通道能讓鉀通過卻排斥較小的鈉，證明尺寸篩選不是唯一機制。

With single-channel conductance $20\ \mathrm{pS}$, membrane potential $-70\ \mathrm{mV}$, and reversal potential $0\ \mathrm{mV}$, current is $g(V-V_{rev})\approx-1.4\ \mathrm{pA}$, the sign indicating inward current. Dividing by elementary charge gives about $8.7\times10^6$ monovalent ions per second, showing one channel can rapidly change local ion concentration. Selectivity comes from the balance between dehydration cost and compensation by coordinating oxygens in the pore; potassium channels pass potassium while excluding smaller sodium, proving size sieving is not the only mechanism.

$$I=(20\times10^{-12}\ \mathrm{S})(-0.070\ \mathrm{V})=-1.4\times10^{-12}\ \mathrm{A}$$

```mermaid
graph TD
    A[Ion gradient] --> B[Nernst potential]
    B --> C[Driving force V minus Vrev]
    C --> D[Channel conductance]
    D --> E[Ion current]
    E --> F[Membrane voltage change]
    F --> G[Voltage-gated channels]
    G --> D
```

## 詳解 6：ATP 循環與馬達效率

ATP 的作用不只是釋放能量，而是依序改變馬達與軌道的結合親和力，使步進方向被整流。驅動蛋白失速力六皮牛頓、步長八納米，單步功四十八皮牛頓納米；細胞 ATP 自由能約每莫耳五十千焦，換算單分子約八十三皮牛頓納米，效率上限約百分之五十八。實際工作點若力三皮牛頓、速度每秒八百納米，功率為二千四百皮牛頓納米每秒，每秒消耗一百個 ATP 時輸入功率八千三百，效率約百分之二十九。肌球蛋白橫橋循環中，ATP 結合使肌球蛋白脫離肌動蛋白，水解使頭部復位，磷酸釋放伴隨力量衝程，次序本身就是機制。

ATP does not merely release energy; it sequentially changes motor–track binding affinity so stepping direction is rectified. Kinesin stall force $6\ \mathrm{pN}$ times step $8\ \mathrm{nm}$ gives $48\ \mathrm{pN\,nm}$ of work per step; cellular ATP free energy near $50\ \mathrm{kJ\,mol^{-1}}$ is about $83\ \mathrm{pN\,nm}$ per molecule, an efficiency ceiling near $58\%$. At an operating point of $3\ \mathrm{pN}$ and $800\ \mathrm{nm\,s^{-1}}$, power output is $2400\ \mathrm{pN\,nm\,s^{-1}}$; consuming one hundred ATP per second inputs $8300$, for about $29\%$ efficiency. In the myosin cross-bridge cycle, ATP binding detaches myosin from actin, hydrolysis re-cocks the head, and phosphate release accompanies the power stroke—the ordering itself is the mechanism.

$$\Delta G_{ATP}\approx\frac{50\,000\ \mathrm{J\,mol^{-1}}}{6.022\times10^{23}}\approx8.3\times10^{-20}\ \mathrm{J}\approx83\ \mathrm{pN\,nm}$$

## 詳解 7：血液剪切稀化與血管流動

血液是紅血球懸浮液，低剪切時紅血球聚集形成緡錢狀結構，有效黏度高；高剪切時聚集被拆散、細胞變形並取向，黏度下降。血漿黏度約一點二毫帕秒，全血在高剪切下約三至四毫帕秒，低剪切可高得多。用泊肅葉定律估算半徑一毫米、長十厘米血管在壓降一千帕下的流量，黏度取三點五毫帕秒，流量約每秒二點二毫升；若黏度加倍，流量減半。微血管中紅血球直徑與血管相近，連續流體近似失效，必須考慮細胞變形與無細胞層。

Blood is a red-cell suspension: at low shear, red cells aggregate into rouleaux and effective viscosity is high; at high shear, aggregates break up and cells deform and align, lowering viscosity. Plasma viscosity is about $1.2\ \mathrm{mPa\,s}$, whole blood about $3$–$4\ \mathrm{mPa\,s}$ at high shear and much higher at low shear. Poiseuille's law for a vessel of radius $1\ \mathrm{mm}$, length $10\ \mathrm{cm}$, and pressure drop $1000\ \mathrm{Pa}$ with viscosity $3.5\ \mathrm{mPa\,s}$ gives flow near $2.2\ \mathrm{mL\,s^{-1}}$; doubling viscosity halves flow. In capillaries, red-cell diameter rivals vessel diameter, continuum approximation fails, and cell deformation plus the cell-free layer must be considered.

$$Q=\frac{\pi R^4\Delta P}{8\eta L}\approx2.2\times10^{-6}\ \mathrm{m^3\,s^{-1}}$$

## 詳解 8：Hodgkin–Huxley 動作電位

靜息電位約負七十毫伏，去極化至閾值附近時鈉通道活化門快速打開，鈉內流形成正反饋，膜電位衝向鈉平衡電位附近，峰值約正三十毫伏。鈉失活門較慢關閉、鉀通道延遲打開，鉀外流使膜復極化甚至短暫超極化。不應期來自鈉通道失活與鉀電導仍高，限制最高放電頻率並保證傳播方向。膜電容約每平方厘米一微法，電壓改變一百毫伏需要每平方厘米十的負七次方庫侖，換算約每平方微米六千個單價離子，說明動作電位只移動極少比例的總離子。

Resting potential is about $-70\ \mathrm{mV}$; depolarization near threshold rapidly opens sodium activation gates, sodium influx forms positive feedback, and voltage rushes toward the sodium equilibrium potential, peaking near $+30\ \mathrm{mV}$. Slower sodium inactivation and delayed potassium opening then let potassium efflux repolarize and briefly hyperpolarize the membrane. The refractory period, from sodium inactivation and still-high potassium conductance, limits maximum firing rate and ensures propagation direction. Membrane capacitance near $1\ \mathrm{\mu F\,cm^{-2}}$ means a $100\ \mathrm{mV}$ swing needs $10^{-7}\ \mathrm{C\,cm^{-2}}$, about six thousand monovalent ions per square micrometre, so an action potential moves only a tiny fraction of total ions.

$$Q=C_m\Delta V=(10^{-6}\ \mathrm{F\,cm^{-2}})(0.1\ \mathrm{V})=10^{-7}\ \mathrm{C\,cm^{-2}}$$

## 詳解 9：擴散時間與主動運輸的必要性

半徑二納米的蛋白質在水中，黏度一毫帕秒，斯托克斯—愛因斯坦公式給出擴散係數約每秒一百一十平方微米，細胞質擁擠下可能降至每秒十平方微米量級。擴散十微米所需時間約距離平方除以六倍擴散係數，取十平方微米每秒得約一點七秒；擴散一毫米則約四點六小時，擴散一米約五百年。這組估算直接解釋為何細胞內短程訊號可用擴散，軸突長程運輸需要馬達，而全身運輸需要血液循環。

A protein of radius $2\ \mathrm{nm}$ in water of viscosity $1\ \mathrm{mPa\,s}$ has Stokes–Einstein diffusion coefficient near $110\ \mathrm{\mu m^2\,s^{-1}}$, falling to order $10\ \mathrm{\mu m^2\,s^{-1}}$ in crowded cytoplasm. Diffusing $10\ \mathrm{\mu m}$ takes about $L^2/(6D)\approx1.7\ \mathrm{s}$ at that value; diffusing one millimetre takes about $4.6$ hours, and one metre about five centuries. This estimate directly explains why short-range intracellular signalling can use diffusion, axonal long-range transport needs motors, and whole-body transport needs blood circulation.

$$D=\frac{4.1\ \mathrm{pN\,nm}}{6\pi(10^{-3}\ \mathrm{Pa\,s})(2\times10^{-9}\ \mathrm{m})}\approx1.1\times10^{-10}\ \mathrm{m^2\,s^{-1}}$$

## 詳解 10：熱能尺度、結合親和力與測量噪聲

熱能四點一皮牛頓納米設定分子力的尺度：結合自由能若為十倍熱能，解離常數約為摩爾濃度乘以負十次方指數，約四十五微摩爾；若為二十倍熱能，解離常數約兩納摩爾。親和力每增加約二點三倍熱能，解離常數下降十倍，這是藥物設計中自由能差與效價關係的來源。光鑷中微米珠的熱漲落均方根位移由陷阱剛度決定，剛度零點一皮牛頓每納米時位移約六點四納米，量測皮牛頓力必須平均或校準這類噪聲。熒光定位精度同樣受光子數限制，收集越多光子，質心估計越準，超解析成像本質上是統計估計問題。

Thermal energy of $4.1\ \mathrm{pN\,nm}$ sets molecular force scales: a binding free energy of $10\,k_BT$ gives a dissociation constant near $e^{-10}\ \mathrm{M}\approx45\ \mathrm{\mu M}$, while $20\,k_BT$ gives about $2\ \mathrm{nM}$. Each additional $2.3\,k_BT$ of affinity lowers the dissociation constant tenfold, the origin of the free-energy–potency relation in drug design. In optical tweezers, root-mean-square thermal displacement of a bead in a trap of stiffness $0.1\ \mathrm{pN\,nm^{-1}}$ is about $6.4\ \mathrm{nm}$, so measuring piconewton forces requires averaging or calibrating this noise. Fluorescence localization precision is likewise photon-limited; more photons sharpen the centroid estimate, making super-resolution imaging fundamentally a statistical estimation problem.

$$K_d=(1\ \mathrm{M})e^{\Delta G^\circ/(k_BT)},\qquad \langle x^2\rangle=\frac{k_BT}{\kappa}$$

## 生物力學與成像整合 Biomechanics and Imaging Integration

骨骼肌把肌節的分子滑動放大為關節力矩，槓桿臂決定力量與速度的取捨：肌腱附著點離關節近時速度優勢大但力量小，離得遠時相反。步態分析結合力台、動作捕捉與肌電圖，可反推關節力矩與肌肉活化，指導康復訓練。可是反問題不唯一，多組肌肉力可產生同一淨力矩，需要最佳化假設與生理約束，模型結論必須報告不確定性。

Skeletal muscle amplifies sarcomere molecular sliding into joint torque, and lever arms set the force–velocity trade-off: tendon attachment near a joint favours speed over force, farther attachment the reverse. Gait analysis combining force plates, motion capture, and electromyography infers joint torques and muscle activation to guide rehabilitation. But the inverse problem is non-unique—many muscle-force sets give the same net torque—so optimization assumptions and physiological constraints are needed and conclusions must report uncertainty.

醫學成像同樣是物理與統計的結合。磁共振成像利用核自旋在磁場中的進動與弛豫，超聲利用聲阻抗差反射，電腦斷層利用 X 射線衰減，正電子斷層利用湮滅光子定位。解析度、對比度、輻射劑量與掃描時間互相取捨，沒有一種模態在所有方面最優；生物物理訓練的價值，正是能用信噪比與衰減定律量化這些取捨。

Medical imaging likewise combines physics and statistics. Magnetic resonance imaging uses nuclear spin precession and relaxation in magnetic fields, ultrasound uses reflections from acoustic impedance differences, computed tomography uses X-ray attenuation, and positron emission tomography localizes annihilation photons. Resolution, contrast, radiation dose, and scan time trade against each other and no modality wins on every axis; biological physics training lets one quantify these trade-offs with signal-to-noise and attenuation laws.

$$I=I_0e^{-\mu x},\qquad \tau_{wall}=\frac{Pr}{h}$$

血管壁應力可用拉普拉斯定律估算，壓力一百二十毫米汞柱約十六千帕，半徑一厘米、壁厚一毫米時壁應力約一百六十千帕。動脈瘤半徑增大而壁變薄時應力急升，解釋破裂風險的非線性；支架與人工血管設計必須同時考慮力學強度、順應性匹配與血流動力學，單看材料強度不足以預測臨床表現。

Vessel-wall stress can be estimated by Laplace's law: pressure $120\ \mathrm{mmHg}$ is about $16\ \mathrm{kPa}$, and with radius $1\ \mathrm{cm}$ and wall thickness $1\ \mathrm{mm}$, wall stress is about $160\ \mathrm{kPa}$. When an aneurysm radius grows and its wall thins, stress rises sharply, explaining nonlinear rupture risk; stent and graft design must jointly consider mechanical strength, compliance matching, and haemodynamics, since material strength alone cannot predict clinical performance.

## 學習路線與自測 Study Route and Self-Check

建議學習次序是先掌握熱能、擴散與自由能，再進入聚合物與膜，接著馬達與神經，最後把力學與成像整合。每學一個主題，都應親手做一次數量級估算、畫一次自由能或電路圖、並設計一個能區分兩個模型的實驗。自測時若只能背出名詞而不能預測參數改變的方向，表示理解仍停留在表面，需要回到公式與單位檢查。

A suggested study order is thermal energy, diffusion, and free energy first, then polymers and membranes, then motors and neurons, and finally integrated mechanics and imaging. For each topic, do one order-of-magnitude estimate by hand, draw one free-energy or circuit diagram, and design one experiment distinguishing two models. If self-testing yields only vocabulary without predicting how parameters change outcomes, understanding is still superficial and one should return to equations and unit checks.

- 能否不用查表估算室溫熱能、蛋白質擴散係數與奈恩斯特電位？ / Can you estimate room-temperature thermal energy, a protein diffusion coefficient, and a Nernst potential without looking them up?
- 能否解釋持久長度、彎曲剛度與光鑷力—伸長曲線的關係？ / Can you explain the relation among persistence length, bending rigidity, and optical-tweezer force–extension curves?
- 能否由 ATP 自由能與馬達步長估算失速力上限？ / Can you estimate an upper bound on stall force from ATP free energy and motor step size?
- 能否畫出動作電位中鈉鉀電導的時間次序並解釋不應期？ / Can you sketch the timing of sodium and potassium conductances in an action potential and explain the refractory period?
- 能否為一個成像問題在解析度、速度、劑量與活細胞相容性之間做取捨？ / Can you trade off resolution, speed, dose, and live-cell compatibility for an imaging problem?

```mermaid
timeline
    title Milestones in biological physics
    1905 : Einstein Brownian motion
    1952 : Hodgkin and Huxley action potential model
    1972 : Singer and Nicolson fluid mosaic
    1977 : Purcell low Reynolds number life
    1997 : Single-molecule motor stepping observed
    2014 : Super-resolution microscopy Nobel Prize
```

## References 參考文獻

- Einstein (1905), On the motion of small particles suspended in a stationary liquid required by the molecular-kinetic theory of heat, Annalen der Physik.
- Hodgkin (1952) and Huxley (1952), A quantitative description of membrane current and its application to conduction and excitation in nerve, Journal of Physiology.
- Singer (1972) and Nicolson (1972), The fluid mosaic model of the structure of cell membranes, Science.
- Helfrich (1973), Elastic properties of lipid bilayers, Zeitschrift für Naturforschung C.
- Anfinsen (1973), Principles that govern the folding of protein chains, Science.
- Purcell (1977), Life at low Reynolds number, American Journal of Physics.
- Berg (1993), Random Walks in Biology, Princeton University Press.
- Howard (2001), Mechanics of Motor Proteins and the Cytoskeleton, Sinauer Associates.
- Phillips (2012), Physical Biology of the Cell, second edition, Garland Science.
- Nelson (2014), Biological Physics: Energy, Information, Life, updated edition, W. H. Freeman.
