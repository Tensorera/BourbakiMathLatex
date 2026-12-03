## 题面

设 G 为局部紧群；在 $\mathcal{M}^{1}(G)$ 上，用 $\mathcal{T}_{\mathrm{I}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(G), \overline{\mathcal{K}(G)})$ ，用 $\mathcal{T}_{\mathrm{III}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(G), \mathcal{C}^{\infty}(G))$ ，并用 $\mathcal{M}_{\mathrm{I}}$ 、$\mathcal{M}_{\mathrm{III}}$ 分别表示空间 $\mathcal{M}^{1}(G)$ 赋有 $\mathcal{T}_{\mathrm{I}}$ 与 $\mathcal{T}_{\mathrm{III}}$ 后所得的空间。

**a)** 设 A 是 $\mathcal{M}_{\mathrm{I}}$ 的一个有界子集，B 是 $\mathcal{M}_{\mathrm{III}}$ 的一个相对紧子集。证明 $\mathrm{A} \times \mathrm{B}$ 上映射 $(\mu, \nu) \mapsto \mu * \nu$ （$\mathcal{M}_{\mathrm{I}} \times \mathcal{M}_{\mathrm{III}}$ 到 $\mathcal{M}_{\mathrm{I}}$ 中的）的限制是连续的（利用 Exer. 10，以化归为估计积分 $\iint f(st) d\mu(s) d\nu(t)$ ，当 $f(st) = \sum_{i} u_{i}(s)v_{i}(t)$ 、其中 $u_{i}$ 与 $v_{i}$ 属于 $\mathcal{K}(\mathrm{G})$ 时）。

**b)** 给出一个 G 为紧（从而 $T_{I} = T_{III}$ ）的例子，表明 $(\mu, \nu) \mapsto \mu * \nu$ 作为 $M_{I} \times M_{III}$ 到 $M_{I}$ 中的映射，既不关于 $M_{I}$ 的相对紧子集亚连续，也不关于 $M_{III}$ 的相对紧子集亚连续 (cf. Exer. 6)。

**c)** 设 $A, B$ 为 $\mathcal{M}_{\mathrm{III}}$ 的两个相对紧子集。证明 $A \times B$ 上映射 $(\mu, \nu) \mapsto \mu * \nu$ （$\mathcal{M}_{\mathrm{III}} \times \mathcal{M}_{\mathrm{III}}$ 到 $\mathcal{M}_{\mathrm{III}}$ 中的）的限制是连续的（方法同 a)）。

**d)** 用 E 表示由 G 的开子集的特征函数的线性组合构成的 $\mathbf{R}^{\mathrm{G}}$ 的子空间，用 $\mathcal{T}_{\mathrm{IV}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(\mathrm{G}),\mathrm{E})$ ，并用 $\mathcal{M}_{\mathrm{IV}}$ 表示空间 $\mathcal{M}^{1}(\mathrm{G})$ 赋有 $\mathcal{T}_{\mathrm{IV}}$ 后所得的空间。回忆一下，$\mathcal{T}_{\mathrm{III}}$ 与 $\mathcal{T}_{\mathrm{IV}}$ 在由正测度组成的 $\mathcal{M}^{1}(\mathrm{G})$ 的有界子集上诱导的拓扑一般是不相同的 (Ch. V, §5, Exer. 16 c))。再回忆一下，$\mathcal{M}_{\mathrm{IV}}$ 的紧子集与 Banach 空间 $\mathcal{M}^{1}(\mathrm{G})$ 赋弱化拓扑 $\sigma(\mathcal{M}^{1}(\mathrm{G}),(\mathcal{M}^{1}(\mathrm{G}))'$ 时 $\mathcal{M}^{1}(\mathrm{G})$ 的紧子集相同 (Ch. VI, §2, Exer. 12)。证明：若 A、B 是 $\mathcal{M}_{\mathrm{IV}}$ 的两个相对紧子集，则映射 $(\mu,\nu)\mapsto\mu*\nu$ （$\mathcal{M}_{\mathrm{IV}}\times\mathcal{M}_{\mathrm{IV}}$ 到 $\mathcal{M}_{\mathrm{IV}}$ 中的）在 A × B 上的限制是连续的。（只限于 A 与 B 是紧的情形，并且先证明这时 A × B 在上述映射下的像对 $\sigma(\mathcal{M}^{1}(\mathrm{G}),(\mathcal{M}^{1}(\mathrm{G}))'$ 是紧的；为此，应用 Eberlein 定理与 Šmulian 定理 (TVS, IV, §5, No. 3)，从而化归为证明：若 $(\mu_{n})$ 、$(\nu_{n})$ 是在 $\mathcal{M}_{\mathrm{IV}}$ 中收敛于 0 的两个序列，则序列 $(\mu_{n}*\nu_{n})$ 亦然；利用 Ch. V, §5 的 Prop. 12 与 Exer. 15。最后，为证 $(\mu,\nu)\mapsto\mu*\nu$ 对 $\mathcal{T}_{\mathrm{IV}}$ 连续，利用 c) 以及 $\mathcal{T}_{\mathrm{III}}$ 比 $\mathcal{T}_{\mathrm{IV}}$ 粗这一事实。）

**e)** 取 $\mathbf{G} = \mathbf{R}^2$ ；设 $a, b$ 是 $\mathbf{G}$ 在 $\mathbf{R}$ 上的标准基的向量，$\rho_n$ 是区间 $\mathbf{I} = [0, \pi]$ （$\mathbf{R}$ 中的）上以函数 $\sin(2^n x)$ 为密度（关于 Lebesgue 测度）的测度，$\mu_n$ 是测度 $\rho_n \otimes \varepsilon_0$ （$\mathbf{R} \times \mathbf{R}$ 上的）；另一方面，设 $\nu_n = \varepsilon_{b/2^n} - \varepsilon_0$ （$\mathbf{G}$ 上的）。证明序列 $(\mu_n)$ 在 $\mathcal{M}_{\mathrm{IV}}$ 中趋于 0，序列 $(\nu_n)$ 在 $\mathcal{M}_{\mathrm{III}}$ 中趋于 0，但序列 $(\mu_n * \nu_n)$ 在 $\mathcal{M}_{\mathrm{IV}}$ 中不趋于 0 (cf. Ch. V, §5, Exer. 16)。

**f)** 给出一个 G 为紧且 $(\mu,\nu)\mapsto\mu*\nu$ 作为 $M_{IV}\times M_{IV}$ 到 $M_{IV}$ 中的映射不关于 $M_{IV}$ 的紧子集亚连续的例子（方法同 Exer. 6，注意对给定的 $f\in E$ ，存在紧子集 $H\subset M_{IV}$ 使得函数 $t\mapsto\int f(st)d\mu(s)$ （其中 $\mu$ 取遍 H）所成的集合在 R 上有有限秩）。

## 解答

---
