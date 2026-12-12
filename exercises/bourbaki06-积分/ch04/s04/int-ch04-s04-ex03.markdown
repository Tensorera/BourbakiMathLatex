## 题面

设 I 是 $\mathbf{R}$ 中的一个区间，$\mathbf{f}$ 是 $X \times I$ 到一个 Banach 空间 $F$ 中的映射，满足：$1^{\circ}$ 对每个 $\alpha \in I$，映射 $t \mapsto \mathbf{f}(t, \alpha)$（从 $X$ 到 $F$）可积；$2^{\circ}$ 对每个 $t \in X$，映射 $\alpha \mapsto \mathbf{f}(t, \alpha)$ 有导数 $\mathbf{f}_{\alpha}'(t, \alpha)$（在 $I$ 中）；$3^{\circ}$ 存在一个可积函数 $g \geqslant 0$，使得 $|\mathbf{f}_{\alpha}'(t, \alpha)| \leqslant g(t)$（对一切 $t \in X$ 与一切 $\alpha \in I$）。在这些条件下，试证：函数 $\mathbf{u}(\alpha) = \int \mathbf{f}(t, \alpha) d\mu(t)$ 在 $I$ 中可微，并且

$$
\mathbf {u} ^ {\prime} (\alpha) = \int \mathbf {f} _ {\alpha} ^ {\prime} (t, \alpha) d \mu (t).
$$

## 解答

固定 $\alpha$。对 $\alpha+h\in I$，$h\ne0$，差商
\[
q_h(t)=\frac{f(t,\alpha+h)-f(t,\alpha)}h
\]
可积。由 Banach 值的中值不等式，$\|q_h(t)\|\le g(t)$：也可对任意单位范数的连续实线性泛函复合，作通常实值中值估计，再取上确界。逐点 $q_h(t)\to f'_\alpha(t,\alpha)$。取任意允许的非零步长列 $h_n\to0$，由支配收敛定理，导函数切片可积且
\[
\frac{u(\alpha+h_n)-u(\alpha)}{h_n}=\int q_{h_n}(t)\,d\mu(t)
\longrightarrow\int f'_\alpha(t,\alpha)\,d\mu(t).
\]
右边与所取序列无关，实参数的序列判据给出可微性及公式。若某端点也在 $I$ 内并约定在那里用单侧导数，则同一论证适用。

---
