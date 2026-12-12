## 题面

**第 7 题** ¶

设$(A_{\lambda}, f_{\mu\lambda})$是诺特局部环的有向直接系统；若$m_{\lambda}$是$A_{\lambda}$的极大理想，假设对于$\lambda \leqslant \mu$，有$m_{\mu} = m_{\lambda}A_{\mu}$且$A_{\mu}$是平坦的$A_{\lambda}$。证明$A = \lim A_{\lambda}$是诺特环，并且对于所有$A_{\lambda}$都是平坦的$\lambda$。（若$m = m_{\lambda}A$是$A$的极大理想（第二章，第 3 节，习题 16），证明在$A$上 m-进拓扑是 Hausdorff 的，注意到$A$是忠实平坦的$A_{\lambda}$对于所有$\lambda$。（然后证明，若$\hat{A}$是$A$关于 m-进拓扑的完备化，则$\hat{A}$是诺特环；利用 § 2，第 10 节定理 2 的推论 5；最后证明，对于所有$\lambda$，$\hat{A}$都是平坦的$A_{\lambda}$-模，利用第 2 节定理 1 和第 3 节命题 2。）

## 解答

$A$ 是局部环，极大理想 $\mathfrak m=\mathfrak m_\lambda A$，因为转移同态局部且各极大理想满足题给等式。作为 $A_\lambda$ 模，$A$ 是共尾子系统中平坦模的过滤直极限，故平坦；且 $\mathfrak m_\lambda A$ 是真理想，故忠实平坦。特别地，各 $A_\lambda$ 嵌入 $A$，并且 $\mathfrak m_\lambda^n A\cap A_\lambda=\mathfrak m_\lambda^n$。在 $\bigcap_n\mathfrak m^n$ 中的元素来自某个 $A_\lambda$，故由该环的 Krull 交定理为零。

$\mathfrak m$ 有限生成，因为可用一个阶段的有限组生成元。$\operatorname{gr}_{\mathfrak m}A$ 是剩余域上的有限生成代数，故 Noether。完成环 $\hat A$ 的完成滤过有同样的分次，所以由完整滤过的 Noether 判据 $\hat A$ Noether，且该滤过正是 $\mathfrak m\hat A$-进：逐级用 $\mathfrak m$ 的有限组生成元的 $n$ 重乘积消去第 $n$ 项及以上各层，再对各系数取和，就得到级别 $n$ 的完成邻域等于 $\mathfrak m^n\hat A$。特别 $\hat A/\mathfrak m^n\hat A=A/\mathfrak m^n$。

对每个 $\lambda$，当作 $A_\lambda$ 模时 $\hat A$ 关于 $\mathfrak m_\lambda$ 理想 Hausdorff：有限生成理想同 $\hat A$ 张量是 Noether 环 $\hat A$ 上的有限模，而 $\mathfrak m_\lambda\hat A=\mathfrak m\hat A$ 在其 Jacobson 根内，所以进拓扑分离。又 $\hat A/\mathfrak m^n\hat A=A/\mathfrak m^n$ 在 $A_\lambda/\mathfrak m_\lambda^n$ 上平坦，由 $A$ 的平坦性和基变换。由本节定理 1 的 (v) 得 $\hat A$ 在每个 $A_\lambda$ 上平坦。任一有限系数线性关系来自一阶段，因此平坦性的方程判据还给 $\hat A$ 在 $A$ 上平坦。其模 $\mathfrak m$ 非零，故忠实平坦；Noether 环 $\hat A$ 的理想升链条件由理想扩张及收缩传回 $A$。

---
