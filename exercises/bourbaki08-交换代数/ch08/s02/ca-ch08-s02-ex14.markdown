## 题面

**第 14 题**

令 A 为整环，分式域为 K，且 $m \in N$。证明有

$$
\dim (\mathrm{A} [ \mathrm{X} _ {1},..., \mathrm{X} _ {m} ]) = m + \sup \left\{\dim (\mathrm{A} [ t _ {1},..., t _ {m} ]) | t _ {i} \in \mathrm{K}, 1 \leqslant i \leqslant m \right\}.
$$

（我们将使用习题 10。）更一般地，若 F 是 K 的一个域扩张，证明有

$$
\dim \left(\mathrm{A} \left[ \mathrm{X} _ {1}, \dots , \mathrm{X} _ {m} \right]\right) = \sup \left\{\dim (\mathrm{A} \left[ t _ {1}, \dots , t _ {m} \right]) \mid t _ {i} \in \mathrm{F}, 1 \leqslant i \leqslant m \right\} + \sup (0, m - \deg . \operatorname{tr} _ {\mathbf {K}} (\mathrm{F})).
$$

## 解答

记 $R_m=A[X_1,\ldots,X_m]$，$w_m=\sup_{t_i\in K}\dim A[t_1,\ldots,t_m]$。习题 10 给出 $\dim R_m\ge m+w_m$。反向使用 Arnold 的有限维整环多项式维数定理的上界部分：若对分式域中的每个 $m$ 元组均有 $\dim A[t_1,\ldots,t_m]\le w$，则 $\dim R_m\le m+w$（定理 5(1)）。若 $w_m<\infty$，$A$ 有限维，因为可令所有 $t_i=0$，故该定理可用，取 $w=w_m$ 即得上界。若 $w_m=\infty$，习题 10 已推出 $\dim R_m=\infty$。$m=0$ 时等式直接成立。[Arnold, On the Dimension Theory of Overrings of an Integral Domain](https://doi.org/10.1090/S0002-9947-1969-0238824-3)

现设 $F/K$ 任意，令 $d=\min(m,\operatorname{trdeg}_K F)$。对任意 $t_i\in F$，记 $r=\operatorname{trdeg}_K K(t_1,\ldots,t_m)\le d$。求值核 $\mathfrak q\cap A=0$，由同一局部化论证及域上多项式环的高度公式，有 $\operatorname{ht}\mathfrak q=m-r$。接合 $\mathfrak q$ 上、下的链得到
$$
m-d+\dim A[t_1,\ldots,t_m]
\le m-r+\dim A[t_1,\ldots,t_m]
\le\dim R_m.
$$
反向在 $F$ 中取 $d$ 个代数无关元 $u_1,\ldots,u_d$。$D=A[u_1,\ldots,u_d]$ 是 $A$ 上的 $d$ 元多项式环，其分式域为 $K(u_1,\ldots,u_d)\subseteq F$。对 $D$ 用刚证明的公式，并加上 $m-d$ 个变量，得
$$
\dim R_m=m-d+\sup_{v_i\in K(u_1,\ldots,u_d)}
    \dim A[u_1,\ldots,u_d,v_1,\ldots,v_{m-d}].
$$
右侧上确界不超过对 $F$ 中所有 $m$ 元组取的上确界。这与前一个不等式合并，且 $m-d=\max(0,m-\operatorname{trdeg}_K F)$，就是一般公式。

---
