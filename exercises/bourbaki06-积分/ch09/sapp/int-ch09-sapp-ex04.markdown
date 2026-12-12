## 题面

设 I 是一个集合，$l^2(\mathbf{I})$ 是由实数族 $\mathbf{x} = (x_i)_{i \in \mathbf{I}}$（满足 $\sum_{i \in \mathbf{I}} x_i^2$ 有限）组成的向量空间。设 $(\lambda_i)_{i \in \mathbf{I}}$ 是一个可和的正数族。对每个 $\mathbf{x}$（在 $l^2(\mathbf{I})$ 中），置 $Q(\mathbf{x}) = \sum_{i \in \mathbf{I}} \lambda_i x_i^2$ 与 $H(\mathbf{x}) = \sum_{i \in \mathbf{I}} x_i^2$。证明 $\operatorname{Tr}(Q / H) = \sum_{i \in \mathbf{I}} \lambda_i$。（利用 Exer. 2 a)。

## 解答

$0\le Q(x)\le(\sup_i\lambda_i)H(x)$，所以 $Q$ 是连续正二次型。对 $\ell^2(I)$ 的坐标标准正交基 $(e_i)_{i\in I}$，$Q(e_i)=\lambda_i$。习题 2 a) 的迹与基求和等式于是给
\[
\operatorname{Tr}(Q/H)=\sum_{i\in I}Q(e_i)=\sum_{i\in I}\lambda_i .
\]

---
