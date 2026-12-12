## 题面

设 $X, Y$ 为两个紧空间，$U$ 为 Banach 空间 $\mathcal{C}(X; \mathbf{R})$ 到 Banach 空间 $\mathcal{C}(Y; \mathbf{R})$ 中的连续线性映射，$\pi : X \to Y$ 为连续映射。假设对每个 $y \in Y$ 及每个函数 $f \in \mathcal{C}(X; \mathbf{R})$，

$$
\inf _ {\pi (x) = y} f (x) \leqslant (U \cdot f) (y) \leqslant \sup _ {\pi (x) = y} f (x).
$$

证明：在这些条件下，存在一个淡连续映射 $\sigma: y \mapsto \sigma_y$（从 Y 到 $\mathcal{M}_+(X)$ 中），使对每个 $y \in Y$，$\sigma_y$ 由 $\overline{\pi}^{-1}(y)$ 承载，且 $(U \cdot f)(\pi(x)) = \langle f, \sigma_{\pi(x)} \rangle$（对一切 $x \in X$）成立；反之亦然。（考察转置 $^t U$ 。）

## 解答

上下界假设迫使每个纤维非空，否则空纤维的上下确界不可能夹住有限实数。定义 \(\sigma_y={}^tU(\varepsilon_y)\)，即 \(\sigma_y(f)=(Uf)(y)\)。由下界，非负 \(f\) 有非负评价，所以它为正 Radon 测度。对 \(f=1\) 上下界均为 \(1\)，故 \(\sigma_y(X)=1\)。若非负连续 \(f\) 的支撑与纤维不交，其纤维上确界为零，故 \(\sigma_y(f)=0\)。因此 \(\sigma_y\) 支撑在闭纤维 \(\pi^{-1}(y)\)。每个 \(y\mapsto\sigma_y(f)=(Uf)(y)\) 连续，故 \(y\mapsto\sigma_y\) 淡连续，并给出题述公式。

反向，应保留上面自动得到的概率归一化 \(\sigma_y(X)=1\)。对一个淡连续、各 \(\sigma_y\) 在相应纤维上的概率核，令 \((Uf)(y)=\int f\,d\sigma_y\)。线性、连续及 \(\|U\|\le1\) 分别由积分和总质量 \(1\) 得到。因积分只在纤维上取值，它位于该纤维上的上下确界之间，得原假设。若反向只要求正测度而不归一化，则零核给出反例，因 \(U1=0\) 不满足夹逼。

---
