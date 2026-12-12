## 题面

设 G 是紧群，$\mu$ 是 G 上一个以 G 为支集的正测度，使得 $\mu*\mu=\mu$ 。证明 $\mu$ 是 G 的规范化 Haar 测度。（先证明 $\|\mu\|=1$ 。然后，若 $\mu$ 不是 G 的 Haar 测度，则存在一个函数 $f\in\mathcal{K}_{+}(G)$ 使得

$$
\int f (s) d \mu (s) \geqslant \int f (s t) d \mu (s)
$$

对所有 $t \in \mathbf{G}$ 成立，且 $\int f(s) d\mu(s) > \int f(st) d\mu(s)$ 对某个 $t$ 成立。证明这时有 $(\mu * \mu)(f) > \mu(f)$ 。

## 解答

由正性、全支承和幂等性，$m=\mu(G)>0$ 且 $m^2=m$，故 $m=1$。若 $\mu$ 不是 Haar 测度，就并非右平移不变，存在 $f_0\in\mathcal K_+(G)$ 使 $F(t)=\int f_0(st)\,d\mu(s)$ 非恒定。取最大值点 $t_0$ 并设 $f(s)=f_0(st_0)$。这时 $\int f(st)\,d\mu(s)=F(tt_0)\le F(t_0)=\mu(f)$，且严格不等式在某个非空开集成立。全支承给该开集正测度，故
$$
(\mu*\mu)(f)=\int F(tt_0)\,d\mu(t)<\mu(f),
$$
与幂等性矛盾。题末的大于号应为小于号。

---
