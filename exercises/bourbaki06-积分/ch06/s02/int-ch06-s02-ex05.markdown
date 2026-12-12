## 题面

设 F 是半自反局部凸空间，m 是 T 上取值于 F 的测度。试证：对每个关于 m 局部可积的数值函数 g，映射 $f \mapsto \int fg dm$（$\mathcal{K}(T)$ 到 F 中的映射）是 T 上的测度，记作 $g \cdot m$；为使数值函数 h 关于 $g \cdot m$ 本质可积，必要且充分的是 gh 关于 m 本质可积，此时有 $\int h d(g \cdot m) = \int hg dm$。

## 解答

由命题 3 推论 2，$M(\varphi)=\int\varphi g\,dm$ 对 $\varphi\in\mathcal K(T)$ 取值于 $F$。固定紧 $K$，当 $\|\varphi\|_\infty\le1$ 且支集在 $K$，每个 $z'$ 的坐标由 $\int_K |g|\,d|z'\circ m|$ 控制，故这些向量弱有界，亦有界。由向量测度的有界性判据，$M$ 为向量测度。其每个标量测度满足 $z'\circ M=g\cdot(z'\circ m)$，故 $|z'\circ M|=|g|\cdot |z'\circ m|$。在 $\{g\ne0\}$ 上这给出 $h$ 的可测性与 $gh$ 的可测性等价，而 $\{g=0\}$ 对前一个测度为零，且后一个函数为零。密度乘积积分公式给出所求本质可积性及逐标量的积分等式，故也是向量等式。

---
