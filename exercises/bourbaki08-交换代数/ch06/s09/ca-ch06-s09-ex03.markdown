## 题面

**第 3 题**

设 K 为全不连通的非离散局部紧交换域；令 A 为 K 上模 $_{K}$ 的绝对值的环，令 U 为 A 的单位群。对每个整数 n > 0，令 $_{n}U$ 表示 K 中 n 次单位根所成的群，令 $U^{n}$ 表示 U 的由 U 中元素的 n 次幂组成的子群。证明若 n 与 K 的特征互素，则 $U^{n}$ 是 U 的开子群，并且

$$
\operatorname{Card} (\mathrm{U} / \mathrm{U} ^ {n}) = \operatorname{mod} _ {\mathrm{K}} (n). \operatorname{Card} (_ {n} \mathrm{U})
$$

（使用积分论第七章 §2 的习题 14 以及交换代数第三章 §4，第 6 节，定理 2 的推论 1，证明若 m 是 A 的极大理想，则  在  下的像为 $x \mapsto x^n$，其中 k 充分大。）$1 + \mathfrak{m}^k$$1 + n \cdot \mathfrak{m}^k$$k$，其中 k 充分大。）

## 解答

归一化离散赋值 $v$，使 $\operatorname{mod}_K(x)=q^{-v(x)}$，其中 $q$ 为有限剩余域的基数。令 $U_j=1+\mathfrak m^j$，取 $j>v(n)$。对 $z\in\mathfrak m^j$，二项展开给出
\[
v((1+z)^n-1)=v(n)+v(z)\quad(z\ne0)
\]
（高次项的值严格较大）。故幂映射在 $U_j$ 上单射，像包含于 $U_{j+v(n)}$。反向，若 $y\in U_{j+v(n)}$，$X^n-y$ 在 $1$ 处的误差值至少 $j+v(n)>2v(n)$，Hensel 引理得到一个根 $w$，满足 $v(w-1)>v(n)$。上式再说明 $v(w-1)\ge j$，所以 $U_j^n=U_{j+v(n)}$。特别 $U^n$ 开。

$U_j^n$ 在 $U$ 的幂映射下的逆像为 $_nU\cdot U_j$，且 $_nU\cap U_j=1$。取指标得
\[
[U:U^n]=\frac{[U:U_j^n]}{[U:U_j]/|{}_nU|}
=q^{v(n)}|{}_nU|=\operatorname{mod}_K(n)^{-1}|{}_nU|.
\]
印本把模因子写成了正幂；按本节的定义 $\operatorname{mod}_K$ 在非单位整数处小于 $1$，故应取倒数。例如 $K=\mathbb Q_3,n=3$ 时指标为 $3$，而 $\operatorname{mod}_K(3)=1/3$、$|{}_3U|=1$。

---
