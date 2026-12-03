## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。

**a)** 设 u 为 E 上的自伴部分算子。对每个 $\lambda \in R$ ，我们有 $\lambda \in \mathrm{Sp}_{\mathrm{e}}(u)$ ，当且仅当存在 E 中的序列 $(x_{n})$ ，它在 E 中弱收敛于 0 且满足条件

$$
\liminf _ {n \to + \infty} \| x _ {n} \| > 0, \quad \lim _ {n \to + \infty} (u (x _ {n}) - \lambda x _ {n}) = 0.
$$

**b)** 设 $u$ 与 $v$ 为 E 上的自伴部分算子。若存在 $\lambda \in \mathbf{C} - (\mathrm{Sp}(u) \cup \mathrm{Sp}(v))$ 使 $\mathrm{R}(u, \lambda) - \mathrm{R}(v, \lambda)$ 紧，则 $\mathrm{Sp}_{\mathrm{e}}(u) = \mathrm{Sp}_{\mathrm{e}}(v)$ 。

**c)** 设 u 为 E 上的闭对称部分算子。设 $u_{1}$ 与 $u_{2}$ 为 u 的自伴扩张。若空间 $\operatorname{Ker}(u^{*}-i)$ 是有限维的，则 $\operatorname{Sp}_{\mathrm{e}}(u_{1})=\operatorname{Sp}_{\mathrm{e}}(u_{2})$ 。

**d)** 设 u 为 E 上的自伴部分算子，v 为关于 u 相对紧的部分算子（见上一习题）。部分算子 $u + v$ 自伴，且 $\mathrm{Sp}_{\mathrm{e}}(u + v) = \mathrm{Sp}_{\mathrm{e}}(u)$ 。

## 解答

按本书写 $R_u(z)=(z-u)^{-1}$。

**(a)** 若 $\lambda\in\operatorname{Sp}_{\rm e}(u)$，每个以 $\lambda$ 为中心的开区间对应的谱投影都为无限秩。逐次在 $(\lambda-1/n,\lambda+1/n)$ 的谱空间内取一个与此前向量正交的单位向量 $x_n$，它属于 $\operatorname{dom}u$，且 $\|(u-\lambda)x_n\|\le 1/n$。正交规范列弱收敛到零。反之，若有所述序列但 $\lambda$ 不在本质谱，存在 $\varepsilon>0$ 使相应区间谱投影 $P$ 为有限秩。由谱定理，
$$
\|x_n\|^2\le\|Px_n\|^2+\varepsilon^{-2}\|(u-\lambda)x_n\|^2\longrightarrow0,
$$
因有限秩 $P$ 将弱收敛转为强收敛，矛盾。这也涵盖 $P=0$ 的情形。

**(b)** 以 $z$ 表示题设公共预解点。对 $u$ 的任一 Weyl 序列 $x_n$，令 $r=(z-\lambda)^{-1}$；由预解恒等式，$(R_u(z)-r)x_n\to0$。由于预解之差紧，$(R_v(z)-r)x_n$ 也趋于零。令 $y_n=(z-\lambda)R_v(z)x_n$，则 $y_n-x_n\to0$，且
$$
(v-\lambda)y_n=(z-\lambda)(y_n-x_n)\to0.
$$
所以 $y_n$ 是 $v$ 的 Weyl 序列，由 (a) 得包含。交换 $u,v$ 即得等号。

**(c)** 两个自伴扩张都包含在 $u^*$ 中，所以 $(R_{u_1}(i)-R_{u_2}(i))E$ 包含于 $\ker(u^*-i)$。预解差为有限秩，应用 (b)。

**(d)** 这里须补充 $v|_{\operatorname{dom}u}$ 对称。仅有相对紧性不能保证自伴性，例如 $u=0$、$v=iP$，其中 $P$ 为非零秩一正交投影。加上对称性后，习题 42(a) 给出 $\|vx\|\le a\|ux\|+b\|x\|$，其中 $a<1$ 可任意小。由谱演算 $\|uR_u(\pm iT)\|\le1$、$\|R_u(\pm iT)\|\le1/T$，故取 $T$ 充分大可使 $\|vR_u(\pm iT)\|<1$。分解
$$
\pm iT-u-v=(1-vR_u(\pm iT))(\pm iT-u)
$$
表明两边的非实点都是预解点，稠定对称的 $u+v$ 因而自伴。预解差为 $R_{u+v}(z)vR_u(z)$，由习题 42(b) 为紧算子，再用 (b) 得本质谱相同。

---
