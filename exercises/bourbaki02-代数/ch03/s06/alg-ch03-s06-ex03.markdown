## 题面

设 $\mathbf{K}$ 是一个域， $\mathbf{B}$ 为多项式环 $\mathbf{K}[\mathbf{X}_1, \mathbf{X}_2]$ ，而 $\mathfrak{p}$ 为 $\mathbf{B}$ 中由多项式 $\mathbf{X}_1^3 - \mathbf{X}_2^2$ 生成的理想。

(a) 证明 p 是素理想，因此 A = B/p 是整环。设 a 和 b 分别表示 $X_{1}$ 和 $X_{2}$ 在 A 中的典范像；a 和 b 在 A 中不可逆，且 $a^{3} = b^{2}$ 。

(b) 设 m 是 A 的由 a 和 b 生成的（极大）理想。证明对称代数 $\mathsf{S}(\mathsf{m})$ 不是整环。（注意，m 与商模 $A^{2}/N$ 等同，其中 N 是 $A^{2}$ 的由 $(b, -a)$ 生成的子模；得出结论：$\mathsf{S}(\mathsf{m})$ 同构于商环 $\mathbf{A}[\mathbf{U}, \mathbf{V}]/(b\mathbf{U} - a\mathbf{V})$ ，并证明在多项式环 $\mathbf{A}[\mathbf{U}, \mathbf{V}]$ 中主理想 $(b\mathbf{V} - a\mathbf{U})$ 不是素理想，这可通过考虑乘积 $b^{2}(b\mathbf{V}^{3} - \mathbf{U}^{3})$ 来实现。）

## 解答

**(a)** 映射 $K[X_1,X_2]\to K[t]$，$X_1\mapsto t^2,\ X_2\mapsto t^3$，杀掉 $X_1^3-X_2^2$。每个余类可化为 $f(X_1)+X_2g(X_1)$；经此映射前半仅含偶次幂，后半仅含从三次起的奇次幂，故两部分都为零才会映为零。所以 $A\simeq K[t^2,t^3]$，是整环，且 $a,b$ 为不可逆的 $t^2,t^3$。

**(b)** 原题提示缺少一条关系。$A^2\to\mathfrak m$ 取 $(x,y)\mapsto ax+by$，其核由 $(b,-a)$ 和 $(a^2,-b)$ 共同生成。事实上核关系化为 $x=-ty$，而 $y\in A$ 且 $ty\in A$ 等价于 $y$ 常数项为零，即 $y\in(a,b)$。写 $y=au+bv$ 即得到上述两个生成元的组合。第二个生成元不是第一个的倍数，因为所需乘子为 $t\notin A$。

因此正确的对称代数表示为 $A[U,V]/(bU-aV,a^2U-bV)$。在其中
$$
a(V^2-aU^2)=(aV)V-a^2U^2=bUV-a^2U^2=0.
$$
$a$ 在零次部分非零。又模 $\mathfrak m$ 后，两条关系皆消失，$V^2-aU^2$ 的像为非零的 $V^2$。故确有非零零因子。

---
