## 题面

令 D 为 C 中的单位圆盘，令 X 为 D 的一个子空间，且是 $S_{1}$ 的一个邻域。令 R 为 X 上的最粗等价关系：对于 $u, v \in S_{1}$，当且仅当点 $f(u)$ 和点 $f(v)$ 满足 $f(u) = f(v)$ 时，识别它们。令 $p\colon X \to X / R$ 为典范满射。令 $T$ 为紧拓扑空间，令 $f\colon S_1 \to T$ 为连续满射。置 $a = f(1)$，并记 $\alpha \in \pi_1(T, a)$ 为由 $t \mapsto f(e^{2\pi it})$ 给出的圈的道路类，它位于 $T$ 中。

**a)** 证明，存在唯一的从 T 到 X/R 的映射 $\sigma$，使得 $\sigma \circ f = p|_{\mathbf{S}_1}$。证明 $\sigma$ 将 T 同胚到其像 $p(\mathbf{S}_1)$。

**b)** 令 r 是满足 0 < r < 1 的实数；假设 X 是由 $z \in D$ 且满足 $r \leqslant |z| \leqslant 1$ 的点所成的集合。证明 X/R 同胚于 f 的映射柱。推出同态 $\sigma_{*}$ 是从 $\pi_{1}(T, a)$ 到 $\pi_{1}(X/R, p(1))$ 的群同构。

**c)** 假设 X = D。证明 X/R 同胚于 f 的映射锥。推出群同态 $\sigma_{*}\colon\pi_{1}(\mathrm{T},a)\to\pi_{1}(\mathrm{X}/\mathrm{R},p(1))$ 是满射，其核是 $\pi_{1}(\mathrm{T},a)$ 中包含 $\alpha$ 的最小正规子群。

**d)** 令 r 是满足 0 < r < 1 的实数；令 $X_{1}$ 为由 $z \in X$ 且满足 $|z| \leqslant r$ 的 z 所成的集合，令 $X_{2}$ 为由 $z \in D$ 且满足 $r \leqslant |z| \leqslant 1$ 的 z 所成的集合；假设 $X_{2} \subset X$。令 $\beta \in \pi_{1}(X_{2}, r)$ 为由 $t \mapsto re^{2\pi it}$ 给出的圈的道路类；令 $\delta \in \varpi_{p(r), p(1)}$ 为由 $t \mapsto p((1 - t)r + t)$ 给出的道路的道路类。

证明，存在唯一的群同态 $\mu$，从 $\pi_1(\mathrm{T},a)*\pi_1(\mathrm{X}_2,r)$ 到 $\pi_1(\mathrm{X} / \mathrm{R},p(1))$，它与同态 $\sigma_*$ 在 $\pi_1(\mathrm{T},a)$ 上一致，并与同态 $v\mapsto \delta^{-1}p_{*}(v)\delta$ 在 $\pi_1(\mathrm{X}_2,p(r))$ 上一致。证明 $\mu$ 是满射，且其核是包含 $\alpha \beta^{-1}$ 的最小正规子群。

## 解答

---
