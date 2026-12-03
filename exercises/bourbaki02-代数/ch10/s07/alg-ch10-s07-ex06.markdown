## 题面

设 M 为一个右 A-模，N 为一个左 A-模。对 $n \geqslant 0$ ，我们用 $\mathcal{T}_{n}(M, N)$ 表示三元组 $(P, p, q)$ 的集合，其中 P 是由有限生成自由 A-模构成的复形，使得 $P_{r} = 0$ 对 $r < 0$ 与 $r > n$ 成立，且 $p: P \to N$ 与 $q: P^{*} \to M(n)$ 是 A-复形的态射（我们用 $P^{*}$ 表示 Homgr 复形 $_{A}$ $(P, A)$ ）。两个元素 $(P, p, q)$ 与 $(P', p', q')$ （属于 $\mathcal{T}_{n}(M, N)$ ）称为相连的，如果存在态射 $u: P \to P'$ 使得 $p = p' \circ u$ 与 $q' = q \circ 'u$ ；我们用 $T_{n}(M, N)$ 表示 $\mathcal{T}_{n}(M, N)$ 对于使两个相关元素等价的最细等价关系所作的商（参见 II，第 52 页，习题 9）。a) 证明 $T_{n}(M, N)$ 与 Tor $_{n}^{A}$ $(M, N)$ 等同。

b) 设 $(\mathcal{E}):0\to \mathrm{M}^{\prime}\stackrel {i}{\to}\mathrm{M}\stackrel {\pi}{\to}\mathrm{M}^{\prime \prime}\to 0$ 为右 A-模的一个正合列。描述连接同态 $\partial :\mathbf{T}_n(\mathbf{M}'',\mathbf{N})\to \mathbf{T}_{n - 1}(\mathbf{M}',\mathbf{N})$ ，它由 $\partial (\mathcal{E},\mathbf{N})$ 利用之前的等同关系而得到。

$(\mathrm{If}(\mathbf{P},p,q)\in\mathcal{T}_{n}(\mathbf{M}^{\prime\prime},\mathbf{N}),\text{证明我们有}\partial(\mathbf{P},p,q)=(\overline{\mathbf{P}},\overline{p},\overline{q}),\text{其中}\overline{\mathbf{P}}\text{ 是将 } \mathbf{P}_{n}\text{ 替换为 0 后得到的 } \mathbf{P},\overline{p}\text{ 是由 } p\text{ 导出的态射，而 }(\overline{q})^{n-1}: \mathbf{P}_{n-1}^{*}\to\mathbf{M}^{\prime}\text{ 等于 }u^{n-1},u\text{ 是从 } \mathbf{P}^{*}\text{ 到复形 (Con (i)) (n) 中的态射，使得 }\pi\circ u^{n}=q^{n}.)$

## 解答

**a)** 有限自由性给出 $M\otimes_A P_n\simeq\operatorname{Hom}_{A^{\mathrm{op}}}(P_n^*,M)$；在此同构下，$q$ 的链映射条件正是相应张量 $z$ 为循环。固定 $N$ 的自由分解 $L\to N$。因 $P$ 各项投射，$p$ 可提升为 $h:P\to L$，且任意两提升同伦。将三元组送到 $(1\otimes h)z$ 的同调类。连接定义与对偶的自然性保证此类在每条连接边上不变，故给出自然映射 $T_n\to\operatorname{Tor}_n$。

反过来，$M\otimes L_n$ 中的任一循环只涉及有限个基元；递归添入这些基元的微分支撑，可将它放在 $L$ 截断到 $n$ 的一个有限自由子复形上，以限制后的增广和对应的 $q$ 得三元组。故映射满。对任一原三元组，所选 $h$ 的各项像也有有限支撑，可通过这样一个有限子复形分解，与在该子复形上的循环表示直接相连。

最后，若两个循环同调，可先放进同一个有限自由子复形 $D$，并把它们的差写为 $\sum_j m_j\otimes d b_j$，将有限多个 $d b_j$ 也放进 $D_n$。令 $F$ 为在度 $n$ 的有限自由复形，基 $v_j$，微分为零。把 $D\oplus F$ 上的循环取为第二个循环加 $\sum_j m_j\otimes v_j$。它有到 $D$ 的两次连接，一次在 $F$ 上送 $v_j\mapsto d b_j$，另一次送零，两次都在 $D$ 上恒等。若 $n=0$，这些边界也被增广杀死，仍为所需映射。两连接的像恰是原来的两个循环。这证明单射，也把同调的群结构传到三元组的等价类上。

**b)** 用 (a) 中的张量识别，给 $z\in M''\otimes_A P_n$ 取提升 $\tilde z\in M\otimes_A P_n$。其微分在 $P_{n-1}$ 的自由性下唯一写成 $(i\otimes1)y$，$y\in M'\otimes_A P_{n-1}$，且 $y$ 为循环。这就是连接同态的逐链定义。去掉度 $n$ 后，$y$ 对应 $\bar q^{n-1}$。等价地，先把 $q^n$ 提升为 $u^n:P_n^*\to M$；它与对偶微分的复合落到 $i(M')$，从而确定 $u^{n-1}$。按题设的对偶及锥移位符号，这是 $u:P^*\to\operatorname{Con}(i)(n)$ 的链条件，给出的 $u^{n-1}$ 正是 $y$ 的张量对偶。故所述三元组代表边界类。对 $n=0$ 时连接靶为零，可只把公式应用于 $n\ge1$。

---
