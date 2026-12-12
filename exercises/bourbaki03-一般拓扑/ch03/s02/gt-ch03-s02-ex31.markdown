## 题面

¶ 设 G 是一个连通拓扑群，H 是 G 的一个子群，U 是 G 的一个开子集，使得 H = UH。设 $V = H \cap (U^{-1}U)$ ；试证 $H = V^{\infty}$ [试证：若 $A = H \cap C(V^{\infty})$，则集合 $U.V^{\infty}$ 与 $U.A$ 不相交]。

## 解答

实际可在覆盖假设 $G=UH$ 下证明结论。若按题面 $H=UH$，则 $U$ 非空且 $U\subset H$，所以 $H$ 含内点，因而开闭；由 $G$ 连通得 $H=G$，也就满足这一覆盖假设。

记 $K=\langle V\rangle=V^\infty$（$V$ 对称），$A=H\setminus K$。若 $uk=u'a$，其中 $u,u'\in U,k\in K,a\in A$，则 $u'^{-1}u=ak^{-1}$ 属于 $H\cap U^{-1}U=V\subset K$，于是 $a\in K$，矛盾。因此开集 $UK$ 与 $UA$ 不相交。其并为 $UH=G$，且 $UK$ 非空。由连通性 $UA$ 为空，从 $U$ 非空知 $A$ 为空，于是 $H=K$。

---
