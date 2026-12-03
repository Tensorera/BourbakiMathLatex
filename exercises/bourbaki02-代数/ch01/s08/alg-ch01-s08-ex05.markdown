## 题面

设 $\mathbf{M}$ 为一个幺半群，$\mathbf{Z}^{(\mathbf{M})}$ 为以 $\mathbf{M}$ 为基的自由交换群，$u\colon \mathbf{M}\to \mathbf{Z}^{(\mathbf{M})}$ 为典范映射。

(a) 证明在 $\mathbf{Z}^{(\mathbf{M})}$ 上存在唯一的乘法，使得 $\mathbf{Z}^{(\mathbf{M})}$ 是一个环，且 $u$ 是幺半群 $\mathbf{M}$ 到环 $\mathbf{Z}^{(\mathbf{M})}$ 的乘法幺半群中的幺半群态射。

(b) 设 A 为一个环，$v: \mathbf{M} \to \mathbf{A}$ 为幺半群 M 到 A 的乘法幺半群中的幺半群态射。存在唯一的环态射 $f: \mathbf{Z}^{(\mathbf{M})} \to \mathbf{A}$ ，使得

$$
f \circ u = v.
$$

## 解答

**(a)** 记 $[m]=u(m)$。由分配律，若所求乘法存在，它必满足
$$
\left(\sum_m a_m[m]\right)\left(\sum_n b_n[n]\right)
=\sum_{m,n} a_m b_n[mn].
$$
反向，这个公式给出有限和，确实定义双分配的乘法。三元乘积的两种括号展开后逐项由 $(mn)p=m(np)$ 相等，故乘法结合，单位元是 $[1_M]$。基元的乘积满足 $[m][n]=[mn]$，所以 $u$ 是幺半群态射。唯一性亦由该公式得出。

**(b)** 自由交换群的泛性质给出唯一加法同态 $f(\sum a_m[m])=\sum a_m v(m)$。因为 $v(mn)=v(m)v(n)$，上面的公式及 $A$ 的分配律说明 $f$ 保持乘法，且 $f([1_M])=1_A$。故它是所求且唯一的环态射。

---
