## 题面

设 G 是一个群。若 S 是一个单群，则称 S 出现在 G 中，如果存在 G 的两个子群 H、H'，其中 H 是 H' 的正规子群，使得 H'/H 同构于 S。令 in(G) 表示出现在 G 中的单群的同构类集合。

(a) 证明 in(G) = ∅ ⇔ G = {e}.

(b) 若 $\mathbf{H}$ 是 $\mathbf{G}$ 的子群，证明 $\operatorname{in}(\mathbf{H}) \subset \operatorname{in}(\mathbf{G})$ ；此外，若 $\mathbf{H}$ 是正规的，则

$$
\operatorname{in} (\mathrm{G}) = \operatorname{in} (\mathrm{H}) \cup \operatorname{in} (\mathrm{G} / \mathrm{H}).
$$

(c) 设 $\mathbf{G}_1$ 和 $\mathbf{G}_2$ 是两个群。证明以下两个性质的等价性：

(d) $\operatorname{in}(\mathbf{G}_1) \cap \operatorname{in}(\mathbf{G}_2) = \varnothing$ ;

(ii) $\mathbf{G}_1\times \mathbf{G}_2$ 的每个子群都具有形式 $\mathbf{H}_1\times \mathbf{H}_2$ ，其中 $\mathbf{H}_1\subset \mathbf{G}_1$ ， $\mathbf{H}_2\subset \mathbf{G}_2$ 。

（使用习题8。）

\*当 $\mathbf{G}_1$ 和 $\mathbf{G}_2$ 是有限群时，证明（i）和（ii）等价于：

(iii) $\operatorname{Card}(\mathbf{G}_1)$ 和 $\operatorname{Card}(\mathbf{G}_2)$ 是互素的。\*

## 解答

**(a)** 若 $G\ne1$，取 $x\ne e$。当 $x$ 的阶为有限数 $n$ 时，取一个素因子 $p\mid n$，则 $\langle x^{n/p}\rangle$ 是 $p$ 阶单子群。当 $x$ 的阶无限时，$\langle x\rangle/\langle x^p\rangle$ 是 $p$ 阶单商群。反向显然。

**(b)** $H$ 中的单子商也是 $G$ 的单子商。若 $H\lhd G$，$G/H$ 的单子商也可由逆像提升到 $G$。反过来，设 $V\lhd U\le G$，$U/V$ 单。若 $U\cap H$ 在 $U/V$ 中的像非平凡，则它等于 $U/V$，给出
$$
U/V\simeq (U\cap H)/(V\cap H).
$$
否则 $U\cap H\subseteq V$。令 $\pi:G\to G/H$，则 $U\cap VH=V(U\cap H)=V$，从而 $\pi(U)/\pi(V)\simeq U/V$。这证明等式。

**(c)** 对任意子群 $K\le G_1\times G_2$ 应用习题 8。它的投影 $H_i$ 有公共商 $H_1/N_1\simeq H_2/N_2$。若该商非平凡，由 (a)、(b) 它的某个单子商同时出现在 $G_1,G_2$ 中。因此 (i) 保证公共商平凡，此时 $K$ 包含两个投影因子而等于其直积。反之，若两群均有同一个单子商 $H_i/N_i\simeq S\ne1$，则两满射 $H_i\to S$ 的纤维积是投影满到 $H_i$ 的真子群，违反 (ii)。

有限情形下，公共单子商的阶整除两群的阶，故互素蕴含 (i)。若某一素数 $p$ 同时整除两群的阶，柯西定理给出两群中都出现 $C_p$，故 (i) 反过来也蕴含互素。题面在 (c) 中写作 (d) 的第一项即后文所指的 (i)。

---
