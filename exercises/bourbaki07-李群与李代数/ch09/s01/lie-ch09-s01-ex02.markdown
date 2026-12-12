## 题面

**第 2 题**

设 H 是由复数 $\tau$ 中满足 $\mathcal{I}(\tau) > 0$ 者组成的集合。

**a)** 证明可以在 H 上定义离散群 $\mathbf{SL}(2,\mathbf{Z})$ 的解析左作用律，规定 $\gamma\tau=\frac{a\tau+b}{c\tau+d}$；对所有 $\gamma=\begin{pmatrix}a&b\\ c&d\end{pmatrix}\in\mathbf{SL}(2,\mathbf{Z})$ 和 $\tau\in H$，该规定成立。

**b)** 对于 $\tau\in H$，记 $T_{\tau}$ 为复环面 $\mathbf{C}/(\mathbf{Z}+\mathbf{Z}\tau)$。证明映射 $\tau\mapsto T_{\tau}$ 通过取商诱导出从集合 $\mathrm{H}/\mathrm{SL}(2,\mathbf{Z})$ 到维数为 1 的复环面的同构类集合的一个双射。

## 解答

a) 若 \(\tau\in H\)，\(c\tau+d\ne0\)，直接计算
\(\operatorname{Im}(\gamma\tau)=\operatorname{Im}(\tau)/|c\tau+d|^2>0\)。
分式线性变换的复合按矩阵相乘，恒等矩阵作用恒等，且每个变换复解析，故为所给离散群的解析左作用。

b) 任一一维复环面为 \(\mathbb C/\Lambda\)，在秩二格中选正向基并缩放第一基向量为 \(1\)，于是第二个为某 \(\tau\in H\)。同构在普适覆盖上提升为非零复线性乘法，故等价于两格成比例。若只把同构理解为复流形同构，先平移令它保零点，所提升映射的导数是格周期的整函数而有界，故同样为线性。复数缩放保持实平面定向，所以比例格的两个正向整基由行列式 \(1\) 的矩阵相连。若 \(\gamma=\bigl(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\bigr)\)，则
\[
\mathbb Z+\mathbb Z(\gamma\tau)=(c\tau+d)^{-1}\bigl(\mathbb Z+\mathbb Z\tau\bigr).
\]
反过来用两个正向基的整数变换也必得到这样的公式。故格同构类恰为所述轨道。

---
