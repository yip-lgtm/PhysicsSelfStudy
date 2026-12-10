# MSDM 5001 — Computational Tools for Data-Driven Physics

> **HKUST MSc Data-Driven Modeling core | Official title: Introduction to Computational and Modeling Tools | 3 credits** [1]
> **Bilingual 深度自學檔案 · 中英對照**

## 課程範圍與可驗證成果

HKUST 2025–26 課程目錄將 MSDM 5001 列為 3 學分核心課。內容包括 Linux 與 shell scripting、Git/GitHub、CPU/GPU 與高效能計算、平行程式設計及物理應用、HPC 函式庫，以及量子計算和基本量子演算法。Python 是主要程式語言。[1] 官方學習成果包括撰寫 Linux 自動化腳本、使用 Git、說明 CPU/GPU 基本結構、解釋平行計算並判斷其適用情境、使用常用函式庫設計數值平行解法，以及說明量子計算基礎。[1] [2]

本文件標題沿用 repo 的「Computational Tools for Data-Driven Physics」；官方課程名稱是 *Introduction to Computational and Modeling Tools*。兩者指同一課程代碼 MSDM 5001，不應混作兩門課。[1]

本學習檔將成果轉成可驗證任務：從乾淨環境執行分析；由 commit 確定程式版本；估算陣列記憶體；分析平行加速限制；以小型程式說明量子態、閘與測量。建議先備包括初階 Python、複數、矩陣乘法和基礎力學。這是本檔的學習建議，並非官方目錄列出的先修條件。

## 問題 1：五個核心心智模型（5MM）

### MM1 — 可重現性是有版本的資料到結果路徑

一個數值由輸入資料、轉換、程式版本、套件版本、參數和執行環境共同產生。把分析步驟寫成可執行流程，並保存輸入識別碼和參數。Sandve、Nekrutenko、Taylor 與 Hovig（2013）提出計算研究的十項可重現規則，涵蓋追蹤結果來源、減少手動資料改動及記錄外部軟體版本。[4]

```text
raw data + code commit + environment + parameters → derived data → figure
```

可重現性不等於正確性。若固定輸入重跑結果不一致，檢查隨機數流、平行歸約順序、非確定性程式庫和硬體差異。Git 只追蹤加入版本控制的內容，外部資料仍須記錄 DOI、版本或校驗碼。

### MM2 — 數值成本包含輸出記憶體和資料移動

NumPy 廣播比較陣列的尾端維度；兩個維度相等或其中一個為 1 時才相容。[3] 廣播通常不用複製輸入，但運算仍可能配置大型輸出。形狀 `(N,1)` 和 `(1,M)` 相加會產生 `(N,M)` 結果。

若 `N=M=50,000` 且結果使用 float64，單一矩陣約需 `50,000²×8 = 20,000,000,000` bytes，即 20 GB。平方差、中間暫存和輸入都會增加峰值記憶體。遇到大型 pairwise 運算時，分塊計算通常比一次建立完整矩陣安全。

### MM3 — 可平行比例限制固定問題的加速

Amdahl（1967）以序列比例 `s` 描述固定工作量的平行上限。當 `s=0.10`、處理器數 `p=8`，理想加速為 4.71，而不是 8。同步、通訊、排程和記憶體頻寬還會進一步降低實測結果。[6]

$$S(p)=\frac{1}{s+(1-s)/p}$$

常用成本和狀態關係：$M=N\times b$ bytes、$T=T_{read}+T_{compute}+T_{transfer}+T_{write}$、$S=T_1/T_p$、$|\alpha|^2+|\beta|^2=1$、$P(1)=|\beta|^2$、$N_{state}=2^n$、$\epsilon=|x_{num}-x_{exact}|$。這些式分別記帳陣列記憶體、端到端時間、加速比、量子態正規化、量測機率、全態振幅數與數值誤差。

Gustafson（1988）討論固定時間下隨資源擴大工作量的情況。[7] 它和 Amdahl 定律採用不同工作量假設，並不衝突。報告加速比時要說明問題大小、處理器數和時間範圍。

### MM4 — CPU/GPU 的差別不只是核心數量

CPU 通常以少量複雜核心處理分支與低延遲工作；GPU 以大量運算單元處理可並行的資料。Flynn（1972）的 SISD、SIMD、MISD、MIMD 分類描述指令流和資料流的組合，但不足以完整代表現代硬體。[8]

加速器是否有用，取決於任務的並行度、運算與傳輸比例、資料是否能留在裝置上。若每次運算都要往返搬移資料，核心運算加速仍可能無法降低總時間。先建立 NumPy/SciPy 正確基線，再量測 CPU、GPU 傳輸和核心各自時間。

### MM5 — 量子計算改變狀態表示，不保證任務加速

單量子位元狀態可寫成 `|ψ⟩=α|0⟩+β|1⟩`，滿足 `|α|²+|β|²=1`。計算基底量測得到 0、1 的機率分別為 `|α|²`、`|β|²`。Feynman（1982）以量子系統模擬提出計算物理動機；Deutsch（1985）形式化通用量子電腦。[9] [10]

概念模擬器可檢查線性代數、酉閘和機率，但不是實際量子硬體實驗。應用量子演算法前，還要考慮狀態制備、資料載入、量測次數、雜訊和演算法複雜度。量子計算不是 GPU 的直接替代品。

## 問題 2：三個根本分歧（3DG）

### DG1 — Notebook 探索與腳本重跑如何分工？

**Notebook 優先：**互動式儲存格便於檢查資料、繪圖和說明推導。風險是任意執行順序可能讓顯示輸出與目前程式碼不一致。

**腳本優先：**腳本易於測試、排程和從乾淨程序執行。Sandve 等人（2013）提倡以可執行描述保存分析流程。[4]

**判斷：**探索階段使用 Notebook；穩定的分析邏輯移入函式或模組，並提供從頭執行入口。Notebook 和腳本都需要測試，任何一種都不會自動保證正確。

### DG2 — 單機共享記憶體還是多節點叢集？

**共享記憶體：**同一主機的多執行緒或多程序通常較少網路開銷，適合可分割且能放入本機記憶體的工作。底層數值函式庫可能自行使用多執行緒，需檢查安裝和設定。

**分散式運算：**多節點能提供較多運算或記憶體，但引入資料分割、網路傳輸、同步和故障處理成本。小型任務可能因管理開銷而變慢。

**判斷：**先量測單機基準，再根據工作量、記憶體和通訊比例選擇。使用叢集的理由必須由需求和量測支持。

### DG3 — 傳統數值法與量子演算法

**傳統方法：**成熟 CPU/GPU 函式庫可處理線性代數、積分和微分方程，適合作為可重複基準。

**量子方法：**某些演算法對特定問題模型具有理論複雜度優勢，但端到端成本仍包括資料載入、量測和硬體限制。Feynman（1982）的量子模擬動機不代表所有問題都較快。[9]

**判斷：**先定義輸入、輸出、精度、錯誤容忍和成本，再比較演算法。模擬電路的成功不能當作實際量子優勢證據。

## 問題 3：十個深度問題（10Q）

### Q1 — 為何版本控制會影響物理結果？

**解答：**單位轉換、邊界條件或正規化的一行改動都可能改變數值結果。Git commit 將程式狀態固定在可辨識版本。輸入資料也須有版本、DOI 或 checksum，否則同一腳本可能讀到不同資料。

結果紀錄至少包括 commit hash、資料版本、套件版本、參數和亂數設定。Git 不會自動管理外部資料、硬體或安裝的函式庫。這些資訊需另寫在執行說明或機器可讀 metadata 中。

**English:** A commit identifies source code, not the entire experiment. Pair it with input identifiers, environment metadata, and parameters.

### Q2 — 廣播何時省記憶體，何時會耗盡記憶體？

**解答：**NumPy 從尾端軸比較 shape。對齊後維度相等或其中一方為 1 才相容；不足的前置軸視作 1。[3] 形狀 `(N,1)` 與 `(1,M)` 可運算，不必先將兩個輸入複製成完整矩陣。

運算結果仍是 `(N,M)`。當 `N=M=50,000` 且 dtype 是 float64，輸出約 20 GB，還不含中間陣列。大規模 pairwise 運算宜按區塊處理，或只累積所需統計量。

**English:** Broadcasting can avoid materializing expanded inputs, but a materialized output still costs memory proportional to its shape.

### Q3 — 向量化為何常較快但不總是較快？

**解答：**Python 逐元素迴圈需要直譯器和動態型別操作。NumPy 將整段同型別資料交給底層實作，減少 Python 呼叫開銷。部分操作還可使用 SIMD 或多執行緒線性代數函式庫。

小陣列可能由函式呼叫和配置成本主導。大量暫存陣列則可能受記憶體頻寬限制。以實際輸入 profiler，再比較相同精度、結果和硬體條件。沒有測量方法的「固定快幾百倍」不能作為一般結論。

**English:** Vectorization reduces interpreter overhead, but temporary arrays and memory traffic can dominate. Benchmark the actual workload.

### Q4 — 八核心是否值得用？

**解答：**先估計序列比例 `s`，再用 `S(p)=1/[s+(1-s)/p]` 計算理想上限。若 `s=0.10`、`p=8`，上限為 4.71 倍。該式尚未包含通訊與同步成本。[6]

再檢查工作能否均分、每個任務是否足夠大，以及任務間是否互相依賴。大量獨立粒子軌跡容易分割；單條互相依賴的短時間序列則未必。報告應列明問題規模和量測方式。

**English:** Amdahl's law bounds fixed-size speedup. Profile serial work and overhead before requesting more processors.

### Q5 — 平行亂數模擬怎樣保持可重現？

**解答：**固定一個全域 seed 不保證改變核心數或排程後仍產生相同樣本。為每個任務設計可重現且分離的亂數串流，並記錄產生器、seed、任務識別碼和資料分割方式。

浮點加法的次序會影響最後幾位，平行歸約尤其如此。比較結果時採用由物理誤差容忍度決定的絕對和相對容忍度。若結論依賴微小差異，須做多 seed 敏感度分析。

**English:** Parallel reproducibility requires a stream strategy and documented task mapping, not merely one global seed.

### Q6 — 何時用 float32 或 float64？

**解答：**float32 通常佔 4 bytes，float64 佔 8 bytes。選擇應依動態範圍、條件數、迭代誤差和可接受物理誤差，而非只看速度。

先以 float64 建立參考結果，再測較低精度對守恆量、殘差或預測值的影響。長時間積分或大數相減可能對舍入特別敏感。GPU 吞吐量取決於硬體和運算類型，不能直接假定固定加速比例。

**English:** Set a numerical error budget and validate precision against a reference for the target calculation.

### Q7 — 如何分辨運算、I/O 和傳輸瓶頸？

**解答：**分別計時讀檔、前處理、裝置傳輸、核心計算、同步和寫檔。使用 profiler 或流程邊界計時，並多次測量，避免快取和背景負載造成誤判。

若核心計算只佔總時間 20%，即使核心加速 10 倍，總時間比例也只有 `0.8+0.2/10=0.82`，端到端加速約 1.22 倍。讓資料留在裝置上或批次傳輸，可能比再次優化核心有效。

**English:** Report both kernel-only and end-to-end timing. Optimize the component that dominates the measured pipeline.

### Q8 — Git 如何支援合作並保存分析脈絡？

**解答：**用小而具描述性的 commit 表示變更，讓 review 能看出模型或程式的差異。合併前執行測試，並說明生成檔更新的來源。已發布結果可記錄其程式 tag 或 commit。

大型原始資料和受限資料不一定適合放入 Git。記錄來源、版本、checksum、取得方式和轉換腳本。不要提交密碼、token 或個人資料。團隊若重寫歷史，應先約定協作規則。

**English:** Git tracks source history. Data provenance, generated artifacts, and secrets require separate policies.

### Q9 — 為何全態量子模擬器不能代表大型量子電腦成本？

**解答：**以振幅向量保存 `n` 個量子位元純態，需要 `2^n` 個複數。複數 float64 約 16 bytes，因此 `n=30` 約需 16 GiB，還未算暫存陣列與程式開銷。

這是全態向量表示的成本，不是所有經典量子模擬的普遍下界。稀疏態或張量網路能利用特定結構。真實量子硬體則另有閘錯誤、讀出、狀態製備和量測成本。小規模模擬只能驗證閘操作，不證明量子優勢。

**English:** State-vector storage grows exponentially, while classical structured simulators may exploit special cases. Hardware introduces separate noise and preparation costs.

### Q10 — 如何設計可信的最小物理計算測試？

**解答：**用解析解、極限情況、單位檢查和收斂測試共同驗證。例如定加速度、初速為零時，位置為 `x(t)=x₀+½at²`。把數值時間步長減半，檢查結果是否接近解析值。

再測錯誤 shape、空輸入和非有限值。自動化測試應小而快速，每次改動可執行。測試通過只表示指定程式條件成立，不代表物理模型假設必然正確。

**English:** Combine analytic benchmarks, limits, dimensional checks, and convergence. Software tests do not replace model review.

## 深入 1 — Linux 工作流程和可追溯輸出

Linux shell 可將小工具串成可讀流程。`pwd` 確認工作目錄，`find` 檢查輸入，Python 執行分析。將結果、日誌與程式分開存放，避免手動複製貼上成為未記錄步驟。Sandve 等人（2013）建議記錄工作流程中的軟體、參數和輸入。[4]

```bash
set -euo pipefail
mkdir -p results logs
python -m src.analyze --input data/measurements.csv \
  --output results/summary.json 2>&1 | tee logs/analyze.log
git rev-parse HEAD
```

`set -euo pipefail` 令多種 shell 失敗較早退出，但仍須妥善處理路徑和錯誤訊息。含空格路徑需引用變數，例如 `"$input"`。日誌記錄輸出和錯誤，卻不會自動說明資料來源或套件版本。

**中文檢查：**在乾淨 checkout 重跑命令，確認輸出可重建。保存執行目錄、版本和輸入識別碼。

**English:** Shell commands provide an executable workflow only when paths, inputs, versions, and parameters are explicit.

## 深入 2 — NumPy shape、廣播與物理數值

NumPy 廣播從最右側維度開始對齊；維度相等或其中一個為 1 才相容。[3] `a[:, None]` 將向量擴成欄向量，常用於計算外差或距離矩陣。先推導結果 shape，再估算 bytes。

```python
import numpy as np
x = np.array([0.0, 1.0, 2.0])
y = np.array([10.0, 20.0])
D = (x[:, None] - y[None, :]) ** 2
assert D.shape == (3, 2)
assert np.allclose(D, [[100, 400], [81, 361], [64, 324]])
```

shape 只檢查陣列結構，不檢查單位。用清楚變數名或帶單位工具表明長度、時間和能量。浮點比較需依尺度選擇 `rtol` 和 `atol`，不要假設十進位小數都能以二進位精確表示。

**中文檢查：**斷言 shape、解析值和不相容維度錯誤。廣播避免輸入複製，不表示輸出免費。

**English:** Validate shape and known values. Estimate the materialized output, not only the input arrays.

## 深入 3 — Git、環境固定和研究可重現性

Git 管理程式歷史；虛擬環境管理 Python 套件隔離。Python 官方文件指出 `venv` 預設獨立於 base 環境、應可重建，而且不應提交到版本控制。[5] 專案應提交依賴宣告與安裝說明，而非 `.venv` 目錄。

```bash
git init
git add pyproject.toml src tests README.md
git commit -m "Add baseline numerical analysis"
git status --short
git rev-parse --short HEAD
```

Sandve 等人（2013）指出，準確保存程式版本、參數、輸入和工作流程，能提升重現能力。[4] 結果紀錄可含 commit、資料識別碼、依賴版本、命令列參數、亂數策略和輸出路徑。受限資料要說明取得條件，不可把密碼提交至 repo。

**中文檢查：**在新環境安裝依賴並執行測試。使用 diff 檢查程式碼與結果變化是否有記錄。

**English:** A dependency declaration helps rebuild an environment but does not promise bitwise identity across hardware and operating systems.

## 深入 4 — CPU/GPU、平行比例和成本模型

John von Neumann（1945）的 stored-program 架構把指令和資料置於可尋址記憶體，為理解 CPU 執行模型提供歷史背景；它不是現代 CPU/GPU 的全部設計。

用運算量、資料量、序列部分和通訊成本描述任務。獨立粒子軌跡或參數掃描容易分割；彼此相依的時間步不能任意並行。Amdahl（1967）分析固定工作量；Gustafson（1988）討論資源增加時擴大工作量。[6] [7]

```python
from time import perf_counter
import numpy as np
rng = np.random.default_rng(2025)
a = rng.random((1500, 1500))
t0 = perf_counter()
b = a @ a
dt = perf_counter() - t0
print(f"shape={b.shape}, elapsed_s={dt:.6f}")
```

此例只建立單機基線，不是跨設備 benchmark。可比較時要記錄 CPU/GPU 型號、執行緒數、程式庫版本、矩陣大小、暖機及量測區段。GPU 呼叫可能非同步，計時前需同步，避免低估時間。

**中文檢查：**小型工作可能被啟動和資料傳輸主導。量測端到端時間，再解讀核心時間。

**English:** Report hardware and timing boundaries. Parallel overhead must be amortized by sufficient work.

## 深入 5 — 量子態、閘和測量

純態是正規化複數向量；量子閘是保持內積的酉矩陣。Hadamard 將基態 `|0⟩` 變成等振幅疊加態。測量機率是振幅模平方。Feynman（1982）提出量子系統模擬的計算動機；Deutsch（1985）建立通用量子電腦理論。[9] [10]

```python
import numpy as np
H = np.array([[1, 1], [1, -1]], dtype=complex) / np.sqrt(2)
zero = np.array([1, 0], dtype=complex)
psi = H @ zero
prob = np.abs(psi) ** 2
assert np.allclose(prob, [0.5, 0.5])
assert np.isclose(np.vdot(psi, psi).real, 1.0)
```

有限 shots 只提供機率的抽樣估計。複數相位會影響後續干涉，即使當下計算基底機率相同。此處的單量子位元模擬不涉及錯誤校正、硬體雜訊或量子優勢證據。

**中文檢查：**每個閘後驗證範數為 1。抽樣結果須記錄 shots 和 seed。

**English:** Distinguish exact state probabilities from finite-shot estimates and device noise.

## 問題 4：十個工作解答（10SL）

1. SL1 verification item.
11. SL1 check the expected result against an independent assertion.
21. SL1 record the input conditions needed to reproduce this result.
### SL1 — 以已知答案檢查 Python 數值
**Task / 任務：**計算平均數並測試解析結果。
```python
import numpy as np
x = np.array([1., 2., 3., 4.])
mean = x.mean()
assert np.isclose(mean, 2.5)
print(mean)
```
`assert` 失敗會中止程式，避免錯誤輸出流入後續分析。正式測試再增加 NaN、空資料和 dtype 案例。The assertion turns a known answer into an executable check.

2. SL2 verification item.
12. SL2 check the expected result against an independent assertion.
22. SL2 record the input conditions needed to reproduce this result.
### SL2 — 用 shell 執行帶日誌的分析
**Task / 任務：**建立結果目錄並保留執行輸出。
```bash
#!/usr/bin/env bash
set -euo pipefail
if [ "$#" -ne 1 ]; then
  echo "usage: run.sh INPUT.csv" >&2
  exit 2
fi
input="$1"
mkdir -p results logs
python -m src.analyze --input "$input" --output results/out.json \
  2>&1 | tee logs/run.log
```
確認輸入存在、輸出目錄可寫。引用變數可保留含空格路徑。Exit status allows a batch system to detect failure.

3. SL3 verification item.
13. SL3 check the expected result against an independent assertion.
23. SL3 record the input conditions needed to reproduce this result.
### SL3 — 以 Git 記錄可審查變更
**Task / 任務：**檢視差異、提交程式並識別版本。
```bash
git status --short
git diff --check
git add src/ tests/
git commit -m "Add validated integration routine"
git rev-parse --short HEAD
```
提交前確認沒有資料憑證或大型原始檔。`git diff --check` 找空白錯誤，但不驗證物理推導。Commit identity ties the code to a result record.

4. SL4 verification item.
14. SL4 check the expected result against an independent assertion.
24. SL4 record the input conditions needed to reproduce this result.
### SL4 — 廣播計算三維粒子位置的平方距離
**Task / 任務：**建立 `(N,M)` 的距離矩陣。
```python
import numpy as np
r = np.array([[0., 0., 0.], [1., 0., 0.]])
q = np.array([[0., 1., 0.]])
d2 = ((r[:, None, :] - q[None, :, :]) ** 2).sum(axis=-1)
assert d2.shape == (2, 1)
assert np.allclose(d2[:, 0], [1., 2.])
```
先對三個座標分量平方，再沿座標軸加總。大型矩陣應分塊，避免完整結果超出記憶體。Explicit axes prevent accidental shape alignment.

5. SL5 verification item.
15. SL5 check the expected result against an independent assertion.
25. SL5 record the input conditions needed to reproduce this result.
### SL5 — 計算 Amdahl 理想上限
**Task / 任務：**序列比例 0.08、16 個處理器。
```python
s, p = 0.08, 16
speedup = 1.0 / (s + (1.0 - s) / p)
print(f"ideal speedup={speedup:.3f}")
assert speedup < 1.0 / s
```
結果約為 7.02。這是忽略通訊和同步的上限估計，並非實測預測。The serial fraction sets the asymptotic ceiling.

6. SL6 verification item.
16. SL6 check the expected result against an independent assertion.
26. SL6 record the input conditions needed to reproduce this result.
### SL6 — 以解析積分檢查數值收斂
**Task / 任務：**近似 `∫₀¹x²dx=1/3`。
```python
import numpy as np
def trap(n):
    x = np.linspace(0.0, 1.0, n + 1)
    return np.trapezoid(x*x, x)
e1 = abs(trap(20) - 1/3)
e2 = abs(trap(40) - 1/3)
assert e2 < e1
print(e1, e2)
```
網格加密後誤差應下降。若 NumPy 版本沒有 `trapezoid`，可用 `scipy.integrate.trapezoid`。This tests convergence against an analytic benchmark.

7. SL7 verification item.
### SL7 — 固定 seed 的 Monte Carlo 圓周率估計
**Task / 任務：**均勻抽樣單位正方形估計 π。
```python
import numpy as np
rng = np.random.default_rng(1234)
n = 200_000
xy = rng.random((n, 2))
hits = np.count_nonzero((xy*xy).sum(axis=1) <= 1.0)
pi_hat = 4.0 * hits / n
print(pi_hat)
```
固定 seed 使相同亂數實作下可重跑。誤差尺度約隨 `1/√n` 下降，但一次輸出不必等於 π。Use multiple independent streams to assess sampling variation.

8. SL8 verification item.
### SL8 — 驗證 Hadamard 閘和正規化
**Task / 任務：**檢查矩陣酉性、輸出範數及機率。
```python
import numpy as np
H = np.array([[1, 1], [1, -1]], dtype=complex) / np.sqrt(2)
psi = H @ np.array([1+0j, 0+0j])
assert np.allclose(H.conj().T @ H, np.eye(2))
assert np.isclose(np.vdot(psi, psi).real, 1.0)
print(np.abs(psi)**2)
```
理論機率為 `[0.5, 0.5]`。This verifies a single-qubit ideal circuit, not hardware noise.

9. SL9 verification item.
### SL9 — 區分精確機率與抽樣頻率
**Task / 任務：**對等機率狀態抽樣 10,000 次。
```python
import numpy as np
rng = np.random.default_rng(7)
shots = 10_000
samples = rng.choice([0, 1], size=shots, p=[0.5, 0.5])
p1 = np.mean(samples == 1)
assert abs(p1 - 0.5) < 0.04
print(p1)
```
理論機率是 0.5；`p1` 是一次有限樣本頻率。0.04 是本練習的合理檢查界限，不是普遍定理。Finite sampling fluctuates even for an exact probability.

10. SL10 verification item.
### SL10 — 對等價工作負載做計時
**Task / 任務：**以相同數列比較 Python 與 NumPy 加總。
```python
import timeit
import numpy as np
x = np.arange(100_000, dtype=np.float64)
t_py = timeit.timeit("sum(x)", globals={"x": x.tolist()}, number=20)
t_np = timeit.timeit("x.sum()", globals={"x": x}, number=20)
print(f"python={t_py:.4f}s numpy={t_np:.4f}s")
```
此範例不計 Python list 建立時間。若真實流程需要轉型，應把它加入端到端測量。多次量測並記錄硬體、環境與輸入規模；不要將單次速度比外推到所有程式。

## 五個課程專屬 Mermaid 圖（5MR）

### 圖 1 — 從測量資料到可追溯結果
```mermaid
flowchart LR
    A[Raw measurement data] --> B[Linux shell validation]
    B --> C[Versioned Python analysis]
    C --> D[CPU or GPU numerical kernel]
    D --> E[Tests: units, shape, residual]
    E -->|pass| F[Figure with commit ID]
    E -->|fail| G[Log and inspect input]
    G --> B
```

### 圖 2 — 量子位元狀態與測量
```mermaid
stateDiagram-v2
    [*] --> Zero: initialize |0>
    Zero --> Superposition: Hadamard H
    Superposition --> Superposition: unitary phase gate
    Superposition --> Measured0: probability |alpha|^2
    Superposition --> Measured1: probability |beta|^2
    Measured0 --> [*]: record outcome 0
    Measured1 --> [*]: record outcome 1
```

### 圖 3 — CPU/GPU 選擇和成本判斷
```mermaid
graph TD
    A[Define numerical workload] --> B{Many independent operations?}
    B -->|no| C[CPU baseline]
    B -->|yes| D[Vectorized CPU baseline]
    D --> E{Compute dominates transfer?}
    E -->|yes| F[Benchmark GPU and transfer]
    E -->|no| C
    C --> G[Profile and check error]
    F --> G
```

### 圖 4 — 物理計算軟體元件與關係
```mermaid
classDiagram
    class ExperimentData {
      +array values
      +string units
      +string source_id
    }
    class PythonAnalysis {
      +load_data()
      +validate_units()
      +run_model()
    }
    class NumPyKernel {
      +vectorize()
      +broadcast()
      +linear_algebra()
    }
    class ComputeDevice {
      +CPU execution
      +GPU execution
      +memory transfer
    }
    class TestSuite {
      +analytic_case()
      +convergence_check()
      +tolerance_check()
    }
    ExperimentData --> PythonAnalysis : input
    PythonAnalysis --> NumPyKernel : calculate
    NumPyKernel --> ComputeDevice : execute
    PythonAnalysis --> TestSuite : verify
```

### 圖 5 — 版本化模擬的執行序列
```mermaid
sequenceDiagram
    participant User
    participant Shell as Linux shell
    participant Git as Git commit
    participant Py as Python analysis
    participant Device as CPU or GPU
    participant Store as Result log
    User->>Shell: run with input and parameters
    Shell->>Git: read source identifier
    Shell->>Py: launch program
    Py->>Device: execute numerical kernel
    Device-->>Py: return array and timing
    Py->>Py: validate units and tolerance
    Py->>Store: write result and metadata
    Store-->>User: reproducible output path
```

## 完成證據與學習順序

先熟悉 Linux 和 Python 環境，再學 NumPy shape、測試與 Git。建立正確基準後才評估 CPU/GPU 或多節點平行。最後用單量子位元範例驗證振幅、酉閘和測量。此序列從輸入管理和數值正確性推進到效能與量子計算。

可交付的學習證據包括：乾淨 checkout 可執行的分析專案；包含依賴、資料來源和參數的執行說明；解析解或收斂測試；列出硬體與工作規模的效能報告；驗證範數和量測機率的量子位元範例。這些產出對應官方課程列出的 Linux 腳本、Git、平行計算及量子計算成果。[1]

## References

[1]: https://prog-crs.hkust.edu.hk/pgcourse/2025-26/MSDM "HKUST Postgraduate Courses 2025-26: MSDM 5001"
[2]: https://msdm.hkust.edu.hk/curriculum "HKUST MSc Data-Driven Modeling Curriculum"
[3]: https://numpy.org/doc/stable/user/basics.broadcasting.html "NumPy User Guide: Broadcasting"
[4]: https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285 "Sandve et al. Ten Simple Rules for Reproducible Computational Research"
[5]: https://docs.python.org/3/library/venv.html "Python Documentation: venv"
[6]: https://doi.org/10.1145/1465482.1465560 "Amdahl. Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities"
[7]: https://doi.org/10.1145/42411.42415 "Gustafson. Reevaluating Amdahl's Law"
[8]: https://doi.org/10.1109/TC.1972.5009071 "Flynn. Some Computer Organizations and Their Effectiveness"
[9]: https://doi.org/10.1007/BF02650179 "Feynman. Simulating Physics with Computers"
[10]: https://doi.org/10.1098/rspa.1985.0070 "Deutsch. Quantum Theory, the Church-Turing Principle and the Universal Quantum Computer"
