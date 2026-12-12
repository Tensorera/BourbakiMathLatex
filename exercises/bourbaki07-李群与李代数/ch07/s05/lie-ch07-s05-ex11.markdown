## 题面

**第 11 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

作为例外，本习题中我们假设 k 是特征为 p > 0 的完满域。

设 g 是李 p-代数（第一章 §1 习题 20）。若 $x \in g$ ，用 $\langle x \rangle$ 表示包含 x 的最小李 p-子代数。它是交换的，且作为 k-向量空间由诸 $x^{p^{i}}$ 生成，其中 $i = 0, 1, \ldots$ 。称 x 为幂零的（相应地半单的），若 $\langle x \rangle$ 的 p-映射幂零（相应地双射）。

**a)** 证明 x 可以唯一地分解为形式 $x = s + n$ ，其中 $s, n \in \langle x \rangle$ ，s 半单，n 幂零（应用第一章 §1 习题 23）。若 f 是从 g 到 $\mathfrak{gl}(\mathrm{V})$ 的 p-同态，则 $f(s)$ 与 $f(n)$ 是自同态 $f(x)$ 的半单分量与幂零分量；这特别适用于 f = ad。

**b)** g 的子代数称为可分解的，若它包含其元素的半单分量与幂零分量。证明：若 b 与 c 是 g 的向量子空间且 $b \subset c$ ，则 $x \in g$ 中使得 $[x, c] \subset b$ 的那些 x 组成的集合是可分解的（与命题 3 的证明相同）；特别地，g 的每个嘉当子代数都可分解。

**c)** 设 t 是 g 的由半单元素组成的交换子代数，且对此性质极大。设 h 是 t 在 g 中的交换子。设 $x \in h$ ，$x = s + n$ 是其典则分解；由于 h 可分解（参见 b)），$s, n \in h$ 。证明由 t 与 s 生成的子代数交换且由半单元素组成，故与 t 一致。推出 $ad_{h}x = ad_{h}n$ 幂零，从而 h 幂零。由于 $\mathfrak{h} = \mathfrak{g}^{0}(\mathfrak{h})$ ，h 是 g 的嘉当子代数（§2 命题 4）。

特别地，有限域上的每个李 p-代数都有嘉当子代数。$^{9}$

## 解答

**(a)** $\langle x\rangle$ 是 $x$ 的迭代 $p$-幂张成的交换 $p$-代数，因为 $\operatorname{ad}(x^{[p^i]})=(\operatorname{ad}x)^{p^i}$ 表明这些迭代幂互相交换。其 $p$-映射对完美域的 Frobenius 半线性。第一章 §1 第 23 题的稳定像、稳定核分解给出 $x=s+n$。稳定像上的双射限制于 $\langle s\rangle$ 仍双射（有限维及完美性），稳定核上的映射幂零，故 $s,n$ 具有所述性质。任一半单元素属于稳定像，任一幂零元素属于稳定核，所以分解唯一。

对任一 $p$-同态，$f(n)$ 的某个迭代 $p$ 幂为零，因此是幂零矩阵。而 $s$ 可在 $\langle s\rangle$ 中写成若干正迭代 $p$ 幂的线性组合，因为其 $p$-映射满射。故 $f(s)$ 满足一个形如 $T-\sum_{i\ge1}a_iT^{p^i}$ 的多项式，导数为 $1$，所以可对角化于代数闭包。两像交换且和为 $f(x)$，即为矩阵 Jordan 分解。伴随表示是 $p$-同态，因此尤其适用。

**(b)** 若 $[x,\mathfrak c]\subseteq\mathfrak b\subseteq\mathfrak c$，则 $\operatorname{ad}x$ 的每个正次幂都把 $\mathfrak c$ 映入 $\mathfrak b$。由（a），$\operatorname{ad}s,\operatorname{ad}n$ 是其矩阵 Jordan 分量，可以写成无常数项的多项式（若算子可逆，在最小多项式的余类中调整常数项；若它奇异，两个分量都消去其零空间）。于是 $s,n$ 也满足所给包含式。取 $\mathfrak b=\mathfrak c$ 为某 Cartan 子代数，它等于自己的正规化子，所以可分解。

**(c)** 几个可交换半单元素的 $p$-包络互相交换。它们各自的 $p$-映射都双射，因此在这些交换包络之和上仍满射，进而双射（有限维及完美性）。该和的每个元素都半单，因为限制到其生成的 $p$-子代数仍双射。这证明可交换半单元素的任意有限线性组合仍半单。对于 $x\in\mathfrak h=Z_{\mathfrak g}(\mathfrak t)$，其分量 $s,n$ 也在 $\mathfrak h$（或直接因它们在 $\langle x\rangle$ 中）。故 $\mathfrak t+ks$ 交换且所有元素半单，极大性给 $s\in\mathfrak t$。于是 $\operatorname{ad}_{\mathfrak h}x=\operatorname{ad}_{\mathfrak h}n$ 幂零，Engel 定理给 $\mathfrak h$ 幂零。

最后，$\mathfrak t\subseteq\mathfrak h$，且 $\operatorname{ad}(\mathfrak t)$ 各算子半单，由此 $\mathfrak g^0(\mathfrak h)\subseteq\mathfrak g^0(\mathfrak t)=Z_{\mathfrak g}(\mathfrak t)=\mathfrak h$。反包含由 $\mathfrak h$ 幂零成立，所以 $\mathfrak h$ 是 Cartan 子代数。有限域完美，故所述存在性在有限域上也成立。

---
