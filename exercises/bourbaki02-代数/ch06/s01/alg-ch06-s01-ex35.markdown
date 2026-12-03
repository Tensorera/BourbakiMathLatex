## 题面

序群 G 中的主集 A 称为有限生成的，如果存在有限集 F 使得 $A = \langle F \rangle$ 。我们称 G 是半阿基米德的，如果每个有限生成的主集在幺半群 $\mathfrak{M}(G)$ 中都可逆。每个格序（相应地，阿基米德）群都是半阿基米德的（习题 31，a)）。

a) 证明每个滤过的半阿基米德群都是格序的（若 $nx \geqslant 0$ ，考虑主集 $\langle F \rangle$ ，其中 $F = \{0, x, \ldots, (n - 1)x\}$ ，并利用习题 30 的 g) 以及它可逆这一事实）。

b) \* 设 K 是字典序积 $R \times R$ ，而 G 是（通常的）乘积群 $K \times R$ 。设 $\theta$ 是满足 $0 < \theta < 1$ 的无理数，并设 H 是由 $((1, 0), 0)$ 、$((\theta, 0), \theta)$ 与 $((0, x), 0)$ （其中 x 遍历 R）生成的子群。证明 H 作为两个全序群的乘积的子群，不是半阿基米德的（考虑由 H 的两个元素 $((1,0),0)$ 与 $((\theta ,0),\theta)$ 生成的主集，并证明它不可逆）。\*

c) 设 G 是一个半阿基米德滤过群；证明 $\mathfrak{M}(G)$ 中由诸有限生成主集及其逆元生成的子幺半群是一个格序群（参见 VI，第 31 页，习题 13，b)）。

d) \* 设 $\theta > 0$ 是一个无理数，并设 $G$ 是群 $\mathbf{Z} \times \mathbf{Z}$ ，其中正元素之集 $P$ 取为 $(x, y)$ （满足 $x \geqslant 0$ 且 $y \geqslant \theta x$ ）所成之集。证明 $G$ 是阿基米德群，但在 $\mathfrak{M}(G)$ 中，一个非 $\langle a \rangle$ 形式的有限生成主集的逆元不是有限生成的。\*

## 解答

**a)** 设 $nx\ge0$，取 $F=\{0,x,\ldots,(n-1)x\}$ 和 $A=\langle F\rangle$。因 $nx\ge0$ 且 $0\in F$，有 $x+F\subset A$，故 $x+A=\langle x+F\rangle\subset A$。$A$ 可逆，习题 30 g) 给出 $x\ge0$。由习题 21，$G$ 格可序，即序同构于某个格序群的子群。

题面和英译本写的是“格序”，但这一更强结论有反例，即下文 d) 的 $G$。用 d) 的坐标 $(x,t)=(x,y-\theta x)$，$(0,0),(1,-\theta)$ 的共同下界为 $x\le0,\ t\le-\theta$ 的群元素。其第一坐标达到 $0$，第二坐标的上确界为 $-\theta$，因 $y-\theta x$ 在整数约束 $x\le0$ 下仍稠密。但 $(0,-\theta)$ 不属于群，故不存在下确界；该群是滤过的（给定两点，可先取够大的整数第一坐标，再取够大的整数 $y$），并且阿基米德，因而半阿基米德。

**b)** 写 $H$ 的元素为 $((m+n\theta,t),n\theta)$，$m,n\in\mathbb Z$、$t\in\mathbb R$。令 $A$ 为题给两元素生成的主集。其共同下界必须满足 $n\le0$，且字典序的第一坐标 $m+n\theta$ 不超过 $\theta$。后一关系必严格，因为 $m+n\theta=\theta$ 由无理性迫使 $m=0,n=1$。所以对每对给出共同下界的 $m,n$，任意 $t\in\mathbb R$ 都同样给出共同下界。一个元素支配全体共同下界的条件与其自己的 $t$ 坐标无关：若首坐标恰等于某共同下界的首坐标，它无法支配该处的所有 $t$；若首坐标更大，字典序的第二坐标不起作用。故 $A$ 在平移 $z=((0,-1),0)$ 下保持不变。这个 $z<0$，由习题 30 g)，$A$ 不可逆。

**c)** 在 $\mathfrak M(G)$ 中，有限生成主集组成子幺半群 $N$，因为 $\langle F\rangle\oplus\langle F'\rangle=\langle F+F'\rangle$。其下确界为 $\langle F\cup F'\rangle$，所以 $N$ 在整个幺半群中对下确界封闭。各元素在 $\mathfrak M(G)$ 中可逆，按习题 13 b)，由这些元素及逆元生成的群为格序群。

**d)** 映射 $(x,y)\mapsto(x,y-\theta x)$ 将 $G$ 识别为坐标序 $\mathbb R^2$ 的一个子群，因此它阿基米德。写第二坐标为 $t$。在 $x$ 任意给定上界或下界时，所有允许的 $t=y-\theta x$ 仍在实线上稠密，因为无理数 $\theta$ 的整数倍模 $1$ 在正、负的任意尾部都稠密。

若 $A=\langle F\rangle$，$F$ 有限且非空，令 $\alpha=\min_F x$、$\beta=\min_F t$。在 $m(F)=\{(x,t)\in G:x\le\alpha,\ t\le\beta\}$ 中，第一坐标达到 $\alpha$，第二坐标可从下方逼近 $\beta$，故
$$
A=\{(x,t)\in G:x\ge\alpha,\ t\ge\beta\}.
$$
同理，$A$ 的坐标下确界分别是 $\alpha,\beta$，故由习题 30 f) 得
$$
A^{-1}=\{(x,t)\in G:x\ge-\alpha,\ t\ge-\beta\}.
$$
取 $F$ 中一个第二坐标为 $\beta$ 的元素 $v$。若其第一坐标为 $\alpha$，则 $A=\langle v\rangle$。故当 $A$ 非单元素生成时，$x(v)>\alpha$。无理性意味着第二坐标在 $G$ 中唯一确定一个元素，所以只有 $-v$ 的第二坐标等于 $-\beta$；但它的第一坐标 $-x(v)<-\alpha$，故 $-v\notin A^{-1}$。若 $A^{-1}$ 有有限生成集，其第二坐标最小值必须等于 $-\beta$（由上述主集公式和坐标下确界），与 $-\beta$ 在 $A^{-1}$ 中无法达到矛盾。

---
