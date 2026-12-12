## 题面

**第 48 题**

设 A 是一个预 λ -环。用 Ψ 表示复合映射 A $\xrightarrow{\lambda} \Lambda(A) \xrightarrow{L} A^{J}$，使得 $\Psi(a) = (\psi_{n}(a))_{n \in J}$，其中

$$
- \mathrm{T} \frac {d}{d \mathrm{T}} \lambda (a) / \lambda (a) = \sum_ {n \in \mathrm{J}} \psi_ {n} (a) (- \mathrm{T}) ^ {n}.
$$

更明确地，

$$
- n \lambda_ {n} (a) = (- 1) ^ {n} \psi_ {n} (a) + (- 1) ^ {n - 1} \psi_ {n - 1} (a). \lambda_ {1} (a) + \dots + (- \psi_ {1} (a)). \lambda_ {n - 1} (a)
$$

对所有 $n \in J$。特别地，

$$
\begin{array}{l} \psi_ {1} (a) = \lambda_ {1} (a) = a \\ \psi_ {2} (a) = \lambda_ {1} (a) ^ {2} - 2 \lambda_ {2} (a) \\ \psi_ {3} (a) = \lambda_ {1} (a) ^ {3} - 3 \lambda_ {1} (a) \lambda_ {2} (a) + 3 \lambda_ {3} (a). \end{array}
$$

映射 $\psi_{n}:A\to A$ 称为 Adams 运算。

当 (A, $\lambda$) = ( $\Lambda(B)$, $\lambda^{B}$)（其中 B 是一个环）时，我们也用 $\Psi^{B}$ 表示 $\Psi$。

**a)** 设 B 是一个环。证明对每个 $n \in J$，有

$$
\psi_ {n} ^ {\mathbf {B}} = \mathrm{F} _ {n}: \Lambda (\mathbf {B}) \rightarrow \Lambda (\mathbf {B}).
$$

（利用交换图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_4bd4d5b0.jpg)

其中所有水平映射都是双射。）

**b)** 设 A 是一个预 λ -环。对每个 $n \in \mathbf{J}$，$\psi_n$ 是 A 的加法群的一个自同态，且 $\psi_1 = \mathrm{Id}_A$。若 A 是 λ -环，则 $\psi_n$ 是环 A 的自同态，且有 $\psi_n \circ \psi_m = \psi_{nm}$（对 J 中任意 $n$、$m$）。此外，对每个素数 $p$，我们有 $\psi_p(a) \equiv a^p$ mod. $p\mathbf{A}$（对所有 $a \in \mathbf{A}$）。（利用 $\lambda: \mathbf{A} \to \Lambda(\mathbf{A})$ 的单射性以及 $\psi_n^{\mathbf{A}} = \mathbf{F}_n$ 的类似性质。）

**c)** 设 A 是一个加法群为 Z -无挠的预 λ -环。为使 A 是一个 λ -环，必要且充分的是下列条件对满足 $n \geqslant 2$ 与 $m \geqslant 2$ 的所有整数成立：

**(i)** $\psi_n(1) = 1$ ;

**(ii)** $\psi_{n}(ab) = \psi_{n}(a)\psi_{n}(b)$（对 A 中任意 $a,b$）；

**(iii)** $\psi_{n}\circ \psi_{m} = \psi_{nm}$

由于 L : Λ(A) → A $^{J}$ 是单射环同态，Ψ = L ∘ λ 是环同态当且仅当 λ 是环同态。对下图作同样的推理。

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_ba507c2f.jpg)

我们推出

$\Lambda (\lambda)\circ \lambda = \lambda^{\mathbf{A}}\circ \lambda$（λ 是 λ -态射）

$\Leftrightarrow \lambda^{\mathbf{J}}\circ \Psi = \Psi^{\mathbf{A}}\circ \lambda \Leftrightarrow \lambda \circ \psi_{n} = \psi_{n}^{\mathbf{A}}\circ \lambda$（对每个 $n$）

$\Leftrightarrow \mathrm{L} \circ \lambda \circ \psi_n = \mathrm{L} \circ \psi_n^{\mathrm{A}} \circ \lambda$（对每个 $n$）。

现在 $\mathrm{L}\circ \lambda = \Psi$ 且 $\mathbf{L}\circ \psi_n^{\mathbf{A}} = \mathbf{L}\circ \mathbf{F}_n = f_n\circ \mathbf{L}.$ 因此，

$\Lambda (\lambda)\circ \lambda = \lambda^{\mathrm{A}}\circ \lambda \Leftrightarrow \Psi \circ \psi_{n} = f_{n}\circ \Psi$（对每个 $n$）

$\Leftrightarrow \psi_{m} \circ \psi_{n} = \psi_{nm}$（对任意 $m$ 与 $n$）。

**d)** 设 A 是一个 λ -环。设 $a \in \mathbf{A}$ 是 λ -秩 $\leqslant 1$ 的元素（即 $\lambda(a) = 1 + a\mathbf{T}$）。则有 $\psi_n(a) = a^n$（对所有 $n \in \mathbf{J}$）。若 P 是 A 的一个由 λ -秩 $\leqslant 1$ 的元素组成的乘法子集，且 $a_1, \ldots, a_r$ 属于 P，则我们有 $\psi_n(a_1 + \cdots + a_r) = a_1^n + \cdots + a_r^n$。

在多项式代数 $\mathbf{Z}[(\mathbf{X}_{i})_{i\in I}]$ 中，用 $(s_{n})$ 表示初等对称多项式 $\sum_{n\geq0}s_{n}\mathbf{T}^{n}=\prod_{i}(1+\mathbf{X}_{i}\mathbf{T})$，以及

$$
\mathrm{v} _ {n} (s _ {1}, \dots , s _ {n}) = \sum_ {i} \mathrm{X} _ {i} ^ {n}
$$

第 n 个 Newton 多项式。证明对任意 $a \in A$，有

$$
\psi_ {n} (a) = v _ {n} \left(\lambda_ {1} (a), \dots , \lambda_ {n} (a)\right).
$$

（首先当 $a$ 是上述形如 $a_{1} + \cdots + a_{r}$ 的元素时验证此关系。由此过渡到 $a = 1 + \sum_{h \geqslant 1} s_{h} \mathrm{T}^{h} \in \Lambda(\mathbf{Z}[(\mathrm{X}_{i})_{i \in I}])$ 的情形。然后，把 A 嵌入 $\lambda$ -环 $\Lambda(\mathbf{A})$，并利用同态 $\mathbf{Z}[(s_{h})_{h=1,\ldots,n}] \to \mathbf{A}$——它把 $s_{h}$ 映为 $\lambda_{h}(a)$——推出一般情形。）

## 解答

**a)** 由 $\lambda^B$ 的定义，先用 $E_B^{-1}$ 把输入送到 $U(B)$，再用 $\mu^B$ 并施两层 $E$。外层的对数导数 $L$ 在 $E$ 下等于外层鬼映射。其第 $n$ 分量由习题 41 正是 $F_n:U(B)\to U(B)$，内层再用 $E_B$ 便是习题 47 所定义的 $F_n$，得所求。

**b)** $L$ 把普通乘积变为逐分量和，故 $\psi_n$ 可加；一次系数是 $a$。若 $A$ 为 $\lambda$-环，$\lambda:A\to\Lambda(A)$ 为保单位的单射环同态，且 $\Lambda(\lambda)\lambda=\lambda^A\lambda$。用外层 $L_n$ 得 $\lambda\psi_n=F_n\lambda$，所以 $\psi_n$ 保环运算，并由 $F_nF_m=F_{nm}$ 及单射得所需复合。模 $p$ 的式也可直接由 $L=\Phi E^{-1}$ 与习题 29 的 $n=1$ 同余得到：$\psi_p(a)\equiv\psi_1(a)^p=a^p$。

**c)** 必要性已证。反之，$A$ 无整数挠，所以 $L$ 单射（零对数导数强制所有正次系数为零）。$(i),(ii)$ 连同已知加法性和 $\psi_1=\operatorname{Id}$ 说明 $\Psi$ 是环同态。因 $L$ 为单射环同态，$\lambda$ 就保环运算。$\Lambda(A)$ 也无加法整数挠（经 $L$ 嵌入 $A^J$），故外层同样可用 $L$ 检验等式。把 $\Lambda(\lambda)\lambda=\lambda^A\lambda$ 分别作外层和内层的 $L$，其在 $(n,m)$ 上恰为 $\psi_m\psi_n=\psi_{nm}$，其中用 $LF_n=f_nL$。由 (iii) 及单位指标情形，所有等式成立；两次单射传回，故 $A$ 是 $\lambda$-环。

**d)** 若 $\lambda(a)=1+aT$，对数导数的第 $n$ 鬼分量是 $a^n$；加法性给有限和的说法。从题首的系数关系逐次解出 $\psi_n$，其首项系数是 $(-1)^n$，所以每一项是前 $n$ 个 $\lambda_i$ 的唯一整多项式。在 $\prod_i(1+X_iT)$ 上用对数导数，该整多项式等于幂和，按 Newton 公式和初等对称式代数独立性，它恰为 $v_n$。对任意 $a$ 代入 $\lambda_i(a)$ 即得结论。

---
