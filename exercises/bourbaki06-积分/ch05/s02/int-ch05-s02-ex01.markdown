## 题面

设 $(\lambda_{\alpha})$ 是 T 上的复点测度组成的一个族。为使族 $(\lambda_{\alpha})$ 在赋有淡拓扑的向量空间 $\mathcal{M}(\mathrm{T};\mathbf{C})$ 中可和，必须且只须族 $(|\lambda_{\alpha}|)$ 可和。

## 解答

写 \(\lambda_\alpha=c_\alpha\varepsilon_{x_\alpha}\)。若族在淡拓扑可求和，则对每个 \(g\in\mathcal K_+(T)\) 的标量族 \(\lambda_\alpha(g)\) 可求和，故绝对可求和。因为 \(g\ge0\)，
\[
 \sum_\alpha|\lambda_\alpha|(g)=\sum_\alpha|\lambda_\alpha(g)|<\infty.
\]
这些和定义 \(\mathcal K(T)\) 上的正线性泛函，故是正 Radon 测度，有限部分和淡趋于它。

反之若正族的和为 \(\sigma=\sum_\alpha|\lambda_\alpha|\)，则对任意 \(f\in\mathcal K(T)\)，\(\sum_\alpha|\lambda_\alpha(f)|\le\sigma(|f|)\)。标量和定义线性泛函，且在支撑在任一固定紧集 \(K\) 的函数空间上由 \(\sigma(K)\|f\|_\infty\) 控制。故这是 Radon 测度，按定义是 \(\lambda_\alpha\) 的淡和。

---
