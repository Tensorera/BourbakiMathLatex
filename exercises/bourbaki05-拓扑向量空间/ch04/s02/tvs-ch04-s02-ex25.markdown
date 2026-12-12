## 题面

设 E 是一个满足第一可数公理的 Banach 空间。证明下列性质等价：

α) E 不是自反的。

$\beta)$ 对每个数 $\theta$ （满足 $0 < \theta < 1$ ），存在一个序列 $(x_n')$ （在 $\mathbf{E}'$ 中），使得 $\| x_n'\| \leqslant 1$ 对所有 $n$ ，序列 $(x_n')$ 对于 $\sigma (\mathrm{E}',\mathrm{E})$ 收敛于 0，并且 0 到由诸 $x_{n}^{\prime}$ 生成的凸集的距离 $\geqslant \theta$ 。

$\gamma)$ 对每个数 $\theta$ （满足 $0 < \theta < 1$ ）以及每个序列 $\lambda_{n}$ （诸数 $>0$ ，满足 $\sum_{n} \lambda_{n} = 1$ ），存在一个数 $\alpha$ 使得 $\theta \leqslant \alpha \leqslant 1$ ，以及点的一个序列 $(y_{n}')$ ，其点属于

E' ，使得 $\| y_n'\| \leqslant 1$ 对所有 $n$ ，$\left\| \sum_{n}\lambda_ny_n'\right\| = \alpha$ ，且 $\left\| \sum_{k=1}^{n}\lambda_ky_k'\right\| \leqslant \alpha (1 - \theta \sum_{j=n+1}^{\infty}\lambda_j)$ 对所有 $n$ 。

$\delta)$ 存在 $z' \in \mathrm{E}'$ ，使得没有任何 $x \in \mathrm{E}$ 满足 $\left|\langle x, z' \rangle\right| = \| x \| \cdot \| z'\|$ （James-Klee 定理）。

（要看 $\alpha$ ) 蕴含 $\beta$ )，注意存在 $z'' \in \mathrm{E}''$ 使得 $\| z'' \| < 1$ 且 $d(z'', \mathrm{E}) > \theta$ 。若 $(x_n)$ 是 $\mathrm{E}$ 中的一个处处稠密序列，求一个序列 $(x_n')$ （在 $\mathrm{E}'$ 中），使得 $\| x_n' \| < 1$ ，且 $\langle x_k, x_n' \rangle = 0$ （对 $k \leqslant n$ ）以及 $\langle x_n', z'' \rangle = \theta$ 。要看 $\beta$ ) 蕴含 $\gamma$ )，利用 exerc. 24。要看 $\gamma$ ) 蕴含 $\delta$ )，证明对每个 $x \in \mathrm{E}$ 有 $|\sum_{n} \lambda_n \langle x, y_n' \rangle| < \alpha$ （利用 $\gamma$ ）。）

## 解答

正确的条件是 $E$ 可分、$\gamma$ 中的 $(y_n')$ 还须弱星趋零，且 $\delta$ 中 $x$ 限于非零向量。确实，印式 $\gamma$ 可在任意非零 $E$ 中用一个单位泛函反复作为 $y_n'$，取 $\alpha=1$ 即满足不等式，而印式 $\delta$ 对 $x=0$ 永远失败。可分性是题提示要求存在稠密序列的假设。下面证明这一标准表述。

$\alpha\Rightarrow\beta$：若 $E$ 不自反，取 $E''/E$ 的非零元素。按商范数选足够接近最优的代表、再缩放，得 $z''$ 满足 $\|z''\|<1$、$d(z'',E)>\theta$。令 $(x_n)$ 在 $E$ 稠密，$F_n=\operatorname{span}\{x_1,\ldots,x_n\}$。在 $E'$ 中消灭 $F_n$ 的闭子空间上，$z''$ 的限制范数等于 $d(z'',F_n)>\theta$（用 Hahn–Banach 与有限维双极关系）。故可选该子空间中范数小于一的 $u_n$ 使 $z''(u_n)=\theta$，使用适当标量相位及缩放。因为 $u_n$ 最终消灭每个 $x_k$，且范数统一有界，故弱星趋零。任何有限凸组合 $u$ 仍使 $z''(u)=\theta$，因而 $\|u\|\ge\theta$。

$\beta\Rightarrow\gamma$：令 $C_n=\operatorname{conv}\{u_k:k\ge n\}$，对 Banach 空间 $E'$ 用第 24 题 (c)。所得 $y_n'\in C_n$，因每个 $x\in E$ 上尾部的 $u_k(x)$ 一致小，$y_n'$ 弱星趋零，且满足所给不等式。

$\gamma\Rightarrow\delta$：令 $z'=\sum_n\lambda_n y_n'$，范数为 $\alpha>0$。固定 $\|x\|=1$，由弱星趋零取 $n$ 使 $|y_k'(x)|<\alpha\theta/2$ 对所有 $k>n$。于是
$$
|z'(x)|\le\alpha(1-\theta\mu_{n+1})+
(\alpha\theta/2)\mu_{n+1}<\alpha.
$$
故 $z'$ 在非零向量上达不到题中等式。

$\delta\Rightarrow\alpha$：若 $E$ 自反，其单位球弱紧，$x\mapsto|z'(x)|$ 弱连续，故总能在单位球上达到范数。对非零 $z'$，达到点范数为一，矛盾。

---
