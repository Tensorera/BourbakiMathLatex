## 题面

**第 11 题**

设 $\rho: \mathbf{A} \to \mathbf{B}$ 为环同态，$^a\rho: \operatorname{Spec}(\mathbf{B}) \to \operatorname{Spec}(\mathbf{A})$ 为相应映射。

**a)** 证明对于每个 $\mathfrak{q} \in \operatorname{Spec}(\mathbf{A})$，$\operatorname{Spec}(\mathbf{B} \otimes_{\mathbf{A}} \kappa(\mathfrak{q}))$ 可与 $^a\rho^{-1}(\mathfrak{q})$ 识别。

**b)** 假设 B 为有限生成的 A-代数。证明 p 是其纤维 $^a\rho^{-1}(^a\rho(p))$ 中的孤立点，当且仅当 $\dim_p(B \otimes_A \kappa(^a\rho(p)))$ 为零。

**c)** 从习题 10 推出，在 $b$ 的假设下，$\operatorname{Spec}(\mathbf{B})$ 中在各自纤维内孤立的点集是 $\operatorname{Spec}(\mathbf{B})$ 的开子集。

## 解答

**a)** 基变换到 $\kappa(\mathfrak q)$ 等于先局部化 $A\setminus\mathfrak q$ 在 $B$ 中的像，再模 $\mathfrak q$ 的扩张。其素理想恰是收缩为 $\mathfrak q$ 的素理想，且 Zariski 拓扑等同该纤维的子空间拓扑。

**b)** 每个纤维是域上的有限型谱，Noether 且 Jacobson。点处维数（见习题 10 开头）为零，当且仅当经过它的所有不可约分支都是零维，于是点是闭的并且不落在其他分支上，去掉其余有限多个分支即见它孤立。反过来，孤立点的单点集是开，在 Jacobson 空间中便含一个闭点，故自身为闭点；任何经过它的不可约分支中它都是非空开且闭，因而就是该分支，维数为零。如果误读为 $\dim B_{\mathfrak p}$，仿射直线的泛点已是否定例。

**c)** 由 b)，集合是相对维数 $d$ 取零的点。$d$ 为非负整值且上半连续（习题 10），故 $\{d<1\}$ 是开集。

---
