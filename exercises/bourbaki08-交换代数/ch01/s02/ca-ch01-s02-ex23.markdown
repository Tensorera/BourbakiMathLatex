## 题面

**第 23 题**

**(a)** 设 $0 \to \mathbf{R} \to \mathbf{L} \to \mathbf{E} \to 0$ 是左 A-模的正合序列，其中 $\mathbf{L}$ 是自由 A-模；设 $(e_{\alpha})$ 是 $\mathbf{L}$ 的基。证明下列条件等价：

(α) E 是平坦的。

(β) 对所有 $x \in \mathbb{R}$ ，若 $\mathfrak{a}_x$ 是 $x$ 关于基 $(e_{\alpha})$ 的分量生成的右理想，则 $x \in \mathbb{R}\mathfrak{a}_x$ 。

$(\gamma)$ 对所有 $x \in \mathbb{R}$ ，存在同态 $u_x: \mathbf{L} \to \mathbf{R}$ 使 $u_x(x) = x$ 。

**(8)** 对 R 中元素的每个有限序列 $(x_{i})_{1\leqslant i\leqslant n}$ ，存在同态 $u\colon \mathbf{L}\to \mathbb{R}$ 使 $u(x_{i}) = x_{i}$ （对 $1\leqslant i\leqslant n$ ）。（利用第 6 目命题 7 的推论。）

**(b)** 设 $\mathfrak{a}$ 是 $\mathbf{A}$ 的左理想，使 $\mathbf{A} / \mathfrak{a}$ 是平坦 $\mathbf{A}$ -模。证明：对每个有限生成左理想 $\mathfrak{b} \subset \mathfrak{a}$ ，存在 $x \in \mathbf{A}$ 使

$$
\mathfrak {b} \subset \mathrm{A} x \subset \mathfrak {a}
$$

（利用 (a) 的条件 (δ)）。

**(c)** 由 (a) 导出习题 15 的结果的一个新证明。

**(d)** 设 $\mathfrak{r}$ 是 $\mathbf{A}$ 的 Jacobson 根，且 $0 \to \mathbf{R} \to \mathbf{L} \to \mathbf{E} \to 0$ 是左 A-模的正合序列，其中 $\mathbf{L}$ 是自由的。假设 $\mathbf{E}$ 平坦且 $\mathbf{R}$ 包含于 $\mathfrak{rL}$ 。证明 $\mathbf{R} = 0$ （用 (a) 的记号，注意 $\mathfrak{a}_x$ 是有限生成理想且 $\mathfrak{a}_x = \mathfrak{a}_x\mathfrak{r}$ ）。

**(e)** 设 E 是有限生成的平坦 A-模；假设存在 A 的包含于 Jacobson 根中的双边理想 b，使 E/bE 是自由 (A/b)-模。证明这时 E 是自由 A-模（注意存在有限生成自由 A-模 L 使 L/bL 同构于 E/bE，并利用《代数学》第八章 §6 第 3 目命题 6 的推论 4；然后应用 (d)）。

## 解答

**(a)** 因 $L$ 自由，第 6 目的平坦商判别法给出 $(\alpha)$ 等价于对所有右理想 $\mathfrak a$ 有 $R\cap\mathfrak aL=\mathfrak a R$。这里题面 $(\beta)$ 的乘法须写作 $\mathfrak a_xR$，因为 $R$ 为左模。取 $\mathfrak a=\mathfrak a_x$ 得到 $(\beta)$；反之若 $x\in R\cap\mathfrak aL$，其各基分量都在 $\mathfrak a$ 内，所以 $\mathfrak a_x\subseteq\mathfrak a$，由 $(\beta)$ 即得 $x\in\mathfrak a R$。

写 $x=\sum_i a_i e_i$。由 $\mathfrak a_x=\sum_i a_i A$，$x\in\mathfrak a_xR$ 等价于能写为 $\sum_i a_i r_i$，$r_i\in R$；指定 $e_i\mapsto r_i$（其余基元为零）恰给出 $(\gamma)$ 的同态，反向也由同一公式成立。为从 $(\gamma)$ 得 $(\delta)$，若 $u$ 已固定前 $k$ 个元素，就取 $v$ 固定 $x_{k+1}-i u(x_{k+1})\in R$，其中 $i:R\to L$ 为包含。令 $u'=u+v(1_L-i u)$，它固定前 $k+1$ 个元素。逐次归纳，反向取单元素序列即得。

**(b)** 取 $L=A,R=\mathfrak a$；由 $(\delta)$ 取固定 $\mathfrak b$ 的一组生成元的同态 $u:A\to\mathfrak a$。若 $x=u(1)$，则 $u(a)=ax$，故 $\mathfrak b\subseteq Ax\subseteq\mathfrak a$。

**(c)** 对平坦且有限表示的 $E$，有有限自由覆盖并且 $R$ 有限生成。用 $(\delta)$ 固定 $R$ 的一组生成元，得到 $L\to R$ 的回缩。因此 $E$ 是 $L$ 的直因子，投射。

**(d)** 对 $x\in R$，由 $(\beta)$ 写 $x=\sum_i a_i r_i$，$a_i$ 为 $x$ 的基分量、$r_i\in R\subseteq\mathfrak r L$。比较基分量即得 $\mathfrak a_x=\mathfrak a_x\mathfrak r$。有限生成右模的 Nakayama 引理令 $\mathfrak a_x=0$，故 $x=0$。

**(e)** $E/\mathfrak bE$ 有限生成，故可选有限自由基，将其任意提升到 $E$，给出有限自由模 $L\to E$。余核有限生成且模 $\mathfrak b$ 为零，由 Nakayama 该映射满射。模 $\mathfrak b$ 又是同构，所以核 $R\subseteq\mathfrak bL\subseteq\mathfrak rL$。应用 (d) 得 $R=0$，故 $E$ 自由。

---
