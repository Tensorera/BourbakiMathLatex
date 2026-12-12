## 题面

(a) 让 $\alpha$ 和 $\beta$ 是两个序数，使得 $\alpha$ 没有前驱，且设 $\xi \to \sigma_{\xi}$ 是一个从序数 $\omega_{\beta}$ 到序数 $\alpha$ 中的严格递增映射，使得 $\sup \sigma_{\xi} = \alpha$ . 证明

$$
\sup _ {\xi <   \omega_ {\beta}} \sigma_ {\xi} = \alpha .
$$

$$
\aleph_ {\alpha} ^ {N _ {3}} = \prod_ {\xi <   \omega_ {\beta}} \aleph_ {\sigma_ {\xi}}.
$$

（对于每个映射 $f$ （从序数 $\omega_{\beta}$ 到序数 $\omega_{\alpha}$ 中），关联一个单射映射 $\overline{f}$ （从 $\omega_{\beta}$ 到由所有 $\omega_{\sigma_{\xi}}(\xi < \omega_{\beta})$ 组成的集合中），使得 $f(\zeta) \leqslant f(\zeta)$ 对于所有 $\zeta < \omega_{\beta}$ 成立. 计算映射 $f$ ——与同一个 $\overline{f}$ 相关联者——所成集合的基数，并观察到

$$
\mathfrak {m} = \prod_ {\xi <   \omega_ {\beta}} \aleph_ {\sigma_ {\xi}} \geqslant 2 ^ {\operatorname{Card} (\omega_ {\beta})}
$$

并且 $\mathfrak{m} \geqslant \aleph_{\alpha}$ （参见第3节，练习3。）

(b) 让 $\overline{\alpha}$ 是使得 $\omega_{\overline{\alpha}}$ 为 $\omega_{\alpha}$ 的终特征的序数。证明 $\aleph_{\alpha}^{\aleph_{\overline{\alpha}}} > \aleph_{\alpha}$ ，并且如果存在 $n$ 使得 $\aleph_{\alpha} = n^{\aleph_{\gamma}}$ ，那么 $\gamma < \overline{\alpha}$ （利用(a)及第3节练习3）。

(c) 证明：如果 $\lambda < \bar{\alpha}$ ，那么

$$
\aleph_ {\alpha} ^ {\aleph_ {\lambda}} = \sum_ {\xi <   \alpha} \aleph_ {\xi} ^ {\aleph_ {\lambda}}
$$

（仿照练习18(a)论证）。

## 解答

**(a)** 公式左边的指数应为 $\aleph_\beta$。写 $\kappa=\aleph_\beta$、$\lambda_\xi=\aleph_{\sigma_\xi}$、$\lambda=\aleph_\alpha$，则第 10 题的连续性给出 $\lambda=\sup_{\xi<\kappa}\lambda_\xi$。置 $P=\prod_{\xi<\kappa}\lambda_\xi$，明显 $P\le\lambda^\kappa$，且 $P\ge2^\kappa$。给任意 $f:\kappa\to\omega_\alpha$，为各坐标 $\eta$ 递归选互不相同的指标 $j(\eta)<\kappa$，使 $f(\eta)<\omega_{\sigma_{j(\eta)}}$。每一步在某个尾段可选，而已选者少于 $\kappa$，故可行。这样的指标记录至多 $\kappa^\kappa=2^\kappa$ 种。固定记录时，各坐标可选值的数至多 $\prod_{\eta<\kappa}\lambda_{j(\eta)}\le P$（未用因子可填固定值）。于是 $\lambda^\kappa\le 2^\kappa P=P$，得等式。

**(b)** 令 $\chi=\operatorname{cf}(\omega_\alpha)=\aleph_{\bar\alpha}$，$\lambda=\aleph_\alpha$。取一个覆盖初始序数 $\omega_\alpha$ 的 $\chi$ 项集合族 $(B_i)$，每个大小小于 $\lambda$（可取共尾的真初段）。若所有 $\chi\to\omega_\alpha$ 的映射可用 $\omega_\alpha$ 枚举为 $(f_t)$，在每个 $i$ 取 $g(i)$ 避开 $\{f_t(i):t\in B_i\}$，则 $g$ 与任一 $f_t$ 不同，矛盾。这给出 $\lambda^\chi>\lambda$。若 $\lambda=\mathfrak n^{\aleph_\gamma}$ 且 $\aleph_\gamma\ge\chi$，则 $\lambda^\chi=\mathfrak n^{\aleph_\gamma\chi}=\lambda$，所以必有 $\gamma<\bar\alpha$。

**(c)** 写 $\mu=\aleph_\lambda<\chi$。每个 $\mu\to\omega_\alpha$ 的映射值域有界。若 $\alpha$ 为正极限，其值域必落在某个 $\omega_\xi$（$\xi<\alpha$）中，而这些映射族本来全包含于目标集合。因而映射总数等于 $\sum_{\xi<\alpha}\aleph_\xi^\mu$：一方面并集给上界，另一方面左边至少是每项及 $|\alpha|$，故至少此无穷基数和。

若 $\alpha$ 为后继，一般应加上因子 $\aleph_\alpha$，得到 $\aleph_\alpha^\mu=\aleph_\alpha\sum_{\xi<\alpha}\aleph_\xi^\mu$，这就是第 18 题 (a)。不加因子的反例可在 ZFC 中取 $\kappa=2^{\aleph_0}$、$\aleph_\alpha=\kappa^+$、$\mu=\aleph_0$。后者小于 $\aleph_\alpha$ 的终特征，而所有较小基数的 $\mu$ 次幂至多 $\kappa^\mu=\kappa$，且有一项达到 $\kappa$；右端为 $\kappa$，左边却为 $\kappa^+$。

---
