## 题面

我们沿用练习 10 的记号。$\Gamma(E)$ 到 $F$ 中的线性映射将称为 $E$ 上取值于 $F$ 的级数。$E$ 上取值于 $F$ 的级数构成一个 $k$ -模，记作 $S(E, F)$。对 $n \in N$，我们说级数 $\sigma \in S(E, F)$ 的阶为 $\geqslant n$，如果 $\operatorname{Ker}(\sigma) \supset \Gamma_p(E)$ 对所有 $p < n$ 成立。在下文中，我们将赋予 $S(E, F)$ 拓扑群结构，以诸 $k$ -模（由阶 $\geqslant n$ 的级数组成，其中 $n \in N$）为 0 的邻域基。

设 $\varphi$ 是从 $E$ 到 $F$ 中的一个多项式律。证明存在唯一的级数 $\sigma \in S(E, F)$，使得：

(i) 对每个 $k$ -代数 $\mathbf{L}$ 以及每个 $u \in \mathbf{L} \otimes \mathbf{E}$，族 $(\mathrm{Id}_{\mathbf{L}} \otimes \sigma) \gamma_{p,\mathbf{L}}(u) (p \in \mathbf{N})$ 具有有限支撑；

$$
\varphi_ {L} (u) = \sum_ {p} \left(\operatorname{Id} _ {L} \otimes \sigma\right) \circ \gamma_ {p, L} (u). \tag {ii}
$$

（应用练习 10，b) 的结果）。

级数 $\sigma$ 称为与律 $\varphi$ 相伴的级数。

## 解答

分次直和给出

$$
S(E,F)=\operatorname{Hom}_k(\Gamma(E),F)
\simeq \prod_{p\geqslant0}\operatorname{Hom}_k(\Gamma_p(E),F).
$$

由第 9 题 (f)，$\varphi$ 是其齐次分量的逐点可和之和。对每个 $p$，第 10 题给出唯一线性映射 $\sigma_p:\Gamma_p(E)\to F$，使该分量由 $\sigma_p$ 表示。把这些映射合成直和上的单个线性映射 $\sigma$。因为 $\gamma_{p,L}$ 的值落在第 $p$ 次分量，题中第 $p$ 项恰为 $\varphi_L^p(u)$，所以可和性与求和等式同时成立。

反过来，若 $\sigma$ 满足 (i)、(ii)，则它在各次数分量诱导的律都是对应次数的齐次律。对给定和式应用第 9 题的齐次分解，逐次系数唯一，所以这些律只能是 $\varphi^p$。再由第 10 题的唯一性，$\sigma$ 在每一分量上都必须等于上述 $\sigma_p$，故唯一。

---
