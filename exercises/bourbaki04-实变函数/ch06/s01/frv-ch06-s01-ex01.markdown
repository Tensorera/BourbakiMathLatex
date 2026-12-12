## 题面

设 $\mathbf{K}$ 是特征为 0 的域，$U$ 和 $V$ 是 $\mathrm{K}[\mathrm{X}]$ 上的两个复合算子，且 $W = VU = UV$ ；设 $(u_n), (v_n)(w_n)$ 是分别对应于 $U, V, W$ 的阿佩尔多项式序列。证明：如果 $p$ 是 $U$ 的阶，那么

$$
w _ {n} ^ {(p)} (\mathrm{X}) = \sum_ {k = 0} ^ {n} \binom {n} {k} v _ {n - k} (\mathrm{X}) V _ {0} (u _ {k})
$$

$$
w _ {n} (\mathrm{X} + \mathrm{Y}) = \sum_ {k = 0} ^ {n} \binom {n} {k} u _ {k} (\mathrm{X}) v _ {n - k} (\mathrm{Y}).
$$

## 解答

设 $U=D^p A(D)$、$V=D^q B(D)$，其中 $A(0),B(0)\ne0$。由阿佩尔多项式的定义及 $D e^{XS}=Se^{XS}$，三组指数生成级数分别为
$$
\sum_{n\ge0}u_n(X)\frac{S^n}{n!}=\frac{e^{XS}}{A(S)},\qquad
\sum_{n\ge0}v_n(X)\frac{S^n}{n!}=\frac{e^{XS}}{B(S)},\qquad
\sum_{n\ge0}w_n(X)\frac{S^n}{n!}=\frac{e^{XS}}{A(S)B(S)}.
$$
前两个生成级数分别在 $X$、$Y$ 处相乘，等于第三个在 $X+Y$ 处的值，比较系数即给出题中第二式。

第一式按印出的 $V_0$ 一般不成立。对 $U$ 取恒等算子、对 $V$ 取恒等算子的两倍，$n=0$ 时 $p=0$，其左端为 $1/2$，右端为 $(1/2)\cdot2=1$。实际上，对第一组级数施加 $V$ 再在 $X=0$ 求值，得到 $S^q B(S)/A(S)$；乘以第二组即为 $S^q e^{XS}/A(S)$。所以原右端恰等于 $u_n^{(q)}(X)$。若保留题面左端，把右端的 $V_0(u_k)$ 改为 $u_k^{(p)}(0)$，则等式成立：这正是对第二式中的 $u_k$ 所在变量取 $p$ 阶导数、再令该变量为零的结果。

---
