## 题面

设 B 是把 R 看作域 Q 上的向量空间时的一个基（``Hamel 基''）。B 是不可数的（§ 2，习题 2）。设 φ 是 B 的一个子集 C ≠ B 到集合 B 上的一个双射。如下定义 R 到 R 中的一个映射 f：若 $x = \sum_{\xi \in B} \lambda(\xi) \xi$ ，其中 $\lambda(\xi) \in \mathbf{Q}$ 且 $\lambda(\xi) = 0$ 对除有限个元素 $\xi \in B$ 外的一切元素成立，则 $f(x) = \sum_{\xi \in C} \lambda(\xi) \varphi(\xi)$ 。试证：$f(x + y) = f(x) + f(y)$ ，但对每个 $z \in R$ ， $f(z)$ 是 R 的一个稠密子集，由此推出 f 在 R 的任何区间上既不上有界也不下有界。

## 解答

Hamel 基坐标的加法按坐标进行，故 $f$ 是 $\mathbf Q$-线性的。每个 $b\in B$ 都是 $f(\varphi^{-1}(b))$，所以 $f$ 满射。题面所说的稠密集是纤维 $f^{-1}(z)$。任选 $\xi\in B\setminus C$，则 $\mathbf Q\xi\subseteq\ker f$，而 $\xi\ne0$，故该子群稠密。每个纤维都是 $\ker f$ 的一个陪集，因而也稠密。于是每个非退化区间上 $f$ 都取所有实数值。

---
