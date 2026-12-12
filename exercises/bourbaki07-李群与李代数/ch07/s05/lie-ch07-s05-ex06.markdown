## 题面

**第 6 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是 $\mathfrak{gl}(V)$ 的半单子代数，$\mathbf{T}(V) = \bigoplus_{n=0}^{\infty} \mathbf{T}^{n}(V)$ 是 V 的张量代数，$\mathbf{T}(V)^{\mathfrak{g}}$ 是 $\mathbf{T}(V)$ 中在 g 下不变的元素之集（参见第三章附录），$\overline{g}$ 表示这样的 $u \in \mathfrak{gl}(V)$ 组成的集合：u.x = 0 对一切 $x \in \mathbf{T}(V)^{\mathfrak{g}}$ 成立。我们将证明 $\overline{g} = g$ 。

**a)** 证明 g 在 V 的对偶 V* 上的表示同构于它在 $\bigwedge^{p-1}V$ 上的表示，其中 $p = \dim V$ （利用 g 含于 $\mathfrak{sl}(V)$ 这一事实）。推出 $\mathbf{T}_{n,m} = \mathbf{T}^{n}(\mathrm{V}) \otimes \mathbf{T}^{m}(\mathrm{V}^{*})$ 中在 g 下不变的每个元素都在 $\overline{g}$ 下不变，且 $\overline{g}$ 是代数的（习题 5）。

**b)** 设 W 是某个 $T_{n,m}$ 的向量子空间。假设 W 在 g 下稳定。证明 W 在 $\overline{g}$ 下稳定（若 $e_{1},\ldots,e_{r}$ 是 W 的基，注意 $e_{1}\wedge\cdots\wedge e_{r}$ 在 g 下不变，从而在 $\overline{g}$ 下不变）。

推出 g 是 $\overline{g}$ 的理想，且 $\overline{g}/g$ 交换（参见命题 4 的证明）。我们有 $\overline{g} = g \times c$ ，其中 c 是 $\overline{g}$ 的中心。

**c)** 设 R 是 $\mathfrak{gl}(V)$ 中由 1 与 g 生成的结合子代数。证明 c 含于 R 的中心（注意 $\overline{g}$ 含于 R 的双交换子，而后者等于 R）。推出 c 的元素都是半单的。

**d)** 设 $x \in c$ 。证明 x 的复本属于 c（第一章 §5 习题 14）。证明 $\operatorname{Tr}(sx) = 0$ 对一切 $s \in g$ 成立；推出 $\operatorname{Tr}(sx) = 0$ 对一切 $s \in \overline{g}$ 成立，从而 x 幂零（同前引）。

**e)** 证明 $\mathfrak{c} = 0$ 且 $\overline{\mathfrak{g}} = \mathfrak{g}$ ，把 $c$ 与 $d$ ) 结合起来。

## 解答

**(a)** 若 $V=0$，结论立即成立。令 $p=\dim V\ge1$。因为 $\mathfrak g=[\mathfrak g,\mathfrak g]$，它消去顶外幂 $\bigwedge^pV$，该外幂可经交替化视为纯张量幂的子空间。故 $\overline{\mathfrak g}$ 也消去它，所以 $\overline{\mathfrak g}\subseteq\mathfrak{sl}(V)$。固定一个非零体积元，标准配对 $\bigwedge^{p-1}V\otimes V\to\bigwedge^pV$ 于是给出 $\mathfrak{sl}(V)$-同构 $\bigwedge^{p-1}V\simeq V^*$，特别是 $\mathfrak g$ 和 $\overline{\mathfrak g}$ 的同构。将 $V^*$ 依此嵌入纯张量幂，任一混合张量不变元即识别为纯张量不变元，故也被 $\overline{\mathfrak g}$ 消去。并且 $\overline{\mathfrak g}$ 是代数的：对任一元素的复本，按定义它也消去所有原元素消去的纯张量不变元。

**(b)** 若 $\dim W=r>0$，则 $\mathfrak g$ 在顶外幂 $\bigwedge^rW$ 上的作用是 $\operatorname{Tr}(x|_W)=0$，因为 $\mathfrak g$ 等于自己的导出代数。将 $\bigwedge^r T_{n,m}$ 经交替化嵌入另一个混合张量幂，由（a）知其外积 $w=e_1\wedge\cdots\wedge e_r$ 也被 $\overline{\mathfrak g}$ 消去，则 $W$ 被保持：若 $y\in W$，有 $y\wedge w=0$，对其施任一导出作用得 $x(y)\wedge w=0$，即 $x(y)\in W$。零维 $W$ 也自动保持。

取 $W=\mathfrak g\subseteq \operatorname{End}(V)=T_{1,1}$，得 $\mathfrak g\triangleleft\overline{\mathfrak g}$。再取 $W=\mathfrak g+ky$（$y\in\overline{\mathfrak g}$），它也是 $\mathfrak g$-稳定，故商的每条直线都由伴随作用保持。保持所有直线的线性算子是标量，而 $y$ 的伴随消去它自己的商类，故在商上为零；若该商类原本为零，理想性也给同一结论。因此商交换。半单理想 $\mathfrak g$ 有中心化子直和因子，而此因子同构于交换商，故为 $\overline{\mathfrak g}$ 的中心 $\mathfrak c$。

**(c)** 每个与 $R$ 交换的算子都是 $\mathfrak g$-不变的混合张量，所以（a）说明 $\overline{\mathfrak g}$ 与之交换，即包含于 $R$ 的双交换子。$V$ 是忠实半单 $R$-模，因为 $\mathfrak g$ 的表示完全可约，故 $R$ 半单且双交换子等于 $R$。因此 $\mathfrak c\subseteq R$，且它与生成 $R$ 的 $\mathfrak g$ 对易，故在 $Z(R)$ 中。半单结合代数的中心是有限域扩张的积，特征零下各扩张可分，所以其中元素在 $V$ 上作用为半单算子。

**(d)** 若 $x\in\mathfrak c$，其复本 $x'$ 按（a）仍在 $\overline{\mathfrak g}$ 中。因 $x$ 消去 $T_{1,1}$ 中的 $\mathfrak g$，复本 $x'$ 也消去它，即 $x'$ 中心化 $\mathfrak g$，故 $x'\in\mathfrak c$。对 $s\in\mathfrak g$，写成交换子的和，用 $x$ 与 $\mathfrak g$ 对易得 $\operatorname{Tr}(sx)=0$。

事实上对 $s\in\overline{\mathfrak g}$ 也是零。扩到代数闭包，按（c）的半单性用 $x$ 的本征空间 $V_\lambda$ 分解 $V$。这些空间均在 $\mathfrak g$ 下稳定，且 $s$ 与 $x$ 交换而保持它们。由（b）的外幂论证，$s$ 消去每个 $V_\lambda$ 的顶外幂，所以 $\operatorname{Tr}(s|_{V_\lambda})=0$。这里（a）仍可扩域，因为每个固定张量次数的不变空间是有限线性方程组的核。于是
$$
\operatorname{Tr}(sx)=\sum_\lambda\lambda\operatorname{Tr}(s|_{V_\lambda})=0.
$$
特别对 $x$ 的每个复本成立。由第一章 §5 第 14 题的迹判据，$x$ 幂零。

**(e)** 由（c）、（d），中心的每个元素既半单又幂零，只能为零。由（b）的直积分解，$\overline{\mathfrak g}=\mathfrak g$。

---
