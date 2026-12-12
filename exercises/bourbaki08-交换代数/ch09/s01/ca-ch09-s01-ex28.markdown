## 题面

**第 28 题**

设 J 是 $\geqslant 1$ 的整数所成的集合。对每个 $n \in \mathbf{J}$，以 $\mathbf{J}_n$ 表示满足 $d \geqslant 1$ 且整除 $n$ 的整数 d 所成的集合。设 A 是一个环。我们给 $\mathbf{A}^{\mathbf{J}}$ 赋以乘积环结构。我们用下列公式定义映射 $\Phi, f_n, v_n (n \in \mathbf{J})$（$\mathbf{A}^{\mathbf{J}}$ 到其自身的映射）。对 $\boldsymbol{a} = (a_j)_{j \in \mathbf{J}}$，我们令

$$
\Phi (\boldsymbol {a}) = \left(\Phi_ {n} (\boldsymbol {a})\right) _ {n \in \mathbf {J}}, \quad \text { where } \quad \Phi_ {n} (\boldsymbol {a}) = \sum_ {d \in \mathbf {J} _ {n}} d a _ {d} ^ {n / d},
$$

$$
v _ {n} (a) = \left(n a _ {m / n}\right) _ {m \in \mathbf {J}}, f _ {n} (a) = \left(a _ {m n}\right) _ {m \in \mathbf {J}};
$$

我们约定 $a_{m/n} = 0$（若 $m/n \notin \mathbf{J}$）。注意 $\Phi_n$ 只依赖于诸 $a_d$（$d \in \mathbf{J}_n$）。我们有时会把 $\Phi_n((a_d)_{d \in \mathbf{J}_n})$ 写作 $\Phi_n(a)$。

对每个素数 $p$，以 $w_{p}$ 表示 $p$ 进赋值（在 $\mathbf{Q}$ 上）。这些记号将在 § 1 的后续习题中沿用。

**a)** $f_{n}$ 是环 $\mathbf{A}^{\mathbf{J}}$ 的自同态，且 $f_{n} \circ f_{m} = f_{nm}$（对任意的 $n, m$，只要它们属于 $\mathbf{J}$）。

**b)** $v_{n}$ 是 A $^{J}$ 的加法群的自同态，且对 J 中所有的 n, m，有 $v_{n} \circ v_{m} = v_{nm}$。

设 $n, m$ 属于 $\mathbf{J}$，且 $d = \operatorname{pgcd}(m, n)$

**c)** 我们有 $f_{n} \circ v_{m} = d$ 。$v_{m/d} \circ f_{n/d}$。特别地，$f_{n} \circ v_{n} = n$ 。Id，且 $f_{n} \circ v_{m} = v_{m} \circ f_{n}$（当 $d = 1$ 时）。d) 对 $\boldsymbol{a}, \boldsymbol{b}$（$\mathbf{A}^{\mathbf{J}}$ 中所有的元素对），我们有

$$
v _ {n} (\boldsymbol {a}). v _ {m} (\boldsymbol {b}) = d. v _ {n m / d} \left(f _ {m / d} (\boldsymbol {a}). f _ {n / d} (\boldsymbol {b})\right)
$$

$$
\begin{array}{l} ((q) ^ {p / u} f) ^ {p / u} a \cdot (\boldsymbol {v}) ^ {u} a = ((q) ^ {u} f \cdot \boldsymbol {v}) ^ {u} a \frac {p}{u} \\ \frac {n}{d} v _ {n} (f _ {m} (\boldsymbol {b})) = v _ {n} (\mathbf {1}). v _ {n / d} (f _ {m / d} (\boldsymbol {b})). \end{array}
$$

（第二个公式由第一个公式得出，第三个公式则在第二个公式中取 $\boldsymbol{a} = 1$ 得出。）特别地，我们有

$$
v _ {n} (\boldsymbol {a}). v _ {n} (\boldsymbol {b}) = n v _ {n} (\boldsymbol {a}. \boldsymbol {b}),
$$

以及

$$
v _ {n} (\boldsymbol {a}). v _ {m} (\boldsymbol {b}) = v _ {n m} \left(f _ {m} (\boldsymbol {a}). f _ {n} (\boldsymbol {b})\right)
$$

（当 d = 1 时）。

## 解答

记 $r$ 为输出指标，$n,m\ge1$。

**a)** $f_n$ 只是把第 $r$ 坐标取为原第 $rn$ 坐标，故保逐点环运算及单位，且 $f_nf_m=f_{nm}$。

**b)** $v_n$ 在 $n\mid r$ 时输出 $na_{r/n}$，否则为零，故加法性立得。连续作用 $v_nv_m$ 的非零可能指标恰为 $nm\mid r$，其值为 $nm a_{r/(nm)}$，故等于 $v_{nm}$。

**c)** $f_nv_m$ 的第 $r$ 项为 $ma_{rn/m}$，不整除时取零。令 $d=(n,m)$，条件 $m\mid rn$ 等价于 $m/d\mid r$；两边值同为 $ma_{(r/(m/d))(n/d)}$。得所需式及两个特例。

**d)** 两因子共同的可能非零指标是 $\ell=nm/d$ 的倍数。写 $r=\ell s$，积在此处是 $nm\,a_{(m/d)s}b_{(n/d)s}$，与右侧相同。原页中倒印的第二式及其取 $a=1$ 的第三式为
$$
\frac nd\,v_n(a f_m(b))
=v_n(a)\,v_{n/d}(f_{m/d}(b)),\qquad
\frac nd\,v_n(f_m(b))
=v_n(1)\,v_{n/d}(f_{m/d}(b)).
$$
第二式用第一式令另一个移位指标为 $n/d$，再用 $f_d f_{m/d}=f_m$；也可直接比较第 $r$ 项。第三式代入 $a=1$。取 $m=n$ 或 $d=1$，第一式即给题末两式。

---
