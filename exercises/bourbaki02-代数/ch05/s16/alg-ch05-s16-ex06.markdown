## 题面

设 $\mathbf{K}$ 是特征为 $p > 0$ 的域，$\mathbf{E}$ 是 $\mathbf{K}$ 的一个扩张，使得存在整数 $h \geqslant 0$ ，$\mathbf{K}(\mathrm{E}^{p^h})$ 在 $\mathbf{K}$ 上可分（当 $\mathbf{E}$ 是 $\mathbf{K}$ 的有限生成扩张时，情形总是如此）。

a) 若 C 是一个 $p$ -基（E 在 $\mathbf{K}(\mathbf{E}^p)$ 上的），则存在 C 的一个子集 B，使得 $\mathbf{B}^{p^h}$ 是一个 $p$ -基（$\mathbf{K}(\mathbf{E}^{p^h})$ 在 $\mathbf{K}(\mathbf{E}^{p^{h+1}})$ 上的）；B 是 K 上的一个代数自由集。证明扩张 $\mathbf{F} = \mathbf{K}(\mathbf{E}^{p^h})(\mathbf{B})$ 在 K 上可分，且 E 是 F 的代数扩张。

b) 证明 B 是一个 $p$ -基（F 在 $\mathbf{K}(\mathbf{F}^p)$ 上的）。证明：若 $x \in \mathbf{E}$ ，且 $m$ 是使 $x^{p^m} \in \mathbf{F}$ 的最小整数，则 $x^{p^m} \in \mathbf{K}(\mathbf{F}^{p^m})$ ；因此 E 是域 $\mathbf{K}^{p^{-\infty}}(\mathbf{F})$ （同构于 $\mathbf{K}^{p^{-\infty}} \otimes_{\mathbf{K}} \mathbf{K}$ ）的一个子域。称 E 的一个子扩张 F 为可区分的，如果它在 K 上可分，且 E 是 $\mathbf{K}^{p^{-\infty}}(\mathbf{F})$ 的一个子域；此时 F 是 K 在 E 中的一个极大可分扩张。

c) 设 P 是特征为 p > 0 的完全域，$K = P(X, Y)$ 是两个未定元的有理分式域，而 $\Omega$ 是有理分式域 $\mathbf{K}(\mathbf{Z})$ 在 K 上的一个代数闭扩张。若 $u \in \Omega$ 满足 $u^{p} = X + YZ^{p}$ ，证明 $\mathrm{E} = \mathrm{K}(\mathrm{Z}, u)$ 是 K 的一个扩张，使得 $\mathrm{K}(\mathrm{Z})$ 与 $\mathrm{K}(u)$ 是 E 的两个可区分子扩张，从而 E 不存在更大的可分子扩张。若 $v \in \Omega$ 满足 $v^{p^{2}} = X + YZ^{p}$ ，证明在扩张 $\mathrm{E}' = \mathrm{K}(\mathrm{Z}, v)$ 中，$\mathrm{K}(\mathrm{Z})$ 是 E 的一个极大可分子扩张，但不是可区分子扩张。

## 解答

记 $E_j=K(E^{p^j})$。先说明括号中的断言：若 $E/K$ 有限生成，取有限超越基 $T$，则 $E/K(T)$ 有限代数，所以存在 $h$ 使 $E^{p^h}$ 包含于 $E/K(T)$ 的最大可分子扩张。这个子扩张在 $K$ 上可分，其子域 $E_h$ 亦然。

**a)** 由 $E=K(E^p)(C)$ 取 $p^h$ 次幂并添入 $K$，得 $E_h=E_{h+1}(C^{p^h})$，故可在 $C^{p^h}$ 中选取 $p$-基 $B^{p^h}$。由假设 $E_h/K$ 可分，§15 习题 6 给出 $B^{p^h}$ 在 $K$ 上代数无关且 $E_h/K(B^{p^h})$ 可分。于是 $B$ 亦代数无关。因为 $K(B)/K(B^{p^h})$ 纯不可分代数，和 $E_h/K(B^{p^h})$ 线性不相交，后一个可分扩张经标量扩张得到 $F/K(B)$ 可分，从而 $F/K$ 可分。又 $E^{p^h}\subset F$，故 $E/F$ 纯不可分代数。

**b)** 对 $0\le k\le h$，$B^{p^k}$ 在 $E_{k+1}$ 上 $p$-无关，否则将一个非零关系取 $p^{h-k}$ 次幂，便与 $B^{p^h}$ 在 $E_{h+1}$ 上的 $p$-无关性冲突。又 $K(F^p)=E_{h+1}(B^p)$、$F=K(F^p)(B)$，故 $B$ 是所需 $p$-基。

对 $k\ge0$，从 $E_h=E_{h+1}(B^{p^h})$ 取各次 Frobenius 并迭代可得 $E_h=E_{h+k}(B^{p^h})$。所以当 $0\le m\le h$ 时，
$$
F_m:=K(F^{p^m})=E_{h+m}(B^{p^m})=E_h(B^{p^m}).
$$
在塔 $E_m\subset E_m(B^{p^{m-1}})\subset\cdots\subset E_m(B)$ 中，每一步的 $p$-单项式都线性无关，因为 $E_m(B^{p^{k+1}})\subset E_{k+1}$ 对 $k<m$ 成立。各步单项式相乘表明，$B$ 中指数小于 $p^m$ 的有限支撑单项式组成 $E_m(B)/E_m$ 的基，也组成 $F/F_m$ 的基（张成后由前一个基保证无关）。比较两组系数得到 $F\cap E_m=F_m$。题中的最小 $m$ 不超过 $h$，故 $x^{p^m}\in F_m$。对有理式 $x^{p^m}\in K(F^{p^m})$ 逐项取 $p^m$ 次根，得 $x\in K^{p^{-\infty}}(F)$。

令 $P=K^{p^{-\infty}}$。由可分性，乘法 $P\otimes_K F\to P(F)$ 是同构（张量积为整环，且在 $F$ 上代数）。题面此处张量积的第二因子应为 $F$。若 $F\subset F'\subset E$ 且 $F'/K$ 可分，则同样有 $P\otimes_K F'\simeq P(F')=P(F)$。对 $F\to F'$ 作忠实标量扩张得同构，因此 $F'=F$。这证明任一可区分子扩张的极大性。

**c)** $Z$ 与 $u$ 均在 $K$ 上超越。式 $u=X^{1/p}+Y^{1/p}Z$ 和其逆式表明，添入 $P_K=K^{p^{-\infty}}$ 后 $K(Z)$、$K(u)$ 都生成 $P_K(E)$，故它们都是可区分子扩张。多项式 $T^p-X-YZ^p$ 在 $K(Z)$ 上不可约，因为 $X+YZ^p$ 在 $K(Z)$ 中的 $X$ 偏导为 $1$，不可能是 $p$ 次幂。因此 $u\notin K(Z)$，由极大性，两域没有共同的更大的可分子扩张。

设 $M=K(Z)$，$a=X+YZ^p$。$[M(v):M]=p^2$，因为 $a\notin M^p$。其中唯一的真中间扩张是 $M(v^p)=E$：若 $w=\sum_{i=0}^{p^2-1}b_i v^i$ 满足 $w^p\in M$，按 $i\bmod p$ 分组，利用 $(v^p)^r$ 在 $M$ 上的无关性及 $(a^j)_{0\le j<p}$ 在 $M^p$ 上的无关性，可知 $b_i=0$ 对 $p\nmid i$ 成立。因此 $w\in M(v^p)$，而其外的元素在 $M$ 上次数 $p^2$。因 $E/K$ 不可分，$M$ 在 $E'$ 中仍是极大可分子扩张。但 $v=X^{1/p^2}+Y^{1/p^2}Z^{1/p}$ 不在 $P_K(Z)$，因为未定元 $Z$ 在 $P_K(Z)$ 中无 $p$ 次根，故 $M$ 不可区分。

---
