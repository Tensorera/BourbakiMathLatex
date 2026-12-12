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

以下按《一般拓扑》第 III 章 §3 的定义区分两种一致结构：$(s,st)$ 中 $t\to e$ 是左一致结构，$(s,ts)$ 中 $t\to e$ 是右一致结构。原题 (a)、(d) 的名称互换，(b) 的双侧结论在非幺模群上还需额外假设。

**(a)** 任意集合 $M,N$ 的外测度差的绝对值至多 $d(M,N)$（当外测度有限）。又
\[
d(sA\cap B,stA\cap B)\le \mu^*(s(A\triangle tA))
=\mu^*(A\triangle tA).
\]
若 $A=K$ 紧，取有限测度的开集 $O\supset K$ 使 $\mu(O\setminus K)$ 任意小。由紧性，$t$ 足够靠近 $e$ 时 $tK\subset O$；两紧集等测度，故 $\mu(K\triangle tK)\le2\mu(O\setminus K)$。若 $A$ 可积，从内用紧集 $K$ 逼近，再由左不变性及对称差的三角不等式得到 $\mu(A\triangle tA)\le2\mu(A\setminus K)+\mu(K\triangle tK)\to0$。这给左一致连续性。

若 $\mu^*(A)<\infty$，由外正则性取递降可积包集 $A_n\supset A$，使 $\mu(A_n)\to\mu^*(A)$。令 $A_0'=\bigcap_n A_n$，它可积且 $\mu(A_0')=\mu^*(A)$。对任一可测 $M$，外测度在 $M$ 及其补上可拆分，所以
\[
\mu^*(A\cap M)=\mu(A_0'\cap M).
\]
确实，两部分分别不超过 $A_0'$ 的相应测度，而两边的总和相等，因此各自相等。左移后取 $M=B$，得到 $\mu^*(sA\cap B)=\mu(sA_0'\cap B)=\inf_n\mu(sA_n\cap B)$。并且后两式的逼近误差一致受 $\mu(A_n\setminus A_0')$ 控制。于是用可积包集或直接用其交，得到左一致连续性。

**(b)** $A^{-1}$ 可积使 $A$ 可测，因反演把左 Haar 测度送到与它等价的右 Haar 测度。可将 $B$ 换为如上有限测度可测包集 $B_0\supset B$，$\mu(B_0)=\mu^*(B)$，因为 $sA$ 可测而包集保持与可测集相交的外测度。用左不变性，
\[
f(s)=\mu^*(A\cap s^{-1}B).
\]
将 (a) 的 $\beta$ 情形用于移位 $s^{-1}B$，再用反演交换左右一致结构，得到 $f$ 右一致连续。另外，由 $y\in sA$ 等价于 $s\in yA^{-1}$，Tonelli 定理给
\[
\int_G f(s)\,d\mu(s)
=\int_{B_0}\int_G 1_{yA^{-1}}(s)\,d\mu(s)\,d\mu(y)
=\mu(A^{-1})\mu^*(B).
\]
可测性也可由乘积坐标变换 $(y,u)\mapsto(y,yu)$ 看出，它保持左 Haar 的乘积测度。若 $A$ 本身也可积，(a) 给出另一侧，故例如幺模情形两侧均成立。

原假设单独不能推出左一致连续。取正仿射群 $(b,a)(d,c)=(b+ad,ac)$（$a,c>0$），其左 Haar 测度为 $a^{-2}\,db\,da$，模函数为 $\Delta(b,a)=a^{-1}$。取 $B=\{(b,a):|b|\le1,\ 1\le a\le2\}$、$L_n=4^n$、$s_n=(0,L_n)$、$t_n=(L_n^{-1/2},1)$，并置
\[
A^{-1}=\bigcup_{n\ge1} B^{-1}s_n.
\]
它可积，因为各集测度为 $L_n^{-1}\mu(B^{-1})$，总和有限。$f(s_n)=\mu(B)$。若 $y\in s_nt_n A\cap B$，则 $y^{-1}s_nt_n\in B^{-1}s_j$，比较伸缩坐标可知 $L_n/[1,2]$ 与 $L_j/[1,2]$ 相交，故 $j=n$。于是对某 $v\in B$ 有 $y=v s_nt_ns_n^{-1}=v(\sqrt{L_n},1)$。充分大的 $n$ 时其平移坐标超出 $[-1,1]$，矛盾。因此 $f(s_nt_n)=0$，而 $t_n\to e$，证毕。

**(c)** 在任一情形下，只要两集都局部非零测，其中的可测一集就有紧子集 $K$ 测度严格正；另一集有与某紧集的交 $D$，外测度严格正且有限。对 $s\mapsto\mu^*(sK^{-1}\cap D)$ 用 (b)，其积分为 $\mu(K)\mu^*(D)>0$ 且函数连续，所以正值集是非空开集，包含于 $DK$。同理以 $K^{-1},D^{-1}$ 代替两集后反演，得到 $KD$ 也含非空开集。反演保持局部非零测。这样推出 $AB$ 与 $BA$ 都有内点。在通常可数于无穷远处的群上，非零测与局部非零测等价。

若把原题“非零测”仅理解为全局外测度正，不排除局部零测集，则字面说法一般不成立。取 $G=\mathbf R\times D_0$，其中 $D_0$ 是不可数离散群。$B=\{0\}\times D_0$ 局部零测，但任何包含它的开集在不可数多个分支上有正测度，因此 $\mu^*(B)=+\infty$。取 $A=K_0\times\{e\}$，$K_0$ 为实直线上正测度、无内点的紧集。则 $A$ 可积且测度正，而 $AB=BA=K_0\times D_0$ 无内点。

**(d)** 在原定义下，紧 $A$ 已由 (a) 证明左一致连续，所以字面的反例不存在。右一致连续的反例可如下构造。取 $\mathrm{SL}_2(\mathbf R)$ 中含单位元邻域的紧集 $A$，以算子范数取 $C\ge1$ 使 $a,a^{-1}$（$a\in A$）的范数均 $\le C$。令
\[
s_n=\operatorname{diag}(L_n^{-1},L_n),\qquad
t_n=\begin{pmatrix}1&L_n^{-1}\\0&1\end{pmatrix},
\]
其中 $L_n$ 足够大且相邻比率大于 $4C^2$。则 $t_n\to e$，$s_n^{-1}t_ns_n$ 的右上条目是 $L_n$，故可使其不在紧集 $AA^{-1}$。于是 $t_ns_nA\cap s_n A=\varnothing$。$s_nA$ 与 $t_ns_nA$ 的所有点的范数均在 $[L_n/(2C),2CL_n]$，所以不同指标也不交。令 $B=\bigcup_n s_nA$，这是可测集，且 $f(s_n)=\mu(A)>0$、$f(t_ns_n)=0$。这否定右一致连续性。

**(e)** 在实加法群中，取 $A=B$ 为 $[0,1]$ 内按有理数差等价关系的一个代表集。$A$ 的有理平移覆盖 $[0,1]$，故其外测度正。取有界区间内任意多互异有理数，其相应平移两两不交且同在一有界区间内，所以若 $A$ 可测则它必零测，矛盾。于是 $A,B$ 不可测且外测度有限。对非零有理数 $s$ 有 $(s+A)\cap A=\varnothing$，而 $s=0$ 时外测度为 $\mu^*(A)>0$，故函数在零不连续。

---
