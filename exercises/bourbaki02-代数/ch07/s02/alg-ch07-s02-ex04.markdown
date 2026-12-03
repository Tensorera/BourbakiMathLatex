## 题面

一个族 $(x_{i})$ （由模 $\mathbf{M}$ ——主理想整环 $\mathbf{A}$ 上的——的非零元素组成）称为拟自由的，如果每个形如 $\sum_{i} \alpha_{i} x_{i} = \beta y$ 的关系式 ( $y \in \mathbf{M}, \alpha_{i} \in \mathbf{A}$ ,

$\beta \in \mathbf{A}$ ) 都蕴含存在一族元素 $\alpha_{i}^{\prime} \in \mathbf{A}$ ，使得 $\alpha_{i}x_{i} = \beta \alpha_{i}^{\prime} x_{i}$ 对每个指标 $i$ 成立。于是关系式 $i \neq k$ 蕴含 $x_{i} \neq x_{k}$ ；拟自由族的元素组成的集合称为 $\mathbf{M}$ 的拟自由子集。

a) 设 $\pi$ 是 A 的一个不可约元素。证明：在具有零化子 $\mathbf{A}\pi^n$ ( $n \geqslant 1$ ) 的 A-模中，任何具有零化子 $\mathbf{A}\pi^n$ 的元素都是拟自由的（使用贝祖恒等式）。

b) 设 $(x_{i})$ 是 A-模 M 中的一个拟自由族，并设 N 为由该族生成的 M 的子模。证明对 M/N 的每个元素 $\dot{x}$ ，存在一个元素 $x \in \dot{x}$ ，其零化子等于 $\dot{x}$ 在 M/N 中的零化子。若 $\dot{x}$ 在 M/N 中还是拟自由的，证明由 $(x_{i})$ 以及 x 组成的族在 M 中是拟自由的。

c) 由 a) 和 b) 可推出，若 A-模 M 的零化子非零，则 M 是循环模的直和（化归到 $\pi$ -准素模的情形，并对 M 的拟自由元素族应用 Zorn 引理）（参见 VII，第 19 页，定理 2）。

## 解答

a) 给定 $\alpha x=\beta y$，令 $d=(\beta,\pi^n)$。由 Bézout 恒等式有 $\beta M=dM$。写 $d$ 相伴于 $\pi^j$。乘此关系以 $\pi^{n-j}$，从 $\operatorname{Ann}(x)=(\pi^n)$ 得 $\pi^j\mid\alpha$。又 $(\beta,\pi^n)=d$，故 $\alpha\equiv\beta\alpha'\pmod{\pi^n}$ 对某个 $\alpha'$ 成立。

b) 将定义用于 $\beta=0$，得到 $N=\bigoplus_i Ax_i$。将定义用于一般 $\beta$，得到 $N\cap\beta M=\beta N$。令 $\operatorname{Ann}(\dot x)=A\delta$。任取代表 $u$，则 $\delta u\in N\cap\delta M$，故 $\delta u=\delta v$ 对某个 $v\in N$ 成立；$x=u-v$ 有所需零化子。当 $\dot x$ 拟自由时，任何 $\sum_i a_ix_i+a x=\beta z$ 在商模中给出 $(a-\beta b)\dot x=0$ 对某个 $b$ 成立，故 $(a-\beta b)x=0$。于是原式化为 $\sum_i a_ix_i=\beta(z-bx)$，拟自由性质给出其余各分量的结论。

c) 用互素因子的 Bézout 分解化至零化子为 $\pi^n$ 的模。拟自由集合的链之并仍拟自由，因为每个约束只涉及有限项。取极大拟自由集合，记生成子模为 $N$。若 $M/N\ne0$，其零化子为某个 $(\pi^j)$，并有被 $\pi^{j-1}$ 作用后仍非零的元素。a)、b) 允许扩大原集合，矛盾。

---
