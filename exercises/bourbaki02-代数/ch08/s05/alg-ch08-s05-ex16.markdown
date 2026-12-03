## 题面

设 D 是一个体，V 是 D 上一个维数 $\geqslant 2$ 的向量空间，A 是 $\operatorname{End}_{\mathrm{D}}(\mathrm{V})$ 的一个子环。

a) 假设对每个由四个元素组成的组 $(x, x', y, y')$（其中 x 与 $x'$ 线性无关），存在 A 的元素 u，使得 $u(x) = y$ 且 $u(x') = y'$。证明 A-模 V 的交换子是 D（与 V 的位似环等同），且这个模的位似环在其双交换子中稠密。

b) 给出环 $A \subset \operatorname{End}_{\mathrm{D}}(\mathrm{V})$ 的一个例子，使 V 是单 A-模但其交换子异于 D（考虑一个含 D 的体 E、E 上的一个向量空间 V 以及环 $A = \operatorname{End}_{\mathrm{E}}(\mathrm{V})$）。

## 解答

**a)** 取任意非零 $x$。因维数至少二，可选与 $x$ 独立的 $x'$，由假设可令某算子把 $x$ 送到任何 $y$。所以 $V$ 是单 $A$-模。设 $t$ 与 $A$ 交换。若 $t(x)\notin xD$，由插值假设可取 $u\in A$ 使 $u(x)=0$ 且 $u(t(x))\ne0$，违反交换性。因此 $t(x)=xd_x$。对任一非零 $y$，取 $u(x)=y$，于是 $t(y)=u(xd_x)=yd_x$，故 $d_x$ 对所有非零向量相同。反过来每个右乘 $d$ 都与 $D$-线性的 $A$ 交换，所以交换子正为右乘作用。按通常复合约定右乘环同构于 $D^{\mathrm{op}}$，作为右标量作用就是题中的 $D$。其双交换子是 $\operatorname{End}_D(V)$，对单模用 Jacobson 稠密定理便得位似环稠密。

**b)** 取 $D=\mathbf R$、$E=\mathbf C$、$V=E$，令 $A$ 为所有复数左乘，包含于 $\operatorname{End}_{\mathbf R}(V)$。作为一维复向量空间，它是单 $A$-模；其交换子是所有复数右乘，严格大于 $\mathbf R$ 标量。

---
