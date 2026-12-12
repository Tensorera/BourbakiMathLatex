## 题面

**第 9 题**

设 $k$ 为特征 $p > 0$ 的域，包含子域的一个递减有向族 $(k_{\lambda})_{\lambda \in \Lambda}$，满足 $\bigcap_{\lambda \in \Lambda} k_{\lambda} = k^{p}$。

**a)** 证明 $\Omega(k)$ 到 $\Omega_{k_{\lambda}}(k)$ 中的典范同态（$\lambda$ 取遍 $\Lambda$）的核的交化为 (0)（考虑一个 $p$-基，取自 $k$）。

**b)** 设 A 为正则局部 k-代数，赋予 $m_{A}$-进拓扑。证明：为使 A 在 k 上形式光滑，必须且只需 $\Lambda$ 在 k 上关于 $k_{\lambda}$ 形式光滑对每个 $\lambda \in \Lambda$ 成立（利用 a)、命题 8 与习题 7, a)）。

## 解答

**a)** 选 $k/k^p$ 的一组 $p$-基。任一非零微分是有限多个基微分 $dx_1,\ldots,dx_s$ 的非零组合。相应的 $p$-单项式在 $k^p$ 上线性独立，故它们在某个 $k_\lambda$ 上仍独立：对一个有限元素族，取使其线性秩最大的 $k_\lambda$，再取该秩的一组独立列；若仍存在多余列，表达系数唯一，在任何与 $k_\lambda$ 的共同下界内相同。故系数属于每个 $k_\mu$，从而在交 $k^p$ 内，与初始独立矛盾。由 $p$-基微分判据，这些 $dx_i$ 在 $\Omega_{k_\lambda}(k)$ 中仍独立。因此原给微分不在所有核内。可与 [相同的 $p$-基判据](https://stacks.math.columbia.edu/tag/07P4) 对照。

**b)** 若 $A$ 在 $k$ 上形式光滑，自然也在 $k$ 上相对于各 $k_\lambda$ 形式光滑。反向，习题 7 给
$\kappa_A\otimes_k\Omega_{k_\lambda}(k)\to\kappa_A\otimes_A\Omega_{k_\lambda}(A)$ 单射。若 $\kappa_A\otimes_k\Omega(k)\to\kappa_A\otimes_A\Omega(A)$ 有核元，则该元在所有上述相对微分中的像为零。但 a) 的共同核性质经域扩张仍成立（把该元的有限个 $\kappa_A$ 系数按 $k$-基分解）。故绝对微分箭头单射。$A$ 已正则，所以本节命题 8 给 $\mathfrak m_A$-进形式光滑。

---
