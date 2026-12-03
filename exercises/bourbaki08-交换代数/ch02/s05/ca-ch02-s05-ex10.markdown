## 题面

**第 10 题**

设 A 是一个环，$E(A)$ 是有限生成投射 A-模的同构类组成的集合；设 G 是 $E(A)$ 的元素的形式线性组合组成的 Z-模，N 是 G 的由形如 $\xi - \xi' - \xi''$ 的元素组成的子模，其中 $\xi, \xi', \xi''$ 是三个投射 A-模 M、M′、M″ 的类，使得存在一个正合列

$$
0 \rightarrow \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} \rightarrow \mathrm{M} ^ {\prime \prime} \rightarrow 0
$$

（这等价于说，依《代数》第 II 章 §2 第 2 节，M 同构于直和 $M' \oplus M''$ ）。设 $K(A)$ 是商 Z-模 G/N，并且对每个有限生成投射 A-模，设 $\kappa(M)$ （或 $\kappa_{A}(M)$ ）是它在 $K(A)$ 中的类。

**(a)** 证明在 $K(\mathbf{A})$ 上存在唯一的交换环结构，其加法就是 Z-模 $K(\mathbf{A})$ 的加法，其乘法满足：对两个有限生成投射 A-模 M、N，有 $\kappa(\mathbf{M})\kappa(\mathbf{N}) = \kappa(\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N})$ ；$\kappa(\mathbf{A})$ 是 $K(\mathbf{A})$ 的单位元。

**(b)** 对每个有限生成投射 A-模 M 及每个整数 $p \geqslant 0$ ，设 $\lambda^p$ 表示元素 $\kappa(\bigwedge^p M)$ （在 $K(A)$ 中）。证明

$$
\lambda^ {p} (\mathbf {M} \oplus \mathbf {N}) = \sum_ {r + s = p} \lambda^ {r} (\mathbf {M}). \lambda^ {s} (\mathbf {N}).
$$

设 $\lambda_{\mathrm{T}}(\mathbf{M})$ 表示元素 $\sum_{p=0}^{\infty} \lambda^{p}(\mathbf{M}) \mathrm{T}^{p}$ ，它属于环 $K(\mathrm{A})[[\mathrm{T}]]$ ，即环 $K(\mathrm{A})$ 上一个未定元的形式幂级数环；证明

$$
\lambda_ {\mathbf {T}} (\mathbf {M} \oplus \mathbf {N}) = \lambda_ {\mathbf {T}} (\mathbf {M}) \lambda_ {\mathbf {T}} (\mathbf {N});
$$

由此导出一个同态，仍记作 $x \mapsto \lambda_{\mathrm{T}}(x)$ ，它映 $K(\mathrm{A})$ 到 $K(\mathrm{A})[[\mathrm{T}]]$ 中常数项等于 1 的形式幂级数组成的乘法群。设 $\lambda^{p}(x)$ 表示 $T^{p}$ 在 $\lambda_{\mathrm{T}}(x)$ 中的系数；那么

$$
\lambda^ {p} (x + y) = \sum_ {r + s = p} \lambda^ {r} (x) \lambda^ {s} (y)
$$

对所有 $x, y$ （在 $\mathbf{K}(\mathbf{A})$ 中）成立。

**(c)** 若 $\mathbf{A}$ 是一个局部环，则环 $K(\mathbf{A})$ 典范地等同于 $\mathbf{Z}$ ，且 $\lambda^p(n) = \binom{n}{p}$。由此推出：若 $\mathbf{A}$ 是 $m$ 个局部环的直复合，则 $K(\mathbf{A})$ 同构于 $\mathbf{Z}^m$ 。

**(d)** 设 $\phi: \mathbf{A} \to \mathbf{B}$ 是一个环同态。证明存在唯一的环同态 $\phi': \mathbf{K}(\mathbf{A}) \to \mathbf{K}(\mathbf{B})$ ，使得 $\phi'(\kappa_{\mathbf{A}}(\mathbf{M})) = \kappa_{\mathbf{B}}(\mathbf{M}_{(\mathbf{B})})$ 对每个有限生成投射 A-模 $\mathbf{M}$ 成立；于是 $\phi'(\lambda^p(x)) = \lambda^p(\phi'(x))$ 对所有 $x \in \mathbf{K}(\mathbf{A})$ 成立；若 $\psi: \mathbf{B} \to \mathbf{C}$ 是另一个环同态，则 $(\psi \circ \phi)' = \psi' \circ \phi'$ 。

**(e)** 设 $\phi: A \to B$ 是一个环同态，$B$ 关于它是一个有限生成投射 $A$ -模；对每个有限生成投射 $B$ -模 $N$ ，$\phi_{*}(N)$ 这时是一个有限生成投射 $A$ -模；由此推出存在一个 $Z$ -模同态 $\phi_!: K(B) \to K(A)$ ，使得

$$
\phi_! (\kappa_ {\mathrm{B}} (\mathrm{N})) = \kappa_ {\mathrm{A}} (\phi_ {*} (\mathrm{N})).
$$

证明：对所有 $x \in K(A)$ 与 $y \in K(B)$ ，有 $\phi_!(y \cdot \phi'(x)) = \phi_!(y) \cdot x$ 。若 $\psi: B \to C$ 是另一个使 $C$ 为有限生成投射 $B$ -模的环同态，则 $(\psi \circ \phi)_! = \phi_! \circ \psi_!$ 。

## 解答

---
