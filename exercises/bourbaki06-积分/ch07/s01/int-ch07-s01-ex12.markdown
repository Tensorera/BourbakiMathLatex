## 题面

令 $\mathbf{K}$ 为非离散局部紧域，$\mathbf{E}$ 为 $\mathbf{K}$ 上的左拓扑向量空间。

**a)** a) 若 E 是 1 维的，则 E 同构于 $\mathbf{K}_s$（仿照 TVS, I, §2, No. 2 的命题 2 的证明，将绝对值替换为函数 mod $_K$）。

**b)** b) 若 E 是 n 维的，则 E 同构于 $K_{s}^{n}$（仿照 TVS, I, §2, No. 3 的定理 2 的证明）。

**c)** c) 假设 E 局部紧。令 F 为 E 的一个有限维 n 的线性子空间。 对每个 $a \in K$，令 $\text{mod}_{\mathbf{E}}(a)$ 为 E 中映射 $x \mapsto ax$ 的模。由于根据 b)，F 在 E 中是闭的，可以构造 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a)$。证明 $\text{mod}_{\mathbf{E}}(a) = \text{mod}_{\mathbf{K}}(a)^n \text{mod}_{\mathbf{E}/\mathbf{F}}(a)$。证明，若 $\text{mod}_{\mathbf{K}}(a) < 1$ 且 $F \neq E$，则 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a) < 1$。（有 $a^n \to 0$，当 $n \to +\infty$ 时；由此仿照 No. 10 的命题 12 的论证，推出 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a^n) \to 0$。）由此推出 $n \leqslant \log \text{mod}_{\mathbf{E}}(1/a)/\log \text{mod}_{\mathbf{K}}(1/a)$，从而 E 是有限维的。

（我们将在 CA, VI 中看到，局部紧域的拓扑可以由一个绝对值定义。于是 c) 的最终结果将成为 TVS, I, §2, No. 4 的定理 3 的特例。）

## 解答

---
