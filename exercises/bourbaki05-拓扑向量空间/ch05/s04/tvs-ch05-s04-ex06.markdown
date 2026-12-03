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

---
