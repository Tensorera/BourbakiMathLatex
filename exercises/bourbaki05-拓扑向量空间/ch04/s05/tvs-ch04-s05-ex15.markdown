## 题面

设 E 为具有 Banach 基 $(e_n)$ 的 Banach 空间（练习 14）；则存在唯一的序列 $(e_n')$ 在 E 的对偶 $E'$ 中，使每个 $x \in E$ 关于 Banach 基 $(e_n)$ 的表达式可写成 $x = \sum_{n=0}^{\infty} \langle x, e_n' \rangle e_n$ 。

**a)** 设 $\mathrm{F}_n$ 为 $\mathbf{E}$ 的由诸 $e_m$ （指标满足 $m \geqslant n$ ）生成的闭向量子空间。对每个 $x' \in \mathbf{E}'$ ，用 $\| x' \|_n$ 表示线性型 $x'$ 在 $\mathrm{F}_n$ 上的限制的范数。证明：为使 $(e_n')$ 是 $\mathbf{E}'$ 的 Banach 基，必要且充分的是对每个 $x' \in \mathbf{E}'$ ，序列 $(\| x' \|_n)$ 趋于 0。（考虑转置 ${}^t P_n$ 并估计范数 $\| {}^t P_n \cdot x' - x' \|$ 。）这时称 Banach 基 $(e_n)$ 为收缩的。

**b)** 假设 Banach 基 $(e_n)$ 是收缩的。证明对每个点 $x''$ （E 的双对偶 $\mathrm{E}''$ 的），和的序列 $\sum_{m=0}^{n} \langle e_m', x'' \rangle e_m$ 在 E 中有界（考虑转置 $t^t P_n$ ）

在 $\mathrm{E}''$ 中）。反之，对每个标量序列 $(a_{n})$ ，若和的序列 $\sum_{m=0}^{n} a_{m} e_{m}$

在 E 中有界，则存在唯一的 $x'' \in E''$ 使 $\langle e_{n}', x'' \rangle = a_{n}$ 对所有 n 成立（利用 $E''$ 中闭球关于拓扑 $\sigma(E'', E')$ 的紧性）。

**c)** E 中的 Banach 基 $(e_n)$ 称为完全的，如果对每个标量序列 $(a_n)$ ，当和的序列 $\sum_{m=0}^{n} a_m e_m$ 有界时，级数 $\sum_{n=0}^{\infty} a_n e_n$ 收敛。若 $(e_n)$ 是 E 的收缩基，则基 $(e_{n}^{\prime})$ （$E^{\prime}$ 的）是完全的（利用 $E^{\prime}$ 中闭球关于 $\sigma(\mathrm{E}^{\prime},\mathrm{E})$ 的紧性）。 d) 一般地，序列 $(e_{n}^{\prime})$ 是闭子空间 $F^{\prime}$ （即 E 的强对偶 $E^{\prime}$ 中由诸 $e_{n}^{\prime}$ 生成的闭子空间）的 Banach 基，且存在一个从 E 到强对偶 $F^{\prime\prime}$ （$F^{\prime}$ 的）中的单射连续线性映射 J，使 $\langle J.x,z^{\prime}\rangle=\langle x,z^{\prime}\rangle$ 对所有 $x\in E$ 和所有 $z^{\prime}\in F^{\prime}$ 成立。证明存在常数 K>0 使 $\|J.x\|\geqslant K.\|x\|$ ，且若基 $(e_{n})$ 是完全的，则 J 是从 E 到拓扑向量空间 $F^{\prime\prime}$ 上的同构。

**d)** 证明为使 $\mathbf{E}$ 自反，必要且充分的是基 $(e_n)$ 既收缩又完全（利用 $b$ ）。

## 解答

记 $M=\sup_n\|P_n\|<\infty$，定义 $e_n'$ 使 $(P_n-P_{n-1})x=e_n'(x)e_n$。这些是连续线性型，由展开的唯一性，所求的 $e_n'$ 唯一。令 $Q_n={}^{t}P_n$，则 $Q_nx'=\sum_{k\le n}x'(e_k)e_k'$。

**a)** 对 $F_{n+1}$ 上的向量，$P_n$ 为零，而 $(I-P_n)E\subset F_{n+1}$。所以
$$
\|x'\|_{n+1}\le \|x'-Q_nx'\|\le(1+M)\|x'\|_{n+1}.
$$
系数由在 $e_k$ 处求值唯一确定，故 $(e_n')$ 成为 $E'$ 的基正好等价于 $Q_nx'\to x'$ 对所有 $x'$ 成立，即所述收缩判据。

**b)** 对 $x''\in E''$，$P_n''x''$ 就是 $\sum_{k\le n}x''(e_k')e_k$ 的典范像。这由 $Q_n$ 的公式逐个测试 $x'\in E'$ 得出。其范数至多 $M\|x''\|$。反过来，若 $s_n=\sum_{k\le n}a_ke_k$ 有界，在 $E''$ 的某闭球内取其弱星聚点 $x''$，就有 $x''(e_k')=a_k$。若基收缩，$e_k'$ 的线性张成在 $E'$ 稠密，故该 $x''$ 唯一。

**c)** 若基收缩，且 $\sum_{k\le n}a_ke_k'$ 有界，则由 $E'$ 的闭球弱星紧，在其中取弱星聚点 $x'$。对 $e_k$ 求值得 $x'(e_k)=a_k$。由 a) 中 $(e_n')$ 是 $E'$ 的基，$\sum_ka_ke_k'$ 必按范数收敛到 $x'$。故这个对偶基完全。

**c) 末的 d)。** 一般地，$Q_n$ 在 $F'=\overline{\operatorname{span}}\{e_k'\}$ 上一致有界，且因在各有限线性组合上最终恒等，由稠密性得 $Q_nx'\to x'$ 对 $x'\in F'$ 成立。所以 $(e_n')$ 是 $F'$ 的基。定义 $Jx\in(F')'$ 为在 $F'$ 上与 $x$ 配对。显然 $\|Jx\|\le\|x\|$，且 $J$ 单射，因为坐标 $e_k'$ 分离 $E$ 的点。又对 $\|x'\|\le1$ 有 $Q_nx'\in F'$、$\|Q_nx'\|\le M$，故 $\|P_nx\|\le M\|Jx\|$。取极限得到 $\|Jx\|\ge \|x\|/M$。

设原基完全。给 $z''\in(F')'$，令 $a_k=z''(e_k')$、$s_n=\sum_{k\le n}a_ke_k$。对 $x'\in F'$ 有 $(Js_n)(x')=z''(Q_nx')$，故 $\|Js_n\|\le M\|z''\|$，由下界可知 $s_n$ 有界。完全性给出 $s_n\to x\in E$，于是 $Jx=z''$，因为二者在所有 $e_k'$ 上一致。由上下范数界，$J$ 是拓扑同构。

**最后一问（原版 e)）。** 若原基既收缩又完全，则 $F'=E'$，所以前段的 $J$ 即为到 $E''$ 的典范同构，$E$ 自反。反过来若 $E$ 自反，若 $F'\ne E'$，Hahn–Banach 给出非零 $x''\in E''$ 消灭 $F'$。由自反性它来自 $x$，而 $e_k'(x)=0$ 对所有 $k$ 成立，故 $x=0$，矛盾。因此基收缩。对任意有界部分和序列，b) 的 $x''$ 来自 $E$ 中的某点，它的基展开正是这些部分和，故它们收敛，基完全。

---
