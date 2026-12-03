## 题面

**第 38 题**

设 $p$ 是素数，A 是环，$\pmb{a} \in \mathrm{U}(\mathbf{A})$。

**a)** 我们有 $\mathbf{F}_p(\boldsymbol{a}) \equiv \boldsymbol{a}^p$ mod. $p\mathbf{A}^\mathbf{J}$；换言之，我们有 $\mathbf{F}_{p,n}(\boldsymbol{a}) \equiv a_n^p$ mod. $p\mathbf{A}$（对每个 $n \in \mathbf{J}$）。b) 我们有 $\mathbf{F}_p(\boldsymbol{a}) \equiv \boldsymbol{a}^{*p}$ mod. $p \times \mathrm{U(A)}$，其中 $\boldsymbol{a}^{*p}$ 表示 $\mathrm{U(A)}$ 中 $p$ 个都等于 $\boldsymbol{a}$ 的项之积，而 $p \times \mathrm{U(A)}$ 表示 $\mathrm{U(A)}$ 中由 $p \times 1_{\mathrm{U(A)}}$（$\mathrm{U(A)}$ 中 $p$ 个都等于 $1_{\mathrm{U(A)}}$ 的项之和）生成的理想。（只需处理 $\mathrm{A} = \mathbf{Z}[\mathbf{X}]$ 且 $\boldsymbol{a} = \mathbf{X}$ 的情形。这时 A 在 Z 上无挠，且 $\Phi: \mathrm{U(A)} \to \mathbf{A}^\mathbf{J}$ 是单射。对于 a)，由（第 51 页，习题 30, b)），只需证明：对每个 $n \in \mathbf{J}$，$\Phi_n(\mathbf{F}_p(\mathbf{X})) = \Phi_{pn}(\mathbf{X})$ 同余于 $\Phi_n(\mathbf{X}^p)$（模 $p^{w_p(pn)}\mathrm{A}$），而这可由第 51 页习题 29 得出。对于 b)，只需证明 $\Phi(\mathbf{F}_p(\mathbf{X})) = f_p(\Phi(\mathbf{X}))$ 同余于 $\Phi(\mathbf{X}^{*p}) = \Phi(\mathbf{X})^p$（模 $p.\Phi(\mathrm{U(A)})$）。但存在元素 $\boldsymbol{u} \in \mathbf{A}^\mathbf{J}$，使得

$$
f _ {p} (\Phi (\mathbf {X})) - \Phi (\mathbf {X}) ^ {p} = \left(\Phi_ {n p} (\mathbf {X}) - \Phi_ {n} (\mathbf {X}) ^ {p}\right) _ {n \in \mathbf {J}} = p. u \quad (p.~51, \text { exerc. } 2 9)
$$

而余下只需证明 $u \in \Phi(\mathrm{U}(\mathrm{A}))$。对每个素数 $q$，设 $\sigma_q$ 是环 $\mathrm{A} = \mathbf{Z}[\mathbf{X}]$ 的自同态，满足 $\sigma_q(\mathrm{X}_n) = \mathrm{X}_n^q$（对每个 $n \in \mathbf{J}$）。由第 51 页习题 32，只需证明：对每个素数 $q$ 与所有 $n \in \mathbf{J}$，有 $u_{qn} \equiv \sigma_q(u_n)$ mod. $q^{w_q(qn)}\mathrm{A}$，这等价于证明下列同余式

$$
\Phi_ {p q n} (\mathbf {X}) - \Phi_ {q n} (\mathbf {X}) ^ {p} \equiv \sigma_ {q} \left(\Phi_ {p n} (\mathbf {X}) - \Phi_ {n} (\mathbf {X}) ^ {p}\right) \bmod . p q ^ {w _ {q} (q n)} \mathrm{A}.\tag{1}
$$

现在右端等于 $\Phi_{pn}(\mathbf{X}^{q}) - \Phi_{n}(\mathbf{X}^{q})^{p}$。由第 51 页习题 29，我们有

**(2)**

$$
\Phi_ {p q n} (\mathbf {X}) \equiv \Phi_ {p n} (\mathbf {X} ^ {q}) \bmod . q ^ {w _ {q} (p q n)} \mathrm{A}\text{ 且}
$$

$$
\Phi_ {q n} (\mathbf {X}) \equiv \Phi_ {n} (\mathbf {X} ^ {q}) \bmod q ^ {w _ {q} (q n)} \mathbf {A}.\tag{3}
$$

(1) 的右端与左端都模 pA 同余于零（第 51 页，习题 29），故当 $q \neq p$ 时 (1) 由 (2) 与 (3) 得出。设 $q = p$，则由 (3) 与引理 1，我们有

$$
\Phi_ {p n} (\mathbf {X}) ^ {p} \equiv \Phi_ {n} (\mathbf {X} ^ {p}) ^ {p} \bmod . p ^ {w _ {p} (p n) + 1} \mathrm{A},\tag{4}
$$

而 (1) 由 (2) 与 (4) 得出。

## 解答

---
