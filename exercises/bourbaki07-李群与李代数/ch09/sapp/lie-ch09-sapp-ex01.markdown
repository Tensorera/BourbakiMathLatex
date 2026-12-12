## 题面

**第 1 题**

设 $G$ 为连通紧群。以 $d(G)$ 表示 $G$ 的李群商群的维数上界。假设 $d(G) < \infty$。

**a)** 设 K 是 G 的闭正规子群；证明 $d(\mathrm{G}/\mathrm{K}) \leq d(\mathrm{G})$，并且当 K 全不连通时 $d(\mathrm{G}/\mathrm{K}) = d(\mathrm{G})$。

**b)** 证明 $\mathrm{D}(\mathbf{G})$ 是李群，并且同态 $(x,y)\mapsto xy$ 从 $\mathrm{C}(\mathrm{G})_0\times \mathrm{D}(\mathrm{G})$ 到 $\mathbf{G}$ 的核是有限的。

**c)** 设 $p = d(\mathrm{C}(\mathrm{G})_{0})$。则 $p < \infty$；证明存在一个全不连通的紧群 D 以及一个具有稠密像的同态 $i : Z^{p} \to D$，使得 $\mathrm{C}(\mathrm{G})_{0}$ 同构于 $(\mathbf{R}^{p} \times \mathrm{D}) / \Gamma$，其中 $\Gamma$ 是 $Z^{p}$ 在同态 $x \mapsto (x, i(x))$ 下的像（将 $\mathrm{C}(\mathrm{G})_{0}$ 写成维数为 p 的环面的射影极限）。

**d)** 假设 G 是局部连通的；证明 G 从而是李群。

## 解答

**(a)** $G/K$ 的每个 Lie 商也是 $G$ 的商，故 $d(G/K)\le d(G)$。若 $K$ 全不连通，则 $K$ 是 profinite 群，其紧商仍 profinite。对任一 Lie 商 $f:G\to L$，正规子群 $f(K)$ 因而是零维紧 Lie 群，即有限群。$L/f(K)$ 是 $G/K$ 的 Lie 商，且与 $L$ 同维。对 $L$ 取上确界即得等号。

**(b)** 附录的紧连通群结构定理给出满同态 $C(G)_0\times D(G)\to G$，其核全不连通；并给出 $D(G)$ 为一族紧单连通简单 Lie 群之积关于全不连通中央子群的商。由 (a)，
$$
d(D(G))\le d(C(G)_0\times D(G))=d(G).
$$
任取有限个简单因子，将全积投影到这些因子的积，再除以中央核的投影，得到 $D(G)$ 的一个 Lie 商。该投影核像位于有限因子积的有限中心内，故所得 Lie 商的维数等于所选各因子的维数之和。这个和统一有界，所以只可能有有限个因子；从而 $D(G)$ 本身是紧半单 Lie 群。乘法核同构于 $C(G)_0\cap D(G)$，后者包含于 $D(G)$ 的有限中心，故核有限。

**(c)** 写 $A=C(G)_0$。同 (b)，$p=d(A)\le d(G)$，且这个有限整数上确界由某个 Lie 商达到。将 $A$ 写作其 Lie 商的逆极限；任意两个 Lie 商有共同的 Lie 精化（取两个商映射的乘积的闭像）。故只取精化某个 $p$ 维商 $A_0$ 的共尾子系统即可。所有商都是连通紧交换群，因而是维数恰为 $p$ 的环面，它们到 $A_0$ 的满同态均为有限覆盖。

经 $A_0=\mathbb R^p/\mathbb Z^p$ 的共同万能覆盖，将各商写为 $\mathbb R^p/L_i$，其中 $L_i$ 是 $\mathbb Z^p$ 的有限指数子格，过渡映射来自恒等映射。令 $D=\varprojlim_i\mathbb Z^p/L_i$，这是全不连通紧群。自然同态 $i:\mathbb Z^p\to D$ 像稠密，因为它在每个有限商上满射且系统有向。映射
$$
(v,d)\longmapsto(v-d_i\bmod L_i)_i
$$
从 $\mathbb R^p\times D$ 到 $A$ 满射：先给目标在 $A_0$ 中的像选提升 $v$，各坐标与 $v$ 的差再给出相容的 $d_i$。其核恰为 $\Gamma=\{(x,i(x)):x\in\mathbb Z^p\}$。所得双射是同胚，因为源商由紧集 $[0,1]^p\times D$ 覆盖，目标分离。

**(d)** (b) 的乘法映射是紧群关于有限群的自由作用的商，因此是局部同胚：可取小邻域与所有非平凡核元素的平移不交。由 $G$ 局部连通可知 $C(G)_0\times D(G)$ 局部连通，开放投影再给出 $C(G)_0$ 局部连通。在 (c) 的模型中，基环面 $\mathbb R^p/\mathbb Z^p$ 的小开坐标球提升后，其原像同胚于该球与 $D$ 的乘积。该乘积局部连通而 $D$ 全不连通，故每个连通开邻域的 $D$-投影是开单点；$D$ 紧且离散，因此有限。这样 $A$ 是环面的有限覆盖，为 Lie 群。最后 $A\times D(G)$ 是 Lie 群，除以有限正规子群仍是 Lie 群，故 $G$ 是 Lie 群。

---
