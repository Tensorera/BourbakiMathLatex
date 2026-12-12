## 题面

**第 18 题**

设 $G$ 是连通实李群，$Z$ 是其中心，$Z_0$ 是 $Z$ 的单位元连通分支，$g$ 是 $G$ 的李代数，而 $h$ 是 $g$ 的中心。于是 $Z$ 和 $Z_0$ 是 $G$ 的李拟子群，其李代数为 $h$（练习 3）。$g$ 上的可接受范数，是指定义 $g$ 的拓扑并使 $g$ 成为赋范李代数的范数。

**(a)** 对所有 $r > 0$ 及 $z \in \mathfrak{z}$，存在一个 $\mathfrak{g}$ 上的可接受范数，其在 $z$ 处的取值为 $< r$。（设 $q$ 是 $\mathfrak{g}$ 上的可接受范数。证明对于适当选取的 $\lambda > 0$，函数 $x \mapsto \|x\| = \lambda q(x) + \inf_{y \in \mathfrak{z}} q(x + y)$ 具有所需性质。）

**(b)** 证明下列条件等价：

**(c)** $Z_{0}$ 是单连通的；

**(ii)** 对 g 上的每个可接受范数，$\exp_{G}$ 在以 0 为中心、半径为 $\pi$ 的开球上的限制是单射；

**(iii)** 存在 $r > 0$，使得对于 $\mathfrak{g}$ 上的每个可接受范数，$\exp_{\mathbb{G}}$ 在以 0 为中心、半径为 $r$ 的开球上的限制是单射。

（为证明 (iii) $\Rightarrow$ (i)，使用 (a)。为证明 (i) $\Rightarrow$ (ii)，设 $x, y$ 属于 $\mathfrak{g}$，$\| x \| < \pi$，$\| y \| < \pi$，$x \neq y$，且 $\exp_{\mathfrak{g}} x = \exp_{\mathfrak{g}} y$。于是 $\exp \mathrm{d} x = \exp \mathrm{d} y$，从而得到 $\mathrm{ad} x = \mathrm{ad} y$（将 §6 的命题 17 应用于 $\mathfrak{g}$ 的复化）。因此存在一个非零 $z$ 属于 $\mathfrak{z}$，使得 $\exp_{\mathfrak{g}} z = e$；于是 (i) 为假。）

**(c)** 考察练习 13 (b) 中的群 $\mathbf{G}'$，证明若将 $\pi$ 换成 $> \pi$ 的数，(b) 的结论不再成立。（在练习 13 的记号下，使用范数 $ae_{1} + be_{2} + ce_{3} \mapsto (a^{2} + b^{2} + c^{2})^{\frac{1}{2}}$，定义在 $\mathrm{L}(\mathbf{G}')$ 上。）

## 解答

**(a)** 记 $q_0(x)=\inf_{y\in\mathfrak z}q(x+y)$，为中心商的半范数。$p_\lambda(x)=\lambda q(x)+q_0(x)$（$\lambda>0$）是与 $q$ 等价的范数。由于加进中心元素不改变括号，取下确界得 $q([x,y])\le q_0(x)q_0(y)$。因而
$$
p_\lambda([x,y])\le(\lambda+1)q_0(x)q_0(y)
\le p_\lambda(x)p_\lambda(y),
$$
最后用 $p_\lambda(x)\ge(\lambda+1)q_0(x)$。故它可接受，且在 $z\in\mathfrak z$ 上值为 $\lambda q(z)$，可任意小。

**(b)** $Z_0$ 是连通交换李群，$\exp:\mathfrak z\to Z_0$ 是满射局部同构，其核为离散周期群。因此 $Z_0$ 单连通当且仅当没有非零周期。若有非零周期 $z$，由 (a) 可把其范数缩到任意给定半径内，且 $\exp z=\exp0$，所以 (iii) 失败。这给出 (iii) 蕴含单连通性。

反过来设无非零中央周期，且 $\|x\|,\|y\|<\pi$、$\exp x=\exp y$。则 $e^{\operatorname{ad}x}=e^{\operatorname{ad}y}$。在复化中，两伴随算子的谱都落在 $|\operatorname{Im}z|<\pi$，因为算子范数各不超过原向量范数（可用旋转上确界范数复化保持这一估计）。主支对数在此条带与指数互逆，应用全纯函数演算得 $\operatorname{ad}x=\operatorname{ad}y$。故 $z=x-y$ 中央，且 $x,y$ 交换，所以 $\exp z=1$。没有中央周期即 $z=0$。这证明 (ii)，而 (ii) 显然蕴含 (iii)。

**(c)** 对第 13 题 (b) 的平面保向等距群 $G'$，中心平凡（必须与全部平移、转动交换），故 $Z_0$ 单连通。欧氏范数可接受，因为对 $(v,c),(w,d)$，括号的范数至多 $|c|\|w\|+|d|\|v\|$，由柯西–施瓦茨至多是两向量范数之积。但 $\pi e_3,-\pi e_3$ 都指数为同一个半周旋转。它们在任何半径大于 $\pi$ 的开球内，故 (ii) 不能以更大半径取代。

---
