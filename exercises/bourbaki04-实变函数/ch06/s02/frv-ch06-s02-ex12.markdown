## 题面

对每个多项式 $\mathbf{Q}$ （具有实系数且满足 $\mathrm{Q}(0) = \mathrm{Q}(1)$ 的），用 $\tilde{\mathbf{Q}}$ 表示 $\mathbf{R}$ 上满足下列条件的连续函数：$\tilde{\mathbf{Q}}(x) = \mathbf{Q}(x)$ （对 $0 \leqslant x \leqslant 1$ ），且 $\tilde{\mathbf{Q}}(x + 1) = \tilde{\mathbf{Q}}(x)$ （对每个 $x \in \mathbf{R}$ ）。

a) 对每个整数 $m \geqslant 2$ ，伯努利多项式 $B_{m}$ 是唯一的实系数多项式 Q ：次数为 m 、首项系数为 1 ，满足 $\int_{0}^{1} Q(x) dx = 0$ 、$Q(1) = Q(0)$ ，且使函数 $\tilde{Q}$ 在 R 上 m - 2 次可导并有连续的 $(m - 2)^{nd}$ 阶导数。（对 m 作递归论证。）

b) 证明：对 $m \geqslant 1$ ，

$$
\int_ {0} ^ {1} \mathrm{B} _ {m} (x) e ^ {- 2 \pi i n x} d x = \left\{ \begin{array}{c c c} 0 & \text {if} & n = 0 \\ - \frac {m !}{(2 \pi i n) ^ {m}} & \text {if} & n \neq 0 \end{array} \right. \text {on} \mathbf {Z}.
$$

\* c) 由 b) 推出：对 $0 \leqslant x \leqslant 1$ 和 $m \geqslant 2$ ，有

$$
\mathrm{B} _ {m} (x) = - \frac {m !}{(2 \pi i) ^ {m}} \sum_ {n \in \mathbf {Z} - \{0 \}} \frac {e ^ {2 \pi i n x}}{n ^ {m}}
$$

级数正规收敛。*

## 解答

a) 伯努利多项式首项系数为 $1$，且 $B_m'=mB_{m-1}$。对 $m\ge2$，$B_m(1)=B_m(0)$，而 $\int_0^1B_m=(B_{m+1}(1)-B_{m+1}(0))/(m+1)=0$。对 $0\le j\le m-2$，$B_m^{(j)}$ 是 $B_{m-j}$ 的常数倍，所以在两个端点也相等。这正使周期延拓具有所求连续导数。若有两个解，其差 $P$ 次数至多 $m-1$，各阶 $0,\ldots,m-2$ 端点值相同。如果次数 $d\ge1$，则 $P^{(d-1)}$ 是非恒定一次函数，端点值不可能相同。因此 $P$ 常数，由零积分知它为零。

b) 零频率情形由上述零积分（$m=1$ 时直接算 $B_1=x-1/2$）。当 $n\ne0$，记 $\lambda=2\pi i n$。对 $m=1$ 分部积分，边界项是 $-(B_1(1)-B_1(0))/\lambda=-1/\lambda$，剩余积分为零。当 $m\ge2$，端点相等使边界项为零，故第 $m$ 阶多项式的系数等于前一阶的系数乘 $m/\lambda$。迭代得 $-m!/\lambda^m$。

c) 因 $m\ge2$，题给级数各项的一致范数之和有限，故正规收敛到一个连续的周期函数。逐项积分取得的傅里叶系数与 b) 相同。由连续周期函数的傅里叶系数唯一性（例如对差函数取 Fejér 平均）可知它就是 $B_m$ 的周期延拓。

---
