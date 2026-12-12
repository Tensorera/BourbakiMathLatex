## 题面

**第 3 题** ¶

设 G 是一个李群，H 是 G 的一个紧子群。假定 G 具有一个忠实的（有限维）线性表示。

**a)** 设 $\Theta_{\mathrm{H}}(\mathrm{G})$ 是 $\mathcal{C}(\mathrm{H};\mathbf{R})$ 中由 G 上的（连续）代表函数在 H 上的限制组成的子代数。证明 $\Theta_{\mathrm{H}}(\mathrm{G})$ 在 $\mathcal{C}(\mathrm{H};\mathbf{R})$ 中对一致收敛拓扑是稠密的。

**b)** 设 $f \in \Theta_{\mathrm{H}}(\mathrm{G})$。证明存在 G 在一个有限维实向量空间上的表示 $\sigma$，使得表示 $\sigma|H$ 的某个系数与 f 不正交（《谱理论》（编纂中））。

**c)** 设 $\rho:H\to\mathbf{GL}(V)$ 是 H 在一个有限维实向量空间上的表示。证明存在一个有限维实向量空间 W、一个表示 $\sigma:G\to\mathbf{GL}(W)$ 与一个单同态 $u:V\to W$，使得 $u(\rho(h)v)=\sigma(h)u(v)$（对 $h\in H$，$v\in V$）。

（化归到 $\rho$ 不可约的情形，并利用 b)。）

## 解答

**(a)** 代表函数由有限维表示的矩阵系数组成，它们的线性组合和乘积分别由直和及张量积表示给出。限制到 $H$ 后所得实代数包含常函数，并由忠实表示的矩阵系数分离 $H$ 中任意两点。实 Stone–Weierstrass 定理即给出所求稠密性。

**(b)** 原书此处确实印为 $f\in\Theta_H(G)$，须补上 $f\ne0$，否则结论在 $f=0$ 时不成立。实际上任何非零实连续函数 $f$ 都可取由 (a) 给出的代表函数 $b$，使 $\|b-f\|_\infty$ 足够小而满足 $\int_H bf\ne0$。把 $b$ 写成有限个表示的矩阵系数的线性组合，其中至少一个系数与 $f$ 不正交。

**(c)** 平均内积可将 $V$ 正交分解为不可约因子，所以只需处理不可约 $\rho$。选 $\rho$ 的非零系数 $f(h)=\langle\rho(h)v,v'\rangle$，由 (b) 取 $\sigma$ 的系数 $\langle\sigma(h)w,w'\rangle$ 与之有非零积分乘积。对秩一映射 $A:z\mapsto\langle z,v\rangle w$ 取平均
$$
T=\int_H\sigma(h)A\rho(h)^{-1}\,dh .
$$
变量代换表明 $T$ 交织 $H$ 的作用；$\langle T v',w'\rangle=\int_H\langle\sigma(h)w,w'\rangle f(h)\,dh\ne0$，其中对 $\rho$ 使用已平均的内积。故 $T$ 非零，且因 $\rho$ 不可约而为单射。对各因子的目标作直和即可。

---
