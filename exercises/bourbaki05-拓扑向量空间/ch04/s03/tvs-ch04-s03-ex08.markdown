## 题面

设 E 是一个 Fréchet 空间，$E_{b}^{\prime}$ 是它的强对偶。假设存在一个处处稠密序列 $(x_{n}^{\prime})$ 于 $E_{b}^{\prime}$ 中。证明：E 满足第一可数公理。（设 $(\mathbf{K}_{n}^{\prime})$ 是 $E_{b}^{\prime}$ 的典范有界结构的一个由闭凸均衡集组成的可数基。对每个系统 $\alpha$ ——它由一点 $x_{n}^{\prime}$ 、任意有限个有理数 $\lambda_{k} > 0 (1 \leqslant k \leqslant m)$ 以及 m 个指标 $n_{k}$ 组成，且满足 $x_{n}^{\prime} \notin 2 \sum_{k=1}^{m} \lambda_{k} K_{n_{k}}^{\prime} = 2 H_{\alpha}^{\prime}$ ——取 $x_{\alpha} \in E$ 使得

方程为 $\langle x_{\alpha}, y' \rangle = 1$ 的超平面把两个弱紧集 $\mathrm{H}_{\alpha}'$ 与 $x_{n}' + \mathrm{H}_{\alpha}'$ 严格分离。证明：对每个 $x' \neq 0$ （属于 $\mathrm{E}'$ ），存在一个系统 $\alpha$ 使得 $\langle x_{\alpha}, x' \rangle \neq 0$ 。为此，考虑 0 的一个邻域 $\mathrm{V}'$ （$\mathrm{E}_b'$ 中的），使得 $\mathrm{V}' \cap (x' + \mathrm{V}') = \emptyset$ ，然后对每个整数 $m$ ，取有理数 $\lambda_m > 0$ 使得 $\lambda_m \mathrm{K}_m' \subset \mathrm{V}'$ ；利用如下事实：并 $\mathrm{U}' \subset \mathrm{V}'$ （由诸 $\lambda_m \mathrm{K}_m'$ 取并）是 0 的一个邻域（exerc. 7，以及 IV, 第 58 页, exerc. 3, b)），并且存在 $n$ 使得 $x_n' \in x' + \mathrm{U}'$ 。

## 解答

本题结论中的旧称“第一可数公理”指 $E$ 可分；普通的第一可数性已由 Fréchet 假设给出。

$E'_b$ 为 (DF)，又按假设可分，故由第 7 题 (c) 次桶型，再由第 3 题 (b) 有界型。取有界基 $K_n$ 为 $E$ 的零邻域的极集，各 $K_n$ 弱紧。对每个满足 $u_j\notin 2H$ 的组合
$$
u_j=x_j',\qquad H=\sum_{r=1}^m t_r K_{n_r},\qquad t_r>0\text{ 有理},
$$
选 $x_{j,H}\in E$ 使
$\operatorname{Re}u_j(x_{j,H})>2\sup_{v\in H}|v(x_{j,H})|$。
此处 $2H$ 弱紧绝对凸，所以可由分离定理做到。这组测试向量是可数的。

给任意 $0\ne u\in E'$，取强绝对凸零邻域 $V$ 使 $u\notin3V$。选正有理数 $t_n$ 使 $t_nK_n\subset2^{-n}V$，于是 $\bigcup_n t_n K_n$ 的绝对凸包 $U$ 含于 $V$，且吸收每个强有界集。$E'_b$ 有界型使 $U$ 为零邻域，故存在 $u_j\in u+U$。取有限个不同指标，使 $u_j-u\in H=\sum t_nK_n\subset V$。若 $u_j\in2H$，则 $u\in3H\subset3V$，矛盾。因此有对应 $x_{j,H}$，并且 $\operatorname{Re}u(x_{j,H})>\sup_H|v(x_{j,H})|\ge0$。故这可数族分离 $E'$；由 Hahn–Banach，其线性张成在 $E$ 中稠密，再取有理（复数情形为高斯有理）线性组合，得到可数稠密集。

---
