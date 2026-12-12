## 题面

**第 21 题** ¶

(a) 设 A 是一个整环，f、g 是 A[X] 中的两个多项式，且 h = fg。记 a、b、c 分别为由 f、g、h 的系数生成的 A 的理想。证明：若 $\deg(g) = n$，则 $a^{n+1}b = a^{n}c$。（令 $f(X) = \sum_{i=1}^{m} a_{i}X^{i}$，$g(X) = \sum_{j=1}^{n} b_{j}X^{j}$；对于每个递增序列

$$
\sigma = (i _ {k}) _ {1 \leqslant k \leqslant n + 1}
$$

的整数 ，$\leqslant m$$j$，且对所有 ，令

$$
u _ {\sigma , j} = a _ {i _ {1}} a _ {i _ {2}} \dots a _ {i _ {j + 1}} b _ {j} a _ {i _ {j + 2}} \dots a _ {i _ {n + 1}};
$$

在集合  上取$u_{\sigma,j}$一个全序，$j < j'$$u_{\sigma,j} < u_{\tau,j'}$集合$\sigma, \tau$  上$j$$u_{\sigma,j} \leqslant u_{\tau,j}$集合  上$\sigma \leqslant \tau$取一个全序，使$[0, m]^{n+1}$得当  时，对所有  都有 ；并且对每个 ，当且仅当在  上按字典序排列时 ，有 。然后对这个全序集作归纳论证。

**(b)** 由 (a) 推出：如果 A 是 Prüfer 整环（习题 12），则 c = ab。

**(c)** 取 A 为多项式环 $\mathbf{Z}[\mathbf{Y}]$$f, g$$\mathrm{A}[\mathbf{X}]$$c \neq ab$ A 为多项式环 ，给出  中两个一次多项式  的例子，使得 。

## 解答

**(a)** 写 $c(F)$ 为系数理想。设 $m=\deg f,n=\deg g$，并令 $\mathfrak a=c(f),\mathfrak b=c(g),\mathfrak c=c(fg)$。$\mathfrak a^n\mathfrak c\subseteq\mathfrak a^{n+1}\mathfrak b$ 由乘积系数显然。以下按 $m+n$ 归纳证明反向，任一因子是常数时直接成立。设两首项系数为 $u,v$，去首项后的多项式为 $f_0,g_0$，系数理想为 $\mathfrak a_0,\mathfrak b_0$。有
$$
\mathfrak a^{n+1}\mathfrak b
=\mathfrak a_0^{n+1}\mathfrak b+u\mathfrak a^n\mathfrak b .
$$
由归纳，第一项为 $\mathfrak a_0^n c(f_0g)$（若 $f_0=0$ 则为零）；而 $f_0g=fg-uX^mg$，所以这一项包含于 $\mathfrak a^n\mathfrak c+u\mathfrak a^n\mathfrak b$。于是只须控制 $u\mathfrak a^n\mathfrak b$。

由于首项乘积 $uv$ 属于 $\mathfrak c$，$uv\mathfrak a^n\subseteq\mathfrak a^n\mathfrak c$。另一方面，若 $g_0\ne0$，它的次数至多 $n-1$，由归纳公式再乘适当的 $\mathfrak a$ 幂得
$\mathfrak a^n\mathfrak b_0=\mathfrak a^{n-1}c(fg_0)$；若 $g_0=0$ 该等式也成立。因为 $fg_0=fg-vX^nf$，所以
$$
u\mathfrak a^n\mathfrak b_0
\subseteq u\mathfrak a^{n-1}(\mathfrak c+v\mathfrak a)
\subseteq \mathfrak a^n\mathfrak c .
$$
合并 $\mathfrak b=(v)+\mathfrak b_0$ 即得反向包含，归纳完成。

**(b)** 若 $A$ Prüfer，非零 $\mathfrak a$ 可逆，从 (a) 消去 $\mathfrak a^n$ 得 $\mathfrak c=\mathfrak a\mathfrak b$。零因子多项式的退化情形直接成立。

**(c)** 在 $\mathbb Z[Y][X]$ 取 $f=2+YX$、$g=2-YX$。此时 $\mathfrak a\mathfrak b=(4,2Y,Y^2)$，而 $\mathfrak c=(4,Y^2)$。模 $Y^2$ 比较一次系数，$2Y$ 不在后者，故严格不同。

---
