## 题面

**第 16 题**

设 A 是一个诺特整环，$\overline{\mathbf{A}}$ 是 A 在其分式域的一个有限扩张中的整闭包，B 是一个包含 A 且包含于 $\overline{\mathbf{A}}$ 的环。置 $\mathbf{Y} = \operatorname{Spec}(\mathbf{B})$ 和 $\mathbf{X} = \operatorname{Spec}(\mathbf{A})$。我们拟证明 Y 是一个诺特空间。设 $(f_n)_{n \in \mathbb{N}}$ 是 B 的元素序列。对于 $n \in \mathbb{N}$，令 $\mathbf{U}_n = \operatorname{Spec}(\mathbf{B}_{f_n})$ 为由 $f_n$ 定义的 Y 的开子集。置 $\mathbf{U} = \bigcup_{n \in \mathbb{N}} \mathbf{U}_n$，$\mathbf{F}_n = \mathbf{U} - \bigcup_{0 \leqslant m \leqslant n} \mathbf{U}_m$。我们把 $\overline{\mathbf{F}}_n$ 记为 $\mathbf{F}_n$ 在 Y 中的闭包，把 $\mathbf{G}_n$ 记为 $\mathbf{F}_n$

在 X 中的像，把 $\overline{\mathbf{G}}_n$ 记为 $\mathbf{G}_n$ 在 X 中的闭包，把 $\mathbf{B}_n$ 记为满足 $\operatorname{Spec}(\mathbf{B}_n) = \overline{\mathbf{F}}_n$ 的 B 的约化商环，把 $\overline{f}_n$ 记为 $f_n$ 在 $\mathbf{B}_n$ 中的像。

**a)** 有 $\mathbf{F}_n = \mathbf{V}(\overline{f}_n\mathbf{B}_n)\cap \mathbf{U}$ 对于每个 $n\in \mathbf{N}$。

**b)** 假设对于某个整数 $n \in N$，$\overline{F}_{n}$ 只有有限多个不可约分支。则 $V(\overline{f}_{n}B_{n})$ 只有有限多个不可约分支。（应用习题 15 的结果，同时使用习题 11(a)。）

**c)** 对于每个 $n\in\mathbf{N}$，$\mathbf{F}_{n}$ 只有有限多个不可约分支。

**d)** 若 $\mathbf{A}_n$ 是满足 $\operatorname{Spec}(\mathbf{A}_n) = \overline{\mathbf{G}}_n$ 的 A 的约化商环，则 $\mathbf{A}_n$ 的极小素理想属于 $\mathbf{G}_n$。

**e)** 令 $n \in \mathbf{N}$，且 $\mathfrak{x}$ 是 $\mathbf{A}_n$ 的这样一个极小素理想。则存在一个整数 $n' > n$，使得 $\mathbf{F}_{n'}$ 不包含 $\mathbf{Y}$ 中位于 $\mathfrak{x}$ 之上的点，并且 $\mathfrak{x}$ 不属于 $\overline{\mathbf{G}}_{n'}$。（使用习题 11(a)。）

**f)** 当 n 足够大时，$F_{n}$ 为空。

## 解答

---
