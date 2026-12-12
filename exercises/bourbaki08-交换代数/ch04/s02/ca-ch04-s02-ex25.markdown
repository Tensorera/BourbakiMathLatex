## 题面

**第 25 题**

设 A 是 Lasker 环。设 $a$ 是 A 的理想，$a = \bigcap_{1 \leqslant i \leqslant n} q_i$ 是 $a$ 在 A 中的一个既约准素分解；用 $p_i$ 表示 $q_i$ 的根；设 $\operatorname{Ass}_f(A/a)$ 的极小元是诸 $p_i$ （ $1 \leqslant i \leqslant s$ ），且 $s < n$ 。记 $b = \bigcap_{1 \leqslant i \leqslant s} q_i$ ，$c = \bigcap_{s+1 \leqslant i \leqslant n} q_i$ 。

**(a)** 证明存在 $x \in c$ 使得 $x \notin p_i$ 对 $1 \leqslant i \leqslant s$ 成立，且 $a = b \cap (a + Ax)$ 。

**(b)** 例如设 $p_{s+1}$ 在 $\operatorname{Ass}_{f}(\mathbf{A}/c)$ 中极小。证明 $xp_{s+1} + a \neq Ax + a$ ，且 $a = b \cap (xp_{s+1} + a)$ ；此外，$p_{s+1}$ 在 $\operatorname{Ass}_{f}(\mathbf{A}/b)$ 中极小，其中 $d = xp_{s+1} + a$ 。证明 d 关于 $p_{s+1}$ 的饱和异于 $q_{s+1}$ 。（注意这个饱和不可能含 x。）

## 解答

**(a)** 对每个极小根 $\mathfrak p_i$，其他嵌入根都不包含于它，否则它非极小。因此每个 $\mathfrak q_j$（$j>s$）都含某个在 $\mathfrak p_i$ 外的元素（先在根取元素再取幂）；相乘得 $\mathfrak c\not\subseteq\mathfrak p_i$。有限素理想避让遂给 $x\in\mathfrak c$ 避开全体 $\mathfrak p_i$（$i\le s$）。$x$ 在 $A/\mathfrak b$ 上乘法单射，因为该商嵌入这些准素商的直和。若 $y=y_0+d x\in\mathfrak b$ 且 $y_0\in\mathfrak a$，则 $d\in\mathfrak b$，故 $dx\in\mathfrak b\cap\mathfrak c=\mathfrak a$。这给题列等式；同时证明 $\mathfrak a:(x)=\mathfrak b$，反向包含用 $x\in\mathfrak c$。

**(b)** 令 $\mathfrak p=\mathfrak p_{s+1}$、$\mathfrak d=x\mathfrak p+\mathfrak a$。$\mathfrak p$ 含一个极小根，故 $\mathfrak b\subseteq\mathfrak p$，从 (a) 得
$$
\mathfrak d:(x)=\mathfrak p+(\mathfrak a:(x))=\mathfrak p.
$$
于是 $x\notin\mathfrak d$，$\mathfrak d\ne Ax+\mathfrak a$；由 (a) 也得 $\mathfrak b\cap\mathfrak d=\mathfrak a$。上式又表明 $x$ 不在 $\mathfrak d$ 的 $\mathfrak p$-饱和内，但 $x\in\mathfrak c\subseteq\mathfrak q_{s+1}$，故饱和与该分量不同。

原书将 $\mathfrak p$ 说成 $\operatorname{Ass}_f(A/\mathfrak b)$ 的极小元，这不成立，该集合只有被选出的极小根。即使改作 $A/\mathfrak d$，由上式只能保证 $\mathfrak p$ 伴随，未必极小。取 $A=k[X,Y,Z]$、$\mathfrak m=(X,Y,Z)$、$\mathfrak a=(X)\cap\mathfrak m^2$，于是 $\mathfrak b=(X)$、$\mathfrak c=\mathfrak m^2$，可取 $x=Y^2$。嵌入根 $\mathfrak p=\mathfrak m$ 在 $\operatorname{Ass}_f(A/\mathfrak c)$ 中极小，但 $\mathfrak d$ 容于严格较小的素理想 $(X,Y)$。

为得到后续题所需的非唯一性，可直接对 $\mathfrak d$ 取一既约准素分解。必有一个根为 $\mathfrak p$ 的分量不含 $x$：对各分量取冒号 $(x)$，含 $x$ 的项变全体，其余保持准素与原根（第 17 题）；这些根都包含 $\mathfrak d:(x)=\mathfrak p$，有限交若全都严格大于 $\mathfrak p$，可取各根中在 $\mathfrak p$ 外元素的合适幂再相乘，得到这个冒号理想中在 $\mathfrak p$ 外的元素，矛盾。将 $\mathfrak d$ 的分解和 $\mathfrak b$ 的分解合并得到 $\mathfrak a$ 的分解，再化为既约。$\mathfrak p$ 是 $\mathfrak a$ 的弱伴随素，且 $\mathfrak b$ 没有这个根，合并后的唯一 $\mathfrak p$-分量不能删除。它不含 $x$，故与原来的 $\mathfrak q_{s+1}$ 不同。

---
