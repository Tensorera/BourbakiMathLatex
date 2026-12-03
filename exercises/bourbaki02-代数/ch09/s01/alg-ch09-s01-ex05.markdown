## 题面

设 K 是一个特征为 2 的交换域，A 是 K 的一个可分二次扩张；我们有 $\mathrm{A} = \mathrm{K}(\theta)$ ，其中 $\theta$ 是 $\mathrm{X}^2 +\mathrm{X} + \beta$ （K[X] 的一个不可约多项式）的根，而 A 的异于恒同的 K-自同构 J 满足 $\theta^{j} = \theta +1$ （第 V 章，第 11 节，习题 8）。证明：若 E 与 G 是 A 上的向量空间，$\Phi$ 是 $\mathrm{E}\times \mathrm{E}$ 到 G 中的一个（关于 J 的）半双线性映射，则令 $\mathrm{Q}(x) = \Phi (x,x)$ 后，有

$$
\Phi (x, y) = \mathrm{Q} (\theta x + y) - \beta \mathrm{Q} (x) - \mathrm{Q} (y) - (\theta + 1) (\mathrm{Q} (x + y) - \mathrm{Q} (x) - \mathrm{Q} (y)).
$$

## 解答

$\theta\theta^J=\theta^2+\theta=\beta$。展开得
$$
Q(\theta x+y)-\beta Q(x)-Q(y)=\theta\Phi(x,y)+(\theta+1)\Phi(y,x),
$$
而 $Q(x+y)-Q(x)-Q(y)=\Phi(x,y)+\Phi(y,x)$。将后一式乘 $\theta+1$ 后从前式减去，余下 $-\Phi(x,y)=\Phi(x,y)$，因为特征为 $2$。

---
