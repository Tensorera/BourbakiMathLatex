## 题面

设 $\mu$ 是局部紧空间 $X$ 上的一个测度。试证 $|\mu| = \sup \mathcal{R}(\alpha \mu)$ ，其中标量 $\alpha$ 遍历绝对值 $\leqslant 1$ 的复数所成之集。（注意，对每个函数 $g \in \mathcal{K}(X; \mathbf{C})$ 及每个 $\varepsilon > 0$ ，存在有限个映射 $h_i$ （把 $X$ 映入 $[0,1]$ ，具有紧支集）以及标量 $\alpha_i$ ，使 $\| g - \sum_{i} \alpha_i h_i \| \leqslant \varepsilon$ 且 $\| |g| - \sum_{i} |\alpha_i| h_i \| \leqslant \varepsilon$ 。）

试证亦有 $|\mu| = \sup \mathcal{R}(h \cdot \mu)$ ，其中 $h$ 遍历 $\mathcal{K}(\mathrm{X};\mathbf{C})$ 中满足 $\| h\| \leqslant 1$ 的函数所成之集。

## 解答

对非负 $f\in C_c(X)$，总变差的公式为 $|\mu|(f)=\sup_{|g|\le f}|\mu(g)|$，其中 $g\in C_c(X;\mathbb C)$。因此 $|\mu|$ 是每个 $\operatorname{Re}(\alpha\mu)$（$|\alpha|\le1$）的上界。若实测度 $\nu$ 是它们的共同上界，取 $\alpha=0$ 得 $\nu\ge0$；对任意非负测试函数 $h$ 选相位，得 $\nu(h)\ge|\mu(h)|$。对任一复测试函数 $g$，在其取值的紧圆盘上取网孔任意小的连续有限单位分解，选代表 $\alpha_i$，再乘一个在 $g$ 的支集上为 $1$ 的紧支集截断函数。这样得到 $0\le h_i\le1$，全在一个固定紧集支撑，$\sum_i\alpha_i h_i$ 一致逼近 $g$，同时 $\sum_i|\alpha_i|h_i$ 一致逼近 $|g|$（因为绝对值是 Lipschitz）。由
$|\mu(\sum_i\alpha_i h_i)|\le\sum_i|\alpha_i|\nu(h_i)$
及两测度在固定紧支集阶段的连续性，得 $|\mu(g)|\le\nu(|g|)$。对 $|g|\le f$ 取上确界，得 $|\mu|(f)\le\nu(f)$，证明首式。

若 $\|h\|_\infty\le1$ 则 $\operatorname{Re}(h\mu)\le|\mu|$，故后者仍为上界。反过来，对任何固定非负测试函数 $f$，取截断 $\chi=1$ 于其支集，并在第二族取 $h=\alpha\chi$。这样其在 $f$ 上的值等于 $\operatorname{Re}(\alpha\mu)(f)$。因此第二族的任一共同上界也是第一族的共同上界，证所求。

---
