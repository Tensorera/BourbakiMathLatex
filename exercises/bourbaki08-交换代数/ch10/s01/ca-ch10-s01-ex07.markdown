## 题面

**第 7 题**

设 A 为局部环，M 为有限生成 A-模，F 为 $\operatorname{Spec}(A)$ 的一个闭子集。证明不等式 $\operatorname{prof}_{\mathbf{F}}(\mathbf{M}) \geqslant \operatorname{prof}(\mathbf{M}) - \dim(\mathbf{F})$ 。

## 解答

按第 5 段的定义，沿闭集的深度在 Noether 环上使用。对 $\mathfrak p\in F\cap\operatorname{Supp}M$，局部化深度不等式（第 7 段命题 13）给
$$
\operatorname{prof}_A(M)\le
\operatorname{prof}_{A_\mathfrak p}(M_\mathfrak p)+\dim(A/\mathfrak p).
$$
因 $V(\mathfrak p)\subset F$，最后一项至多 $\dim F$。对所有 $\mathfrak p$ 取下确界，并用第 5 段命题 8 表示沿闭集的深度，即得结论。若交为空，沿闭集深度为无穷。

---
