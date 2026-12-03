## 题面

¶ (a) 设 G 是一个非交换单群，Γ 是 G 的自同构群，Δ 是 G 的内自同构群（同构于 G）。若 s 是群 Γ 的一个自同构，证明 $s(\Delta) = \Delta$ （利用上面的习题 3 以及 § 4，第 9 号，命题 15，注意交 $\Delta \cap s(\Delta)$ 不可能仅由 Γ 的单位元组成）。

(b) 证明 $\Gamma$ 的使 $\Delta$ 的每个元素都不变的唯一自同构是恒等映射（利用该自同构使 $\alpha$ 与 $\sigma \alpha \sigma^{-1}$ （对所有 $\alpha \in \Delta$ 与 $\sigma \in \Gamma$ ）都不变这一事实，并使用习题 3）。

(c) 设 $s$ 是 $\Gamma$ 的一个自同构， $\phi$ 是同构 $x \mapsto \operatorname{Int}(x)$ （G 到 $\Delta$ 上的）， $\psi$ 是其逆同构， $\sigma$ 是 G 的自同构 $\psi \circ s \circ \phi$ ；证明自同构 $\xi \mapsto \sigma^{-1}s(\xi)\sigma$ （ $\Gamma$ 上的）是恒等自同构（利用 (b)，并注意到，对所有 $x \in G$ ， $s(\operatorname{Int}(x)) = \operatorname{Int}(\sigma(x)))$ 。由此推出， $\Gamma$ 的每个自同构都是内自同构。

## 解答

**(a)** $Z(G)$ 正规，且 $G$ 非交换而单，故 $Z(G)=\{e\}$。所以 $\Delta$ 同构于 $G$，是非平凡单群。由第 3 题，$\Delta$ 与 $s(\Delta)$ 都在 $\Gamma$ 中正规。两个正规子群的逐元素交换子都落在它们的交中。若 $\Delta\cap s(\Delta)=\{1\}$，则 $s(\Delta)\subseteq C_\Gamma(\Delta)=\{1\}$，矛盾。此交分别在两个单群中正规，故等于这两个单群，得到 $s(\Delta)=\Delta$。

**(b)** 设 $s$ 逐元素固定 $\Delta$。对任意 $\xi\in\Gamma$ 和 $\delta\in\Delta$，因为 $\xi\delta\xi^{-1}\in\Delta$，应用 $s$ 得

$$
\xi\delta\xi^{-1}=s(\xi)\delta s(\xi)^{-1}.
$$

因此 $\xi^{-1}s(\xi)\in C_\Gamma(\Delta)=\{1\}$，即 $s(\xi)=\xi$。

**(c)** 由 (a)，$\sigma=\phi^{-1}s\phi$ 是 $G$ 的自同构，而且 $s(\iota_x)=\iota_{\sigma(x)}$。由第 3 题，这等于 $\sigma\iota_x\sigma^{-1}$。所以 $\xi\mapsto\sigma^{-1}s(\xi)\sigma$ 逐元素固定 $\Delta$，由 (b) 它是恒等映射。于是 $s(\xi)=\sigma\xi\sigma^{-1}$ 对每个 $\xi$ 成立。

---
