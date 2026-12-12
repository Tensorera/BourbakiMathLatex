## 题面

设 $\mu$ 是 $T = [0,1]$ 上的 Lebesgue 测度；映射 $f \mapsto f \cdot \mu$（$\mathcal{C}(T)$ 到 $\mathcal{M}(T)$ 中的）对 $\mathcal{M}(T)$ 上的强拓扑连续，因而是取值于该 Banach 空间的向量测度 $\mathbf{m}$。试证 $\mathbf{m}$ 标量意义以 $\mu$ 为基，且对强拓扑关于 $\mu$ 绝对连续，但 $\mathbf{m}$ 不以 $\mu$ 为基（对 $\mathcal{M}(T)$ 上的强拓扑）。（注意 $\mathbf{m}$ 以 $\mu$ 为基（对淡拓扑 $\sigma(\mathcal{M}(T), \mathcal{C}(T))$ 而言），并由此推出：若有 $\mathbf{m} = \mathbf{g} \cdot \mu$，其中 $\mathbf{g}$ 标量 $\mu$-可积（对 $\mathcal{M}(T)$ 上的强拓扑），则几乎处处必有 $\mathbf{g}(t) = \varepsilon_t$。试证这导致矛盾，办法是注意：对每个有界数值函数 $\theta$（$T$ 上的），线性形式 $\mathbf{z}' : \lambda \mapsto \sum_{t \in T} \theta(t) \lambda(\{t\})$

在 $\mathcal{M}(\mathrm{T})$ 上连续，但 $\langle \mathbf{g},\mathbf{z}'\rangle$ 不一定 $\mu$-可测。）

## 解答

对任一 $\mathcal M(T)$ 的连续线性泛函 $z'$，$A\mapsto z'(\mathbf1_A\mu)$ 为标量测度，变差由 $\|z'\|\mu$ 控制，这是对有限可测分割逐片使用变差范数的结果。故 $m$ 标量有基且强绝对连续。

对淡拓扑的测试 $a\in C(T)$，密度为 $a(t)$，即弱密度是 $\varepsilon_t$。若存在对强对偶标量可积的 $\mathcal M(T)$ 值密度 $g$，在 $C(T)$ 的一个范数稠密可数集上比较 Radon–Nikodym 导数，除去一个共同零集后，$g(t)$ 和 $\varepsilon_t$ 在所有连续测试上相等，即两测度相等。对任一有界函数 $\theta:T\to\mathbf R$，泛函
$$
z'_\theta(\lambda)=\sum_{t\in T}\theta(t)\lambda(\{t\})
$$
有定义且范数不超过 $\|\theta\|_\infty$，因为原子质量的绝对值和受总变差控制。对 $g$ 测试得到 $\theta(t)$ 几乎处处。取 $\theta$ 为不可测集的示性函数，与标量可积性矛盾。

---
