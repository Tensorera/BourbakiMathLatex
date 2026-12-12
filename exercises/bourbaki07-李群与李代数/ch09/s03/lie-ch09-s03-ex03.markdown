## 题面

**第 3 题**

**a)** 证明实李群 $\mathbf{U}(n, \mathbf{H})$ 的李代数是由诸如 $x \in \mathrm{M}_n(\mathbf{H})$ 且满足 $^t\bar{x} = -x$ 的矩阵组成的集合，括号为 $[x, y] = xy - yx$。把它记作 $\mathfrak{u}(n, \mathbf{H})$。

**b)** 把 $\mathbf{C}$ 与子域 $\mathbf{R}(i)$ 等同起来（它是 $\mathbf{H}$ 的一个子域），并把 $\mathbf{C}^{2n}$ 与 $\mathbf{H}^n$ 借助同构 $(z_1, \ldots, z_{2n}) \mapsto (z_1 + jz_{n+1}, \ldots, z_n + jz_{2n})$ 等同起来。证明等式 $\mathbf{U}(n, \mathbf{H}) = \mathbf{U}(2n, \mathbf{C}) \cap \mathbf{Sp}(2n, \mathbf{C})$。

**c)** 由 $b)$ 推出，每个 $\mathbf{C}_n$ 型的紧单（实）李代数都同构于 $\mathfrak{u}(n, \mathbf{H})$。

## 解答

a) 对 \(A^\dagger A=I\) 在 \(I\) 处求导，得 \(X^\dagger+X=0\)。反之任何满足此式的 \(X\) 都有 \(\exp(tX)^\dagger\exp(tX)=I\)，所以所得恰是 Lie 代数。矩阵 Lie 括号为交换子。

b) 记 \(x=z+jw\)。把 \(\mathbb H^n\) 当右复向量空间，右乘 \(j\) 在这些坐标为反线性算子 \(J(z,w)=(-\bar w,\bar z)\)。四元数线性等价于复线性且与 \(J\) 交换。复标准埃尔米特型记作 \(h\)（第一变元反线性）；四元数酉条件等价于保 \(h\) 且与 \(J\) 交换，因为四元数型由 \(h\) 以及其与 \(J\) 的配对共同决定。而复双线性型 \(\omega(u,v)=h(Ju,v)\) 是标准非退化交错型。一个复酉算子保持 \(\omega\) 恰当它与 \(J\) 交换，故交集是所求群。

c) \(\mathfrak{sp}(2n,\mathbb C)\) 在伴随转置的运算下稳定，且任一元素可拆为斜埃尔米特部分与 \(i\) 倍斜埃尔米特部分，两部分仍在此代数中。由 b)，故 \(\mathfrak u(n,\mathbb H)\) 的复化正是 \(\mathfrak{sp}(2n,\mathbb C)\)，它是 \(C_n\) 的紧实形式。复单 Lie 代数的紧实形式在同构意义下唯一，给出结论。

---
