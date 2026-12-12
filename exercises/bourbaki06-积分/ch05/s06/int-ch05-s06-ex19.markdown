## 题面

设 $\mathrm{T}, \mathrm{X}, \mathrm{Y}$ 为局部紧空间，$\pi : \mathrm{T} \to \mathrm{X}$ 与 $\pi' : \mathrm{X} \to \mathrm{Y}$ 为映射，$\pi'' = \pi' \circ \pi$，$\mu$ 为 $\mathrm{T}$ 上的实测度。可能发生：$\pi$ 是 $\mu$ -逆紧的，且 $\pi'$ 是 $\pi(\mu)$ -逆紧的，而不必 $\pi''$ 是 $\mu$ -逆紧的。（取 $\mathrm{T} = \mathbf{R} \times \{0, 1\}$，$\mathrm{X} = \mathbf{R}$，$\mathrm{Y} = \{0\}$，$\pi = \mathrm{pr}_1$；取 $\mu$ 为在 $\mathbf{R} \times \{0\}$（相应地，$\mathbf{R} \times \{1\}$）——两者典则等同于 $\mathbf{R}$——上诱导 Lebesgue 测度（相应地，Lebesgue 测度的相反测度）的测度。）

## 解答

令 \(\mu\) 在第一份 \(\mathbf R\) 为 \(m\)，在第二份为 \(-m\)，\(m\) 是 Lebesgue 测度。投影 \(\pi:T\to\mathbf R\) 对 \(|\mu|\) 适当，因为紧集的逆像为两份同样的紧集，两份测试积分正好相消，故 \(\pi(\mu)=0\)。到单点的 \(\pi'\) 当然对零测度适当。但 \(\pi'\circ\pi\) 的唯一点逆像是整个 \(T\)，其 \(|\mu|\)-质量无穷，故对 \(\mu\) 不适当。

---
