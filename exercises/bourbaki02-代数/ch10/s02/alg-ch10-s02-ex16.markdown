## 题面

¶ 设 C 是一个 A-复形， $(F^{p}C)_{p\in\mathbf{Z}}$ 是 C 的子复形的一个递减序列。

a) 对于 $p,q,r\in\mathbf{Z}$ ，设 $M_{r}^{pq}$ 为 $(F^{p}C)^{p+q}$ 中满足 $dx\in F^{p+r}C$ 的元素 x 组成的集合；对 $r\geqslant0$ ，我们设 $E_{r}^{pq}=M_{r}^{pq}/(d(M_{r-1}^{p-r+1,q+r-2})+M_{r}^{p+1,q-1})$ ，并用 $d_{r}:E_{r}^{pq}\to E_{r}^{p+r,q-r+1}$ 表示由 $d$ 通过取商得到的同态。证明对 $r\geqslant0$ 存在同构 $\alpha_{r}:H(E_{r})\to E_{r+1}$ ，使得序列 $(E_{r},d_{r})_{r\geqslant2}$ （配备映射 $\alpha_{r}$ ）是一个谱序列。我们有

$$
\mathrm{E} _ {0} ^ {p q} = (\mathrm{F} ^ {p} \mathrm{C}) ^ {p + q} / (\mathrm{F} ^ {p + 1} \mathrm{C}) ^ {p + q}.
$$

b) 我们假设 $\bigcup_{p} \mathbf{F}^{p} \mathbf{C} = \mathbf{C}$ 并且对于每个 $n$ ，存在一个整数 $p$ 使得 $(\mathbf{F}^{p} \mathbf{C})^{n} = 0$ 。证明在 $a)$ 中定义的谱序列收敛（习题 14）于分次 A-模 $\mathrm{H}(\mathbf{C})$ ，它配备分次子模序列 $\mathbf{F}^{p} \mathbf{H}(\mathbf{C}) = \operatorname{Im} \mathbf{H}(i_{p})$ ，其中 $i_{p}: \mathbf{F}^{p} \mathbf{C} \to \mathbf{C}$ 是典范单射。

c) 若 $\mathbf{F}^0\bar{\mathbf{C}} = \mathbf{C}$ ，则 A-模 $\mathbf{E}_r^{pq}$ 对 $p < 0$ 为零；若 $(\mathbf{F}^p\mathbf{C})^n = 0$ （当 $p > n$ ），则有 $\mathbf{E}_r^{pq} = 0$ （对 $q < 0$ ）。d) 设 $\mathbf{C}'$ 为第二个复形， $(\mathbf{F}^p\mathbf{C}')_{p\in \mathbb{Z}}$ 为 $\mathbf{C}'$ 的子复形的一个递减序列， $\mathbf{E}'$ 为相应的谱序列。设 $u:\mathbf{C}\to \mathbf{C}'$ 是复形的态射，使得 $u(\mathbf{F}^p\mathbf{C})\subset \mathbf{F}^p\mathbf{C}'$ 对所有 $p$ 成立。证明 $u$ 诱导谱序列的一个态射 $\tilde{u}:\mathbf{E}\to \mathbf{E}'$ 。

d) 沿用 $d$ ) 的记号，设 $v: \mathbf{C} \to \mathbf{C}'$ 是第二个态射，使得 $v(\mathbf{F}^p \mathbf{C}) \subset \mathbf{F}^p \mathbf{C}'$ 对所有 $p$ 成立，并设 $h$ 为联系 $u$ 与 $v$ 的一个同伦。设 $k$ 为一个整数 $\geqslant 0$ ，使得 $h(\mathbf{F}^p \mathbf{C}) \subset \mathbf{F}^{p-k} \mathbf{C}'$ 对所有 $p$ 成立。证明 $\tilde{u}_r = \tilde{v}_r$ 当 $r > k$ 。

## 解答

a) 写 $Z_r^p(n)=\{x\in F^pC^n:dx\in F^{p+r}C^{n+1}\}$。分母最后一项的下标应为 $r-1$。例如取两项复形 $k\xrightarrow{1}k$ 在上升次数 $0,1$，令 $F^0C=F^1C=C$、$F^2C=0$。则 $E_0^{0,0}=0$，但按原分母得到 $E_1^{0,0}=k$。正确的分母为
$$
D_r^p(n)=dZ_{r-1}^{p-r+1}(n-1)+Z_{r-1}^{p+1}(n).
$$
两项均含于 $Z_r^p(n)$。微分杀掉第一项，并把第二项送到目标分母的第一项。若 $x$ 在该页为循环，则 $dx=dy+z$，其中 $y\in Z_{r-1}^{p+1}(n)$，$z\in Z_{r-1}^{p+r+1}(n+1)$。故 $x-y\in Z_{r+1}^p(n)$，可用它代表同调类。反之 $Z_{r+1}^p(n)$ 的元素在该页为循环。它映到同调为零恰当它可写成 $dv+w$，其中 $v\in Z_r^{p-r}(n-1)$，$w\in Z_{r-1}^{p+1}(n)$。这里旧分母的低过滤边界已包含在 $dZ_r^{p-r}(n-1)$ 内。又 $dw=dx\in F^{p+r+1}$，故 $w\in Z_r^{p+1}(n)$。这恰给出下一页分母，证明 $\alpha_r$。

b) 固定 $(p,n)$，$Z_r^p(n)$ 因高过滤逐次为零而最终等于 $F^pC^n\cap\ker d$。随着 $r$ 增大，$dZ_{r-1}^{p-r+1}(n-1)$ 的并恰为 $F^pC^n\cap dC^{n-1}$，由穷尽性可知。借 a) 的代表元描述，这同时证明正则性，并把 $E_\infty^{p,n-p}$ 等同于
$$
\frac{F^p C^n\cap\ker d}{(F^{p+1}C^n\cap\ker d)+(F^pC^n\cap dC^{n-1})}.
$$
此即同调中所给过滤的伴随分次。该过滤穷尽且逐次向上为零，故收敛。

c) 第一条件使 $p<0$ 的相邻过滤项相同，给出该带的 $E_0$ 消失；第二条件在 $q<0$ 时使 $F^pC^{p+q}=0$，给出另一带的消失。以后各页是上一页的子商，消失保持。

d) 保过滤的链映射把 $Z_r,D_r$ 送到目标的同名模。传递到商后与各 $d_r$ 交换，且 a) 的代表元描述给出与 $\alpha_r$ 的相容性。

e) 对 $x\in Z_r^p(n)$，有 $(u-v)x=dhx+hdx$（可调整同伦的符号）。由 $r>k$，
$$
hx\in F^{p-r+1}C'^{n-1},\quad d(hx)\in F^pC'^n,\quad
hdx\in F^{p+1}C'^n,\quad d(hdx)=(u-v)dx\in F^{p+r}C'^{n+1}.
$$
第二关系由第一式以及 $u,v$ 保过滤得到。于是两项各落在 $D_r^p(n)$ 的一个加数中，证明相等。

---
