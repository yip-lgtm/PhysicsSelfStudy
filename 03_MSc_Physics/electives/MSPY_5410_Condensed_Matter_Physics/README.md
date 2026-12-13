# MSPY 5410 — Condensed Matter Physics 凝聚態物理

> **MSc Physics | HKUST MSPY 5410 | Advanced solid-state physics**
> **進階固體物理：相變、拓撲材料、超導、多體物理**
> **Bilingual 深度自學檔案 · 中英對照**

---

## 導論：凝聚態物理研究啲乜？
## Introduction: What Condensed Matter Physics Actually Studies

凝聚態物理（condensed matter physics）研究大量粒子——典型係
$10^{23}$ 個電子同原子核——集體行為點樣產生單個粒子冇嘅性質：
磁性、超導、超流、拓撲邊緣態、奇怪金屬（strange metal）。
佢嘅核心信念係 Anderson 1972 所講嘅「多即是不同」（more is different）：
喺每一個組織層次，都出現全新嘅定律同概念，
唔可以靠「知道基本方程」就自動得到。
薛定諤方程寫得低，唔代表你預測到銅氧化物嘅超導溫度。

本課五條主線，正係原文嘅五個心智模型：
自發對稱破缺與 Landau 理論、Fermi 液體、拓撲相、
BCS 超導、量子臨界。學完之後，你應該能夠：
（1）見到任何相變，先寫序參量同自由能展開；
（2）判斷一個金屬係咪 Fermi 液體，定係已經崩潰；
（3）用拓撲不變量分類絕緣體，預測邊緣態；
（4）由 BCS 能隙方程推導 $T_c$ 同能隙嘅普適比例；
（5）用標度（scaling）語言描述量子臨界點附近嘅反常行為。

歷史座標要記牢：Landau 1956 建立 Fermi 液體理論；
Bardeen 1957、Cooper 1957、Schrieffer 1957 完成 BCS 理論
（合稱 Bardeen-Cooper-Schrieffer 1957）；
Anderson 1958 解釋無序導致局域化；
Josephson 1962 預言超導隧道效應；
Kosterlitz 1973 同 Thouless 1973 提出二維渦旋解綁相變；
Klitzing 1980 發現整數量子霍爾效應；
Thouless 1982 等人用拓撲不變量解釋佢嘅量子化；
Kane 2005 同 Mele 2005 提出量子自旋霍爾效應同 Z₂ 分類；
Hertz 1976 同 Millis 1993 建立量子臨界嘅場論框架，
Sachdev 2011 嘅專著將佢系統化。
Ginzburg 1950 同 Landau 1950 嘅唯象超導理論，
則係成個 Landau 範式最成功嘅應用之一。

---

## 問題 1：5 個核心心智模型
## Question 1: The 5 Core Mental Models

### 核心心智模型 1：自發對稱破缺創造湧現秩序
**Spontaneous symmetry breaking creates emergent order.**

Landau 理論嘅主張：相變就係序參量（order parameter）$\psi$
由零變非零，對稱性自發降低。自由能展開成 $\psi$ 嘅冪級數，
極小化就得到相圖同臨界指數。鐵磁體嘅磁化強度 $\mathbf{M}$
打破旋轉對稱 $SO(3)$；超流氦嘅 $\psi=\sqrt{n}e^{i\phi}$
打破 $U(1)$ 相位對稱；晶體打破平移同旋轉對稱；
向列相（nematic）嘅對稱無跡張量 $Q_{ij}$ 將 $SO(3)$ 降到 $SO(2)$。
專家嘅反射動作：見到新相，第一句問「序參量係乜、打破咩對稱」。
呢套語言嘅威力在於普適性——唔同材料、同一套方程。

### 核心心智模型 2：Fermi 液體解釋點解金屬咁相似
**Fermi liquid theory explains why metals behave so similarly.**

Landau 1956 嘅洞見：強相互作用嘅電子系統，低能激發仍然
好似弱相互作用嘅準粒子（quasiparticle），只係質量重整化為 $m^*$、
壽命有限。費米面（Fermi surface）附近色散線性化
$E(\mathbf{k})\approx\hbar v_F(|\mathbf{k}|-k_F)$。
由此得到普適預言：比熱 $C_V=\gamma T$、電阻 $\rho=\rho_0+AT^2$、
磁化率近乎常數。銅、鋁、重費米子化合物化學性質天差地遠，
低溫行為卻同一副模樣，原因就喺呢度。
而 Fermi 液體崩潰嘅地方——一維 Luttinger 液體、
量子臨界點、銅氧化物奇怪金屬——正係新物理嘅入口。

### 核心心智模型 3：拓撲相由整數不變量分類
**Topological phases are classified by integer invariants.**

有啲絕緣體唔可以用局域序參量區分，卻屬於唔同相：
Chern 數 $C=\frac{1}{2\pi}\int_{\mathrm{BZ}}\Omega(\mathbf{k})\,d^2k$
或者時間反演保護嘅 Z₂ 不變量唔同，就唔可以喺唔關閉帶隙嘅情況下
連續變形到對方。Thouless 1982 證明霍爾電導量子化
$\sigma_{xy}=Ce^2/h$ 嘅整數正係呢個拓撲不變量。
體-邊對應保證：拓撲非平庸嘅體，邊界必然有無帶隙態。
呢個模型將「相」嘅概念由對稱破缺擴展到拓撲分類，
係過去四十年凝聚態最重要嘅概念革命。

### 核心心智模型 4：BCS 理論——吸引相互作用產生配對
**BCS theory: pairing from an attractive interaction.**

電子之間本來庫侖排斥，但聲子媒介可以喺費米面附近
產生淨吸引。Cooper 1956 證明：費米海之上任意弱吸引
都令一對電子形成束縛態（Cooper pair）。
Bardeen 1957 等人將呢個想法推廣到多體凝聚：
所有配對相干疊加，打開能隙 $\Delta$，且
$\Delta(0)=1.76\,k_BT_c$ 係與材料細節無關嘅普適比例。
超導嘅零電阻、Meissner 效應、磁通量子化、Josephson 效應，
全部由「宏觀波函數相位相干」一條線串起。

### 核心心智模型 5：量子臨界主宰零溫相變
**Quantum criticality governs phase transitions at zero temperature.**

溫度趨零時，熱漲落消失，量子漲落（海森堡不確定性）接管。
調參數 $g$（壓力、摻雜、磁場）驅動嘅連續相變喺
量子臨界點（quantum critical point, QCP）發生，
影響範圍喺溫度-參數相圖上張開成扇形（quantum critical fan）。
Hertz 1976 嘅理論將臨界漲落寫成玻色場嘅有效作用量，
標度關係 $T\sim|g-g_c|^{z\nu}$ 連接溫度同參數距離，
其中 $z$ 係動力學臨界指數、$\nu$ 係關聯長度指數。
Sachdev 2011 系統整理呢套標度理論。
好多非常規超導同奇怪金屬行為，都被理解為 QCP 扇形入面嘅物理。

```mermaid
graph TD
    A[Condensed matter 凝聚態] --> B[Symmetry breaking 對稱破缺]
    A --> C[Fermi liquid Fermi液體]
    A --> D[Topological phases 拓撲相]
    A --> E[BCS superconductivity BCS超導]
    A --> F[Quantum criticality 量子臨界]
    B --> G[Order parameter 序參量]
    C --> H[Quasiparticles 準粒子]
    D --> I[Edge states 邊緣態]
    E --> J[Cooper pairs Cooper對]
    F --> K[Strange metal 奇怪金屬]
```

---

## 問題 2：3 個根本分歧
## Question 2: Three Fundamental Disagreements

### 根本分歧 1：BCS–BEC  crossover——超導同玻色凝聚係咪同一回事？
**BCS versus BEC: are superconductivity and Bose condensation the same thing?**

| 面向 Aspect | BCS 區 BCS regime | BEC 區 BEC regime |
|---|---|---|
| 相互作用 | 弱吸引 $k_Fa\ll-1$ | 強吸引 $k_Fa\gg+1$ |
| 配對尺寸 | $\xi\gg$ 粒子間距，大 Cooper 對 | $\xi\ll$ 間距，緊束縛分子 |
| 能隙 | $\Delta\ll E_F$ | $\Delta\gg E_F$（束縛能主導） |
| 化學勢 | $\mu\approx E_F>0$ | $\mu<0$ |
| 原型 | 常規超導體 | 超冷原子分子凝聚 |

- **連續派最強論點**：調散射長度 $a$，系統由 BCS 平滑過渡到 BEC，
  冇相變；超冷費米氣體實驗完整掃描成條 crossover，
  證明兩者係同一相嘅兩端。原文提到 De Picciotto 等人 2001 年
  喺半導體-超導結構嘅 Andreev 反射工作，
  亦係配對圖像連續性嘅早期證據之一。
- **區分派最強論點**：物理機制根本唔同——BCS 係費米面不穩定性，
  $T_c$ 由配對決定；BEC 係預先形成嘅玻色子凝聚，
  $T_c$ 由相位相干（超流剛度）決定。
  高溫超導體入面「配對溫度」同「相干溫度」分離，
  正係呢個區分嘅實驗表現，唔可以一句「平滑過渡」抹走。
- **裁決方法**：同時量度能隙、超流密度同化學勢隨耦合嘅演化，
  睇邊個尺度控制 $T_c$。

### 根本分歧 2：拓撲絕緣體定對稱保護拓撲相——邊個框架更根本？
**Topological insulators versus symmetry-protected topological phases.**

| 面向 Aspect | 拓撲絕緣體 TI | SPT 相 |
|---|---|---|
| 保護對稱 | 時間反演 | 時間反演、粒子-空穴、手徵等 |
| 分類 | Z₂（2D、3D） | 0、Z、Z₂ 視維度對稱而定 |
| 體態 | 有帶隙絕緣 | 有帶隙絕緣 |
| 邊緣 | 受保護導電通道 | 受保護邊緣態 |
| 例子 | Bi₂Se₃、HgTe 量子阱 | 整數量子霍爾、拓撲超導 |

- **TI 中心派**：Kane 2005 嘅 Z₂ 同 HgTe、Bi₂Se₃ 嘅實驗實現
  係領域嘅引擎；先有材料，分類表先有意義。
  König 等人 2007 年喺 HgTe/CdTe 量子阱觀察到量子自旋霍爾效應，
  係理論預言先於實驗嘅典範。
- **SPT 統一派**：TI 只係十重分類表嘅一格；
  真正根本嘅係「對稱類 × 維度 → 分類」嘅完整結構，
  連拓撲超導、Majorana 邊緣模式都一併涵蓋。
  唔用 SPT 語言，就講唔清點解某啲邊緣態可以被對稱允許嘅微擾消除。
- **裁決方法**：睇邊個框架預言到新材料或新邊緣現象；
  歷史上兩者互補——分類表指路，材料驗證。

### 根本分歧 3：量子臨界嘅理論工具——Hertz-Millis 定泛函重整化群？
**Hertz-Millis versus functional RG for quantum criticality.**

| 面向 Aspect | Hertz-Millis | 泛函 RG |
|---|---|---|
| 出發點 | 積分走費米子，剩玻色序參量作用量 | 完整動量殼層流動方程 |
| 臨界指數 | 平均場加修正（$d+z>4$ 時） | 非平均場 $z$、$\nu$ |
| 弱點 | 強耦合、危險無關變量 | 近似截斷難控制 |
| 適用 | 清潔巡遊磁體 | 無序、強關聯系統 |

- **Hertz-Millis 派**：Hertz 1976 同 Millis 1993 嘅框架
  將量子臨界映射到 $d+z$ 維經典臨界，簡單、可計算、
  對巡遊鐵磁同反鐵磁 QCP 俾出明確預言。
- **批評派**：積分走費米子會產生非解析項，
  一維同二維費米面嘅奇異性令高斯固定點唔穩定；
  重費米子實驗嘅指數同預言對唔上，
  顯示費米面本身喺臨界點重構（Kondo 破壞圖像），
  唔可以當背景積分走。
- **裁決方法**：比較 $C/T$、電阻指數、霍爾係數跨 QCP 嘅行為，
  分辨自旋密度波圖像定 Kondo 破壞圖像。

```mermaid
graph TD
    A[Disagreements 分歧] --> B[BCS BEC crossover]
    A --> C[TI versus SPT]
    A --> D[Hertz-Millis versus RG]
    B --> E[What controls Tc 邊個尺度控制Tc]
    C --> F[Classification table 分類表]
    D --> G[Fermi surface reconstruction 費米面重構]
```

---

## 問題 3：10 個深度理解問題
## Question 3: Ten Questions That Distinguish Deep Understanding

1. 俾 Ginzburg-Landau 自由能 $F=\alpha(T)|\psi|^2+\frac{\beta}{2}|\psi|^4$，
   推導相界同臨界指數 $\beta=1/2$。
   **Derive the phase boundary and exponent from GL theory.**
2. Fermi 液體點解預言 $\rho(T)=\rho_0+AT^2$？由電子-電子散射相空間推導。
   **Why T-squared resistivity? Derive from phase space.**
3. Chern 數點解必須係整數？點樣連到 $\sigma_{xy}=Ce^2/h$ 嘅可測量性？
   **Why is the Chern number quantized and measurable?**
4. 銅氧化物贗能隙（pseudogap）點樣挑戰 Fermi 液體圖像？
   **How does the pseudogap challenge Fermi liquid theory?**
5. 由 BCS 能隙方程推導 $\Delta(0)=1.76\,k_BT_c$，講明每步近似。
   **Derive the BCS ratio, stating every approximation.**
6. 拓撲邊緣態點解唔怕無序？Anderson 局域化同拓撲保護點共存？
   **How do Anderson localization and topological protection coexist?**
7. Kosterlitz-Thouless 相變嘅渦旋解綁機制，同普通二級相變有咩本質分別？
   **How does vortex unbinding differ from ordinary criticality?**
8. 二維電子氣加 Rashba 自旋-軌道耦合，推導自旋劈裂同自旋織構。
   **Derive Rashba splitting and spin texture.**
9. 銅氧化物同位素效應點解唔係 BCS 嘅 $\alpha=0.5$？說明啲乜？
   **Why is the cuprate isotope exponent not one half?**
10. 非 Fermi 液體 FL* 相點樣由 spinon-holon 分解同規範場產生？
    **How can spinon-holon decomposition produce an FL-star phase?**

---

## Deep Dive 1：自發對稱破缺與 Landau 理論
## Deep Dive 1: Spontaneous Symmetry Breaking and Landau Theory

| 系統 System | 序參量 Order parameter | 破缺對稱 Broken symmetry |
|---|---|---|
| 鐵磁體 Ferromagnet | $\mathbf{M}$ 磁化強度 | 旋轉 $SO(3)$ |
| 超流 He-4 Superfluid | $\psi=\sqrt{n}e^{i\phi}$ | $U(1)$ 相位 |
| 超導體 Superconductor | $\psi$ Cooper 對振幅 | $U(1)$ 規範 |
| 晶體 Crystal | 應變張量 $\epsilon_{ij}$／密度波 | 平移加旋轉 |
| 向列相 Nematic | $Q_{ij}$ 對稱無跡張量 | $SO(3)\to SO(2)$ |

Ginzburg-Landau 自由能泛函（Ginzburg 1950 唯象超導理論嘅推廣）：

$$F[\psi]=\int d^3r\left[\alpha(T)|\psi|^2+\frac{\beta}{2}|\psi|^4+\frac{\hbar^2}{2m}|\nabla\psi|^2\right]$$

對 $\psi^*$ 變分極小化，均匀解滿足：

$$\alpha(T)\psi+\beta|\psi|^2\psi=0$$

近 $T_c$ 取 $\alpha(T)\approx\alpha_0(T-T_c)$、$\beta>0$：
$T>T_c$ 時 $\psi=0$（對稱相）；$T<T_c$ 時
$|\psi|=\sqrt{-\alpha/\beta}\propto(T_c-T)^{1/2}$（破缺相）。

平均場臨界指數一覽（$t=(T-T_c)/T_c$）：
$\beta=1/2$（序參量）、$\gamma=1$（磁化率 $\chi\sim|t|^{-\gamma}$）、
$\delta=3$（臨界等溫線）、$\alpha=0$（比熱跳變）、
$\nu=1/2$（關聯長度 $\xi\sim|t|^{-\nu}$）。
真實三維 Ising 系統 $\beta\approx0.326$，同平均場差好遠——
差異嚟自臨界漲落，Landau 理論本身冇包含。

**Ginzburg 判據**：平均場成立嘅條件係關聯體積入面
漲落能量細過凝聚能。Ginzburg 數
$G_i\sim\left(k_BT_c/\Delta C\,\xi_0^3\right)^2$（$\Delta C$ 比熱跳變、
$\xi_0$ 零溫關聯長度）；約化溫度 $|t|\gg G_i$ 時平均場可信，
$|t|\lesssim G_i$ 時漲落主宰，要用重整化群。
常規超導體 $\xi_0$ 大、$G_i\sim10^{-12}$，平均場幾乎處處成立；
液氦同高溫超導 $G_i$ 大，臨界區寬得多。
（原文 Ginzburg 判據公式寫法有誤，呢度用標準形式。）

Goldstone 定理補充：連續對稱破缺必然產生無能隙激發
（自旋波、聲子、超流嘅相位模），呢啲就係低溫物理嘅主角。

```mermaid
graph TD
    A[Phase transition 相變] --> B{T below Tc}
    B -->|Yes 是| C[Ordered psi nonzero 有序]
    B -->|No 否| D[Disordered psi zero 無序]
    C --> E[Broken symmetry 對稱破缺]
    E --> F[Goldstone modes Goldstone模]
    D --> G[Full symmetry 完整對稱]
    C --> H[Critical exponents 臨界指數]
```

---

## Deep Dive 2：Fermi 液體理論
## Deep Dive 2: Fermi Liquid Theory

Landau 1956 嘅假設：緩慢「打開」相互作用，
單粒子態一對一連續演化成準粒子態，
電荷、自旋、統計不變，質量變 $m^*$，壽命變有限。
準粒子衰變率由相空間限制：

$$\tau^{-1}\propto(\epsilon-E_F)^2+(\pi k_BT)^2$$

正因為衰變率喺費米面趨零，準粒子喺低能先至定義良好。

三大普適預言：
比熱 $C_V=\gamma T$，$\gamma=\frac{\pi^2}{3}k_B^2D^*(E_F)$
（$D^*$ 含 $m^*$ 嘅態密度）；磁化率
$\chi=\mu_0\mu_B^2D^*(E_F)/(1+F_0^a)$，
$F_0^a$ 係 Landau 參數，量度自旋通道相互作用；
電阻 $\rho=\rho_0+AT^2$，$T^2$ 嚟自電子-電子散射率正比 $T^2$，
而且需要 Umklapp 過程先至耗散動量——
純粹正常散射守恆總動量，唔產生電阻，呢點成日被忽略。

**崩潰清單**（非 Fermi 液體訊號）：
$\rho\sim T^n$、$n<2$（銅氧化物 $n=1$）；
$C_V/T$ 發散或對數增長；磁化率反常溫度依賴。
崩潰發生喺：一維（Luttinger 液體，自旋-電荷分離）、
量子臨界點附近、準二維強關聯系統、重費米子 QCP。
Fermi 液體理論嘅價值一半在於佢嘅成功，
另一半在於佢精確話你知邊度開始唔成功。

```mermaid
graph TD
    A[Fermi liquid Fermi液體] --> B[Quasiparticle 準粒子]
    B --> C[Renormalized mass 重整化質量]
    B --> D[Long lifetime 長壽命]
    A --> E[Specific heat gamma T]
    A --> F[Resistivity T squared]
    A --> G{Breakdown 崩潰?}
    G -->|1D 一維| H[Luttinger liquid]
    G -->|QCP 臨界點| I[Non-Fermi liquid]
    G -->|Cuprates 銅氧化物| J[Strange metal 奇怪金屬]
```

---

## Deep Dive 3：拓撲相——由量子霍爾到拓撲絕緣體
## Deep Dive 3: Topological Phases of Matter

整數量子霍爾效應（Klitzing 1980）：
$\sigma_{xy}=\nu e^2/h$，平台精確到 $10^{-9}$ 量級，
成為電阻標準。Thouless 1982 等人（TKNN 公式）證明：

$$\sigma_{xy}=\frac{e^2}{h}\sum_{n\ \mathrm{occ}}C_n,\qquad C_n=\frac{1}{2\pi}\int_{\mathrm{BZ}}\Omega_n(\mathbf{k})\,d^2k$$

其中 Berry 聯絡 $\mathbf{A}_n=i\langle u_n|\nabla_{\mathbf{k}}u_n\rangle$，
Berry 曲率 $\Omega_n=\partial_{k_x}A_y^n-\partial_{k_y}A_x^n$。
$C_n$ 係整數，因為佢係波函數相位喺布里淵區環面（torus）上嘅繞數。

量子自旋霍爾效應（Kane 2005、Mele 2005）：
時間反演對稱下總 Chern 數為零，但 Z₂ 不變量 $\nu$ 可以非零，
邊緣有螺旋通道——自旋上向右、自旋下向左，
背散射被時間反演禁戒。三維強 TI（Bi₂Se₃ 家族，
體帶隙約 0.3 eV）表面有單個 Dirac 錐，自旋-動量鎖定。

分類表（節錄，完整版係十重分類）：
一維無對稱：Z（繞數）；二維破壞 TRS：Z（Chern）；
二維有 TRS：Z₂；三維有 TRS：Z₂（強 TI）；
三維 TRS 加粒子-空穴：Z（拓撲超導候選）。
讀表方法：先定維度同對稱類，再查分類，最後先至問材料。

```mermaid
graph TD
    A[Topological phases 拓撲相] --> B[1D SSH winding 繞數]
    A --> C[2D Chern number]
    A --> D[2D Z2 quantum spin Hall]
    A --> E[3D strong TI 強拓撲絕緣體]
    C --> F[Chiral edge 手徵邊緣]
    D --> G[Helical edge 螺旋邊緣]
    E --> H[Surface Dirac cone 表面錐]
    F --> I[Quantized Hall 量子化霍爾]
    G --> J[Conductance 2e2 over h]
```

---

## Deep Dive 4：超導 BCS 理論
## Deep Dive 4: Superconductivity — BCS Theory

BCS 哈密頓量（約化模型，只保留費米面附近配對散射）：

$$H=\sum_{\mathbf{k}\sigma}\xi_{\mathbf{k}}c^\dagger_{\mathbf{k}\sigma}c_{\mathbf{k}\sigma}+\sum_{\mathbf{k}\mathbf{k}'}V_{\mathbf{k}\mathbf{k}'}c^\dagger_{\mathbf{k}\uparrow}c^\dagger_{-\mathbf{k}\downarrow}c_{-\mathbf{k}'\downarrow}c_{\mathbf{k}'\uparrow}$$

平均場近似將四算符項拆成反常平均
$\Delta_{\mathbf{k}}=-\sum_{\mathbf{k}'}V_{\mathbf{k}\mathbf{k}'}\langle c_{-\mathbf{k}'\downarrow}c_{\mathbf{k}'\uparrow}\rangle$，
Bogoliubov 對角化俾出準粒子能量
$E_{\mathbf{k}}=\sqrt{\xi_{\mathbf{k}}^2+|\Delta|^2}$——
費米面處打開能隙 $2\Delta$。

常數吸引模型 $V_{\mathbf{k}\mathbf{k}'}=-V$（$|\xi|<\hbar\omega_D$）下，
零溫能隙方程：

$$\frac{1}{N(0)V}=\int_0^{\hbar\omega_D}\frac{d\xi}{\sqrt{\xi^2+\Delta^2}}=\mathrm{arsinh}\frac{\hbar\omega_D}{\Delta}\approx\ln\frac{2\hbar\omega_D}{\Delta}$$

解得 $\Delta(0)=2\hbar\omega_D\,e^{-1/N(0)V}$。
$T_c$ 處 $\Delta\to0$，方程俾出
$k_BT_c=1.13\,\hbar\omega_D\,e^{-1/N(0)V}$。
兩式相除，材料參數全部消去：

$$\frac{\Delta(0)}{k_BT_c}=1.76$$

呢個普適比例係 BCS 最靚嘅預言之一，鋁、錫、鉛等
弱耦合超導體都吻合；鉛偏差較大，因為強耦合修正。
指數依賴 $e^{-1/N(0)V}$ 亦解釋點解 $T_c$ 對材料參數咁敏感，
同埋微擾論點解永遠算唔到超導——佢對耦合非解析。

Josephson 1962 效應：兩超導體弱連接，電流
$I=I_c\sin(\phi_1-\phi_2)$；加電壓 $V$ 時相位以
$\hbar\dot{\delta}=2eV$ 演化，輻射頻率 $\omega=2eV/\hbar$。
應用包括 SQUID 磁強計同電壓標準 $V=nh/2e$。
Abrikosov 1957 嘅第二類超導渦旋格子，
則解釋高臨界磁場材料點樣容納磁通。

```mermaid
graph TD
    A[Electrons 電子] --> B[Phonon attraction 聲子吸引]
    B --> C[Cooper pairs 配對]
    C --> D[Condensation 凝聚]
    D --> E[Gap Delta 能隙]
    E --> F[Meissner effect 邁斯納效應]
    E --> G[Zero resistance 零電阻]
    D --> H[Phase coherence 相位相干]
    H --> I[Josephson effect]
    H --> J[Flux quantization 磁通量子化]
```

---

## Deep Dive 5：量子臨界現象與奇怪金屬
## Deep Dive 5: Quantum Critical Phenomena

量子臨界點：$T=0$ 時由調參數 $g$ 驅動嘅連續相變。
關聯長度同關聯時間標度：

$$\xi\sim|g-g_c|^{-\nu},\qquad \xi_\tau\sim\xi^z\sim|g-g_c|^{-z\nu}$$

溫度提供能量尺度 $k_BT$，當 $k_BT$ 大過
$|g-g_c|^{z\nu}$ 對應嘅能隙尺度，系統「感覺」唔到自己
喺邊一邊，行為由 QCP 主宰——呢個就係量子臨界扇形。
自由能密度標度 $f\sim|g-g_c|^{\nu(d+z)}$，
由此推出比熱、磁化率等熱力學量嘅反常冪次。

例子一覽：巡遊鐵磁 QCP（$z=3$）、反鐵磁 QCP（$z=2$）、
Bose-Hubbard 超流-Mott 轉變（$z=2$，粒子-空穴對稱點 $z=1$）、
重費米子反鐵磁 QCP（$C/T\sim-\ln T$）、
銅氧化物最佳摻雜附近嘅奇怪金屬（$\rho\sim T$ 線性到高溫）。

奇怪金屬嘅三種解釋路線：
（1）量子臨界散射——臨界玻色模令散射率 $\tau^{-1}\propto T$；
（2）Planckian 耗散——$\tau=\hbar/k_BT$ 係量子力學允許嘅最快散射，
線性電阻係「最差金屬」嘅標誌；
（3）parton 規範場——電子分解成 spinon 同 holon，
規範漲落產生非 Fermi 液體自能
$\mathrm{Im}\,\Sigma(\omega,T)\propto\max(\omega,T)$
（邊緣 Fermi 液體，marginal Fermi liquid）。
三條路線邊條啱，至今未有共識，係凝聚態最活躍嘅戰場之一。

```mermaid
graph TD
    A[Phase diagram 相圖] --> B[Tuning parameter g 調參數]
    A --> C[Temperature 溫度]
    B --> D[Ordered phase 有序相]
    B --> E[Disordered phase 無序相]
    B --> F[Quantum critical point 量子臨界點]
    F --> G[Quantum critical fan 臨界扇形]
    G --> H[Linear resistivity 線性電阻]
    G --> I[No quasiparticles 無準粒子]
    C -->|T to zero| F
```

---

## 詳解 1：Landau 理論推導 $\beta=1/2$
## Solution 1: Deriving Beta Equals One Half

鐵磁自由能 $F=F_0+\alpha(T)M^2+\frac{\beta}{4}M^4-HM$，
極小化 $\partial F/\partial M=0$ 得
$2\alpha M+\beta M^3-H=0$。
$H=0$ 時解 $M=0$ 或 $M^2=-2\alpha/\beta$。
$\alpha=\alpha_0(T-T_c)$，所以 $T<T_c$ 時
$M\propto(T_c-T)^{1/2}$，即 $\beta=1/2$。
有效性由 Ginzburg 判據控制：三維 Heisenberg 系統
$G_i$ 唔細，近 $T_c$ 漲落修正指數到 $\beta\approx0.365$。
平均場嘅價值係俾出相圖骨架同指數之間嘅標度關係，
唔係俾出精確指數。

## 詳解 2：$T^2$ 電阻嘅相空間推導
## Solution 2: Phase-Space Origin of T-Squared Resistivity

電子-電子散射要同時滿足能量守恆同 Pauli 原理：
入射電子能量喺 $E_F$ 以上約 $k_BT$ 範圍，
散射後兩個電子都要落入 $E_F$ 以上約 $k_BT$ 嘅空態，
相空間體積正比 $(k_BT)^2$，所以
$\tau^{-1}\propto T^2$，電阻 $\rho=\rho_0+AT^2$。
補充條件：需要 Umklapp 或多帶效應先至耗散總動量；
單帶拋物線色散嘅正常散射唔產生電阻。
$A$ 係數同 $\gamma^2$ 嘅比例（Kadowaki-Woods 關係）
係重費米子物理嘅經驗標誌。

## 詳解 3：Chern 數量子化
## Solution 3: Chern Number Quantization

二帶模型 $H(\mathbf{k})=d_0I+\mathbf{d}(\mathbf{k})\cdot\boldsymbol{\sigma}$，
下帶 Berry 曲率
$\Omega=\frac12\hat{\mathbf{d}}\cdot(\partial_{k_x}\hat{\mathbf{d}}\times\partial_{k_y}\hat{\mathbf{d}})$。
Chern 數係映射 $\hat{\mathbf{d}}:\mathrm{BZ}\to S^2$ 嘅繞數，
繞數必然係整數，所以 $C\in\mathbb{Z}$。
TKNN 公式將佢連到可測量嘅 $\sigma_{xy}=Ce^2/h$。
實驗驗證：Klitzing 1980 嘅量子化平台。
拓撲保護嘅根源：整數唔可以連續變，
無序只要唔關閉遷移率帶隙，平台就唔郁。

## 詳解 4：贗能隙挑戰 Fermi 液體
## Solution 4: Pseudogap Versus Fermi Liquid

欠摻雜銅氧化物喺 $T_c$ 以上、$T^*$ 以下，
費米面部分（反節點區）態密度被壓抑，電阻、比熱、NMR
全部偏離 Fermi 液體預言，但又未有長程有序。
挑戰在於：Fermi 液體假設成個費米面都係準粒子，
贗能隙顯示費米面可以「碎裂」成費米弧（Fermi arc）。
解釋分兩派：預配對（preformed pairs）派認為
Cooper 對先形成、相位後相干；競爭有序派認為
電荷密度波等有序喺作怪。裁決要靠動量分辨譜學同
超流密度嘅溫度依賴同時量度。

## 詳解 5：BCS 比例 1.76 嘅完整推導
## Solution 5: Full Derivation of the 1.76 Ratio

零溫：$\frac{1}{N(0)V}=\ln\frac{2\hbar\omega_D}{\Delta(0)}$
（弱耦合 $\hbar\omega_D\gg\Delta$）。
$T_c$ 處能隙方程線性化，積分俾出
$\frac{1}{N(0)V}=\ln\frac{2e^\gamma\hbar\omega_D}{\pi k_BT_c}$，
$\gamma\approx0.577$ 係 Euler 常數。
兩式相減消去 $N(0)V$ 同 $\omega_D$：
$\Delta(0)=\frac{\pi}{e^\gamma}k_BT_c\approx1.76\,k_BT_c$。
近似清單：常數態密度、常數吸引、Debye 截斷、平均場。
（原文推導中間步驟嘅因子同符號有誤，結論啱；
呢度俾出正確版本，考試要寫呢個。）
強耦合材料比例偏高，正好量度偏離 BCS 弱耦合圖像嘅程度。

## 詳解 6：無序與拓撲保護共存
## Solution 6: Disorder and Topological Protection

Anderson 1958：強無序令體態局域化，變成 Anderson 絕緣體。
拓撲邊緣態唔同：螺旋邊緣背散射被時間反演禁戒，
手徵邊緣根本冇反方向通道，局域化無從發生。
所以加無序嘅效果係：體態先局域化（幫手絕緣），
邊緣態保持導電——無序反而令拓撲輸運更乾淨，
量子霍爾平台嘅寬度正係嚟自局域態。
失效條件：磁性無序破壞 TRS，或無序強到關閉遷移率帶隙，
拓撲相本身被摧毀，進入拓撲 Anderson 絕緣體等新相。

## 詳解 7：Kosterlitz-Thouless 相變
## Solution 7: Kosterlitz-Thouless Transition

二維 XY 模型：Mermin-Wagner 定理禁止有限溫長程有序，
但 Kosterlitz 1973 同 Thouless 1973 指出
拓撲激發（渦旋-反渦旋對）嘅綁定-解綁構成另一種相變。
$T<T_{KT}$：渦旋成對綁定，關聯函數冪次衰減（準長程有序）；
$T>T_{KT}$：自由渦旋 proliferate，關聯指數衰減。
標誌係超流密度嘅普適跳變
$\rho_s(T_{KT}^-)=2m^2k_BT_{KT}/\pi\hbar^2$，
同關聯長度嘅本質奇異性
$\xi\sim\exp(b/\sqrt{t})$——唔係冪次，所以冇普通臨界指數。
實驗：氦膜、薄膜超導、二維超冷原子。

## 詳解 8：Rashba 自旋劈裂
## Solution 8: Rashba Spin Splitting

結構反演不對稱嘅二維電子氣，Rashba 哈密頓量
$H_R=\alpha_R(\boldsymbol{\sigma}\times\mathbf{p})\cdot\hat{z}/\hbar$。
本徵值 $E_\pm(k)=\hbar^2k^2/2m^*\pm\alpha_R k$：
費米圓劈裂成兩個，自旋期望值垂直於動量、繞費米圓旋轉，
兩個分支旋轉方向相反。
$\alpha_R$ 由垂直電場控制，閘壓可調——
Datta-Das 自旋場效應電晶體嘅原理就係用閘壓
控制自旋進動角度。呢個效應亦係拓撲超導同
自旋-軌道矩器件嘅基礎零件。

## 詳解 9：同位素效應
## Solution 9: Isotope Effect

BCS 預言 $T_c\propto\omega_D\propto M^{-1/2}$，
同位素指數 $\alpha=0.5$，常規超導體大致吻合，
係聲子媒介配對嘅經典證據。
銅氧化物最佳摻雜 $\alpha$ 接近零，欠摻雜區又變大，
顯示配對膠水（pairing glue）唔係（唔止係）聲子，
電子關聯（自旋漲落等）參與其中；
但 $\alpha$ 隨摻雜變化亦提醒：聲子可能喺
贗能隙或條紋序入面扮演配角。單一數字唔可以定案，
要同能隙對稱性（$d$ 波節點）等證據一齊睇。

## 詳解 10：FL* 與 spinon-holon 分解
## Solution 10: FL-Star and Spinon-Holon Decomposition

FL*（分數化 Fermi 液體）設想：電子分解為
帶自旋唔帶電嘅 spinon 同帶電唔帶自旋嘅 holon，
兩者由 emergent 規範場綁定。
費米面體積唔再遵守 Luttinger 定理嘅大費米面，
而係細口袋——同欠摻雜銅氧化物量子振盪觀察到嘅
細費米口袋呼應。規範漲落令準粒子自能反常，
產生非 Fermi 液體行為，同時保留拓撲序。
呢個圖像優美但證據未定案：細口袋亦可以用
電荷密度波摺疊大費米面解釋。分辨兩者，
要睇口袋體積隨摻雜嘅演化同拓撲序嘅獨立證據。

---

## 深度總結 Deep Insights Summary

1. **對稱破缺係通用語言** — Landau 理論用序參量統一
   鐵磁、超流、超導、晶體；漲落修正指數，唔推翻框架。
2. **Fermi 液體解釋金屬嘅普適性** — 準粒子圖像預言
   $\rho\sim T^2$、$C\sim T$；佢崩潰嘅邊界就係新物理地圖。
3. **拓撲係第二種秩序** — Chern 數同 Z₂ 分類唔靠局域序參量，
   邊緣態受整數保護，Thouless 1982 同 Kane 2005 係里程碑。
4. **BCS 係微觀理論嘅典範** — 一個哈密頓量推出能隙、
   1.76 比例、同位素效應、Josephson 效應，Bardeen 1957 至今仍係標竿。
5. **量子臨界組織相圖** — QCP 扇形解釋奇怪金屬同非常規超導嘅位置，
   Sachdev 2011 嘅標度理論係入門鑰匙。

**自學建議 Study plan**
- 必讀：Marder《Condensed Matter Physics》；
  Sachdev 2011《Quantum Phase Transitions》；
  Tinkham《Introduction to Superconductivity》。
- 基礎補強：Kittel、Ashcroft-Mermin 嘅能帶同費米面章節。
- 工具：Python 數值解 BCS 能隙方程；Kwant 算拓撲邊緣輸運；
  緊束縛模型計 Haldane 模型 Chern 數。
- 產出：三份小報告——Landau 指數同實驗比較、
  Haldane 模型相圖、BCS 比例嘅數值驗證。

**Key references 關鍵文獻**
- Landau 1956, *Sov. Phys. JETP* 3, 920 — Fermi 液體理論。
- Bardeen 1957, *Phys. Rev.* 108, 1175 — BCS 超導理論。
- Anderson 1958, *Phys. Rev.* 109, 1492 — 無序局域化。
- Josephson 1962, *Phys. Lett.* 1, 251 — 超導隧道效應。
- Kosterlitz 1973, *J. Phys. C* 6, 1181 — 渦旋解綁相變。
- Hertz 1976, *Phys. Rev. B* 14, 1165 — 量子臨界場論。
- Klitzing 1980, *Phys. Rev. Lett.* 45, 494 — 整數量子霍爾效應。
- Thouless 1982, *Phys. Rev. Lett.* 49, 405 — TKNN 拓撲解釋。
- Kane 2005, *Phys. Rev. Lett.* 95, 226801 — 量子自旋霍爾效應。
- Sachdev 2011, *Quantum Phase Transitions* — 量子相變專著。
