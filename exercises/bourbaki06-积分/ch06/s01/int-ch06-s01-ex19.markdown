## 题面

设 f 是 T 到 F 中的标量本质 μ-可积映射。对每个 $z' \in F'$，用 $u_{\mathbf{f}}(\mathbf{z}')$ 表示 $L^{1}(\mu)$ 中由函数 $\langle f, z' \rangle$ 所确定的类。若对每个函数 $g \in L^{\infty}(\mu)$ 都有 $\int g f d\mu \in F$，则称 f 是标量良可积的。

**a)** 为使 $\mathbf{f}$ 是标量良可积的，必要且充分的是 $u_{\mathbf{f}}$ 对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$ 与 $\sigma(\mathrm{L}^1,\mathrm{L}^\infty)$ 连续。当此条件成立时，在 $u_{\mathbf{f}}$ 之下，$\mathrm{F}'$ 的每个等度连续子集的像是 $\mathrm{L}^1$ 中的相对弱紧子集。特别地：$\alpha$ 对每个等度连续子集 $\mathrm{H}'$（$\mathrm{F}'$ 的）以及每个 $\varepsilon >0$，存在紧子集 $\mathrm{L}$（在 $\mathrm{T}$ 中），使 $\int_{\mathrm{T}-\mathrm{L}}|\langle\mathbf{f},\mathbf{z}'\rangle|d\mu\leqslant\varepsilon$ 对一切 $\mathbf{z}'\in\mathrm{H}'$ 成立；$\beta$ 对每个等度连续子集 $\mathrm{H}'$（$\mathrm{F}'$ 的）以及每个 $\varepsilon>0$，存在 $\eta>0$，使得对每个开集 $\mathrm{U}\subset\mathrm{T}$（测度 $\mu(\mathrm{U})\leqslant\eta$），都有 $\int_{\mathrm{U}}|\langle\mathbf{f},\mathbf{z}'\rangle|d\mu\leqslant\varepsilon$ 对一切 $\mathbf{z}'\in\mathrm{H}'$ 成立（第 V 章 §5，习题 15）。

**b)** 假设条件 $\alpha$ 与 $\beta$（$a$ 中的）都成立，此外还存在子空间 $\mathrm{H} \subset \mathrm{L}^{\infty}$，它对拓扑 $\sigma(\mathrm{L}^{\infty}, \mathrm{L}^{1})$ 稠密，使得对每个函数 $g \in \mathcal{L}^{\infty}$，只要其类属于 $\mathrm{H}$，就有 $\int g\mathbf{f}d\mu \in \mathrm{F}$。试证在这些条件下，若再假设 $\mathrm{F}$ 是拟完备的，则 $\mathbf{f}$ 是标量良可积的。（先化归到 $\mathrm{F}$（对其原拓扑）完备的情形，并注意 $\dot{g} \mapsto \int g\mathbf{f}d\mu$ 是 $\mathrm{L}^{\infty}$ 到 $\mathrm{F}'*$ 中的连续线性映射，其中 $\mathrm{L}^{\infty}$ 赋以拓扑 $\tau(\mathrm{L}^{\infty}, \mathrm{L}^{1})$，$\mathrm{F}'*$ 赋以在 $\mathrm{F}'$ 的等度连续子集上一致收敛的拓扑。）

**c)** 设 $\mathbf{f}$ 是标量良可积的。试证对每个 Cauchy 序列 $(\mathbf{z}_n')$（对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$），序列 $(u_{\mathbf{f}}(\mathbf{z}_n'))$ 在 $\mathrm{L}^1$ 中强收敛（利用第 IV 章 §5 习题 25 c) 与第 V 章 §5 习题 16 b)）。由此推出：若 A 是 $\mathrm{L}^{\infty}$ 的单位球在映射 $\dot{g} \mapsto \int g\mathbf{f}d\mu$ 下的像，则每个 Cauchy 序列 $(\mathbf{z}_n')$（对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$）都是对在 A 上一致收敛的拓扑的 Cauchy 序列。

$d)$ 由 $c)$ 推出：若 $\mathbf{f}$ 是标量良可积的，则 $u_{\mathbf{f}}$ 把 $\mathrm{F}'$ 的每个对 $\sigma (\mathrm{F}',\mathrm{F})$ 等度连续且可度量化的子集映为 $L^{1}$ 中的相对强紧集。特别地，若 F 是 Hausdorff 局部凸空间 G 的对偶 $G'$，F 赋以一个与 F 和 G 之间的对偶相容的拓扑，且 $G'$ 中存在可数的强稠密集，则 $u_{f}$ 把 $F' = G$ 的每个有界子集映为 $L^{1}$ 中相对强紧的集（把 G 嵌入其双对偶）。

## 解答

---
