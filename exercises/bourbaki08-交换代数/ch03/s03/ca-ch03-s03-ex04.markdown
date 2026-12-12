## 题面

**第 4 题** ¶

设 A 为半局部环，r 为其 Jacobson 根。A 为 Noether 环的充要条件是 A 的每个理想关于 r-进拓扑都是闭的，且 A 的每个极大理想都是有限生成的。（若这些条件成立，先使用第 2 节，第 13 节，命题 19 的推论以及第 10 节，定理 1 的推论 5，证明 A 的 Hausdorff 完备化 $\hat{A}$ 是 Noether 环。然后注意到 r-进拓扑在 A 上是 Hausdorff 的，且 A 的理想集到 $\hat{A}$ 的理想集存在一个保序单射。）

## 解答

若 $A$ Noether，则极大理想有限生成，且 $\mathfrak r\subseteq\operatorname{Jac}(A)$ 使每个 $A/I$ 的 $\mathfrak r$-进拓扑由 Krull 交定理分离，故各 $I$ 闭。

反之，半局部性给出 $\mathfrak r$ 为有限个极大理想的乘积，所以由假设有限生成。$A/\mathfrak r$ 为有限个域的积，故 $\operatorname{gr}_{\mathfrak r}A$ 是 Noether 基环上的有限生成代数。完备化有相同的伴随分次，由 §2 命题 12 的推论 $\hat A$ Noether。零理想闭，故 $A$ 分离并嵌入 $\hat A$。若 $x\in I\hat A\cap A$，逐级模 $\mathfrak r^n$，完备化的离散商等同于 $A/\mathfrak r^n$，得 $x\in I+\mathfrak r^n$ 对所有 $n$ 成立。闭性令 $x\in I$。所以扩张理想为保序单射，$\hat A$ 的升链条件传回 $A$。

---
