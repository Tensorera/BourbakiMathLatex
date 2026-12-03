## 题面

设 $\mathrm{K}$ 是交换域。用 $(e_n)_{n\in \mathbf{N}}$ 表示向量空间 $\mathrm{V} = \mathrm{K}^{(\mathbf{N})}$ 的典范基。我们通过令下式来定义自同态的序列 $(u_n)_{n\in \mathbf{N}}$ （它们都是 $\mathrm{V}$ 的自同态）：

$$
\begin{array}{l l} u _ {0} (e _ {0}) = 0 & \qquad u _ {0} (e _ {1}) = 0 \qquad u _ {0} (e _ {n + 1}) = e _ {n} \text { for } n \geqslant 1 \\ u _ {m} (e _ {0}) = e _ {m} & \qquad u _ {m} (e _ {n}) = 0 \text { for } m \geqslant 1 \text { and } n \geqslant 1. \end{array}
$$

设 $\mathrm{A}$ 是 $\operatorname{End}_{\mathrm{K}}(\mathrm{V})$ 的由序列 $(u_n)_{n \in \mathbf{N}}$ 生成的含幺 K-子代数。证明左 A-模 $\mathrm{V}$ 是阿廷的、有限生成的（甚至是单生成的），但不是诺特的。

## 解答

令 $W=\operatorname{span}_K(e_1,e_2,\ldots)$。若某子模含有 $e_0$ 系数非零的向量，逐一作用 $u_m$（$m\ge1$）便得到所有 $e_m$，再减去原向量的 $W$ 分量即得 $e_0$。因此它等于 $V$，且 $V$ 由 $e_0$ 单生成。

若子模 $N\subset W$ 含有最高非零指标为 $m$ 的向量 $v$，则 $v,u_0v,\ldots,u_0^{m-1}v$ 的最高指标依次为 $m,m-1,\ldots,1$，故张成 $W_m=\operatorname{span}_K(e_1,\ldots,e_m)$。若最高指标无界，有 $N=W$，否则 $N=W_m$ 对某个 $m\ge0$ 成立。各 $W_m$ 都是子模。因此，任一递降链经过 $V,W$ 两层后，一旦到达某个 $W_m$ 就必须平稳；另一方面 $W_0\subsetneq W_1\subsetneq\cdots$，故 $V$ 不诺特。

---
