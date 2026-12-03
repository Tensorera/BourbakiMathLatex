## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 是巴拿赫空间。证明下列性质等价：

**(i)** 空间 E' 是逼近空间；

**(ii)** 对每个巴拿赫空间 F，$\mathcal{L}^{\mathrm{f}}(\mathrm{E};\mathrm{F})$ 在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 中的闭包是 $\mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ ；

**(iii)** 对 $c_{0}$ 的每个闭子空间 F，$\mathcal{L}^{\mathrm{f}}(\mathrm{E};\mathrm{F})$ 在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 中的闭包是 $\mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ 。

## 解答

**(i) 蕴含 (ii)。** 若 $u:E\to F$ 紧，$K=\overline{u^{\mathsf t}(B_{F'})}$ 按 Schauder 定理紧。取有限秩 $S:E'\to E'$ 在 $K$ 上一致逼近恒等，写 $S(y')=\sum_j z_j(y')e_j'$，其中 $z_j\in E''$、$e_j'\in E'$。由 Goldstine 定理，可用 $x_j\in E$ 的评价在 $K$ 上一致近似 $z_j$：先在有限范数网上弱星逼近，并令 $\|x_j\|\le\|z_j\|$，便可控制剩余点。取 $v(x)=\sum_j e_j'(x)\,u(x_j)$，它是有限秩算子。其转置按此逼近 $S u^{\mathsf t}$，后者又近似 $u^{\mathsf t}$，且转置范数等于原范数，故 $v$ 在算子范数下可任意接近 $u$。反向包含来自紧算子范数闭。

**(ii) 蕴含 (iii)。** 直接缩小目标空间的范围。

**(iii) 蕴含 (ii)。** 由习题 26 将任意紧 $u:E\to F$ 写为 $g f$，其中 $f:E\to L$、$g:L\to F$ 紧，$L$ 是 $c_0$ 的闭子空间。按 (iii) 用有限秩 $f_j$ 范数近似 $f$，则 $g f_j$ 有限秩并范数逼近 $u$。

**(ii) 蕴含 (i)。** 取任意范数紧集 $K\subset E'$。映射 $u:E\to C(K)$，$(ux)(y')=y'(x)$，是紧的，因为单位球之像有一致上界且以 $1$ 为共同的 Lipschitz 常数，由 Arzelà–Ascoli 定理相对紧。令 $F=\overline{u(E)}$，同一算子到 $F$ 仍紧。按 (ii) 用有限秩 $v=\sum_j e_j'(\cdot)f_j:E\to F$ 逼近 $u$，再将每个 $f_j$ 用某个 $u(x_j)$ 一致逼近。于是得到 $uR$ 对 $u$ 的任意精确的范数逼近，其中 $R=\sum_j e_j'(\cdot)x_j$。而
$$
\|uR-u\|=\sup_{y'\in K}\|R^{\mathsf t}y'-y'\|.
$$
故有限秩 $R^{\mathsf t}$ 可在任意紧集上一致逼近 $E'$ 的恒等，得 (i)。

---
