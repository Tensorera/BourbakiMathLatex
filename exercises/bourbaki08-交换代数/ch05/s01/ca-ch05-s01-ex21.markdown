## 题面

**第 21 题**

**(a)** 设 $K_{0}$ 为特征 p > 0 的完满域，L 为有理函数域 $\mathrm{K}_{0}(\mathrm{X}_{n})_{n\in\mathbf{N}}$，$A'$ 为形式幂级数环 $L[[Y,Z]]$（其中 Y 与 Z 是两个未定元），A 为张量积环 $K[[Y,Z]]\otimes_{K}L$，这里记 $K = L^{p} \subset L$；A 是一个 Noether 局部环，它不完备，其完备化与 $A'$ 等同（第三章 §3 习题 17），且 $A'$ 在 A 上整。设 $c_{n}$ 表示元素

$$
\mathrm{X} _ {n} \mathrm{Y} + \mathrm{X} _ {n + 1} \mathrm{YZ} + \mathrm{X} _ {n + 2} \mathrm{YZ} ^ {2} + \dots
$$

（属于 A'）。设 B 为 A' 的由 A 与诸元素 $c_{n}$（$n \geqslant 0$）生成的子环。若 C = A[c₀]，则 C 是 Noether 的，且环 B（它不整闭）含于 C 的整闭包并包含 C；但证明 B 不是 Noether 的（注意 $c_{n}$ 不属于 B 的由诸 $c_{i}$（其下标 i < n）生成的理想）。

**(b)** 设 $p = 2$；$K_0$、$K$ 与 $L$ 的意义与 (a) 中相同，这次考虑三个未定元的形式幂级数环 $A' = L[[Y, Z, T]]$，以及子环

$$
\mathrm{A} = \mathrm{K} [ [ \mathrm{Y}, \mathrm{Z}, \mathrm{T} ] ] \otimes_ {\mathrm{K}} \mathrm{L},
$$

并写为

$$
b = \mathrm{Y} \sum_ {n \geqslant 0} \mathrm{X} _ {2 n} \mathrm{T} ^ {n} + \mathrm{Z} \sum_ {n \geqslant 0} \mathrm{X} _ {2 n + 1} \mathrm{T} ^ {n}.
$$

证明环 A[b] 是 Noether 的，但它的整闭包 B 不是 Noether 环。（由于 $b^{2} \in A$，A[b] 的分式域的每个元素形如 $P + Qb$，其中 P 与 Q 是诸 $X_{k}$ 中有限个的线性组合，系数在 K[[Y, Z, T]] 的分式域中；为使这样一个元素在 A[b] 上整，证明其必要且充分条件是它属于 A'。证明 B 由诸元素

$$
b _ {i} = \mathrm{Y} \sum_ {n \geqslant 0} \mathrm{X} _ {2 (i + n)} \mathrm{T} ^ {n} + \mathrm{Z} \sum_ {n \geqslant 0} \mathrm{X} _ {2 (i + n) + 1} \mathrm{T} ^ {n} \quad \text { for } \quad i \geqslant 0
$$

生成，并像 (a) 那样完成论证。）

## 解答

在两问中，张量环 $A$ 是诸 $F[[\text{各变量}]]$ 的定向并，$F$ 遍历 $L/K$ 的有限中间域。事实上有限常数域基可逐系数分解级数，而张量积中的每个元素只用到有限个常数。任一这样的 $F$ 都包含在某个 $K(X_0,\ldots,X_M)$ 中；该域对 $K$ 的余下变量仍保持 $p$-独立性，尤其 $1$ 与所有 $X_j$（$j>M$）线性无关。

**(a)** 置 $f_i(Z)=\sum_{j\ge i}X_j Z^{j-i}$，则 $c_i=Y f_i(Z)$。每个 $c_i^p$ 属于 $K[[Y,Z]]$，故 $C=A[c_0]$ 是有限 $A$-代数，因而 Noether。关系 $c_i=YX_i+Zc_{i+1}$ 说明全部 $c_i$ 均在 $\operatorname{Frac}C$，所以 $B$ 整于 $C$ 并包含于其整闭包。另一方面 $f_0=c_0/Y$ 也在该分式域，$f_0^p\in K[[Z]]$，但 $f_0\notin B$：将 $Y$ 置零，$B$ 的像为 $\bigcup_F F[[Z]]$，其中没有系数遍历全部 $X_j$ 的 $f_0$。故 $B$ 不整闭。

若有 $c_n=\sum_{i<n}q_i c_i$，模 $Y^2$ 并比较 $Y$ 的系数，得到
$f_n=\sum_{i<n}a_i(Z)f_i$，其中 $a_i$ 为 $q_i$ 模 $Y$ 的像，均属于同一有限常数域 $F$ 的 $F[[Z]]$。扩大 $F$ 到 $K(X_0,\ldots,X_M)$，取 $j>\max(M,n)$，把等式逐系数投影到基向量 $X_j$ 的系数，得到
$Z^{j-n}=\sum_{i<n}a_i(Z)Z^{j-i}$。消去 $Z^{j-n}$，右边被 $Z$ 整除而左边为 $1$，矛盾。这说明诸 $(c_0,\ldots,c_n)B$ 严格递增，故 $B$ 非 Noether。

**(b)** $b^2\in K[[Y,Z,T]]$，故 $A[b]$ 为有限 $A$-代数，因而 Noether。设 $E=\operatorname{Frac}(A[b])$。$A'$ 是整闭整环且每一元素的平方在 $K[[Y,Z,T]]$ 中，故 $A[b]$ 的整闭包正好是 $A'\cap E$。每个 $b_i$ 在该交中，因为
$$
b_i=YX_{2i}+ZX_{2i+1}+T b_{i+1},
$$
这给出 $b_i\in E$，并且 $b_i^2\in A$。

为证 $A'\cap E=A[b_i:i\ge0]$，任取 $\xi=P+Qb\in A'\cap E$，其中 $P,Q\in\operatorname{Frac}A$（由 $b^2\in A$）。取足够大的 $m$，使 $P,Q\in\operatorname{Frac} R$，其中
$R=F[[Y,Z,T]]$、$F=K(X_0,\ldots,X_{2m-1})$。用 $b$ 的前 $m$ 项和关系 $b-\sum_{i<m}(YX_{2i}+ZX_{2i+1})T^i=T^m b_m$，可写 $\xi=P'+Q'b_m$、$P',Q'\in\operatorname{Frac}R$。对等式先乘以 $R$ 中的公共分母，再逐系数取 $L$ 的 $F$-线性投影到基元 $1,X_{2m},X_{2m+1}$ 的系数（把 $1$ 和所有 $X_j,j\ge2m$ 扩充为基）。由于 $\xi\in A'$，所得在 $R$ 中，分别为 $P',YQ',ZQ'$。由 $Z(YQ')=Y(ZQ')$ 在 $R/(Y)$ 中考察，$Z$ 的像非零且此商为整环，故 $YQ'\in YR$，从而 $Q'\in R$。所以 $\xi\in R[b_m]\subset A[b_i:i\ge0]$，得到所称生成式。

若 $b_n\in(b_0,\ldots,b_{n-1})B$，模 $(Y,Z)^2$ 并比较 $Y$ 的系数，得到
$$
\sum_{j\ge n}X_{2j}T^{j-n}
=\sum_{i<n}a_i(T)\sum_{j\ge i}X_{2j}T^{j-i}
$$
，其中 $a_i(T)\in F[[T]]$ 对同一个有限常数域 $F$ 成立，因为 $B$ 模 $(Y,Z)$ 的像与 $A$ 的相同。选择足够大的 $j$ 并取基元 $X_{2j}$ 的系数，得到 $1=\sum_{i<n}a_i(T)T^{n-i}$，再次矛盾。故 $B$ 的这些理想严格递增，非 Noether。

---
