## 题面

设 $\mathbf{f}$ 是 $\mathrm{I} = [a, b] \subset \mathbf{R}$ 上的规则向量函数，$\mathbf{u}$ 是 $\mathbf{f}$ 在 $\mathrm{I}$ 上的一个原函数，$\mathrm{D}$ 是包含 $\mathbf{u}(\mathrm{I})$ 的闭凸集。证明：若 $g$ 是 $\mathrm{I}$ 上的实单调函数，则

$$
\int_ {a} ^ {b} \mathbf {f} (t) g (t) d t = (\mathbf {u} (b) - \mathbf {c}) g (b) + (\mathbf {c} - \mathbf {u} (a)) g (a)
$$

其中 $\mathbf{c}$ 属于 D（化为 $g$ 是单调阶梯函数的情形）。由此推出：若 $f$ 是 I 上的实规则函数，则存在一个 $c \in \mathrm{I}$，使得

$$
\int_ {a} ^ {b} f (t) g (t) d t = g (a) \int_ {a} ^ {c} f (t) d t + g (b) \int_ {c} ^ {b} f (t) d t
$$

（“第二中值定理”）。

## 解答

先令 \(g\) 为单调阶梯函数。若 \(g(a)=g(b)\)，\(g\) 恒定，取 \(D\) 中任一点即可。否则把 \(g\) 的跳跃均记在相应分点 \(t_j\)，包括从端点值到内侧极限的变化。记有符号的跳跃为 \(\delta_j\)，其和为 \(g(b)-g(a)\)，且各 \(\delta_j\) 同号。积分可写成
\[
g(a)(u(b)-u(a))+\sum_j\delta_j(u(b)-u(t_j)).
\]
因此取 \(c=\sum_j \delta_ju(t_j)/(g(b)-g(a))\) 即可，它是 \(u(t_j)\) 的凸组合。

一般将单调 \(g\) 在值域上作分层量化，得单调阶梯函数 \(g_n\to g\) 一致收敛，并可保留两端值。当两端值不等，公式所给的 \(c_n\) 由公式唯一确定，由积分收敛而有极限，且由 \(D\) 闭得到 \(c\in D\)。实值时，连续 \(u\) 的值域 \(u(I)\) 自身为闭区间，故可用 \(D=u(I)\)，再取 \(t_0\in I\) 使 \(u(t_0)=c\)。用原函数的积分增量即得所给等式。

---
