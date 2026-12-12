## 题面

**a)** 设 G 为由 e 的一个紧邻域生成的局部紧群。设 $\varphi$ 是 G 的一个非满射连续自同态，它属于 G 的（双连续）自同构所成的群在紧收敛拓扑下的闭包。那么 $\lim_{\psi\in\mathcal{G},\psi\to\varphi}\mod\psi=0$ 。（设 K 是生成 G 的 e 的一个紧邻域。设 $\mu$ 是 G 上的一个左 Haar 测度。若 $\mu(\varphi(K)) > 0$ ，则 $\varphi(K) \cdot \varphi(K)^{-1}$ 是 $e$ 在 G 中的一个邻域，因此 $\varphi(G)$ 是 G 的开子群；对 $\psi \in \mathcal{G}$ 充分接近 $\varphi$ ，有 $\psi(K) \subset \varphi(G)$ ，从而 $\psi(G) \neq G$ ，这是荒谬的。于是 $\mu(\varphi(K)) = 0$ 。当 $\psi \in \mathcal{G}$ 趋于 $\varphi$ 时，$\mu(\psi(K))$ 趋于 0。）

**b)** 设 G 是一个自由交换群，是直和 $G_{1} \oplus G_{2} \oplus \cdots$ ，其中每个 $G_{i}$ 都同构于 Z。把 G 看作离散的。设 $\varphi$ 是 G 的非满射自同态 $(x_{1}, x_{2}, \ldots) \mapsto (0, x_{1}, x_{2}, \ldots)$ 。那么 $\varphi$ 是 G 的自同构关于紧收敛拓扑的极限，且 G 的每个自同构的模都等于 1。

## 解答

**a)** 设 $K$ 是紧生成单位邻域。若 $\mu(\varphi(K))>0$，由 Steinhaus 定理，$\varphi(K)\varphi(K)^{-1}$ 是单位邻域，故 $\varphi(G)$ 是开子群。因 $\varphi(K)\subset\varphi(G)$，紧收敛使充分接近 $\varphi$ 的 $\psi$ 满足 $\psi(K)\subset\varphi(G)$，从而 $\psi(G)\subset\varphi(G)\ne G$，与 $\psi$ 为自同构矛盾。故 $\mu(\varphi(K))=0$。对任意 $\epsilon>0$，取 $\varphi(K)$ 的开邻域 $W$ 使 $\mu(W)<\epsilon$。当 $\psi$ 充分接近 $\varphi$ 时 $\psi(K)\subset W$，而 $\mu(\psi(K))=(\operatorname{mod}\psi)\mu(K)$，故模趋于零。

**b)** 将前 $n+1$ 个坐标作循环置换，使第 $j$ 坐标移到第 $j+1$ 位（$1\le j\le n$），第 $n+1$ 坐标移到第一位，其他坐标不动。这是自同构，并在只支承于前 $n$ 坐标的向量上与 $\varphi$ 一致。离散空间紧集有限，故它们在任意固定紧集上最终与 $\varphi$ 一致。所有离散群自同构都保持计数测度，故模为一。

---
