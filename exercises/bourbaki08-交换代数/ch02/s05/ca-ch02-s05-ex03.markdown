## 题面

**第 3 题**

设 A 是一个环，P 是一个有限生成投射 A-模。证明 A 同构于环的一个有限乘积 $\prod_{i\in I}A_{i}$ ，且 P 同构于一个乘积 $\prod_{i\in I}P_{i}$ ，其中 $P_{i}$ 是 $A_{i}$ 上的秩为 $n_{i}$ 的投射模，而诸 $n_{i}$ 互不相同（利用定理 1 及 $\operatorname{Spec}(A)$ 是拟紧的这一事实）。

## 解答

有限生成投射模在每一点的某个基本开邻域上为有限秩自由。因此函数 $\mathfrak p\mapsto\dim_{k(\mathfrak p)}(P\otimes k(\mathfrak p))$ 局部常值；由谱拟紧，只有有限个值。对每个实际出现的秩 $r$，其秩层 $U_r$ 开闭。对应得到两两正交且和为 $1$ 的幂等元 $e_r$，其中 $U_r=D(e_r)$。于是 $A\simeq\prod_r e_rA$、$P\simeq\prod_r e_rP$，每个 $e_rP$ 在 $e_r A$ 上有限投射且常秩 $r$。以秩值为指标正保证各秩互异。

---
