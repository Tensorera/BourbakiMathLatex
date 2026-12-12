## 题面

设 $(\mathbf{G}_i)_{i\in I}$ 是拓扑群的一个族，并设 $\mathbf{G} = \prod_{i\in I}\mathbf{G}_i$ 是赋以 §2 习题 23 中定义的拓扑的积群。试证：若诸 $\mathbf{G}_i$ 都完备，则 $\mathbf{G}$ 也完备。

## 解答

设 $(x_\lambda)$ 是右 Cauchy 网。每个坐标投影都连续而且右一致连续，所以第 $i$ 坐标在完备的 $G_i$ 中收敛于某个 $x_i$。令 $x=(x_i)$。给定基本盒式单位元邻域 $\prod_iV_i$，设其受限坐标集为 $J$，$|J|<c$。在每个 $i\in J$ 取闭单位元邻域 $W_i\subset V_i$（拓扑群可用 $\overline U\subset UU^{-1}$ 将邻域缩闭），其他坐标取 $W_i=G_i$。按 Cauchy 条件，对充分大的 $\lambda,\mu$，同时有 $x_{\mu,i}x_{\lambda,i}^{-1}\in W_i$ 对所有 $i\in J$ 成立。固定这样的 $\lambda$，令 $\mu$ 在每个坐标趋于极限。由于 $W_i$ 闭，得到 $x_i x_{\lambda,i}^{-1}\in W_i$ 对所有 $i\in J$ 成立。因此 $x_\lambda$ 在盒式拓扑下趋于 $x$。$G$ 右完备便左右都完备。

---
