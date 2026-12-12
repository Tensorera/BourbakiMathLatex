## 题面

在 Banach 空间 $\mathrm{E} = \mathcal{M}^1(\mathrm{T})$（局部紧空间 $\mathrm{T}$ 上有界测度所成者）中，设 $\mathrm{H}$ 为关于弱化拓扑的一个紧集。

**a)** 证明：对每个 $\varepsilon > 0$，存在 T 上的一个正测度 $\mu_{\varepsilon}$，使每个测度 $\nu \in H$ 都是一个以 $\mu_{\varepsilon}$ 为基的正测度与一个测度 $\lambda$（它与 $\mu_{\varepsilon}$ 互奇异且范数 $\leqslant \varepsilon$）之和。（利用如下事实：空间 E 赋以其范数与序结构后同构于一个空间 $L^{1}(S, \rho)$，其中 S 是紧 Stone 空间的并，而 $\rho$ 是 S 上的正测度（Ch. IV, §4, 习题 10），并在 $L^{1}(S, \rho)$ 中应用习题 15 的判别准则 $\alpha_{1}$ ）。）

**b)** 由 a) 推出：存在 T 上的一个正测度 $\mu$，使所有测度 $\nu \in H$ 都以 $\mu$ 为基（利用习题 4 b)）。

## 解答

**(a)** 对一般符号测度，原版所写的“正测度”应改为“测度”，或者另假定 \(H\) 的成员皆为正测度。否则 \(H=\{-\varepsilon_x\}\)、\(0<\epsilon<1\) 已是反例：任何正测度与 \(-\varepsilon_x\) 的变差距离至少为 \(1\)。

应用第 IV 章 §4 第 10 题的保序等距同构 \(J:E\to L^1(S,\rho)\)。\(J(H)\) 弱紧，故由第 15 题的 \(\alpha_1\)，存在紧集 \(K\subset S\)，使
\(\int_{S\setminus K}|J(\nu)|d\rho\le\epsilon\) 对所有 \(\nu\in H\) 成立。令 \(\mu_\epsilon=J^{-1}(1_K)\)，这是正有界测度。函数 \(J(\nu)\) 的两部分 \(1_KJ(\nu)\) 与 \(1_{S\setminus K}J(\nu)\) 分别属于 \(1_K\) 生成的带和其互异补。因为 \(J\) 保序保格，拉回后前者属于 \(\mu_\epsilon\) 生成的带，即以 \(\mu_\epsilon\) 为基；后者互奇异且范数至多 \(\epsilon\)。当 \(\nu\ge0\) 时，两部分也皆正，得到原题的正测度表述。

**(b)** 取 \(\epsilon_n\downarrow0\)，由第 4(b) 题或取正系数作总变差收敛的加权和，得到一个正有界 \(\mu\)，使每个 \(\mu_{\epsilon_n}\) 以 \(\mu\) 为基。对固定 \(\nu\in H\)，(a) 表明它距以 \(\mu\) 为基的测度带至多 \(\epsilon_n\)，对每个 \(n\) 成立。该带范数闭：Lebesgue 分解中到奇异部分的投影范数至多 \(1\)。故 \(\nu\) 本身以 \(\mu\) 为基。

---
