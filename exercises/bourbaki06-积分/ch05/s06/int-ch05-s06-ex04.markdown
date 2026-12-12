## 题面

对每个局部紧空间 T，设 $\mathcal{M}^{c}(T)$ 为 $\mathcal{M}(T)$ 中由具有紧支集的实测度组成的子空间。若 T 与 X 为两个局部紧空间，且 $\pi$ 是 T 到 X 中的连续映射，则 $\pi$ 是 $\lambda$ -逆紧的，且 $\pi(\lambda) \in \mathcal{M}^{c}(X)$ 对每个测度 $\lambda \in \mathcal{M}^{c}(T)$ 成立。给出一个例子说明：映射 $\lambda \mapsto \pi(\lambda)$（从 $\mathcal{M}^{c}(T)$ 到 $\mathcal{M}^{c}(X)$ 中）当 $\mathcal{M}^{c}(T)$ 与 $\mathcal{M}^{c}(X)$ 赋以淡拓扑（或拟强拓扑（Ch. III, §1, 习题 8））时未必连续，且 $\pi$ 不是逆紧映射（参见 Ch. III, §2, 习题 1）。

## 解答

若 \(\lambda\) 有紧支撑 \(L\)，它的变差有限，故连续 \(\pi\) 为 \(\lambda\)-适当。对支撑不交 \(\pi(L)\) 的测试函数，拉回后在 \(L\) 为零，故 \(\pi(\lambda)\) 支撑在紧集 \(\pi(L)\) 内。

反例取 \(T=\mathbf N\) 离散，\(X=\{*\}\)，\(\pi\) 为常值。\(T\) 不紧，故 \(\pi\) 非适当映射。各 \(\lambda_n=\varepsilon_n\) 有紧支撑，并拟强趋于零，因为对任意固定紧集（有限集）上的测试函数，充分大 \(n\) 时 \(\lambda_n\) 的变差在该集上为零。它们也淡趋零。但 \(\pi(\lambda_n)=\varepsilon_*\) 恒定，故两种拓扑下映射都不连续。

---
