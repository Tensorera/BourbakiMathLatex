## 题面

设 $(f_{\alpha})$ 是一族实函数，定义在区间 $\mathrm{I} \subset \mathbf{R}$ 上，其中每个函数在 $\mathrm{I}$ 上有一个严格原函数，并且它们关于关系 $\leqslant$ 构成一个有向集。设 $f$ 是族 $(f_{\alpha})$ 的上包络；假设 $f$ 在 $\mathrm{I}$ 上有一个严格原函数。证明：若 $g_{\alpha}$（相应地，$g$）是 $f_{\alpha}$（相应地，$f$）的在点 $x_0 \in \mathrm{I}$ 处为零的原函数，则 $g$ 是族 $(g_{\alpha})$ 在交集 $\mathrm{I} \cap [x_0, +\infty[$ 上的上包络，而是它在交集 $\mathrm{I} \cap ] - \infty$ , $x_0]$ 上的下包络。（限于这两个区间中的第一个，证明：若 $u$ 是 $(g_{\alpha})$ 在 $\mathrm{I} \cap [x_0, +\infty[$ 上的上包络，则 $u(x + h) - u(x) \leqslant g(x + h) - g(x)$（对 $h > 0$）成立；然后证明，对一切 $\alpha$，有 $u(x + h) - u(x) \geqslant g_{\alpha}(x + h) - g_{\alpha}(x)$，并由最后这个不等式断定 $\liminf_{h \to 0} (u(x + h) - u(x))/h \geqslant f(x)$；由此推出命题。）

给出一个区间 I 上的递增连续函数序列 $(f_n)$ 的例子，这些函数一致有界，但其上包络在 I 上没有严格原函数。

## 解答

记 \(I_+=I\cap[x_0,\infty)\)。由原函数的单调性判据，\(g-g_\alpha\) 在 \(I\) 上递增，故 \(u=\sup_\alpha g_\alpha\) 在 \(I_+\) 上有限。若 \(x,x+h\in I_+\) 且 \(h>0\)，则
\[
u(x+h)-u(x)\le g(x+h)-g(x).
\]
固定 \(\alpha\)，在取上确界时可把指标限于 \(f_\beta\ge f_\alpha\) 的 \(\beta\)，因为向上有向性及 \(g_\gamma\le g_\beta\) 在 \(I_+\) 上成立于 \(f_\gamma\le f_\beta\) 时。在这些指标上 \(g_\beta-g_\alpha\) 递增，故
\[
u(x+h)-u(x)\ge g_\alpha(x+h)-g_\alpha(x).
\]
第一式和任取一个 \(\alpha\) 的第二式，借原函数的连续性，保证 \(u\) 连续。令 \(h\downarrow0\)，再对 \(\alpha\) 取上确界，得到 \(u\) 在有右邻域处的右导数为 \(f(x)\)。所以 \(u-g\) 连续且右导数为零，必为常数。具体地，连续函数 \(v\) 若处处右导数小于零，则任意 \(a<b\) 有 \(v(b)\le v(a)\)，因为若反之，\(v\) 在 \([a,b]\) 上的最小点可取为 \(c<b\)，与 \(v'_+(c)<0\) 矛盾。应用于 \(\pm(u-g)-\varepsilon x\)，再令 \(\varepsilon\downarrow0\)。由 \(u(x_0)=g(x_0)=0\) 得 \(u=g\)。以 \(-g_\alpha(-x)\)、\(-g(-x)\) 对反射区间应用同一结论，便得到左侧的下包络。

取 \(I=[-1,1]\)，\(f_n(x)=\min(1,n\max(x,0))\)。它们连续、逐点递增且一致有界，上包络是 \(\mathbf1_{(0,1]}\)。其任一原函数若存在，按中值定理在负半轴必为常数，在正半轴必为斜率 \(1\) 的仿射函数，因而在 \(0\) 不可微。

---
