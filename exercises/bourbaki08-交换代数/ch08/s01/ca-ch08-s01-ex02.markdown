## 题面

**第 2 题**

令 A 为环，Specmax(A) 为 A 的极大理想集合。Specmax(A) 在 Spec(A) 中非常稠密的充要条件是 A 为 Jacobson 环（V, § 3, 第 4 号）。此时有 dim Specmax(A) = dim(A)。

## 解答

对任意理想 $I$，$V(I)\cap\operatorname{Specmax}(A)$ 在 $\operatorname{Spec}(A)$ 中的闭包为
\[
V\!\left(\bigcap_{\mathfrak m\supset I,\ \mathfrak m\ {\rm maximal}}\mathfrak m\right).
\]
因此非常稠密等价于每个 $\sqrt I$ 等于包含 $I$ 的所有极大理想的交。这正是 Jacobson 环条件：对 $I$ 为素理想必要，而一般情形由 $\sqrt I$ 为包含它的素理想之交得到。等维数结论即第 1 题 c)。

---
