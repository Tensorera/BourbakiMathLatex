## 题面

设 $(\mathbf{E}_i)_{i\in I}$ 是域 $\mathbf{K}$ 的一族扩张，都包含于 $\mathbf{L}$ （ $\mathbf{K}$ 的一个扩张）中。若 $\mathbf{F}_i$ 是 $\mathbf{K}$ 在 $\mathbf{E}_i$ 中的相对代数闭包，证明 $\mathbf{K}$ 在 $\mathbf{E} = \bigcap_{i\in I}\mathbf{E}_i$ 中的相对代数闭包是 $\mathbf{F} = \bigcap_{i\in I}\mathbf{F}_i$ .

## 解答

设 $L_{\mathrm{alg}}$ 是 $L$ 中在 $K$ 上代数的元素的集合。由定义，$F_i=E_i\cap L_{\mathrm{alg}}$。对于非空指标族，

$$
\bigcap_i F_i=\left(\bigcap_i E_i\right)\cap L_{\mathrm{alg}},
$$

右端正是 $K$ 在 $E$ 中的相对代数闭包。若允许空指标族，并把两个空交都解释为 $L$，则还需 $L/K$ 代数；通常本题取非空指标族。

---
