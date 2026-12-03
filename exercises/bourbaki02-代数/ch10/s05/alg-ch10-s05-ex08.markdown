## 题面

设 P, Q 为两个 A-复形。假设 P 下有界且 Q 上有界，或者存在整数 d 使得每个 A-模都有长度为 $\leqslant d$ 的投射分解。

a) 证明存在两个谱序列 'E 和 ``E，收敛到同一个分次 k-模，使得

$$
^ {\prime} \mathrm{E} _ {2} ^ {p q} = \mathrm{H} ^ {p} (\mathrm{Ext} _ {\mathrm{A}} ^ {q} (\mathrm{P}, \mathrm{Q})) \quad^ {\prime \prime} \mathrm{E} _ {2} ^ {p q} = \bigoplus_ {q ^ {\prime} + q ^ {\prime \prime} = q} \mathrm{Ext} _ {\mathrm{A}} ^ {p} (\mathrm{H} _ {q ^ {\prime}} (\mathrm{P}), \mathrm{H} ^ {q ^ {\prime \prime}} (\mathrm{Q}))
$$

$(\text{或} \operatorname{Ext}_{\mathbf{A}}^{q}(\mathbf{P}, \mathbf{Q}) \text{ 表示与双复形相关联的复形 } \oplus \operatorname{Ext}_{\mathbf{A}}^{q}(\mathbf{P}_{r}, \mathbf{Q}^{s}))$ .

b) 若 P 是投射的或 Q 是内射的，则谱序列 ``E 收敛到 H(Homgr $_A$ (P, Q))。若 H(P) 是投射的或 H(Q) 是内射的，则谱序列 'E 收敛到 Homgr $_A$ (H(P), H(Q))。

## 解答

**(a)** 令 $\mathcal P$ 为 $P$ 的 Cartan–Eilenberg 投射分解，$\mathcal I$ 为 $Q$ 的对偶内射余分解。可用对边界和同调的分解、余分解和马蹄引理同时给各项及循环作分解。固定一个分解或余分解次数时，沿原复形次数的复形分裂为其同调和可缩复形。对 $\mathcal P,\mathcal I$ 取 Hom 双复形，一方向是合并的分解、余分解次数，另一方向是原复形的 Hom 次数。先取分解次数的上同调，对于各 $P_r,Q^s$ 得 $\operatorname{Ext}_A^q(P_r,Q^s)$；再沿原次数取全上同调，得第一式。交换次序时，原次数上可缩的因子给可缩 Hom 复形，只剩下对同调的 Hom；再沿分解次数取上同调，得
$$
\prod_{q'+q''=q}\operatorname{Ext}_A^p(H_{q'}(P),H^{q''}(Q)).
$$
若 $P$ 下有界且 $Q$ 上有界（按同调编号），则其差次数上的分量有限，积与直和相同，两个过滤在各全次数有限。若全局投射维数至多 $d$，由 Ext 消失，内射维数也至多 $d$。选择两种分解的长度至多 $d$，则合并分解次数有界，各全次数的两个过滤仍有限。沿原 Hom 次数所用的积是正合的，故这个证明在此情形给出的公式用积。

**(b)** 若 $P$ 逐项投射或 $Q$ 逐项内射，第一式在正 Ext 次数消失，余下的上同调为 $H(\operatorname{Homgr}_A(P,Q))$。若 $H(P)$ 投射或 $H(Q)$ 内射，则第二式在正 Ext 次数消失，余下的是 $\operatorname{Homgr}_A(H(P),H(Q))$。两种谱序列共享极限，故分别给出题中所列的极限。

无界时原文在 (a) 写直和，与 (b) 的极限矛盾。例如取有限域 $A=k$，$P,Q$ 在每个整数次数均为 $k$，微分全零。全局投射维数为零，且条件 (b) 的两种假设都满足。题写的直和第二页坍缩，每个总次数的唯一非零过滤商是可数个 $k$ 的直和；但 $\operatorname{Homgr}_k(P,Q)$ 在该次数是可数个 $k$ 的积，两者基数不同。应使用上面的积，且第一式的原 Hom 全复形也用积。

---
