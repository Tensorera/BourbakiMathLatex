## 题面

设 $\mu$ 是 X 上的一个测度 $\geqslant 0$。设 $(\mathbf{f}_n)$ 是 X 上的一列可积函数，在 X 上逐点收敛于函数 $\mathbf{f}$。

**a)** 证明若 $\mathbf{f}$ 可积且

$$
\int \mathbf {f} d \mu = \lim _ {n \rightarrow \infty} \int \mathbf {f} _ {n} d \mu ,
$$

则对每个 $\varepsilon > 0$，存在一个可积集 $A$、一个可积函数 $g \geqslant 0$ 和一个整数 $n_0$，使得对每个 $n \geqslant n_0$,

$$
\left| \int \mathbf {f} _ {n} \varphi_ {\mathbb {C} A} d \mu \right| \leqslant \varepsilon
$$

而且 $|\mathbf{f}_n(x)| \leqslant g(x)$ 对一切 $x \in A$ 成立（考察一个可积集 $B$，使得

$$
\int | \mathbf {f} | \varphi_ {\mathbb {C} _ {\mathrm{B}}} d \mu \leqslant \varepsilon / 2
$$

并使 $\mathbf{f}$ 在 B 上有界，然后应用 Egoroff 定理）。

**b)** 假设对每个 $\varepsilon > 0$，存在一个可测集 $A$、一个可积函数 $g \geqslant 0$ 与一个整数 $n_0$，使得对每个 $n \geqslant n_0$，有 $\int |\mathbf{f}_n| \varphi_{\mathbb{C}A} d\mu \leqslant \varepsilon$，而且 $|\mathbf{f}_n(x)| \leqslant g(x)$ 对一切 $x \in A$ 成立。证明在这些条件下，$\mathbf{f}$ 可积且 $\widetilde{\mathbf{f}}_n$ 趋于 $\widetilde{\mathbf{f}}$（在空间 $L^1$ 中）。反之亦然。

**c)** 设 $\mathbf{F} = \mathbf{R}$；试举例说明，$a$ ) 的条件并不充分，而 $b$ ) 的条件并非必要（就 $\mathbf{f}$ 可积且 $\int \mathbf{f} d\mu = \lim_{n \to \infty} \int \mathbf{f}_n d\mu$ 成立而言）。

## 解答

---
