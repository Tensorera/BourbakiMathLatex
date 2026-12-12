## 题面

**第 42 题**

设 A 是一个环，T 是未定元。我们以 $\Lambda(A)$（或 $\Lambda_{T}(A)$）表示 $1 + TA[[T]]$，即系数在 A 中且常数项等于 1 的形式幂级数所成的集合；它是 $A[[T]]$ 的乘法群的一个子群。我们定义

$$
\mathrm{L}: \Lambda (\mathrm{A}) \rightarrow \mathrm{A} ^ {\mathbf {J}}, \quad \mathrm{L} (f) = \left(\mathrm{L} _ {n} (f)\right) _ {n \in \mathbf {J}},
$$

为

$$
- \mathrm{T} \frac {d f}{d \mathrm{T}} / f = \sum_ {n \in \mathbf {J}} \mathrm{L} _ {n} (f) (- \mathrm{T}) ^ {n}.
$$

**a)** 证明对任意的 f, g ∈ Λ(A)，有 L(fg) = L(f) + L(g)。

**b)** 若 A 是一个 Q -代数，则 L 是双射，其逆 ε 由下式给出

$$
\varepsilon (\boldsymbol {a}) = \exp (- \sum_ {n \in \mathbf {J}} \frac {a _ {n}}{n} (- \mathrm{T}) ^ {n})
$$

（对 $a \in A^{J}$）。

## 解答

**a)** 形式乘积法则给 $(fg)'/(fg)=f'/f+g'/g$，因为 $f,g$ 常数项为 $1$，都可逆。乘 $-T$ 后按 $(-T)^n$ 比较系数，得加法性。

**b)** 在 $\mathbf Q$-代数中形式对数和指数互逆于 $1+TA[[T]]$ 与 $TA[[T]]$，且 $f'/f=(\log f)'$。若 $L(f)=a$，对 $\log f$ 逐项用 $-T(d/dT)$，其系数必须是 $-a_n/n$，常数项为零。故唯一解是 $\log f=-\sum_n(a_n/n)(-T)^n$。取指数正给所示逆。

---
