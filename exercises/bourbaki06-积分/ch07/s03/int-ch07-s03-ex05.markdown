## 题面

在 $\mathbf{R}^{n}$ 上赋予二次型 $x_{1}^{2} + x_{2}^{2} + \cdots + x_{n}^{2}$。令 $G_{n}$ 为行列式为 1 的 $\mathbf{R}^{n}$ 的位移群（Alg., Ch. IX, §6, No. 6, Def. 3）。

**a)** 证明 $\mathbf{G}_n$ 是幺模的。

**b)** $\mathbf{G}_2$ 的每个元素都能唯一写成如下形式：

$$
(x, y) \mapsto (u + x \cos \omega - y \sin \omega , v + x \sin \omega + y \cos \omega),
$$

其中 $u, v$ 属于 $\mathbf{R}$，而 $\omega$ 是半直线角群 $\Theta$ 的元素，且该群同构于 $\mathbf{U}$。证明 $du \otimes dv \otimes d\omega$（其中 $d\omega$ 是 $\Theta$ 上的 Haar 测度）是 $G_2$ 上的 Haar 测度。

## 解答

**(a)** 以 $(u,R)\in\mathbf R^n\rtimes \mathrm{SO}(n)$ 表示位移，乘法为 $(u,R)(v,S)=(u+Rv,RS)$。Lebesgue 测度 $du$ 与旋转群 Haar 测度 $dR$ 的乘积左不变，因为旋转矩阵行列式的绝对值为 $1$。它也右不变：固定 $R$ 时，右乘给实坐标加 $Rv$，而旋转群紧，其 Haar 测度右不变。依 Fubini，$G_n$ 幺模。

**(b)** 每个平面保定向正交变换唯一由一个模 $2\pi$ 的角决定，故与向量 $(u,v)$ 给出题中的唯一坐标。由 (a)，这些坐标中的 Haar 测度是 $du\,dv\,d\omega$，其中角因子为角群的 Haar 测度。

---
