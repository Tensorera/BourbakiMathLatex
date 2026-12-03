## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间 $\mathbf{C}^2$ ，$u \in \mathcal{L}(\mathrm{E})$ 为满足 $u(ae_1 + be_2) = be_1$ 的自同态。

**a)** 证明 $u$ 的谱退缩为 0，并且对所有 $\lambda \in \mathbf{C}^*$ ，我们有公式

$$
\| \mathrm{R} (u, \lambda) \| ^ {2} = \frac {2}{1 + 2 | \lambda | ^ {2} - \sqrt {1 + 4 | \lambda | ^ {2}}}.
$$

由此导出伪谱 $\mathrm{PSp}_{\varepsilon}(u)$ （对所有 $\varepsilon > 0$ ）的形状。

## 解答

在题给基下 $u=\begin{pmatrix}0&1\\0&0\end{pmatrix}$，是非零平方为零的矩阵，因而谱恰为 $\{0\}$。令 $B=\lambda I-u$、$r=|\lambda|>0$。则 $B^*B$ 的迹为 $1+2r^2$，行列式为 $r^4$，最小特征值为
$$
\frac{1+2r^2-\sqrt{1+4r^2}}2 .
$$
取其倒数即 $\|B^{-1}\|^2$，得到题给公式。

最小奇异值也可写成 $\frac{\sqrt{1+4r^2}-1}{2}$。正文的伪谱采用严格不等式，因此 $\lambda\ne0$ 属于 $\operatorname{PSp}_\varepsilon(u)$ 当且仅当此值小于 $\varepsilon$，亦即 $r^2<\varepsilon(1+\varepsilon)$。把谱点 $0$ 包含在内，伪谱就是以 $0$ 为心、以 $\sqrt{\varepsilon(1+\varepsilon)}$ 为半径的开圆盘。

---
