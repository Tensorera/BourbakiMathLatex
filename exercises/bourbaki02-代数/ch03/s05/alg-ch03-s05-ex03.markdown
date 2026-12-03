## 题面

设 M 是有限生成的投射 A-模。对 M 的每个自同态 u，用 $\tilde{u}$ 表示与之对应的张量 $\theta_{\mathbf{M}}^{-1}(u) \in \mathbf{M}^{*} \otimes_{\mathbf{A}} \mathbf{M}$ 。

(a) 对每个元素 $x \in \mathbf{M}$ ，证明 $u(x) = c_2^1(x \otimes \tilde{u})$ ，其中 $x \otimes \tilde{u}$ 属于 $\mathbf{M} \otimes \mathbf{M}^* \otimes \mathbf{M} = \mathsf{T}_{\langle 2\rangle}^{(1,3)}(\mathbf{M})$ 。

(b) 设 $u, v$ 是 $M$ 的两个自同态且 $w = u \circ v$ ；证明 $\tilde{w} = c_3^2(\tilde{v} \otimes \tilde{u})$ ，其中 $\tilde{v} \otimes \tilde{u}$ 属于 $T_{(1,3)}^{(2,4)}(M)$ 。

(c) 对每个自同构 $s$ （作用于 $\mathbf{M}$）与每个张量 $z \in \mathbf{T}_{\mathbf{J}}^{\mathbf{I}}(\mathbf{M})$ ，张量 $s, z \in \mathbf{T}_{\mathbf{J}}^{\mathbf{I}}(\mathbf{M})$ 由如下条件定义：若 $z = \bigotimes_{k \in \mathbf{I} \cup \mathbf{J}} z_k$ ，其中 $z_k \in \mathbf{M}$ （若 $k \in \mathbf{I}$）而 $z_k \in \mathbf{M}^*$ （若 $k \in \mathbf{J}$），则 $s, z = \bigotimes_{k \in \mathbf{I} \cup \mathbf{J}} z_k'$ ，其中 $z_k' = s(z_k)$ （若 $k \in \mathbf{I}$），$z_{k}^{\prime}=^{t}s^{-1}(z_{k})$ （若 $k\in J$）。证明群 $\mathbf{GL}(\mathbf{M})$ 以法则 $(s,z)\mapsto s.z$ 作用于 A-模 $T_{J}^{I}(M)$ 上，诸映射 $z\mapsto s.z$ 是该 A-模的自同构。此外，对每对有序指标 $i\in I$ , $j\in J$ ,

$$
c _ {j} ^ {i} (s. z) = s. c _ {j} ^ {i} (z).
$$

若 M 是投射的且有限生成的，则在习题 2 的记号下证明 $s. \tilde{u} = (s \circ u \circ s^{-1})^{\sim}$ 。

## 解答

写 $\tilde u=\sum_i f_i\otimes a_i$、$\tilde v=\sum_j g_j\otimes b_j$。对应的映射分别为 $x\mapsto\sum_i f_i(x)a_i$ 和 $x\mapsto\sum_j g_j(x)b_j$。

**(a)** 缩并 $x\otimes f_i$ 就是取 $f_i(x)$，再乘 $a_i$，求和给出 $u(x)$。

**(b)** 第 2 个因子 $b_j$ 与第 3 个因子 $f_i$ 缩并，得到 $\sum_{i,j}g_j\otimes f_i(b_j)a_i$，其对应映射恰为 $u\circ v$。

**(c)** 每个正变因子用 $s$，每个对偶因子用 $f\mapsto f\circ s^{-1}$，由张量积的泛性质诱导 $A$-线性自同构，其逆由 $s^{-1}$ 给出。两者对群乘积均按作用顺序复合，所以构成左作用。缩并用求值，且 $(f\circ s^{-1})(s(x))=f(x)$，故对每一对指标都和作用交换。最后 $s\cdot\tilde u=\sum_i(f_i\circ s^{-1})\otimes s(a_i)$ 对应 $x\mapsto s(u(s^{-1}(x)))$，即所要求的共轭。

---
