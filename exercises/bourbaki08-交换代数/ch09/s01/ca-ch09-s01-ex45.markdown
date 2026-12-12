## 题面

**第 45 题**

所谓预 λ -环，是指一个环 A，带有一族映射 $\lambda_{n}: \mathbf{A} \to \mathbf{A} (n \in \mathbb{N})$，使得 (i) $\lambda_{0}(a) = 1$，

**(ii)** $\lambda_{1}(a) = a,$

**(iii)** $\lambda_{n}(a + b) = \sum_{p=0}^{n} \lambda_{p}(a) \lambda_{n-p}(b)$ ,

对 A 中任意的 $a, b$。条件 (i) 与 (iii) 也可以表述为

$$
\lambda (a) = \sum_ {n \geqslant 0} \lambda_ {n} (a) \mathrm{T} ^ {n}
$$

定义了一个从 A 的加法群到乘法群 $\Lambda(A)$ 中的同态。

所谓预 $\lambda$ -环 A 到另一个预 λ -环 B 中的 $\lambda$ -态射，是指一个环同态 $\rho: A \to B$，使得 $\rho(\lambda_n(a)) = \lambda_n(\rho(a))$（对任意的 $a \in A$，$n \in \mathbf{N}$），换言之，使得图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_12576e27.jpg)

是交换的（映射 $\Lambda(\rho)$ 把级数 $1 + \sum_{n\geqslant 1}a_n\mathrm{T}^n$ 变为级数 $1 + \sum_{n\geqslant 1}\rho(a_n)\mathrm{T}^n$）。设 A 是一个环。我们打算给 $\Lambda(\mathbf{A})$ 赋以一个预 $\lambda$ -环结构。我们以 $\mathbf{E}^{\mathbf{A}}:\mathrm{U}(\mathbf{A})\to \Lambda_{\mathbf{T}}(\mathbf{A})$ 表示习题 43 中定义的环同构。设 S 是另一个未定元。

**a)** 证明两个复合同构

$$
\mathrm{U} (\mathrm{U} (\mathrm{A})) \xrightarrow {\mathrm{U} (\mathrm{E} ^ {\mathrm{A}})} \mathrm{U} (\Lambda_ {\mathrm{T}} (\mathrm{A})) \xrightarrow {\mathrm{E} ^ {\Lambda_ {\mathrm{T}} (\mathrm{A})}} \Lambda_ {\mathrm{S}} (\Lambda_ {\mathrm{T}} (\mathrm{A}))
$$

以及

$$
\mathrm{U} (\mathrm{U} (\mathrm{A})) \xrightarrow {\mathrm{E} ^ {\mathrm{U} (\mathrm{A})}} \Lambda_ {\mathrm{S}} (\mathrm{U} (\mathrm{A})) \xrightarrow {\Lambda_ {\mathrm{S}} (\mathrm{E} ^ {\mathrm{A}})} \Lambda_ {\mathrm{S}} (\Lambda_ {\mathrm{T}} (\mathrm{A}))
$$

相重合；我们将把它们记作 $\tilde{\mathbf{E}}^{\mathbf{A}}$。

我们用图的交换性来定义映射 $\lambda^{\mathrm{A}}$

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_a93606d8.jpg)

其中 $\mu^{\mathbf{A}}$ 表示 A, 第 55 页，习题 41, $d$）中定义的同态。

**b)** 环 $\Lambda(A)$，赋以 $\lambda^{A}$ 后，是一个预 $\lambda$ -环。对每个环同态 $\rho: A \to B$，$\Lambda(\rho): \Lambda(A) \to \Lambda(B)$ 是一个 $\lambda$ -态射。

**c)** 预 λ -环 A 称为 λ -环，如果 λ: A → Λ(A) 是一个 λ -态射（对刚才定义的 Λ(A) 上的预 λ -环结构而言）。

设 A 是一个环。证明 $(\Lambda(A), \lambda^A)$ 是一个 $\lambda$ -环。（利用 A, 第 56 页，习题 41, $f$）。）

## 解答

设 $E_A:U(A)\to\Lambda(A)$，并以 $\delta_A=\lambda^A$ 记所构造的结构映射。

**a)** 对任意同态 $h:A\to B$，有 $E_B U(h)=\Lambda(h)E_A$，因为逐项应用 $h$ 与有限逐次的乘积求值交换。用在 $h=E_A$，得到两个复合相同，记为 $\widetilde E_A$。

**b)** 定义式是 $\delta_A=\widetilde E_A\mu^A E_A^{-1}$，因此是环同态，特别对加法把和变为普通级数乘积。它的外层一次系数给原输入，因为 $\mu^A$ 的首坐标是恒等，而 $E$ 的一次系数就是首坐标。常数项总为 $1$，故确为预 $\lambda$-结构。$\mu$ 的自然性（习题 41(e)）与 $E$ 的自然性合成，即给 $\Lambda(\rho)$ 对每个系数运算的相容性。

**c)** 要核对 $\delta_{\Lambda(A)}\delta_A=\Lambda(\delta_A)\delta_A$。用 a) 的同构将各层 $\Lambda$ 逐层改写为 $U$。自然性保证选取在内层还是外层应用 $E$ 给同一比较同构，而 $\delta$ 在此改写成 $\mu$。所以左侧变为 $\mu^{U(A)}\mu^A$，右侧变为 $U(\mu^A)\mu^A$。习题 41(f) 给两侧相同。因此 $\delta_A$ 本身是 $\lambda$-态射，正是定义的 $\lambda$-环条件。

---
