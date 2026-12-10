# MSDM 5002 — Scientific Visualization

> **HKUST MSc Data-Driven Modeling core | Scientific Programming and Visualization | 3 credits**
> **中英雙語自學筆記：以 Python 科學計算、資料視覺化、動畫與清晰溝通為主軸**

本課程在 HKUST 官方課程目錄的正式名稱是 **Scientific Programming and Visualization**。課程描述涵蓋 Python、SciPy、NumPy、Matplotlib，並介紹 MATLAB、Mathematica、Excel 和 R；應用資料包括科學計算、日常生活、社交媒體、商業、醫學影像與流體動力學。課程列出的學習成果包括編寫程式、選擇清晰圖形、製作資料演變動畫，以及清楚呈現簡單科學問題的結果。[1] 官方課程頁列為 3 學分。[1]

本筆記把可視化視為一條由問題、資料、編碼、畫面到解讀的可驗證流程。學習重點不是追求裝飾效果，而是建立能保留單位、不確定性、尺度與資料結構的表示法。

## 課程範圍與可檢驗成果

完成本自學單元後，學習者應能以 NumPy 建立數值陣列，以 SciPy 或一般數值方法處理科學資料，並用 Matplotlib 產生有標籤、單位及圖說的圖形。這些內容直接對應 HKUST 目錄所列的 Python 科學程式與可視化工具。[1]

學習者亦應能辨識資料是連續量、類別、時間序列、向量場或影像網格，據此選擇線圖、散點圖、直方圖、等高線或影像圖。官方課程的學習成果明列「選擇合適圖形」、「建立動畫以顯示資料演變」及「解決簡單科學問題並清楚展示結果」。[1]

前置能力建議為基本 Python、代數、函數圖形、陣列索引與讀取 CSV 檔案。這是實作所需的學習建議；官方課程頁未在這門課的描述中列出先修課程。[1]

### 5MM：核心心智模型

#### MM1 — 視覺化是一個有損的編碼管線

原始資料不會直接「出現在」圖上。分析者先選擇資料欄位、尺度、幾何標記與視覺通道，再由螢幕或印刷媒介呈現。每一步都可能丟失資訊，也可能引入偏差。Card、Mackinlay 與 Shneiderman 在《Readings in Information Visualization》（1999）將視覺表示視為資料到圖形表徵的轉換問題；科學圖形的責任是使重要結構可見，而非暗示未被測量的量。[2]

可把一個標量場寫成 $f(x,y)$，繪圖映射則是 $g:(x,y,f)\mapsto (X,Y,C)$，其中 $X,Y$ 是畫面位置，$C$ 是顏色或亮度。假設 $f$ 是 $64\times64$ 網格，共有 4,096 個值；將其映射到 256 階色盤時，許多不同數值必須共享相同顏色。量化與螢幕解析度因此構成真實資訊限制。

設計時要追問：哪個差異會被保留？哪個差異因色彩、投影、抽樣或遮擋而消失？這個模型適用於所有圖形，從一維實驗曲線到三維醫學影像。

#### MM2 — 圖形幾何必須符合資料型態

圖形標記本身帶有語義。連續時間序列適合以線段連結有序測量；彼此獨立的樣本應用點標記；類別資料不應以暗示連續順序的漸層呈現。Cleveland 與 McGill（1984）比較圖形感知任務，指出位置沿共同尺度通常比面積或角度更容易精確判斷。[3]

若量測為 $y(t)$，線圖的橫軸保留時間順序；若資料是成對測量 $(x_i,y_i)$，散點圖呈現關係但不應自動連線。把 20 個不同樣本以折線相連，等於加入資料中不存在的中間狀態。反過來，把每日 365 個測量畫成無序點，也會削弱時間結構。

讀圖時先識別觀測單位、順序與尺度，再判斷圖形幾何是否忠實保留這三項資訊。這比先挑選流行圖型更可靠。

#### MM3 — 顏色是有數學順序的資料編碼

色盤須對應變數語義。單向增加的正值量適合順序色盤；以零或基準值為中心的正負偏差適合發散色盤；週期角度適合首尾接合的循環色盤；無順序類別適合定性色盤。Matplotlib 文件將這四類分開說明，並指出 `viridis`、`plasma`、`inferno`、`magma`、`cividis` 屬感知均勻順序色盤。[4]

若溫度偏差 $\Delta T$ 在 $-5$ 至 $+5\ ^\circ\mathrm C$ 間變化，零是物理參考點，可用以零為中心的發散色盤；若濃度由 $0$ 到 $100\ \mathrm{mol\,m^{-3}}$，順序色盤更合適。Matplotlib 將其感知均勻順序色盤以 256 個色階示範；若映射不均勻，視覺差異不再與數值差異一致。[4] Fourier（1822）以級數表示週期函數，今日頻譜圖常將其係數映射至顏色或位置；Maxwell（1865）以場線圖示電磁場，顯示物理量的空間結構可經圖形表徵。

不要只靠紅綠區分類別。Wong（2011）討論紅綠色覺缺陷對圖形閱讀的影響；用色之外再加符號、線型或直接標籤，可令圖在灰階及色覺差異下仍可讀。[5]

#### MM4 — 不確定性是資料的一部分，不是裝飾

每一筆估計值都由測量、抽樣或模型假設產生。若只畫平均值 $\bar{x}$，讀者看不到散布、估計誤差或樣本數。獨立同分布樣本的標準誤為 $SE=s/\sqrt{n}$；它描述樣本平均估計的標準差，不等於單筆觀測的標準差 $s$。

例如 $s=2.0\ \mathrm{K}$、$n=25$ 時，$SE=0.40\ \mathrm{K}$。把標準差畫成「平均值的誤差」會誇大平均數估計的不確定度；把標準誤當成個體散布則會低估資料變異。誤差棒必須在圖說中說明表示標準差、標準誤、信賴區間或其他量。

估計相關性時，逐點誤差棒未必足以描述共同不確定性。此時應補充協方差、信賴帶或模型殘差，並標明計算方法。

#### MM5 — 可重現輸出從資料到檔案都要可追溯

一張可發表圖不只是一個螢幕截圖。程式碼應明確記錄資料清理、座標變換、色彩正規化、隨機種子、圖說與輸出格式。Matplotlib 的 `Figure` 包含 `Axes`、色條、圖例、註記等 Artist；以物件導向介面保留這個結構，較易檢查與修改。[6]

例如將固定模擬資料與繪圖程式版本一起保存，輸出 PDF 供矢量圖形排版，並輸出 PNG 供預覽。設定 300 dpi 只對點陣輸出解析度有意義；它不會增加原始資料資訊，也不是所有期刊圖的通用規格。最終尺寸、字體與格式須跟隨目標期刊的作者指南。

可重現性也包含對互動圖記錄篩選條件及資料版本。若互動視圖是分析依據，應能以程式或匯出資料重建相同結果。

### 3DG：設計上的根本分歧

#### DG1 — 靜態圖還是互動圖？

**立場 A：靜態圖優先。** 靜態圖易於在文章、投影片和列印品中固定尺寸閱讀；相同檔案能被作者與讀者反覆檢視。Tufte（1983）以圖形的資訊密度與清楚比較為設計主題，支持減少無助判讀的裝飾。[7]

**立場 B：互動視圖支援探索。** Shneiderman（1996）提出概覽、縮放與篩選、按需細節的互動探索框架，指出互動可讓使用者在大型資料中往返搜尋。[8]

**核心張力：** 靜態輸出有穩定呈現優勢，但不能讓讀者改變焦點；互動能揭示局部結構，卻需要介面、資料載入和可重現狀態。課程中的實務解法是讓互動視圖支援探索，再以明確圖說和可匯出的靜態圖報告關鍵發現。

#### DG2 — 追求精確讀值，還是突出整體模式？

**立場 A：精確比較優先。** Cleveland 與 McGill（1984）強調位置判讀的準確性。若任務是比較多個測量值，使用共同基線的點圖或線圖較容易比較。[3]

**立場 B：模式辨識優先。** 當資料是空間場或影像，等高線、熱圖、體積渲染能快速顯示形狀、界面與局部結構，但精確數值讀取不如游標讀值或數值標註直接。

**核心張力：** 圖形能讓整體結構一目了然，也可能使細節讀值變得模糊。需要定量比較時加入刻度、色條或抽樣曲線；只在需要辨認形態時，不應為每個像素塞入標籤。

#### DG3 — 連續色階還是離散色階？

**立場 A：連續色階。** 對連續物理量，連續映射保留變化感；感知均勻的色階可降低局部色差與資料梯度不一致的風險。[4]

**立場 B：離散分級。** 分級圖例能強調實用閾值，例如溫度是否超過材料相變參考值，並讓不同區間直接可比較。分級同時捨棄區間內差異，分類邊界也可能製造視覺跳變。

**核心張力：** 連續映射保留數值漸變；分級映射強調決策類別。色階選擇應由測量尺度及研究問題決定，而不是為了讓畫面更鮮豔。

### 10Q：深度問題與答案

#### Q1. 為何線圖與散點圖不可互換？

**Question:** What information is added when points are connected by a line?
線段表示相鄰觀測之間存在可排序的連續過程。時間、距離或掃描參數通常提供這種順序。

若樣本只是獨立受試者或不同材料配方，連線會暗示未測量的中間狀態。散點圖則顯示觀測值而不主張樣本間連續變化。

使用折線前先檢查橫軸是否有自然順序，以及相鄰點之間是否具解釋意義。若時間不等距，橫軸應使用真實時間座標，而非序列編號。

#### Q2. 如何為數值資料選色盤？

**Question:** Which colormap encodes magnitude, signed deviation, phase, and categories?
順序資料用明暗或飽和度呈單向變化。發散資料以中間色連接兩端，適用於零偏差或目標值兩側。

循環色盤適用相位及風向等首尾相接的量。定性色盤用於沒有順序的類別。Matplotlib 文件將此四類作為不同用途，不應混為同一種色盤選擇。[4]

最後檢查灰階、色覺差異與背景對比。若兩個區域代表研究上重要的不同類別，另加標記或文字，不以色相作唯一線索。[5]

#### Q3. 標準差、標準誤與信賴區間各回答甚麼？

**Question:** Why must an error bar name its statistical meaning?
標準差 $s$ 描述觀測值的散布；標準誤 $s/\sqrt n$ 描述樣本平均估計的抽樣變異尺度。信賴區間則依指定統計程序構造，涵蓋參數的不確定性。

三者數值可能差異很大。例如 $s=2$、$n=25$ 時，標準誤是 $0.4$。若圖例沒有說明誤差棒定義，讀者無法判斷它描述樣本分散還是平均值估計。

因此圖軸或圖說需給出誤差棒類型、樣本數與區間方法。分布偏斜或樣本相依時，也應使用適當模型而非直接套用獨立樣本公式。

#### Q4. 為何對數軸能改變「差異」的視覺解讀？

**Question:** What does equal distance mean on a logarithmic axis?
線性軸上相等距離表示相同絕對差；對數軸上相等距離表示相同倍率。以底數 10 的軸為例，1、10、100、1000 各相差一個 decade。

對數尺度適用於正值且跨越多個數量級的資料。零與負值無法直接放入一般對數軸；不能為了視覺方便任意刪除或偏移這些資料。

軸標籤要明示對數刻度，圖說可指出比較的是比例變化。若受眾預期線性差值，對數軸可能讓絕對差異不直觀。

#### Q5. 何時熱圖會掩蓋資料問題？

**Question:** What must be checked before displaying a matrix with `imshow`?
`imshow` 把規則網格的矩陣元素映射到像素。若網格間距不均，單純使用 `imshow` 會將不等距座標顯成等距；應使用明確座標的 `pcolormesh` 或其他適配繪法。

還須指定原點方向、縱橫比、缺值表示及色彩正規化。`origin='lower'` 常用於笛卡兒座標，影像索引慣例則可能從左上開始。方向錯誤會把資料翻轉。

色條應標示物理量與單位。若資料跨多數量級，先說明線性或對數正規化，避免顏色對應含糊。

#### Q6. 動畫比一組靜態圖多提供甚麼？

**Question:** When does animation show genuine temporal structure?
動畫可呈現狀態隨時間變化，例如波場傳播或流體速度場演化。每一影格仍須保留一致座標範圍、色階與時間標示，否則自動重縮放會使同一顏色在不同影格代表不同數值。

播放速度也可能不等於物理時間。應標明時間步長及播放倍率，並在重要轉折處提供靜態圖或可逐格檢視的輸出。

若觀眾需要精確比較，將代表性時刻以多面板圖呈現通常比只靠播放影片更容易重讀。

#### Q7. 3D 表面圖對平面場有何代價？

**Question:** Why can perspective make a two-dimensional field harder to read?
將 $z=f(x,y)$ 畫成高度表面會加入透視、遮擋與投影。前景區域可能遮住後景，視角改變亦會改變表觀斜率。

若任務是定位峰值或比較整個平面，可用等高線或熱圖，並以色條編碼 $z$。若坡度及表面形狀本身重要，3D 表面才可能有額外資訊。

可用同一組數值生成 2D 等高線及 3D 表面作比較，確認三維效果沒有隱藏關鍵區域。

#### Q8. 圖形中的單位放在哪裏最清楚？

**Question:** How do units preserve dimensional meaning?
軸標籤應寫物理量和單位，例如 `Time $t$ (s)`、`Temperature $T$ (K)`。這讓讀者分辨數值尺度與物理量綱。

若使用無因次化變數，寫出定義，例如 $x/L$，並在圖說交代特徵長度 $L$。不可把不同量綱資料放在同一刻度而未作解釋。

色條也需要名稱與單位。包含單位的圖可讓人檢查量級是否符合模型或實驗預期。

#### Q9. 如何避免多面板圖造成錯誤比較？

**Question:** When should subplots share an axis range?
若面板要比較絕對量，使用共同座標範圍可避免視覺比例失真。若每個面板單獨自動縮放，微小變化可能看起來同樣劇烈。

若變數量級差距極大，共同範圍可能使小值看不見。此時可採用明確標示的分面、對數軸或局部放大圖，並說明尺度差異。

標籤位置、單位與色條應一致。面板標題需指出不同條件，不能僅靠顏色或閱讀順序猜測。

#### Q10. 如何判斷圖形「清楚」而非只是美觀？

**Question:** Which tests evaluate whether a figure communicates its scientific claim?
先寫一句可被資料支持的圖形訊息，再檢查讀者能否從圖中找到對應證據。訊息若是「速度隨時間衰減」，圖中需有時間與速度軸、單位及可辨認的趨勢。

接著檢查色彩是否與變數尺度相符、資料範圍是否完整、誤差定義是否清楚、圖說是否交代條件。Cleveland 與 McGill 的感知研究提醒設計者，圖形不同視覺任務的讀值精度並不相同。[3]

最後以灰階或縮小版檢視圖形。若結論只在特定色彩、螢幕尺寸或動畫速度下才看得出來，就需要更易讀的表示法。

### Deep Dive: 五個中英對照深度導讀

#### DD1 — 從陣列到視覺通道

A scientific figure is a mapping from data fields to visual channels such as position, length, hue, and opacity. A mapping should retain the distinctions that matter to the scientific question. A three-dimensional scalar field sampled on a grid is not automatically a three-dimensional picture; the analyst must choose slices, isosurfaces, projections, or volume rendering.

科學圖形把資料欄位映射至位置、長度、色相與透明度等視覺通道。映射方式應保留研究問題所關心的差異。三維網格上的純量場不會自動成為容易閱讀的立體圖；分析者要選擇切片、等值面、投影或體積呈現。

可用下式描述映射：$v_i\rightarrow (x_i,y_i,c_i,s_i)$，其中 $v_i$ 是數值、$c_i$ 是顏色、$s_i$ 是標記大小。每個通道都有限制。例如面積不適合精確比較小差異；色相也不適合表示有序大小。選擇映射前應列出欄位型態與比較任務。

#### DD2 — 規範化與色條

Color is meaningful only together with a numerical normalization. In Matplotlib, a normalization maps values into a range used by the colormap; a colorbar documents that mapping. A centered diverging map needs a meaningful center, such as zero residual, rather than a visually convenient midpoint. Matplotlib distinguishes sequential, diverging, cyclic, and qualitative maps by data semantics.[4]

只有在數值正規化明確時，顏色才有可解釋的數值意義。Matplotlib 的正規化把數值映射到色盤索引；色條則記錄這個映射。發散色盤需要有意義的中心，例如零殘差，而不是任意選一個方便的中點。[4]

對數正規化會改變數值到顏色的函數。若 $C(v)=\log_{10}v$，則 $v=1,10,100$ 在顏色軸上等距，但原數值差異不等。圖說要清楚指出色條是否採用線性或對數變換，並確認資料的零值與負值如何處理。

#### DD3 — 空間網格、取樣與解析度

A field plot is constrained by the grid that sampled the field. Interpolation can create a smoother image, but it cannot add measurements. For a uniform grid with spacing $\Delta x$, a narrow feature smaller than the sampling interval may be missed or aliased. In image display, `extent`, `origin`, and `aspect` specify how array indices correspond to physical coordinates.

場圖受實際取樣網格限制。插值可以讓影像看起來平滑，但不會增加測量值。若規則網格間距為 $\Delta x$，寬度小於取樣間距的狹窄結構可能被漏掉或混疊。影像呈現中的 `extent`、`origin` 與 `aspect` 決定陣列索引如何對應物理座標。

例如 $x$ 軸以 0.1 m 取樣，不能僅因放大後畫面像素很多，就聲稱解析到 0.01 m 尺度。圖形解析度、網格間距和儀器解析度是不同概念。報告應保留網格或量測解析度資訊。

#### DD4 — 動態圖形與比較穩定性

An animation should encode time without changing the meaning of other channels between frames. A fixed color range lets the same hue represent the same value throughout the sequence. A moving autoscale may improve contrast in each frame but destroys direct comparison across time. The frame interval and playback speed should also be distinguished from the physical time step.

動畫應呈現時間，同時保持其他視覺通道在各影格中的語義不變。固定色彩範圍可讓同一色相在整段序列中代表同一數值。每幀自動縮放或許增加局部對比，卻破壞跨時間直接比較；播放速度也須與物理時間步長區分。

若模擬時間步長為 $\Delta t=0.002\ \mathrm{s}$，影片每秒播放 20 幀，播放速率本身不表示實際時間流速。動畫標註應寫出時間值或倍率，重要時刻可額外匯出靜態圖。

#### DD5 — 不確定性、圖說與科學論證

A figure is part of an argument. The caption should tell readers what was measured, under which conditions, and what the visual marks represent. Error bars without a definition are ambiguous. Sample size, uncertainty method, and any normalization can change the interpretation of apparent differences.

圖形是科學論證的一部分。圖說需交代測量量、條件，以及視覺標記代表甚麼。沒有定義的誤差棒含義不明；樣本數、不確定度方法與正規化方式都可能改變差異的解讀。

報告平均值時，可用 $\bar{x}=n^{-1}\sum_{i=1}^{n}x_i$，並另行說明離散度或平均值的不確定性。若資料點有共同校正誤差，獨立誤差棒未必能表示此相關性。圖說應令讀者不必猜測統計定義。

### Solutions：10 個逐步解題與可執行 Python

每個例子均可在裝有 NumPy、Matplotlib 的 Python 環境執行。程式以合成資料展示方法，不將示例數字冒充實驗結果。每段為獨立程式，輸出至目前工作目錄。

#### 1. SL1 — 用帶單位的線圖呈現指數衰減

**題目 / Problem:** 將 $A(t)=A_0e^{-t/\tau}$ 畫成振幅對時間，保留物理量與單位。取 $A_0=2.0\ \mathrm{m}$、$\tau=0.50\ \mathrm{s}$。

**推導 / Reasoning:** 指數的自變數必須無因次，因此 $t/\tau$ 的時間單位相消。半衰時間為 $t_{1/2}=\tau\ln2\approx0.347\ \mathrm{s}$。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0.0, 2.0, 201)
A = 2.0 * np.exp(-t / 0.50)
fig, ax = plt.subplots()
ax.plot(t, A, color="navy", label=r"$A_0 e^{-t/\tau}$")
ax.set(xlabel="Time t (s)", ylabel="Amplitude A (m)")
ax.legend()
fig.tight_layout()
fig.savefig("decay.png", dpi=150)
```

#### 2. SL2 — 以散點呈現相關資料並避免暗示插值

**題目 / Problem:** 顯示 12 個獨立模擬測量的 $x,y$ 關係，並計算 Pearson 相關係數。
**方法 / Method:** 散點標記保留各筆樣本身份。此例使用固定亂數種子令合成資料可重現。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
x = np.arange(12, dtype=float)
y = 1.5 * x + rng.normal(0.0, 2.0, size=x.size)
r = np.corrcoef(x, y)[0, 1]
fig, ax = plt.subplots()
ax.scatter(x, y, marker="o", color="teal")
ax.set(xlabel="Index (1)", ylabel="Response (a.u.)",
       title=f"Synthetic data; Pearson r = {r:.2f}")
fig.tight_layout()
fig.savefig("scatter.png", dpi=150)
```

#### 3. SL3 — 用直方圖檢視模擬噪聲分布

**題目 / Problem:** 從均值 0、標準差 1 的常態模型抽取 10,000 點，畫密度直方圖。
**方法 / Method:** `density=True` 將柱面積規範化為 1；直方圖不等同於理論機率密度曲線。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(7)
sample = rng.normal(loc=0.0, scale=1.0, size=10_000)
fig, ax = plt.subplots()
ax.hist(sample, bins=40, density=True, color="slateblue", alpha=0.75)
ax.set(xlabel="Value (standard deviations)", ylabel="Probability density (1)")
fig.tight_layout()
fig.savefig("noise_histogram.png", dpi=150)
```

#### 4. SL4 — 以標準誤呈現平均值的不確定性

**題目 / Problem:** 用 5 次量測估計均值和標準誤，畫出均值及 ±1 SE。
**計算 / Calculation:** $SE=s/\sqrt{n}$，使用樣本標準差（`ddof=1`）。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

values = np.array([10.1, 9.8, 10.4, 9.9, 10.2])
mean = values.mean()
se = values.std(ddof=1) / np.sqrt(values.size)
fig, ax = plt.subplots()
ax.errorbar([0], [mean], yerr=[se], fmt="o", capsize=5, color="black")
ax.set(xlim=(-1, 1), xticks=[0], xticklabels=["mean"],
       ylabel="Measurement (unit)")
fig.tight_layout()
fig.savefig("mean_se.png", dpi=150)
```

#### 5. SL5 — 用等高線呈現二維高斯場

**題目 / Problem:** 產生有單位座標的二維高斯場，使用填色等高線及 colorbar。
**方法 / Method:** $z=\exp[-(x^2+y^2)/2]$；此為無因次合成標量場。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-3.0, 3.0, 121)
y = np.linspace(-3.0, 3.0, 121)
X, Y = np.meshgrid(x, y)
Z = np.exp(-0.5 * (X**2 + Y**2))
fig, ax = plt.subplots()
cs = ax.contourf(X, Y, Z, levels=16, cmap="viridis")
fig.colorbar(cs, ax=ax, label="Scalar field (1)")
ax.set(xlabel="x (1)", ylabel="y (1)", aspect="equal")
fig.tight_layout()
fig.savefig("gaussian_contours.png", dpi=150)
```

#### 6. SL6 — 以以零為中心的發散色圖顯示殘差

**題目 / Problem:** 顯示正負殘差，以固定零點讓顏色語義可讀。
**方法 / Method:** 使用 `TwoSlopeNorm` 把 0 映射至色盤中心；正負範圍對稱設定為 ±1。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import TwoSlopeNorm

residual = np.array([[-1.0, -0.4, 0.1], [0.3, 0.0, 0.8]])
fig, ax = plt.subplots()
image = ax.imshow(residual, cmap="RdBu_r",
                  norm=TwoSlopeNorm(vmin=-1, vcenter=0, vmax=1),
                  origin="lower", aspect="auto")
fig.colorbar(image, ax=ax, label="Residual (unit)")
ax.set(xlabel="Column index (1)", ylabel="Row index (1)")
fig.tight_layout()
fig.savefig("residual_map.png", dpi=150)
```

#### 7. SL7 — 繪製具真實座標間距的非等距網格

**題目 / Problem:** 當 $x$ 與 $y$ 間距不等時，正確顯示每個網格單元。
**方法 / Method:** `pcolormesh` 接收網格邊界，避免把間距不等資料誤作等距。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

x_edges = np.array([0.0, 0.5, 1.5, 3.0])
y_edges = np.array([0.0, 1.0, 2.0])
Z = np.array([[1.0, 2.0, 3.0], [2.0, 3.0, 4.0]])
fig, ax = plt.subplots()
mesh = ax.pcolormesh(x_edges, y_edges, Z, shading="flat", cmap="plasma")
fig.colorbar(mesh, ax=ax, label="Value (unit)")
ax.set(xlabel="x (m)", ylabel="y (m)", aspect="auto")
fig.tight_layout()
fig.savefig("nonuniform_grid.png", dpi=150)
```

#### 8. SL8 — 以共同尺度比較多個時間序列

**題目 / Problem:** 在同一座標軸上比較兩條衰減曲線，保留共同時間與振幅尺度。
**解讀 / Interpretation:** 不同初值的兩條曲線使用相同縱軸範圍，避免面板自動縮放造成錯覺。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 5, 101)
y_a = np.exp(-t / 1.0)
y_b = 0.6 * np.exp(-t / 2.0)
fig, ax = plt.subplots()
ax.plot(t, y_a, label="A: tau = 1 s")
ax.plot(t, y_b, label="B: tau = 2 s")
ax.set(xlabel="Time (s)", ylabel="Normalized amplitude (1)", ylim=(0, 1.05))
ax.legend()
fig.tight_layout()
fig.savefig("shared_scale.png", dpi=150)
```

#### 9. SL9 — 建立固定色階的逐時動畫

**題目 / Problem:** 動畫呈現一維波形傳播，所有影格固定座標範圍。
**方法 / Method:** 動畫更新線資料，不在每幀重設座標；時間步長為 0.05 s。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

x = np.linspace(0, 2 * np.pi, 200)
fig, ax = plt.subplots()
line, = ax.plot(x, np.sin(x))
ax.set(xlim=(0, 2*np.pi), ylim=(-1.1, 1.1), xlabel="x (rad)", ylabel="Displacement (1)")

def update(frame):
    t = frame * 0.05
    line.set_ydata(np.sin(x - t))
    ax.set_title(f"t = {t:.2f} s")
    return line,

animation = FuncAnimation(fig, update, frames=40, interval=50, blit=False)
animation.save("travelling_wave.gif", writer="pillow", fps=20)
```

#### 10. SL10 — 輸出可重現的雙格式圖檔

**題目 / Problem:** 以單一 Figure 同時輸出 PDF 與 PNG，並明確標記圖形物件。
**原則 / Principle:** PDF 通常適合含線條與文字的矢量排版；PNG 是點陣影像，輸出 dpi 決定其像素密度。


1. 建立符合題意的資料與座標陣列。
2. 標示尺度、物理量或統計量，然後輸出圖檔。
```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2*np.pi, 200)
fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(x, np.sin(x), label="sin(x)")
ax.set(xlabel="Angle x (rad)", ylabel="Amplitude (1)")
ax.legend(title="Model")
fig.tight_layout()
fig.savefig("sine_figure.pdf")
fig.savefig("sine_figure.png", dpi=300)
```

### 5MR：課程專屬 Mermaid 圖

#### 圖 1 — 從科學問題到可檢查圖形的資料流程

```mermaid
flowchart LR
    Q[Scientific question] --> D[Measured or simulated data]
    D --> T[Identify field type and units]
    T --> E[Encode position colour or shape]
    E --> R[Render with axes and legend]
    R --> V[Validate against data and uncertainty]
    V -->|Mismatch| E
    V -->|Consistent| C[Caption and reproducible export]
```

#### 圖 2 — 場資料如何變成圖形表徵

```mermaid
graph TD
    A[Scalar field f x y] --> B[Grid coordinates in m]
    B --> C[Choose contour or image geometry]
    A --> D[Normalization v to 0..1]
    D --> E[Sequential or diverging colormap]
    C --> F[Axes with physical coordinates]
    E --> G[Colorbar with field units]
    F --> H[Rendered scientific figure]
    G --> H
```

#### 圖 3 — 動態資料視圖狀態

```mermaid
stateDiagram-v2
    [*] --> LoadFrame
    LoadFrame --> UpdateData: time t plus delta_t
    UpdateData --> FixedScale: retain shared colour limits
    FixedScale --> RenderFrame: draw axes labels and field
    RenderFrame --> LoadFrame: next frame
    RenderFrame --> ExportSnapshot: selected scientific time
    ExportSnapshot --> [*]
```

#### 圖 4 — Matplotlib 圖形物件關係

```mermaid
classDiagram
    class Figure {
      +size_inches
      +savefig(path, format)
      +tight_layout()
    }
    class Axes {
      +plot(x, y)
      +imshow(field)
      +set_xlabel(text)
      +set_ylabel(text)
    }
    class Artist {
      +visible
      +zorder
    }
    class ScalarMappable {
      +norm
      +cmap
    }
    Figure "1" o-- "1..*" Axes
    Axes "1" o-- "0..*" Artist
    ScalarMappable --> Artist : maps values to colour
    Figure --> ScalarMappable : colorbar source
```

#### 圖 5 — 量測到出版圖的實驗序列

```mermaid
sequenceDiagram
    participant M as Measurement or simulation
    participant N as NumPy array
    participant P as Plotting code
    participant F as Figure reviewer
    participant O as Output file
    M->>N: values with coordinates and units
    N->>P: validated arrays and uncertainty
    P->>F: axes, marks, scales, colourbar
    F->>F: check labels, limits, and message
    alt scientific meaning is unclear
        F->>P: revise encoding or annotation
        P->>F: render corrected figure
    else encoding is documented
        F->>O: export PDF and PNG with caption
    end
```

## 課程整合實作：二維擴散場的圖形論證

建立一個簡單的二維高斯初始場 $u(x,y,0)=\exp[-(x^2+y^2)/(2\sigma^2)]$，以數值解展示擴散。先確認陣列軸方向和網格間距，再選固定色階的熱圖或等高線，並用多個時間切片比較場的展寬。若顯示動畫，固定色彩正規化並標明實際時間；若比較總量，另計算離散積分，而不要只以圖像亮度推斷守恆。

離散擴散方程可寫作：

$$u_{i,j}^{n+1}=u_{i,j}^{n}+\alpha\Delta t\left(\frac{u_{i+1,j}^{n}-2u_{i,j}^{n}+u_{i-1,j}^{n}}{\Delta x^2}+\frac{u_{i,j+1}^{n}-2u_{i,j}^{n}+u_{i,j-1}^{n}}{\Delta y^2}\right).$$

這個式子連接計算方法與視覺結果。網格間距、時間步長和擴散係數 $\alpha$ 決定數值穩定性；圖形只呈現計算後的場，不會自行證明解正確。應用網格收斂測試或解析解比較檢查數值結果，再以圖呈現。

報告時可用三個互補圖形：一張固定色階的時間切片熱圖、一條中心線剖面曲線，以及總量對時間的圖。每張圖各回答一個問題：場如何擴展、中心值如何衰減、離散總量是否改變。這種搭配比將同一資料重複做成多種裝飾圖更容易核對物理意義。

## 自我檢核

完成練習後，提交一份簡短報告，附上可重跑的 Python 程式、資料來源說明、圖說及圖檔。檢查軸標籤是否包含量與單位，圖說是否定義誤差棒，色條是否表明正規化，時間動畫是否固定跨影格尺度，以及檔案是否能在乾淨環境重新產生。

在多面板圖中逐一檢查共同尺度是否必要。對數軸要註明刻度；非等距網格不可假裝等距；定性資料不應使用暗示大小順序的色階。需要互動時，保存篩選條件或資料狀態，讓主要結論可被重現。

## References

[1]: https://prog-crs.hkust.edu.hk/pgcourse/2026-27/MSDM "HKUST Postgraduate Course Catalog 2026-27 MSDM"
[2]: https://www.cs.umd.edu/users/ben/Card-Mackinlay-Shneiderman-Readings%20in%20Information%20Visualization-1999-v2.pdf "Card, Mackinlay, and Shneiderman, Readings in Information Visualization, 1999"
[3]: https://doi.org/10.1080/01621459.1984.10478080 "Cleveland and McGill, Graphical Perception: Theory, Experimentation, and Application, 1984"
[4]: https://matplotlib.org/stable/users/explain/colors/colormaps.html "Matplotlib Colormap Reference"
[5]: https://www.nature.com/articles/nmeth.1618 "Wong, Points of View: Color Blindness, 2011"
[6]: https://matplotlib.org/stable/users/explain/figure/index.html "Matplotlib Figures and Backends"
[7]: https://www.edwardtufte.com/book/the-visual-display-of-quantitative-information/ "Tufte, The Visual Display of Quantitative Information, 1983"
[8]: https://doi.org/10.1109/VISUAL.1996.568112 "Shneiderman, The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations, 1996"
[9]: https://archive.org/details/theorieanalytiqu00four "Fourier, Théorie analytique de la chaleur, 1822"
[10]: https://doi.org/10.1098/rstl.1865.0008 "Maxwell, A Dynamical Theory of the Electromagnetic Field, 1865"
