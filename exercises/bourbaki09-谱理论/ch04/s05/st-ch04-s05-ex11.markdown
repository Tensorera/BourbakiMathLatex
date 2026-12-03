## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

**a)** 设 $q$ 为复希尔伯特空间 E 上的一个正部分形式。则 $q$ 是闭的，当且仅当：对每个序列 $(x_{n})$ （由 $\text{dom}(q)$ 中元素组成），若它收敛于 E 中 $x$ 且满足

$$
\lim _ {n, m \to + \infty} q (x _ {n} - x _ {m}, x _ {n} - x _ {m}) = 0,
$$

，我们有 $x \in \text{dom}(q)$ 且 $q(x_{n} - x, x_{n} - x) \to 0$ 。

**b)** 设 $E = L^{2}(\mathbf{R}, \mu)$ ，其中 $\mu$ 为勒贝格测度。以 $\mathcal{D}(\mathbf{R})$ 为定义域、由 $q(\varphi_{1}, \varphi_{2}) = \overline{\varphi_{1}(0)}\varphi_{2}(0)$ 定义的正埃尔米特形式 q 不是闭的，且不存在扩张 q 的闭的正部分形式。

## 解答

**a)** 正形式的图范数为
$$
\|x\|_q^2=\|x\|^2+q(x,x).
$$
闭性恰为 $\operatorname{dom}q$ 关于这一范数完备。若 $x_n\to x$ 在 $E$ 中，且 $q(x_n-x_m,x_n-x_m)\to0$，两条件合起来正是说 $(x_n)$ 关于图范数为 Cauchy 列。完备时其图范数极限在 $\operatorname{dom}q$，而它在 $E$ 中只能是 $x$，从而得到所称收敛。反之，图范数 Cauchy 列在 $E$ 中有极限，并满足给定形式条件，故由题设性质在图范数中也收敛，得到完备性。

**b)** 取 $\eta\in\mathcal D(\mathbb R)$ 且 $\eta(0)=1$，令 $\eta_n(t)=\eta(nt)$。则 $\|\eta_n\|_2=n^{-1/2}\|\eta\|_2\to0$，而 $q(\eta_n-\eta_m,\eta_n-\eta_m)=0$，$q(\eta_n,\eta_n)=1$。若有任何闭正形式延拓 $Q$，a) 用于同一列会推出 $Q(\eta_n,\eta_n)\to0$，矛盾。取 $Q=q$ 也排除了 $q$ 本身的闭性。

---
