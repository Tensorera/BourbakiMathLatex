## 题面

**第 35 题**

设 A 是一个环。

**a)** 集合 A $^{J}$ 赋以加法

$$
\boldsymbol {a} + \boldsymbol {b} = \mathrm{S} (\boldsymbol {a}, \boldsymbol {b})
$$

与乘法

$$
\boldsymbol {a} \times \boldsymbol {b} = \mathbf {P} (\boldsymbol {a}, \boldsymbol {b}),
$$

后是一个交换环，记作 U(A)。加法的单位元是各项皆为零的序列 0；乘法的单位元是序列 1，除等于 $1_{\mathbf{A}}$ 的指标为 1 的那项外，其余各项皆为零。U(A) 的元素 $\boldsymbol{a}$ 的加法逆元是 I( $\boldsymbol{a}$ )。b) 设 $\rho: \mathbf{B} \to \mathbf{A}$ 是环同态。则映射 U( $\rho$ ): U(B) $\to$ U(A)——由 U( $\rho$ ) ( $b_n$ ) $_{n \in \mathbf{J}}$ = ( $\rho(b_n)$ ) $_{n \in \mathbf{J}}$ 定义——是环同态。

**c)** 映射 $\Phi: \mathrm{U}(\mathrm{A}) \to \mathrm{A}^{\mathbf{J}}$ 是环同态。换言之，$\Phi_{n}: \mathrm{U}(\mathrm{A}) \to \mathrm{A}$（对每个 $n \in \mathbf{J}$）是环同态。

**d)** 若 A 的加法群在 Z 上无挠，则 U(A) 的加法群也无挠。

**e)** 设 $q \in \mathbf{J}$。若乘以 $q$ 在 $\mathbf{A}$ 中是双射，则它在 $\mathrm{U}(\mathbf{A})$ 中仍是双射（利用 A, 第 51 页，习题 32, c)）。

## 解答

**a)**、**c)** 先在对所有输入坐标取的整系数泛多项式环中工作。题给 $S,P,I$ 在鬼层即逐点和、积、负元，两个指定常量在鬼层分别为全零和全一。由鬼映射单射，逐点环的结合、交换、分配、单位和逆元恒等式均成立。再把泛元坐标代到任意 $A$ 中，便得到同样恒等式和鬼层的同态性。

**b)** 整系数多项式求值与 $\rho$ 交换，故它保持所有指定的运算与单位。

**d)** 由习题 33(d)，$U(A)$ 加法嵌入无挠群 $A^J$。

**e)** 在 $R=\mathbf Z[1/q]$ 中取所有 $\sigma_p$ 为恒等；模每个素数这确是 Frobenius（若素数已可逆则条件为空）。常值鬼向量 $(1/q,1/q,\ldots)$ 满足习题 32(b) 的条件，故有原像 $b\in U(R)$。由鬼映射单射，$qb=1$。原假设使 $A$ 为 $R$-代数，特化得到 $q$ 在 $U(A)$ 中可逆，因此乘 $q$ 为双射。

---
