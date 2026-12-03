## 题面

设 E、F 是域 K 上的两个向量空间， $u: E \rightarrow F$ 是一个线性映射。证明对于 F 的每个向量子空间 V，

$$
\dim (u ^ {- 1} (\mathbf {V})) = \dim (\mathbf {V} \cap \operatorname{Im} (u)) + \dim (\operatorname{Ker} (u)).
$$

## 解答

将 $u$ 限制到 $u^{-1}(V)$，其核是 $\ker u$，其像是 $V\cap\operatorname{Im}u$。在 $u^{-1}(V)$ 中为核取补空间，限制再到此补空间就是到该像的同构。直和的维数是基数和，故
$$
\dim u^{-1}(V)=\dim\ker u+\dim(V\cap\operatorname{Im}u).
$$

---
