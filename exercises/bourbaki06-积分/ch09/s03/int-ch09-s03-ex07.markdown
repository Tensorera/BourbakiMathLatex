## 题面

设 T 为一个拓扑空间，$\Phi$ 为 T 的子集所成的一个集环，$m$ 为 $\Phi$ 到 R 中的一个相对有界可加映射（cf. Exer. 1）。假设存在 T 的开覆盖 $\mathfrak{U}$，使得 $\Phi$ 由包含在 $\mathfrak{U}$ 中有限多个元素的并内的 T 的 Borel 子集组成。再假设对每个 $A \in \Phi$ 与每个 $\varepsilon > 0$，存在 T 的紧子集 K 与 T 的开子集 U，使得 $K \subset A \subset U$，$U \in \Phi$ 且 $|m|(U - K) < \varepsilon$。证明 T 上存在测度 $\mu$（不必为正），使得 $m(A) = \mu^{\bullet}(A)$（对所有 $A \in \Phi$），并且这样的测度 $\mu$ 是唯一的（通过引入 Exer. 1 c) 的分解 $m = m_{+} - m_{-}$，化为 $m$ 取正值的情形；先处理 $T \in \Phi$ 的情形，并注意此时 $m$ 是内正则的；最后通过把测度粘合起来处理一般情形）。

## 解答

先设 $m\ge0$。每个紧集都被 $\mathfrak U$ 的有限子族覆盖，故在 $\Phi$ 中。对紧集记 $I(K)=m(K)$。它递增、次可加且对不交紧集可加。对递减有向紧集族 $(K_i)$ 及 $K=\bigcap_i K_i$，取题设的 $U\supset K$ 使 $m(U)-m(K)<\varepsilon$（因为 $K$ 本身已紧，增大题设的内紧集到 $K$ 只会减小误差）。这样的族最终落入 $U$，否则在某一个 $K_i$ 内，余下闭集与 $T\setminus U$ 的交仍有有限交性质，与交集为 $K$ 矛盾。于是 $\inf_i I(K_i)\le I(K)+\varepsilon$，反向由单调性。每个点有一个 $V\in\mathfrak U$，其内紧集的 $I$ 都不超过有限的 $m(V)$，所以 $I$ 局部有界。

因此紧集测度的刻画定理（本节定理 1）给出唯一正测度 $\mu$，使 $\mu^\bullet(K)=m(K)$ 对所有紧集成立。每个 $A\in\Phi$ 由所给逼近条件满足 $m(A)=\sup_{K\subset A,\ K\text{ 紧}}m(K)$。对 Borel 集，$\mu^\bullet$ 也由其内紧集决定，故 $m(A)=\mu^\bullet(A)$。

一般的 $m=m_+-m_-$ 由习题 1 得到，而 $m_\pm\le|m|$，所以同一紧、开逼近条件也适用于两者。分别按正情形构造 $\mu_\pm$，取 $\mu=\mu_+-\mu_-$ 即可；在 $\Phi$ 上两正值都有限。唯一性可限制到各个紧集 $K$ 检查，因为 $K$ 的所有 Borel 子集都是 $T$ 的 Borel 子集并属于 $\Phi$。两个候选测度在它们上的值相同，故紧集上的限制相同，从而两测度相同。

---
