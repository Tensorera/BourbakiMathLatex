## 题面

设 $\mathcal{T} = (\mathrm{K}_i, p_{ij})$ 是以集合 I 为指标的紧空间的一个逆系统，设 K 是一个紧空间，并设 $(p_i)_{i \in I}$ 是连续映射 $p_i: \mathrm{K} \to \mathrm{K}_i$ 组成的一个相容且分离的族。

**a)** 设 A 是 K 上形如 $f_{i} \circ p_{i}$ 的连续函数所成的集合，其中 i 取遍 I，$f_{i}$ 取遍 $K_{i}$ 上连续实函数所成的集合。证明 A 是 $\mathcal{C}(K)$ 的一个稠密线性子空间。

**b)** 设 $(\mu_i)_{i \in I}$ 是 $\mathcal{T}$ 上正测度组成的一个逆子系统。假设这些 $p_i$ 都是满射。对每个 $f \in A$，用 $I_f$ 表示这样的 $i \in I$ 组成的集合：$f$ 形如 $f_i \circ p_i$，其中 $f_i \in \mathcal{C}(K_i)$（必然唯一）。证明存在唯一的测度 $\pi$（在 $K$ 上），使得 $\pi(f) = \inf_{i \in I_f} \mu_i(f_i)$（对所有 $f \in A$）。证明 $\pi$ 是

K 上正测度 $\mu$（满足 $p_i(\mu) \leqslant \mu_i$，对所有 $i \in I$）中最大的一个。

## 解答

**a)** 两个柱函数 $f_i\circ p_i$ 和 $g_j\circ p_j$ 可在共同上界 $k\ge i,j$ 处写成 $f_i\circ p_{ik}\circ p_k$ 与 $g_j\circ p_{jk}\circ p_k$，故 $A$ 对线性运算和乘法封闭。它含常数，并因 $(p_i)$ 分离点、每个紧 Hausdorff 空间上连续实函数分离点而分离 $K$ 的点。实 Stone–Weierstrass 定理给出稠密性。

**b)** 对非负 $f$，题给下确界公式成立；对一般实 $f$，应取有向极限。原式若径直对所有 $f$ 取下确界，反例是 $K=K_i$ 为一点、连接映射恒等、$\mu_i=\delta/i$（$i\ge1$）。则右侧在 $f=1$ 为 $0$，而在 $f=-1$ 为 $-1$，所以无法定义线性泛函。

证明修正的结论。$I_f$ 为非空的向上闭子集；若 $f\ge0$，满射性给 $f_i\ge0$，且 $j\ge i$ 时
\[
\mu_j(f_j)=p_{ij*}\mu_j(f_i)\le\mu_i(f_i).
\]
故其有向极限就是题给下确界。一般 $f$ 加一个足够大的常数后非负，而质量 $\mu_i(1)$ 也沿有向集递减收敛，所以一般极限同样存在。定义 $L(f)$ 为此极限。两个函数可在一个共同尾部同时表示，取极限即知 $L$ 线性并为正，故 $|L(f)|\le L(1)\|f\|_\infty$。由 **a)** 唯一连续延拓并得到 $K$ 上的正测度 $\pi$。对每个非负 $f_i\in\mathcal C(K_i)$，取极限得 $\pi(f_i\circ p_i)\le\mu_i(f_i)$，故 $p_{i*}\pi\le\mu_i$。若 $\theta$ 是另一满足此组不等式的正测度，则对 $f\in A,\ f\ge0$，有 $\theta(f)\le\inf_{i\in I_f}\mu_i(f_i)=\pi(f)$。对任一连续非负函数，用 $A$ 一致逼近，再在逼近时补加趋零的非负常数，推广得 $\theta\le\pi$。

---
