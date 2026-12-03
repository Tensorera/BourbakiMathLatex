## 题面

设 $\Gamma$ 是一个群 $G$ 的自同构群， $\Delta$ 是 $G$ 的内自同构群；证明 $\Delta$ 是 $\Gamma$ 的一个正规子群。为使一个自同构 $\sigma$ （ $G$ 的）与 $G$ 的所有内自同构可交换，必要且充分的是：对所有 $x \in G$ ， $x^{-1}\sigma(x)$ 属于 $G$ 的中心；由此推出，若 $G$ 的中心约化为单位元，则 $\Delta$ 在 $\Gamma$ 中的中心化子也约化为单位元。

## 解答

令 $\iota_x\in\Gamma$ 表示 $y\mapsto xyx^{-1}$。映射 $x\mapsto\iota_x$ 是群同态，其核为 $Z(G)$。对任意 $\sigma\in\Gamma$ 和 $x\in G$，有

$$
\sigma\iota_x\sigma^{-1}=\iota_{\sigma(x)}.
$$

因此共轭保持 $\Delta=\{\iota_x:x\in G\}$，所以 $\Delta$ 正规。又 $\sigma$ 与 $\iota_x$ 可交换恰当且仅当 $\iota_{\sigma(x)}=\iota_x$，等价于 $x^{-1}\sigma(x)\in Z(G)$。要求此式对所有 $x$ 成立即得到所求充要条件。若 $Z(G)=\{e\}$，它迫使 $\sigma(x)=x$ 对所有 $x$ 成立，因此 $C_\Gamma(\Delta)=\{1\}$。

---
