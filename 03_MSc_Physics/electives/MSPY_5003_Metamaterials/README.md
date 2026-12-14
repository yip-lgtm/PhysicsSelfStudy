# MSPY 5003 — Metamaterials 超材料

> **HKUST MSPY_5003_Metamaterials | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 導論 Introduction

超材料係人工設計嘅亞波長結構，令電磁波「以為」自己喺一種自然界冇嘅介質入面傳播，包括負折射率、近零折射率同隱身斗篷。

Metamaterials are artificially designed sub-wavelength structures that make electromagnetic waves “believe” they are propagating in a medium that does not exist in nature, including negative refractive index, near-zero refractive index and invisibility cloaks.

原文定位保留：advanced, requires full undergrad physics + math maturity，需要麥克斯韋方程、波動光學、固態物理同複變函數基礎。

The original positioning is retained: advanced, requires full undergrad physics + math maturity; it requires a foundation in Maxwell's equations, wave optics, solid-state physics and functions of a complex variable.

關鍵詞 Sub-wavelength、Negative index、Cloaking 係三條主線：結構細過波長先可以談有效介電常數 ε 同磁導率 μ；ε、μ 同時為負就出現負折射；座標變換光學就畀出隱身嘅設計藍圖。

The keywords Sub-wavelength, Negative index and Cloaking are the three main threads: only when the structure is smaller than the wavelength can one talk about an effective permittivity ε and permeability μ; when ε and μ are simultaneously negative, negative refraction appears; and transformation optics provides the design blueprint for invisibility.

Veselago 1968 已經預言負折射，Pendry 2000 同 Smith 2000 先用開口諧振環加金屬線陣列實現，Shelby 2001 量到負折射角。

Veselago already predicted negative refraction in 1968; only in 2000 did Pendry and Smith realise it using split-ring resonators together with a wire array, and Shelby measured the negative refraction angle in 2001.

本檔案嘅讀法：先掌握五個核心心智模型，再睇三個根本分歧點樣影響判斷，然後用十條深度理解問題自測，最後逐個 Deep Dive 深入並對照詳解。

How to read this file: first master the five core mental models, then see how the three fundamental disagreements affect judgement, then test yourself with the ten deep-understanding questions, and finally work through each Deep Dive in depth and compare it with the detailed solutions.

學習目標要可量度：讀完之後，你應該能夠寫出關鍵方程、講明每個符號嘅物理意義、估算數量級、指出模型失效條件，同埋設計一個可以分辨 competing explanations 嘅檢驗。

The learning objectives must be measurable: after reading, you should be able to write down the key equations, explain the physical meaning of every symbol, estimate orders of magnitude, state the conditions under which the models fail, and design a test that can distinguish between competing explanations.

```mermaid
graph TD
    A[核心心智模型 Mental models] --> B[根本分歧 Disagreements]
    B --> C[深度理解問題 Questions]
    C --> D[Deep Dive 深入]
    D --> E[詳解 Solutions]
    E --> F[應用與研究 Application]
```

## 問題 1：核心心智模型 Core Mental Models

**這個領域所有專家共享的 5 個核心心智模型是什麼？**

**What are the 5 core mental models shared by all experts in this field?**

### 模型 1：Effective medium from sub-wavelength structure 亞波長結構產生有效介質

當單元尺寸 a ≪ λ，波只感受到平均響應，可以定義有效 ε_eff、μ_eff 同 n_eff；a/λ 唔夠細，均勻化就失效。

When the unit-cell size a ≪ λ, the wave feels only the average response, so effective ε_eff, μ_eff and n_eff can be defined; if a/λ is not small enough, homogenisation fails.

具體例子 / Worked example: 經驗法則 a < λ/4 先開始可信，λ/10 更穩陣；光學頻段即係要做到幾十納米結構。

Worked example: as a rule of thumb, a < λ/4 is where it first begins to be credible, and λ/10 is more robust; at optical frequencies, this means fabricating structures of a few tens of nanometres.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。

How to use this model to check yourself: first state what it predicts, which measurement could refute it, and in what parameter range it fails; if you cannot state these three things, you have only memorised a term.

### 模型 2：Resonant meta-atoms engineer ε and μ 諧振單元設計 ε 與 μ

金屬線陣列畀出 Drude 型負 ε，開口諧振環（SRR）畀出 Lorentz 型 μ，兩者重疊頻段就係雙負區。

A wire array gives Drude-type negative ε, a split-ring resonator (SRR) gives Lorentz-type μ, and the frequency band where the two overlap is the double-negative region.

具體例子 / Worked example: Smith 2000 嘅左手材料就係咁砌出嚟，代價係強色散同窄頻帶。

Worked example: Smith's 2000 left-handed material was assembled in exactly this way, at the price of strong dispersion and a narrow frequency band.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。

How to use this model to check yourself: first state what it predicts, which measurement could refute it, and in what parameter range it fails; if you cannot state these three things, you have only memorised a term.

### 模型 3：Dispersion and loss are causal partners 色散與損耗係因果拍檔

Kramers-Kronig 關係話畀你聽：想要負 ε、μ 就必然喺諧振附近，損耗同色散避唔開。

The Kramers-Kronig relations tell you this: if you want negative ε and μ, you are necessarily near a resonance, and loss and dispersion cannot be avoided.

具體例子 / Worked example: 品質因數 FOM = |Re n|/Im n 係實用指標；光學超材料 FOM 往往只有約 3–10。

Worked example: the figure of merit FOM = |Re n|/Im n is a practical indicator; for optical metamaterials, the FOM is often only about 3–10.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。

How to use this model to check yourself: first state what it predicts, which measurement could refute it, and in what parameter range it fails; if you cannot state these three things, you have only memorised a term.

### 模型 4：Impedance matching decides reflection 阻抗匹配決定反射

折射率 n 決定相位速度，阻抗 z = √(μ/ε) 決定界面反射；n = −1 但 z ≠ 1 一樣大反射。

The refractive index n determines the phase velocity, and the impedance z = √(μ/ε) determines reflection at an interface; even with n = −1, if z ≠ 1 there will still be strong reflection.

具體例子 / Worked example: 完美透鏡要同時 n = −1 同 z = 1，先至冇反射又聚焦。

Worked example: a perfect lens must have n = −1 and z = 1 at the same time before it can both avoid reflection and focus.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。

How to use this model to check yourself: first state what it predicts, which measurement could refute it, and in what parameter range it fails; if you cannot state these three things, you have only memorised a term.

### 模型 5：Transformation optics and phase gradients 變換光學與相位梯度

Leonhardt 2006 同 Pendry 2006 指出：扭曲座標等價於設計 ε、μ 張量，隱身斗篷由此而生。

Leonhardt in 2006 and Pendry in 2006 pointed out that distorting coordinates is equivalent to designing ε and μ tensors, and the invisibility cloak arose from this.

具體例子 / Worked example: Yu 2011 嘅超表面相位梯度改寫 Snell 定律，把體積超材料壓成一層薄膜。

Worked example: Yu's 2011 metasurface phase gradient rewrote Snell's law, flattening a bulk metamaterial into a single thin film.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。

How to use this model to check yourself: first state what it predicts, which measurement could refute it, and in what parameter range it fails; if you cannot state these three things, you have only memorised a term.

## 問題 2：根本分歧 Fundamental Disagreements

**專家在哪 3 個地方存在根本分歧？各方最強論點是什麼？**

**In which 3 places do experts fundamentally disagree? What is each side's strongest argument?**

### 分歧 1：Is retrieved n unique? 反演折射率係咪唯一

- **甲方最強論點 Side A:** 支持派：由反射透射 S 參數反演 ε、μ、n，喺亞波長極限自洽。

  Side A's strongest argument — the supporting side: retrieving ε, μ and n from the reflection and transmission S-parameters is self-consistent in the sub-wavelength limit.

- **乙方最強論點 Side B:** 質疑派：支路選擇（branch ambiguity）同空間色散令 n 依賴入射角，唔再係材料常數。

  Side B's strongest argument — the sceptical side: branch selection (branch ambiguity) and spatial dispersion make n depend on the angle of incidence, so it is no longer a material constant.

- **點裁決 Adjudication:** 裁決方法：變厚度、變角度重複反演，n 唔變先可信。

  How to adjudicate — the adjudication method: repeat the retrieval while varying the thickness and the angle; only if n does not change is it trustworthy.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。

When reading a disagreement, do not rush to take sides; ask which definition, which set of data and which precision range each side is using; many disputes are in fact differences in definition and in scope of applicability.

### 分歧 2：Loss: engineering problem or fundamental limit? 損耗係工程定根本限制

- **甲方最強論點 Side A:** 工程派：用低損耗材料、增益補償、超導或全介電諧振可以大幅壓低損耗。

  Side A's strongest argument — the engineering side: using low-loss materials, gain compensation, superconductors or all-dielectric resonances can greatly reduce the loss.

- **乙方最強論點 Side B:** 根本派：因果性同諧振本質令負參數頻段必然伴隨吸收，增益又帶噪聲同不穩定。

  Side B's strongest argument — the fundamental side: causality and the very nature of resonance mean that a frequency band with negative parameters is necessarily accompanied by absorption, and gain in turn brings noise and instability.

- **點裁決 Adjudication:** 現實係中間：微波段損耗可控，光學段仍然係主要瓶頸。

  How to adjudicate: the reality lies in between: loss in the microwave band is controllable, while the optical band remains the main bottleneck.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。

When reading a disagreement, do not rush to take sides; ask which definition, which set of data and which precision range each side is using; many disputes are in fact differences in definition and in scope of applicability.

### 分歧 3：Bulk metamaterial vs metasurface 體積超材料 vs 超表面

- **甲方最強論點 Side A:** 體積派：三維結構先做到完整 ε、μ 張量同隱身斗篷。

  Side A's strongest argument — the bulk side: only three-dimensional structures can deliver complete ε and μ tensors and an invisibility cloak.

- **乙方最強論點 Side B:** 超表面派：單層相位梯度已可做透鏡、偏折、全息，製造簡單好多。

  Side B's strongest argument — the metasurface side: a single-layer phase gradient can already make lenses, beam deflectors and holograms, and fabrication is much simpler.

- **點裁決 Adjudication:** 趨勢明顯偏向超表面，但需要體積效應（例如負折射成像）時體積結構仍不可替代。

  How to adjudicate: the trend clearly favours metasurfaces, but when a volumetric effect is needed (for example, negative-refraction imaging), bulk structures remain irreplaceable.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。

When reading a disagreement, do not rush to take sides; ask which definition, which set of data and which precision range each side is using; many disputes are in fact differences in definition and in scope of applicability.

## 問題 3：深度理解問題 Deep-Understanding Questions

**生成 10 個能區分深度理解與死背知識的問題。**

**Generate 10 questions that can distinguish deep understanding from rote memorisation.**

1. 點解單元尺寸必須遠細過波長，先可以定義有效 ε 同 μ？

   Why must the unit-cell size be far smaller than the wavelength before effective ε and μ can be defined?

2. 負折射率入面，相速度、群速度同坡印廷矢量方向有咩關係？

   In a negative refractive index, what is the relationship between the directions of the phase velocity, the group velocity and the Poynting vector?

3. 點用金屬線陣列同開口諧振環分別實現負 ε 同負 μ？

   How can a wire array and a split-ring resonator be used to realise negative ε and negative μ, respectively?

4. 完美透鏡點解可以突破繞射極限，實際限制係咩？

   Why can a perfect lens break through the diffraction limit, and what are its practical limitations?

5. Cloaking 斗篷嘅 ε、μ 張量點由座標變換推導出嚟？

   How are the ε and μ tensors of a cloaking cloak derived from a coordinate transformation?

6. 點解負折射必然伴隨強色散同損耗？

   Why is negative refraction necessarily accompanied by strong dispersion and loss?

7. 由 S 參數反演 n 時，支路歧義點處理？

   When retrieving n from the S-parameters, how is branch ambiguity handled?

8. 超表面相位梯度點改寫 Snell 定律？

   How does a metasurface phase gradient rewrite Snell's law?

9. 近零折射率材料有咩獨特應用同代價？

   What unique applications do near-zero-index materials have, and what is the cost?

10. 設計一個微波負折射棱鏡實驗，點排除假負折射訊號？

    Design a microwave negative-refraction prism experiment: how would you rule out false negative-refraction signals?

答題要求：每題先畀結論，再畀推導或數量級估計，最後講失效條件同一個可檢驗後果；淨係寫定義唔合格。

Answer requirements: for each question, first give the conclusion, then give a derivation or an order-of-magnitude estimate, and finally state the failure conditions and one testable consequence; writing only definitions does not pass.

## Deep Dive 1 — Effective medium and homogenisation 有效介質與均勻化

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Unit cell | 單元胞 | a ≪ λ required | 需要 a 遠細過 λ |
| Effective parameters | 有效參數 | ε_eff, μ_eff, n_eff | 有效介電磁導折射率 |
| Spatial dispersion | 空間色散 | n depends on k | n 依賴波矢 |
| Retrieval | 參數反演 | From S-parameters | 由 S 參數反演 |

### 關鍵方程 Key equation

$$n_{eff}=-\sqrt{\epsilon_{eff}\mu_{eff}},\qquad z=\sqrt{\mu_{eff}/\epsilon_{eff}},\qquad a\ll\lambda$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。

How to read an equation: go through each symbol and state its units and physical role, then look at limiting cases (a parameter going to zero, going to infinity, high and low temperature) to see how the equation changes, and finally ask which term is largest in a real system.

均勻化本質係平均化：波長尺度上睇唔到單元細節，只感受到平均極化同磁化。

Homogenisation is in essence averaging: on the scale of the wavelength, the details of the unit cells cannot be seen, and only the average polarisation and magnetisation are felt.

a/λ 太大會出現 Bragg 繞射同空間色散，嗰陣係光子晶體，唔係超材料。

If a/λ is too large, Bragg diffraction and spatial dispersion appear, and then it is a photonic crystal, not a metamaterial.

反演時要揀啱平方根支路，保證 Im n ≥ 0（無源介質吸收）同連續性。

When retrieving parameters, the correct square-root branch must be chosen, ensuring Im n ≥ 0 (absorption in a passive medium) and continuity.

報告 n 時必須同時報 a/λ、入射角同厚度，否則數字冇意義。

When reporting n, a/λ, the angle of incidence and the thickness must be reported at the same time; otherwise the number is meaningless.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。

Common misconceptions must be actively ruled out: treating an approximation as a law, treating correlation as causation, and treating a single-sample result as a universal conclusion are the most common pitfalls in this field.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。

Practical checklist: do the parameters have units, is the order of magnitude reasonable, what is the control group, which error term is largest, and how sensitive is the conclusion to the assumptions?

```mermaid
graph TD
    A[亞波長結構 Sub-wavelength]-->B[平均響應 Averaged response]
    B-->C[有效參數 Effective params]
    C-->D{a/lambda 夠細? Small enough?}
    D-->|係 Yes|E[超材料 Metamaterial]
    D-->|否 No|F[光子晶體 Photonic crystal]
```

## Deep Dive 2 — Wires, split rings and double-negative media 金屬線、諧振環與雙負介質

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Wire array | 金屬線陣列 | Diluted plasma, negative ε | 稀釋等離子體負 ε |
| Split ring | 開口諧振環 | LC resonance, μ response | LC 諧振磁響應 |
| Plasma frequency | 等離子頻率 | Set by geometry | 由幾何決定 |
| Double negative | 雙負 | ε<0 and μ<0 overlap | 兩者同負重疊 |

### 關鍵方程 Key equation

$$\epsilon(\omega)=1-\frac{\omega_p^2}{\omega(\omega+i\gamma)},\qquad \mu(\omega)=1-\frac{F\omega^2}{\omega^2-\omega_0^2+i\Gamma\omega}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。

How to read an equation: go through each symbol and state its units and physical role, then look at limiting cases (a parameter going to zero, going to infinity, high and low temperature) to see how the equation changes, and finally ask which term is largest in a real system.

金屬線陣列把等離子頻率由紫外拉低到微波，線間距同線半徑決定 ω_p。

A wire array pulls the plasma frequency down from the ultraviolet to the microwave range, and the wire spacing and wire radius determine ω_p.

SRR 係 LC 諧振器：環係電感，開口係電容，磁場垂直穿環先激發。

An SRR is an LC resonator: the ring is the inductance, the split is the capacitance, and it is excited only when the magnetic field passes perpendicularly through the ring.

μ 喺諧振上方一小段頻率為負，所以雙負頻帶窄而且損耗高。

μ is negative over a small range of frequencies above the resonance, so the double-negative frequency band is narrow and the loss is high.

Shelby 2001 用棱鏡折射實驗直接量到負角，係左手材料嘅關鍵證據。

Shelby in 2001 used a prism refraction experiment to measure the negative angle directly, which is key evidence for left-handed materials.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。

Common misconceptions must be actively ruled out: treating an approximation as a law, treating correlation as causation, and treating a single-sample result as a universal conclusion are the most common pitfalls in this field.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。

Practical checklist: do the parameters have units, is the order of magnitude reasonable, what is the control group, which error term is largest, and how sensitive is the conclusion to the assumptions?

```mermaid
graph TD
    A[金屬線 Wires]-->C[負 epsilon]
    B[諧振環 SRR]-->D[負 mu]
    C-->E[雙負重疊 Double-negative]
    D-->E
    E-->F[負折射 Negative refraction]
```

## Deep Dive 3 — Perfect lens and evanescent waves 完美透鏡與倏逝波

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Evanescent wave | 倏逝波 | Carries sub-λ detail | 載亞波長細節 |
| Surface resonance | 表面諧振 | Amplifies evanescent field | 放大倏逝場 |
| Diffraction limit | 繞射極限 | About λ/2 resolution | 約半波長解像 |
| Loss limit | 損耗限制 | Caps amplification | 限制放大倍數 |

### 關鍵方程 Key equation

$$T(k_x)\sim e^{+|k_x|d}\ \text{(ideal }n=-1\text{)},\qquad \Delta \sim \frac{\lambda}{\ln(1/\mathrm{Im}\,n)}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。

How to read an equation: go through each symbol and state its units and physical role, then look at limiting cases (a parameter going to zero, going to infinity, high and low temperature) to see how the equation changes, and finally ask which term is largest in a real system.

普通透鏡丟失倏逝波，所以解像止步 λ/2；Pendry 2000 指出 n = −1 平板會放大倏逝波補償衰減。

An ordinary lens loses the evanescent waves, so its resolution stops at λ/2; Pendry pointed out in 2000 that an n = −1 slab amplifies the evanescent waves to compensate for their decay.

放大來自表面等離子諧振，損耗一出現，高 k_x 成分先被截斷。

The amplification comes from surface plasmon resonance, and as soon as loss appears, the high-k_x components are the first to be cut off.

Fang 2005 用銀薄膜做超透鏡，喺近紫外做到約 λ/6 解像。

Fang in 2005 used a silver thin film to make a superlens, achieving a resolution of about λ/6 in the near ultraviolet.

完美透鏡係近場器件，物體要貼近透鏡，唔係遠場望遠鏡替代品。

A perfect lens is a near-field device: the object must sit close to the lens, and it is not a replacement for a far-field telescope.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。

Common misconceptions must be actively ruled out: treating an approximation as a law, treating correlation as causation, and treating a single-sample result as a universal conclusion are the most common pitfalls in this field.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。

Practical checklist: do the parameters have units, is the order of magnitude reasonable, what is the control group, which error term is largest, and how sensitive is the conclusion to the assumptions?

```mermaid
graph TD
    A[物體 Object]-->B[傳播波 Propagating]
    A-->C[倏逝波 Evanescent]
    B-->D[n=-1 平板 Slab]
    C-->D
    D-->E[亞波長像 Sub-lambda image]
```

## Deep Dive 4 — Transformation optics and cloaking 變換光學與隱身

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Coordinate transform | 座標變換 | Bend ray paths | 彎曲光線路徑 |
| Tensor parameters | 張量參數 | Anisotropic ε, μ | 各向異性參數 |
| Reduced cloak | 簡化斗篷 | Non-magnetic approx. | 非磁近似 |
| Bandwidth limit | 頻寬限制 | Resonant, narrowband | 諧振窄頻 |

### 關鍵方程 Key equation

$$\epsilon'=\frac{\Lambda\epsilon\Lambda^{T}}{\det\Lambda},\qquad \mu'=\frac{\Lambda\mu\Lambda^{T}}{\det\Lambda}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。

How to read an equation: go through each symbol and state its units and physical role, then look at limiting cases (a parameter going to zero, going to infinity, high and low temperature) to see how the equation changes, and finally ask which term is largest in a real system.

變換光學核心：麥克斯韋方程喺座標變換下形式不變，扭曲空間等價於設計材料張量。

The core of transformation optics: Maxwell's equations keep their form under a coordinate transformation, so distorting space is equivalent to designing material tensors.

理想圓柱斗篷需要 ε、μ 分量由 0 到無窮變化，實際做唔到，要用簡化參數。

An ideal cylindrical cloak requires the ε and μ components to vary from 0 to infinity, which cannot be done in practice, so simplified parameters must be used.

Schurig 2006 喺微波段實現第一個簡化斗篷，量到散射明顯降低。

Schurig in 2006 realised the first simplified cloak in the microwave band and measured a marked reduction in scattering.

斗篷頻寬受諧振同因果性限制，寬頻隱身仍然係開放問題。

Cloak bandwidth is limited by resonance and causality, and broadband invisibility remains an open problem.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。

Common misconceptions must be actively ruled out: treating an approximation as a law, treating correlation as causation, and treating a single-sample result as a universal conclusion are the most common pitfalls in this field.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。

Practical checklist: do the parameters have units, is the order of magnitude reasonable, what is the control group, which error term is largest, and how sensitive is the conclusion to the assumptions?

```mermaid
graph TD
    A[入射波 Incident]-->B[斗篷區 Cloak region]
    B-->C[光線繞行 Rays bend around]
    C-->D[出射波 Exit wave]
    B-->E[隱藏物體 Hidden object]
```

## Deep Dive 5 — Metasurfaces, active and nonlinear 超表面與主動調控

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Phase gradient | 相位梯度 | Anomalous refraction | 異常折射 |
| Huygens surface | 惠更斯表面 | Electric+magnetic dipole | 電磁偶極同調 |
| Tunable | 可調 | Voltage heat light | 電壓熱光調控 |
| Nonlinear | 非線性 | Intensity-dependent n | 強度依賴折射率 |

### 關鍵方程 Key equation

$$n_t\sin\theta_t-n_i\sin\theta_i=\frac{\lambda_0}{2\pi}\frac{d\Phi}{dx}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。

How to read an equation: go through each symbol and state its units and physical role, then look at limiting cases (a parameter going to zero, going to infinity, high and low temperature) to see how the equation changes, and finally ask which term is largest in a real system.

Yu 2011 廣義 Snell 定律：界面相位梯度直接加到動量守恆入面。

Yu's 2011 generalised Snell's law: the interfacial phase gradient is added directly into momentum conservation.

惠更斯超表面同時調電偶極同磁偶極，可以高效率透射加任意相位。

A Huygens metasurface tunes the electric dipole and the magnetic dipole at the same time, so it can transmit with high efficiency while adding an arbitrary phase.

主動超表面用載流子注入、相變材料或液晶做電控光束偏折，係 LiDAR 固態掃描嘅候選。

Active metasurfaces use carrier injection, phase-change materials or liquid crystals to deflect a beam under electrical control, and they are candidates for solid-state LiDAR scanning.

Engheta 2007 提出納米電路觀點：超材料單元可以當光學電路元件設計。

Engheta in 2007 proposed the nanocircuit viewpoint: metamaterial unit cells can be designed as optical circuit elements.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。

Common misconceptions must be actively ruled out: treating an approximation as a law, treating correlation as causation, and treating a single-sample result as a universal conclusion are the most common pitfalls in this field.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。

Practical checklist: do the parameters have units, is the order of magnitude reasonable, what is the control group, which error term is largest, and how sensitive is the conclusion to the assumptions?

```mermaid
graph TD
    A[入射波 Incident]-->B[超表面 Metasurface]
    B-->C[相位梯度 Phase gradient]
    C-->D[異常折射 Anomalous angle]
    B-->E[主動調控 Active tuning]
    E-->D
```

## 詳解 Detailed Solutions

### 詳解 1：亞波長條件

**題目 Question:** 點解單元尺寸必須遠細過波長，先可以定義有效 ε 同 μ？

Question: Why must the unit-cell size be far smaller than the wavelength before effective ε and μ can be defined?

a ≪ λ 時波感受唔到單元細節，平均極化定義 ε_eff、μ_eff。

When a ≪ λ, the wave cannot feel the details of the unit cells, and the average polarisation defines ε_eff and μ_eff.

a 接近 λ/2 時 Bragg 繞射出現，響應依賴方向同波矢，均勻化失效。

When a approaches λ/2, Bragg diffraction appears, the response depends on direction and wavevector, and homogenisation fails.

實務取 a < λ/4 起步，並用變角度反演驗證 n 穩定。

In practice, start with a < λ/4, and use retrieval at varying angles to verify that n is stable.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 2：負折射方向

**題目 Question:** 負折射率入面，相速度、群速度同坡印廷矢量方向有咩關係？

Question: In a negative refractive index, what is the relationship between the directions of the phase velocity, the group velocity and the Poynting vector?

ε、μ 同負時，k、E、H 成左手系，坡印廷矢量 S 同 k 反向。

When ε and μ are both negative, k, E and H form a left-handed system, and the Poynting vector S points opposite to k.

相速度沿 k 方向，即係指向波源；能量仍然向外流，群速度同 S 同向。

The phase velocity is along the direction of k, that is, pointing towards the wave source; energy still flows outwards, and the group velocity is in the same direction as S.

折射角取負號，Snell 定律形式不變但 n 為負。

The refraction angle takes a negative sign: Snell's law keeps its form, but n is negative.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 3：負 ε 與負 μ

**題目 Question:** 點用金屬線陣列同開口諧振環分別實現負 ε 同負 μ？

Question: How can a wire array and a split-ring resonator be used to realise negative ε and negative μ, respectively?

金屬線陣列等效稀釋等離子體，ω < ω_p 時 ε 為負，幾何決定 ω_p。

A wire array is equivalent to a diluted plasma: when ω < ω_p, ε is negative, and the geometry determines ω_p.

SRR 係 LC 諧振，諧振上方窄頻段 μ 為負，環尺寸同開口電容定 ω_0。

An SRR is an LC resonance: μ is negative in a narrow frequency band above the resonance, and the ring size and the split capacitance set ω_0.

兩者頻段重疊先有雙負同負折射。

Only where the two frequency bands overlap is there double negativity and negative refraction.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 4：完美透鏡限制

**題目 Question:** 完美透鏡點解可以突破繞射極限，實際限制係咩？

Question: Why can a perfect lens break through the diffraction limit, and what are its practical limitations?

n = −1 平板放大倏逝波，補償傳播衰減，理論上重建全部空間頻率。

An n = −1 slab amplifies the evanescent waves and compensates for their decay during propagation, so in theory it reconstructs all spatial frequencies.

損耗截斷高 k_x 放大，解像約 λ/ln(1/Im n)，唔係無限。

Loss cuts off the amplification at high k_x, so the resolution is about λ/ln(1/Im n), not infinite.

仲要物距近、頻寬窄、表面粗糙度敏感，係近場工具。

In addition, the object distance must be short, the bandwidth is narrow, and it is sensitive to surface roughness, so it is a near-field tool.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 5：斗篷推導

**題目 Question:** Cloaking 斗篷嘅 ε、μ 張量點由座標變換推導出嚟？

Question: How are the ε and μ tensors of a cloaking cloak derived from a coordinate transformation?

由虛擬空間到物理空間嘅座標變換 Jacobian Λ，代入 ε'、μ' 張量公式。

Take the Jacobian Λ of the coordinate transformation from virtual space to physical space, and substitute it into the tensor formulas for ε' and μ'.

圓柱斗篷把一點拉成一個洞，光線繞洞而行再回復原方向。

A cylindrical cloak stretches a single point into a hole; rays travel around the hole and then return to their original direction.

理想參數含 0 同無窮，實作要用簡化非磁版本並接受散射殘留。

The ideal parameters include both 0 and infinity, so in implementation a simplified non-magnetic version must be used and residual scattering accepted.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 6：色散與損耗必然性

**題目 Question:** 點解負折射必然伴隨強色散同損耗？

Question: Why is negative refraction necessarily accompanied by strong dispersion and loss?

Kramers-Kronig 關係綁住實部同虛部：實部快速變化嘅諧振區必然有吸收峰。

The Kramers-Kronig relations bind the real and imaginary parts together: a resonance region where the real part changes rapidly necessarily has an absorption peak.

負參數只喺諧振附近出現，所以色散陡、損耗高係結構性，唔係工藝差。

Negative parameters appear only near a resonance, so steep dispersion and high loss are structural, not a matter of poor fabrication.

緩解方法：全介電諧振、增益補償、或者接受窄頻工作。

Mitigation methods: all-dielectric resonances, gain compensation, or accepting narrowband operation.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 7：反演支路歧義

**題目 Question:** 由 S 參數反演 n 時，支路歧義點處理？

Question: When retrieving n from the S-parameters, how is branch ambiguity handled?

由 S 參數反演 n 時平方根有兩支，揀 Im n ≥ 0 保證無源吸收方向正確。

When retrieving n from the S-parameters, the square root has two branches; choosing Im n ≥ 0 ensures that the direction of passive absorption is correct.

再要求 n 隨頻率連續、變厚度結果一致，排除錯支。

In addition, require that n be continuous as a function of frequency and that results at different thicknesses agree, in order to rule out the wrong branch.

報告時附 a/λ 同角度，畀人判斷均勻化是否成立。

When reporting, attach a/λ and the angle, so that others can judge whether homogenisation holds.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 8：廣義 Snell 定律

**題目 Question:** 超表面相位梯度點改寫 Snell 定律？

Question: How does a metasurface phase gradient rewrite Snell's law?

界面相位 Φ(x) 梯度提供額外切向動量，折射角偏離經典 Snell 預測。

The gradient of the interfacial phase Φ(x) provides additional tangential momentum, so the refraction angle deviates from the classical Snell prediction.

梯度夠大時可以做到負折射或全反射轉透射等異常效應。

When the gradient is large enough, anomalous effects such as negative refraction, or total reflection turning into transmission, can be achieved.

設計上用單元尺寸或旋轉角排布 0–2π 相位覆蓋。

In design, the unit-cell size or rotation angle is varied to lay out 0–2π phase coverage.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 9：近零折射率

**題目 Question:** 近零折射率材料有咩獨特應用同代價？

Question: What unique applications do near-zero-index materials have, and what is the cost?

n 近零時相位幾乎唔隨距離變，波前被拉平，適合定向輻射同隧穿。

When n is near zero, the phase hardly changes with distance and the wavefront is flattened, which suits directive radiation and tunnelling.

代價係強色散、窄頻同阻抗失配反射大。

The costs are strong dispersion, a narrow bandwidth, and large reflection from impedance mismatch.

ENZ 材料亦可增強非線性，因為電場喺入面被放大。

ENZ materials can also enhance nonlinearity, because the electric field inside them is amplified.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

### 詳解 10：棱鏡實驗設計

**題目 Question:** 設計一個微波負折射棱鏡實驗，點排除假負折射訊號？

Question: Design a microwave negative-refraction prism experiment: how would you rule out false negative-refraction signals?

用微波棱鏡量折射角方向，同時量透射率同相位，排除吸收造成嘅假偏移。

Use a microwave prism to measure the direction of the refraction angle, and at the same time measure the transmittance and the phase, to rule out false shifts caused by absorption.

對照組用普通介電棱鏡同單負材料，確認負角只喺雙負頻段出現。

Use an ordinary dielectric prism and a single-negative material as control groups, to confirm that the negative angle appears only in the double-negative frequency band.

變入射角同樣本厚度重複，負 n 應該自洽。

Repeat while varying the angle of incidence and the sample thickness; the negative n should be self-consistent.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。

Self-check: does your answer include an order of magnitude, state the failure conditions, and give a prediction that measurement could refute? Only when all three are present does it count as deep understanding.

## 術語表 Glossary

| English | 中文 | Meaning | 意義 |
|---|---|---|---|
| Unit cell | 單元胞 | a ≪ λ required | 需要 a 遠細過 λ |
| Effective parameters | 有效參數 | ε_eff, μ_eff, n_eff | 有效介電磁導折射率 |
| Spatial dispersion | 空間色散 | n depends on k | n 依賴波矢 |
| Retrieval | 參數反演 | From S-parameters | 由 S 參數反演 |
| Wire array | 金屬線陣列 | Diluted plasma, negative ε | 稀釋等離子體負 ε |
| Split ring | 開口諧振環 | LC resonance, μ response | LC 諧振磁響應 |
| Plasma frequency | 等離子頻率 | Set by geometry | 由幾何決定 |
| Double negative | 雙負 | ε<0 and μ<0 overlap | 兩者同負重疊 |
| Evanescent wave | 倏逝波 | Carries sub-λ detail | 載亞波長細節 |
| Surface resonance | 表面諧振 | Amplifies evanescent field | 放大倏逝場 |
| Diffraction limit | 繞射極限 | About λ/2 resolution | 約半波長解像 |
| Loss limit | 損耗限制 | Caps amplification | 限制放大倍數 |
| Coordinate transform | 座標變換 | Bend ray paths | 彎曲光線路徑 |
| Tensor parameters | 張量參數 | Anisotropic ε, μ | 各向異性參數 |
| Reduced cloak | 簡化斗篷 | Non-magnetic approx. | 非磁近似 |
| Bandwidth limit | 頻寬限制 | Resonant, narrowband | 諧振窄頻 |
| Phase gradient | 相位梯度 | Anomalous refraction | 異常折射 |
| Huygens surface | 惠更斯表面 | Electric+magnetic dipole | 電磁偶極同調 |
| Tunable | 可調 | Voltage heat light | 電壓熱光調控 |
| Nonlinear | 非線性 | Intensity-dependent n | 強度依賴折射率 |

術語表嘅用法唔係背誦，而係寫作同答辯時統一用詞；同一個概念喺成份文件入面只用一個中文譯名。

The glossary is not for memorisation, but for unifying terminology in writing and in a defence; the same concept should use only one Chinese term throughout the whole document.

## 關鍵文獻 Key References

| Citation | Contribution 貢獻 |
|---|---|
| Veselago 1968 | 負折射預言 Negative refraction prediction |
| Pendry 2000 | 完美透鏡 Perfect lens |
| Smith 2000 | 左手材料實現 Left-handed composite |
| Shelby 2001 | 負折射量度 Measured negative refraction |
| Fang 2005 | 銀超透鏡 Silver superlens |
| Leonhardt 2006 | 變換光學 Transformation optics |
| Schurig 2006 | 微波斗篷 Microwave cloak |
| Engheta 2007 | 納米電路 Nanocircuits |
| Yu 2011 | 廣義 Snell 定律 Generalised Snell law |

讀文獻嘅次序建議：先讀回顧建立地圖，再讀原始論文睇證據點建立，最後讀批評同重現研究睇結論有幾穩。

Recommended order for reading the literature: first read reviews to build a map, then read the original papers to see how the evidence is built, and finally read critiques and replication studies to see how robust the conclusions are.

## 深度總結 Deep Insights Summary

1. 超材料本質係用結構設計 ε、μ，而唔係等自然界畀。

   In essence, metamaterials use structure to design ε and μ, rather than waiting for nature to provide them.

2. 損耗同色散係因果性收嘅稅，FOM 係誠實指標。

   Loss and dispersion are the tax charged by causality, and the FOM is the honest indicator.

3. 超表面把體積效應壓成薄膜，係應用主戰場。

   Metasurfaces flatten volumetric effects into thin films, and they are the main battleground for applications.

## 自學計劃 Study Plan

- 第一週：讀核心心智模型同導論，寫低每個模型嘅預測同失效條件。

  Week 1: read the core mental models and the introduction, and write down each model's predictions and failure conditions.

- 第二週：逐個 Deep Dive 做方程推導同數量級估計，唔好跳步。

  Week 2: work through the equation derivations and order-of-magnitude estimates for each Deep Dive, without skipping steps.

- 第三週：閉卷答十條深度理解問題，再對照詳解改錯。

  Week 3: answer the ten deep-understanding questions closed-book, then compare with the detailed solutions and correct your mistakes.

- 第四週：揀一篇關鍵文獻精讀，寫一頁批評：證據強弱、對照、限制。

  Week 4: choose one key paper to read closely and write a one-page critique: strength of the evidence, controls, and limitations.

- 工具：Python（NumPy, SciPy, Matplotlib）做數值驗證同繪圖，結果要連同誤差一齊報告。

  Tools: Python (NumPy, SciPy, Matplotlib) for numerical verification and plotting; results must be reported together with their uncertainties.

- 產出：一份可以畀同行重現嘅小報告，包括問題、方法、結果、誤差同限制。

  Output: a mini-report that peers can reproduce, including the question, the method, the results, the errors and the limitations.
