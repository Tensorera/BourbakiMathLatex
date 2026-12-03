## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 与 F 为希尔伯特空间。设 u 为从 E 到 F 的一个稠定闭部分算子。设 $\lambda \in C^{*}$ 属于 E 上自伴算子 $u^{*} \circ u$ 的预解集（参见 IV 第 241 页命题 12）。

**a)** 从 F 到 F 的部分算子 $u \circ u^{*}$ 是自伴的。

**b)** 对每个向量 $x \in \mathrm{dom}(u^{*})$ ，向量

$$
y = (1 _ {\mathrm{F}} + u \circ \mathrm{R} (u ^ {*} \circ u, \lambda) \circ u ^ {*}) x
$$

属于 dom $(u\circ u^{*})$ ，且公式

$$
(u \circ u ^ {*} - \lambda 1 _ {\mathrm{F}}) y = x
$$

成立。

**c)** 部分算子 $u \circ \mathrm{R}(u^* \circ u, \lambda) \circ u^*$ 稠定，且在其定义域上是连续的。

$d)$ 部分算子 $u \circ u^{*} - \lambda 1_{\mathrm{F}}$ 是满射的。

**e)** 我们有 $\lambda \notin \operatorname{Sp}(u \circ u^{*})$ 。

**f)** 我们有恒等式

$$
\lambda \mathrm{R} (u \circ u ^ {*}, \lambda) - u \circ \mathrm{R} (u ^ {*} \circ u, \lambda) \circ u ^ {*} = 1 _ {\mathrm{F}}
$$

在 $\mathcal{L}(\mathrm{F})$ 中成立（其中 $u\circ \mathrm{R}(u^{*}\circ u,\lambda)\circ u^{*}$ 按记号滥用表示 F 的与此部分算子在其定义域上相重合的那个自同态，参见问题 $c$ ））。

**g)** 我们有关系式

$$
u ^ {*} \circ \mathrm{R} (u \circ u ^ {*}, \lambda) \subset \mathrm{R} (u ^ {*} \circ u, \lambda) \circ u ^ {*}.
$$

**h)** 部分算子 u 通过过渡到子空间，诱导出从 $\operatorname{Ker}(u^{*} \circ u - \lambda1_{\mathrm{E}})$ 到 $\operatorname{Ker}(u \circ u^{*} - \lambda1_{\mathrm{F}})$ 的一个同构。

## 解答

记 $A=u^*u$、$B=uu^*$，并用本书约定 $R(A,\lambda)=(\lambda-A)^{-1}$。题面 b) 少了因子 $-\lambda^{-1}$，g) 的包含方向也应倒过来。以下推导给出这两处修正并证明其余各问。

**a)** $u^*$ 稠定闭且 $u^{**}=u$，对 $u^*$ 应用稠定闭算子的平方自伴定理，知 $B$ 是正自伴算子。

**b)** 写 $R_A=R(A,\lambda)$。给 $x\in\operatorname{dom}u^*$，令
$$
y=-\lambda^{-1}(x+uR_Au^*x).
$$
因 $R_A$ 的像包含于 $\operatorname{dom}A$，$uR_Au^*x\in\operatorname{dom}u^*$，且
$$
u^*y=-\lambda^{-1}(1+AR_A)u^*x=-R_Au^*x\in\operatorname{dom}u.
$$
故 $y\in\operatorname{dom}B$，且 $(B-\lambda)y=-uR_Au^*x+x+uR_Au^*x=x$。采用题面未乘因子的向量则右端为 $-\lambda x$。例如 $u=0,\lambda=1$ 已反驳未修正的公式。

**c)** 设 $u=JA^{1/2}$ 为极分解，$u^*=A^{1/2}J^*$。在 $\operatorname{dom}u^*$ 上，$uR_Au^*=J(AR_A)J^*$。右端因 $AR_A=\lambda R_A-1$ 有界，左端定义域为稠密的 $\operatorname{dom}u^*$，故有唯一有界延拓 $C$。

**d)** 对任意 $x\in F$，取 $x_n\to x$ 于 $\operatorname{dom}u^*$，令 $y_n=-\lambda^{-1}(1+C)x_n$，则 $y_n$ 收敛且 $(B-\lambda)y_n=x_n$。由 $B-\lambda$ 闭，其像包含 $x$，故满射。

**e)** 若 $By=\lambda y$，则 $u^*y\in\operatorname{dom}A$ 且 $Au^*y=\lambda u^*y$，由假设得 $u^*y=0$。因 $\lambda\ne0$，$y=0$。结合 d) 及闭图定理，得 $\lambda$ 属于 $B$ 的预解集。

**f)** b) 的逆算子及 c) 的延拓给出 $\lambda R(B,\lambda)-C=1_F$。

**g)** b) 已给出 $u^*R(B,\lambda)x=R_Au^*x$ 对每个 $x\in\operatorname{dom}u^*$ 成立。因此
$$
R(A,\lambda)u^*\ \subset\ u^*R(B,\lambda).
$$
右端定义在整个 $F$，因为 $R(B,\lambda)$ 取值于 $\operatorname{dom}B\subset\operatorname{dom}u^*$。例如取 $\ell^2$ 上 $ue_n=ne_n$、$\lambda=-1$，$\operatorname{dom}u^*$ 是真子空间，故原包含方向一般不成立。

**h)** 实际上只需 $\lambda\ne0$。若 $Ax=\lambda x$，则 $ux\in\operatorname{dom}B$ 且 $B(ux)=u(Ax)=\lambda ux$。若 $By=\lambda y$，同理 $u^*y$ 属于 $A$ 的相应特征空间。两个映射互为逆，只需将反向的 $u^*$ 乘以 $\lambda^{-1}$。

---
