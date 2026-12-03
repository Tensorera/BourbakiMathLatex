## 题面

设 A 是一个左阿廷环，并设 M 与 N 是 A-模 $A_{s}^{n}$ 中两个互补的子模。若 M 是自由 A-模，则 N 是自由 A-模。

## 解答

左阿廷环的左正则模有限长度，所以 $A^n$、$M$、$N$ 都有有限长度。若 $A\ne0$，自由的 $M$ 必有有限秩 $r\le n$，因为 $\ell(M)=r\ell(A)\le n\ell(A)$；零环情形结论显然。现在
$$
A^r\oplus N\simeq A^n\simeq A^r\oplus A^{n-r}.
$$
有限长度模的 Krull–Schmidt 定理说明不可分解因子的重数唯一，消去两侧 $A^r$ 的因子得 $N\simeq A^{n-r}$。

---
