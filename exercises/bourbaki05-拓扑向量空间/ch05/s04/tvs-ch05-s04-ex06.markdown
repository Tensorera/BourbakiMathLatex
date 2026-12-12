## 题面

设 E 是希尔伯特空间，M、N 是 E 的两个闭子空间，$M^{\circ}$、$N^{\circ}$ 是它们各自的正交补；用 $p_{M}$、$p_{N}$ 分别表示到 M 与 N 上的正交投影，使 $1_{E} - p_{M}$、$1_{E} - p_{N}$ 分别是到 $M^{\circ}$ 与 $N^{\circ}$ 上的正交投影。置 $u_{\mathrm{NM}} = (1_{\mathrm{E}} - p_{\mathrm{N}}) p_{\mathrm{M}}$ 与 $\delta(\mathbf{M}, \mathbf{N}) = \|u_{\mathrm{NM}}\|$；我们有 $\delta(\mathbf{M}, \mathbf{N}) = \delta(\mathbf{N}^{\circ}, \mathbf{M}^{\circ}) \leqslant 1$；关系 $\delta(\mathbf{M}, \mathbf{N}) < 1$ 蕴含 $M \cap N^{\circ} = \{0\}$。

**a)** 用 $\tilde{\mathbf{M}}$ 表示 $\mathbf{M}$ 中 $\mathbf{M} \cap \mathbf{N}^{\circ}$ 的正交补，并设 $\varepsilon(\mathbf{M}, \mathbf{N}) = \delta(\tilde{\mathbf{M}}, \mathbf{N})$。证明（用习题 5 的记号）$\ell(u_{\mathrm{NM}}) = \mathbf{M} \cap \mathbf{N}^{\circ}$，并由此推出 $\varepsilon(\mathbf{M}, \mathbf{N}) = \langle u_{\mathrm{NM}} \rangle \leqslant \delta(\mathbf{M}, \mathbf{N})$；此外，若 $\mathbf{M} \cap \mathbf{N}^{\circ} = \{0\}$（特别地，若 $\delta(\mathbf{M}, \mathbf{N}) < 1$），则 $\varepsilon(\mathbf{M}, \mathbf{N}) = \delta(\mathbf{M}, \mathbf{N})$。

**b)** 对从 E 到其自身的连续线性映射 $u$，我们称 $u$ 的余范数为数 $c(u) = \inf \|u(x)\|/\|x\|$，其中 $x$ 取遍所有 $\neq 0$ 且与 $u^{-1}(0)$ 正交的向量组成的集（若 $u = 0$，置 $c(u) = 1$）。为使 $u(\mathrm{E})$ 在 E 中是闭的，必要且充分的是 $c(u) > 0$（I, p. 17, th. 1）。我们有 $c(u^{*}) = c(u)$。

**c)** 设 $v_{\mathbf{NM}} = p_{\mathbf{N}}p_{\mathbf{M}}$。证明

$$
\varepsilon (\mathbf {M}, \mathbf {N}) ^ {2} + c (v _ {\mathbf {N M}}) ^ {2} = 1
$$

（注意 $\|u_{\mathrm{NM}}(x)\|^{2} + \|v_{\mathrm{NM}}(x)\|^{2} = \|p_{\mathrm{M}} \cdot x\|^{2}$，且 $v_{NM}$ 的核是 $M^{\circ} + (M \cap N^{\circ})$，并由此推出 $\langle u_{NM}\rangle^{2} \leqslant 1 - c(v_{\mathrm{NM}})^{2}$。）

**d)** 由 b) 与 c) 推出 $\varepsilon(\mathrm{N}, \mathrm{M}) = \varepsilon(\mathrm{M}, \mathrm{N})$，并利用 a) 推出 $\varepsilon(\mathrm{M}^{\circ}, \mathrm{N}^{\circ}) = \varepsilon(\mathrm{M}, \mathrm{N})$。

**e)** 置 $g(\mathbf{M}, \mathbf{N}) = \|p_{\mathbf{M}} - p_{\mathbf{N}}\|$（cf. V, p. 64, 习题 17）。证明

$$
g (\mathbf {M}, \mathbf {N}) = \sup (\delta (\mathbf {M}, \mathbf {N}), \delta (\mathbf {N}, \mathbf {M}))
$$

（注意 $p_{\mathbf{M}} - p_{\mathbf{N}} = (1_{\mathrm{E}} - p_{\mathbf{N}})p_{\mathbf{M}} - p_{\mathbf{N}}(1_{\mathrm{E}} - p_{\mathbf{M}})$）；由此推出 $\varepsilon (\mathbf{M},\mathbf{N})\leqslant g(\mathbf{M},\mathbf{N})$。若 $\mathbf{M}\cap \mathbf{N}^{\circ} = \mathbf{N}\cap \mathbf{M}^{\circ} = \{0\}$，则我们有关系式 $\varepsilon (\mathbf{M},\mathbf{N}) = \delta (\mathbf{M},\mathbf{N}) = \delta (\mathbf{N},\mathbf{M}) = g(\mathbf{M},\mathbf{N})$。若 $g(\mathbf{M},\mathbf{N}) < 1$，则 $\mathbf{M}\cap \mathbf{N}^{\circ} = \mathbf{N}\cap \mathbf{M}^{\circ} = \{0\}$。

**f)** 设 $Q_{M}$、$Q_{N}$ 是 E 中两个连续投影，它们的像分别为 M 与 N；给出关系式 $g(\mathrm{M}, \mathrm{N}) \leqslant \|Q_{\mathrm{M}} - Q_{\mathrm{N}}\|$ 的另一个证明（V, p. 64, exerc. 17）。（注意，对所有 $x \in E$，我们有 $\|(1_{E} - Q_{M}).x\|^{2} + \|Q_{M}^{*}.x\|^{2} = \|x\|^{2} + \|(Q_{\mathrm{M}} - Q_{\mathrm{M}}^{*}).x\|^{2}$，把这一关系式应用于 $x = (p_{\mathrm{M}} - p_{\mathrm{N}}).y$，并注意关系式 $(1_{\mathrm{E}} - Q_{\mathrm{M}})(p_{\mathrm{M}} - p_{\mathrm{N}}) = (Q_{\mathrm{M}} - Q_{\mathrm{N}}) p_{\mathrm{N}}$ 与 $(p_{\mathrm{M}} - p_{\mathrm{N}}) Q_{\mathrm{M}} = (1_{\mathrm{E}} - p_{\mathrm{N}})(Q_{\mathrm{M}} - Q_{\mathrm{N}}).$）

## 解答

记 $P=p_M,Q=p_N$。取 $(I-Q)P$ 的伴随即得 $\delta(M,N)=\delta(N^\perp,M^\perp)$，且它是两个收缩的乘积。若 $0\ne x\in M\cap N^\perp$，该算子固定 $x$，故 $\delta=1$。

**a)** 保持满范数 $\|u_{NM}x\|=\|x\|$ 的非零向量恰为 $M\cap N^\perp$，因为两个正交投影须分别取等。故当 $\delta=1$，此交正是 $\ell(u_{NM})$，其补上的限制范数来自 $\widetilde M$，于是 $\varepsilon$ 是次范数。当 $\delta<1$ 时交为零，$\varepsilon=\delta$。这时题面的 $\ell(u)=M\cap N^\perp$ 以及次范数公式一般不成立：在二维取两条不同而不正交的直线，$\ell(u_{NM})=M$，次范数为零，但 $\varepsilon=\delta>0$。

**b)** 若 $u\ne0$，限制 $u:(\ker u)^\perp\to u(E)$ 为连续双射，$c(u)>0$ 恰为逆有界；当像闭由开映射定理得逆有界，反之有界下界给像完备而闭。若像闭，这个逆的伴随是 $u^*$ 在 $(\ker u^*)^\perp$ 上的逆，故 $c(u)=c(u^*)$。若一边像闭则另一边也闭（同一伴随逆），所以非闭情形两者都零；零算子按约定。

**c)** $\ker(QP)=M^\perp\oplus(M\cap N^\perp)$，故其正交补为 $\widetilde M$。在 $\widetilde M$ 的单位球面，$\|Qx\|^2+\|(I-Q)x\|^2=1$。一个取下确界，另一个取上确界，得题式。若补为零，$QP=0,\varepsilon=0$，结论由约定仍成立。

**d)** $QP$ 与 $PQ$ 互为伴随，b)、c) 得 $\varepsilon$ 对称。再由 u 的伴随识别与 a) 的分情形：若 $\delta=1$ 用次范数对偶性；若 $\delta<1$ 则两端 $\varepsilon$ 等于相同的 $\delta$。这给交换正交补的等式，再用对称性得题式。

**e)** $(P-Q)x=(I-Q)Px-Q(I-P)x$ 的两项像正交，且分别只依赖于 $Px$ 和 $(I-P)x$。因此范数是这两个块范数的最大值，第二块用伴随识别为 $\delta(N,M)$。其余断言由 a) 及开头的非零交判据。

**f)** 对 $x\in M$，$\|(Q_M-Q_N)x\|=\|x-Q_Nx\|\ge d(x,N)$，故 $\delta(M,N)\le\|Q_M-Q_N\|$；对 $x\in N$ 交换同理。用 e) 即得。

---
