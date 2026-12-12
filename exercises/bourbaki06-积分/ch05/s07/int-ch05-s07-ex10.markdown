## 题面

设 $X, Y$ 为两个局部紧空间。证明：每个逆紧连续映射 $\pi$（把 $X$ 映入 $Y$ 中）都是保守的。（该假设蕴含：映射 $f \mapsto f \circ \pi$（从 $\mathcal{K}(Y)$ 到 $\mathcal{C}(X)$ 中）的像 $E$ 含于 $\mathcal{K}(X)$ 中；然后，对每个正测度 $\nu$（在 $Y$ 上），把 TVS, II, §3, No. 1 的命题 1 的推论应用于子空间 $E$（$\mathcal{K}(X)$ 的）以及正线性形式 $f \circ \pi \mapsto \nu(f)$（$E$ 上的）。）

## 解答

适当映射的像 $\pi(X)$ 闭。设 $\nu$ 集中于 $\pi(X)$，在 $E=\{f\circ\pi:f\in\mathcal K(Y;\mathbb R)\}$ 上定义 $L(f\circ\pi)=\nu(f)$。若 $f\circ\pi=0$，则 $f$ 在 $\pi(X)$ 上为零，故泛函良定义；若 $f\circ\pi\ge0$，则 $f$ 在 $\pi(X)$ 上非负，故 $L$ 正。适当性保证 $E\subset\mathcal K(X;\mathbb R)$。且它序上支配 $\mathcal K(X;\mathbb R)$：对任意 $g$，从 $Y$ 中取非负紧支集函数 $f$ 在 $\pi(\operatorname{supp}g)$ 上等于 $\|g\|_\infty$，则 $f\circ\pi\ge g$。由正线性延拓定理，$L$ 延拓为 $\mathcal K(X;\mathbb R)$ 上的正线性泛函 $\mu$。对每个 $f$ 有 $\mu(f\circ\pi)=\nu(f)$，所以 $\pi_*\mu=\nu$。

---
