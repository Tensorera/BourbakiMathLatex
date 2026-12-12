## 题面

**第 13 题**

**(a)** 在 $\mathbf{R}^3$ 上定义如下乘法:

$$
(x, y, z). (x ^ {\prime}, y ^ {\prime}, z ^ {\prime}) = (x + x ^ {\prime} \cos z - y ^ {\prime} \sin z, y + x ^ {\prime} \sin z + y ^ {\prime} \cos z, z + z ^ {\prime}).
$$

证明由此得到一个可解实李群 $\mathbf{G}$, 使得 $\mathrm{DG} = \mathbf{R}^2\times \{0\}$.  的中心 $\mathbf{Z}$ 为 $\mathbf{G}$$\{0\} \times \{0\} \times 2\pi \mathbf{Z}$.

**(b)** 对于 $(x,y,z)\in G$, 令 $\pi (x,y,z)$ 为映射

$$
(\lambda , \mu) \mapsto (\lambda \cos z - \mu \sin z + x, \lambda \sin z + \mu \cos z + y)
$$

从 $\mathbf{R}^2$ 到 $\mathbf{R}^2$ 的映射. 证明 $\pi$ 是从 G 到仿射群 $G$ 的一个李子群 $\mathbf{G}'$ 的态射, 该子群由 $\mathbf{R}^2$ 的平移和旋转生成. 证明 $\mathbf{R}^2$$\operatorname{Ker} \pi = \mathbf{Z}$.

**(c)** 我们典范地将 $\mathrm{L}(\mathrm{G}) = \mathrm{T}_{(0,0,0)}\mathrm{G}$ 与 $\mathbf{R}^3$ 识别. 令 $(e_1, e_2, e_3)$ 为 $\mathbf{R}^3$ 的典范基. 证明 $[e_1, e_2] = 0$, $[e_3, e_1] = e_2$, $[e_3, e_2] = -e_1$.

**(d)** 证明当 $c \neq 0$ 时,

$$
\exp_ {\mathrm{G}} (a, b, c) = \left(\frac {1}{c} (a \sin c + b \cos c - b), \frac {1}{c} (- a \cos c + b \sin c + a), c\right).
$$

推出对所有 $u \in L(G)$, 都有 $Z \subset \exp(\mathbf{R}u)$. 证明 $\exp_G: L(G) \to G$ 既不是单射也不是满射.

## 解答

**(a)** 令 $R_z$ 表示平面转角 $z$ 的旋转，题给群律就是 $\mathbb R^2\rtimes\mathbb R$ 的 $(v,z)(w,t)=(v+R_z w,z+t)$。故得到实解析可解李群，商掉平移后交换，所以导出群包含于平移群。取例如 $z=\pi$，$R_z-1=-2I$ 满射，故与该旋转的交换子遍历平移群，得到等号。中央元素 $(v,z)$ 要与所有平移交换，须 $R_z=I$，又要与所有旋转交换，须 $v=0$。故中心正为 $\{(0,0,2\pi k):k\in\mathbb Z\}$。

**(b)** 平移与旋转的合成为 $w\mapsto v+R_z w$，乘法正合于该仿射作用，故为解析满态射到保定向的欧氏等距群。核条件是 $v=0,R_z=I$，即中心。

**(c)** 半直积微分给出 $e_3$ 对平移平面的作用为 $J=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$，平移彼此交换。这就是题给三个括号。

**(d)** 对初速度 $(a,b,c)$，一参数群的第三坐标是 $ct$，前两坐标为 $\int_0^t R_{cs}(a,b)\,ds$，因为平移速度由半直积左平移得到。积分并取 $t=1$ 即为题给公式；$c=0$ 时则为 $(a,b,0)$。对 $c\ne0$，取参数 $t=2\pi k/c$ 即给出整个中心 $Z\subset\exp(\mathbb R(a,b,c))$。题面若写对所有 $u$，应加 $c\ne0$，如 $u=e_1$ 时像只含平移，不含非单位中央元。取 $c=2\pi$，所有 $(a,b,c)$ 指数均为 $(0,0,2\pi)$，故不单射；同时 $(1,0,2\pi)$ 无原像，因为第三坐标强制 $c=2\pi$，在这一参数上前两坐标恒为零，故不满射。

---
