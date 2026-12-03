## 题面

沿用练习 6 的记号，证明

$$
\sum a _ {\lambda_ {1} \lambda_ {2} \dots \lambda_ {n}} = - 1 + k \sum_ {j = 0} ^ {k / (n + 1)} \frac {(- 1) ^ {j}}{k - j n} \binom {k - j n} {j} 2 ^ {k - j (n + 1)}.
$$

## 解答

将上一题的 $u_j$ 全置为 $1$，则所求是 $k[T^k](-\log S(T))$，其中

$$
S(T)=1-T-\cdots-T^n=\frac{1-2T+T^{n+1}}{1-T}.
$$

由 $\log(1-T)$ 的贡献得到 $-1$。其余来自

$$
-\log(1-2T+T^{n+1})=\sum_{r\ge1}\frac{(2T-T^{n+1})^r}{r}.
$$

若从 $r$ 个因子中取 $j$ 个高次项，总次数为 $r+nj$，等于 $k$ 时 $r=k-nj$；条件 $j\le r$ 等价于 $j\le\lfloor k/(n+1)\rfloor$。该项系数为 $(-1)^j\binom rj 2^{r-j}/r$。再乘 $k$，与前面的 $-1$ 相加即得所求。

---
