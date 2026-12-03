## 题面

设 $\mathrm{A}$ 是一个交换环，$\mathrm{S}$ 是一个 Azumaya A-代数（习题 8）。

a) 证明 S 的中心（我们把它与 A 等同）是 A-模 S 的一个直因子（利用习题 7, d)）。

b) 设 M 是一个 (S,S)-双模；用 $\mathcal{Z}(M)$ 表示 M 的由满足对每个 $s \in S$ 有 sm = ms 的元素 m 组成的 A-子模。由习题 8, a) 推出典范同态 $S \otimes_{A} \mathcal{Z}(M) \to M$ 是双射的。

c) 映射 $N \mapsto \mathcal{Z}(N)$ 是从 M 的 $(S, S)$-子双模所成之集到 $\mathcal{Z}(M)$ 的 A-子模所成之集上的一个递增双射；逆双射把 $\mathcal{Z}(M)$ 的一个 A-子模 N 映到 M 的 $(S, S)$-子双模 SN。特别地，映射 $s \mapsto s \cap A$ 是从 S 的双边理想所成之集到 A 的理想所成之集上的一个递增双射。

d) 设 $\rho : \mathrm{S} \to \mathrm{T}$ 是一个 A-代数同态，$\mathrm{S}'$ 是 $\rho(\mathrm{S})$ 在 T 中的交换子。证明典范同态 $\mathrm{S} \otimes_{\mathrm{A}} \mathrm{S}' \to \mathrm{T}$ 是双射的（对 (S,S)-双模 T 应用 $a$））。

e) 假设每个满足对 A 的每个极大理想 m 有 $\dim_{\mathrm{A/m}}(\mathrm{L}/\mathfrak{m}\mathrm{L}) = 1$ 的投射 A-模 L 都是秩 1 自由的（例如当环 A 是局部环或主理想整环时就是这种情形）。证明 A-代数 S 的每个自同态 f 都是一个内自同构（对 (S,S)-双模 $S^{f}$ 应用 a)，并利用习题 8, a) 证明 A-模 $\mathcal{Z}(S^{f})$ 是投射的）。

## 解答

**(a)** Azumaya 代数 $S$ 忠实且有限生成投射，其中心由结构映射识别为 $A$。第 7 题 (d) 说明这个单位嵌入 $A\to S$ 是 $A$ 模的分裂单射。

**(b)** 将 $M$ 视为 $E=S\otimes_A S^\circ$ 模。由第 8 题 (i)，$S$ 给出 $A$ 模范畴与 $E$ 模范畴的 Morita 等价，故典范求值映射
$$
S\otimes_A \operatorname{Hom}_E(S,M)\longrightarrow M
$$
是同构。$E$ 线性映射由在 $1$ 的值决定，可能的值恰为满足 $sm=ms$ 的元素。于是这个同构就是 $S\otimes_A \mathcal Z(M)\to M,\ s\otimes m\mapsto sm$。

**(c)** 上述同构是自然的，两个 Morita 等价函子正合且互逆，因而在子模格上互为逆。具体地，从 $N\subset\mathcal Z(M)$ 产生的子双模就是 $S\otimes_A N$ 在求值下的像 $SN$；从任何子双模取中央元就是逆操作。取 $M=S$，其中央元子模为 $A$，子双模为双边理想，即得最后断言。

**(d)** 经 $\rho$ 将 $T$ 视为 $(S,S)$ 双模。此时 $\mathcal Z(T)$ 就是 $S'$。由 (b)，乘法映射 $S\otimes_A S'\to T,\ s\otimes t\mapsto\rho(s)t$ 双射，且由于两种像可交换，它是代数同构。

**(e)** 在 $S^f$ 上取左作用通常、右作用经 $f$。令 $L=\mathcal Z(S^f)=\{u:su=uf(s)\text{ 对所有 }s\}$。由 (b)，$S\otimes_A L\simeq S^f$，其底层 $A$ 模就是 $S$。由 (a)，$L$ 是 $S\otimes_A L$ 的 $A$ 模直和因子，故有限生成投射。在每个极大理想的纤维取维数，这个同构给出 $\dim S(\mathfrak m)\dim L(\mathfrak m)=\dim S(\mathfrak m)\ne0$，所以 $L(\mathfrak m)$ 维数为 $1$。按假设 $L$ 有一个自由生成元 $u$。求值同构就是 $s\mapsto su$，因此右乘 $u$ 双射，$u$ 是单位。关系 $su=uf(s)$ 遂给出 $f(s)=u^{-1}su$，故为内自同构。

---
