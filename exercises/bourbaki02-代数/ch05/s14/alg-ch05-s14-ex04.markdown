## 题面

设 $\Omega$ 是域 $\mathbf{K}$ 的一个代数闭扩张，且在 $\mathbf{K}$ 上具有无限超越次数。

a) 证明：存在无穷多个 $\Omega$ 的 K-自同态，其像是 $\Omega$ 的异于 $\Omega$ 的子域，并且关于这些自同态，$\Omega$ 可以具有等于直至 tr. $\deg_{\mathbf{K}}\Omega$ 的任意基数的超越次数。\* 特别地，存在无穷多个不同的复数域 C 到 C 的异于 C 的子域上的 Q-同构。\* b) 证明：对 $\Omega$ 的每个满足 tr. $\deg_{\mathbf{K}}E < \text{tr} \cdot \deg_{\mathbf{K}}\Omega$ 的子扩张 E，E 到 $\Omega$ 的一个子域上的每个 K-同构都可以延拓为 $\Omega$ 的一个 K-自同构。给出这样的例子：其中 tr. $\deg_{\mathbf{K}}E = \text{tr} \cdot \deg_{\mathbf{K}}\Omega$ ，且存在 E 到 $\Omega$ 的一个子域上的一个 K-同构，它不能延拓为 E 的任一扩张 F（包含于 $\Omega$ 且异于 E）到 $\Omega$ 的一个子域上的 K-同构。

## 解答

设 $\kappa=\operatorname{trdeg}_K\Omega$，取超越基 $B$。

**a)** 给定 $0<\lambda\le\kappa$，分割 $B=B_0\sqcup B_1$，其中 $|B_0|=\kappa$、$|B_1|=\lambda$。取 $B$ 到 $B_0$ 的任一双射，将所得的 $K(B)\to K(B_0)$ 同构延拓到双方的代数闭包，得到 $\Omega$ 到 $K(B_0)$ 在 $\Omega$ 中的相对代数闭包的 $K$-同构。$\Omega$ 在该像上以 $B_1$ 为超越基，故相对次数为 $\lambda$，且像是真子域。$B$ 无限，已有无穷多个不同双射。若把“任意基数”理解为包括零，则 $\lambda=0$ 不能与真像同时满足，因为像是代数闭域，$\Omega$ 若在其上代数就等于它。取 $\mathbf Q\subset\mathbf C$ 即得所述复数域结论。

**b)** 设同构 $E\to E'$，其中 $\operatorname{trdeg}_K E=\operatorname{trdeg}_K E'<\kappa$。超越次数加法说明 $\Omega$ 在 $E,E'$ 上的超越次数均为 $\kappa$。选两边的超越基并任取双射，延拓到有理函数域，再延拓为其代数闭包之间的同构，即所需自同构。等次数时，取 a) 的一个真像 $E$ 并取该同构的逆映射 $E\to\Omega$。其像已是整个 $\Omega$，故单射性排除任何到更大定义域 $F\subset\Omega$ 的延拓。

---
