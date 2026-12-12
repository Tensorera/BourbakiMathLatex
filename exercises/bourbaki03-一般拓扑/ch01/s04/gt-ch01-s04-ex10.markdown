## 题面

a) 设 $(\mathbf{X}_{\alpha}, f_{\alpha\beta})$ 是拓扑空间的一个逆系统，X 是逆极限。设 $f_{\alpha}$ 是典范映射 $X \to X_{\alpha}$。对每个 $\alpha$，设 $Y_{\alpha}$ 是 $X_{\alpha}$ 的一个含有 $f_{\alpha}(X)$ 的子空间，使得诸 $Y_{\alpha}$ 构成诸 $X_{\alpha}$ 的子空间的一个逆系统。证明 $\varprojlim Y_{\alpha}$ 可典范地等同于 X。

b) 设 $(\mathbf{X}_{\alpha}^{\prime}, f_{\alpha\beta}^{\prime})$ 是带有同一有向指标集的另一个拓扑空间逆系统。对每个 $\alpha$，设 $u_{\alpha}: X_{\alpha} \to X_{\alpha}^{\prime}$ 是连续映射，使得诸 $u_{\alpha}$ 构成映射的一个逆系统。诸 $u_{\alpha}(\mathbf{X}_{\alpha})$ 构成诸 $X_{\alpha}^{\prime}$ 的子空间的一个逆系统；证明：若 $u = \varprojlim u_{\alpha}$ 且诸 $f_{\alpha}$ 是满射，则 $u(\mathbf{X})$ 在空间 $\varprojlim u_{\alpha}(\mathbf{X}_{\alpha})$ 中稠密。若不再假设诸 $f_{\alpha}$ 是满射，这个结果还成立吗？（参见《集合论》，第三章，§1，习题 32。）

## 解答

**(a)** 每个 $X$ 的兼容元组已逐坐标落在 $Y_\alpha$；反之 $Y_\alpha$ 的兼容元组当然也是 $X_\alpha$ 的。这给同一集合，而逐坐标取子空间与取积交换，故两者的极限拓扑也一致。

**(b)** 令 $L=\varprojlim u_\alpha(X_\alpha)$。在 $L$ 中任一非空基本开集，可由单个指标 $\alpha$ 的开约束表示（把有限坐标提升到一个共同上界）。取其中一点 $y$，选 $x_\alpha\in X_\alpha$ 使 $u_\alpha(x_\alpha)=y_\alpha$，再由 $f_\alpha$ 满射提升到 $x\in X$。于是 $u(x)$ 落在所给开集中，证明稠密。

没有满射假设时，取离散 $X_n=\{*\}\sqcup\{m\in\mathbb N:m\ge n\}$ 及包含作为过渡映射，极限仅有 $*$。令 $X'_n=\{0,1\}$ 及恒等过渡，令 $u_n(*)=0$、其余均为 $1$。每级像都是二点集，但 $u(X)=\{0\}$，在二点离散极限中不稠密。

---
