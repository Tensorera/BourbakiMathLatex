## 题面

设 G 为局部紧群，μ 为 G 上的左 Haar 测度，A 和 B 为 G 的两个子集。

**a)** a) 假设下列两个条件之一成立：

$\alpha)$ A 是 $\mu$-可积的；

$\beta)\ \mu^{*}(A) < +\infty$，且 $B$ 是 $\mu$-可测的。

证明，在这两种情形中的每一种情形下，函数 $f(s) = \mu^{*}(sA \cap B)$ 关于 $G$ 的右一致结构是一致连续的（关于 $G$）。(对于 $M, N$ 为 $G$ 的任意两个子集，置

$$
d (\mathrm{M}, \mathrm{N}) = \mu^ {*} \big ((\mathrm{M} \cap \mathbb {C N}) \cup (\mathrm{N} \cap \mathbb {C M}) \big).
$$

首先考虑 A 为紧集的情形；利用 Ch. IV, §4, No. 6, Th. 4，证明对每个 $\varepsilon > 0$，存在 G 中 $e$ 的一个邻域 U，使得对每个 $s \in G$ 和 $t \in U$，

$$
d (s \mathrm{A} \cap \mathrm{B}, s t \mathrm{A} \cap \mathrm{B}) \leqslant \varepsilon .
$$

然后应用 Ch. IV, §5 的 Exer. 13。若 B 是 $\mu$-可测的，$\mu^{*}(\mathbf{A}) < +\infty$，且 $(\mathbf{A}_{n})$ 是 G 的一个包含 A 的可积子集递减序列，满足 $\inf (\mu (\mathbf{A}_n)) = \mu^{*}(\mathbf{A})$，证明

$$
\mu^ {*} (s \mathrm{A} \cap \mathrm{B}) = \inf \left(\mu^ {*} (s \mathrm{A} _ {n} \cap \mathrm{B})\right)
$$

（Ch. V, 1st edn., §2, No. 2, Lemma 1）；$^{4}$ 但注意另一方面，$\mu(A_{n}-A_{n+1})$ 随 $1/n$ 趋于 0。）

**b)** 若 $\mathbf{A}^{-1}$ 是 $\mu$-可积的且 $\mu^{*}(\mathbf{B}) < +\infty$，则函数 $f$ 关于 $\mathbf{G}$ 的右、左一致结构都是一致连续的；此外，有 $\int_{\mathbf{G}} f(s) d\mu(s) = \mu(\mathbf{A}^{-1})\mu^{*}(\mathbf{B})$。（化归到 $\mathbf{B}$ 可积的情形；注意此时 $\mu(s\mathbf{A} \cap \mathbf{B}) = \mu(\mathbf{A} \cap s^{-1}\mathbf{B})$，$\varphi_{s\mathbf{A} \cap \mathbf{B}} = \varphi_{s\mathbf{A}}\varphi_{\mathbf{B}}$，且 $\varphi_{s\mathbf{A}}(t) = \varphi_{t\mathbf{A}^{-1}}(s)$。）

**c)** 由 $a$ 推出，在上述两种情形下，只要 A 和 B 都不是零测的，AB 和 BA 的内部都非空。（Cf. Ch. VIII, §4, No. 6, Prop. 17。）

**d)** d) 在群 $\mathbf{G} = \mathbf{SL}_{2}(\mathbf{R})$ 中，给出一个紧集 A 和一个 $\mu$-可测集 B 的例子，使得 $f(s) = \mu(sA \cap B)$ 关于左一致结构不是一致连续的。（注意，存在 G 中趋于 e 的元素序列 $(t_{n})$ 和 G 中的元素序列 $(s_{n})$，使得序列 $(s_{n}^{-1}t_{n}s_{n})$ 趋于无穷远点。）

**e)** e) 在局部紧群 G 中，给出两个不可测集 A、B 的例子，它们的外测度有限，且函数 $s \mapsto \mu^{*}(sA \cap B)$ 不连续（cf. Ch. IV, §4, Exer. 8）。

## 解答

---
