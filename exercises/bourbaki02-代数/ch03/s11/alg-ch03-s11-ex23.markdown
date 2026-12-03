## 题面

设 C 是环 A 上的一个余代数。C 的一个子 A-模 S 称为 C 的子余代数，如果 $c(S) \subset \operatorname{Im}(S \otimes S)$ 。

(a) 若 C 是余结合的（相应地，余交换的），则其每个子余代数也是。若 $\gamma$ 是 C 的一个余单位，则 $\gamma$ 在 C 的任意子余代数上的限制是一个余单位。

(b) 余代数 $\mathbf{A}^{(\mathbf{X})}$ （第 1 号，例 4）的子余代数有哪些？

(c) 若 $(\mathbf{S}_{\alpha})$ 是 $\mathbf{C}$ 的一个子余代数族，则 $\sum_{\alpha} \mathbf{S}_{\alpha}$ 是 $\mathbf{C}$ 的一个子余代数（包含所有 $\mathbf{S}_{\alpha}$ 的最小者）。

## 解答

**(a)** 若 $A$ 为域，或包含 $j:S\hookrightarrow C$ 在二重及三重张量上都诱导单射（例如 $S$ 是 $C$ 的直和因子），题中结论成立。确实，像条件使 $c|_S$ 唯一降到 $S\otimes S$，记为 $c_S$。将 $c_S$ 的余结合等式送进 $C^{\otimes3}$，两边成为 $C$ 的余结合等式，故由单射性相等。将余交换等式送进 $C^{\otimes2}$ 亦同。若 $C$ 有余单位，两个余单位等式送进 $C$ 分别成为原余单位等式在 $S$ 上的限制；由 $j$ 单射，也在 $S$ 内成立。

但在任意环上，仅由题给的像条件，$c|_S$ 甚至可能无法提升到 $S\otimes S$。取 $A=\mathbf Z$，令
$$
C=\mathbf Zg\oplus(\mathbf Z/8)x\oplus(\mathbf Z/2)y,
$$
并置
$$
c(g)=g\otimes g,\quad c(x)=g\otimes x+x\otimes g,\quad
c(y)=g\otimes y+y\otimes g+4x\otimes x.
$$
因为 $4x\otimes x$ 被 $2$ 消去，这定义了线性映射。它余交换。对 $y$ 验证余结合，两边同为
$$
g\otimes g\otimes y+g\otimes y\otimes g+y\otimes g\otimes g
+4(x\otimes x\otimes g+x\otimes g\otimes x+g\otimes x\otimes x),
$$
对 $g,x$ 直接成立。$\gamma(g)=1,\ \gamma(x)=\gamma(y)=0$ 给出余单位。

令 $S=\mathbf Zg\oplus\langle2x\rangle\oplus\langle y\rangle$。它满足像条件，因为 $4x\otimes x$ 是 $(2x)\otimes(2x)$ 的像，其他项也都是 $S$ 中元素的张量。然而若有 $c_S:S\to S\otimes S$，其在 $y$ 上的值须被 $2$ 消去；投影到 $\langle2x\rangle\otimes\langle2x\rangle\simeq\mathbf Z/4$ 后，这样的元素只能是偶数倍的生成元，送到 $\langle x\rangle\otimes\langle x\rangle\simeq\mathbf Z/8$ 便为零。所需 $c(y)$ 在这个直和因子内却为非零的 $4x\otimes x$，矛盾。所以题面的 (a) 对一般系数环缺少假设。

**(b)** 取 $C=A^{(X)}$，记其群状基元为 $e_x$，即 $c(e_x)=e_x\otimes e_x$。若 $s=\sum_x a_xe_x\in S$，用取第 $x$ 个坐标的形式在 $c(s)$ 上缩并一侧。因为 $c(s)$ 属于 $S\otimes S$ 的像，缩并结果 $a_xe_x$ 仍属于 $S$。因此 $S=\bigoplus_x I_x e_x$，其中 $I_x=\{a:ae_x\in S\}$ 是 $A$ 的理想。$S\otimes S$ 在 $e_x\otimes e_x$ 处的系数理想恰为 $I_x^2$，故像条件等价于 $I_x\subseteq I_x^2$，亦即 $I_x=I_x^2$；反之这样的理想族确实逐坐标给出所需像条件。特别地在域上每个 $I_x$ 要么为零、要么为全域，故正是任意基元子集的张成空间。

**(c)** 令 $S=\sum_\alpha S_\alpha$。对 $x\in S$，将 $x$ 写成有限和 $\sum_\alpha x_\alpha$，其中 $x_\alpha\in S_\alpha$，则 $c(x)$ 为各 $c(x_\alpha)$ 的和，而它们各在 $S_\alpha\otimes S_\alpha$ 的像中，因而都在 $S\otimes S$ 的像中。和作为子模也显然最小。

---
