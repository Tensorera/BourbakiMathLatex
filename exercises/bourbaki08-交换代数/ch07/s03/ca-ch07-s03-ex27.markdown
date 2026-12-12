## 题面

**第 27 题** ¶

(a) 设 K 是一个域，B 是在四个不定元 K(U, V, X, Y) 的有理函数域的代数闭包中由多项式环 K[U, V, X, Y] 和多项式

$$
\mathrm{F} = \mathrm{Z} ^ {7} - \mathrm{U} ^ {5} \mathrm{X} ^ {2} - \mathrm{V} ^ {4} \mathrm{Y} ^ {3}.
$$

证明 $\mathbf{B}$ 是因子分解整环（参见习题 7）。

**(b)** 设 p 是 A 中由 X、Y、U、V 和 z 生成的（素）理想，并记 $C = A_{p}[[T]]$；证明 C 是一个 Noether 局部整环，不是因子分解的，但其伴随分次整环 $\text{gr}(C)$ 是因子分解的（使用习题 8）。

## 解答

**(a)** 置 $G=U^5X^2+V^4Y^3$。它关于 $U$ 是本原多项式。在 $K(V,X,Y)$ 上，若 $\alpha^5=-V^4Y^3/X^2$，则延拓的 $Y$-进赋值满足 $v(\alpha)=3/5$，故 $1,\alpha,\ldots,\alpha^4$ 的赋值两两不同模 $\mathbf Z$，从而线性无关。故 $G$ 不可约。赋予 $U,V,X,Y$ 分别以权 $1,2,3,1$，则 $G$ 齐次、权次数为 $11$，且 $(7,11)=1$。由习题 7，$B=K[U,V,X,Y,Z]/(Z^7-G)$ 为唯一分解整环；此亦与题给由一个根生成的环一致。

**(b)** 题面中的 $A$ 指前问所得 $B$。令 $\mathfrak p=(U,V,X,Y,z)$。环 $C=B_{\mathfrak p}[[T]]$ 是 Noether 局部整环。$X,Y$ 在 $B_{\mathfrak p}$ 中是互不相伴的素元：模去其中一个时，余下方程分别为 $Z^7-V^4Y^3$ 和 $Z^7-U^5X^2$，用其中一个变量的赋值（分别为 $3/7$ 和 $2/7$）即见不可约。又 $z^7\in(X^2,Y^3)$，而 $z^6\notin(X,Y)B_{\mathfrak p}$，因为模去 $X,Y$ 后仍有非零的 $z^6$（所得局部环的方程为 $z^7=0$）。参数 $(i,j,k)=(7,2,3)$ 使 $ijk-ij-jk-ki=1$，于是习题 8(c) 的论证表明 $C$ 不是唯一分解整环。

另一方面，以通常总次数分次，$Z^7-G$ 是齐次式，且 $B$ 由一次分量生成，故对 $\mathfrak p$-进滤过有 $\operatorname{gr}(B_{\mathfrak p})\simeq B$。确实，$\mathfrak p^n/\mathfrak p^{n+1}$ 是次数 $n$ 的分量，局部化的分母在该商上的作用是乘其非零常数项。$C$ 的极大理想是 $(\mathfrak p,T)$，逐项比较 $T$ 的次数得 $\operatorname{gr}(C)\simeq\operatorname{gr}(B_{\mathfrak p})[T]\simeq B[T]$。由 (a) 和 Gauss 引理，后者为唯一分解整环。

---
