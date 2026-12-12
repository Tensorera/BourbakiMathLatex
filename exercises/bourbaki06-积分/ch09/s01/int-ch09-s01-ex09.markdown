## 题面

设 $\mathbf{T}$ 是拓扑空间。如果 $\lambda$ 和 $\mu$ 是 $\mathbf{T}$ 上的两个正测度，且对于 $\lambda^{\bullet}(\mathrm{U}) = \mu^{\bullet}(\mathrm{U})$ 中的每个开集 $\mathbf{U}$ 都有 $\mathbf{T}$，则 $\lambda = \mu$（先证明对于 $\lambda^{\bullet}(f) = \mu^{\bullet}(f)$ 上每个满足 $f \geqslant 0$ 的下半连续函数 f，都有 $\mathbf{T}$，再证明 $\lambda^{\bullet} = \mu^{\bullet}$）。

## 解答

若 $f\ge0$ 下半连续，取递增逼近
$$
s_n=2^{-n}\sum_{k=1}^{n2^n}\mathbf1_{\{f>k2^{-n}\}}.
$$
诸上水平集均开。将相邻两级细分比较可见 $s_n\uparrow f$。对可测非负函数，本性上积分可加，故由开集上的相等性有 $\lambda^\bullet(s_n)=\mu^\bullet(s_n)$。再取递增极限即得 $\lambda^\bullet(f)=\mu^\bullet(f)$。对任意 $g\ge0$ 的下半连续上界取积分下确界，即有 $\lambda^*=\mu^*$。

任一支于紧集的正函数对两个测度都可控，因为该紧集各有一个对应测度的可积开邻域，故其本性上积分等于上积分，两测度给出同值。再根据 $\rho^\bullet(g)=\sup_{K\ \mathrm{紧}}\rho^\bullet(g\mathbf1_K)$，得 $\lambda^\bullet=\mu^\bullet$。特别地两个测度在一切紧集上相同，由正测度的紧集刻画得 $\lambda=\mu$。

---
