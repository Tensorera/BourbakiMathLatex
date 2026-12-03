## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为幺 Banach 代数，G 为 A 的可逆元群，$G_{1}$ 为 G 的单位元连通分支。

**a)** 设 $x \in \mathbf{A}$，$n$ 为整数 $\geqslant 0$，使 $x^n = e$。证明 $x \in \mathbf{G}_1$。（$x$ 的谱有限。使 $\lambda \in \mathbf{C}$ 满足 $y(\lambda) = \lambda x + e - \lambda e$ 为可逆者所成的集合，其余集有限，从而连通。而 $y(0) = e$，$y(1) = x$。

**b)** 假设 A 交换。G/G₁ 中每个异于单位元的元素都有无穷阶。（若 $x \in G$ 且 $x^n \in G_1$，则由 I，第 78 页第 10 节，有 $x^n = \exp(y)$（其中 $y \in A$），从而 $x \exp(-y/n)^n = e$。应用 a)。）

## 解答

**a)** 须取 $n\ge1$；印本的 $n=0$ 允许 $x=0$，结论就不成立。若 $x^n=1$，则 $x$ 可逆，且 $\operatorname{Sp}(x)\subset\{\zeta:\zeta^n=1\}$。对 $y(\lambda)=1+\lambda(x-1)$，谱映射给出只有有限个 $\lambda$ 使它不可逆。其余的复平面连通且包含 $0,1$，所以 $y(0)=1$、$y(1)=x$ 处于可逆群的同一分支。

**b)** 设 $[x]^n=1$ 且 $n\ge1$，则 $x^n\in G_1$。交换情形由习题 2(a) 或单位元附近的对数知 $x^n=\exp(y)$。于是 $(x\exp(-y/n))^n=1$，由 a) 知 $x\exp(-y/n)\in G_1$。再乘以 $\exp(y/n)\in G_1$ 得 $x\in G_1$。因此商群没有非平凡的有限阶元。

---
