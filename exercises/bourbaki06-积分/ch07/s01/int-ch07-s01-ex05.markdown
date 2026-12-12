## 题面

对每个 $a$（属于乘法群 $\mathbf{Q}^*$），令 $\varphi(a)$ 为加法群 $\mathbf{R}$ 的自同构，定义为 $\varphi(a)x = ax$。赋予 $\mathbf{Q}^*$ 离散拓扑。令 $\mathbf{G}$ 为 $\mathbf{Q}^*$ 与 $\mathbf{R}$ 的由 $\varphi$ 定义的拓扑半直积（GT, III, §2, No. 10）。证明 $\mathbf{G}$ 局部同构于 $\mathbf{R}$，但不是幺模的。

## 解答

用 $(x,a)$ 表示元素，乘法为 $(x,a)(y,b)=(x+ay,ab)$。$\mathbf R\times\{1\}$ 是开子群且与实加法群同构，因此 $G$ 局部同构于 $\mathbf R$。

取 $s=(0,a)$，内自同构 $i_s:g\mapsto s^{-1}gs$ 在开子群 $\mathbf R\times\{1\}$ 上为 $x\mapsto x/a$。$G$ 的左 Haar 测度限制到该开子群是 Lebesgue 测度的正倍数，故 $\operatorname{mod}i_s=|a|^{-1}$。由本节公式 $\Delta_G(s)=\operatorname{mod}i_s$，例如 $a=2$ 时不等于 $1$，所以 $G$ 不幺模。

---
