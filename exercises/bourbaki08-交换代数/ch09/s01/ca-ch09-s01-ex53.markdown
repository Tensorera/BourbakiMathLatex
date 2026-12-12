## 题面

**第 53 题**

设 $u = 1 + \mathrm{T} + \sum_{n=2}^{\infty} a_n \mathrm{T}^n$ 是 $\Lambda(\mathbf{Z})$ 的一个元素。存在唯一的群同态 $\lambda^u: \mathbf{Z} \to \Lambda(\mathbf{Z})$，使得 $\lambda^u(1) = u$，且 $(\mathbf{Z}, \lambda^u)$ 是准$\lambda$-环。有 $\lambda^u(n) = u^n$（对所有 $n \in \mathbf{Z}$）。$(\mathbf{Z}, \lambda^u)$ 是 $\lambda$-环当且仅当 $u = 1 + \mathrm{T}$，此时我们有

$$
\lambda_ {m} ^ {1 + \mathrm{T}} (n) = \binom {n} {m} = \frac {n (n - 1) \dots (n - m + 1)}{m !}
$$

其中 $n \in Z$，$m \in N$ 任意。

## 解答

从循环群 $\mathbf Z$ 到乘法群 $\Lambda(\mathbf Z)$ 的同态由 $1$ 的像唯一决定，公式就是 $\lambda^u(n)=u^n$（负整数取形式乘法逆）。因 $u$ 的一次系数为 $1$，$u^n$ 的一次系数为 $n$；零次为 $1$，且乘积系数公式给预 $\lambda$-结构。若是 $\lambda$-环，保乘法单位迫使 $\lambda^u(1)=1+T$。反之 $u=1+T$ 时，$\{1\}$ 是乘法子幺半群且加法生成 $\mathbf Z$，其元素 $\lambda$-秩为一，由习题 46(c) 即为 $\lambda$-环。各系数为广义二项式系数；非负整数由二项式展开，负整数则由形式逆的展开（或 Pascal 恒等式向下归纳）同样得到所列公式。

---
