## 题面

¶ 设 I 是 $\mathbf{R}$ 中一个区间，A 是点 $\alpha_0$ 在域 $\mathbf{R}$ （相应地，域 $\mathbf{C}$ ）中的一个邻域，$\mathbf{f}$ 是 $\mathrm{I} \times \mathrm{A}$ 到完备赋范空间 $\mathrm{E}$ （$\mathbf{R}$ 上的）中的连续映射，使得 $\mathbf{f}_{\alpha}'(x, \alpha)$ 存在且在 $\mathrm{I} \times \mathrm{A}$ 上连续。设 $a(\alpha)$ ，$b(\alpha)$ 是定义在 A 上、取值于 I 中的两个连续函数，使得在 A 上恒有 $\mathbf{f}(a(\alpha), \alpha) = \mathbf{f}(b(\alpha), \alpha) = 0$ 。试证：函数 $\mathbf{g}(\alpha) = \int_{a(\alpha)}^{b(\alpha)} \mathbf{f}(t, \alpha) dt$ 有导数，等于 $\int_{a(\alpha_0)}^{b(\alpha_0)} \mathbf{f}_{\alpha}'(t, \alpha_0) dt$ （在点 $\alpha_0$ 处），即使 $a$ 与 $b$ 在点 $\alpha_0$ 处不可导（设 M 是 $\left\| \mathbf{f}_{\alpha}'(x, \alpha) \right\|$ 在 $(b(\alpha_0), \alpha_0)$ 的一个紧邻域上的上确界；注意，对 $b(\alpha)$ 应用博尔扎诺定理可知，对每一点 $x$ ，只要它属于以 $b(\alpha_0)$ 与 $b(\alpha)$ 为端点的区间，且 $\alpha$ 充分接近 $\alpha_0$ ，便有 $\| \mathbf{f}(x, \alpha) \| \leqslant M |\alpha - \alpha_0|$ ）。

## 解答

写 \(a_0=a(\alpha_0),\,b_0=b(\alpha_0)\)，把 \(g(\alpha)\) 拆成固定区间的积分和两端的有向积分：
\[
g(\alpha)=\int_{a_0}^{b_0}f(t,\alpha)\,dt
+\int_{b_0}^{b(\alpha)}f(t,\alpha)\,dt
-\int_{a_0}^{a(\alpha)}f(t,\alpha)\,dt .
\]
固定区间可在积分号下求导，因为导数在该紧区间及充分小的紧参数邻域上联合连续，沿参数线段应用微积分基本定理可得一致的差商余项。

对 \(t\) 介于 \(b_0,b(\alpha)\) 之间，连续函数 \(b\) 在参数线段 \([\alpha_0,\alpha]\) 上必取值 \(t\)，设取到于 \(\beta\)。因此 \(f(t,\beta)=0\)。在相应紧矩形上取参数导数（或实 Fréchet 微分）的范数界 \(M\)，沿 \([\beta,\alpha]\) 积分给出 \(\|f(t,\alpha)\|\le M|\alpha-\alpha_0|\)。于是该端点积分范数至多 \(M|b(\alpha)-b_0||\alpha-\alpha_0|=o(|\alpha-\alpha_0|)\)。另一端同理，得到所给导数公式。复参数时，同一线段估计适用于复赋范值的复导数；若值域只给实结构，则相应结论是对二维实参数的微分，需把题中的参数导数理解为该微分。

---
