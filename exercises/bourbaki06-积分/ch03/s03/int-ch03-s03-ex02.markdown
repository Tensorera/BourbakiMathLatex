## 题面

设空间 X 、E 与映射 f 如习题 1 中所定义，试证：映射 $\lambda \mapsto \lambda(\mathbf{f})$ （从 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 到 E 中）关于淡拓扑不连续。（若 $g_{k}$ （ $1 \leqslant k \leqslant n$ ）是 X 上的 $n$ 个连续标量函数，试证：存在 X 上的离散测度 $\lambda$ ，使 $\int g_{k} d\lambda = 0$ 对 $1 \leqslant k \leqslant n$ 成立，但 $\| \int \mathbf{f} d\lambda \|$ 可任意大。）

## 解答

对任给的 $n$ 个淡测试函数 $g_1,\ldots,g_n$，取 $n+1$ 个互异的正整数 $j_\ell$。由齐次线性方程组欠定，可取不全为零的复数 $c_\ell$，使 $\sum_\ell c_\ell g_k(1/j_\ell)=0$ 对各 $k$ 成立。置 $\lambda=\sum_\ell c_\ell\delta_{1/j_\ell}$，则 $\int f\,d\lambda=\sum_\ell(c_\ell/j_\ell)e_{j_\ell}\ne0$。把 $\lambda$ 任意放大仍消去所有这些测试，却使积分范数任意大。淡零邻域只由有限测试限制，故积分映射不连续。

---
