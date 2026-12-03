## 题面

设 $A$ 是环，$e$ 是 $A$ 中的一个幂等元。

a) 设 $\mathfrak{a}_1$ 是环 $e\mathrm{A}e$ 的一个左理想，$\mathfrak{a}$ 是 A 的由 $\mathfrak{a}_1$ 生成的左理想。我们有 $\mathfrak{a}_1 = e\mathfrak{a}e = \mathfrak{a} \cap e\mathrm{A}e$ 。

b) 对 A 的每个左理想 a，有 $a \cap eAe \subset eae$ ；给出一个使这是严格包含的例子（取 A 为矩阵环）。

c) 对 A 的每个双边理想 a，有 $a \cap eAe = eae$ 。

d) 若环 A 是左阿廷的（相应地，左诺特的），则环 eAe 与 $(1-e)\mathrm{A}(1-e)$ 亦然。

e) 给出一个例子，其中 eAe 与 $(1-e)\mathrm{A}(1-e)$ 都是交换域，而 A 容许双边理想的无穷严格递增序列与无穷严格递降序列。（取一个交换域 K 上的无限维向量空间 V，给加法群 $A=K\times V\times K$ 赋予由 $(\lambda,x,\mu)(\lambda',x',\mu')=(\lambda\lambda',\lambda x'+\mu'x,\mu\mu')$ 定义的环结构，并令 $e=(1,0,0)$ 。）

## 解答

**a)** 对 $u\in\mathfrak a_1$、$a\in A$，有 $e(au)e=(eae)u\in\mathfrak a_1$，所以 $e\mathfrak a e\subset\mathfrak a_1$，反向包含显然。$\mathfrak a_1\subset\mathfrak a\cap eAe$，而该交的每个 $v$ 都满足 $eve=v$，故三者相同。

**b)** 包含由 $eve=v$ 得到。取 $A=M_2(k)$、$e=E_{11}$、$\mathfrak a=A(E_{11}+E_{12})$。$\mathfrak a$ 由两列相等的矩阵组成，其与 $eAe$ 的交为零，但 $E_{11}\in e\mathfrak a e$。

**c)** 若 $\mathfrak a$ 双边，则 $e\mathfrak a e\subset\mathfrak a\cap eAe$，与 b) 合得等式。

**d)** 由 a)，左理想扩张 $\mathfrak a_1\mapsto A\mathfrak a_1$ 严格保持包含，故角环的左理想链条件继承自 $A$。用 $1-e$ 代替 $e$ 得另一角环。

**e)** 题给乘法的单位为 $(1,0,1)$，两个角环各同构于 $K$。对任意 $K$-子空间 $W\subset V$，$0\times W\times0$ 是双边理想，因为左右乘分别以第一个、第三个标量作用。取基中可数多项的有限前段和无限尾段的张成空间，分别得到无限严格上升和下降的链。

---
