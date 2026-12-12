## 题面

设 H 是赋有离散拓扑的加法群 R。设 G 为局部紧群 $R \times R \times H$ 。设 $\alpha$ 是 G 上的一个 Haar 测度，$\beta$ 是 $R \times H$ 上的一个 Haar 测度，而 $\mu = \varepsilon_{0} \otimes \beta \in \mathcal{M}(G)$ 。在 G 上构造一个函数 $f \geqslant 0$ ，它局部 $\alpha$ -可忽略（从而 $\mu$ 与 f 可卷积），但 f 的任何平移都不是 $\mu$ -可测的。（模仿 Ch. V, §3, Exer. 4 的构造。）

## 解答

取一个关于一维 Lebesgue 测度不可测的 $V\subset[0,1]$，设
$$
f(x,y,h)=1_{\{x=h,\ y\in V\}}.
$$
每个紧集只能遇有限个离散层 $h$，且在每一层上，非零集都含于二维 Lebesgue 零集 $\{x=h\}$，故 $f$ 局部 $\alpha$ 可忽略。在卷积的定义中积分的核 $f(s^{-1}x)$ 也局部关于 $|\mu|\otimes\alpha$ 可忽略：在紧积中第一和第二点的离散坐标各仅有有限个，而 $\mu$ 的第一实坐标为零，故核的非零集限制第二点的第一实坐标到有限个值。于是卷积存在且为零。

固定平移参数 $(a,b,c)\in G$。在 $\mu$ 的支承超平面 $x=0$ 中，平移后的函数 $f(x-a,y-b,h-c)$ 在层 $h=c-a$ 上等于 $1_{b+V}(y)$。若它是 $\mu$ 可测，这个层上的限制就应关于 Lebesgue 可测，矛盾。

---
