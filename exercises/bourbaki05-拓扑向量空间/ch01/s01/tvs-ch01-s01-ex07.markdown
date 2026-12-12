## 题面

\* 设 A 是一个离散赋值环，v 是 A 的分式除环 K 的赋范赋值；在 K 上取绝对值 $a^{v}$，其中 0 < a < 1。设 E 是 K 上的一个赋范向量空间，其范数满足超度量不等式

$$
\| x + y \| \leqslant \sup (\| x \|, \| y \|).
$$

**a)** 用 M 表示由那些 $x \in E$（满足 $\| x \| \leqslant 1$）所组成的集合，用 $\pi$ 表示 A 的一个单值化元；M 是一个 A-模，而 $M / \pi M$ 是 A 的剩余除环 $k = A / \pi A$ 上的一个向量空间。设 $(e_{\lambda})_{\lambda \in L}$ 是 M 的元素的一个族，使得诸 $e_{\lambda}$ 在 $M / \pi M$ 中的像构成这个 $k$ -向量空间的一个基。证明 $(e_{\lambda})$ 是 E 中的一个无关族，且由 $(e_{\lambda})$ 生成的 E 的向量子空间 F 在 E 中稠密。

**b)** 若置 $\| x\| _1 = \sup_{\lambda}|\xi_\lambda |,$（对 F 中每个 $x = \sum_{\lambda}\xi_{\lambda}e_{\lambda}$），证明在 F 上范数 $\| x\|$ 与 $\| x\| _1$ 等价。

**c)** 设 $\mathbf{K}$ 是完备的。由 $a)$ 与 $b)$ 推出：若 $\mathbf{L}$ 有限，则完备化 $\hat{\mathbf{E}}$（即 $\mathbf{E}$ 的完备化）同构于 $\mathbf{K}^{\mathrm{L}}$；若 $\mathbf{L}$ 无限，则 $\hat{\mathbf{E}}$ 同构于子空间 $\mathcal{C}_{\mathbf{K}}^{0}(\mathbf{L})$，即 $\mathcal{B}_{\mathbf{K}}(\mathbf{L})$ 中由那些族 $(\xi_{\lambda})$（它们满足 $\lim \xi_{\lambda} = 0$，关于 $\mathbf{L}$ 的有限子集的补集所组成的滤子）所组成的子空间。

**d)** 假设 K 与 E 完备；设 G 是 K 上另一个完备赋范空间，其范数满足超度量不等式。证明：在（如有必要）把 $\mathcal{L}(\mathrm{E};\mathrm{G})$（GT, X, § 3.2）的范数换成一个等价的范数之后，$\mathcal{L}(\mathrm{E};\mathrm{G})$ 等距同构于由 G 中元素组成的诸族 $(y_{\lambda})_{\lambda \in L}$（它们满足 $\sup_{\lambda \in L}\| y_{\lambda}\| < +\infty$）所成的向量空间，后者带范数 $\sup_{\lambda \in L}\| y_{\lambda}\|$（它也是一个超度量范数）。

## 解答

**a)** $M$ 对 $A$ 封闭，且 $\pi M=\{x:\|x\|\le a\}$。若有限线性关系非平凡，统一左乘适当的 $\pi$ 幂，使系数都在 $A$，且至少一个是单位；模 $\pi M$ 得到矛盾。对 $x\in M$，由剩余空间的基，取有限组合 $y_0$ 使 $x-y_0\in\pi M$。将误差除以 $\pi$ 后重复此操作，第 $j$ 步的误差落在 $\pi^j M$，故有限组合可逼近 $x$，再缩放覆盖 $E$。

**b)** 上界 $\|x\|\le\sup_\lambda|\xi_\lambda|$ 由超度量性得。若最大系数已归一为 $1$，则至少有一个非零剩余系数，故 $\|x\|>a$。一般缩放得到 $a\|x\|_1\le\|x\|\le\|x\|_1$。

**c)** 采用等价的最大坐标范数，完备化就是有限支撑族在所有有界族中的闭包。$K$ 完备保证有界族空间完备；闭包由趋零族组成，有限指标时是整个 $K^L$。

**d)** 连续线性算子 $T$ 的取值族 $T e_\lambda$ 有界。任给有界族 $(y_\lambda)$，公式 $\sum_\lambda\xi_\lambda y_\lambda$ 在有限支撑族上受 $\|\,\cdot\,\|_1\sup_\lambda\|y_\lambda\|$ 控制，因完备性唯一延拓。对单个坐标向量测试即得范数恰为 $\sup_\lambda\|y_\lambda\|$；该算子范数与原算子范数等价。

---
