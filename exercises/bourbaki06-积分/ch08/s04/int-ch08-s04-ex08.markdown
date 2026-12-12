## 题面

设 G 为在无穷处可数的局部紧群，连续地从左边作用在一个波兰局部紧空间 T 中。设 $\nu$ 是 T 上一个在 G 下拟不变的正测度。设 R 是 T 上一个 $\nu$ -可测的等价关系，与 G 相容。于是存在 (Ch. VI, §3, No. 4, Prop. 2) 一个波兰局部紧空间 B 和一个 T 到 B 中的 $\nu$ -可测映射 p，使得 $R\{x,y\}$ 等价于 $p(x)=p(y)$ 。设 $\nu'$ 是 $\nu$ 在 p 下的伪象测度，并设 $b\mapsto\lambda_{b}$ （ $b\in B$ ）是 $\nu$ 关于 R 的一个分解。证明 $\lambda_{b}$ 对几乎每个 $b\in B$ 在 G 下拟不变。

（设 $\chi$ 是 $\mathbf{G} \times \mathbf{T}$ 上满足 Ch. VII, §1 的 Exer. 13 的条件的函数。证明对每个 $s \in \mathbf{G}$ ，存在 B 的一个 $\nu'$ -可忽略子集 $\mathbf{N}(s)$ ，使得 $\chi(s^{-1}, \cdot)$ 是局部 $\lambda_b$ -可积的（对 $b \notin \mathbf{N}(s)$ ）；为此，注意对每个 $\psi \in \mathcal{K}(\mathbf{T})$ ，函数 $x \mapsto \psi(x)\chi(s^{-1}, x)$ 是 $\lambda_b$ -可积的，除了 $b$ 属于某个 $\nu'$ -可忽略集 $\mathbf{N}(s, \psi)$ 以外，并利用 Ch. VI, §3, No. 1 的引理 1。令 $\lambda_{b,s}' = 0$ （若 $b \in \mathbf{N}(s)$ ），并令 $\lambda_{b,s}' = \chi(s^{-1}, \cdot) \cdot \lambda_b$ （若 $b \notin \mathbf{N}(s)$ ）。证明映射 $b \mapsto \lambda_{b,s}'$ 是 $\nu'$ -适配的（利用 Ch. VI, §3, No. 1 的引理 3），且 $\gamma(s)\beta = \int \lambda_{b,s}' d\nu'(b)$ 。另一方面证明 $\gamma(s)\beta = \int \gamma(s)\lambda_b d\nu'(b)$ ，并由此推出：对每个 $s \in \mathbf{G}$ ，有 $\gamma(s)\lambda_b = \chi(s^{-1}, \cdot) \cdot \lambda_b$ 对几乎每个 $b$ ，从而对几乎每个 $b$ 有 $\gamma(s)\lambda_b = \chi(s^{-1}, \cdot) \cdot \lambda_b$ 对几乎每个 $s$ 。然后利用 §4 的 Prop. 17 的推论 2 推断：对几乎每个 $b$ ，$\gamma(s)\lambda_b$ 都与 $\lambda_b$ 等价（对所有 $s \in \mathbf{G}$ ）。）

证明：若 $\nu$ 在 G 下以乘子 $\chi$ 相对不变，则对几乎每个 b，$\lambda_{b}$ 以乘子 $\chi$ 相对不变。

## 解答

「与 $G$ 相容」在这里指每条 $G$ 轨道包含在一个 $R$ 类中，因而 $p(sx)=p(x)$。若仅指 $G$ 置换诸等价类，则结论一般不成立，例如平移作用下的逐点分解。

先取正 Borel 函数 $h$ 使 $\widetilde\nu=h\nu$ 有限，与 $\nu$ 等价，并置 $\widetilde\lambda_b=h\lambda_b$。再取正 Haar 可积函数 $w$，使其积分为一，这是 $G$ 为 $\sigma$ 紧的结果。定义
$$
\omega=\int_G s_*\widetilde\nu\,w(s)\,d\beta(s),\qquad
\omega_b=\int_G s_*\widetilde\lambda_b\,w(s)\,d\beta(s).
$$
这里可在 $\widetilde\lambda_b$ 有限的全测参数集上定义 $\omega_b$，在其余参数令它为零。积分的测度核可测：$T$ 为第二可数，$G\times T$ 中的开集是可数个可测矩形之并（按 $T$ 的可数基合并第一坐标开集），故每个 Borel 测试核 $g(sx)$ 是乘积可测的，继而由核积分的单调类论证可积或取扩展积分。所有有限 Borel 测度在波兰局部紧空间 $T$ 上皆 Radon。

由 Fubini，$\omega=\int\omega_b\,d\nu'(b)$，而 $\omega_b$ 仍集中于纤维 $p^{-1}(b)$，因为作用保持纤维。各 $s_*\widetilde\nu$ 与 $\nu$ 等价，故 $\omega\sim\nu$。取 $\omega=k\nu$，其中 $k>0$ $\nu$ 几乎处处。纤维上分解的唯一性给 $\omega_b=k\lambda_b$ 几乎处处。这里唯一性直接由在各 $p^{-1}(D)$ 上测试及连续紧支承测试函数族的可数测度判定性得到，即使伪象测度未选作原测度的像也成立。且对几乎每个 $b$，$k>0$ $\lambda_b$ 几乎处处，所以 $\omega_b\sim\lambda_b$。

对任意 $t\in G$，由左 Haar 换元，$t_*\omega_b$ 只将平均的权重 $w(s)$ 改为 $w(t^{-1}s)$，两权重均 Haar 几乎处处正。故 $t_*\omega_b\sim\omega_b$ 对所有 $t$ 成立，且无需进一步去除依赖 $t$ 的例外纤维。这证明拟不变性。

若 $\nu$ 相对不变，连续乘子 $\chi$ 给 $s_*\nu=\chi(s^{-1},\cdot)\nu$。对固定 $s$，两种纤维分解的唯一性给 $s_*\lambda_b=\chi(s^{-1},\cdot)\lambda_b$ 几乎处处。用可数个测度判定测试及 Fubini 可交换两个「几乎处处」；测试的联合可测性由上述核论证与乘子的连续性得到。于是对几乎每个 $b$，等式对 Haar 几乎每个 $s$ 成立。对固定这样的 $b$，任一紧支承连续测试的两个评价都是 $s$ 的连续函数：在 $s$ 的紧邻域内，左式的平移测试有共同紧支集，右式的乘子在测试支集上一致连续地变化。Haar 全支承，所以等式对所有 $s$ 成立，于是这些纤维以同一乘子相对不变。

---
