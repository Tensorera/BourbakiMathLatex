## 题面

设 X 是一个完全正则空间。若 $U_{0}$ 表示 X 上的万有一致结构（习题 5），则 $U_{0}^{*}$ （习题 6）是 X 上使所有 X 到 [0, 1] 中的连续映射都一致连续的最粗一致结构。设 $\beta X$ 表示关于一致结构 $U_{0}^{*}$ 完备化 X 所得的紧空间。$\beta X$ 称为 X 的斯通–切赫紧化。

a) 证明 X 到紧空间 K 中的每个连续映射都可以扩张为 $\beta X$ 到 K 中的连续映射（参看《集合论》，第 IV 章，§ 3）。

b) 设 $f$ 是 $\mathbf{X}$ 到一个稠密子集 $\mathbf{X}'$ （紧空间 $\mathbf{K}$ 的）上的同胚，$\overline{f}$ 是连续映射 $\beta \mathbf{X} \to \mathbf{K}$ （它扩张 $f$ ）。证明 $\overline{f}(\beta \mathbf{X} - \mathbf{X}) = \mathbf{K} - \mathbf{X}'$ 。[假设存在一点 $a \in \beta \mathbf{X} - \mathbf{X}$ 使 $\overline{f}(a) = f(b)$ ，其中 $b \in \mathbf{X}$ ；考察连续映射 $g: \beta \mathbf{X} \to [0, 1]$ ，它满足 $g(a) = 1$ 与 $g(b) = 0$ ，并令 $P$ 表示所有 $x \in \beta X$ （满足 $g(x) \geqslant 1/2$ ）所成的集。存在连续映射 $h: K \to [0, 1]$ ，使 $h(f(b)) = 0$ 且 $h(f(x)) = 1$ 对所有 $x \in P$ 成立；证明关系 $h(f(a)) = 0$ 与 $a$ 属于 $P$ 在 $\beta X$ 中的闭包这一事实相矛盾。]

## 解答

**a)** 由习题 5，$f:X\to K$ 关于 $\mathcal U_0$ 一致连续，再由习题 6，它关于 $\mathcal U_0^*$ 一致连续。$K$ 完备，故 $f$ 唯一延拓到 $\mathcal U_0^*$ 的完备化 $\beta X$。

**b)** $\bar f$ 的像紧并包含稠密集 $X'$，所以是满射。若 $a\in\beta X$ 且 $\bar f(a)=f(b)$（$b\in X$），取 $X$ 中收敛于 $a$ 的网 $x_i$。则 $f(x_i)\to f(b)$，因其极限在子空间 $X'$ 中且 $f:X\to X'$ 是同胚，有 $x_i\to b$ 在 $X$ 中成立，故也在 $\beta X$ 中成立。Hausdorff 性给出 $a=b$。所以 $\bar f^{-1}(X')=X$，结合满性便得到所求余集等式。

---
