## 题面

设 G 是一个群，X 是 G 的一个生成子集。

(a) 记 $X_{1} = X$；对于 $n \geqslant 2$，归纳地定义 $X_{n}$ 为换位子 $(x, y)$（$x \in X$，$y \in X_{n-1}$）所成的集合。证明 $X_{n} = \{e\}$ 当且仅当 G 是类 $\leqslant n$ 的幂零群。（对 n 进行归纳论证。如果 $X_{n} = \{e\}$，证明由 $X_{n-1}$ 生成的 G 的子群 H 包含在 G 的中心内，并将归纳假设应用于 G/H。）

(b) 证明 $\mathbf{C}^n (\mathbf{G})$ 是由 $\mathbf{G}$ 生成的 $\mathbf{X}_n$ 的正规子群。由此推出 $\mathbf{X}_n$ 在 $\mathbf{C}^n (\mathbf{G}) / \mathbf{C}^{n + 1}(\mathbf{G})$ 中的像生成群 $\mathbf{C}^n (\mathbf{G}) / \mathbf{C}^{n + 1}(\mathbf{G})$。

(c) 取 $\mathbf{G} = \mathfrak{S}_m$（$m \geqslant 4$）且 $\mathbf{X} = \{s, t\}$，其中 $s$ 是一个对换，而 $t$ 是一个阶为 $m$ 的轮换。证明 $\mathbf{X}_2$ 不生成群 $\mathbf{C}^2(\mathbf{G}) = \mathfrak{A}_m$。

## 解答

记 $[x,y]=x^{-1}y^{-1}xy$，$\gamma_n=C^n(G)$，所以 $\gamma_1=G$ 且 $\gamma_{n+1}=[G,\gamma_n]$。

**(a)、(b)** 设 $N_n$ 为 $X_n$ 在 $G$ 中的正规闭包。先证明 $N_n=\gamma_n$。对 $n=1$，这是 $X$ 生成 $G$ 的假设。归纳时，由 $X_{n-1}\subseteq\gamma_{n-1}$ 可知 $X_n\subseteq\gamma_n$，故 $N_n\subseteq\gamma_n$。在 $G/N_n$ 中，$X_{n-1}$ 的像与 $X$ 的每个像交换，因而在中心内。由归纳，它们的正规闭包为 $\gamma_{n-1}$ 的像，所以该像也在中心内。这使 $[G,\gamma_{n-1}]$ 的像平凡，即 $\gamma_n\subseteq N_n$。因此 $N_n=\gamma_n$。又 $\gamma_n/\gamma_{n+1}$ 在 $G/\gamma_{n+1}$ 中位于中心，故生成 $\gamma_n$ 时所用的共轭在该商中没有影响。因此 $X_n$ 的像生成 $\gamma_n/\gamma_{n+1}$，证明 (b)。

由这一结果，$X_n\subseteq\{e\}$ 当且仅当 $C^n(G)=\{e\}$。若 $X$ 非空，$X_n$ 也非空，此时可把包含写成等号。按正文第 6 号定义，$C^n(G)=\{e\}$ 等价于幂零类至多 $n-1$。所以 (a) 题面的 “$\leqslant n$” 应改为 “$\leqslant n-1$”，或把条件改为 $X_{n+1}\subseteq\{e\}$。例如 $n=1$ 时非平凡交换群的类为 $1$，但它的生成集 $X_1$ 不可能为 $\{e\}$。

**(c)** $X_2$ 只包含 $e$、$[s,t]$ 和 $[t,s]=[s,t]^{-1}$，因此生成的群是循环的。$\mathfrak A_m$ 对 $m\geqslant4$ 非交换，因为 $(123)$ 与 $(124)$ 不交换，故不可能由 $X_2$ 生成。为满足本题开头关于 $X$ 生成的假设，可选 $s$ 交换 $t$ 的循环次序中相邻两点。对于任意给定的 $s,t$，即使它们不生成 $\mathfrak S_m$，关于 $X_2$ 的结论仍成立。

---
