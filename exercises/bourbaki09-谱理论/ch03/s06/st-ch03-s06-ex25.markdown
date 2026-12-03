## 题面

**a)** 证明：对每个 $x \in C$ 与每个 $y \in \mathring{C}$ ，存在实数 $\lambda \geqslant 0$ 使得 $x \preccurlyeq_{C} \lambda y$ 。

**b)** 集合 $U_{f}$ 是包含 0 的一个区间。

我们对映射 u 引入下列条件。

**(iv)** 对每个 $\lambda \in \mathbf{R}_{+}$ 、每个 $f \in \mathring{\mathrm{C}}$ ，以及每个序列 $(x_{n})$ （由 C 中元素组成，满足 $x_{n+1} = \lambda u(x_{n}) + f$ （对所有 $n$ ），且递增并上有界或递减），它都是收敛的；

**(v)** E 的每个有界子集在 u 下的像是相对紧的。

**(vi)** 对每个映射 $\lambda \mapsto \varepsilon_{\lambda}$ （从 $U_f$ 到 C 中），若它满足 $\lim_{\lambda \to \lambda_m} \varepsilon_{\lambda} = 0$ ，则集合

$$
\{z \in \mathrm{C} \mid \exists \lambda \in \mathrm{U}_{f}\text{ 使得 } z = \lambda u(z) + \varepsilon_{\lambda} \}
$$

在 E 中是相对紧的。

## 解答

a) 由于 $y$ 为内点，当 $\eta\ge0$ 足够小时有 $y-\eta x\in C$。取 $\eta>0$，乘以 $\eta^{-1}$ 即可。

b) 因 $u(0)=0$ 且单调，$u(C)\subset C$。$\lambda=0$ 时 $f$ 自己是上解。若 $y$ 是 $\lambda$ 的上解，所有 $0\le\mu\le\lambda$ 都有 $y-\mu u(y)-f=(y-\lambda u(y)-f)+(\lambda-\mu)u(y)\in C$。故 $U_f$ 是向下封闭且含零的区间。

---
