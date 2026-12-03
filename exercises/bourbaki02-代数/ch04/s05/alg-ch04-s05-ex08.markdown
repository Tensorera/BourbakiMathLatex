## 题面

设 $k$ 为一个交换环， $E$ 为 $k$ -模。

a) 证明存在唯一的代数 $\Gamma(\mathrm{E})$ （练习 2）到 E 上的对称张量代数 TS(E)（IV，第 43 页）中的同态 g，使得

$$
(g \circ \gamma_ {p}) (x) = x \otimes x \otimes \dots \otimes x \quad (p \text {   factors   } x),
$$

对任意 $x \in \mathbb{E}$ ， $p \in \mathbb{N}$ 成立。证明若 $\mathbb{E}$ 是自由 $k$ -模，以 $(e_i)_{i \in I}$ 为基，则 $g$ 是分次双代数同构（参见练习 3 及 IV，第 51 页），且元素 $\gamma_\alpha = \prod_i \gamma_{\alpha(i)}(e_i)$ （其中 $\alpha \in \mathbf{N}^{(I)}$）构成 $\Gamma(\mathbb{E})$ 的一组基。

b) 设 $\xi$ 是 $(1, n)$ 到 $\mathbf{N}$ 中的一个映射，并令 $p = \sum_{i=1}^{n} \xi(i)$ 。证明对 E 中元素的每个序列

$x_{1}, x_{2}, \ldots, x_{n}$，$\gamma_{\xi(1)}(x_{1}) \ldots \gamma_{\xi(n)}(x_{n})$ 在 $g$ 下的像是 $\sum_{\varphi} x_{\varphi(1)} \otimes \ldots \otimes x_{\varphi(p)}$，其中 $\varphi$ 遍历 $[1, p]$ 到 $[1, n]$ 中的所有映射组成的集合，使得

Card $\varphi^{-1}(i) = \xi(i)$ 对每个 $i \in [1, n]$ 成立（参见 IV，第 45 页，命题 3）。

c) 设 $f$ 是 $\otimes^p \mathbf{E}$ 到 $\Gamma_p(\mathbf{E})$ 中的映射，由 $f(x_1 \otimes \ldots \otimes x_p) = \gamma_1(x_1) \ldots \gamma_1(x_p)$ （对任意 $x_1, \ldots, x_p \in \mathbf{E}$）定义。证明对每个张量 $t \in \otimes^p \mathbf{E}$ ， $(g \circ f)(t)$ 是 $t$ 的对称化。证明对每个 $u \in \Gamma_p(\mathbf{E})$ 我们有 $(f \circ g)(u) = p! u$ 。

## 解答

**(a)** 记对称张量中的 $x^{\otimes p}$ 为 $\overline\gamma_p(x)$，其零次值为 $1$。由第 1 题 (d)，它们构成指数型序列。把 $(x+y)^{\otimes p}$ 展开，按 $x$ 和 $y$ 所占位置分组，恰为 $\sum_{r+s=p}\overline\gamma_r(x)\overline\gamma_s(y)$，其中乘法是洗牌积。标量关系也直接由张量积给出。因此 $x\mapsto(\overline\gamma_p(x))_p$ 是 $k$-线性的指数型序列映射。第 2 题 (b) 给出唯一的 $g$。

若 $E$ 自由，以 $e_i$ 为基，$\Gamma(E)$ 的分幂加法、标量和乘积关系表明，诸 $\gamma_\alpha=\prod_i\gamma_{\alpha(i)}(e_i)$ 张成全代数。相应的 $g(\gamma_\alpha)$ 是由基字母 $e_i$ 各出现 $\alpha(i)$ 次的所有不同基张量之和，每个恰出现一次。对称张量是不变张量，其每个置换轨道上系数必须恒定，故这些轨道和是对称张量的一组基。于是 $g$ 把一组张成元送到一组基，因而为同构，并且 $\gamma_\alpha$ 本身为基。$g$ 保持次数。对称张量的余积在 $\overline\gamma_p(x)$ 上正为 $\sum_{r+s=p}\overline\gamma_r(x)\otimes\overline\gamma_s(x)$，与 $\Gamma$ 的余积一致。余单位都是次数零投影。故 $g$ 为分次双代数同构。

**(b)** 洗牌积选择各个标号块的位置，并保持同一个块中原有的相对次序。第 $i$ 块由 $\xi(i)$ 个相同的 $x_i$ 组成，因此一个位置选择仅由每个位置所取的块标号 $\varphi$ 指定。所取位置数等于 $\xi(i)$，所以正是题中各映射的和。即使某些 $x_i$ 相等，也保留不同标号所给出的所有贡献。

**(c)** $\gamma_1$ 线性，故 $f$ 由张量积泛性质有定义。对简单张量，(b) 取每个 $\xi(i)=1$，得到 $(g\circ f)(t)=\sum_{\pi\in\mathfrak S_p}\pi t$，即对称化。线性延拓到任一张量。

再取任一生成单项式 $u=\prod_i\gamma_{\xi(i)}(x_i)$，总次数为 $p$。由 (b)，$g(u)$ 中有 $p!/\prod_i\xi(i)!$ 个带标号的项。对每项应用 $f$，所得均为 $\prod_i\gamma_1(x_i)^{\xi(i)}=(\prod_i\xi(i)!)u$，由分幂乘积关系得到。相乘的整数系数是 $p!$，故 $(f\circ g)(u)=p!u$。这些单项式张成 $\Gamma_p(E)$，所以公式对每个 $u$ 成立。

---
