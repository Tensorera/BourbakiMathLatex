## 题面

设 $\mathbf{G}$ 为局部紧群，$\beta$ 为 $\mathbf{G}$ 上的一个左 Haar 测度。对任意两个 $\beta$ -可积集 $\mathbf{A}, \mathbf{B}$ ，令 $\rho(\mathbf{A}, \mathbf{B}) = \beta(\mathbf{A} \cup \mathbf{B}) - \beta(\mathbf{A} \cap \mathbf{B})$ 。

**a)** 设 A 是一个 $\beta$ -可积集。证明 $x \mapsto \rho(xA, A)$ 是连续函数。

**b)** 设 U 是 e 的一个邻域。证明存在一个紧集 A 和一个数 $\varepsilon > 0$ ，使得 $\rho(x\mathbf{A}, \mathbf{A}) < \varepsilon$ 蕴含 $x \in U$ 。（取 A 为 e 的一个使 $A \cdot A^{-1} \subset U$ 的邻域。）

**c)** 为使 G 的子集 C 相对紧，必须且只需存在一个 $\beta$ -可积集 A 和一个数 $a (0 < a < 2\beta(A))$ ，使得 $x \in C$ 蕴含 $\rho(xA, A) \leqslant a$ 。

## 解答

**a)** $\rho(xA,A)=\|1_A(x^{-1}\cdot)-1_A\|_1$，由左平移在 $L^1$ 中连续即得。

**b)** 取紧单位邻域 $A$ 使 $AA^{-1}\subset U$，令 $\varepsilon=2\beta(A)>0$。若 $x\notin U$，则 $xA\cap A=\varnothing$，故 $\rho(xA,A)=\varepsilon$。

**c)** 若 $C$ 相对紧，取紧单位邻域 $V$，令 $A=V\cup\overline C V$。对 $x\in C$，$xV\subset xA\cap A$，故 $\rho(xA,A)\le2(\beta(A)-\beta(V))$，可将 $a$ 取在此上界和 $2\beta(A)$ 之间。

反过来，条件给出 $\beta(xA\cap A)\ge\beta(A)-a/2=b>0$。取紧集 $K\subset A$ 使 $\beta(A\setminus K)<b/2$。对所有 $x$，
$$
\beta(xK\cap K)\ge\beta(xA\cap A)-2\beta(A\setminus K).
$$
故 $x\in C$ 时 $xK\cap K\ne\varnothing$，于是 $C\subset KK^{-1}$，相对紧。

---
