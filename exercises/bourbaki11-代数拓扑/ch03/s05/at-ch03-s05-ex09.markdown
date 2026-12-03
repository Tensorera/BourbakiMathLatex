## 题面

我们沿用习题 6 的记号。对每个整数 $n \in \mathbf{N}^*$，令 $c_n: \mathbf{I} \to \mathrm{C}_n$ 为原点处由 $t \mapsto \frac{1}{2n}(1 - \cos(2\pi t), \sin(2\pi t))$ 定义的圈。

**a)** 对任意序列 $\alpha \in \{0,1\}^{\mathbf{N}^*}$，令 $c_\alpha$ 为如下定义的映射：$c_\alpha(0) = 0$，并且 $c_\alpha(t) = \alpha_n c_n (2^n t - 1)$，其中 n 是满足 $n \geqslant 1$ 的整数，且 $t \in \mathbf{I}$ 满足 $2^{-n} \leqslant t \leqslant 2^{1-n}$。证明这是原点处的一个圈。证明映射 $\alpha \mapsto [c_\alpha]$ 从 $\{0,1\}^{\mathbf{N}^*}$ 到 $\pi_1(\mathrm{P},0)$ 是单射。

**b)** 对每个整数 $n \geqslant 1$，令 $q_{n}$ 为从 P 到 $C_{n}$ 的映射：有 $q_{n}(x) = x$（$x \in C_{n}$），否则 $q_{n}(x) = 0$；它是连续的。证明群同态 $\psi: \pi_{1}(\mathrm{P}, 0) \to \prod_{n \geqslant 1} \pi_{1}(\mathrm{C}_{n}, 0)$，由 $\psi(\gamma) = ((q_{n})_{*}(\gamma))_{n}$ 给出，具有一个截面。

## 解答

---
