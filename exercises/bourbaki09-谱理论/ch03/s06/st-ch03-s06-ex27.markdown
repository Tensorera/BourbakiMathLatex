## 题面

我们假设 (i) 至 (v) 各条假设成立。

**a)** 证明：$x(\lambda)$ （对 $\lambda \in \mathrm{U}_f$ ）所成的集不是有界的。

**b)** 设 d 是 E 上定义其拓扑的一个距离。对 $\lambda \in R_{+}$ ，定义 $\hat{x}(\lambda) = d(0, x(\lambda))^{-1}x(\lambda)$ 。证明映射 $\hat{x}$ 有界，且 $\hat{x}$ 的值集有一个聚点 $x_{m}$ 满足

**(i)** $d(0, x_{\mathrm{m}}) = 1,$

**(ii)** $x_{\mathrm{m}} = \lambda_{\mathrm{m}} u(x_{\mathrm{m}}),$

**(iii)** $x_{m} \in \overset{\circ}{C}.$

## 解答

a) 若 $x(\lambda)$ 的全族有界，由 (v) 可从 $\lambda_n\uparrow\lambda_m$ 的 $u(x(\lambda_n))$ 中提取收敛子列。方程 $x=\lambda u(x)+f$ 使 $x(\lambda_n)$ 也沿该子列收敛，与习题 26 k) 矛盾。特别地任何趋于 $\lambda_m$ 的参数序列都不能给有界的解序列。

b) 对任意相容距离，此结论不成立。例取 $E=\mathbb R$、$C=\mathbb R_+$、$f=1$、$u(x)=x$，满足 (i)–(v)，且 $x(\lambda)=(1-\lambda)^{-1}$。用相容距离 $d(s,t)=\min(1,|s-t|)$，则所得 $\hat x=x$ 无界。

在 Banach 情形改用 $d(0,x)=\|x\|$，归一化后有界且范数一。选 $\lambda_n\uparrow\lambda_m$，$\|x(\lambda_n)\|\to\infty$（否则有有界子列）。由
$$
\hat x(\lambda_n)=\lambda_n u(\hat x(\lambda_n))+f/\|x(\lambda_n)\|
$$
及 (v)，可提取归一化向量的收敛子列。其极限范数一，满足所列特征方程，且由 (iii) 为内点。对 Fréchet 空间还可采用以下足够条件：若有一个连续半范数 $p$，使 $u$ 将 $p$-单位球送入相对紧集，就用 $p(x(\lambda))$ 归一化。沿趋于临界值的序列该分母趋无穷，否则由齐次和相对紧性得到收敛子列。相同等式给出极限 $p(x_m)=1$ 和非零内点特征向量。这适用于下一题中把某个零邻域送入相对紧集的紧线性算子。

---
