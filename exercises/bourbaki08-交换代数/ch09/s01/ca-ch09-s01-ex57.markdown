## 题面

**第 57 题**

在以下各习题中，p 是一个固定的素数，且 Witt 向量环都是相对于这个素数而言的。

设 $m$, $n$ 是两个 $\geqslant 1$ 的整数。对每个特征为 $p$ 的环 A，用 $_{m}\mathrm{W}_{n}(\mathrm{A})$ 表示 $\mathrm{F}^{m}$（$\mathrm{W}_{n}(\mathrm{A})$ 的自同态）的核。

**a)** 当 $m \geqslant 2$ 且 $n \geqslant 1$ 时，下图是交换的

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_6a9997c3.jpg)

其中映射 V，F 分别由位移同态与 Frobenius 同态诱导，I 是自然单射，R 是自然投影。

**b)** 对 $n \geqslant 1$ 以及 $a = [a_0, \ldots, a_{n-1}]$（属于 $W_n(A)$），用 $\tilde{a}$ 表示 $(a_0, \ldots, a_{n-1}, 0, \ldots)$，即 $W(A)$ 的元素。

设 $a \in_{m} W_{n}(A)$，$b \in_{n} W_{m}(A)$。令

$$
\langle \boldsymbol {a}, \boldsymbol {b} \rangle = \mathrm{E} (\omega_ {\mathrm{A}} (\tilde {\boldsymbol {a}}) \omega_ {\mathrm{A}} (\tilde {\boldsymbol {b}}), 1)
$$

（记号 E 参见第 57 页习题 43，记号 $\omega_{\mathbf{A}}$ 参见第 54 页习题 40。）证明映射 $(\boldsymbol{a}, \boldsymbol{b}) \mapsto \langle \boldsymbol{a}, \boldsymbol{b} \rangle$（从 ${}_{m}W_n(A) \times {}_{n}W_m(A)$ 到 $A^*$）是 $\mathbf{Z}$-双线性的。c) 采用 a) 中的记号，我们有

$$
\langle \boldsymbol {a}, \mathrm{V} \boldsymbol {b} \rangle = \langle \mathrm{F} \boldsymbol {a}, \boldsymbol {b} \rangle . \text { for } \quad \boldsymbol {a} \in_ {m} \mathrm{W} _ {n} (\mathrm{A}) \quad \text { and } \quad \boldsymbol {b} \in_ {n} \mathrm{W} _ {m - 1} (\mathrm{A})
$$

以及

$$
\langle \mathbf {R} \boldsymbol {a}, \boldsymbol {b} \rangle = \langle \boldsymbol {a}, \mathbf {I} \boldsymbol {b} \rangle \quad \text { for } \quad \boldsymbol {a} \in_ {m} \mathrm{W} _ {n} (\mathrm{A}) \quad \text { and } \quad \boldsymbol {b} \in_ {n - 1} \mathrm{W} _ {m} (\mathrm{A}).
$$

## 解答

**a)** 记 $K_{m,n}=\ker(F^m:W_n(A)\to W_n(A))$。在特征 $p$，$F$ 逐坐标取幂，故 $V$ 和 $R$ 保该核，$F$ 把 $K_{m,n}$ 送到 $K_{m-1,n}$。图的左竖箭头是乘 $p$ 并把值域限制为 $K_{m-1,n}$，因为 $F^{m-1}p=VF^m$。右行路径 $RFV$ 等于乘 $p$：先把 $V$ 作用到长一阶，再逐坐标取幂并截断，就是 $VF=p$ 在原长上的坐标式。故交换。

**b)** 零补齐的 $a,b$ 分别属于无限 Witt 环中的 $\ker F^m,\ker F^n$。其坐标是有限多个幂零元。利用 $\omega_A=\varepsilon_{\mathbf Q}$ 在 $p$ 幂支撑提升上的作用（习题 40(c)），每个 $V_{p^i}\tau(c)$ 的像是 $\sum_{(q,p)=1}\mu(q)q^{-1}V_{p^iq}\tau(c^q)$。若 $c$ 幂零，仅有限项非零；$q^{-1}$ 也保持 $\widehat U(A)$，因为它是乘 $q$ 的环单位逆而 $\widehat U(A)$ 为理想。因此两个像均在 $\widehat U(A)$ 中，$E$ 的乘积是多项式，模幂零理想为 $1$，所以在 $1$ 处的值属于 $A^\times$。

若对 $a$ 的 Witt 提升改动一个 $V^n x$，乘 $\widetilde b$ 的改变量为 $V^n(xF^n\widetilde b)=0$。对 $b$ 的提升同样，改动 $V^my$ 被 $\widetilde a$ 杀掉。因而在核中先做加法再零填，与先零填再做加法的两种次序所得乘积一致（差正是这种改动）。加法经 $E$ 变为普通乘法，故在两个变量都得到 $\mathbf Z$-双线性。

**c)** 习题 40 的谱分解在 $\omega_A(W(A))$ 上与 $F_p,V_p$ 相容（在鬼坐标比较 $p$ 幂投影即可，再泛化特化）。$F,V$ 与零补齐相容，且投影公式 $xV(y)=V(F(x)y)$ 把 V 从一个乘子移到整个乘积。由于 $E(V_pz)(T)=E(z)(-(-T)^p)$，在 $T=1$ 处取值不变（$p$ 奇时自明，$p=2$ 时 $-1=1$ 于 $A$）。故第一条伴随式。第二条中，把 $\widetilde{Ra}$ 与 $\widetilde a$ 相减只在 $V^{n-1}W(A)$ 中，而 $\widetilde b$ 被 $F^{n-1}$ 杀掉，故乘积不变；$I$ 只改变核条件、不改变坐标，即得第二式。

---
