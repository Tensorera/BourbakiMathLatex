## 题面

（函子 $\Gamma$ ）记 $k$ 为一个交换环，E 为一个 $k$ -模。所谓 E 的伽马代数，我们指的是由生成系 $\mathbf{N} \times \mathbf{E}$ 及关系元（参见 III，第 450 页）

$$
\begin{array}{c} (0, x) - 1, \\ (p, \lambda x) - \lambda^ {p} (p, x), \\ (p, x + y) - \sum_ {r + s = p} (r, x) (s, y), \\ (p, x) (q, x) - ((p, q)) (p + q, x), \end{array}
$$

，其中 $p, q$ 遍历 $\mathbf{N}, x, y$ 遍历 $\mathbf{E}$，而 $\lambda$ 遍历 $k$，所定义的结合、交换、含幺代数。该代数记作 $\Gamma(\mathbf{E})$ 。对每个 $p \in \mathbf{N}$，我们用 $\gamma_p$ 表示 $\mathbf{E}$ 到 $\Gamma(\mathbf{E})$ 中的映射，它由单射 $x \mapsto (p, x)$ 与 $\mathbf{N} \times \mathbf{E}$ 上的自由交换代数到 $\Gamma(\mathbf{E})$ 的典范同态复合而成。

a) 验证对每个 $x \in \mathbb{E}$ ，序列 $\gamma_p(x)$ 是 $\Gamma(\mathbb{E})$ 中元素的指数型序列（练习 1），且映射 $\gamma : x \mapsto (\gamma_p(x))_{p \in \mathbb{N}}$ 是 $k$ -模 $\mathbb{E}$ 到 $k$ -代数 $\mathcal{E}(\Gamma(\mathbb{E}))$ 中的同态。

b) （$\Gamma(\mathrm{E})$ 的泛性质）。设 B 为一个结合交换含幺 k-代数，且 $\varphi$ 为 k-模 E 到 $\mathcal{E}(\mathrm{B})$ 中的同态。证明存在唯一的代数同态 $h: \Gamma(\mathrm{E}) \to \mathrm{B}$ 使得 $\varphi = \mathcal{E}(h) \circ \gamma$ 。

c) 证明存在唯一的含单位元的代数同态 $\varepsilon : \Gamma(E) \to k$ 使得 $\varepsilon(\gamma_p(x)) = 0$ 对所有 $p > 0$ 以及所有 $x \in E$ 成立。

$d)$ 对每个 $p \in \mathbb{N}$ ，令 $\Gamma_p(E)$ 为 $\Gamma(E)$ 中由下列元素生成的子模

$$
\gamma_ {\nu_ {1}} (x _ {1}) \dots \gamma_ {\nu_ {s}} (x _ {s})
$$

，其中 $s \in \mathbf{N}$ ， $\nu \in \mathbf{N}^s$ 且 $|\nu| = \sum_{i} \nu_i = p$ 。验证子模 $\Gamma_p(\mathrm{E})$ 构成代数

$\Gamma(E)$ 的一个分次。证明 $\gamma_{1}$ 是 $E$ 到 $\Gamma_{1}(E)$ 上的同构（为验证 $\gamma_{1}$ 是单射，考虑代数 $B = k \times E$ ，其乘法由公式 $(\lambda, x)(\mu, y) = (\lambda \mu, \lambda y + \mu x)$ 定义，并证明存在 $\Gamma(E)$ 到 $B$ 中的一个同态，它把 $\gamma_{1}(x)$ 映为 $(0, x)$ ，对任意 $x \in E$）。

e) 设 E 和 F 是两个 k-模，h 是 E 到 F 的一个同态。证明存在唯一的分次代数同态 $\Gamma(h):\Gamma(\mathrm{E})\to\Gamma(\mathrm{F})$ 使得 $\gamma_{p}\circ h=\Gamma(h)\circ\gamma_{p}$ 对所有 $p\in N$ 成立。验证若 g 和 h 是 k-模同态且 $g\circ h$ 有定义，则 $\Gamma(g\circ h)=\Gamma(g)\circ\Gamma(h)$ 。

f) 设 $h: \mathbf{E} \to \mathbf{F}$ 是 $k$ -模的一个满同态。证明 $\Gamma(h)$ 是满射，且其核是 $\Gamma(\mathbf{E})$ 中由元素 $\gamma_p(x)$ （其中 $p > 0$ 且 $x \in \operatorname{Ker}(h)$）生成的理想。

g) 设 E 和 F 是两个 k-模。证明存在唯一的同态 $\varphi$ ，由代数 $\Gamma(E \times F)$ 到代数 $\Gamma(E) \otimes_{k} \Gamma(F)$ ，使得

$$
(\varphi \circ \gamma_ {p}) (x, y) = \sum_ {r + s = p} \gamma_ {r} (x) \otimes \gamma_ {s} (y)
$$

对任意 $p \in \mathbf{N}$ ， $x \in E$ 和 $y \in F$ 成立。证明这个同态是与分次相容的同构。

## 解答

**(a)** 第一种和最后一种关系分别给出 $\gamma_0(x)=1$ 与指数型乘积式。中间两种关系正是按第 1 题的定义给出的标量乘法和加法。于是 $\gamma(x)=(\gamma_p(x))_p$ 是指数型序列，且 $x\mapsto\gamma(x)$ 为 $k$-线性。

**(b)** 若 $\varphi:E\to\mathcal E(B)$ 为线性映射，把自由代数的生成元 $(p,x)$ 送到 $\varphi(x)_p$。因为取值是指数型序列且 $\varphi$ 保持加法和标量，四类关系均被消去。因此得到含幺 $k$-代数同态 $h:\Gamma(E)\to B$，且逐坐标有 $\varphi=\mathcal E(h)\gamma$。这些坐标也规定了 $h$ 在所有生成元上的像，故唯一。

**(c)** 将零映射 $E\to\mathcal E(k)$ 代入 (b)。这里零序列是 $(1,0,0,\ldots)$，因此所得同态 $\varepsilon$ 消去全部正次数生成元，并由 (b) 唯一。

**(d)** 给自由交换代数的生成元 $(p,x)$ 赋次数 $p$。所有关系皆齐次，故商代数分次，且各次部分正是题中所述单项式的张成。次数零部分由单位生成，而 (c) 的同态对标量为恒等，故 $\Gamma_0(E)=k$。次数一部分由 $\gamma_1(E)$ 生成，且 $\gamma_1$ 由关系为线性。给 $B=k\oplus E$ 赋予题述乘法，其 $E$ 理想乘积为零。对 $x\in E$，取一次坐标为 $(0,x)$、其余正次坐标为零的指数型序列。这些序列是指数型的，因为 $(0,x)^2=0$，并按第 1 题的公式随 $x$ 线性变化。由 (b) 得到把 $\gamma_1(x)$ 送到 $(0,x)$ 的同态。因此 $\gamma_1$ 单射，得到 $E\simeq\Gamma_1(E)$。

**(e)** 把 $x$ 先经 $h$，再送到 $F$ 的典范指数型序列，得到 $E\to\mathcal E(\Gamma(F))$ 的线性映射，由 (b) 唯一确定 $\Gamma(h)$。它在各次数生成元上保持次数，所以是分次代数同态。对可复合同态，两种构造在所有 $\gamma_p(x)$ 上相同，故函子复合公式成立。

**(f)** 若 $h$ 满射，由生成元描述 $\Gamma(h)$ 满射。令 $J$ 为所述理想，显然 $J\subseteq\ker\Gamma(h)$。在商 $\Gamma(E)/J$ 中，$\gamma_p(x+r)$ 与 $\gamma_p(x)$ 的像相同，只要 $r\in\ker h$。这是加法关系中，凡含正次 $\gamma_j(r)$ 的项均为零。因此给定 $y\in F$，任选提升 $x\in E$，各 $\gamma_p(x)$ 的像构成与提升无关的指数型序列，并按 $y$ 线性变化。由 (b) 得到反向同态 $\Gamma(F)\to\Gamma(E)/J$。它与 $\Gamma(h)$ 所诱导的同态在生成元上互逆，故 $J=\ker\Gamma(h)$。

**(g)** 在 $\Gamma(E)\otimes_k\Gamma(F)$ 中，分别用两个典范嵌入得到由 $x,y$ 定义的指数型序列。将这两个序列相加，得到随 $(x,y)$ 线性变化的指数型序列，其第 $p$ 坐标即题中求和式。由 (b) 给出唯一的 $\varphi$。反向地，由两条分量包含映射得到 $\Gamma(E),\Gamma(F)\to\Gamma(E\times F)$，两者相乘诱导张量积的同态。复合在 $\gamma_p(x)\otimes1$、$1\otimes\gamma_p(y)$ 上为恒等。另一个复合在 $\gamma_p(x,y)$ 上为恒等由 $(x,y)=(x,0)+(0,y)$ 的分幂关系得到。因此互逆。各式都保持总次数，故为分次同构。

---
