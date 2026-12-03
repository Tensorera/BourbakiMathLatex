## 题面

¶ a) 设 $0 \to \mathbf{R} \to \mathbf{L} \to \mathbf{E} \to 0$ 为 A-模的一个正合列，其中 L 是自由 A-模；设 $(e_{a})$ 为 L 的一组基。证明以下条件是等价的：

β) 对每个 $x \in \mathbb{R}$ ，若 $\mathfrak{a}_{x}$ 是 $x$ 在基 $(e_{\alpha})$ 上的分量生成的右理想，则有 $x \in \mathfrak{a}_{x} \mathbb{R}$ 。

$\gamma)$ 对每一个 $x \in \mathbb{R}$ ，存在同态 $u_x: \mathbb{L} \to \mathbb{R}$ 使得 $u_x(x) = x$ 。

δ) 对 R 的元素的每个有限序列 $(x_{i})_{1\leqslant i\leqslant n}$ ，存在同态 $u:L\to R$ 使得 $u(x_{i})=x_{i}$ 对 $1\leqslant i\leqslant n$ 成立（利用第 14 页定理 1。）

b) 设 r 为 A 的根，并设 $0 \rightarrow R \rightarrow L \rightarrow E \rightarrow 0$ 为 A-模的一个正合列，其中 L 是自由的。假设 E 是平坦的，且 R 包含于 rL 中。证明此时 R = 0（用 a) 的记号，注意 $a_{x}$ 是有限生成的理想，并且我们有 $a_{x} = a_{x} r$ ）。

c) 设 E 是一个平坦的有限生成 A-模；假设存在 A 的一个双边理想 b 包含于 A 的根中，使得 E/bE 是自由 (A/b)-模。证明此时 E 是自由 A-模（注意到存在有限生成自由 A-模 L 使得 L/bL 同构于 E/bE，并应用 b））。特别地，局部环上的每个有限生成平坦模都是自由的。

## 解答

a) 按左模写 $x=\sum_\alpha c_\alpha e_\alpha$，$\mathfrak a_x=\sum_\alpha c_\alpha A$。β) 恰说 $x=\sum_\alpha c_\alpha r_\alpha$，$r_\alpha\in R$，故令基向量分别映为 $r_\alpha$（其余任取零），就是 γ)；反向通过 $u_x$ 的值读出系数。若 $u$ 已固定前若干元素，令 $v$ 由 γ) 固定 $(1-u)(x_{\mathrm{new}})\in R$，则 $u+v(1-u)$ 固定旧元素及新元素，故归纳得 δ)，而 δ) 显然蕴含 γ)。此外，若 $E$ 平坦，则对任意右理想 $I$，$(A/I)\otimes R\to(A/I)\otimes L$ 单射，故 $R\cap IL=IR$，给 β)。反过来，用 δ) 固定任意张量中出现的有限个 $R$ 分量，就能把 $N\otimes R\to N\otimes L$ 中的零像拉回原张量，故包含纯、$E$ 平坦。

b) $\operatorname{rad}A=\mathfrak r$。由 β) 可写 $x=\sum c_\alpha r_\alpha$，其中 $r_\alpha$ 在 $\mathfrak r L$。按坐标比较，$x$ 所有系数在 $\mathfrak a_x\mathfrak r$，所以 $\mathfrak a_x=\mathfrak a_x\mathfrak r$。它有限生成，右模 Nakayama 给 $\mathfrak a_x=0$，于是 $x=0$。

c) 提升 $E/\mathfrak b E$ 的有限自由基，由 Nakayama（$\mathfrak b\subseteq\mathfrak r$）得到自由模 $L$ 到 $E$ 的满射。其模 $\mathfrak b$ 约化为同构，故核包含于 $\mathfrak b L\subseteq\mathfrak r L$。b) 使核为零，因此 $E$ 自由。局部环可取 $\mathfrak b=\mathfrak r$，约化是除环上的向量空间，自由。

---
