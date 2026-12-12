## 题面

**第 5 题**

第 4 节的约定除非另有说明均有效。

**(a)** 证明：若李代数 g 的每个子代数都是次不变的，则它是幂零的。（证明：若$\dim g > 1$，则每个$x \in g$都属于 g 的一个理想$h \neq g$，该理想具有与 g 相同的性质，因而由关于 g 维数的归纳假设可知它是幂零的；所以$ad_{g} x$是幂零的。）

**(b)** 证明：若在李代数$\mathfrak{g}$中，每个不同于$\mathfrak{g}$的子代数都不同于其正规化子，则$\mathfrak{g}$是幂零的。（将其化归为 (a)。）

## 解答

**(a)** 对维数归纳，维数至多一时显然。若 $\dim\mathfrak g>1$，对 $x\in\mathfrak g$，子代数 $Kx$ 是真的。取其一条次不变链紧接 $\mathfrak g$ 的真理想 $\mathfrak h$，则 $x\in\mathfrak h$。$\mathfrak h$ 的任意子代数在 $\mathfrak h$ 中也次不变，因为可将其与 $\mathfrak g$ 的链逐项同 $\mathfrak h$ 相交。故 $\mathfrak h$ 幂零，$\operatorname{ad}x$ 限制于 $\mathfrak h$ 幂零，又把整个 $\mathfrak g$ 映进 $\mathfrak h$，所以 $\operatorname{ad}x$ 幂零。由 Engel 定理，$\mathfrak g$ 幂零。

**(b)** 反复取正规化子，每一步原子代数都是下一项的理想，而且只要未达 $\mathfrak g$ 就严格扩大。有限维保证此链终止，故（a）适用。

---
