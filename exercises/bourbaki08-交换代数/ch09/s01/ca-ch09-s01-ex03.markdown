## 题面

**第 3 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

**a)** 存在唯一的多项式序列 $(\mathbf{R}_n)_{n\in \mathbb{N}}$（各项属于 $\mathbf{Z}[\mathrm{X},\mathrm{Y}]$），使得对每个整数 $n\geqslant 0$，有

$$
\mathrm{X} ^ {p ^ {n}} + \mathrm{Y} ^ {p ^ {n}} = \sum_ {i = 0} ^ {n} p ^ {i} \mathrm{R} _ {i} (\mathrm{X}, \mathrm{Y}) ^ {p ^ {n - i}}.
$$

**b)** 若 $p$ 为奇数，则对一切 $n \in \mathbf{N}$，有

$$
\mathrm{R} _ {n} (\mathrm{X}, - \mathrm{X}) = 0.
$$

若 $p = 2$，则有

$$
\mathrm{R} _ {1} (\mathrm{X}, \mathrm{Y}) = - \mathrm{XY}
$$

且有

$$
\mathrm{R} _ {n} (\mathrm{X}, \mathrm{X}) \equiv 0 \bmod . 2 \quad \text { for } \quad n \geqslant 2.
$$

## 解答

**a)** 习题 2 中取 $R=X+Y$，把 $X_0,Y_0$ 代成 $X,Y$，其余坐标代零，就是所求序列。等式逐次含项 $p^nR_n$，故唯一。

**b)** 若 $p$ 为奇数，代入 $Y=-X$ 后所有左端均为零，递推给所有坐标为零。若 $p=2$，从 $R_0=X+Y$ 得 $R_1=(X^2+Y^2-(X+Y)^2)/2=-XY$。再置 $Y=X$，令 $R_i(X,X)=r_i X^{2^i}$，则 $r_0=2,r_1=-1$，且对 $n\ge2$ 有
$$
2=2^{2^n}+2(-1)^{2^{n-1}}+\sum_{i=2}^n2^i r_i^{2^{n-i}}.
$$
若 $r_i$ 在 $2\le i<n$ 为偶数，则对应的项被 $2^{n+1}$ 整除，因为 $i+2^{n-i}\ge n+1$；首项也被它整除。第二项等于左端，遂得 $2^n r_n\equiv0\bmod 2^{n+1}$，归纳完成。

---
