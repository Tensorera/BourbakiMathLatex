## 题面

**第 12 题** ¶

假设 K 是特征为 p > 0 的域。

**(a)** 令 $\mathfrak{g}$ 为李 $p$-代数（第 I 章，§ 1，习题 20），令 $\tilde{\mathbf{U}}$ 为其

限制包络双代数（第 I 章，§2，习题 6）。证明 $\tilde{\mathbf{U}}$ 上存在唯一的双代数结构，它与其代数结构相容，并且 $g$ 的元素是本原元。证明 $\tilde{\mathbf{U}}$ 是余交换的，且 $\mathrm{P}(\tilde{\mathbf{U}}) = g$。

**(b)** 若 $n$ 是一个 $\geqslant 0$ 的整数，令 $\tilde{\mathbf{U}}_n$ 表示 $\tilde{\mathbf{U}}$ 中由乘积 $x_1\cdots x_n$ 生成的向量子空间，其中 $x_i \in \mathfrak{g}$ 对所有 $i$ 成立。证明 $(\tilde{\mathbf{U}}_n)_{n \geqslant 0}$ 是与 $\tilde{\mathbf{U}}$ 的双代数结构相容的滤子。

**(c)** 令 $\mathbf{E}$ 为双代数，令 $\mathfrak{g} = \mathrm{P}(\mathbf{E})$ 为其本原元素的李代数。映射 $x\mapsto x^p$ 保持 $\mathfrak{g}$ 不变，并赋予 $\mathfrak{g}$ 李 $p$-代数结构。证明典范嵌入 $\mathfrak{g}\to \mathbf{E}$ 可唯一延拓为双代数态射 $\tilde{\mathbf{U}}\rightarrow \mathbf{E}$，且该态射是单射（利用以下事实：若 $(x_{i})_{i\in I}$ 是带有全序的 $\mathfrak{g}$ 的一组基，则单项式 $\prod_{i\in I}x_i^{n_i}(0\leqslant n_i < p)$ 构成 $\mathbf{U}$ 的一组基（同上），并仿照引理 2 的证明进行论证）。

## 解答

**(a)** 在普通包络双代数 $U(\mathfrak g)$ 上，将 $x\in\mathfrak g$ 送到 $x\otimes1+1\otimes x$。这两个张量项相互交换，所以特征 $p$ 下 $x^p$ 也成为本原元，$x^{[p]}$ 又本来是本原元。因此生成受限关系的 $x^p-x^{[p]}$ 映为它分别放在两个因子中的和；余单位在它们上也为零。余乘法和余单位遂共同下沉到 $\widetilde U$。双代数恒等式可在生成元上检查，唯一性和余交换性也由生成元公式得到。

受限 PBW 定理给出有序单项式 $x^\alpha$（每个 $\alpha_i<p$）的基；次数分次的关联代数为截断多项式代数，对应的余乘法仍以各 $x_i$ 为本原。若某本原元最高次数 $d\ge2$，其首部 $\bar x\ne0$ 的余乘法在双重次数 $(1,d-1)$ 上应为零，然而该分量写作 $\sum_i x_i\otimes\partial_i\bar x$。当各指数 $<p$，每个非零正指数在 $K$ 中可逆，且对于固定 $i$ 微分不会把不同单项式合并。所以非零正次数首部的某个偏导非零，矛盾。常数本原元为零，故 $P(\widetilde U)=\mathfrak g$。

**(b)** 滤子的生成元应为长度**至多** $n$ 的乘积。若按字面只取恰为 $n$，一般不递增，例如一维交换 $\mathfrak g=Kx$、$x^{[p]}=0$ 时，$K1$ 不包含在 $Kx$ 中。按至多 $n$ 定义后，滤子含单位且穷尽，乘法把各长度相加，余乘法把每个生成元分给左或右因子，故各张量项的总长度不超过 $n$，这正是相容性。

**(c)** 关联代数在交换子及 $p$ 次幂下构成受限李代数，这是结合代数的受限李恒等式。由 $c(x^p)=x^p\otimes1+1\otimes x^p$，本原李子代数对 $p$ 次幂稳定，因而具有这一受限结构。受限包络代数的泛性质给出唯一代数态射 $\rho:\widetilde U\to E$，其在生成元上保持余乘法和余单位，故是双代数态射。

任取 $E\to\mathfrak g$ 的线性投影 $\pi$，使其在 $\mathfrak g$ 上为恒等且 $\pi(1)=0$（因 $1$ 不本原，可同时做到）。若 $\xi$ 的最高 PBW 次数为 $d\ge1$，则 $\pi^{\otimes d}c^{(d)}(\rho(\xi))$ 杀掉所有低于 $d$ 次的项，只保留最高次数项中每个张量位置恰有一个生成元的分配。对有序单项式 $x^\alpha$，每个由其多重集组成的张量以系数 $\prod_i\alpha_i!$ 出现。该系数非零，因为 $\alpha_i<p$；不同 $\alpha$ 的张量支撑不交。所以非零最高部使输出非零。常数可由余单位检测，于是 $\rho$ 为单射。

---
