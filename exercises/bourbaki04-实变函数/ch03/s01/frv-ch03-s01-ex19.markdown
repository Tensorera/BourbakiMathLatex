## 题面

¶ 我们知道（A, IX, §10, exerc. 2），在复平面 $\mathbf{C}^2$ 中，定向直线的角所成的群 A 同构于正交群 $\mathbf{O}_2(\mathbf{C})$ ，其中的典范同构把角 $\theta$ 对应于转角为 $\theta$ 的旋转；通过这个同构，把 $\mathbf{O}_2(\mathbf{C})$ （被视为矩阵空间 $\mathbf{M}_2(\mathbf{C})$ （ $\mathbf{C}$ 上 2 阶矩阵所成的空间）的子空间）的拓扑转移到群 A 上，从而使 A 成为一个局部紧拓扑群；

此外，映射 $\theta \mapsto \cos \theta + i\sin \theta$ 是拓扑群 A 到乘法群 $\mathbf{C}^*$ （由 $\neq 0$ 的复数组成）上的同构，其逆同构由公式 $\cos \theta = \frac{1}{2}(z + 1 / z)$ ，$\sin \theta = \frac{1}{2i} (z - 1 / z)$ 定义。由这些关系式推出：加法群 C 到 A 上的每个连续同态 $z \mapsto \varphi(z)$ ，只要复函数 $\cos \varphi(z)$ ，$\sin \varphi(z)$ ) 在 C 上可导，就由关系式 $\cos \varphi(z) = \cos az$ ，$\sin \varphi(z) = \sin az$ 定义（ $a$ 为复数）。

## 解答

角对应的旋转是行列式为 $1$ 的正交变换，因此相应的群是 $\mathrm{SO}_2(\mathbb C)$。若 $\mathrm{O}_2(\mathbb C)$ 表示所有复正交矩阵，题面该记号需加上行列式限制。旋转矩阵写为
$$
\begin{pmatrix} c&-s\\s&c\end{pmatrix},\qquad c^2+s^2=1.
$$
矩阵乘法对应 $c+is$ 的乘法。因为 $(c+is)(c-is)=1$，题给关于 $z$ 的公式求得唯一的 $c,s$，且正、逆映射都连续。这也给出局部紧性。

令 $F(z)=\cos\varphi(z)+i\sin\varphi(z)$。它是取值于 $\mathbb C^*$ 的全纯函数，且 $F(z+h)=F(z)F(h)$、$F(0)=1$。对 $h$ 在零处求导，得 $F'(z)=F'(0)F(z)$。于是 $e^{-F'(0)z}F(z)$ 的导数为零，且在零点等于 $1$，故 $F(z)=e^{F'(0)z}$。取 $a=F'(0)/i$，代回逆同构公式便得 $\cos\varphi(z)=\cos(az)$、$\sin\varphi(z)=\sin(az)$。

---
