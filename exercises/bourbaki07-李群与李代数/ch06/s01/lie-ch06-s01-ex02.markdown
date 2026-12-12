## 题面

**第 2 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 R 为根系，$\alpha$ 和 $\beta$ 为两个根。若 t 是一个标量且 $\beta + t\alpha \in R$ ，则 $2t \in Z$ 。（因为 $n(\beta + t\alpha, \alpha) = n(\beta, \alpha) + 2t$ 。）若 $\alpha$ 不可整除，则 $t \in Z$ 。（否则利用命题 9 证明存在一个根 $\gamma$，它与 $\alpha$ 正交，使得 $\gamma + \frac{1}{2}\alpha \in R$：于是 $(\gamma + \frac{1}{2}\alpha|\alpha) > 0$ ，所以 $\frac{1}{2}\alpha \in R$。）

## 解答

由整数配对 \(n(\beta+t\alpha,\alpha)=n(\beta,\alpha)+2t\)，立即得 \(2t\in\mathbb Z\)。若 \(\beta\) 与 \(\alpha\) 平行，且 \(\alpha\) 不可整除，命题 8 给此根直线上所有根都是 \(\alpha\) 的整数倍，故结论显然。

设它们不平行且 \(t\) 是非整数半整数。两根的配对 \(n(-,\alpha)\) 奇偶相反。对于配对为偶数的那根，其 \(\alpha\)-根串含其反射，且两端之间的整数步没有缺口（命题 9）。所以含它在 \(\alpha^\perp\) 上的投影 \(\gamma\)。另一根有同一个投影，配对为奇数；其根串也含其反射，故包含配对为 \(1\) 的根 \(\gamma+\alpha/2\)。这两个非平行根 \(\gamma,\gamma+\alpha/2\) 的内积为 \(\|\gamma\|^2>0\)。由定理 1 的推论，其差 \(\alpha/2\) 为根，与不可整除性矛盾。

---
