## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。用 $T_{b}$ 表示 $\mathcal{L}(\mathrm{E})$ 上有界收敛拓扑。

**a)** 设 $u$ 为 E 上的自伴部分算子。对每个 $\lambda \in \mathbf{C} - \mathbf{R}$ （使 $\lambda$ 的虚部为负），我们有

$$
\mathrm{R} (u, \lambda) = i \int_ {0} ^ {\infty} e ^ {- i t \lambda} e ^ {i t u} d t.
$$

**b)** $T_{b}$ -预解拓扑是 $\mathcal{A}(E)$ 上使映射 $u \mapsto e^{itu}$ （从 $\mathcal{A}(E)$ 到 $\mathcal{L}(E)$ ）对每个 $t \in R$ 都连续的最粗拓扑。

## 解答

**(a)** 对实数 $x$，$\operatorname{Im}\lambda<0$ 保证
$$
i\int_0^\infty e^{-it\lambda}e^{itx}\,dt=(\lambda-x)^{-1}.
$$
对谱测度积分并交换次序即可得算子公式，因为权重的模 $e^{t\operatorname{Im}\lambda}$ 可积。这里可按强积分理解：对每个向量，被积的向量函数连续且范数有可积控制，所得有界算子具有同一积分表达；截断积分的尾部还有算子范数估计。对于任意无界 $u$，无需假设 $t\mapsto e^{itu}$ 在算子范数下连续或 Bochner 可测。

**(b)** 原题的范数拓扑断言不成立。取第 29 题 (e) 的 $u,u_n$，它们按范数预解拓扑收敛，但 $e^{i\pi u_n}-e^{i\pi u}$ 在第 $n$ 个坐标上模为 $2$，所以 $u\mapsto e^{i\pi u}$ 在该拓扑下不连续。用预解收敛可以得到对应的强收敛：先以预解函数生成的自共轭代数在 $C_0(\mathbb R)$ 中一致逼近，得到 $g(u_n)x\to g(u)x$ 对每个 $g\in C_0$ 和 $x$ 成立；再取紧支撑实截断 $\chi$ 使 $\|(1-\chi(u))x\|$ 任意小，对 $e^{it\cdot}\chi$ 用上述结论，并用 $\chi(u_n)x\to\chi(u)x$ 控制余项。

---
