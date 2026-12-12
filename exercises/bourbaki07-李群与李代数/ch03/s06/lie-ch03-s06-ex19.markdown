## 题面

**第 19 题**

设 G 是实李群. 证明存在 L(G) 中 0 的一个邻域 V, 使得对 V 中的 $G$$V$$L(G)$$x, y$ 有:$V$

$$
\exp (t (x + y)) = \lim _ {n \rightarrow + \infty} \left(\exp \frac {t x}{n}. \exp \frac {t y}{n}\right) ^ {n}
$$

$$
\exp (t ^ {2} [ x, y ]) = \lim _ {n \rightarrow + \infty} \left(\exp \frac {t x}{n}. \exp \frac {t y}{n}. \exp \frac {- t x}{n}. \exp \frac {- t y}{n}\right) ^ {n ^ {2}}
$$

对 $t \in (0, 1)$ 一致成立.

## 解答

取 $V$ 足够小，使指数坐标中的 BCH 乘法与交换子展开在有关点有定义。令 $u=tx/n,v=ty/n$，$0\le t\le1$。BCH 的一次项给
$$
\log(\exp u\,\exp v)=\frac tn(x+y)+O(n^{-2}),
$$
其中对 $t$ 一致；而用 BCH 两次或群交换子的二阶展式，
$$
\log(\exp u\,\exp v\,\exp(-u)\,\exp(-v))
=\frac{t^2}{n^2}[x,y]+O(n^{-3}).
$$
对固定的 $x,y$，这些余项估计来自解析展开在一个共同的小球的正常收敛，故常数可对 $t\in[0,1]$ 一致选取。因为同一元素的整数次幂满足 $(\exp z)^m=\exp(mz)$，两式分别乘以 $n,n^2$ 后取指数。指数连续，且在两个紧参数曲线的邻域内可统一控制（沿有限个局部连续邻域），故两极限对 $t$ 一致，分别为题中的两个指数。

---
