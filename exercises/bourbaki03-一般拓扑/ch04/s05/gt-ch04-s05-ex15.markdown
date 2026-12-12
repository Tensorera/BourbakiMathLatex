## 题面

¶ 设 $(x_n)$ 是有限实数的序列，$(p_n)$ 是有限实数 $\geqslant 0$ 的序列，满足 $\lim_{n\to \infty}\left(\sum_{i=0}^{n}p_i\right) = +\infty$ 。令 $y_n = \left(\sum_{i=0}^{n}p_ix_i\right) / \left(\sum_{i=0}^{n}p_i\right)$ ，这里 $n$ 取使 $\sum_{i=1}^{\infty}p_i \neq 0$ 的那些值。试证 $\liminf_{n\to \infty}x_n \leqslant \liminf_{n\to \infty}y_n \leqslant \limsup_{n\to \infty}y_n \leqslant \limsup_{n\to \infty}x_n$ 。

设 H 是序列 $(x_{n})$ 在 $\overline{R}$ 中的聚点所成之集的任一非空子集。试证：序列 $(p_{n})$ （有限实数 $\geqslant0$ 的）可以这样确定，使得 $\lim_{n\to\infty}\left(\sum_{i=0}^{n}p_{i}\right)=+\infty$ ，并且使相应的序列 $(y_{n})$ 的聚点所成之集包含 H。[化归到 H 可数的情形，然后用归纳法定义 $(p_{n})$ ，取其各项为 o 或 1]。

由此推出：序列 $(x_{n})$ 在 $\overline{\mathbf{R}}$ 中收敛，当且仅当序列 $(y_{n})$ 在 $\overline{\mathbf{R}}$ 中收敛——对每个序列 $(p_n)$ （其项为数 $\geqslant 0$ 且满足 $\lim_{n\to \infty}\left(\sum_{i = 0}^{n}p_i\right) = +\infty .$ ）皆然。

## 解答

把 $P_n=\sum_{i=0}^n p_i$ 记为累计权，$y_n$ 在 $P_n>0$ 时定义。若有限 $c>\limsup x_n$，则充分晚的 $x_i\le c$，故
\[
y_n-c=\frac{\sum_{i=0}^n p_i(x_i-c)}{P_n}\le \frac{C}{P_n}
\]
其中 $C$ 为固定的有限前缀贡献上界。因 $P_n\to\infty$，得到 $\limsup y_n\le c$。让 $c$ 逼近界，得 $\limsup y_n\le\limsup x_n$，含左端 $-\infty$ 的情形；若右界 $+\infty$ 则不等式直接。对 $-x_i$ 应用得下界，且总有 $\liminf y_n\le\limsup y_n$。

取 $H$ 的一个可数稠密子集 $H_0$（扩充实线第二可数，子空间也如此），枚举为目标序列使每个目标无穷次出现。第 $j$ 步，取该目标的凸邻域 $U_j$，要求其在扩充实线的某固定度量下直径不超过 $1/j$。再取内含于它的更小凸邻域 $V_j$，其在有限方向的端点同 $U_j$ 的端点严格分开。由于目标是聚值，从前一步结束之后仍有无穷多项 $x_i\in V_j$。选取充分多项赋权 $1$，其间及其他未选项赋权 $0$，使当前这批的平均连同此前所有选项的总平均仍落在 $U_j$。这是可行的：当前这批的平均在 $V_j$（有限目标有两侧统一界，无穷目标有单侧统一界），而固定的此前分子、分母在加足够多项后只造成任意小的有限方向偏差。令第 $j$ 步最后所选指标为 $n_j$，则 $y_{n_j}\in U_j$ 且总权至少有 $j$。沿每个固定目标的阶段，$y_{n_j}$ 趋于它；聚值集闭，故包含 $\overline{H_0}$，特别包含 $H$。

最后，若 $x_n$ 收敛，第一段的夹逼使每个可用的 $y_n$ 都到同一个极限。若不收敛，扩充实线紧且可度量，必有至少两个不同聚值；以上述两点为 $H$ 得到一个不收敛的加权序列。这证明等价。

---
