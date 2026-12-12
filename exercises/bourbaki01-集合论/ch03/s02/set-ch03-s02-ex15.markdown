## 题面

(a) 让 $\alpha$ 和 $\beta$ 是两个序数。证明不等式 $\alpha < \beta$ 等价于 $\alpha + 1 \leqslant \beta$ ，并且它蕴含不等式 $\xi + \alpha < \xi + \beta$ , $\alpha + \xi \leqslant \beta + \xi$ , $\alpha\xi \leqslant \beta\xi$ 对于所有序数 $\xi$ ，以及 $\xi\alpha < \xi\beta$ （若 $\xi > 0$ ）。

(b) 从（a）推出不存在包含所有序数的集合（利用习题14（d））。

(c) 让 $\alpha, \beta, \mu$ 是三个序数。证明每一个关系 $\mu + \alpha < \mu + \beta$ , $\alpha + \mu < \beta + \mu$ 蕴含 $\alpha < \beta$ ；并且每一个关系 $\mu \alpha < \mu \beta$ , $\alpha \mu < \beta \mu$ 蕴含 $\alpha < \beta$ 只要 $\mu > 0$ .

(d) 证明关系 $\mu + \alpha = \mu + \beta$ 蕴含 $\alpha = \beta$ ，以及 $\mu \alpha = \mu \beta$ 蕴含 $\alpha = \beta$ 只要 $\mu > 0$ .

(e) 两个序数 $\alpha$ 和 $\beta$ 满足 $\alpha \leqslant \beta$ 当且仅当存在一个序数 $\xi$ 使得 $\beta = \alpha + \xi$ 。这个序数 $\xi$ 是唯一的，并且满足 $\xi \leqslant \beta$ ；它记作 $(- \alpha) + \beta$ 。

(f) 让 $\alpha, \beta, \zeta$ 是三个序数，使得 $\zeta < \alpha\beta$ 。证明存在两个序数 $\xi, \eta$ 使得 $\zeta = \alpha\eta + \xi$ 并且 $\xi < \alpha, \eta < \beta$ （参见第5号，定理3，推论3）。此外， $\xi$ 和 $\eta$ 由这些条件唯一确定。

## 解答

**(a)** 若 $\alpha<\beta$，在 $\beta$ 的代表内找到对应于 $\alpha$ 的下初段端点。把端点也纳入，得到 $\alpha+1\le\beta$；反向显然。前缀固定为 $\xi$ 时，$\xi+\alpha$ 是 $\xi+\beta$ 的真始段，故严格递增。把最后一块固定为 $\xi$ 则由序嵌入得到 $\alpha+\xi\le\beta+\xi$。逐块嵌入也给出 $\alpha\xi\le\beta\xi$。若 $\xi>0$，在 $\xi\beta$ 中取前 $\alpha$ 块得到真始段 $\xi\alpha$，故严格较小。

**(b)** 若所有序数构成一个集合，则它有上确界 $\alpha$，但 $\alpha+1>\alpha$ 仍为序数，矛盾。

**(c)** 若 $\alpha\ge\beta$，由 (a) 的相应单调性，四个题给严格关系都不能成立。所以每个严格关系均推出 $\alpha<\beta$。题中乘法的限制 $\mu>0$ 与 (a) 的严格单调相符。

**(d)** 若在固定左加项下两值相等，而 $\alpha,\beta$ 不同，线性序及 (a) 的严格性给出矛盾。对固定非零左乘项同理。

**(e)** 若 $\alpha\le\beta$，在 $\beta$ 的代表良序内取序型 $\alpha$ 的始段，剩余尾段的序型记为 $\xi$，则 $\beta=\alpha+\xi$。尾段序嵌入原集，故 $\xi\le\beta$。反向明显，唯一性来自 (d)。

**(f)** 将 $\alpha\beta$ 写成以 $\beta$ 为指标的 $\alpha$ 副本的序数和。小于该序型的 $\zeta$ 对应唯一真始段的端点。它在指标为 $\eta<\beta$ 的某块，块内该点之前的序型为 $\xi<\alpha$。整个始段序型正是 $\alpha\eta+\xi$。端点和它的两坐标唯一，所以两序数唯一。若乘积为空则无待证的 $\zeta$。

---
