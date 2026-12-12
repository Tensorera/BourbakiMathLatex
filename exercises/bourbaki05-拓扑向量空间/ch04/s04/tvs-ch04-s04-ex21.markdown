## 题面

设 E 与 F 是两个 Banach 空间。我们称从 E 到 F 中的一个连续线性映射为 Fredholm 算子（或拟同构），如果 $u^{-1}(0)$ 是有限维的且 $u(\mathrm{E})$ 有有限余维数（这蕴含 $u(\mathrm{E})$ 在 F 中是闭的且 u 是一个严格态射）；数 $\operatorname{Ind}(u) = \operatorname{codim}(u(\mathrm{E})) - \dim(u^{-1}(0))$ 称为 u 的指标。

**a)** 证明：${}^t u: \mathrm{F}' \to \mathrm{E}'$ 也是一个 Fredholm 算子，并且 $\operatorname{Ind}({}^t u) = -\operatorname{Ind}(u)$ 。

**b)** 若 $u: \mathrm{E} \to \mathrm{F}$ 与 $v: \mathrm{F} \to \mathrm{G}$ 是两个 Fredholm 算子，则 $v \circ u: \mathrm{E} \to \mathrm{G}$ 也是，且 $\operatorname{Ind}(v \circ u) = \operatorname{Ind}(u) + \operatorname{Ind}(v)$ 。

**c)** 若 $w: E \to F$ 是一个有限秩或范数足够小的连续线性映射，则 $u + w$ 是一个 Fredholm 算子，且 $\operatorname{Ind}(u + w) = \operatorname{Ind}(u)$ （利用 IV, 第 65 页的 exerc. 17, c) 及 18, b)）。

## 解答

记 $\operatorname{coker}u=F/u(E)$，指标采用题设的余核维数减核维数。

**(a)** $u^\top$ 的核是 $u(E)^\circ$，同构于 $(\operatorname{coker}u)'$。它的像是 $(\ker u)^\circ$：任一消灭 $\ker u$ 的连续线性型，经 $E/\ker u\simeq u(E)$ 可下降为 $u(E)$ 上的连续线性型，再由 Hahn–Banach 延拓到 $F$。于是余核同构于 $(\ker u)'$。两维数有限且互换，得所求。

**(b)** 有正合序列
$$
0\to\ker u\to\ker(vu)\xrightarrow{u}\ker v
\to\operatorname{coker}u\xrightarrow{v}\operatorname{coker}(vu)
\to\operatorname{coker}v\to0.
$$
其中 $\ker v\to\operatorname{coker}u$ 取模 $u(E)$，最后一个箭头由模更大的 $v(F)$ 给出。各核等于前一像：例如 $[f]$ 被 $v$ 送为零恰当且仅当 $v(f)=v(u(e))$，即 $f-u(e)\in\ker v$。该序列也表明 $\ker(vu)$、$\operatorname{coker}(vu)$ 有限维，所以复合为 Fredholm。取各项维数交错和，得指标相加。

**(c)** 分解 $E=G\oplus K$、$F=u(E)\oplus C$，其中 $K=\ker u$，$C$ 是有限维闭补。对小范数扰动，$v=u+w$ 从 $G$ 到 $u(E)$ 的块 $A$ 仍可逆（Neumann 级数）。写矩阵 $v=\bigl(\begin{smallmatrix}A&B\\D&J\end{smallmatrix}\bigr)$，用可逆块三角变换消去 $B,D$，化为 $A$ 和 $S=J-DA^{-1}B:K\to C$ 的直和。于是指标为 $\dim C-\dim K$，且其核、余核有限维，像闭。

若 $w$ 有限秩，$N=\ker w$ 闭且有限余维，$u(N)$ 在 $u(E)$ 闭（如第 12 题用 $N+\ker u$），且在 $F$ 有限余维。对所有 $t\in[0,1]$，$u+tw$ 在 $N$ 上等于 $u$，所以值域含 $u(N)$，闭且有限余维；其核与 $N$ 的交为 $\ker u\cap N$，且模此交可单射入 $E/N$，故核有限维。由小扰动结论，指标沿这个连续路径局部常值，区间连通则前后值相同。

---
