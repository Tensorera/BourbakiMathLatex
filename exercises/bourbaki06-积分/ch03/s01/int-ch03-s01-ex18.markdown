## 题面

设 $X$ 是紧空间，$\mu$ 是 $X$ 上满足 $\mu(1) = \| \mu \|$ 的测度。试证 $\mu$ 是正测度。（若 $\mu_1 = \mathcal{R}(\mu)$ ，$\mu_2 = \mathcal{I}(\mu)$ ，先注意 $\mu_1(1) = \| \mu_1 \|$ ，并利用 Ch. II, §2, No. 2, 命题 4 证明 $\mu_1$ 是正测度；然后证明 $\mu_2 = 0$ ，办法是考虑 $\mu(1 + if)$ （对适当的函数 $f \in \mathcal{C}(X; \mathbf{R})$ 。）

## 解答

令 $m=\|\mu\|=\mu(1)\ge0$，$\mu_1=\operatorname{Re}\mu$、$\mu_2=\operatorname{Im}\mu$ 视为实线性形式。$\|\mu_1\|\le m$，且 $\mu_1(1)=m$。若 $0\le f\le1$，则 $\|1-f\|_\infty\le1$ 给 $\mu_1(f)=m-\mu_1(1-f)\ge0$；缩放即证明 $\mu_1$ 正。对实值 $f$、$t\in\mathbb R$，
$$
m-t\mu_2(f)=\operatorname{Re}\mu(1+it f)
\le m\sqrt{1+t^2\|f\|_\infty^2}.
$$
右边减去 $m$ 是 $O(t^2)$。分别从正、负侧令 $t\to0$，得 $\mu_2(f)=0$。所以 $\mu$ 就是正测度 $\mu_1$。

---
