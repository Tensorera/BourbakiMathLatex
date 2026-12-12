## 题面

**第 36 题**

设 A 是一个环。设 $n, m$ 属于 $\mathbf{J}$，并令 $d = \operatorname{pgcd}(n, m)$。

**a)** 映射 $\boldsymbol{a} \mapsto \mathbf{F}_{n}(\boldsymbol{a}) = (\mathbf{F}_{n,r}(\boldsymbol{a}))_{r \in \mathbf{J}}$ 是环 U(A) 的自同态，且有 $F_{n} \circ F_{m} = F_{mn}$，$\Phi_{n} \circ F_{m} = \Phi_{nm}$。

**b)** 映射 $\boldsymbol{a} \mapsto \mathbf{V}_{n}(\boldsymbol{a}) = (\mathbf{V}_{n,r}(\boldsymbol{a}))_{r \in \mathbf{J}}$ 是 U(A) 的加法群的自同态，且有 $V_{n} \circ V_{m} = V_{nm}$。此外，$\Phi_{n} \circ V_{q}$ 当 q 不整除 n 时等于 0，当 q 整除 n 时等于 $q\Phi_{n/q}$。

**c)** 我们有 $F_{n} \circ V_{m} = d \times V_{m/d} \circ F_{n/d}$；换言之，$\mathbf{F}_{n}(\mathbf{V}_{m}(\boldsymbol{a}))$（$\boldsymbol{a} \in \mathrm{U}(A)$）是 U(A) 中 d 个都等于 $\mathbf{V}_{m/d}(\mathbf{F}_{n/d}(\boldsymbol{a}))$ 的项之和。特别地，我们有 $\mathbf{F}_{n}(\mathbf{V}_{n}(\boldsymbol{a})) = n \times \boldsymbol{a}$，且当 d = 1 时 $F_{n} \circ V_{m} = V_{m} \circ F_{n}$。

**d)** 对 U(A) 中任意的 $a, b$，我们有

$$
\begin{array}{r l} \mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {m} (\boldsymbol {b}) & = d \times \mathbf {V} _ {n m / d} (\mathbf {F} _ {m / d} (\boldsymbol {a}) \times \mathbf {F} _ {n / d} (\boldsymbol {b})) \\ \frac {n}{d} \times \mathbf {V} _ {n} (\boldsymbol {a} \times \mathbf {F} _ {m} (\boldsymbol {b})) & = \mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {n / d} (\mathbf {F} _ {m / d} (\boldsymbol {b})) \\ \frac {n}{d} \times \mathbf {V} _ {n} (\mathbf {F} _ {m} (\boldsymbol {b})) & = \mathbf {V} _ {n} (\mathbf {1}) \times \mathbf {V} _ {n / d} (\mathbf {F} _ {m / d} (\boldsymbol {b}))  . \end{array}
$$

特别地，我们有

$$
\mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {n} (\boldsymbol {b}) = n \times \mathbf {V} _ {n} (\boldsymbol {a} \times \boldsymbol {b}),
$$

以及

$$
\mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {m} (\boldsymbol {b}) = \mathbf {V} _ {n m} (\mathbf {F} _ {m} (\boldsymbol {a}) \times \mathbf {F} _ {n} (\boldsymbol {b}))
$$

当 $d=1$ 时成立（化归到 $\mathbf{A}=\mathbf{Z}[\mathbf{X},\mathbf{Y}],\mathbf{a}=\mathbf{X},\mathbf{b}=\mathbf{Y}$ 的情形，并利用 A, 第 51 页，习题 33, d) 与 A, 第 50 页，习题 28。）

## 解答

在无整数挠的整系数泛多项式环里考察各项。习题 34 给 $\Phi F_n=f_n\Phi$ 与 $\Phi V_n=v_n\Phi$，且 $\Phi$ 为环同态及单射。

**a)、b)** 由于 $f_n$ 保环运算，$v_n$ 保加法，因单射可传回这些结论。又 $f_nf_m=f_{nm}$、$v_nv_m=v_{nm}$，故相应复合式成立。按第 $n$ 项读取鬼向量便得 $\Phi_nF_m=\Phi_{nm}$，而 $\Phi_nV_q$ 在 $q\mid n$ 时为 $q\Phi_{n/q}$，其余为零。

**c)** 习题 28(c) 在鬼层的逐坐标等式正是所需等式的鬼像，因为内部整数倍映为逐点整数倍，故可传回；所列特例代入 $d=n$ 或 $d=1$。

**d)** 同样，三式及两个特例的鬼像分别是习题 28(d) 的各式。于是全都由单射成立。上述等式都是泛整多项式恒等式，最后特化到任意 $A$ 即得。

---
