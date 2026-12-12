## 题面

**第 10 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 p 为素数，令 G 是带有实中心滤过 (G $_{\alpha}$ ) 的群。若关系 x ∈ G $_{\alpha}$ 蕴含 x $^{p}$ ∈ G $_{p\alpha}$，则称滤过 (G $_{\alpha}$ ) 为受限滤过。

**(a)** 证明李代数 $\operatorname{gr}(\mathbf{G})$（与 $(\mathbf{G}_{\alpha})$ 相关）满足 $p.\operatorname{gr}(\mathbf{G}) = 0$，因而可以赋予 $\mathbf{F}_p$ 上的代数结构。

**(b)** 令 $\xi \in \mathrm{gr}_{\alpha}(\mathbf{G})$，令 $x$ 是 $\xi$ 在 $\mathbf{G}_{\alpha}$ 中的一个代表元。证明 $x^{p}$ 在 $\mathrm{gr}_{p\alpha}(\mathbf{G})$ 中的像与 $x$ 的选取无关（使用习题 9(c)）。若将此像记为 $\xi^{[p]}$，证明 $\xi \mapsto \xi^{[p]}$ 是从 $\mathrm{gr}_{\alpha}(\mathbf{G})$ 到 $\mathrm{gr}_{p\alpha}(\mathbf{G}')$ 的线性映射，并且 $(\xi + \xi')^{[p]} = \xi^{[p]} + \xi'^{[p]} + \Delta_p(\xi, \xi')$。（方法相同。）

证明，若 $\xi \in \mathrm{gr}_{\alpha}(\mathbf{G})$ 且 $\eta \in \mathrm{gr}_{\beta}(\mathbf{G})$，则

$$
[ \xi^ {[ p ]}, \eta ] = (\operatorname{ad} \xi) ^ {p} (\eta).
$$

（使用习题 9(d)。）

**(c)** 证明存在唯一的 $p$-映射，它是从 $\operatorname{gr}(\mathbf{G})$ 到自身的映射（第一章，§ 1，习题 20），且延拓了映射 $\xi \mapsto \xi^{[p]}$，该映射定义在各个 $\operatorname{gr}_{\alpha}(\mathbf{G})$ 上。赋予这一结构后，$\operatorname{gr}(\mathbf{G})$ 是一个李 $p$-代数，称为与受限滤过 $(\mathbf{G}_{\alpha})$ 相关的李代数。

## 解答

**(a)** 非零分次只在 $\alpha>0$。此时 $x\in G_\alpha$ 的 $p$ 次幂在 $G_{p\alpha}\subset G_\alpha^+$，故 $p$ 把 $\operatorname{gr}_\alpha(G)$ 消灭。关联李环因此为 $\mathbb F_p$-李代数。

**(b)** 对 $x,y\in G_\alpha$ 使用第 9 题 (c) 的首式。每个 $u_i$ 是长度至少 $i$ 的交换子乘积，代入后在 $G_{i\alpha}$，其 $p$ 次幂在 $G_{pi\alpha}\subset G_{p\alpha}^+$。余项 $w$ 在 $G_{p\alpha}$，其在该层的类是用一次类 $\xi,\eta$ 代入 $w$ 的次数 $p$ 的自由李表达式。第 9 题已证明这在模 $p$ 时是 $\Lambda_p(\xi,\eta)$。故有
$$
[(xy)^p]=[x^p]+[y^p]+\Lambda_p(\xi,\eta)
\quad\text{在 }\operatorname{gr}_{p\alpha}(G).
$$
若 $y\in G_\alpha^+$，则 $[y^p]=0$，且 $\eta=0$，故该式也证明 $x^p$ 的类与代表无关。对整数 $a$，$(x^a)^p=(x^p)^a$ 给出 $(a\xi)^{[p]}=a\,\xi^{[p]}$，可按 $\mathbb F_p$ 解释。题面所说线性只能指这一标量性质，通常不满足加法性，加法由所列 $\Lambda_p$ 修正。

为在不同次数中比较交换子，记录一个加权 Magnus 判准。取有限多个自由字母 $X_i$，赋正权 $\alpha_i$，并映到 $G_{\alpha_i}$ 的元素；Magnus 展开在 $\mathbb F_p$ 上按字的权重比较。若某词 $v$ 的展开减 $1$ 只含权重 $\ge r$（分别 $>r$）的项，则其在 $G$ 中的像属于 $G_r$（分别 $G_r^+$）。证明如下。取足够大的普通长度截断 $M$，使 $(M+1)\min_i\alpha_i>r$，若需严格判准可先把 $r$ 稍加大，因为任一有界权重区间只含有限个单词。截断后将词按 Hall 坐标写为各基本交换子 $c_m$ 的整数次幂的乘积。余词在 $C^{M+1}$，代入后具有足够高的权。Hall 元 $m$ 的权 $\omega_m$ 是其各字母权之和，$g(c_m)-1$ 的首加权项为 Hall 李多项式 $\bar m$，其余项权严格较高：展开群交换子时，每个额外字母均增正权。若指数为 $p^j a$，$p\nmid a$，相应因子的首加权项为 $a\bar m^{p^j}$，权 $p^j\omega_m$。所有同权的这些项线性无关，由 §3 第 4 题 (a) 的 PBW 论证（Hall 基的各元素同时关于各字母次数齐次）。故最低权不会抵消。假设的展开阶迫使每个相关因子的权为 $\ge r$（或 $>r$）。在 $G$ 中，$c_m$ 本身至少有权 $\omega_m$，其 $p^j a$ 次幂由受限性至少有权 $p^j\omega_m$。这就证明判准。

取两字母的权为 $\alpha,\beta$。模 $p$ 的 Magnus 展开中，$(x^p,y)$ 在权 $p\alpha+\beta$ 的首项为 $[x^p,y]$，因为 $g(x^p)=1+x^p$。而 $p$ 重迭代交换子 $(x,(x,\ldots,(x,y)))$ 在这个权的首项为 $(\operatorname{ad}x)^p(y)$。两个式子在结合代数中相等，其差词的展开只含严格更高的权。用刚证的判准，两个元素在 $\operatorname{gr}_{p\alpha+\beta}(G)$ 中同类，故 $[\xi^{[p]},\eta]=(\operatorname{ad}\xi)^p(\eta)$。

**(c)** 记 $L=\operatorname{gr}(G)$，取齐次基 $e_i$，用 PBW 将 $L$ 视为 $U(L)$ 的李子代数。由 (b)，$z_i=e_i^p-e_i^{[p]}$ 与 $L$ 的所有元素交换，因而在 $U(L)$ 中中心化。对 $x=\sum_i a_i e_i$（有限和），定义
$$
x^{[p]}=x^p-\sum_i a_i^p z_i
\quad \text{在 }U(L).
$$
由 Jacobson 加法公式，$x^p-\sum_i a_i^p e_i^p$ 由 $L$ 中的括号组成，故上式在 $L$ 中。中心性给出伴随算子的 $p$ 次幂恒等式，且上式直接给出标量和 Jacobson 加法恒等式。这三条正是受限李结构的公理。由于 (b) 已在每个齐次分量验证同样的加法及标量公式，这一定义延拓原操作。最后这些公式由基上的值唯一决定一般元素的值，所以延拓唯一。

---
