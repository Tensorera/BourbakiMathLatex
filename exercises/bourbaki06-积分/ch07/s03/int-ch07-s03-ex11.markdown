## 题面

设 $G$ 为紧群 $\mathbf{O}(n, \mathbf{R})$，$\lambda$ 为 $G$ 上的归一化 Haar 测度。对 $0 < k < n$，令 $H$ 为 $G$ 中的闭子群，它（全局）保持 $\mathbf{R}^k$（$\mathbf{R}^n$ 中）不变；赋予商拓扑的齐性空间 $G / H$ 可典范地与 Grassmann 流形 $E = G_{n-1, k-1}(\mathbf{R})$ 识别，该流形由 $k$ 维的 $\mathbf{R}^n$ 线性子空间组成。存在一个测度 $\mu$，定义在 $E$ 上且在 $G$ 下不变，除相差一个常数外确定。对每个子空间 $P \in E$，令 $\sigma_P$ 为 $\mathbf{R}^k$ 的 Lebesgue 测度在 $s \in G$ 下的像，其中 $s \cdot \mathbf{R}^k = P$（与满足此关系的 $s \in G$ 的选取无关）。证明可以如此选取 $\mu$，使其满足如下性质：对每个连续函数 $f$，其定义在 $\mathbf{R}^n$ 上且具有紧支集，以及每个 $P \in E$，令 $F(P) = \int_{P} f(x) d\sigma(x)$；则

$$
\int_ {\mathrm{E}} \mathrm{F} (\mathrm{P}) d \mu (\mathrm{P}) = \int_ {\mathbf {R} ^ {n}} \| x \| ^ {k - n} f (x) d x.
$$

（若 $\mathbf{P}_0 = \mathbf{R}^k$，注意可以写成 $\int_{\mathbf{E}} \mathrm{F}(\mathrm{P}) d\mu(\mathrm{P}) = c \int_{\mathbf{G}} \mathrm{F}(s \cdot \mathrm{P}_0) d\lambda(s)$，其中 $c$ 是适当的常数；另一方面，

$$
\int_ {\mathrm{G}} f (s \cdot x) d \lambda (s) = c ^ {\prime} \int_ {\mathbf {S} _ {n - 1}} f (\| x \| z) d \omega_ {n - 1} (z)
$$

采用习题 8 的记号；最后使用 Exer. 8 b)。）

## 解答

---
