## 题面

设 $p \in [1, +\infty]$ ，且 $\mathrm{E} = \ell_{\mathbf{C}}^{p}(\mathbf{N})$ 。设 u 是 E 的一个对角自同态。对每个 $\lambda \in C$ ，用 u 的谱计算 $((u - \lambda 1_{\mathrm{E}}))$ 。

## 解答

设 $u$ 的对角值为 $(a_j)$。其谱为 $\overline{\{a_j:j\in\mathbb N\}}$，因为谱外可逐坐标用一致有界的倒数构造逆，而对角值的聚点可利用单位坐标向量得到近似本征向量。该结论也适用于 $p=\infty$。

令 $J=\{j:a_j\ne\lambda\}$。模掉 $u-\lambda I$ 的核后，商范数正是限制在 $J$ 的 $\ell^p$ 范数。逐坐标估计并测试单位坐标向量，得到
$$
((u-\lambda I))=\inf_{j\in J}|a_j-\lambda|
=\inf\{|\mu-\lambda|:\mu\in\operatorname{Sp}(u),\ \mu\ne\lambda\}.
$$
右侧等号来自谱中任意 $\mu\ne\lambda$ 都可由对角值逼近并避开 $\lambda$。若集合为空，取下确界 $+\infty$。

---
