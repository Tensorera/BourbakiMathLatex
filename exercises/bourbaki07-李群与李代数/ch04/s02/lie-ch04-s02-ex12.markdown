## 题面

**第 12 题**

设 $(\mathbf{G},\mathbf{B},\mathbf{N},\mathbf{S})$ 为一个 Tits 系统，$\mathrm{W} = \mathrm{N} / (\mathrm{B}\cap \mathrm{N})$ 为其 Weyl 群，I 为与 $(\mathrm{W},\mathrm{S})$ 相关的 $(\mathbf{G},\mathbf{B})$-建筑（习题 10），$\mathbf{C} = \mathbf{C}_e$ 为 I 的典范室。令 $\mathbf{A}_0$ 为与 Coxeter 系统 $(\mathrm{W},\mathrm{S})$ 相关的公寓（§ 1，习题 16）。对所有 $g\in \mathbf{G}$，令 $\varphi_g$ 为从 $\mathbf{A}_0$ 到 I 的映射；它将点 $w\mathrm{W}^{(s)}$（属于 $\mathbf{A}_0$，其中 $w\in \mathrm{W}, s\in \mathrm{S}$）映到 I 的点 $gw\mathrm{G}^{(s)}$。

证明：对所有 $g \in G$，映射 $\varphi_{g}$ 是从 $A_{0}$ 到 I 的一个有编号建筑的同构，其像是由 $gn(C_{e})$（其中 $n \in N$）组成的室的并集。证明 I 配备由 $\varphi_{g}(A_{0})$（其中 $g \in G$）组成的集合 U 后，是一个结构建筑（§1，习题 24）（为证明 (SB 2)，注意若 $g', g'' \in G$，则存在 $b', b'' \in B$ 和 $n \in N$，使得 $g'^{-1}g'' = b'nb''$；于是置 $g = g'b'n$，并证明 $g'(C)$ 和 $g''(C)$ 包含于 $\varphi_{g}(A_{0})$ 中。为证明 (SB 3)，归结到两个公寓 $A' = \varphi_{e}(A_{0})$ 和

$A'' = \varphi_b(A_0)$，其中 $b \in B$，并使用第 5 项命题 2 证明映射 $a \mapsto b(a)$ 固定 $A' \cap A''$ 的各点）。证明 Coxeter 系统 (W, S) 和 I 的编号适配于 (I, U)（§1，习题 24 e)），并且集合 $\mathfrak{I}$，即从 $A_0$ 到 $\mathfrak{U}$ 的各个元素的允许同构，正是 $\varphi_g$（其中 $g \in G$）的集合。

## 解答

由 Bruhat 分解，$N\cap G_X$ 正好是 $W_X$ 在 $N$ 中的原像。故 $wW^{(s)}\mapsto gwG^{(s)}$ 良定义、单射并保编号，且将 $w$ 室映成 $\mathcal C_{gn_w}$。它在环境中给诱导子建筑：若某环境室的各顶点在此并内，平移令 $g=1$，设其代表 $h\in C(w)$。若其 $s$ 型顶点为 $n_vG^{(s)}$，由第 5 项命题 2 得 $vW^{(s)}=wW^{(s)}$，所以该顶点就是 $n_wG^{(s)}$，全室在公寓像内。故 (SB 1) 成立。

若 $g'^{-1}g''=b' n b''$，取 $g=g'b'$，则 $g'\mathcal C_e=g\mathcal C_e$，$g''\mathcal C_e=gn\mathcal C_e$，给出 (SB 2)。对 (SB 3)，将公共室移到基室并令第一公寓为 $A=\varphi_e(A_0)$；另一可写 $bA$，$b\in B$，因为任何含基室的公寓代表可右乘某个 $N$ 元取得 $B$ 内代表。若 $n_vG^{(s)}=b n_wG^{(s)}$，由第 5 项命题 2 得 $vW^{(s)}=wW^{(s)}$，故 $n_vG^{(s)}=n_wG^{(s)}$，可知 $b$ 逐点固定 $A\cap bA$。左乘 $b$ 即所需同构。

编号已在每个薄公寓上与 Coxeter 编号一致，由 §1 习题 24(e) 的唯一性，它适配。任一允许公寓参数化与某个 $\varphi_g$ 只差 $A_0$ 的允许自同构，后者由 $W$ 给出，且可将它吸收入 $g$ 右边的 $N$ 代表。故全体参数化恰为 $\varphi_g$。

---
