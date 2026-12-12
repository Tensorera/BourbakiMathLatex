## 题面

**第 9 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

考虑 $\mathfrak{s}$ 通过伴随表示在其包络代数 U 和其对称代数 $\mathbf{S} = \bigoplus \mathbf{S}^n$ 上的作用。

**a)** 确定 $\mathfrak{s}$-模 $\mathbf{S}^n$ 的权。推出以下 $\mathfrak{s}$-模同构：

$$
\begin{array}{l l} \mathbf {S} ^ {n} \longrightarrow \mathrm{V} (2 n) \oplus \mathrm{V} (2 n - 4) \oplus \mathrm{V} (2 n - 8) \oplus \dots \oplus \mathrm{V} (0) & n \text {even} \\ \mathbf {S} ^ {n} \longrightarrow \mathrm{V} (2 n) \oplus \mathrm{V} (2 n - 4) \oplus \mathrm{V} (2 n - 8) \oplus \dots \oplus \mathrm{V} (2) & n \text {odd}. \end{array}
$$

特别地，$\mathbf{S}^n$ 中在 $\mathfrak{s}$ 下不变的元素构成一个空间；当 $n$ 为偶数（分别为奇数）时，其维数为 1（分别为 0）。

**b)** 证明由在 s 下不变的元素组成的 S 的子代数是多项式代数 $k[\Gamma]$，其中 $\Gamma = H^{2} - 4X_{-}X_{+}$。模 $S^{n}/\Gamma.S^{n-2}$ 同构于 $\mathrm{V}(2n)$。

**c)** 证明 U 的中心是多项式代数 $k[\mathbf{C}]$，其中 C 是习题 1 中定义的元素（利用 b) 和 Poincaré-Birkhoff-Witt 定理）。

## 解答

**a)** 写 $E=X_+,F=X_-$。$E^aH^bF^c$（$a+b+c=n$）权为 $2(a-c)$。对 $d\ge0$，权 $2d$ 的重数是 $\lfloor(n-d)/2\rfloor+1$（$d\le n$），因为 $a=c+d$，而 $c$ 从零到 $\lfloor(n-d)/2\rfloor$。相邻权重数差按习题 6 给 $V(2n-4j)$，$0\le j\le\lfloor n/2\rfloor$，每型一次。因此不变量空间恰有题给维数。

**b)** 用交换乘法计算 $\mathfrak s$ 的三个导子，得 $\Gamma=H^2-4FE$ 被它们消灭。例如 $E(H^2)=-4HE$、$E(FE)=-HE$。故 $\Gamma^j$ 是 $S^{2j}$ 的非零不变量。由 a) 它生成该维一空间，且不同幂有不同次数，故不变量代数是 $k[\Gamma]$。乘 $\Gamma$ 注入 $S^{n-2}$，其画像包含除最高 $V(2n)$ 外的所有型且各一次，由 a) 得商为 $V(2n)$，约定负次数部分为零。

**c)** 设 $z$ 中心，取其 PBW 首项。它在 $S(\mathfrak s)$ 中不变，因为伴随作用保持过滤并导出对称代数伴随作用。若首次数为 $2j$，首项为某个 $c\Gamma^j$；习题 1 的 $C$ 首项是 $\Gamma$。扣去 $cC^j$ 后次数降低，归纳得 $z\in k[C]$。不同幂首次数不同，故无代数关系。

---
