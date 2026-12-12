## 题面

**第 11 题** ¶

对任意整数 $n \geq 1$ ，定义映射 $\varphi_n$，其定义由 $(0, \frac{1}{2} (\times \mathbf{T}^2 \text{ 到 } \mathbf{R}^3 \text{ 令 } \varphi_n(r; \alpha, \beta) = ((n + r \cos 2\pi\beta) \cos 2\pi\alpha, (n + r \cos 2\pi\beta) \sin 2\pi\alpha, r \sin 2\pi\beta)$ 给出。令

$$
\mathrm{T} _ {n} = \varphi_ {n} \left(\left[ 0, \frac {1}{2} \right[ \times \mathbf {T} ^ {2}\right), \quad \mathrm{S} _ {n} = \varphi_ {n} (\{0 \} \times \mathbf {T} ^ {2}).
$$

**a)** 证明 $\varphi_{n}$ 在 $\left[0,\frac{1}{2}\right[\times T^{2}$ 上的限制是一个（类为 $C^{\omega}$ 的）从 $\left]0,\frac{1}{2}\right[\times T^{2}$ 到 $T_{n}-S_{n}$ 的同构。

**b)** 设 $f_{n}:\mathrm{T}_{n}\to \mathrm{T}_{n}$ 为在 $\mathrm{S}_n$ 上与恒等映射重合并满足下式的映射：

$$
f _ {n} (\varphi_ {n} (r; \alpha , \beta)) = \varphi_ {n} (r; \alpha - (n - 1) \beta , - \alpha + n \beta)
$$

当 r > 0 时，证明 $f_{n}$ 诱导出 $T_{n} - S_{n}$ 的一个自同构。

**c)** 证明在 $R^{3}$ 上存在一个实解析流形结构，使得映射 $f_{n}: T_{n} \to R^{3}$ 和典则注入 $R^{3}-\bigcup_{n} S_{n} \to R^{3}$ 都是解析的。将由此定义的实解析流形记为 X。

$d)$ 对于 $\vartheta \in \mathbf{T}$，将旋转记为 $\mathrm{R}_{\vartheta}$

$$
(x, y, z) \mapsto (x \cos 2 \pi \vartheta - y \sin 2 \pi \vartheta , x \sin 2 \pi \vartheta + y \cos 2 \pi \vartheta , z)
$$

在 $\mathbf{R}^3$ 上。证明，对于 $\theta \in \mathbf{T}$ 和 $u \in \mathrm{X}$，规定

$$
\vartheta . u = \mathrm{R} _ {\vartheta} (u) \quad \text { if } \quad u \in \mathrm{X} - \bigcup_ {n} \mathrm{S} _ {n};
$$

$\vartheta .u = \mathrm{R}_{n\vartheta}(u)$ 若 $u\in \mathrm{S}_n$ 对某个整数 $n\geq 1$

定义了 $\mathbf{T}$ 在 $\mathrm{X}$ 上的解析作用律。

**e)** 证明 X 的轨道类型集合（对于 d) 中定义的 T 作用）是无限的。

**f)** 证明不存在一个与 T 的作用相容的嵌入，将 X 嵌入某个 T 在线性作用的有限维向量空间中（使用习题 9）。

## 解答

**(a)** 令 $R=(x^2+y^2)^{1/2}$。在 $T_n$ 内有 $R>0$，且
$$
r=\sqrt{(R-n)^2+z^2},\qquad e^{2\pi i\alpha}=(x+iy)/R,\qquad
e^{2\pi i\beta}=((R-n)+iz)/r\quad (r>0).
$$
这些是实解析的逆公式。对整个管状邻域，$(\alpha,u+iv)=(\alpha,R-n+iz)$ 给出标准解析坐标 $\mathbb T\times\{|w|<1/2\}$。

**(b)** 在 $r>0$ 时，角坐标变换的整数矩阵为
$$
M_n=\begin{pmatrix}1&-(n-1)\\-1&n\end{pmatrix},\qquad \det M_n=1.
$$
因此它是二维环面的解析自同构，且保持 $r$。加上在圆心轴的恒等映射，$f_n$ 在集合意义上为双射。

**(c)** 设 $O=\mathbb R^3\setminus\bigcup_n S_n$，圆心轴族在通常 $\mathbb R^3$ 中局部有限，故 $O$ 开。用通常解析流形 $O$ 在自身上的恒等图，以及每个通常开管 $T_n$ 向集合 $T_n$ 的图 $f_n$ 建立图册。管子两两不交，和 $O$ 上图的交叠由 (b) 给出解析转移。新拓扑有可数基。分离两点时，若同在一个图中可在图内分离；若为不同管的轴上点，可用互不交管分离；若一个在轴上而另一点不在同一管，则可用保持半径的更小管，以及后一点在 $O$ 或另一管中避开此小管的邻域分离。故图册给出分离实解析流形，且两种题定映射均解析。

**(d)** 在 $O$ 上仍是通常旋转。在 $f_n$ 图中，外部角变量平移 $(\vartheta,0)$ 等于内部角变量平移 $M_n^{-1}(\vartheta,0)=(n\vartheta,\vartheta)$。在 (a) 的实心环面坐标中即
$$
(\alpha,w)\longmapsto(\alpha+n\vartheta,e^{2\pi i\vartheta}w).
$$
这在 $w=0$ 也解析，且恰给出题定的 $R_{n\vartheta}$。这些局部公式满足群作用律并在交叠一致。

**(e)** $O$ 中 $x=y=0$ 的点固定于整个 $\mathbb T$，$O$ 中其余点的固定子平凡。$S_n$ 上的固定子是阶为 $n$ 的循环子群。$\mathbb T$ 交换，故后一族给出无穷轨道类型。

**(f)** 有限维线性空间中的 $\mathbb T$ 作用因 $\mathbb T$ 紧而固有，由第 9 题只有有限种轨道类型。单射等变映射保持每点的固定子，因此 (e) 排除了所要求的嵌入。

---
