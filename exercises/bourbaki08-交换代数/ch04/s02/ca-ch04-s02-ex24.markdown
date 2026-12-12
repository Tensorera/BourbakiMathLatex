## 题面

**第 24 题** ¶

在 Lasker 环 A（习题 23）中，设 $p_1, p_2, p_3$ 是三个不同的素理想，满足 $p_1 \subset p_2 \subset p_3$ ；设 $x_2 \in p_2 - p_1, x_3 \in p_3 - p_2$ 。如有必要，把 $p_2$ 与 $p_3$ 分别换成含于 $p_2, p_3$ 且分别含 $x_2$ 与 $x_3$ 的素理想，我们便可设 $p_2$ 在 $\operatorname{Ass}_f(A / (p_1 + Ax_2))$ 中极小，且 $p_3$ 在 $\operatorname{Ass}_f(A / p_2 + Ax_3)$ 中极小。考察理想 $a = p_1 + x_2p_3$ 。

**(a)** 证明 $x_{2} \notin \mathfrak{a}$ ，且 $x_{3}^{k} \notin \mathfrak{a}$ 对每个整数 $k > 0$ 成立；由此推出 $\mathfrak{a}$ 在 A 中不是准素的。证明 $\mathfrak{p}_{2}$ 是 $\operatorname{Ass}_f(\mathbf{A} / \mathfrak{a})$ 的极小元。

**(b)** 设 $\mathfrak{a} = \bigcap_{i=1}^{n} \mathfrak{q}_i$ 是 $\mathfrak{a}$ 在 $\mathbf{A}$ 中的一个既约准素分解，$\mathfrak{p}_i'$ 是 $\mathfrak{q}_i$ 的根；设 $\mathfrak{p}_3 \notin \mathfrak{p}_i'$ 对 $1 \leqslant i \leqslant s$ 成立，$\mathfrak{p}_3 \subset \mathfrak{p}_i'$ 对 $s + 1 \leqslant i \leqslant n$ 成立；证明必有 $s < n$ ，且 $x_2 \in \mathfrak{q}_i$ 对 $1 \leqslant i \leqslant s$ 成立。证明存在指标 $i \geqslant s + 1$ 使 $\mathfrak{p}_3 = \mathfrak{p}_i'$ 。（用反证法论证：在相反情形，将存在 $y \notin \mathfrak{p}_3$ 使得 $y \in \mathfrak{q}_i$ 对所有 $i \geqslant s + 1$ 成立；于是 $x_2y \in \mathfrak{a}$ ，证明这个关系与 $y \notin \mathfrak{p}_3$ 矛盾。）

由此得出 $\mathfrak{p}_3$ 是 $\operatorname{Ass}_f(A / a)$ 的一个非极小元；我们用 $\mathfrak{q}_3'$ 表示 $a$ 在 $A$ 中的、在上面的分解中对应于它的准素分量。

**(c)** 设 $\mathfrak{b} = \mathfrak{p}_2 \cap \mathfrak{q}_3'$ ；另一方面，设 $m > 0$ 使得 $x_3^m \in \mathfrak{q}_3'$ ，并设 $\mathfrak{c} = \mathfrak{b} + Ax_3^{2m}$ 。证明 $\mathfrak{c}$ 关于 $\mathfrak{p}_3$ 的饱和是一个 $\mathfrak{p}_3$ -准素理想 $\mathfrak{q}_3''$ （证明 $\mathfrak{p}_3$ 的每个元素都有一个幂在 $\mathfrak{q}_3''$ 中，方法是利用 $\mathfrak{p}_2 + Ax_3$ 关于 $\mathfrak{p}_3$ 的饱和是准素的这一事实）。另一方面证明 $x_3^m \notin \mathfrak{q}_3''$ ，且 $\mathfrak{b} = \mathfrak{p}_2 \cap \mathfrak{q}_3''$ ；于是理想 $\mathfrak{b}$ 有两个不同的既约准素分解。

## 解答

所列的极小性归约可分别取含 $\mathfrak p_1+(x_2)$ 且包含于原 $\mathfrak p_2$ 的极小素，再取含新 $\mathfrak p_2+(x_3)$ 且包含于原 $\mathfrak p_3$ 的极小素。

**(a)** 模 $\mathfrak p_1$ 后可在整环中消去非零的 $x_2$。若 $x_2\in\mathfrak a$，消去它将得 $1\in\mathfrak p_3$，矛盾。又 $\mathfrak a\subseteq\mathfrak p_2$ 而 $x_3\notin\mathfrak p_2$，故任何 $x_3^k$ 都不在 $\mathfrak a$。$x_2x_3$ 却在 $\mathfrak a$，故它非准素。若 $\mathfrak a\subseteq\mathfrak p\subseteq\mathfrak p_2$ 且 $\mathfrak p$ 素，则 $x_3\notin\mathfrak p$，从 $x_2x_3\in\mathfrak a$ 得 $x_2\in\mathfrak p$。所选极小性给 $\mathfrak p=\mathfrak p_2$，故 $\mathfrak p_2$ 为 $V(\mathfrak a)$ 的极小点，也为弱伴随集合的极小点。

**(b)** 对每个不包含 $\mathfrak p_3$ 的根 $\mathfrak p_i'$，取 $y_i\in\mathfrak p_3\setminus\mathfrak p_i'$。由 $x_2y_i\in\mathfrak a\subseteq\mathfrak q_i$ 和准素性得 $x_2\in\mathfrak q_i$。因为 $x_2\notin\mathfrak a$，至少一个根包含 $\mathfrak p_3$。若所有这些根都严格大于 $\mathfrak p_3$，可对每项取根中在 $\mathfrak p_3$ 外的一个元素，取幂令其落入相应 $\mathfrak q_i$，再把它们相乘得到 $y\notin\mathfrak p_3$ 且属于所有这些分量。于是 $x_2y\in\mathfrak a$，模 $\mathfrak p_1$ 消去 $x_2$ 给 $y\in\mathfrak p_3$，矛盾。故有根恰为 $\mathfrak p_3$ 的分量 $\mathfrak q_3'$，给非极小弱伴随素。还可见 $x_2\notin\mathfrak q_3'$：否则同样方法只对根严格大于 $\mathfrak p_3$ 的分量取上述乘积（允许空积），仍会得到同一矛盾。

**(c)** $\sqrt{\mathfrak b}=\mathfrak p_2$，所以 $\sqrt{\mathfrak c}=\sqrt{\mathfrak p_2+(x_3)}$。在 $\mathfrak p_3$ 处局部化，按所选极小性后者是唯一极大素，故 $\mathfrak c_\mathfrak p_3$ 准素。收缩即得 $\mathfrak q_3''$ 为 $\mathfrak p_3$-准素。若 $x_3^m\in\mathfrak q_3''$，则有 $s\notin\mathfrak p_3$ 与 $d\in A$ 使 $s x_3^m-d x_3^{2m}\in\mathfrak b$。模 $\mathfrak p_2$ 消去 $x_3^m$ 得 $s-d x_3^m\in\mathfrak p_2$，矛盾。

若 $z\in\mathfrak p_2\cap\mathfrak q_3''$，取 $s\notin\mathfrak p_3$ 使 $s z-b_0=d x_3^{2m}$，其中 $b_0\in\mathfrak b$。模 $\mathfrak p_2$ 得 $d\in\mathfrak p_2$，而 $x_3^{2m}\in\mathfrak q_3'$，故右边在 $\mathfrak b$，所以 $s z\in\mathfrak b$。$\mathfrak p_2$ 与 $\mathfrak q_3'$ 都对 $A\setminus\mathfrak p_3$ 饱和，故 $z\in\mathfrak b$，得到等式。两分解均既约：$x_2\in\mathfrak p_2\setminus\mathfrak b$，而对应两准素分量都含一个 $x_3$ 的幂、并非包含于 $\mathfrak p_2$。它们由是否含 $x_3^m$ 区分。

---
