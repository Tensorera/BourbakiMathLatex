## 题面

**第 16 题**

第 5 节的约定除非另有说明均有效。

设 g 为任意域 K 上的李代数，A 为 K 上交换结合代数，而 $g' = g \otimes_{K} A$，它可视为 K 上的李代数。

**(a)** 若 D 是 A 的导子，证明存在唯一的导子 $D'$（$g'$ 的导子），使得 $\mathrm{D}'(x \otimes a) = x \otimes \mathrm{D}a$ 对 $x \in g, a \in A$ 成立。

**(b)** 设 $p$ 为素数，$G$ 为 $p$ 阶循环群，$s$ 为 $G$ 的一个生成元。假设 $K$ 的特征为 $p$，以下设 $A$ 为 $G$ 在 $K$ 上的代数。证明存在唯一的导子 $D$（$A$ 的导子），使得 $D(s^k) = ks^{k-1}$ 对一切 $k \in \mathbf{Z}$ 成立。证明取 $K$ 中系数时诸 $x \otimes (s - 1)^k$（ $k = 1, 2, \ldots, p - 1, x \in \mathfrak{g}$ ）的线性组合构成一个可解理想 $\tau$（$g'$ 的理想），且 $g'/\tau$ 同构于 $\mathfrak{g}$。

**(c)** 取 $\mathfrak{g}$ 为单代数（参见~第 6 节，第 2 号，定义 2）。则 $\mathfrak{r}$ 是 $\mathfrak{g}'$ 的根基，但不是特征理想。（注意 $\mathrm{D}(x\otimes (s - 1)) = 1\otimes x.$ ）

## 解答

**(a)** 置 $D'=1\otimes D$。因 $[x\otimes a,y\otimes b]=[x,y]\otimes ab$ 且 $D(ab)=D(a)b+aD(b)$，它满足李导子法则。纯张量张成全空间，故唯一。

**(b)** 有 $A=K[s]/(s^p-1)=K[t]/(t^p)$（$t=s-1$），形式求导保持定义理想，因为 $p=0$ 于 $K$。此导子在可逆元 $s$ 的所有整数次幂上给 $D(s^k)=ks^{k-1}$，负次由 $D(ss^{-1})=0$ 及归纳得到。它由 $D(s)=1$ 唯一确定。令 $\tau=\mathfrak g\otimes tA$，它是理想且长度 $p$ 的任何括号含因子 $t^p=0$，所以甚至幂零。对 $t=0$ 取值诱导 $\mathfrak g'/\tau\simeq\mathfrak g$。

**(c)** 题设的单李代数非交换，故其可解根基为零。因此 $\mathfrak g'$ 的可解根基在商中像为零，而 $\tau$ 本身可解，所以根基就是 $\tau$。但 $D'(x\otimes t)=x\otimes1\notin\tau$ 对 $x\ne0$ 成立，故根基不被该导子保持。

---
