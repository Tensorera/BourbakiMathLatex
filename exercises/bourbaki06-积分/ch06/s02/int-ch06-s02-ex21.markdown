## 题面

设 F 是 Banach 空间，u 是 Banach 空间 $\mathrm{L}_{\mathrm{F}}^{p}(\mathrm{T},\mu)$ 上的连续线性形式；用 q 表示 p 的共轭指数，用 E 表示 $\mu$-可积集上的数值阶梯函数所成的空间。对 $f \in L^{p}$ 与 $z \in F$，可写 $u(fz) = \langle z, m(f) \rangle$，其中 m 是 $L^{p}$ 到 $F'$ 中的连续线性映射，满足 $|m(f)| \leqslant \|u\| \cdot N_{p}(f)$。

**a)** 设 $(\mathrm{A}_i)_{1\leqslant i\leqslant n}$ 是由两两不交且非可忽略的 $\mu$-可积集组成的有限序列。试证

$$
\sum_ {i} \left(| \mathbf {m} (\varphi_ {\mathrm{A} _ {i}}) | ^ {q} / (\mu (\mathrm{A} _ {i})) ^ {q - 1}\right) \leqslant \| u \| ^ {q}.
$$

（对每个向量系统 $(\mathbf{a}_i)_{1\leqslant i\leqslant n}$（F 中的向量，满足 $|\mathbf{a}_i| = 1$），考虑线性形式 $(\xi_i)\mapsto u\big(\sum_i\xi_i\mathbf{a}_i\varphi_{\mathrm{A}_i}\big)$（$\mathbf{R}^n$ 上的），并对一个有限支集的测度应用第 V 章 §5，第 8 号定理 4。）由此推出：若 $\mathrm{A} = \bigcup_{i}\mathrm{A}_{i}$，则 $\sum_{i}|\mathbf{m}(\varphi_{\mathrm{A}_i})|\leqslant \| u\| (\mu (\mathrm{A}))^{1 / p}$（应用 Minkowski 不等式）。

**b)** 对每个正函数 $f \in \mathcal{E}$，令 $\nu(f) = \sup\left(\sum_{i} |\mathbf{m}(f\varphi_{\mathrm{A}_i})|\right)$，其中 $(\mathrm{A}_i)$

取遍由两两不交的 $\mu$-可积集组成的有限序列所成之集。试证 $\nu$ 是某个正测度在 $\mathcal{E}$ 上的限制——该正测度以 $\mu$ 为基（仍记作 $\nu$），定义在 T 上——使得 $|\mathbf{m}(f)| \leqslant \nu(f)$ 对每个正函数 $f \in \mathcal{E}$ 都成立（利用 $a$））。

**c)** 试证：若 F 可分，则存在 T 到 F' 中的映射 g，标量 μ-可测，使得 $u(\widetilde{\mathbf{f}})=\int\langle\mathbf{f},\mathbf{g}\rangle d\mu$ 对每个函数 $f\in L_{F}^{p}$ 都成立，且 $\|u\|=N_{q}(\mathbf{g})$。（为证最后的等式，用 §1 第 5 号命题 13 与 §1 习题 13。）d) 由 c) 推出：若 F 是自反可分 Banach 空间，则空间 $L_{F}^{p}$ 对 $1<p<+\infty$ 自反（应用 §1 第 5 号命题 12）。

## 解答

---
