## 题面

**第 26 题** ¶

设 A 是一个 Lasker 环，其中每个异于 A 的理想在 A 中都有唯一的既约准素分解。

**(a)** 证明对每个理想 $\mathfrak{a} \neq \mathbf{A}$ ，$\operatorname{Ass}_f(\mathbf{A} / \mathfrak{a})$ 的所有元素在这个集中都是极小的（用习题 25 (b)）。设 $\{0\} = \bigcap_{1 \leqslant i \leqslant n} q_i$ 是 $\mathbf{A}$ 中的一个既约准素分解，$p_i$ 是 $q_i$ （ $1 \leqslant i \leqslant n$ ）的根。证明 $\mathbf{A}$ 的每个异于诸 $p_i$ 的素理想都是极大的（用习题 24 (c)）。若 $p$ 是 $\mathbf{A}$ 的素理想，$q$ 是含于 $p$ 且使 $p / q$ 在 $\mathbf{A} / q$ 中为幂零理想的理想，证明每个理想 $\mathfrak{a}$ （满足 $q \subset \mathfrak{a} \subset p$ ）都是 $p$ -准素的。由此推出，若某个 $p_i$ 不是极大的，则 $p_i$ 是唯一的 $p_i$ -准素理想，且 $p_i^2 = p_i$ （用习题 16）。

**(b)** 证明在 A 中，每个由等于自身根的理想组成的递增序列都是平稳的。由此推出，每个严格递增的理想序列 $(\mathfrak{a}_n)$ ，若每个商 $\mathfrak{a}_n / \mathfrak{a}_{n-1}$ 在 $\mathbf{A} / \mathfrak{a}_{n-1}$ 中含非幂零元素，则它是有限的。由此得出，对 A 的每个素理想 $\mathfrak{p}$ ，存在一个以 $\mathfrak{p}$ 为根的准素理想，它是有限生成的。特别地，诸 $\mathfrak{p}_i$ 中每个非极大的都是有限生成的，从而含有一个生成它的幂等元 $e_i$ （第 II 章，§ 4，习题 15）。

**(c)** 证明对 $i \neq j \mathfrak{p}_i + \mathfrak{p}_j = \mathbf{A}$ （考虑 $e_i + e_j - e_i e_j$ ，若 $\mathfrak{p}_i$ 与 $\mathfrak{p}_j$ 不是极大的）。由此得出 $\mathbf{A}$ 同构于有限多个环 $\mathbf{A}_i = \mathbf{A} / \mathfrak{q}_i$ 的乘积，这些环满足：或者 $\mathbf{A}_i$ 是局部环，其极大理想是幂零理想；或者 $\mathbf{A}$ 是一个整环，其中每个素理想 $\neq \{0\}$ 都是极大的，且每个理想 $\neq\{0\}$ 只含于有限多个极大理想 * （参见 § 1，习题 2）。* 证明逆命题。

## 解答

**(a)** 若某真理想的弱伴随集合有嵌入素，第 25 题 (b) 最后构造给出两个不同的既约分解，与唯一性矛盾。故每个这样的弱伴随素都极小。特别地，$0$ 的各根 $\mathfrak p_i$ 正是 $A$ 的极小素。任何不在其中的素理想若又不极大，便与某个在它之下的 $\mathfrak p_i$ 及在它之上的极大理想组成三项严格链，第 24 题 (c) 又和唯一性矛盾。

若 $\mathfrak q\subseteq\mathfrak a\subseteq\mathfrak p$，且 $\mathfrak p/\mathfrak q$ 为零根中的理想，则 $\sqrt{\mathfrak a}=\mathfrak p$。故 $V(\mathfrak a)$ 的唯一极小点是 $\mathfrak p$，由无嵌入素可知 $\operatorname{Ass}_f(A/\mathfrak a)=\{\mathfrak p\}$，即准素。若非极大的 $\mathfrak p_i$ 有真子理想 $\mathfrak q$ 是 $\mathfrak p_i$-准素，第 16 题会构造介于 $\mathfrak q$ 和 $\mathfrak p_i$ 之间的不准素理想，矛盾。故 $\mathfrak p_i$ 是唯一的 $\mathfrak p_i$-准素理想；而 $\mathfrak p_i^2$ 有根 $\mathfrak p_i$，也准素，故等于 $\mathfrak p_i$。

**(b)** 对递增根理想列，对应闭集 $V(I_j)$ 递减。有限个 $\mathfrak p_i$ 中哪些仍属于 $V(I_j)$，终会稳定；其对应的整块 $V(\mathfrak p_i)$ 随后也全部保留。在稳定的首个阶段，$V(I_j)$ 是有限个极小点的闭包之并，因为该理想有有限准素分解；其余极小点都是极大理想，闭包仅为单点。往后只可能从这有限个额外点中删除，所以序列稳定。若理想的严格上升列每次都有非幂零的新元，根每次严格增大，故不可能无限。为给定 $\mathfrak p$ 找有限生成的同根理想，从 $0$ 开始，若当前根尚不等于 $\mathfrak p$，在 $\mathfrak p$ 中取一个根外元素添加为生成元。根严格上升，所需步数有限，最终根为 $\mathfrak p$。该理想由 (a) 准素。若 $\mathfrak p_i$ 非极大，则由 (a) 所得理想就是 $\mathfrak p_i$，它有限生成且幂等。因此它由一个幂等元生成（行列式技巧给 $e_i\in\mathfrak p_i$ 使 $(1-e_i)\mathfrak p_i=0$，遂 $e_i^2=e_i$ 且 $\mathfrak p_i=Ae_i$）。

**(c)** 若二极小素中有一个极大，则它们之和若真便导致另一个包含于这个极大素，矛盾。若都非极大，其和由幂等元 $e=e_i+e_j-e_ie_j$ 生成。若 $e\ne1$，非零理想 $(1-e)A$ 被 $\mathfrak p_i+\mathfrak p_j$ 零化，故其某个弱伴随素包含二者。该弱伴随素也是 $A$ 的弱伴随素，只能是某个极小素，这不可能包含二者。因此 $e=1$。两两互素也传给各 $\mathfrak q_i$（反之若极大理想含其和，亦含两个根）。中国剩余定理给 $A\simeq\prod_i A/\mathfrak q_i$。

当 $\mathfrak p_i$ 极大，因子只有一个素理想，故它是局部环，其极大理想为零根，即各元素幂零，原文的 nil ideal 不要求整个理想的某个统一幂为零。当 $\mathfrak p_i$ 非极大，$\mathfrak q_i=\mathfrak p_i$，该因子整，且非零素理想均极大。任何非零理想由 Lasker 性只有有限个极小素在其上，且这些已是极大素，故也只被有限个极大理想包含。

反过来，极大理想为零根的局部环中每个真理想本身准素，所以既约分解唯一。在后一类整环中，零理想为素；对非零真理想 $I$，在包含它的有限多个极大理想 $\mathfrak m$ 处局部化，$I A_\mathfrak m$ 只有该局部极大素，故准素。收缩的交为 $I$，因为可在某个极大理想处检测任一非零的 $A/I$ 类。所有根都是极小的，故分量分别等于在该根处的饱和（第 20 题），唯一。有限积的理想按因子分解，这些性质遂传给积。

---
