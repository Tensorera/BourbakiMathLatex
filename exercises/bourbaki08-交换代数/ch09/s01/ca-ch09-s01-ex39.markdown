## 题面

**第 39 题**

设 S 是 J 的一个非空子集，使得对 S 中的每个 n，S 包含 $J_{n}$。以 $\pi_{S}$ 表示 $A^{J}$ 到 $A^{S}$ 上的典范投影。

**a)** $\pi_{\mathrm{S}}$ 的核是 A 的一个理想。我们以 $\mathrm{U}_{\mathrm{S}}(\mathrm{A})$ 表示给 $\mathrm{A}^{\mathrm{S}}$ 赋以商环结构所得到的环。我们有环同态的交换图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_3bc9714d.jpg)

$\mathrm{where}\ \Phi_{\mathbf{S}}((a_n)_{n\in \mathbf{S}}) = (\Phi_n((a_d)_{d\in \mathbf{J}_n}))_{n\in \mathbf{S}}.$

**b)** 对每个 $n \in \mathbf{J}$，$\operatorname{Ker}(\pi_{\mathrm{S}})$ 在 $\mathbf{V}_{n}$ 下稳定，且 $\operatorname{Ker}(\pi_{\mathrm{S}})$ 包含 $\mathbf{V}_{n}(\mathrm{U}(\mathrm{A}))$（若 $n \notin S$）。通过过渡到商，$\mathbf{V}_{n}$ 定义了一个自同态，仍记作 $\mathbf{V}_{n}$，即 $\mathrm{U}_{\mathrm{S}}(\mathrm{A})$ 的加法群的自同态。

**c)** 若 $n \in \mathbf{J}$ 且 $n\mathbf{S} \subset \mathbf{S}$，则 $\operatorname{Ker}(\pi_{\mathbf{S}})$ 在 $\mathbf{F}_{n}$ 下稳定，从而通过过渡到商定义了一个自同态，仍记作 $\mathbf{F}_{n}$，即环 $\mathrm{U}_{\mathrm{S}}(\mathrm{A})$ 的自同态。

$d)$ 设 $n \in \mathbf{J}$。环 $\mathrm{U}_{\mathrm{S}}(\mathrm{A})$ 也记作 $\mathrm{U}_{n}(\mathrm{A})$（若 $S = \mathbf{J}_{n}$），而记作 $\mathrm{U}_{n\infty}(\mathrm{A})$（若 $\mathrm{S} = \bigcup_{n > 1} \mathbf{J}_{n}$）。

设 $p$ 是素数。证明 $\mathrm{U}_{p^{\infty}}(\mathbf{A})$ 等同于维特环 $\mathrm{W}(\mathbf{A})$，且对每个 $n \in \mathbf{N}$，$\mathrm{U}_{p^n}(\mathbf{A})$ 等同于环 $\mathrm{W}_{n+1}(\mathbf{A})$（我们把元素 ( $u_1, u_p, u_{p^2}, ..., u_{p^{n-1}}, u_{p^n}$ )（$\mathrm{U}_{p^n}(\mathbf{A})$ 的元素）等同于维特向量 $[a_0, ..., a_n]$，其中 $a_i = u_{p^i}$（对 $0 \leqslant i \leqslant n$））。群自同态 $\mathbf{V}_p$ 与 $\mathbf{F}_p$（$\mathrm{U}_{p^\infty}(\mathbf{A})$ 的群自同态）在这一等同之下分别对应于 $\mathrm{W}(\mathbf{A})$ 的位移与弗罗贝尼乌斯自同态。

## 解答

**a)** 所谓核是 $U(A)$ 的理想。以 $S$ 对因子封闭，$S$ 中每个输出坐标的加、乘、取负只用 $S$ 中的输入。故可在 $A^S$ 定义这些运算，使投影是满环同态，核为理想，所得正是商环。鬼坐标同样只用因子，故交换图表达的恒等式为 $\Phi_S\pi_S=\pi_S\Phi$；右边的投影取逐点环结构。

**b)** 若 $r\in S$ 且 $n\mid r$，则 $r/n\in S$。所以 $V_n$ 在 $S$ 上的坐标只读 $S$，保持投影核；若 $n\notin S$，无 $r\in S$ 可被 $n$ 整除，故全像在核中。结合 $V_n$ 的加法性，得到商上的加法端同态。

**c)** 对 $r\in S$，$F_{n,r}$ 只用 $nr$ 的因子指标。若 $nS\subseteq S$，这些全在 $S$，故保持核，下降为环端同态。

**d)** $U_{n^\infty}$ 的指标集按定义应为 $\bigcup_{j\ge0}J_{n^j}$。在 $n=p$ 时其指标正是 $p^i$（$i\ge0$），而 $\Phi_{p^i}$ 变成 $\sum_{j=0}^ip^j a_j^{p^{i-j}}$，即 $p$-典型鬼分量。由整系数泛环的唯一性，环运算相同，有限截断亦然，所以得两个规范识别。$V_p$ 把坐标 $p^i$ 挪到 $p^{i+1}$，正是位移，$F_p$ 则在鬼层把指数 $p^i$ 移到 $p^{i+1}$，故由泛环唯一性为通常 Frobenius。

---
