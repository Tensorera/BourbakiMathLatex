## 题面

设 K 是一个完备赋值除环，其绝对值是超度的（ultrametric）。在 K 上的左向量空间 E 中，我们说集 A 是超凸的，如果关系 $x \in A$、$y \in A$、$|\lambda| \leqslant 1$、$|\mu| \leqslant 1$ 蕴含 $\lambda x + \mu y \in A$。

**a)** 推广 II, 第 8 页与第 9 页的 prop. 1, 2, 5, 6, 7。证明：包含给定集 $\mathbf{M}$ 的最小超凸集是线性组合 $\sum_{\iota} \lambda_{\iota} x_{\iota}$ 所成之集，其中 $x_{\iota} \in \mathbf{M}$ 且 $|\lambda_{\iota}| \leqslant 1$

对所有 $\iota$ 成立。

**b)** 假设 E 是 K 上的一个拓扑向量空间。证明：超凸集的闭包是超凸的，且有非空内部的超凸集是开集。

**c)** 设 A 是 E 中一个吸收的且超凸的集。证明：若对所有 $x \in E$ 令 $p(x) = \inf_{x \in \mathbb{P}^{\mathbf{A}}} |\rho|$，则 p 是 E 上的一个超半范数（II, 第 2 页）。把 II, 第 20 页, prop. 23 推广

到 K 的绝对值由一个离散赋值给出的情形。

## 解答

记 $\mathcal O=\{\lambda\in K:|\lambda|\le1\}$，它是赋值环。非空超凸集恰是 $\mathcal O$-子模，因为从定义得 $0$、加法以及所有 $\mathcal O$-倍乘封闭，特别有取负。

**a)** 对应于命题 1，有限组点的任意系数在 $\mathcal O$ 中的组合仍属原集，按项数归纳。对应命题 2，$K$-线性映射的像和逆像保超凸；以非零点为中心的仿射版本须先将各中心平移到零。普通平移一般不保关于零的超凸，因为集合可能不再含零。对应命题 5、6，任意交保超凸，非空因子乘积超凸当且仅当各因子超凸，必要性由投影满射，充分性逐坐标检验。对应命题 7，$\alpha A+\beta B$ 超凸：$\alpha A$ 和 $\beta B$ 各自超凸，因为非零 $\alpha$ 时 $\alpha^{-1}\mathcal O\alpha=\mathcal O$，零倍时为单点；和由线性加法与乘积给出。最后，$M$ 各点所有有限 $\mathcal O$-线性组合组成 $\mathcal O$-子模，且任何含 $M$ 的超凸集均含这些组合（$M=\varnothing$ 时可按是否允许空和、空超凸集取相应约定）。

**b)** 连续性使 $\lambda\overline A+\mu\overline A\subset\overline{\lambda A+\mu A}\subset\overline A$ 对 $\lambda,\mu\in\mathcal O$ 成立。若 $A$ 有一点 $a$ 的邻域，平移 $-a$ 后仍含于其加法子群 $A$，故 $A$ 含零邻域而开。

**c)** 若赋值非平凡且 $A$ 吸收，令 $p(x)=\inf\{|\rho|:\rho\ne0,\ x\in\rho A\}$。换元给出 $p(\alpha x)=|\alpha|p(x)$（左标量，且 $p(0)=0$）。若 $x\in\rho A,y\in\sigma A$ 且 $|\rho|\ge|\sigma|$，则 $\rho^{-1}\sigma\in\mathcal O$，故 $x+y\in\rho A$。各取任意好的近似，得 $p(x+y)\le\max(p(x),p(y))$，即超半范数。

若值群为离散的 $q^{\mathbf Z}$（$0<q<1$），所有正的 $p(x)$ 都是可取到的值群元素；若 $p(x)=0$，任意小标量球都吸收 $x$。故 $A=\{p\le1\}=\{p<q^{-1}\}$。一般对 $t>0$，写 $r$ 为不超过 $t$ 的最大值群元素、$|\rho|=r$，则 $\{p\le t\}=\rho A$。因此若 $A$ 闭，$p$ 下半连续（零水平集也是正水平集的交）。若 $A$ 开，则任取 $\varepsilon>0$ 选 $|\rho|<\varepsilon$，开零邻域 $\rho A$ 上 $p<\varepsilon$，故 $p$ 在零处连续，再用 $|p(x)-p(y)|\le p(x-y)$ 得全局连续。这就是命题 23 在离散赋值情形的形式。

---
