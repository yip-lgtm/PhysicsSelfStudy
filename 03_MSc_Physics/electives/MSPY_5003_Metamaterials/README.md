# MSPY 5003 — Metamaterials 超材料

> **HKUST MSPY_5003_Metamaterials | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 導論 Introduction

超材料係人工設計嘅亞波長結構，令電磁波「以為」自己喺一種自然界冇嘅介質入面傳播，包括負折射率、近零折射率同隱身斗篷。Metamaterials are engineered sub-wavelength structures that make waves behave as if in media nature does not provide: negative index, near-zero index, cloaking.

原文定位保留：advanced, requires full undergrad physics + math maturity，需要麥克斯韋方程、波動光學、固態物理同複變函數基礎。It assumes Maxwell equations, wave optics, solid-state basics and complex analysis.

關鍵詞 Sub-wavelength、Negative index、Cloaking 係三條主線：結構細過波長先可以談有效介電常數 ε 同磁導率 μ；ε、μ 同時為負就出現負折射；座標變換光學就畀出隱身嘅設計藍圖。Sub-wavelength structure enables effective ε and μ; both negative gives negative refraction; transformation optics blueprints cloaking.

Veselago 1968 已經預言負折射，Pendry 2000 同 Smith 2000 先用開口諧振環加金屬線陣列實現，Shelby 2001 量到負折射角。Veselago 1968 predicted it, Pendry 2000 and Smith 2000 built it with split rings and wires, Shelby 2001 measured the negative angle.

本檔案嘅讀法：先掌握五個核心心智模型，再睇三個根本分歧點樣影響判斷，然後用十條深度理解問題自測，最後逐個 Deep Dive 深入並對照詳解。How to read: master the five mental models, see how the three fundamental disagreements shape judgement, self-test with ten deep-understanding questions, then work through each Deep Dive against the detailed solutions.

學習目標要可量度：讀完之後，你應該能夠寫出關鍵方程、講明每個符號嘅物理意義、估算數量級、指出模型失效條件，同埋設計一個可以分辨 competing explanations 嘅檢驗。Measurable goals: write the key equations, explain every symbol, estimate orders of magnitude, state failure conditions, and design a test that separates competing explanations.

```mermaid
graph TD
    A[核心心智模型 Mental models] --> B[根本分歧 Disagreements]
    B --> C[深度理解問題 Questions]
    C --> D[Deep Dive 深入]
    D --> E[詳解 Solutions]
    E --> F[應用與研究 Application]
```

## 問題 1：核心心智模型 Core Mental Models

**這個領域所有專家共享的 5 個核心心智模型是什麼？What are the 5 core mental models every expert shares?**

### 模型 1：Effective medium from sub-wavelength structure 亞波長結構產生有效介質

當單元尺寸 a ≪ λ，波只感受到平均響應，可以定義有效 ε_eff、μ_eff 同 n_eff；a/λ 唔夠細，均勻化就失效。

When unit cell a is far below λ, waves see an averaged ε_eff, μ_eff, n_eff; homogenisation fails as a approaches λ.

具體例子 / Worked example: 經驗法則 a < λ/4 先開始可信，λ/10 更穩陣；光學頻段即係要做到幾十納米結構。Rules of thumb: a below λ/4, ideally λ/10 — tens of nanometres at optical frequencies.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 2：Resonant meta-atoms engineer ε and μ 諧振單元設計 ε 與 μ

金屬線陣列畀出 Drude 型負 ε，開口諧振環（SRR）畀出 Lorentz 型 μ，兩者重疊頻段就係雙負區。

Wire arrays give Drude-like negative ε, split-ring resonators give Lorentz-like μ; their overlap is the double-negative band.

具體例子 / Worked example: Smith 2000 嘅左手材料就係咁砌出嚟，代價係強色散同窄頻帶。Smith 2000 assembled left-handed material this way, at the price of strong dispersion and narrow bandwidth.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 3：Dispersion and loss are causal partners 色散與損耗係因果拍檔

Kramers-Kronig 關係話畀你聽：想要負 ε、μ 就必然喺諧振附近，損耗同色散避唔開。

Kramers-Kronig relations force negative ε and μ to live near resonances, with loss and dispersion attached.

具體例子 / Worked example: 品質因數 FOM = |Re n|/Im n 係實用指標；光學超材料 FOM 往往只有約 3–10。The figure of merit |Re n|/Im n is often only about 3–10 at optical frequencies.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 4：Impedance matching decides reflection 阻抗匹配決定反射

折射率 n 決定相位速度，阻抗 z = √(μ/ε) 決定界面反射；n = −1 但 z ≠ 1 一樣大反射。

Index n sets phase velocity, impedance z = √(μ/ε) sets interface reflection; n = −1 with z ≠ 1 still reflects strongly.

具體例子 / Worked example: 完美透鏡要同時 n = −1 同 z = 1，先至冇反射又聚焦。A perfect lens needs n = −1 and z = 1 together.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 5：Transformation optics and phase gradients 變換光學與相位梯度

Leonhardt 2006 同 Pendry 2006 指出：扭曲座標等價於設計 ε、μ 張量，隱身斗篷由此而生。

Leonhardt 2006 and Pendry 2006 showed coordinate distortion equals designing ε, μ tensors — the cloak blueprint.

具體例子 / Worked example: Yu 2011 嘅超表面相位梯度改寫 Snell 定律，把體積超材料壓成一層薄膜。Yu 2011 generalised Snell law with metasurface phase gradients, flattening bulk metamaterials into films.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

## 問題 2：根本分歧 Fundamental Disagreements

**專家在哪 3 個地方存在根本分歧？各方最強論點是什麼？Where do experts fundamentally disagree, and what is each side's strongest argument?**

### 分歧 1：Is retrieved n unique? 反演折射率係咪唯一

- **甲方最強論點 Side A:** 支持派：由反射透射 S 參數反演 ε、μ、n，喺亞波長極限自洽。Retrieval from S-parameters is self-consistent in the sub-wavelength limit.

- **乙方最強論點 Side B:** 質疑派：支路選擇（branch ambiguity）同空間色散令 n 依賴入射角，唔再係材料常數。Branch ambiguity and spatial dispersion make n angle-dependent, not a material constant.

- **點裁決 Adjudication:** 裁決方法：變厚度、變角度重複反演，n 唔變先可信。Vary thickness and angle; only invariant retrieved n is trustworthy.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 2：Loss: engineering problem or fundamental limit? 損耗係工程定根本限制

- **甲方最強論點 Side A:** 工程派：用低損耗材料、增益補償、超導或全介電諧振可以大幅壓低損耗。Low-loss materials, gain compensation and all-dielectric resonators can cut loss greatly.

- **乙方最強論點 Side B:** 根本派：因果性同諧振本質令負參數頻段必然伴隨吸收，增益又帶噪聲同不穩定。Causality ties negative parameters to absorption; gain adds noise and instability.

- **點裁決 Adjudication:** 現實係中間：微波段損耗可控，光學段仍然係主要瓶頸。Microwave loss is manageable; optical loss remains the bottleneck.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 3：Bulk metamaterial vs metasurface 體積超材料 vs 超表面

- **甲方最強論點 Side A:** 體積派：三維結構先做到完整 ε、μ 張量同隱身斗篷。Three-dimensional structures deliver full tensors and cloaks.

- **乙方最強論點 Side B:** 超表面派：單層相位梯度已可做透鏡、偏折、全息，製造簡單好多。Single-layer phase gradients already make lenses, deflectors and holograms far more simply.

- **點裁決 Adjudication:** 趨勢明顯偏向超表面，但需要體積效應（例如負折射成像）時體積結構仍不可替代。Metasurfaces dominate applications; bulk remains needed for volumetric effects.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

## 問題 3：深度理解問題 Deep-Understanding Questions

**生成 10 個能區分深度理解與死背知識的問題。Ten questions that distinguish deep understanding from memorisation.**

1. 點解單元尺寸必須遠細過波長，先可以定義有效 ε 同 μ？Why must unit cells be far smaller than λ for effective ε and μ to exist?

2. 負折射率入面，相速度、群速度同坡印廷矢量方向有咩關係？In negative index media, how do phase velocity, group velocity and Poynting vector align?

3. 點用金屬線陣列同開口諧振環分別實現負 ε 同負 μ？How do wire arrays and split rings realise negative ε and μ separately?

4. 完美透鏡點解可以突破繞射極限，實際限制係咩？Why can a perfect lens beat the diffraction limit, and what limits it in practice?

5. Cloaking 斗篷嘅 ε、μ 張量點由座標變換推導出嚟？How are cloak tensors derived from coordinate transformation?

6. 點解負折射必然伴隨強色散同損耗？Why do negative parameters inevitably bring strong dispersion and loss?

7. 由 S 參數反演 n 時，支路歧義點處理？How is branch ambiguity handled when retrieving n from S-parameters?

8. 超表面相位梯度點改寫 Snell 定律？How does a metasurface phase gradient rewrite Snell law?

9. 近零折射率材料有咩獨特應用同代價？What are near-zero-index materials good for, and at what cost?

10. 設計一個微波負折射棱鏡實驗，點排除假負折射訊號？Design a microwave negative-refraction prism test that excludes false signals.

答題要求：每題先畀結論，再畀推導或數量級估計，最後講失效條件同一個可檢驗後果；淨係寫定義唔合格。Answer format: conclusion first, then derivation or estimate, then failure conditions and one testable consequence; definitions alone do not pass.

## Deep Dive 1 — Effective medium and homogenisation 有效介質與均勻化

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Unit cell | 單元胞 | a ≪ λ required | 需要 a 遠細過 λ |
| Effective parameters | 有效參數 | ε_eff, μ_eff, n_eff | 有效介電磁導折射率 |
| Spatial dispersion | 空間色散 | n depends on k | n 依賴波矢 |
| Retrieval | 參數反演 | From S-parameters | 由 S 參數反演 |

### 關鍵方程 Key equation

$$n_{eff}=-\sqrt{\epsilon_{eff}\mu_{eff}},\qquad z=\sqrt{\mu_{eff}/\epsilon_{eff}},\qquad a\ll\lambda$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

均勻化本質係平均化：波長尺度上睇唔到單元細節，只感受到平均極化同磁化。Homogenisation is averaging: at wavelength scale only mean polarisation and magnetisation survive.

a/λ 太大會出現 Bragg 繞射同空間色散，嗰陣係光子晶體，唔係超材料。Large a/λ gives Bragg diffraction and spatial dispersion — a photonic crystal, not a metamaterial.

反演時要揀啱平方根支路，保證 Im n ≥ 0（無源介質吸收）同連續性。Choose square-root branches with Im n ≥ 0 for passive media and continuity in frequency.

報告 n 時必須同時報 a/λ、入射角同厚度，否則數字冇意義。Always report a/λ, angle and thickness alongside any retrieved n.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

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

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

金屬線陣列把等離子頻率由紫外拉低到微波，線間距同線半徑決定 ω_p。Wire arrays dilute the plasma frequency from ultraviolet to microwave via spacing and radius.

SRR 係 LC 諧振器：環係電感，開口係電容，磁場垂直穿環先激發。A split ring is an LC resonator; magnetic field through the ring drives it.

μ 喺諧振上方一小段頻率為負，所以雙負頻帶窄而且損耗高。μ turns negative only just above resonance, so the double-negative band is narrow and lossy.

Shelby 2001 用棱鏡折射實驗直接量到負角，係左手材料嘅關鍵證據。Shelby 2001 prism refraction directly measured the negative angle, key evidence for left-handed media.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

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

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

普通透鏡丟失倏逝波，所以解像止步 λ/2；Pendry 2000 指出 n = −1 平板會放大倏逝波補償衰減。Ordinary lenses lose evanescent waves; Pendry 2000 showed an n = −1 slab amplifies them back.

放大來自表面等離子諧振，損耗一出現，高 k_x 成分先被截斷。Amplification rides surface resonances; loss truncates high spatial frequencies first.

Fang 2005 用銀薄膜做超透鏡，喺近紫外做到約 λ/6 解像。Fang 2005 silver superlens reached about λ/6 resolution in the near ultraviolet.

完美透鏡係近場器件，物體要貼近透鏡，唔係遠場望遠鏡替代品。It is a near-field device; objects must sit close to the slab.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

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

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

變換光學核心：麥克斯韋方程喺座標變換下形式不變，扭曲空間等價於設計材料張量。Maxwell equations keep their form under coordinate transforms; distorted space equals designed tensors.

理想圓柱斗篷需要 ε、μ 分量由 0 到無窮變化，實際做唔到，要用簡化參數。Ideal cloaks demand parameters from zero to infinity; reduced non-magnetic versions trade performance for buildability.

Schurig 2006 喺微波段實現第一個簡化斗篷，量到散射明顯降低。Schurig 2006 built the first reduced microwave cloak with measurably reduced scattering.

斗篷頻寬受諧振同因果性限制，寬頻隱身仍然係開放問題。Cloak bandwidth is capped by resonance and causality; broadband invisibility stays open.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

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

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

Yu 2011 廣義 Snell 定律：界面相位梯度直接加到動量守恆入面。Yu 2011 generalised Snell law adds interfacial phase gradient to momentum conservation.

惠更斯超表面同時調電偶極同磁偶極，可以高效率透射加任意相位。Huygens metasurfaces balance electric and magnetic dipoles for efficient full-phase control.

主動超表面用載流子注入、相變材料或液晶做電控光束偏折，係 LiDAR 固態掃描嘅候選。Active metasurfaces steer beams electrically, candidates for solid-state LiDAR scanning.

Engheta 2007 提出納米電路觀點：超材料單元可以當光學電路元件設計。Engheta 2007 nanocircuit view treats meta-atoms as optical circuit elements.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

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

**題目 Question:** 點解單元尺寸必須遠細過波長，先可以定義有效 ε 同 μ？Why must unit cells be far smaller than λ for effective ε and μ to exist?

a ≪ λ 時波感受唔到單元細節，平均極化定義 ε_eff、μ_eff。When a is far below λ, averaged polarisation defines effective parameters.

a 接近 λ/2 時 Bragg 繞射出現，響應依賴方向同波矢，均勻化失效。Near a = λ/2 Bragg diffraction makes response directional and homogenisation fails.

實務取 a < λ/4 起步，並用變角度反演驗證 n 穩定。Start below λ/4 and verify retrieved n is angle-stable.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 2：負折射方向

**題目 Question:** 負折射率入面，相速度、群速度同坡印廷矢量方向有咩關係？In negative index media, how do phase velocity, group velocity and Poynting vector align?

ε、μ 同負時，k、E、H 成左手系，坡印廷矢量 S 同 k 反向。With both negative, k, E, H form a left-handed triad and Poynting vector opposes k.

相速度沿 k 方向，即係指向波源；能量仍然向外流，群速度同 S 同向。Phase velocity points toward the source while energy and group velocity flow outward.

折射角取負號，Snell 定律形式不變但 n 為負。Snell law keeps its form with negative n giving a negative angle.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 3：負 ε 與負 μ

**題目 Question:** 點用金屬線陣列同開口諧振環分別實現負 ε 同負 μ？How do wire arrays and split rings realise negative ε and μ separately?

金屬線陣列等效稀釋等離子體，ω < ω_p 時 ε 為負，幾何決定 ω_p。Wire arrays act as diluted plasma with negative ε below a geometry-set plasma frequency.

SRR 係 LC 諧振，諧振上方窄頻段 μ 為負，環尺寸同開口電容定 ω_0。Split rings are LC resonators with negative μ in a narrow band above resonance.

兩者頻段重疊先有雙負同負折射。Only the overlap band is double-negative with negative refraction.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 4：完美透鏡限制

**題目 Question:** 完美透鏡點解可以突破繞射極限，實際限制係咩？Why can a perfect lens beat the diffraction limit, and what limits it in practice?

n = −1 平板放大倏逝波，補償傳播衰減，理論上重建全部空間頻率。An n = −1 slab amplifies evanescent waves, restoring all spatial frequencies in theory.

損耗截斷高 k_x 放大，解像約 λ/ln(1/Im n)，唔係無限。Loss truncates high-k amplification, capping resolution near λ over log of inverse loss.

仲要物距近、頻寬窄、表面粗糙度敏感，係近場工具。Short working distance, narrow bandwidth and roughness sensitivity make it near-field only.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 5：斗篷推導

**題目 Question:** Cloaking 斗篷嘅 ε、μ 張量點由座標變換推導出嚟？How are cloak tensors derived from coordinate transformation?

由虛擬空間到物理空間嘅座標變換 Jacobian Λ，代入 ε'、μ' 張量公式。Compute the Jacobian of virtual-to-physical coordinates and insert into the tensor formulas.

圓柱斗篷把一點拉成一個洞，光線繞洞而行再回復原方向。The cylindrical cloak stretches a point into a hole; rays flow around and restore direction.

理想參數含 0 同無窮，實作要用簡化非磁版本並接受散射殘留。Ideal parameters span zero to infinity; reduced versions accept residual scattering.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 6：色散與損耗必然性

**題目 Question:** 點解負折射必然伴隨強色散同損耗？Why do negative parameters inevitably bring strong dispersion and loss?

Kramers-Kronig 關係綁住實部同虛部：實部快速變化嘅諧振區必然有吸收峰。Kramers-Kronig ties real and imaginary parts; rapid real-part variation implies absorption.

負參數只喺諧振附近出現，所以色散陡、損耗高係結構性，唔係工藝差。Negative parameters live near resonances, so steep dispersion and loss are structural.

緩解方法：全介電諧振、增益補償、或者接受窄頻工作。Mitigations: all-dielectric resonators, gain compensation, or narrowband operation.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 7：反演支路歧義

**題目 Question:** 由 S 參數反演 n 時，支路歧義點處理？How is branch ambiguity handled when retrieving n from S-parameters?

由 S 參數反演 n 時平方根有兩支，揀 Im n ≥ 0 保證無源吸收方向正確。Pick the branch with Im n ≥ 0 for passive absorption.

再要求 n 隨頻率連續、變厚度結果一致，排除錯支。Require frequency continuity and thickness invariance to exclude wrong branches.

報告時附 a/λ 同角度，畀人判斷均勻化是否成立。Report a/λ and angle so readers can judge homogenisation.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 8：廣義 Snell 定律

**題目 Question:** 超表面相位梯度點改寫 Snell 定律？How does a metasurface phase gradient rewrite Snell law?

界面相位 Φ(x) 梯度提供額外切向動量，折射角偏離經典 Snell 預測。Interfacial phase gradient adds tangential momentum, deflecting refraction from classical Snell.

梯度夠大時可以做到負折射或全反射轉透射等異常效應。Large gradients enable negative refraction and other anomalous effects.

設計上用單元尺寸或旋轉角排布 0–2π 相位覆蓋。Implement 0–2π phase coverage by varying element size or rotation.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 9：近零折射率

**題目 Question:** 近零折射率材料有咩獨特應用同代價？What are near-zero-index materials good for, and at what cost?

n 近零時相位幾乎唔隨距離變，波前被拉平，適合定向輻射同隧穿。Near-zero n flattens phase fronts, enabling directive emission and tunnelling.

代價係強色散、窄頻同阻抗失配反射大。Costs are strong dispersion, narrow bandwidth and impedance-mismatch reflection.

ENZ 材料亦可增強非線性，因為電場喺入面被放大。Epsilon-near-zero media also enhance nonlinearities via field concentration.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 10：棱鏡實驗設計

**題目 Question:** 設計一個微波負折射棱鏡實驗，點排除假負折射訊號？Design a microwave negative-refraction prism test that excludes false signals.

用微波棱鏡量折射角方向，同時量透射率同相位，排除吸收造成嘅假偏移。Measure angle, transmission and phase together to exclude absorption artefacts.

對照組用普通介電棱鏡同單負材料，確認負角只喺雙負頻段出現。Controls with ordinary dielectric and single-negative samples confirm the negative angle is band-specific.

變入射角同樣本厚度重複，負 n 應該自洽。Repeat across angles and thicknesses; negative n must stay consistent.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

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

術語表嘅用法唔係背誦，而係寫作同答辯時統一用詞；同一個概念喺成份文件入面只用一個中文譯名。Use the glossary for consistent terminology in writing and defence, one Chinese term per concept throughout.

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

讀文獻嘅次序建議：先讀回顧建立地圖，再讀原始論文睇證據點建立，最後讀批評同重現研究睇結論有幾穩。Read reviews for the map, originals for evidence construction, critiques and replications for robustness.

## 深度總結 Deep Insights Summary

1. 超材料本質係用結構設計 ε、μ，而唔係等自然界畀。Metamaterials design ε and μ by structure rather than waiting for nature.

2. 損耗同色散係因果性收嘅稅，FOM 係誠實指標。Loss and dispersion are causality's tax; FOM is the honest metric.

3. 超表面把體積效應壓成薄膜，係應用主戰場。Metasurfaces flatten bulk effects into films and dominate applications.

## 自學計劃 Study Plan

- 第一週：讀核心心智模型同導論，寫低每個模型嘅預測同失效條件。Week 1: mental models, with predictions and failure conditions written out.
- 第二週：逐個 Deep Dive 做方程推導同數量級估計，唔好跳步。Week 2: derivations and estimates for each Deep Dive, no skipped steps.
- 第三週：閉卷答十條深度理解問題，再對照詳解改錯。Week 3: answer the ten questions closed-book, then correct against solutions.
- 第四週：揀一篇關鍵文獻精讀，寫一頁批評：證據強弱、對照、限制。Week 4: critique one key paper on evidence, controls and limitations.
- 工具：Python（NumPy, SciPy, Matplotlib）做數值驗證同繪圖，結果要連同誤差一齊報告。Tools: Python with NumPy, SciPy, Matplotlib for numerical checks, reported with uncertainties.
- 產出：一份可以畀同行重現嘅小報告，包括問題、方法、結果、誤差同限制。Output: a reproducible mini-report with question, method, results, errors and limitations.

