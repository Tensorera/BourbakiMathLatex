## 题面

a) 设 E 是多项式 $X^{3}-2\in Q[X]$ 的一个分裂扩张。域 E 是 $\mathrm{R}_{3}(\mathbf{Q})$ 的 3 次循环扩张，但不包含 Q 的 3 次循环扩张。b) 域 $\mathrm{E}=\mathrm{R}_{9}(\mathbf{Q})$ 是 $\mathrm{R}_{3}(\mathbf{Q})$ 的 3 次循环扩张，并且包含 Q 的 3 次循环扩张。

c) 在 V，第 154 页，习题 7 的假设和记号下，证明 $\mathrm{K}(\alpha,\beta)$ 在 K 上为伽罗瓦扩张的充要条件是 d 是 $\mathrm{K}(\alpha)$ 中的平方；$\mathrm{K}(\beta)$ 在 K 上为循环扩张的充要条件是 d 是 K 中的平方。

## 解答

**(a)** $X^3-2$ 由艾森斯坦判别法不可约。取其实根 $\theta=\sqrt[3]2$，另取本原三次单位根 $\zeta$。分裂域为 $E=\mathbf Q(\theta,\zeta)$，其中 $\mathbf Q(\theta)\subset\mathbf R$ 不含 $\zeta$，而 $\zeta$ 满足二次方程，故 $[E:\mathbf Q]=6$。其伽罗瓦群忠实置换三个根，因而是 $\mathfrak S_3$。$R_3(\mathbf Q)=\mathbf Q(\zeta)$ 是二次子域，$E$ 在其上是三次循环扩张。若 $E$ 含有 $\mathbf Q$ 的三次循环扩张，则 $\mathfrak S_3$ 有二阶正规子群，但三个对换彼此共轭，故无此子群。

**(b)** 有 $[R_9(\mathbf Q):\mathbf Q]=6$，其群 $(\mathbf Z/9\mathbf Z)^\times$ 是六阶循环群，例如 $2$ 为生成元。$R_3(\mathbf Q)$ 是它的二次子扩张，故上方扩张为三次循环扩张。该六阶循环群有二阶正规子群，固定域即为 $\mathbf Q$ 的三次循环扩张。

**(c)** 所引第 154 页第 7 题取特征零域 $K$，$K(\alpha)/K$ 为二次而 $K(\beta)/K$ 为三次，$d$ 是 $\beta$ 的极小多项式的判别式。设该三次多项式的其他根为 $\beta',\beta''$。它的分裂域是 $K(\beta,\sqrt d)$，因为差积 $\sqrt d$ 等于 $\beta'-\beta''$ 乘以一个非零 $K(\beta)$ 元素，而 $\beta'+\beta''\in K(\beta)$。

令 $A=K(\alpha)$、$E=A(\beta)$。三次多项式在 $A$ 上仍不可约，因为若可约则有一根在 $A$，但每根对 $K$ 的次数为 $3$。于是 $[E:A]=3$。$E/K$ 为伽罗瓦扩张，当且仅当它包含三次多项式的分裂域，因为它已包含 $\alpha$ 的所有共轭。这等价于 $\sqrt d\in E$。若 $\sqrt d\notin A$，就会在 $E/A$ 内给出一个二次子域，与 $[E:A]=3$ 矛盾。因此当且仅当 $d$ 在 $A$ 中为平方。类似地，$K(\beta)/K$ 为循环扩张当且仅当它正规，即 $\sqrt d\in K(\beta)$，而三次扩张中不能包含非平凡二次扩张，所以当且仅当 $d$ 在 $K$ 中为平方。

---
