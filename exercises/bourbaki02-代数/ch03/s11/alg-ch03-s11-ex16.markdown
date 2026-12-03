## 题面

设 E 是维数为 n 的自由 A-模。  $x \in \bigwedge(\mathrm{E})$ 与 $y \in \bigwedge(\mathrm{E})$ 关于一个基 $\{e\}$ （属于 $\bigwedge^{n}(\mathrm{E})$ ）的回归积（记作 $x \vee y$ ）是元素 $\phi(\phi(x) \wedge \phi(y))$ ，同构 $\phi$ 是相对于 e 的。该乘积仅在相差一个可逆因子的意义下有定义，该因子依赖于所选的基 $\{e\}$ 。证明：若 x 是一个 p-向量，y 是一个 q-向量，则 $x \vee y = 0$ 当 $p + q < n$ ，且若 $p + q \geqslant n$ ， $x \vee y$ 是一个 $(p + q - n)$ -向量，使得

$$
y \vee x = (- 1) ^ {(n - p) (n - q)} x \vee y.
$$

回归积是结合的、对加法是分配的，并在 $\bigwedge(\mathrm{E})$ 上定义了一个含单位元的、同构于外代数结构的代数结构。把 $x \vee y$ 的分量表示为 $x$ 和 $y$ 的分量（对 $\mathbf{E}$ 的一个给定基）的函数。

## 解答

原书印刷第 650 页定义中的最外层映射是 $\phi^{-1}$，即
$$
x\vee y=\phi^{-1}\bigl(\phi(x)\wedge\phi(y)\bigr).
$$
内层的积在 $\bigwedge E^*$ 中，因此也只有这样才与第 11 号命题 12 的映射方向相合。此式就是把 $\bigwedge E^*$ 的外积经 $\phi$ 搬运到 $\bigwedge E$。所以它结合且双线性，单位元为 $\phi^{-1}(1)=e$，并且 $\phi$ 是代数同构。自由模与其对偶同秩，取一组基及其对偶基，还得到其与 $\bigwedge E$ 通常的外代数结构同构（不按原有次数，而按 $n-p$ 作为回归乘积的次数）。当顶次基元 $e$ 换成 $a e$（$a$ 可逆），$\phi$ 乘 $a^{-1}$，$\phi^{-1}$ 乘 $a$，因而回归积整体乘 $a^{-1}$。

若 $x,y$ 的次数分别为 $p,q$，则 $\phi(x),\phi(y)$ 次数分别为 $n-p,n-q$。当 $p+q<n$ 时，它们的外积次数超过 $n$，故为零。否则逆映射的像次数为 $p+q-n$，并由外积的交换符号得到
$$
y\vee x=(-1)^{(n-p)(n-q)}x\vee y.
$$

下面给出分量公式。令 $I=\{1,\ldots,n\}$，$e_0=e_1\wedge\cdots\wedge e_n$ 为所给基的顶次外积，写 $e=a e_0$。对不交指标集 $P,Q$，记 $\rho_{P,Q}$ 为先分别递增列出 $P,Q$，再把其拼接排序为递增列的符号。依公式 (78)，对 $J,R\subset I$，令
$$
s_J=(-1)^{n(n-1)/2+|J|(|J|-1)/2}\rho_{J,J^c},
\qquad t_R=(-1)^{|R|(|R|-1)/2}\rho_{R,R^c}.
$$
则 $\phi(e_J)=a^{-1}s_J e_{J^c}^*$，$\phi^{-1}(e_R^*)=a t_R e_{R^c}$。因此若 $x=\sum_J x_J e_J,\ y=\sum_K y_K e_K$，对于每个 $H\subseteq I$，有
$$
(x\vee y)_H
=a^{-1}\!\!\!\sum_{\substack{J\cup K=I\\J\cap K=H}}
x_J y_K\,s_Js_K\,\rho_{J^c,K^c}\,t_{H^c}.
$$
这是因为仅在 $J^c,K^c$ 不交时相应外积非零，此时它的指标并为 $H^c$。公式对非齐次元素同样适用。

---
