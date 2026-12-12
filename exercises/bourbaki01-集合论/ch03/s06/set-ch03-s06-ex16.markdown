## 题面

每个全序集都有一个良序的共尾子集（§2，习题 2）。E 的良序共尾子集 M 的序数 Ord (M) 中最小的那个称为 E 的终特征。

(a) 一个序数 $\xi$ 若等于其终特征，则称为正则的；否则称为奇异的。证明每个无限正则序数都是初始序数 $\omega_{\alpha}$ （习题 10）。反之，每个初始序数 $\omega_{\alpha}$ ，其指标 $\alpha$ 要么为0，要么有前驱，是正则序数。一个初始序数 $\omega_{\alpha}$ ，其指标 $\alpha$ 没有前驱，则是奇异序数，如果 $0 < \alpha < \omega_{\alpha}$ ；特别地， $\omega_{\omega}$ 是最小的无穷奇异初始序数。

(b) 一个初始序数 $\omega_{\alpha}$ 被称为不可达的，如果它是正则的且其指标 $\alpha$ 没有前驱。证明，若 $\alpha = 0$ ，那么 $\omega_{\alpha} = \alpha$ ；换句话说， $\alpha$ 是关于正规函数符号 $\omega_{\eta}$ 的临界序数（习题10(d)和13(c)）。设x是关于该函数符号的最小临界序数。证明 $\omega_{x}$ 是奇异的，其终特征为 $\omega$ （参见习题13(d)）。换言之，不存在不可达序数 $\omega_{\alpha}$ 使得 $0 < \alpha \leqslant x (*)$ .

(c) 证明：在给定的全序集 E 中，存在唯一一个与其共尾的正则序数；该序数等于 E 的终特征，并且若 E 非空且无最大元，则它是一个初始序数。若 $\omega_{\overline{\alpha}}$ 是 $\omega_{\alpha}$ 的终特征，那么 $\overline{\alpha} \leqslant \alpha$ ；以及 $\omega_{\alpha}$ 是正则的当且仅当 $\alpha = \overline{\alpha}$ .

(d) 让 $\omega_{\alpha}$ 为一个正则序数，并设 I 为良序集，使得 $\operatorname{Ord}(I) < \omega_{\alpha}$ . 证明：对每个由序数组成的族 $(\xi_{i})_{i \in I}$ ，使得 $\xi_{i} < \omega_{\alpha}$ 对于所有 $i \in I$ ，我们有 $\sum_{i \in I} \xi_{i} < \omega_{\alpha}$ .

## 解答

先记一个共尾性事实：在无最大元的全序集里，若有大小 $\mu$ 的共尾集合，则可构造长度至多初始序数 $\mu$ 的严格递增共尾序列。将该集合按 $\mu$ 枚举，每步若已共尾就停止，否则在此前各项及新枚举点之上再选一点。故“最小共尾序型”也是“最小共尾基数”的初始序数。此事实下文反复应用。

**(a)** 无限正则序数不能有末点，且由上述事实必是初始序数。$\omega$ 正则，因为无有限共尾集。对于 $\omega_{\beta+1}$，若有小于 $\aleph_{\beta+1}$ 大小的共尾集，则这至多为 $\aleph_\beta$ 个序数，每个作为集合也至多有 $\aleph_\beta$ 个元素。它们的并仍至多 $\aleph_\beta$，不能覆盖 $\omega_{\beta+1}$，矛盾。因此后继指标的初始序数正则。若 $0<\alpha<\omega_\alpha$ 且 $\alpha$ 为极限，由第 10 题有 $\omega_\alpha=\sup_{\eta<\alpha}\omega_\eta$，这条共尾序列的长度小于 $\omega_\alpha$，故奇异。特别地 $\omega_\omega$ 奇异，而所有在它之前的无限初始序数已证正则。

**(b)** 这里题面“$\alpha=0$”应为“$\alpha\ne0$”。非零不可达指标 $\alpha$ 是极限且 $\alpha\le\omega_\alpha$；由 (a) 正则性强迫 $\alpha=\omega_\alpha$，即为正规函数 $\eta\mapsto\omega_\eta$ 的不动点。由 $\eta_0=0$、$\eta_{j+1}=\omega_{\eta_j}$ 得严格递增序列，其上确界 $x$ 由正规性为不动点，且任一不动点界住全部迭代，所以 $x$ 最小。$\omega_x=x$ 有此可数共尾序列且非后继，故终特征为 $\omega$，并非正则。任何 $0<\alpha\le x$ 既为不动点又正则都不可能。$\omega_0=\omega\ne0$ 是原定义单列的例外。

**(c)** 最小共尾序型 $\gamma$ 必正则，否则把 $\gamma$ 的较短共尾序列同已有嵌入复合，会得到更短的共尾序型。若两个正则序数 $\gamma,\delta$ 都可递增共尾嵌入 $E$，对每个 $\delta$ 中的序位取 $\gamma$ 中一个对应点至少与其等高，得到 $\gamma$ 中大小至多 $|\delta|$ 的共尾集，故 $\gamma\le\delta$，反向同理。若 $E$ 为空或有最大元，唯一方案分别为 $0$ 或 $1$；否则上述事实给出无限初始序数。用于 $E=\omega_\alpha$，即得 $\omega_{\bar\alpha}\le\omega_\alpha$，而相等恰为正则之义。

**(d)** 设 $\kappa=\omega_\alpha$ 正则。少于 $\kappa$ 个小于 $\kappa$ 的序数有共同的更小上界，否则它们将构成一个较短的共尾集。因 $|I|<\kappa$，所以给定各 $\xi_i$ 的序数和作为集合的大小至多是 $|I|$ 与某个小于 $\kappa$ 的共同基数界之积，仍小于 $\kappa$（$\kappa=\omega$ 时为有限乘积）。$\kappa$ 是初始序数，这迫使所求序数和小于 $\kappa$。

---
