## 题面

设 I 为 A 的左理想组成的集合。证明 $\mathrm{dh}(\mathbf{A}) = \sup \mathrm{dp}_{\mathbf{A}}(\mathbf{A}/\mathfrak{a})$ 。

## 解答

对任意非负整数 $n$，$\operatorname{dh}(A)\le n$ 当且仅当所有 $X,Y$ 满足 $\operatorname{Ext}^{n+1}_A(X,Y)=0$，也即每个 $Y$ 的内射维数至多 $n$。由习题 4，这等价于对所有左理想 $L$ 与所有 $Y$ 有 $\operatorname{Ext}^{n+1}_A(A/L,Y)=0$。用投射维数判据再次改写，得到每个 $\operatorname{dp}_A(A/L)\le n$，故两个上确界相等。

---
