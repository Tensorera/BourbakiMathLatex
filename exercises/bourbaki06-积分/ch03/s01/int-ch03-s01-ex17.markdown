## 题面

对每个测度 $\mu$ （在局部紧空间 $X$ 上）及每个同胚 $\sigma$ （$X$ 到其自身的），设 $\mu_{\sigma}$ 为测度 $f \mapsto \mu(f \circ \sigma)$ 。

**a)** 试证 $|\mu_{\sigma}| = |\mu|_{\sigma}$ 。

**b)** 给 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以淡拓扑，并用 A 表示局部凸空间 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 的连续自同态所成之集；给 A 赋以在 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 的淡有界子集上一致收敛的拓扑。设 $\Gamma$ 是 X 到其自身的同胚所成的群，赋以 GT, X, §3, No. 5 中定义的拓扑 $\mathcal{T}_{\beta}$ 。对每个 $\sigma \in \Gamma$ ，设 $A_{\sigma}$ 为映射 $\mu \mapsto \mu_{\sigma}$ ，它属于 $\mathcal{A}$ ；试证映射 $\sigma \mapsto A_{\sigma}$ （从 $\Gamma$ 到 $\mathcal{A}$ 中）是连续的。

## 解答

**(a)** 对 $f\ge0$，变差公式的测试条件 $|g|\le f$ 经同胚合成双射地变为 $|g\circ\sigma|\le f\circ\sigma$，因此 $|\mu_\sigma|(f)=|\mu|(f\circ\sigma)$。

**(b)** 每个 $A_\sigma$ 淡连续，因为在 $f$ 上的求值等于 $\mu$ 在另一固定测试函数 $f\circ\sigma$ 上的求值。给定 $f$（支集 $K$）与淡有界族 $B$，固定 $\sigma_0$。$\mathcal T_\beta$ 使 $\sigma$ 和 $\sigma^{-1}$ 都对紧收敛连续。从逆映射在 $K$ 上的紧收敛，$\sigma^{-1}(K)$ 对 $\sigma$ 充分近于 $\sigma_0$ 时包含于一个固定紧集 $L$（先取 $\sigma_0^{-1}(K)$ 的相对紧开邻域）。从正向紧收敛，$\|(f\circ\sigma-f\circ\sigma_0)|_L\|_\infty\to0$。淡有界性结合 Banach–Steinhaus 在阶段 $\mathcal K(X,L)$ 上给
$\sup_{\mu\in B}|\mu(f\circ\sigma-f\circ\sigma_0)|\le C_{B,L}\|f\circ\sigma-f\circ\sigma_0\|_\infty\to0$。
这种估计可同时用于有限多个测试函数，正是所需算子拓扑的连续性。

---
