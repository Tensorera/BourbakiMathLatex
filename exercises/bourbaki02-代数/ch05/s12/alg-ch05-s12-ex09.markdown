## 题面

设 $\mathbf{K}$ 是含 $q$ 个元素的有限域，并令 $r = q^n$ ，其中 $n \geqslant 1$ 为整数。对每个多项式 $\mathrm{P}(\mathbf{X}) = \sum_{j=0}^{m} a_j \mathbf{X}^j$ （属于 $\mathbf{K}[\mathbf{X}]$ ），令

$$
\hat {\mathrm{P}} (\mathrm{X}) = \sum_ {j} a _ {j} \mathrm{X} ^ {(r ^ {j} - 1) / (r - 1)}
$$

和

$$
\tilde {\mathrm{P}} (\mathrm{X}) = \mathrm{X} \hat {\mathrm{P}} \left(\mathrm{X} ^ {r - 1}\right) = \sum_ {j} a _ {j} \mathrm{X} ^ {r ^ {j}}.
$$

a) 证明：若 P、Q 是 K[X] 中的两个多项式，且 R = PQ，则我们有 $\tilde{\mathbf{R}}(\mathbf{X}) = \tilde{\mathbf{P}}(\tilde{\mathbf{Q}}(\mathbf{X}))$ 。由此推出：要使 K[X] 中的两个多项式 F、G 满足 F 整除 G，必须而且只需 $\hat{F}$ 整除 $\hat{G}$ 。（要看出该条件是充分的，考虑 G 除以 F 的欧几里得除法。）

b) 设 F 是 K[X] 中的不可约多项式，并设 G 是 K[X] 中的任意多项式。如果存在整数 $d \geqslant 1$ 使得 $\hat{\mathrm{F}}(\mathbf{X}^{d})$ 与 $\hat{\mathrm{G}}(\mathbf{X}^{d})$ 有公共根，证明 F 整除 G。（若 H 是 $\hat{\mathrm{F}}(\mathbf{X}^{d})$ 与 $\hat{\mathrm{G}}(\mathbf{X}^{d})$ 的最大公因子，考虑多项式 $P \in K[X]$ （H 整除 $\hat{\mathrm{P}}(\mathbf{X}^{d})$ ）所成的集合。）

c) 每个多项式 $\mathbf{F} \neq 0$ （属于 $\mathbf{K}[\mathbf{X}]$ ）都整除某个形如 $\mathbf{X}^{\mathbf{N}} - 1$ 的多项式。证明：若 $r - 1 = de$ 且 $\alpha$ 是 $\hat{\mathbf{F}}(\mathbf{X}^{d})$ 的一个根，则 $\alpha$ 属于 $\mathbf{K}$ 的次数为 $n\mathbf{N}$ 的扩张，并由此推出 $\hat{\mathbf{F}}(\mathbf{X}^d)$ 在 $\mathbf{K}[\mathbf{X}]$ 中的每个不可约因子的次数都整除 $n\mathbf{N}$ （利用 $a$ ））。若进一步 $e$ 与 $d\mathbf{N}$ 互素，且 $m$ 是 $\alpha$ 在 $\mathbf{K}$ 的次数为 $n$ 的扩张上的次数，证明 $m$ 整除 $\mathbf{N}$ （利用 $(r^{\mathbf{N}} - 1)/e \equiv d\mathbf{N} (\text{mod } e)$ 这一事实）。

$d$ ) 采用与 $c$ ) 相同的记号，假设 $\mathbf{F}$ 不可约，且 $\mathbf{N}$ 是整数 $h$ 中最小的一个，其中 $\mathbf{F}$ 整除 $\mathbf{X}^h - 1$ 。若 $e$ 与 $d\mathbf{N}$ 互素，且 $n$ 的每个素因子都整除 $\mathbf{N}$ ，证明 $\hat{\mathbf{F}}(\mathbf{X}^d)$ 的每个不可约因子的次数都是 $n\mathbf{N}$ 。（注意，根据 $b$ )，此时我们有 $m = \mathbf{N}$ 。）

e) 特别地，由 $d$ ) 推出：若 $\mathrm{P}(\mathbf{X}) = \sum_{j} a_j \mathbf{X}^j$ 是

K[X] 中的不可约多项式，且 N 是使 $P(X)$ 整除 $X^{h}-1$ 的最小整数 h ，则 $\sum a_{j}X^{q^{j}-1}$ 的每个不可约因子的次数都是 N。

## 解答

**a)** 设 $P=\sum_i a_iX^i$、$Q=\sum_j b_jX^j$。由于 $r$-Frobenius 固定 $K$，有
$$
\widetilde P(\widetilde Q(X))=\sum_{i,j} a_ib_jX^{r^{i+j}}=\widetilde{PQ}(X).
$$
用 $\widetilde Q(X)=X\widehat Q(X^{r-1})$ 展开，得到同一等式的形式
$$
\widehat{PQ}(Y)=\widehat Q(Y)\widehat P\bigl(Y\widehat Q(Y)^{r-1}\bigr).
$$
故 $F\mid G$ 蕴含 $\widehat F\mid\widehat G$。反过来，对非零 $F$ 作欧几里得除法 $G=FQ+R$。由于帽变换是加法映射，若 $\widehat F\mid\widehat G$ 则 $\widehat F\mid\widehat R$，而非零时 $\deg R<\deg F$ 蕴含 $\deg\widehat R<\deg\widehat F$，故 $R=0$。$F=0$ 时两种整除关系都等价于 $G=0$。

**b)** 给定公共根 $\alpha$，满足 $\widehat P(\alpha^d)=0$ 的 $P$ 构成 $K[X]$ 的理想，加法封闭来自线性，乘任意多项式封闭来自 a) 的乘积公式。该理想含 $F,G$ 且不含 $1$。因 $F$ 不可约，理想必须是 $(F)$，得到 $F\mid G$。

**c)** $F$ 整除某个 $X^N-1$ 的充分必要条件是 $F(0)\ne0$，故题面的“$F\ne0$”需换成这一条件。充分性是因为非零代数元都在某个有限域的乘法群内，故可先取根的阶的公倍数，再乘足够大的特征幂以满足重数。若 $F\mid X^N-1$ 且 $r-1=de$，由 a) 有
$$
\widehat F(X^d)\mid X^{d(1+r+\cdots+r^{N-1})}-1
=X^{(r^N-1)/e}-1.
$$
因此 $\alpha\in\mathbf F_{r^N}$，其在 $K$ 上的次数整除 $nN$，在 $\mathbf F_r$ 上的次数 $m$ 整除 $N$。进一步，因 $r\equiv1\pmod e$，有 $(r^N-1)/e=d(1+\cdots+r^{N-1})\equiv dN\pmod e$。若 $(e,dN)=1$，则 $\alpha$ 的乘法阶与 $e$ 互素。

**d)** 由 c)，$\alpha$ 的阶整除 $r^m-1$ 且与 $e$ 互素，故整除 $(r^m-1)/e$。所以 $\alpha$ 还是 $\widehat{(X^m-1)}(X^d)$ 的根，由 b) 得 $F\mid X^m-1$，从最小性及 $m\mid N$ 得 $m=N$。若 $h=[K(\alpha):K]$，由有限域的复合公式 $m=h/\gcd(h,n)$。对每个整除 $n$ 的素数 $\ell$，由于 $v_\ell(N)>0$，该等式迫使 $v_\ell(h)=v_\ell(N)+v_\ell(n)$。其他素数上 $h,N$ 的赋值相同，所以 $h=nN$。

**e)** 取 $n=1$、$r=q$、$d=q-1$、$e=1$。这时 $\widehat P(X^d)=\sum_j a_jX^{q^j-1}$，应用 d) 即得各不可约因子的次数为 $N$。

---
