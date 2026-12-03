## 题面

¶ 设 I 是 $\mathbf{R}$ 中一个区间，A 是点 $\alpha_0$ 在域 $\mathbf{R}$ （相应地，域 $\mathbf{C}$ ）中的一个邻域，$\mathbf{f}$ 是 $\mathrm{I} \times \mathrm{A}$ 到完备赋范空间 $\mathrm{E}$ （$\mathbf{R}$ 上的）中的连续映射，使得 $\mathbf{f}_{\alpha}'(x, \alpha)$ 存在且在 $\mathrm{I} \times \mathrm{A}$ 上连续。设 $a(\alpha)$ ，$b(\alpha)$ 是定义在 A 上、取值于 I 中的两个连续函数，使得在 A 上恒有 $\mathbf{f}(a(\alpha), \alpha) = \mathbf{f}(b(\alpha), \alpha) = 0$ 。试证：函数 $\mathbf{g}(\alpha) = \int_{a(\alpha)}^{b(\alpha)} \mathbf{f}(t, \alpha) dt$ 有导数，等于 $\int_{a(\alpha_0)}^{b(\alpha_0)} \mathbf{f}_{\alpha}'(t, \alpha_0) dt$ （在点 $\alpha_0$ 处），即使 $a$ 与 $b$ 在点 $\alpha_0$ 处不可导（设 M 是 $\left\| \mathbf{f}_{\alpha}'(x, \alpha) \right\|$ 在 $(b(\alpha_0), \alpha_0)$ 的一个紧邻域上的上确界；注意，对 $b(\alpha)$ 应用博尔扎诺定理可知，对每一点 $x$ ，只要它属于以 $b(\alpha_0)$ 与 $b(\alpha)$ 为端点的区间，且 $\alpha$ 充分接近 $\alpha_0$ ，便有 $\| \mathbf{f}(x, \alpha) \| \leqslant M |\alpha - \alpha_0|$ ）。

## 解答

---
