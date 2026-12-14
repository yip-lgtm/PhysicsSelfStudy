# PHYS — Electricity and Magnetism I (cross-listed)

> **HKUST PHYS 3033 · Minor in Physics restricted elective（跨列課程）| 中級程度，需要先修物理與微積分**

電磁學 I 是從「電荷互相推拉」走向「場如何儲存能量、傳遞動量並受邊界塑造」的關鍵一步。本課程以靜電學為起點，經拉普拉斯與泊松方程、電介質極化，進入靜磁學，最後把法拉第感應與位移電流拼成麥克斯韋方程組的完整圖像；它要求的不只是代入公式，而是能判斷對稱性、選對邊界條件，並檢查近似在何時失效。

Electromagnetism I is the step from "charges push and pull each other" to "how fields store energy, carry momentum, and are shaped by boundaries." The course begins with electrostatics, passes through the Laplace and Poisson equations and dielectric polarization, enters magnetostatics, and finally assembles Faraday induction and the displacement current into the full picture of Maxwell's equations; it demands not merely substituting into formulas, but judging symmetry, choosing the right boundary conditions, and checking when an approximation breaks down.

先修的微積分在這裏不是裝飾：散度把「場線從哪裏生出」量化，旋度把「場沿小迴路的環流」量化，線積分與面積分則把電勢差、磁通量等可量測量與局域場連起來。向量分析若不熟，後面每條定律都會變成背誦；若熟練，高斯定律、安培定律與法拉第定律其實是同一種語言的三種句子。

The prerequisite calculus is not decoration here: divergence quantifies where field lines are born, curl quantifies circulation around a small loop, and line and surface integrals connect measurable quantities such as potential difference and magnetic flux to the local field. Without fluency in vector analysis every later law becomes memorization; with it, Gauss's law, Ampère's law, and Faraday's law are three sentences in a single language.

本檔案的組織方式是先給雙語術語地圖，再提煉專家共用的心智模型與真正有爭議之處，然後用十個深度問題檢驗理解，最後以五個深度探討和十道附計算的詳解把概念落到紙面。讀者應邊讀邊算，因為電磁學的直覺大多來自親手檢查數量級、方向與極限情形，而不是來自看懂別人的推導。

This file is organized by first giving a bilingual terminology map, then distilling the mental models experts share and the points of genuine dispute, then testing understanding with ten deep questions, and finally grounding the concepts on paper through five deep dives and ten worked solutions with calculations. Readers should calculate while reading, because intuition in electromagnetism mostly comes from personally checking orders of magnitude, directions, and limiting cases, not from following someone else's derivation.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Symbol / 單位 | Physical meaning / 物理意義 |
|---|---|---|---|
| Electric charge | 電荷 | $q$, C | 場的源；守恆且量子化 |
| Coulomb's law | 庫侖定律 | $F=kq_1q_2/r^2$ | 靜止點電荷間的平方反比力 |
| Electric field | 電場 | $\mathbf{E}$, V/m | 單位正試探電荷所受的力 |
| Electric potential | 電勢 | $V$, V | 單位電荷的電勢能；標量 |
| Electric flux | 電通量 | $\Phi_E$, V·m | 穿過曲面的電場分量總和 |
| Gauss's law | 高斯定律 | $\oint\mathbf{E}\cdot d\mathbf{A}=Q_{\rm enc}/\varepsilon_0$ | 閉合面通量只由內含電荷決定 |
| Charge density | 電荷密度 | $\rho,\sigma,\lambda$ | 體、面、線電荷分佈 |
| Poisson equation | 泊松方程 | $\nabla^2V=-\rho/\varepsilon_0$ | 有電荷區域的電勢方程 |
| Laplace equation | 拉普拉斯方程 | $\nabla^2V=0$ | 無電荷區域的電勢方程 |
| Boundary condition | 邊界條件 | — | 界面兩側場量必須滿足的接合規則 |
| Conductor | 導體 | — | 靜電平衡時內部電場為零、等勢 |
| Capacitance | 電容 | $C=Q/V$, F | 儲存分離電荷的能力 |
| Dielectric | 電介質 | $\kappa$ | 可極化但不導電的材料 |
| Polarization | 極化強度 | $\mathbf{P}$, C/m² | 單位體積的電偶極矩 |
| Bound charge | 束縛電荷 | $\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$ | 極化在表面或體內留下的等效電荷 |
| Electric displacement | 電位移 | $\mathbf{D}=\varepsilon_0\mathbf{E}+\mathbf{P}$ | 其散度只由自由電荷決定 |
| Electric dipole | 電偶極子 | $\mathbf{p}=q\mathbf{d}$ | 一對等量異號電荷的整體描述 |
| Magnetic field | 磁場 | $\mathbf{B}$, T | 對運動電荷施加洛倫茲力的場 |
| Lorentz force | 洛倫茲力 | $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$ | 電磁力的完整局域表達 |
| Biot–Savart law | 畢奧–薩伐爾定律 | $d\mathbf{B}$ | 電流元產生磁場的積分律 |
| Ampère's law | 安培定律 | $\oint\mathbf{B}\cdot d\mathbf{l}=\mu_0I_{\rm enc}$ | 磁場環流與穿過電流的關係 |
| Magnetic flux | 磁通量 | $\Phi_B$, Wb | 穿過曲面的磁場分量總和 |
| Vector potential | 向量勢 | $\mathbf{A}$, $\mathbf{B}=\nabla\times\mathbf{A}$ | 磁場的勢函數，帶規範自由度 |
| Inductance | 電感 | $L$, H | 電流改變時抵抗磁通變化的程度 |
| Faraday's law | 法拉第定律 | $\mathcal{E}=-d\Phi_B/dt$ | 變磁通產生感應電動勢 |
| Displacement current | 位移電流 | $\varepsilon_0\,\partial\mathbf{E}/\partial t$ | 變電場作為磁場源的項 |
| Maxwell equations | 麥克斯韋方程組 | — | 統一電、磁、光的四條場方程 |
| Poynting vector | 坡印廷向量 | $\mathbf{S}=\mathbf{E}\times\mathbf{H}$ | 電磁能量流密度與方向 |
| Gauge freedom | 規範自由度 | — | 勢可變換而場不變的冗餘 |
| Energy density | 能量密度 | $u=\tfrac12\varepsilon_0E^2$ | 單位體積儲存在場中的能量 |

## 核心心智模型

### 心智模型一：場是局域的媒介，而非超距作用

專家首先把電荷之間的力改寫為兩步：源電荷在周圍空間建立電場，試探電荷只感受自己所在位置的場。這看似多此一舉，卻把「作用如何傳播」變成可研究的問題：場可以攜帶能量與動量，可以在源消失後繼續存在，也正是電磁波成為可能的前提；超距作用的圖像則無法自然容納有限傳播速度。

Experts first rewrite the force between charges in two steps: a source charge establishes an electric field in the surrounding space, and a test charge responds only to the field at its own location. This looks like an extra step, yet it turns "how does the influence propagate" into a researchable question: the field can carry energy and momentum, can persist after the source is gone, and is exactly what makes electromagnetic waves possible; the action-at-a-distance picture cannot naturally accommodate a finite propagation speed.

這個模型還改變了提問方式：不再問「兩個電荷之間發生甚麼」，而是問「空間每一點的場是多少、它如何隨時間演化」。一旦接受場是物理實在，麥克斯韋方程組就不是四條公式的集合，而是一套局域演化律——每一點的場變化只取決於該點附近的場與源。

This model also changes how questions are posed: instead of asking "what happens between two charges," one asks "what is the field at each point of space, and how does it evolve in time." Once the field is accepted as physically real, Maxwell's equations are not a collection of four formulas but a set of local evolution laws — the change of the field at each point depends only on the field and sources nearby.

### 心智模型二：線性與疊加使複雜問題可分解

真空中的電磁學是線性的：兩個源各自產生的場可以直接相加，總場就是向量和。專家因此習慣把連續電荷分佈切成無窮小點電荷、把電流切成電流元，再積分疊加；庫侖定律與畢奧–薩伐爾定律正是這種「切碎再加回」的積分形式，格林函數與鏡像法也都是線性的紅利。

Electromagnetism in vacuum is linear: the fields produced by two sources add directly as vectors. Experts therefore habitually slice a continuous charge distribution into infinitesimal point charges and a current into current elements, then integrate and superpose; Coulomb's law and the Biot–Savart law are precisely the integral forms of this "cut up and add back" strategy, and Green's functions and the method of images are also dividends of linearity.

但線性有邊界：電介質在強場下極化會飽和，鐵磁材料的磁化有遲滯，介質中的本構關係 $\mathbf{D}=\varepsilon\mathbf{E}$ 只是弱場近似。專家使用疊加前會先問材料與場強是否仍在線性區間，這個警覺正是把教科書問題與真實工程分開的地方。

But linearity has limits: polarization saturates in strong fields, magnetization of ferromagnetic materials shows hysteresis, and the constitutive relation $\mathbf{D}=\varepsilon\mathbf{E}$ in a medium is only a weak-field approximation. Before using superposition, experts ask whether the material and field strength are still in the linear regime; this alertness is exactly what separates textbook problems from real engineering.

### 心智模型三：對稱性決定可用哪條定律「抄近路」

高斯定律與安培定律永遠成立，但只有當對稱性讓場在高斯面或安培迴路上為常數時，它們才能直接解出場。球對稱、柱對稱、平面对稱不是裝飾性的分類，而是決定「積分能否化簡為代數」的判準；專家拿到題目先找對稱性，再選定律，而不是先背公式再硬套。

Gauss's law and Ampère's law always hold, but they can be solved directly for the field only when symmetry makes the field constant over the Gaussian surface or Ampèrian loop. Spherical, cylindrical, and planar symmetry are not decorative classifications but the criterion for whether an integral collapses into algebra; experts look for symmetry first and then choose the law, rather than memorizing a formula and forcing it onto the problem.

當對稱性不足時，專家不會放棄，而是改用電勢：解拉普拉斯方程、作分離變量展開、或用數值方法。換句話說，對稱性決定的是方法層級——有對稱用通量與環流定律，弱對稱用勢與邊界值問題，無對稱用計算——而物理定律本身從未改變。

When symmetry is insufficient, experts do not give up but switch to the potential: solving Laplace's equation, expanding by separation of variables, or using numerical methods. In other words, symmetry determines the level of method — flux and circulation laws when symmetry is present, potentials and boundary-value problems when it is weak, computation when it is absent — while the physical laws themselves never change.

### 心智模型四：電勢是能量地形，場是它的斜率

把電勢想像成地形高度，電場就是負梯度指向的最陡下坡方向，正電荷像小球般滾向低勢處。這個圖像讓許多結果變得直觀：導體是等高平台（等勢體），電場線垂直於等勢面，拉普拉斯方程的解沒有內部極值（地形在無源區不能自己隆起峰頂），這正是唯一性定理背後的物理。

Imagining the potential as terrain height, the electric field is the steepest downhill direction given by the negative gradient, and a positive charge rolls toward lower potential like a small ball. This picture makes many results intuitive: a conductor is a level plateau (an equipotential body), field lines meet equipotential surfaces at right angles, and solutions of Laplace's equation have no interior extrema (terrain cannot raise its own peak in a source-free region), which is the physics behind the uniqueness theorem.

能量觀點還提供另一條解題路徑：電容儲能、場能量密度與虛功原理讓「力」可以由能量對位移的導數求得，不必逐點積分場。專家在場的積分難算時，常先算能量再微分，這是把力學中「勢能求力」的習慣完整搬進電磁學。

The energy viewpoint also provides an alternative solution path: capacitor stored energy, field energy density, and the principle of virtual work let a force be obtained from the derivative of energy with respect to displacement, without integrating the field point by point. When field integrals are hard, experts often compute the energy first and differentiate; this transplants the mechanics habit of "force from potential energy" wholesale into electromagnetism.

### 心智模型五：邊界條件把材料與幾何編碼進場方程

場方程在均勻區域內形式簡單，真正的困難與豐富性都在界面：導體表面電場垂直、電介質界面上 $\mathbf{D}$ 的法向分量由自由面電荷決定、$\mathbf{E}$ 的切向分量連續。專家把邊界條件看成「材料對場的回應規則」，解題時先列邊界條件再解方程，因為同一條拉普拉斯方程配上不同邊界，就是完全不同的物理問題。

The field equations take simple forms inside uniform regions; the real difficulty and richness live at interfaces: the field is normal to a conductor surface, the normal component of $\mathbf{D}$ at a dielectric interface is set by free surface charge, and the tangential component of $\mathbf{E}$ is continuous. Experts view boundary conditions as "the material's rules for responding to the field," listing them before solving, because the same Laplace equation with different boundaries is an entirely different physical problem.

這個模型也解釋了為何鏡像法有效：只要構造出的像電荷在物理區域外、且邊界條件被滿足，唯一性定理保證解就是正確的，不必追問像電荷「是否真實」。專家關心的是邊界是否被如實重現，而不是解的構造過程看起來是否像真實的電荷分佈。

This model also explains why the method of images works: as long as the constructed image charges lie outside the physical region and the boundary conditions are satisfied, the uniqueness theorem guarantees the solution is correct, with no need to ask whether the image charges are "real." Experts care whether the boundary is faithfully reproduced, not whether the construction resembles the actual charge distribution.

## 根本分歧

### 根本分歧一：場是真實實在，還是超距作用的記帳工具？

場實在論的最強論點是能量與動量的局域守恆：電磁波離開源後仍能推動天線中的電子、輻射壓能推動太陽帆，若場只是記帳工具，這些能量在傳播途中「存放在哪裏」便無從回答。坡印廷向量給出逐點的能量流，麥克斯韋應力張量給出逐點的動量流，兩者都經得起輻射壓等實驗檢驗，顯示場攜帶物理量不是比喻。

The strongest argument for field realism is local conservation of energy and momentum: electromagnetic waves still drive electrons in an antenna after leaving the source, and radiation pressure can push a solar sail; if the field were mere bookkeeping, there would be no answer to where this energy resides in transit. The Poynting vector gives the energy flow point by point and the Maxwell stress tensor the momentum flow, both tested by experiments such as radiation pressure, showing that the field carrying physical quantities is not a metaphor.

超距作用觀的最強版本並非牛頓式的瞬時作用，而是惠勒–費曼吸收體理論這類只用電荷世界線、把場消去的表述：它能重現輻射反作用等結果，提醒我們場的表述可能不是唯一本體。主流共識仍站在場這邊，因為量子電動力學把場量子化後預測精度驚人；但分歧的價值在於逼問：我們愛用的數學對象，哪些是自然的、哪些是方便的？

The strongest version of the action-at-a-distance view is not Newtonian instantaneous action but formulations such as the Wheeler–Feynman absorber theory, which eliminate the field and use only charge worldlines: it can reproduce results such as radiation reaction, reminding us that the field formulation may not be the unique ontology. The mainstream consensus remains with the field, because quantizing it in quantum electrodynamics yields astonishing predictive precision; but the value of the disagreement is that it forces the question of which of our favorite mathematical objects are nature's and which are merely convenient.

### 根本分歧二：勢是物理量，還是純粹的規範冗餘？

把勢視為冗餘的一方論點乾淨有力：$\mathbf{E}$ 與 $\mathbf{B}$ 才是可量測的力，勢在規範變換下任意改變而所有預測不變，一個可任意改寫的量不應被賦予實在地位。古典電磁學的全部實驗都能用場表述，勢只是讓方程變得可解的數學腳手架，解完即可拆除。

The side treating potentials as redundancy has a clean, strong argument: $\mathbf{E}$ and $\mathbf{B}$ are the measurable forces, while the potentials change arbitrarily under gauge transformations with all predictions unchanged, and a quantity that can be rewritten at will should not be granted reality. Every experiment in classical electromagnetism can be stated with fields alone; potentials are mathematical scaffolding that makes the equations solvable and can be dismantled afterward.

另一方的最強證據是阿哈羅諾夫–玻姆效應：電子在磁場為零的區域行進，干涉條紋仍因環繞的磁通而移動，彷彿感受到向量勢的存在。謹慎的說法是：可觀測的是勢的環路積分（即磁通）這類規範不變量，而非勢的逐點值；分歧因此收窄為「局域場是否足以描述物理」，而答案似乎是否定的，這正是規範理論在現代物理居核心地位的原因。

The strongest evidence for the other side is the Aharonov–Bohm effect: electrons traveling through a region of zero magnetic field still have their interference fringes shifted by the enclosed magnetic flux, as if sensing the vector potential. The careful statement is that what is observable is a gauge-invariant quantity such as the loop integral of the potential (the flux), not its pointwise value; the disagreement thus narrows to whether local fields suffice to describe physics, and the answer appears to be no, which is why gauge theory sits at the center of modern physics.

### 根本分歧三：介質的宏觀方程是基本定律，還是微觀平均的近似？

宏觀派的最強論點是實用與普適：$\mathbf{D}$、$\mathbf{P}$、磁化強度 $\mathbf{M}$ 把原子尺度的複雜性壓縮成少數本構參數，工程師用介電常數與磁導率就能設計電容器、變壓器與天線，且在巨觀尺度上預測可靠。把每顆原子的場都算出來既不可能也無必要，平均場方程是正確層級的描述。

The strongest argument of the macroscopic camp is practicality and universality: $\mathbf{D}$, $\mathbf{P}$, and the magnetization $\mathbf{M}$ compress atomic-scale complexity into a few constitutive parameters, letting engineers design capacitors, transformers, and antennas from permittivity and permeability with reliable predictions at macroscopic scales. Computing the field of every atom is neither possible nor necessary; the averaged field equations are the description at the right level.

微觀派的最強反擊是本構關係會系統性地失效：介電常數隨頻率變化（色散）、在強場飽和、在奈米尺度受界面主導，克勞修斯–莫索蒂關係顯示宏觀參數必須由分子極化率與局域場修正導出。兩派其實同意真空麥克斯韋方程是基本的，分歧在於「介質方程應被當作定律背誦，還是當作需要微觀辯護的模型使用」——後者提醒學生每個 $\varepsilon$ 背後都藏着假設。

The strongest counter from the microscopic camp is that constitutive relations fail systematically: permittivity varies with frequency (dispersion), saturates in strong fields, and is dominated by interfaces at nanometer scales, while the Clausius–Mossotti relation shows macroscopic parameters must be derived from molecular polarizability with local-field corrections. Both sides actually agree that the vacuum Maxwell equations are fundamental; the disagreement is whether the medium equations should be memorized as laws or used as models needing microscopic justification — the latter reminding students that assumptions hide behind every $\varepsilon$.

## 深度問題

以下十題用來區分真正理解與死背公式：每題都要求說明理由、檢查極限或指出近似失效之處，單靠代入數字無法過關。

The ten questions below distinguish genuine understanding from memorized formulas: each demands giving reasons, checking limits, or identifying where an approximation fails, so merely substituting numbers cannot pass.

1. 為何高斯定律對任何閉合面都成立，卻只對少數對稱分佈能直接求出場？請指出「定律成立」與「定律可解」之間的差別。
1. Why does Gauss's law hold for every closed surface yet directly yield the field only for a few symmetric distributions? Identify the difference between a law being true and a law being solvable.

2. 一個中性導體球殼內放一點電荷，殼外電場為何與電荷在殼內的位置無關？若殼接地，答案如何改變，物理原因是什麼？
2. With a point charge inside a neutral conducting spherical shell, why is the field outside independent of the charge's position inside? How does grounding the shell change the answer, and for what physical reason?

3. 拉普拉斯方程的解為何不能在無電荷區域內取得最大值？這個事實如何保證邊界值問題解的唯一性？
3. Why can a solution of Laplace's equation not attain a maximum inside a charge-free region? How does this fact guarantee uniqueness of the boundary-value problem?

4. 插入電介質使電容增大，但若電容器與電池保持連接，電場強度不變而電荷增加；若斷開電池，電荷不變而電場減弱。請用能量觀點解釋兩種情形下外力作功的正負。
4. Inserting a dielectric increases capacitance, yet with the battery connected the field stays fixed while charge grows, whereas disconnected the charge stays fixed while the field weakens. Explain with energy arguments the sign of the work done by the external agent in each case.

5. 為何磁場不能對運動電荷作功，卻能使載流導線受力並對外作功？能量最終來自哪裏？
5. Why can a magnetic field do no work on a moving charge yet exert force on a current-carrying wire that does external work? Where does the energy ultimately come from?

6. 安培定律的積分形式在充電電容器極板之間會給出矛盾，位移電流如何修復它？請說明修復的關鍵是電荷守恆而非任意添加。
6. The integral form of Ampère's law gives a contradiction between the plates of a charging capacitor; how does the displacement current repair it? Explain why charge conservation, not an arbitrary patch, forces the repair.

7. 一個電偶極子在均勻電場中受力矩但不受淨力；在非均勻電場中兩者皆有。請推導並說明這對介電泳與分子取向的意義。
7. An electric dipole in a uniform field feels torque but no net force; in a non-uniform field it feels both. Derive this and explain its significance for dielectrophoresis and molecular orientation.

8. 向量勢有規範自由度，為何磁通量仍是物理量？請用斯托克斯定理與阿哈羅諾夫–玻姆效應各說明一次。
8. Given the gauge freedom of the vector potential, why is magnetic flux still physical? Explain once with Stokes's theorem and once with the Aharonov–Bohm effect.

9. 平行板電容器邊緣的場線外凸（邊緣效應）違反了哪個理想化假設？當板距與板寬可比時，電容公式誤差如何估計？
9. The bulging field lines at the edge of a parallel-plate capacitor violate which idealizing assumption? When the plate separation is comparable to the plate width, how can the error in the capacitance formula be estimated?

10. 若磁單極子存在，麥克斯韋方程組需要如何對稱化修改？現有實驗未發現磁單極子，這對「$\nabla\cdot\mathbf{B}=0$ 是定律還是經驗事實」有何啟示？
10. If magnetic monopoles existed, how would Maxwell's equations need to be symmetrized? Given that experiments have not found monopoles, what does this imply about whether $\nabla\cdot\mathbf{B}=0$ is a law or an empirical fact?

## Deep Dive 1：靜電學基礎——從庫侖定律到高斯定律

靜電學的邏輯鏈條是：電荷守恆與庫侖平方反比力是經驗起點，電場是把力局域化的定義，疊加原理讓連續分佈可積分，而高斯定律則是平方反比律的等價重述——它把「通量只取決於內含電荷」這件看似神奇的事，追溯到球面面積隨 $r^2$ 增長與場強隨 $1/r^2$ 衰減的精確抵消。理解這條鏈，學生就不會把高斯定律當作另一條要背的公式。

The logical chain of electrostatics runs as follows: charge conservation and Coulomb's inverse-square force are the empirical starting points, the electric field is the definition that localizes the force, superposition makes continuous distributions integrable, and Gauss's law is the equivalent restatement of the inverse-square law — tracing the seemingly magical fact that flux depends only on enclosed charge to the exact cancellation between sphere area growing as $r^2$ and field strength falling as $1/r^2$. Understanding this chain keeps students from treating Gauss's law as yet another formula to memorize.

$$\mathbf{E}(\mathbf{r})=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\mathbf{r}')\,(\mathbf{r}-\mathbf{r}')}{|\mathbf{r}-\mathbf{r}'|^3}\,d^3r',\qquad \nabla\cdot\mathbf{E}=\frac{\rho}{\varepsilon_0},\qquad \nabla\times\mathbf{E}=0$$

靜電場無旋（$\nabla\times\mathbf{E}=0$）是電勢存在的保證：沿任何路徑的線積分只取決於端點，於是 $\mathbf{E}=-\nabla V$，三個分量的向量問題化為一個標量問題。導體在靜電平衡時內部場為零、電荷全在表面、表面場垂直且大小為 $\sigma/\varepsilon_0$，這些都是高斯定律加「電荷可自由移動」推出的結果，而非額外假設；尖端放電與法拉第籠都是同一組推論的日常面孔。

The curl-free nature of the electrostatic field ($\nabla\times\mathbf{E}=0$) guarantees a potential: line integrals depend only on endpoints, so $\mathbf{E}=-\nabla V$ and a three-component vector problem becomes a scalar one. That a conductor in electrostatic equilibrium has zero internal field, all charge on its surface, and a normal surface field of magnitude $\sigma/\varepsilon_0$ follows from Gauss's law plus the free mobility of charge, not from extra assumptions; corona discharge at sharp points and the Faraday cage are everyday faces of the same deductions.

```mermaid
flowchart TD
    A["Given charge distribution"] --> B{"High symmetry?"}
    B -->|"Spherical, cylindrical, planar"| C["Gauss surface: flux gives E"]
    B -->|"Low symmetry"| D["Integrate Coulomb kernel or solve for V"]
    C --> E["Check direction and limits"]
    D --> E
    E --> F["Potential, energy, force"]
```

選擇方法的判準值得明說：對稱性高時高斯面把積分化為乘法；對稱性低但邊界簡單時，電勢方程加邊界條件更划算；兩者皆無時才用直接積分或數值法。專家與初學者的差別往往不在公式知識，而在動筆前先花十秒判斷屬於哪一類。

The criterion for choosing a method deserves stating plainly: with high symmetry a Gaussian surface turns the integral into multiplication; with low symmetry but simple boundaries, the potential equation with boundary conditions pays better; with neither, one resorts to direct integration or numerics. The difference between experts and beginners is often not knowledge of formulas but spending ten seconds before writing to judge which case applies.

## Deep Dive 2：拉普拉斯與泊松方程——邊界值問題的藝術

泊松方程 $\nabla^2V=-\rho/\varepsilon_0$ 在有電荷處成立，拉普拉斯方程 $\nabla^2V=0$ 在無電荷處成立，兩者合起來是靜電學的完整局域表述。它的威力來自唯一性定理：給定邊界上的電勢（狄利克雷條件）或法向導數（諾伊曼條件），解至多一個；因此任何能滿足方程與邊界的猜測——包括鏡像電荷這類「假」構造——都是正確答案，猜測由此從投機變成合法方法。

The Poisson equation $\nabla^2V=-\rho/\varepsilon_0$ holds where charge resides and Laplace's equation $\nabla^2V=0$ where it does not; together they are the complete local statement of electrostatics. Their power comes from the uniqueness theorem: given the potential on the boundary (Dirichlet condition) or its normal derivative (Neumann condition), there is at most one solution; hence any guess satisfying the equation and the boundary — including "fake" constructions such as image charges — is the correct answer, turning guessing from speculation into a legitimate method.

$$\nabla^2V=-\frac{\rho}{\varepsilon_0},\qquad V(\mathbf{r})=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\mathbf{r}')}{|\mathbf{r}-\mathbf{r}'|}d^3r'+\text{boundary terms}$$

分離變量法是處理規則幾何的主力：在球座標中解展開為勒讓德多項式與 $r^l$、$r^{-(l+1)}$ 的組合，邊界條件逐項定出係數；這套展開同時是多極展開的語言，遠場依序由單極、偶極、四極主導，衰減越來越快。鏡像法則處理平面與球面導體：接地平面前的點電荷等效於鏡面後的異號像電荷，感應面電荷分佈隨即可算，但像電荷所在半空間的場是虛構的，不可拿來用。

Separation of variables is the workhorse for regular geometries: in spherical coordinates the solution expands in Legendre polynomials combined with $r^l$ and $r^{-(l+1)}$, with boundary conditions fixing coefficients term by term; the same expansion is the language of the multipole expansion, where the far field is dominated successively by monopole, dipole, and quadrupole terms decaying ever faster. The method of images handles planar and spherical conductors: a point charge before a grounded plane is equivalent to an opposite image charge behind the mirror, making the induced surface charge computable, though the field in the image's half-space is fictitious and must not be used.

```mermaid
graph LR
    A["Poisson equation"] --> B["Particular solution from rho"]
    A --> C["Homogeneous Laplace part"]
    C --> D["Separation of variables"]
    C --> E["Images or Green function"]
    B --> F["Apply boundary conditions"]
    D --> F
    E --> F
    F --> G["Unique V, then E = -grad V"]
```

數值方法（有限差分、有限元）在幾何不規則時接手，其核心仍是同一方程：把拉普拉斯算子離散化，在網格上迭代至每個內點電勢等於鄰居平均——這正是「無源區電勢無極值」的離散版。理解解析結構能幫助判斷數值結果是否合理，例如檢查對稱性、遠場衰減與邊界附近的場強峰值。

Numerical methods (finite differences, finite elements) take over for irregular geometries, but the core is the same equation: discretizing the Laplacian and iterating on a grid until each interior potential equals the average of its neighbors — the discrete version of "no extrema in source-free regions." Understanding the analytic structure helps judge whether numerical results are sensible, for instance by checking symmetry, far-field decay, and field peaks near boundaries.

## Deep Dive 3：電介質——極化、束縛電荷與 $\mathbf{D}$ 的角色

電介質放入電場後，分子偶極子取向或被誘導，宏觀上以極化強度 $\mathbf{P}$ 描述；極化不均勻處出現體束縛電荷 $\rho_b=-\nabla\cdot\mathbf{P}$，表面出現面束縛電荷 $\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$。這些束縛電荷是真實電荷、產生真實電場，只是不能自由移動；把「自由」與「束縛」分開記帳，是理解電介質全部現象的鑰匙。

When a dielectric is placed in an electric field, molecular dipoles orient or are induced, described macroscopically by the polarization $\mathbf{P}$; non-uniform polarization produces volume bound charge $\rho_b=-\nabla\cdot\mathbf{P}$ and surfaces carry bound charge $\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$. These bound charges are real charges producing real fields, merely unable to move freely; keeping "free" and "bound" in separate accounts is the key to all dielectric phenomena.

$$\mathbf{D}=\varepsilon_0\mathbf{E}+\mathbf{P},\qquad \nabla\cdot\mathbf{D}=\rho_{\rm free},\qquad \mathbf{P}=\varepsilon_0\chi_e\mathbf{E}\ \text{(linear dielectric)}$$

引入 $\mathbf{D}$ 的目的不是多一個場，而是讓高斯定律只含我們能控制的自由電荷；但 $\mathbf{D}$ 本身不決定 $\mathbf{E}$，還需要本構關係與邊界條件，初學者常誤以為求出 $\mathbf{D}$ 就等於求出一切。界面條件要記牢：$\mathbf{D}$ 法向分量的跳變等於自由面電荷，$\mathbf{E}$ 切向分量連續（靜電情形），兩者合起來決定場線在界面如何折射，類似光學的折射定律但源於電勢連續。

The purpose of introducing $\mathbf{D}$ is not to add another field but to make Gauss's law involve only the free charge we control; yet $\mathbf{D}$ alone does not determine $\mathbf{E}$ — a constitutive relation and boundary conditions are still needed, and beginners often mistake finding $\mathbf{D}$ for finding everything. The interface conditions must be memorized: the jump in the normal component of $\mathbf{D}$ equals the free surface charge, and the tangential component of $\mathbf{E}$ is continuous (in electrostatics); together they decide how field lines refract at an interface, analogous to optical refraction but rooted in continuity of the potential.

```mermaid
stateDiagram-v2
    [*] --> Unpolarized
    Unpolarized --> Polarized: apply external E
    Polarized --> BoundCharge: P non-uniform or surface ends
    BoundCharge --> ReducedField: bound field opposes applied
    ReducedField --> HigherCapacitance: same free charge, lower V
    HigherCapacitance --> [*]
```

能量方面，線性電介質的能量密度是 $\tfrac12\mathbf{D}\cdot\mathbf{E}$，比真空多出的部分是極化分子儲存的彈性與取向能；介電擊穿則是場強超過材料能承受的上限（空氣約 $3\times10^6$ V/m 量級，依條件而異），絕緣變導電。設計高壓電容器時，介電常數決定容量、擊穿場強決定上限，兩者必須同時考慮，只追求高 $\kappa$ 是常見錯誤。

Energetically, the energy density in a linear dielectric is $\tfrac12\mathbf{D}\cdot\mathbf{E}$, the excess over vacuum being elastic and orientational energy stored in polarized molecules; dielectric breakdown is the field exceeding what the material can withstand (air is of order $3\times10^6$ V/m, depending on conditions), turning insulator into conductor. In designing high-voltage capacitors, permittivity sets the capacitance while breakdown strength sets the ceiling, and both must be considered together; chasing high $\kappa$ alone is a common mistake.

## Deep Dive 4：靜磁學——電流、安培定律與向量勢

靜磁學研究恆定電流產生的磁場：畢奧–薩伐爾定律是積分形式，安培定律 $\nabla\times\mathbf{B}=\mu_0\mathbf{J}$ 是局域形式，$\nabla\cdot\mathbf{B}=0$ 則宣告磁單極子不存在、磁場線永遠閉合或伸向無窮。與靜電學對照很有啟發：電場有源無旋（靜態），磁場有旋無源，兩者的角色恰好互換，這種對偶在麥克斯韋方程組中會變得完整。

Magnetostatics studies the magnetic field of steady currents: the Biot–Savart law is the integral form, Ampère's law $\nabla\times\mathbf{B}=\mu_0\mathbf{J}$ the local form, and $\nabla\cdot\mathbf{B}=0$ declares that magnetic monopoles do not exist and field lines always close or run to infinity. The contrast with electrostatics is instructive: the static electric field has sources but no curl, the magnetic field has curl but no sources, their roles exactly interchanged — a duality that becomes complete in Maxwell's equations.

$$\mathbf{B}(\mathbf{r})=\frac{\mu_0}{4\pi}\int\frac{\mathbf{J}(\mathbf{r}')\times(\mathbf{r}-\mathbf{r}')}{|\mathbf{r}-\mathbf{r}'|^3}d^3r',\qquad \mathbf{F}=q\,\mathbf{v}\times\mathbf{B},\qquad \mathbf{B}=\nabla\times\mathbf{A}$$

洛倫茲力 $q\mathbf{v}\times\mathbf{B}$ 永遠垂直於速度，因此磁場只改變方向不改變速率，帶電粒子在均勻磁場中作圓周或螺旋運動，回旋頻率與速率無關——這是迴旋加速器與質譜儀的原理。載流導線受力 $I\mathbf{L}\times\mathbf{B}$ 是同一力律對大量載流子的總和，電動機與電流天平都由此而來；磁偶極子在非均勻場中受力則是磁鐵吸引鐵釘、以及斯特恩–革拉赫實驗的根源。

The Lorentz force $q\mathbf{v}\times\mathbf{B}$ is always perpendicular to the velocity, so a magnetic field changes direction but not speed, and a charged particle in a uniform field moves in a circle or helix with a cyclotron frequency independent of speed — the principle of the cyclotron and the mass spectrometer. The force $I\mathbf{L}\times\mathbf{B}$ on a current-carrying wire is the same law summed over many carriers, underlying motors and the current balance; the force on a magnetic dipole in a non-uniform field is the root of a magnet attracting a nail and of the Stern–Gerlach experiment.

```mermaid
sequenceDiagram
    participant J as Steady current
    participant B as Magnetic field
    participant Q as Moving charge
    J->>B: Biot-Savart / Ampere creates B
    B->>Q: Lorentz force q v cross B
    Q->>Q: direction changes, speed fixed
    Q-->>J: back-action on circuit (inductance)
```

向量勢 $\mathbf{A}$ 使 $\nabla\cdot\mathbf{B}=0$ 自動滿足，並把安培定律化為 $\mathbf{A}$ 的泊松型方程（庫侖規範下）；電感則量化電路抵抗自身電流變化的程度，儲能 $\tfrac12LI^2$ 與電容儲能 $\tfrac12CV^2$ 對偶。磁性材料用磁化強度 $\mathbf{M}$ 與 $\mathbf{H}$ 描述，鐵磁遲滯提醒我們：靜磁學的線性公式在真實材料中同樣有適用範圍。

The vector potential $\mathbf{A}$ makes $\nabla\cdot\mathbf{B}=0$ automatic and turns Ampère's law into a Poisson-type equation for $\mathbf{A}$ (in Coulomb gauge); inductance quantifies how a circuit resists changes in its own current, with stored energy $\tfrac12LI^2$ dual to the capacitor's $\tfrac12CV^2$. Magnetic materials are described by magnetization $\mathbf{M}$ and $\mathbf{H}$, and ferromagnetic hysteresis reminds us that the linear formulas of magnetostatics likewise have a limited range in real materials.

## Deep Dive 5：麥克斯韋方程組入門——位移電流與統一

靜電與靜磁各缺一塊：法拉第定律說變磁場產生旋電場，麥克斯韋補上對偶的一塊——變電場產生旋磁場，即位移電流項 $\mu_0\varepsilon_0\,\partial\mathbf{E}/\partial t$。這個補項不是裝飾：沒有它，安培定律與電荷守恆互相矛盾（充電電容器即是反例）；有了它，方程組在真空中預言自持傳播的電磁波，波速 $c=1/\sqrt{\mu_0\varepsilon_0}$ 與光速吻合，光被識別為電磁波。

Electrostatics and magnetostatics each lack a piece: Faraday's law says a changing magnetic field produces a curling electric field, and Maxwell supplied the dual piece — a changing electric field produces a curling magnetic field, the displacement current term $\mu_0\varepsilon_0\,\partial\mathbf{E}/\partial t$. This addition is not decoration: without it, Ampère's law contradicts charge conservation (the charging capacitor is the counterexample); with it, the equations predict self-sustaining electromagnetic waves in vacuum with speed $c=1/\sqrt{\mu_0\varepsilon_0}$ matching the speed of light, identifying light as an electromagnetic wave.

$$\nabla\cdot\mathbf{E}=\frac{\rho}{\varepsilon_0},\quad \nabla\cdot\mathbf{B}=0,\quad \nabla\times\mathbf{E}=-\frac{\partial\mathbf{B}}{\partial t},\quad \nabla\times\mathbf{B}=\mu_0\mathbf{J}+\mu_0\varepsilon_0\frac{\partial\mathbf{E}}{\partial t}$$

能量守恆在場的語言中由坡印廷定理表達：場能量密度的減少等於坡印廷向量流出加對電荷作功。一個看似矛盾的例子是充電中的電容器：能量不是沿導線「流進」極板，而是從極板間隙的邊緣以 $\mathbf{S}=\mathbf{E}\times\mathbf{H}$ 的形式流入，這個圖像雖違反日常直覺，卻是局域守恆的必然結果，也是場實在論的有力例證。

Energy conservation in field language is expressed by Poynting's theorem: the decrease of field energy density equals the outflow of the Poynting vector plus work done on charges. A seemingly paradoxical example is the charging capacitor: energy does not flow along the wires into the plates but enters through the rim of the gap in the form $\mathbf{S}=\mathbf{E}\times\mathbf{H}$; though it offends everyday intuition, this picture is the necessary consequence of local conservation and strong evidence for field realism.

```mermaid
flowchart LR
    A["Changing B"] -->|"Faraday"| B["Curling E"]
    B -->|"Displacement current"| C["Changing E"]
    C -->|"Ampere-Maxwell"| D["Curling B"]
    D --> A
    B --> E["Poynting flux S"]
    D --> E
    E --> F["Wave speed c"]
```

本課程的邊界也要劃清：準靜態近似（電路理論、靜場公式）要求系統尺寸遠小於波長、變化足夠緩慢；頻率升高或尺寸變大時，輻射、趨膚效應與傳輸線效應接管，必須回到完整麥克斯韋方程。知道近似的失效條件，與知道公式本身同等重要，這是從「會算」進步到「會判斷」的分水嶺。

The boundary of this course must also be drawn clearly: quasi-static approximations (circuit theory, static field formulas) require the system to be much smaller than the wavelength and changes sufficiently slow; as frequency rises or size grows, radiation, skin effect, and transmission-line behavior take over, and one must return to the full Maxwell equations. Knowing where an approximation fails is as important as knowing the formula itself; it is the watershed between being able to calculate and being able to judge.

## 詳解與計算

### 詳解 1：庫侖力與方向判斷

題目：$q_1=+2.0\ \mu\text{C}$ 與 $q_2=-3.0\ \mu\text{C}$ 相距 $0.10$ m，求彼此作用力大小與性質，並說明若距離加倍結果如何。

Problem: $q_1=+2.0\ \mu\text{C}$ and $q_2=-3.0\ \mu\text{C}$ are $0.10$ m apart; find the magnitude and nature of the force between them, and state what happens if the distance doubles.

解：由庫侖定律 $F=k|q_1q_2|/r^2$，代入 $k=8.99\times10^9$、$|q_1q_2|=6.0\times10^{-12}\ \text{C}^2$、$r^2=0.010\ \text{m}^2$，得 $F=8.99\times10^9\times6.0\times10^{-10}\approx5.4$ N。異號電荷相吸，兩力大小相等、方向相反，符合牛頓第三定律；距離加倍時平方反比使力變為四分之一，即約 $1.35$ N。檢查數量級：微庫侖量級的電荷在十厘米距離產生數牛頓力，遠大於同質量物體的萬有引力，這正是電磁力主導日常物質結構的原因。

Solution: By Coulomb's law $F=k|q_1q_2|/r^2$, inserting $k=8.99\times10^9$, $|q_1q_2|=6.0\times10^{-12}\ \text{C}^2$, and $r^2=0.010\ \text{m}^2$ gives $F=8.99\times10^9\times6.0\times10^{-10}\approx5.4$ N. Opposite signs attract, the two forces are equal and opposite as Newton's third law requires, and doubling the distance quarters the force by the inverse square, to about $1.35$ N. Order-of-magnitude check: microcoulomb charges ten centimeters apart produce newtons of force, vastly exceeding gravity between comparable masses, which is why electromagnetism dominates the structure of everyday matter.

### 詳解 2：高斯定律求無限長帶電線的場

題目：無限長直線均勻帶電，線電荷密度 $\lambda=5.0$ nC/m，求距線 $r=2.0$ cm 處的電場。

Problem: An infinitely long straight wire carries uniform line charge density $\lambda=5.0$ nC/m; find the electric field at distance $r=2.0$ cm from the wire.

解：柱對稱保證電場沿徑向、大小只依賴 $r$。取同軸圓柱高斯面，長度 $L$，側面通量為 $E(2\pi rL)$，兩端通量為零，內含電荷 $\lambda L$，高斯定律給出 $E=\lambda/(2\pi\varepsilon_0 r)$。代入數值：分母 $2\pi(8.854\times10^{-12})(0.020)=1.11\times10^{-12}$，故 $E=5.0\times10^{-9}/1.11\times10^{-12}\approx4.5\times10^3$ V/m，方向徑向向外（$\lambda>0$）。注意衰減是 $1/r$ 而非 $1/r^2$，因為源本身伸向無窮；有限長線在遠處必須過渡回點電荷的 $1/r^2$，這是檢查近似適用範圍的好方法。

Solution: Cylindrical symmetry guarantees a radial field whose magnitude depends only on $r$. Taking a coaxial cylindrical Gaussian surface of length $L$, the side flux is $E(2\pi rL)$, the end caps contribute nothing, and the enclosed charge is $\lambda L$, so Gauss's law gives $E=\lambda/(2\pi\varepsilon_0 r)$. Numerically the denominator is $2\pi(8.854\times10^{-12})(0.020)=1.11\times10^{-12}$, hence $E=5.0\times10^{-9}/1.11\times10^{-12}\approx4.5\times10^3$ V/m, directed radially outward for $\lambda>0$. Note the $1/r$ rather than $1/r^2$ decay, because the source itself extends to infinity; a finite wire must cross over to point-charge $1/r^2$ behavior far away, a good check on the approximation's range.

### 詳解 3：電勢與作功

題目：點電荷 $Q=+10$ nC，求距它 $5.0$ cm 處的電勢（取無窮遠為零），以及把 $q=+2.0$ nC 從無窮遠移到該處外力所作的功。

Problem: For a point charge $Q=+10$ nC, find the potential $5.0$ cm away (zero at infinity) and the work done by an external agent bringing $q=+2.0$ nC from infinity to that point.

解：點電荷電勢 $V=kQ/r=(8.99\times10^9)(1.0\times10^{-8})/0.050\approx1.8\times10^3$ V。外力作功等於電勢能增量 $W=qV=(2.0\times10^{-9})(1.8\times10^3)=3.6\times10^{-6}$ J，正號表示必須對抗斥力作功。電勢是標量，多個源的電勢直接代數相加，這比向量疊加電場簡便得多；但求場仍需對電勢取梯度，符號 $\mathbf{E}=-\nabla V$ 不可遺漏，否則方向全錯。

Solution: The point-charge potential is $V=kQ/r=(8.99\times10^9)(1.0\times10^{-8})/0.050\approx1.8\times10^3$ V. The external work equals the gain in potential energy, $W=qV=(2.0\times10^{-9})(1.8\times10^3)=3.6\times10^{-6}$ J, the positive sign meaning work must be done against repulsion. Potential is a scalar, so potentials from several sources add algebraically, far simpler than vector superposition of fields; but recovering the field still requires the gradient, and dropping the minus sign in $\mathbf{E}=-\nabla V$ reverses every direction.

### 詳解 4：同軸電纜的拉普拉斯解與單位長度電容

題目：同軸電纜內導體半徑 $a=1.0$ mm、外導體內半徑 $b=10$ mm，內導體電勢 $100$ V、外導體接地（真空填充），求電勢分佈、內導體表面場強與單位長度電容。

Problem: A coaxial cable has inner radius $a=1.0$ mm and outer inner radius $b=10$ mm, with the inner conductor at $100$ V and the outer grounded (vacuum filled); find the potential distribution, the field at the inner surface, and the capacitance per unit length.

解：無電荷區滿足拉普拉斯方程，柱對稱下通解 $V(r)=A\ln r+B$；邊界條件 $V(a)=100$ V、$V(b)=0$ 給出 $V(r)=100\,\ln(b/r)/\ln(b/a)$，其中 $\ln(b/a)=\ln10\approx2.303$。電場 $E(r)=-dV/dr=100/[r\ln(b/a)]$，在 $r=a$ 處最大：$E(a)=100/(0.0010\times2.303)\approx4.3\times10^4$ V/m。單位長度電容 $C/L=2\pi\varepsilon_0/\ln(b/a)=2\pi(8.854\times10^{-12})/2.303\approx2.4\times10^{-11}$ F/m，即 $24$ pF/m，與典型同軸電纜數十 pF/m 的量級相符；場強在內導體表面最大，解釋了高壓同軸結構為何要避免小半徑尖銳邊緣。

Solution: The charge-free region obeys Laplace's equation, whose cylindrically symmetric general solution is $V(r)=A\ln r+B$; the boundary conditions $V(a)=100$ V and $V(b)=0$ give $V(r)=100\,\ln(b/r)/\ln(b/a)$ with $\ln(b/a)=\ln10\approx2.303$. The field $E(r)=-dV/dr=100/[r\ln(b/a)]$ is largest at $r=a$: $E(a)=100/(0.0010\times2.303)\approx4.3\times10^4$ V/m. The capacitance per unit length is $C/L=2\pi\varepsilon_0/\ln(b/a)=2\pi(8.854\times10^{-12})/2.303\approx2.4\times10^{-11}$ F/m, or $24$ pF/m, matching the tens-of-pF/m scale of typical coaxial cables; the field peaking at the inner surface explains why high-voltage coaxial structures avoid small-radius sharp edges.

### 詳解 5：平行板電容器與電介質

題目：平行板電容器板面積 $A=0.010\ \text{m}^2$、間距 $d=1.0$ mm，填入相對介電常數 $\kappa=4.0$ 的電介質並充至 $100$ V，求電容、極板電荷與儲能。

Problem: A parallel-plate capacitor has plate area $A=0.010\ \text{m}^2$ and separation $d=1.0$ mm, filled with dielectric of relative permittivity $\kappa=4.0$ and charged to $100$ V; find the capacitance, plate charge, and stored energy.

解：忽略邊緣效應，$C=\kappa\varepsilon_0A/d=4.0(8.854\times10^{-12})(0.010)/0.0010\approx3.5\times10^{-10}$ F，即約 $350$ pF。極板自由電荷 $Q=CV\approx3.5\times10^{-8}$ C（$35$ nC），儲能 $U=\tfrac12CV^2=0.5(3.5\times10^{-10})(10^4)\approx1.8\times10^{-6}$ J。板間場強 $E=V/d=1.0\times10^5$ V/m，遠低於多數固體電介質的擊穿場強，故設計安全；若抽走電介質而電壓保持不變，電容與電荷降為四分之一，說明 $\kappa$ 的作用是讓同一電壓下容納更多自由電荷，靠的是束縛電荷部分抵消場。

Solution: Neglecting edge effects, $C=\kappa\varepsilon_0A/d=4.0(8.854\times10^{-12})(0.010)/0.0010\approx3.5\times10^{-10}$ F, about $350$ pF. The free plate charge is $Q=CV\approx3.5\times10^{-8}$ C ($35$ nC) and the stored energy $U=\tfrac12CV^2=0.5(3.5\times10^{-10})(10^4)\approx1.8\times10^{-6}$ J. The field between plates, $E=V/d=1.0\times10^5$ V/m, lies well below the breakdown strength of most solid dielectrics, so the design is safe; removing the dielectric at fixed voltage would quarter both capacitance and charge, showing that $\kappa$ lets more free charge be held at the same voltage because bound charge partially cancels the field.

### 詳解 6：電介質界面上的束縛電荷

題目：平行板電容器（已斷開電源）極板自由面電荷密度使板間 $\mathbf{D}$ 大小為 $1.0\ \mu\text{C/m}^2$，填充 $\kappa=3.0$ 的線性電介質，求板間電場、極化強度與電介質表面束縛電荷密度。

Problem: In a disconnected parallel-plate capacitor the free surface charge makes $|\mathbf{D}|=1.0\ \mu\text{C/m}^2$ between the plates, which are filled with a linear dielectric of $\kappa=3.0$; find the field, the polarization, and the bound surface charge density on the dielectric.

解：斷開電源後自由電荷固定，$\mathbf{D}$ 由自由電荷決定不變。電場 $E=D/(\kappa\varepsilon_0)=1.0\times10^{-6}/[3.0(8.854\times10^{-12})]\approx3.8\times10^4$ V/m。極化強度 $P=D-\varepsilon_0E=1.0\times10^{-6}-0.33\times10^{-6}\approx6.7\times10^{-7}\ \text{C/m}^2$，故束縛面電荷 $\sigma_b=P\approx0.67\ \mu\text{C/m}^2$，符號與相鄰極板自由電荷相反。淨效果是板間有效面電荷只剩自由電荷的三分之一，電場因此降為真空時的 $1/\kappa$，與 $\kappa$ 的定義一致；這也說明 $\mathbf{D}$ 記的是「我們放進去的電荷」，$\mathbf{E}$ 感受的是「全部電荷」。

Solution: With the supply disconnected the free charge is fixed, so $\mathbf{D}$, set by free charge, is unchanged. The field is $E=D/(\kappa\varepsilon_0)=1.0\times10^{-6}/[3.0(8.854\times10^{-12})]\approx3.8\times10^4$ V/m. The polarization is $P=D-\varepsilon_0E=1.0\times10^{-6}-0.33\times10^{-6}\approx6.7\times10^{-7}\ \text{C/m}^2$, so the bound surface charge is $\sigma_b=P\approx0.67\ \mu\text{C/m}^2$, opposite in sign to the adjacent plate's free charge. The net effect is that only one third of the free surface charge remains effective between the plates, reducing the field to $1/\kappa$ of its vacuum value, consistent with the definition of $\kappa$; it also shows that $\mathbf{D}$ records "the charge we put in" while $\mathbf{E}$ responds to "all the charge."

### 詳解 7：圓線圈中心的磁場

題目：半徑 $R=5.0$ cm 的圓線圈有 $N=100$ 匝，通以 $I=2.0$ A 電流，求線圈中心磁場。

Problem: A circular coil of radius $R=5.0$ cm has $N=100$ turns carrying $I=2.0$ A; find the magnetic field at its center.

解：畢奧–薩伐爾定律下，每個電流元在中心產生的 $dB$ 方向相同（沿軸向），大小 $\mu_0 I\,dl/(4\pi R^2)$，沿圓周積分 $\oint dl=2\pi R$，單匝得 $B=\mu_0I/(2R)$，$N$ 匝相乘：$B=\mu_0NI/(2R)=(4\pi\times10^{-7})(100)(2.0)/(0.10)\approx2.5\times10^{-3}$ T，即 $2.5$ mT，方向由右手定則沿軸向。比較地磁場約 $5\times10^{-5}$ T，此線圈場約為其五十倍；亥姆霍茲線圈把兩個這樣的線圈相隔一個半徑放置，正是為了在中心附近得到均勻場，用於校準與實驗。

Solution: By the Biot–Savart law every current element contributes $dB$ in the same axial direction at the center, with magnitude $\mu_0 I\,dl/(4\pi R^2)$; integrating around the circumference, $\oint dl=2\pi R$, gives $B=\mu_0I/(2R)$ for one turn, and $N$ turns multiply: $B=\mu_0NI/(2R)=(4\pi\times10^{-7})(100)(2.0)/(0.10)\approx2.5\times10^{-3}$ T, or $2.5$ mT, along the axis by the right-hand rule. Compared with Earth's field of about $5\times10^{-5}$ T, this coil's field is roughly fifty times stronger; a Helmholtz pair places two such coils one radius apart precisely to obtain a uniform field near the center for calibration and experiments.

### 詳解 8：螺線管的安培定律與電感估計

題目：長螺線管每米 $n=2000$ 匝，通以 $I=1.5$ A，求管內磁場；若長度 $0.20$ m、截面積 $2.0\times10^{-3}\ \text{m}^2$，估計其電感。

Problem: A long solenoid has $n=2000$ turns per meter carrying $I=1.5$ A; find the internal field, and estimate the inductance for length $0.20$ m and cross-sectional area $2.0\times10^{-3}\ \text{m}^2$.

解：取矩形安培迴路，一邊在管內平行軸向、對邊在管外（場近似為零），環流 $B\ell=\mu_0(n\ell)I$，故 $B=\mu_0nI=(4\pi\times10^{-7})(2000)(1.5)\approx3.8\times10^{-3}$ T。總匝數 $N=n\ell=400$，磁通鏈 $N\Phi_B=NBA=400(3.8\times10^{-3})(2.0\times10^{-3})\approx3.0\times10^{-3}$ Wb·匝，電感 $L=N\Phi_B/I\approx2.0\times10^{-3}$ H，即 $2.0$ mH。儲能 $\tfrac12LI^2\approx2.3\times10^{-3}$ J；此估計忽略端部漏磁，真實電感略小，長徑比越大近似越好。

Solution: With a rectangular Ampèrian loop, one side inside parallel to the axis and the opposite side outside where the field is approximately zero, the circulation gives $B\ell=\mu_0(n\ell)I$, so $B=\mu_0nI=(4\pi\times10^{-7})(2000)(1.5)\approx3.8\times10^{-3}$ T. The total turns are $N=n\ell=400$, the flux linkage is $N\Phi_B=NBA=400(3.8\times10^{-3})(2.0\times10^{-3})\approx3.0\times10^{-3}$ weber-turns, and the inductance is $L=N\Phi_B/I\approx2.0\times10^{-3}$ H, or $2.0$ mH. The stored energy is $\tfrac12LI^2\approx2.3\times10^{-3}$ J; this estimate neglects end leakage, so the true inductance is slightly smaller, with the approximation improving as the length-to-diameter ratio grows.

### 詳解 9：質子在磁場中的回旋運動

題目：質子以速率 $1.0\times10^6$ m/s 垂直射入 $B=0.50$ T 的均勻磁場，求軌道半徑與回旋頻率。

Problem: A proton enters a uniform field $B=0.50$ T perpendicularly at speed $1.0\times10^6$ m/s; find the orbit radius and cyclotron frequency.

解：洛倫茲力提供向心力：$qvB=mv^2/r$，故 $r=mv/(qB)=(1.67\times10^{-27})(1.0\times10^6)/[(1.602\times10^{-19})(0.50)]\approx2.1\times10^{-2}$ m，即約 $2.1$ cm。回旋頻率 $f=qB/(2\pi m)=(1.602\times10^{-19})(0.50)/[2\pi(1.67\times10^{-27})]\approx7.6\times10^6$ Hz，與速率無關——粒子加速後半徑變大但轉一圈的時間不變，迴旋加速器正是利用這一點用固定頻率電場反覆加速。注意此結論是非相對論性的，速率接近光速時質量效應使頻率下降，同步加速器需相應調整。

Solution: The Lorentz force supplies the centripetal force: $qvB=mv^2/r$, so $r=mv/(qB)=(1.67\times10^{-27})(1.0\times10^6)/[(1.602\times10^{-19})(0.50)]\approx2.1\times10^{-2}$ m, about $2.1$ cm. The cyclotron frequency $f=qB/(2\pi m)=(1.602\times10^{-19})(0.50)/[2\pi(1.67\times10^{-27})]\approx7.6\times10^6$ Hz is independent of speed — as the particle accelerates its radius grows but the period stays fixed, which the cyclotron exploits by accelerating repeatedly with a fixed-frequency field. Note this is non-relativistic; near light speed the frequency drops and synchrotrons must adjust accordingly.

### 詳解 10：法拉第感應與位移電流

題目：（甲）面積 $0.020\ \text{m}^2$ 的單匝線圈，垂直磁場在 $0.10$ s 內由 $0$ 均勻增至 $0.50$ T，線圈電阻 $10\ \Omega$，求感應電動勢與電流。（乙）平行板電容器板面積 $0.010\ \text{m}^2$，板間電場以 $1.0\times10^{12}\ \text{V/(m·s)}$ 速率增加，求位移電流。

Problem: (a) A single-turn loop of area $0.020\ \text{m}^2$ has a perpendicular field rising uniformly from $0$ to $0.50$ T in $0.10$ s; with loop resistance $10\ \Omega$, find the induced EMF and current. (b) A parallel-plate capacitor of plate area $0.010\ \text{m}^2$ has its inter-plate field increasing at $1.0\times10^{12}\ \text{V/(m·s)}$; find the displacement current.

解：（甲）磁通變化率 $d\Phi_B/dt=A\,dB/dt=0.020\times(0.50/0.10)=0.10$ Wb/s，法拉第定律給出電動勢 $\mathcal{E}=0.10$ V，電流 $I=\mathcal{E}/R=0.010$ A，方向由楞次定律決定為抵抗磁通增加。（乙）位移電流 $I_d=\varepsilon_0A\,dE/dt=(8.854\times10^{-12})(0.010)(1.0\times10^{12})\approx8.9\times10^{-2}$ A，約 $89$ mA，恰等於導線中給極板充電的傳導電流——這正是麥克斯韋補項使安培定律在電容器間隙也成立的定量含義：磁場環流不因取面穿過導線還是穿過間隙而改變。

Solution: (a) The flux change rate is $d\Phi_B/dt=A\,dB/dt=0.020\times(0.50/0.10)=0.10$ Wb/s, so Faraday's law gives EMF $\mathcal{E}=0.10$ V and current $I=\mathcal{E}/R=0.010$ A, directed by Lenz's law to oppose the flux increase. (b) The displacement current is $I_d=\varepsilon_0A\,dE/dt=(8.854\times10^{-12})(0.010)(1.0\times10^{12})\approx8.9\times10^{-2}$ A, about $89$ mA, exactly equal to the conduction current charging the plates in the wire — the quantitative meaning of Maxwell's addition making Ampère's law hold across the capacitor gap: the magnetic circulation does not depend on whether the chosen surface cuts the wire or the gap.

## 深度總結

把本課程壓縮成一句話：電荷與電流是源，場是媒介與能量載體，對稱性與邊界條件決定解法，麥克斯韋方程組是全部內容的局域總結。學生若能在每道題先辨認源、對稱、邊界與近似範圍，再選公式，靜電、電介質、靜磁與感應便不再是四個章節，而是同一套思維的四次練習；這也正是後續電磁波、輻射與相對論性電磁學的地基。

Compressing this course into one sentence: charges and currents are the sources, the field is the medium and energy carrier, symmetry and boundary conditions decide the method, and Maxwell's equations are the local summary of everything. If students can identify the source, symmetry, boundaries, and range of approximation before choosing a formula in every problem, electrostatics, dielectrics, magnetostatics, and induction cease to be four chapters and become four exercises of a single way of thinking; this is also the foundation for the subsequent study of electromagnetic waves, radiation, and relativistic electromagnetism.

自學建議是配合標準教科書逐章做題：先讀概念再遮住解答重算詳解中的十題，特別留意每題用到的對稱性與邊界條件；工具上可用 Python 數值求解拉普拉斯方程並畫出等勢線，把解析解與數值解對照。產出方面，完成一個小項目——例如設計並估算一個電容器或螺線管的參數並檢查擊穿與發熱限制——比多讀一章更能暴露理解的缺口。

For self-study, work chapter by chapter alongside a standard textbook: read the concepts, then cover the solutions and redo the ten worked problems, noting the symmetry and boundary conditions each uses; as a tool, Python can solve Laplace's equation numerically and plot equipotentials for comparison with analytic solutions. As an output, completing a small project — for example designing a capacitor or solenoid, estimating its parameters, and checking breakdown and heating limits — exposes gaps in understanding better than reading one more chapter.

## 學習路線與常見錯誤

建議的學習順序是先靜電場與電勢，再邊界值問題與電介質，然後靜磁學，最後感應與麥克斯韋方程組；每一步都以前一步的語言為工具，跳步往往在後面以「公式都懂但題目不會做」的形式還債。特別是向量分析中的散度、旋度與斯托克斯定理，應在進入高斯與安培定律前先用簡單例子練熟。

The recommended order is electrostatic field and potential first, then boundary-value problems and dielectrics, then magnetostatics, and finally induction and Maxwell's equations; each step uses the previous step's language as its tool, and skipping steps is usually repaid later as "I know the formulas but cannot do the problems." Divergence, curl, and Stokes's theorem in particular should be practiced on simple examples before entering Gauss's and Ampère's laws.

常見錯誤一是把高斯定律當作求場的萬用鑰匙，忽略對稱性要求；錯誤二是混淆自由電荷與束縛電荷，在 $\mathbf{D}$ 的高斯定律中代入總電荷；錯誤三是忘記磁場力不作功，把電動機的能量來源歸給磁場本身。每種錯誤都源於只記公式形式而未記適用條件，解藥是在每條公式旁邊寫下它成立的前提。

Common error one is treating Gauss's law as a universal key for finding fields while ignoring the symmetry requirement; error two is confusing free and bound charge, inserting total charge into Gauss's law for $\mathbf{D}$; error three is forgetting that magnetic forces do no work and attributing a motor's energy source to the magnetic field itself. Each error comes from remembering a formula's form without its conditions; the antidote is writing beside every formula the premises under which it holds.

歷史順序也能幫助記憶：庫侖的平方反比、法拉第的場線與感應、麥克斯韋的位移電流與統一、赫茲的電磁波驗證，構成一條「實驗—圖像—方程—預言—驗證」的完整鏈。把方程放回這條鏈中理解，學生會明白位移電流不是湊出來的，而是守恆律與對稱性共同逼出的結論。

The historical order also aids memory: Coulomb's inverse square, Faraday's field lines and induction, Maxwell's displacement current and unification, and Hertz's verification of electromagnetic waves form a complete chain of "experiment, picture, equations, prediction, verification." Understanding the equations within this chain shows students that the displacement current was not contrived but forced jointly by conservation and symmetry.

```mermaid
timeline
    title From Coulomb to Maxwell
    1785 : Coulomb inverse-square law
    1820 : Oersted and Ampere link current and magnetism
    1831 : Faraday electromagnetic induction
    1865 : Maxwell equations and displacement current
    1888 : Hertz detects electromagnetic waves
```

最後提醒檢查習慣：每道計算題完成後，用三個問題自檢——單位是否正確、極限情形是否合理、方向或符號是否符合物理直覺。這三項檢查花不到一分鐘，卻能攔下絕大多數代數與概念錯誤，是專家與初學者在考場上最實際的差別。

Finally, a checking habit: after each calculation, self-test with three questions — are the units right, is the limiting case sensible, and do the direction or sign match physical intuition? These checks take under a minute yet intercept the great majority of algebraic and conceptual errors, and they are the most practical difference between experts and beginners under exam conditions.

## References 參考文獻

- Griffiths (2017). *Introduction to Electrodynamics* (4th ed.). Cambridge University Press.
- Jackson (1999). *Classical Electrodynamics* (3rd ed.). Wiley.
- Maxwell (1865). A dynamical theory of the electromagnetic field. *Philosophical Transactions of the Royal Society of London*, 155, 459–512.
- Morin (2013). *Electricity and Magnetism* (3rd ed., with E. M. Purcell). Cambridge University Press.
- Bohm (1959). Significance of electromagnetic potentials in the quantum theory (with Y. Aharonov). *Physical Review*, 115(3), 485–491.
- Coulomb (1785). Premier mémoire sur l'électricité et le magnétisme. *Histoire de l'Académie Royale des Sciences*.
