## 题面

沿用习题 27 与 28 的假设和记号。取定一个本原 $m$ 次单位根 $\zeta$。设 $\mathcal{O}_m$ 是环 $\mathbf{Z}[\mathrm{X}] / (\Phi_m)$（VIII, 第 415 页）；X 在 $\mathcal{O}_m$ 中的类记作 $x$。设 $\varphi : \mathcal{O}_m \to \mathrm{F}$ 是把 $x$ 映为 $\zeta$ 的同态。它诱导出从 $\mathcal{O}_m$ 中由 $x$ 生成的子群到群 $\mu_m(\mathrm{F})$ 的一个同构；用 $\tau$ 表示逆同构。

a) 设 $\pi$ 是 G 在 F 上的一个线性表示，维数 $d$ 有限。对 $g \in \mathrm{G}$，设 $\mathrm{P}_g(\mathrm{X}) = \prod_{i=1}^d (\mathrm{X} - \lambda_i)$ 是 $\pi(g)$ 的特征多项式；用 $\beta_{\pi}(g)$ 表示元素 $\sum_{i} \tau(\lambda_i)$（$\mathcal{O}_m$ 的元素）。这样得到的函数 $\beta_{\pi}: \mathrm{G} \to \mathcal{O}_m$ 称为 $\pi$ 的布饶尔特征标；我们有 $\varphi \circ \beta_{\pi} = \chi_{\pi}$ 与 $\beta_{\pi}(x) = \beta_{\pi}(x_s)$（对每个 $x$），从而 $\beta_{\pi}$ 由它在 $\mathrm{G}^{\mathrm{reg}}$ 上的限制确定。

b) 设 $\widehat{\mathbf{G}}$ 是单 F[G]-模的同构类所成的集合。证明诸函数 $(\beta_{\lambda})_{\lambda \in \widehat{\mathbf{G}}}$ 在 $\mathbf{Z}$ 上线性无关。（若存在一个非平凡关系 $\sum n_{\lambda} \beta_{\lambda} = 0$，则可以假设某个 $n_{\lambda}$ 与 $p$ 互素，对它应用 $\varphi$ 并利用习题 27, f) 得到矛盾。）

c) 设 $\mathcal{B}$ 是从 $\mathrm{G}^{\mathrm{reg}}$ 到 $\mathcal{O}_m$ 的函数所成的集合；同态 $\mathrm{R}_{\mathrm{F}}(\mathrm{G}) \to \mathcal{B}$（把 $\pi$ 的类映为 $\beta_{\pi}$ 的同态）是单射。由此推出，两个半单 F[G]-模同构，当且仅当它们的布饶尔特征标相等。

## 解答

a) $m$ 与 $p$ 互素，故模 $p$ 的 $X^m-1$ 无重根；本原 $m$ 次根恰为 $\Phi_m$ 的根（由 $X^m-1=\prod_{d\mid m}\Phi_d$ 及无重根）。所以 $\varphi$ 定义良好，并在两个阶 $m$ 的单位根群之间给同构。由习题 27(b) 的特征空间论证，$\pi(g)$ 的带重数特征值与 $\pi(g_s)$ 相同且都在 $\mu_m(F)$ 中，故 $\beta$ 合法且依赖 $g_s$。由定义取 $\varphi$ 得普通迹。

b) 如有非平凡整数关系，环 $\mathcal O_m$ 无整数挠性，可除掉系数共同的最高 $p$ 次幂，直到至少一个系数不被 $p$ 整除。应用 $\varphi$ 后得不同简单模的迹在 $F$ 上的非平凡线性关系，违背习题 27。

c) 特征多项式在短正合列中相乘，所以 $\beta$ 对短正合列相加。张量积的特征值为各对乘积，$\tau$ 保乘法，所以也保张量积。由 b) 和简单类为整数基得单射。半单模由简单因子重数唯一确定，故同 Brauer 特征标等价于同构。

---
