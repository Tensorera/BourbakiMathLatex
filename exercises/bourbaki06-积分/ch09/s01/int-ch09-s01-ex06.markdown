## 题面

设 $\mathbf{T}$ 是一个集合，$\mathcal{I}_{+}$ 是 $\mathcal{F}_{+}(\mathrm{T})$ 的子集，$\mathbf{M}$ 是从 $\mathcal{I}_{+}$ 到 $\overline{\mathbf{R}}_{+}$ 的映射。作如下假设：

**a)** 对于每个 $f \in \mathcal{I}_+$ 和每个实数 $t \geqslant 0$，函数 $t \cdot f$ 属于 $\mathcal{I}_+$，且 $M(t \cdot f) = t \cdot M(f)$。

**b)** 如果 f 和 g 属于 $f$$g$$\mathcal{I}_+$，那么 $f + g$、$\sup(f, g)$ 和 $\inf(f, g)$ 也属于 ，且有 $M(f + g) = M(f) + M(g)$。

**c)** 对于 $(f_n)_{n\geqslant 1}$ 中元素的每个递增序列 $\mathcal{I}_+$，函数 $f = \sup f_n$ 属于 $\mathcal{I}_+$，且 $\mathrm{M}(f) = \lim_{n\to \infty}\mathrm{M}(f_n)$。

对于每个函数 $f \in \mathcal{F}_{+}(\mathrm{T})$，置 $p(f) = \inf_{g \in \mathcal{I}_{+}, g \geqslant f} \mathrm{M}(g)$。证明 p 是 $p$$\mathrm{T}$ 上的负荷（参见第 IV 章，第 1 节，第 3号）。如果 f 和 g 属于 $f$$g$$\mathcal{F}_{+}(\mathrm{T})$，且 $\mathrm{A}$ 和 $\mathrm{B}$ 是 $\mathrm{T}$ 的子集，则 $p(\sup(f, g)) + p(\inf(f, g)) \leqslant p(f) + p(g)$，并且 $p(\mathrm{A} \cup \mathrm{B}) + p(\mathrm{A} \cap \mathrm{B}) \leqslant p(\mathrm{A}) + p(\mathrm{B})$。

## 解答

默认 $\mathcal I_+$ 非空，否则 $p$ 恒为 $+\infty$，尤其 $p(0)\ne0$。由 a) 取倍数零得 $0\in\mathcal I_+$ 且 $M(0)=0$（按负荷约定 $0\cdot\infty=0$）。由上界族的包含关系和缩放性质可得 $p$ 单调、正齐次。若 $u\ge f,\ v\ge g$ 且 $u,v\in\mathcal I_+$，则 $u+v$ 是 $f+g$ 的上界。利用可加性并取下确界给出次可加性。又 $\max(u,v)$、$\min(u,v)$ 分别支配 $\max(f,g)$、$\min(f,g)$，且
$$
M(\max(u,v))+M(\min(u,v))=M(u+v)=M(u)+M(v),
$$
因为两对函数逐点有相同的和。取 $u,v$ 逼近各自下确界即得所称的次模不等式，若右边无穷则无需逼近。对特征函数应用它即得集合版本。

为证递增连续性，设 $f_n\uparrow f$ 且 $p(f_n)\uparrow c<\infty$，因为 $c=\infty$ 时由单调性已得结论。给定 $\varepsilon>0$，取递增指标 $n_j$ 使 $p(f_{n_j})\ge c-\varepsilon2^{-j}$，再取 $u_j\in\mathcal I_+$ 支配 $f_{n_j}$ 且 $M(u_j)\le c+\varepsilon2^{-j}$。令 $v_j=\max_{i\le j}u_i$。对 $j\ge2$，$\min(v_{j-1},u_j)\ge f_{n_{j-1}}$，故由上面的恒等式
$$
M(v_j)\le M(v_{j-1})+\varepsilon(2^{-j}+2^{-(j-1)}).
$$
各项有限，因为 $M(v_j)\le M(v_{j-1})+M(u_j)$。因此 $M(v_j)\le c+2\varepsilon$。由 c)，$v=\sup v_j$ 属于 $\mathcal I_+$，且 $M(v)\le c+2\varepsilon$。因为 $v\ge f$，令 $\varepsilon\downarrow0$ 即得 $p(f)\le c$，反向由单调性。此论证不需要另外假设 $M$ 单调。

---
