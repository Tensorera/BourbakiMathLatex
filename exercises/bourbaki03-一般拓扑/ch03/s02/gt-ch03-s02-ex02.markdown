## 题面

a) 把命题 1、2、4 推广到半拓扑群（§ 1，习题 2）。（为证明闭包 $\overline{\mathbf{H}}$ （子群 $\mathbf{H}$ 的）是子群，先注意 $\overline{s\overline{\mathbf{H}}} \subset \overline{\mathbf{H}}$ 对一切 $s \in \mathbf{H}$ 成立。）

b) 设 $\mathbf{G}$ 是群 $\mathbf{Z}^{(\mathbb{N})}$ ，并设 $e_i$ （ $i \in \mathbb{N}$ ）是 $\mathbf{G}$ 的这样的元素：除第 $i$ 个坐标外所有坐标均为零，而第 $i$ 个坐标为 1。对每个 $n \in \mathbb{N}$ ，设 $\mathbf{V}_n$ 是所有 $z = (z_k) \in \mathbf{G}$ （满足 $z_k = 0$ 对 $k \leqslant n$ ，且 $z_k \geqslant 0$ 对 $k > n$ ）组成的集合。诸 $\mathbf{V}_n$ 构成 $0$ 的邻域基本系（对应于使 $\mathbf{G}$ 成为豪斯多夫仿拓扑群的一个拓扑）。设 H 是 G 的由元素 $e_{0} + e_{n} (n \geqslant 1)$ 生成的子群。试证 H 是离散的但在 G 中不闭，且 $\overline{H}$ 不是 G 的子群。

## 解答

**a)** 对固定 $h\in H$，$h\overline H=\overline{hH}=\overline H$。再固定 $y\in\overline H$，右平移 $x\mapsto xy$ 从 $H$ 把点送到 $\overline H$，由连续性也从 $\overline H$ 把点送到 $\overline H$。故闭包对乘法封闭；取逆连续使它也对取逆封闭。如果 $H$ 正规，任一共轭同胚都保持 $H$，因而保持闭包，得到命题 1。

设 $G$ Hausdorff 且 $H$ 交换。对固定 $h\in H$，两平移 $x\mapsto hx,xh$ 在 $H$ 相等，故在 $\overline H$ 相等。再固定 $x\in\overline H$，同法将 $xy=yx$ 从 $y\in H$ 延到 $y\in\overline H$，得到命题 2。

若 $H$ 在一点局部闭，平移后可设在 $e$ 局部闭。取开邻域 $U$ 使 $U\cap H$ 在 $U$ 中闭，则 $U\cap\overline H=U\cap H$，所以 $H$ 在 $\overline H$ 中有内点。由习题 1 的开子群推论，$H$ 在 $\overline H$ 中闭。它又稠密于该闭包，故 $H=\overline H$，得到命题 4。

**b)** 每个 $V_n$ 含零且 $V_n+V_n\subset V_n$，交换性使共轭条件自动成立，故由 §1 习题 4 得仿拓扑群。$V_n-V_n$ 是前 $n+1$ 个坐标为零的子群，其交为零，故 Hausdorff。令 $\ell(z)=z_0-\sum_{k\ge1}z_k$，则 $H=\ker\ell$，而 $V_0\cap H=\{0\}$，所以 $H$ 离散。对任意 $z$ 和 $n$，$\ell(V_n)=-\mathbb N$，故 $(z+V_n)\cap H\ne\varnothing$ 当且仅当 $\ell(z)\ge0$。因此 $\overline H=\{\ell\ge0\}$，含 $e_0$ 但不含 $-e_0$，所以既大于 $H$，又不是子群。

---
