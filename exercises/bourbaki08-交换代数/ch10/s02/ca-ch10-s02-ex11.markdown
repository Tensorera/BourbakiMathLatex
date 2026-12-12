## 题面

**第 11 题** ¶

设 B 为一个 Noether 整闭环，G 为 B 的一个有限自同构群，A 为 G 的不变量环。

**a)** 我们假设：对 $\mathrm{A}$ 的每个高为 1 的素理想 p 以及 B 的每个位于 p 之上的素理想 q，赋值 $v_{\mathfrak{q}}$ 相对于 $v_{\mathfrak{p}}$ 是非分歧的（VI, § 8, 第 1 节）。设 $i: C(A) \to C(B)$ 为除子类群上的典范同态（VII, § 1, 第 10 节）；证明 $i$ 的核同构于上同调群 $H^{1}(G,B^{*})$ （A, X, 第 111 页；设 L 为 B 的分式域；考虑 Z $^{(G)}$ -模的正合列

$$
0 \rightarrow \mathrm{B} ^ {*} \rightarrow \mathrm{L} ^ {*} \rightarrow \mathrm{D} (\mathrm{B}) \rightarrow \mathrm{C} (\mathrm{B}) \rightarrow 0,
$$

并注意 $\mathrm{H}^{0}(\mathrm{G},\mathrm{D}(\mathrm{B}))$ 等同于 $\mathrm{D}(\mathrm{A})$ ，且 $\mathrm{H}^{1}(\mathrm{G},\mathrm{L}^{*})$ 为零）。

**b)** 设 k 为一个特征为 2 的域；取 B 为环 $k[X_{1},\ldots,X_{4}]$ ，并取 G 为 k-代数 B 的由自同构 $\sigma$ （它满足 $\sigma(X_{i})=X_{i+1}$ （对 $1\leqslant i\leqslant3$ ）且 $\sigma(X_{4})=X_{1}$ ）所生成的自同构群。由 a) 推出 G 的不变量环 A 是唯一分解的。

**c)** 设 m 为 $\mathrm{A}$ 上理想 $(\mathrm{X}_1, \ldots, \mathrm{X}_4)$ 的迹；令 $s = \mathrm{X}_1 + \ldots + \mathrm{X}_4$ ，$t = (\mathrm{X}_1 + \mathrm{X}_3)(\mathrm{X}_2 + \mathrm{X}_4)$ ，$u = (\mathrm{X}_1 + \mathrm{X}_2)(\mathrm{X}_3 + \mathrm{X}_4)(\mathrm{X}_1 + \mathrm{X}_4)(\mathrm{X}_2 + \mathrm{X}_3)$ ，$v = \mathrm{X}_1\mathrm{X}_2\mathrm{X}_3\mathrm{X}_4$ 。证明序列 $(s, t, u, v)$ 对 $\mathrm{A}_{\mathfrak{m}}$ 是割的但不是完全割的。（设 $x = \mathrm{X}_1^2(\mathrm{X}_2 + \mathrm{X}_3) + \mathrm{X}_2^2(\mathrm{X}_3 + \mathrm{X}_4) + \mathrm{X}_3^2(\mathrm{X}_4 + \mathrm{X}_1) + \mathrm{X}_4^2(\mathrm{X}_1 + \mathrm{X}_2)$ ，$y = \mathrm{X}_1\mathrm{X}_3 + \mathrm{X}_2\mathrm{X}_4$ ，$w = \mathrm{X}_1\mathrm{X}_2\mathrm{X}_3 + \mathrm{X}_2\mathrm{X}_3\mathrm{X}_4 + \mathrm{X}_3\mathrm{X}_4\mathrm{X}_1 + \mathrm{X}_4\mathrm{X}_1\mathrm{X}_2$ ；证明我们有 $sw + y^2 = u$ ，且 $xy + tw$ 被 $s$ 整除，从而 $ux$ 属于理想 $(s, t)$ 。）

**d)** 证明 A 不是 Macaulay 环，且子 A-模 $A.1_{B}$ 不是 B 的直和项。

## 解答

**a)** 记 $K=L^G$。对 $0\to B^\times\to L^\times\to\operatorname{Prin}(B)\to0$ 用群上同调及 Hilbert 90，得
$$
H^1(G,B^\times)\simeq
\operatorname{Prin}(B)^G/\operatorname{div}_B(K^\times).
$$
维数一素点在缩回后分成 $G$-轨道，非分歧条件使每个轨道和正是 $A$ 中素点的拉回，故 $D(A)\simeq D(B)^G$。要使类在 $B$ 变零，恰须其拉回落在 $\operatorname{Prin}(B)^G$；$A$ 中主除子的拉回即 $\operatorname{div}_B(K^\times)$，故得到所称核。

**b)** 非恒等循环置换的固定空间至少有两个独立的坐标差方程，因为生成元是四循环，平方是两个换位。因此没有高度一素点有非平凡惯性群：惯性要求所有坐标与其像的差都落在同一素理想。故无分歧；$B$ 的除子类群平凡，且 $B^\times=k^\times$ 上作用平凡，$H^1(G,B^\times)=\operatorname{Hom}(C_4,k^\times)=0$，因为特征二的域无非平凡四次单位根。由 a) 得 $C(A)=0$，正规 Noether 整环 $A$ 因而唯一分解。

**c)** 在代数闭包上若 $s=t=0$，令 $a=X_1,b=X_2$，则 $X_3=a,X_4=b$。再令 $u=0$ 便有 $(a+b)^4=0$，得到全坐标相等；$v=0$ 使全为零。因此四式的根理想是齐次极大理想，在 $B$ 中如此，通过整扩张在 $A$ 中也如此；四元素构成参数组。

展开 $u$ 得 $sw+y^2$。模 $s$ 时写 $X_3=a+r,\ X_4=b+r$，则 $t=r^2,\ w=ry,\ x=r^3$，所以 $xy+tw=0$。商 $g=(xy+tw)/s$ 在 $B$ 中且 $G$-不变，故在 $A$ 中。于是
$ux=s(wx+yg)+tyw$ 属于 $(s,t)$。但 $x$ 不属于 $(s,t)$，因为它齐次三次，$A_1=ks$，所以任何该理想中的三次成分必被 $s$ 整除，而 $x\bmod s=r^3\ne0$。局部化后仍不属于：乘一个非零常数项的分母，最低三次分量仍是 $x$ 的非零常数倍。因此第三项 $u$ 在 $A_\mathfrak m/(s,t)$ 上杀掉非零 $x$，序列并不完全割。

**d)** a)–c) 显示 $A_\mathfrak m$ 参数组不正则，所以 $A$ 不 Macaulay。$B$ 有限于 $A$，因为其有限个坐标生成元都是整元。若存在题述收缩，按习题 10(a) 的有限扩张情形，正规多项式环 $B$ 的 Macaulay 性便会下降，矛盾。

---
