## 题面

一个具有最小元素 $\alpha$ 的格E被称为相对有补的，如果对于每一对元素 $x, y$ （满足 $x \leqslant y$ ），存在一个元素 $x'$ 使得 $\sup (x, x') = y$ 并且 $\inf (x, x') = \alpha$ 。这样的元素 $x'$ 称为 $x$ 关于 $y$ 的相对补。

（a）证明：维数 ≥ 2 的向量空间的子空间集合 E，按包含关系排序，是一个相对有补格；但如果 x, y 是 E 中满足 x ≤ y 的两个元素，则一般而言，x 关于 y 存在多个不同的相对补。

(b) 若E是分配的且相对有补的，证明若 $x \leqslant y$ 在E中，x关于y存在唯一的相对补。若E是分配的且相对有补的，并且此外它还有最大元 $\omega$ ，则称E为布尔格。对于每一个 $x \in E$ ，让 $x^{*}$ 为 x 关于 $\omega$ 的补。则映射 $x \to x^{*}$ 是从 E 到通过赋予 E 相反序关系所得的序集上的一个同构，并且我们有 $(x^{*})^{*} = x$ 。若 A 是任意集合，则 A 的所有子集所成的集合 $\mathfrak{P}(A)$ （按包含关系排序）是一个布尔格。

(c) 若E是完全布尔格（习题11），证明对 E 的元素的每个族 $(x_{\lambda})$ 以及每个 $y \in E$ ，我们拥有

$$
\inf (y, \sup _ {\lambda} (x _ {\lambda})) = \sup _ {\lambda} (\inf (y, x _ {\lambda})).
$$

（化简为 $y = \alpha$ 的情形，并利用以下事实：如果 $\inf (z, x_{\lambda}) = \alpha$ （对每一个索引 $\lambda$ ），那么 $z^{*} \geqslant x_{\lambda}$ （对于每一个 $\lambda$ ）。

## 解答

**(a)** 向量子空间格的交、并是交集与子空间和，最小元是零空间。若 $U\subseteq V$，延长 $U$ 的基为 $V$ 的基，新增基向量张成的子空间就是相对补。若 $V$ 含有独立向量 $e_1,e_2$，取 $U=\langle e_1\rangle$，考察它在 $\langle e_1,e_2\rangle$ 中的相对补，$\langle e_2\rangle$ 与 $\langle e_1+e_2\rangle$ 都可，且不同。

**(b)** 若 $a,b$ 都是 $x$ 关于 $y$ 的补，则 $a,b\le y$。由分配律
$$
a=a\wedge y=a\wedge(x\vee b)=(a\wedge x)\vee(a\wedge b)=a\wedge b.
$$
交换 $a,b$ 给出相等。故补唯一。由于补的定义对称，$(x^*)^*=x$。若 $x\le y$，则 $y^*\wedge x=0$，而任一满足 $u\wedge x=0$ 的 $u$ 有 $u=u\wedge(x\vee x^*)=u\wedge x^*$，故 $u\le x^*$。取 $u=y^*$ 知取补反序，再用对合便得与对偶序的同构。幂集以交、并为格运算，分配律成立，$X\subseteq Y$ 的相对补是 $Y\setminus X$，最大元是 $A$，所以为 Boolean 格。

**(c)** 对任意 $x,z$，有
$$
y\wedge x\le z\quad\Longleftrightarrow\quad x\le y^*\vee z.
$$
正向由 $x=(x\wedge y)\vee(x\wedge y^*)$，反向由分配律。令 $s=\bigvee_\lambda x_\lambda$；若 $z$ 是各 $y\wedge x_\lambda$ 的共同上界，右侧判据说明 $y^*\vee z$ 是各 $x_\lambda$ 的共同上界，故 $y\wedge s\le z$。而 $y\wedge s$ 显然是各项的上界，故就是右侧所求上确界，亦含空族。

---
