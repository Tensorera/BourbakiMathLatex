## 题面

令 $\mathbf{P}$ 为复数 $z = x + iy$ 所成的集合，其虚部为 $>0$。证明 $\mathbf{SL}(2,\mathbf{R})$ 按下式在 $\mathbf{P}$ 上连续且传递地左作用：

$$
\left( \begin{array}{c c} a & b \\ c & d \end{array} \right) \cdot z \mapsto \frac {a z + b}{c z + d}
$$

并证明由此 P 成为 $\mathbf{SL}(2,\mathbf{R})$ 的拓扑齐性空间。证明 $y^{-2}dx dy$ 是 P 上的不变测度。

## 解答

设 $g=\left(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\right)$，则 $cz+d$ 在上半平面不为零。由 $ad-bc=1$，
\[
\operatorname{Im}\frac{az+b}{cz+d}=\frac{\operatorname{Im}z}{|cz+d|^2}>0.
\]
矩阵乘法对应分式线性映射的复合，公式联合连续，因此给连续左作用。若 $z=x+iy$，矩阵
\[
g_z=\begin{pmatrix}\sqrt y&x/\sqrt y\\0&1/\sqrt y\end{pmatrix}
\]
把 $i$ 送到 $z$，故作用传递。$i$ 的稳定子是 $\mathrm{SO}(2)$（由 $ai+b=i(ci+d)$ 比较实虚部），且 $z\mapsto g_z$ 连续，因此诱导 $\mathrm{SL}(2,\mathbf R)/\mathrm{SO}(2)\to\mathbf P$ 为同胚。

又 $g'(z)=(cz+d)^{-2}$，故实 Jacobian 的绝对值为 $|cz+d|^{-4}$。变换后 $y'=y/|cz+d|^2$，所以 $(y')^{-2}\,dx'\,dy'=y^{-2}\,dx\,dy$，即所求不变测度。

---
