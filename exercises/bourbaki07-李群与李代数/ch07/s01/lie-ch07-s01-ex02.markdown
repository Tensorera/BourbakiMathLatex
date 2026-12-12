## 题面

**第 2 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 $k$ 是完全域。设 $V$ 是有限维向量空间，$u, v \in \operatorname{End}(V)$ 。设 $u_s, u_n, v_s, v_n$ 是 $u, v$ 的半单分量与幂零分量。下列条件等价：(i) 存在整数 $m$ 使 $(\operatorname{ad} u)^m v = 0$ ；(ii) $u_s$ 与 $v$ 交换。（为证 (i) $\Longrightarrow$ (ii)，化归到 $k$ 代数闭的情形并利用引理 1 (ii)。）

## 解答

写 $u=u_s+u_n$，则 $\operatorname{ad}u_s,\operatorname{ad}u_n$ 交换。延拓到代数闭包后，$u_s$ 可对角化，在矩阵单位基上 $\operatorname{ad}u_s$ 的本征值是 $u_s$ 的本征值之差；故它半单。另因 $u_n$ 幂零，$\operatorname{ad}u_n=L_{u_n}-R_{u_n}$ 是两个交换幂零算子的差，所以幂零。每个 $\operatorname{ad}u_s$ 的本征空间由 $\operatorname{ad}u_n$ 保持；当本征值非零时，$\operatorname{ad}u$ 在该空间上可逆，而当它为零时，$\operatorname{ad}u$ 幂零。因此 $\operatorname{ad}u$ 的广义零空间恰是 $\ker\operatorname{ad}u_s$。此等式可从代数闭包下降至 $k$，就是所求。

---
