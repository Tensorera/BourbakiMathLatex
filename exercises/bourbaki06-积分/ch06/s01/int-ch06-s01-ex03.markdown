## 题面

设 S、T、Y 是三个无穷远处可数的局部紧空间，且 Y 具有可数基。设 $\rho$（相应地 $\sigma$）是 S（相应地 T）上的正测度，$\nu = \rho \otimes \sigma$，并设 $(\lambda_{s,t})_{(s,t) \in \mathbb{S} \times \mathbb{T}}$ 是 Y 上的一个 $\nu$-适宜$^{1}$正测度族。那么，存在一个 $\rho$-可忽略集 N，使得对每个 $s \notin N$，族 $(\lambda_{s,t})_{t \in \mathbb{T}}$ 都是 $\sigma$-适宜的；族 $s \mapsto \int \lambda_{s,t} d\sigma(t)$（几乎处处有定义）是 $\rho$-适宜的，且

$$
\iint \lambda_ {s, t} d \rho (s) d \sigma (t) = \int d \rho (s) \int \lambda_ {s, t} d \sigma (t).
$$

（对空间 $\mathrm{X} = \mathrm{S} \times \mathrm{T}$ 应用习题 2，并注意 $\nu = \int (\varepsilon_s \otimes \sigma) d\rho(s)$。）

## 解答

设 $X=S\times T$，对 $s\in S$ 取 $m_s=\varepsilon_s\otimes\sigma$。对 $a\in\mathcal K(X)$，函数 $s\mapsto\int a(s,t)d\sigma(t)$ 连续且有紧支集：只须在支集的两个紧投影上计算，连续性由紧参数上的一致连续性与有限测度得到。因此 $(m_s)$ 适宜，且由乘积测度公式 $\int m_s\,d\rho(s)=\nu$。$X$ 无穷远处可数，对 $m_s$ 和 $x=(s,t)\mapsto\lambda_{s,t}$ 应用习题 2。$m_s$ 是 $\sigma$ 在闭嵌入 $t\mapsto(s,t)$ 下的像，故内层恰为所给 $t$ 积分，其适宜性也随该识别转移。$S$ 无穷远处可数，故习题 2 给出的局部 $\rho$-可忽略例外集为 $\rho$-可忽略集。

---
