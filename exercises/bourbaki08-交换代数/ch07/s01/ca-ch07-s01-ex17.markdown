## 题面

**第 17 题**

设 $\mathbf{A} = \bigoplus_{n\in \mathbf{Z}}\mathbf{A}_n$ 为分次 Krull 整环，且 $p\in \mathbf{A}_1$ 满足 $\mathbf{A}p$ 是素理想且 $\neq 0$ 。

**(a)** 若 B 是第三章 § 1 习题 1 (a) 中定义的环 $\mathbf{A}_{(p)}$，证明 B 是 Krull 整环，且群 C(A) 与 C(B) 典范同构。（先证明 C(B) 同构于 C(B[p,p $^{-1}$ ])，并注意到 B[p,p $^{-1}$ ] = A[p $^{-1}$ ]。）

**(b)** 在习题 15 (b) 的假设下，证明群 $\mathbf{C}(\mathbf{A})$ 与 $\mathbf{C}(\mathbf{A}[\mathbf{X},\mathbf{Y}] / (a\mathbf{X} + b\mathbf{Y}))$ 同构。

## 解答

**(a)** 按定义 $B=(A[p^{-1}])_0$。由于 $p$ 为一次齐次单位，$A[p^{-1}]$ 的任一次数分量都可乘以 $p$ 的相应幂化为零次，且各次数独立，故
$$
A[p^{-1}]=B[p,p^{-1}]\simeq B[T,T^{-1}].
$$
特别地 $B=A[p^{-1}]\cap\operatorname{Frac}B$，所以 $B$ 是 Krull 环（Krull 环与其分式域的子域取交仍为 Krull 环）。Krull 多项式环类群定理给出 $C(B)\simeq C(B[T])$，倒置主素元 $T$ 后类群不变，从而 $C(B)\simeq C(A[p^{-1}])$。而 $A$ 中倒置 $p$ 只删去一个主素除子，故 $C(A)\simeq C(A[p^{-1}])$。这些标准同态给出所需典则同构。

**(b)** 如习题 15 (b) 的解答所示，原题的 Krull 条件本身不足以保证 $B=A[b/a]$ 是 Krull 环。补上其中的分离条件（例如 $A$ Noether），令 $D=A[X,Y]/(aX+bY)$。因为 $aA$ 素且 $b\notin aA$，在 $A[Y]$ 中 $a$ 为素元且不整除 $bY$，故习题 15 (a) 表明 $D$ 为整环。它按总次数分次，$Y$ 的像为一次元，且
$D/(Y)\simeq(A/(a))[X]$ 为整环，所以 $(Y)$ 素。倒置 $Y$ 后有
$$
D[Y^{-1}]=B[Y,Y^{-1}].
$$
右边是 Krull 环。因为 $D$ 正次数分次，其非零元素的最低次数有限，不能被 $Y$ 的所有幂整除。故 $D_{(Y)}$ 为离散赋值环，结合习题 13 (a) 的交表示，$D$ 为 Krull 环。现在对 $D,Y$ 用 (a)，再由习题 15 (b) 的修正版，得到 $C(D)\simeq C(B)\simeq C(A)$。

在不加分离条件时，习题 15 (b) 的树形多项式环反例同样否定本题：若对应的 $D$ 是 Krull 环，则其局部化 $B[Y,Y^{-1}]$ 也是 Krull 环，再与 $\operatorname{Frac}B$ 取交，会使 $B$ 成为 Krull 环，矛盾。

---
