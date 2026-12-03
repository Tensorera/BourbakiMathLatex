## 题面

**第 2 题**

取 $\mathrm{G} = \mathbf{SO}(n, \mathbf{R})$，其中 $n \geq 3$；当 n 为奇数时置 $n = 2l + 1$，当 n 为偶数时置 n = 2l。代数 $g_{C}$ 可与 $\mathfrak{o}(n, \mathbf{C})$ 等同；我们采用第 VIII 章，§13，节 2 与节 4 的记号。用 $(f_i)_{1 \leq i \leq n}$ 表示 $R^n$ 的典则基。置 $e_j = \frac{1}{\sqrt{2}}(f_{2j-1} + if_{2j})$ 与 $e_{-j} = \frac{1}{\sqrt{2}}(f_{2j-1} - if_{2j})$（对 $1 \leq j \leq l$），当 n 为奇数时再置 $e_0 = i\sqrt{2}f_{2l+1}$；当 n 为偶数（相应地奇数）时，选取 $C^n$ 的由 $e_1, \ldots, e_l, e_{-l}, \ldots, e_{-1}$（相应地 $e_1, \ldots, e_l, e_0, e_{-l}, \ldots, e_{-1}$）给出的 Witt 基。

**a)** 设 $H_{i}$ 是 $R^{n}$ 中由 $f_{2i-1}$ 与 $f_{2i}$ 生成的子空间（$1 \leq i \leq l$）；证明 G 中由满足 $g(\mathrm{H}_{i}) \subset \mathrm{H}_{i}$ 且 $\det(g|\mathrm{H}_{i}) = 1$（对 $1 \leq i \leq l$）的元素 g 组成的子群是 G 的一个极大环面 T，且 $\mathrm{L}(\mathrm{T})_{(\mathbf{C})} = \mathfrak{h}$。

**b)** 把 X(T) 与 $h^{*}$ 的一个子群等同起来（借助 $\delta$）。证明线性形式 $\varepsilon_{i}$ 属于 X(T)；若 $t \in T$ 且 t 在 $H_{j}$ 上的限制是转角为 $\theta_{j}$ 的旋转，则 $\varepsilon_{j}(t) = e^{i\theta_{j}}$。诸权 $\varpi_{1}, \ldots, \varpi_{l-2}$；$2\varpi_{l-1}, 2\varpi_{l}, \varpi_{l-1} \pm \varpi_{l}$ 都属于 X(T)。若 n 为奇数，则 $\varpi_{l-1}$ 属于 X(T)。

**c)** 设 $\tilde{\mathbf{G}} = \mathbf{Spin}(n, \mathbf{R})$，并设 $\varphi : \tilde{G} \to G$ 是典则覆盖。对 $\boldsymbol{\theta} = (\theta_{1}, \ldots, \theta_{l}) \in \mathbf{R}^{l}$，置 $t(\boldsymbol{\theta}) = \prod_{i=1}^{l} (\cos\theta_{i} - f_{2i-1}f_{2i}\sin\theta_{i}) \in \tilde{\mathbf{G}}$。证明诸 $t(\boldsymbol{\theta})$（$\theta \in R^{l}$）组成的集合是一个极大环面 $\tilde{T}$（$\tilde{G}$ 中的），且 $\varphi(\tilde{T}) = T$。若把 X( $\tilde{T}$ ) 与 $h^{*}$ 的一个子群等同起来，则有 $\varepsilon_{j}(t(\boldsymbol{\theta})) = e^{2i\theta_{j}}$。

**d)** 证明权 $\varpi_{l-1}$ 与 $\varpi_{l}$ 属于 X( $\tilde{T}$ )；由此推出 $\mathbf{Spin}(n,\mathbf{R})$ 是单连通的（参见~§3，习题 5）。

## 解答

---
