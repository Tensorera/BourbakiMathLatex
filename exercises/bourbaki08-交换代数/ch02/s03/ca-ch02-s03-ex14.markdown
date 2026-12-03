## 题面

**第 14 题**

设 A 是一个环，它不必交换，且其 Jacobson 根 m 使得 A/m 是一个域；设 M 是一个有限生成自由 A-模。

**(a)** 设 $\mathbf{M}'$ 是另一个有限生成自由 A-模，$u: \mathbf{M} \to \mathbf{M}'$ 是一个同态，使得 $u(\mathbf{M})$ 是 $\mathbf{M}'$ 的一个直因子；数 $\dim(\mathbf{M})$ 称为 $u$ 的秩，记作 $\operatorname{rg}(u)$ 。对这样的同态，$\operatorname{Ker}(u)$ 是 $\mathbf{M}$ 的直因子，且 $\operatorname{rg}(u) = \dim(\mathbf{M}) - \dim(\operatorname{Ker}(u))$ ；为使 $u$ 是单射（相应地满射），必须且只需 $\operatorname{rg}(u) = \dim(\mathbf{M})$ （相应地 $\operatorname{rg}(u) = \dim(\mathbf{M}')$ ）。转置 $^t u$ 使得 $^t u(\mathbf{M}'*)$ 是 $\mathbf{M}^*$ 的直因子，且 $\operatorname{rg}(^t u) = \operatorname{rg}(u)$ 。

**(b)** 设 $n = \dim(\mathbf{M})$ 。$\mathbf{M}$ 的维数为 1（相应地 $n - 1$ ）的直因子称为直线（相应地超平面）。一个异于恒等映射的自同构 $u \in \mathbf{GL}(\mathbf{M})$ 称为一个平延，如果存在超平面 $\mathbf{H}$ 含于 $\mathbf{M}$ ，它的所有元素在 $u$ 下不变；这时 $u(x) = x + a\phi(x)$ ，其中 $\phi$ 是 $\mathbf{M}$ 上的一个线性形式，使得 $\mathbf{H} = \operatorname{Ker}(\phi)$ ，而 $a \in \mathbf{H}$ ；证明其逆。若 $\mathbf{A}$ 交换，证明每个行列式为 1 的自同构 $u \in \mathbf{GL}(\mathbf{M})$ 都是平延之积（注意，在 $u$ 关于 $\mathbf{M}$ 的任意一组基的矩阵中，每一列至少含有 $\mathbf{A}$ 的一个可逆元素，且形如 $I + E_{ij} (i \neq j)$ 的矩阵是一个平延的矩阵）。

**(c)** 给出一个自同构 $u \in \mathbf{GL}(\mathbf{M})$ 的例子，使 $1 - u$ 的核不是 $\mathbf{M}$ 的直因子（取 $\mathbf{A}$ 为局部环 $\mathbf{K}[[\mathbf{X}]]$ ，即域 $\mathbf{K}$ 上一个未定元的形式幂级数环，并取 $\mathbf{M} = \mathbf{A}$ ）。

**(d)** 给出 M 的直因子 N、P（必然是自由的）的例子，使得 $N + P$ 与 $N \cap P$ 都不是 M 的直因子。（取 A = K[X]/(X²)，其中 K 是一个域，M = A²。）

## 解答

---
