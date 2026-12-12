## 题面

**第 6 题**

**a)** 设 K 是一个交换域，V 是 K 上维数为有限 n 的向量空间，$\varphi$ 是 V 上一个对称双线性型，N 是 $\varphi$ 的核。假设 $\dim N = 1$。证明 $\varphi$ 到 $\bigwedge^{n-1} V$ 上的扩张的核的维数为 n - 1。

**b)** 再假设 K = R 且 $\varphi$ 是正的。设 $(e_{1},\ldots,e_{n})$ 是 V 的基，$a_{ij} = \varphi(e_{i},e_{j})$。假设 $a_{ij} \leqslant 0$（对 $i \neq j$）。假设不存在 $\{1,2,\ldots,n\}$ 的分割 I ∪ J 使得 $a_{ij} = 0$（对 $i \in I, j \in J$）。设 $A_{ij}$ 是 $a_{ij}$ 在矩阵 $(a_{ij})$ 中的余子式。证明对所有 i 与 j 有 $A_{ij} > 0$。（设 $\zeta_{1}e_{1} + \cdots + \zeta_{n}e_{n}$ 是一个生成 N 的向量，其所有坐标都 > 0。证明 $(A_{ij})$ 的每一行与每一列都与 $(\zeta_{1},\ldots,\zeta_{n})$ 成比例。

由此推出 $\mathbf{A}_{ij} = \mu \zeta_i\zeta_j$（对某个常数 $\mu$）。通过考察诸 $\mathbf{A}_{ii}$，证明 $\mu > 0$。）

**c)** 证明 $\zeta_1, \ldots, \zeta_n$ 与 $\sqrt{\mathrm{A}_{11}}, \ldots, \sqrt{\mathrm{A}_{nn}}$ 成比例。

## 解答

a) 取 \(V=N\oplus U\)，其中 \(U\) 上的限制非退化。外幂型等于配对矩阵的行列式；含有来自 \(N\) 的因子的外积都在核中。另一方面，\(\bigwedge^{n-1}U\) 是一维且型值为 \(U\) 的 Gram 行列式，非零。因此核是 \(N\wedge\bigwedge^{n-2}U\)，维数 \(n-1\)（\(n=1\) 时外零次型非退化）。

b) 设 \(A=(a_{ij})\)，取非零核向量 \(v\)。逐坐标取绝对值只可能降低其二次型值，因为非对角元非正。故 \(\zeta=|v|\) 也有二次型值零，正半定性蕴含 \(A\zeta=0\)。如果某一坐标为零，同一行方程迫使所有由负项连接的邻点坐标也为零。负项图连通，故 \(\zeta>0\)。设 \(A_{ij}\) 指代数余子式。因 \(A\) 对称且 \(A\operatorname{adj}A=\operatorname{adj}A\,A=0\)，余子式矩阵的每行、每列平行于 \(\zeta\)，于是 \(A_{ij}=\mu\zeta_i\zeta_j\)。删去第 \(i\) 坐标后，限制型正定，因为其子空间与核的交为零。所以 \(A_{ii}>0\)，从而 \(\mu>0\)，每个代数余子式都正。

c) 从 \(A_{ii}=\mu\zeta_i^2\) 及 \(\zeta_i>0\) 得结论。

---
