## 题面

设 $\mathbf{f}$ 是定义在开区间 $\mathrm{I} \subset \mathbf{R}$ 上、取值于赋范空间 $\mathrm{E}$ 的向量函数。

令 $\Delta \mathbf{f}(x; h_1) = \mathbf{f}(x + h_1) - \mathbf{f}(x)$，然后归纳地定义

$$
\Delta^ {p} \mathbf {f} (x; h _ {1}, h _ {2}, \dots , h _ {p - 1}, h _ {p}) = \Delta^ {p - 1} \mathbf {f} (x + h _ {p}; h _ {1}, \dots , h _ {p - 1}) - \Delta^ {p - 1} \mathbf {f} (x; h _ {1}, \dots , h _ {p - 1});
$$

这些函数对每个 $x \in I$ 都有定义（当诸 $h_{i}$ 充分小时）。

a) 若函数 $\mathbf{f}$ 是 $n$ 次可导的（在点 $x$ 处；从而是 $n - 1$ 次可导的，在 $x$ 的一个邻域上），则有

$$
\lim_{\substack{(h_{1},\ldots ,h_{n})\to (0,\ldots ,0)\\ h_{1}h_{2}\ldots h_{n}\neq 0}}\frac{\varDelta^{n}\mathbf{f}(x;h_{1},\ldots,h_{n})}{h_{1}h_{2}\ldots h_{n}} = \mathbf{f}^{(n)}(x)
$$

（对 n 作归纳论证，并使用中值定理）。

b) 若 $\mathbf{f}$ 在区间 I 上 $n$ 次可导，则有

$$
\begin{array}{l} \left\| \Delta^ {n} \mathbf {f} (x; h _ {1}, \ldots , h _ {n}) - \mathbf {f} ^ {(n)} (x _ {0}) h _ {1} h _ {2} \ldots h _ {n} \right\| \\ \leqslant | h _ {1} h _ {2} \ldots h _ {n} | \sup \left\| \mathbf {f} ^ {(n)} (x + t _ {1} h _ {1} + \dots + t _ {n} h _ {n}) - \mathbf {f} ^ {(n)} (x _ {0}) \right\| \end{array}
$$

其中上确界是对 $(t_i)$（满足 $0 \leqslant t_i \leqslant 1$，对 $1 \leqslant i \leqslant n$）所成的集取的（同样方法）。

c) 若 $f$ 是在 I 上 $n$ 次可导的实函数，则有

$$
\Delta^ {n} f (x; h _ {1}, h _ {2}, \dots , h _ {n}) = h _ {1} h _ {2} \dots h _ {n} f ^ {(n)} (x + \theta_ {1} h _ {1} + \dots + \theta_ {n} h _ {n})
$$

其中诸数 $\theta_{i}$ 属于 [0, 1]（同样方法，利用 I, p.~22 的推论）。

## 解答

各差分算子交换。对实函数，固定其他步长，把一项差分除以其非零步长，用一维中值定理可换成在介于两端之点处的一阶导数，其余尚未使用的差分保留。递归应用到同样方式得到的导数差分，每个选出的点又只沿本步长行进了一个 $0\le\theta_i\le1$ 的比例。这给出 **c)**，负步长也适用；若有零步长，两边均零。

**b)** 把 $f$ 换成 $f(t)-(t-x)^n f^{(n)}(x_0)/n!$。该减项的 $n$ 阶差分正好是 $f^{(n)}(x_0)\prod_i h_i$，可由差分降次数和最高次项逐步相乘核对。对每个范数至多一的实线性型，在标量化的差分上应用 c)，由中间点位于题给参数范围得到所需上界。再用 Hahn–Banach 的范数表示取上确界。

**a)** 在只知 $f^{(n-1)}$ 于 $x$ 可导时，不需估计邻近点的 $f^{(n)}$。取绝对值最大的步长 $h$ 暂时保留，对其余 $n-1$ 次差分按 c) 的办法应用标量中值定理。所得商为 $\ell((f^{(n-1)}(z+h)-f^{(n-1)}(z))/h)$，其中 $\| \ell\|\le1$，且 $|z-x|\le(n-1)|h|$。写
$$
f^{(n-1)}(x+s)=f^{(n-1)}(x)+s f^{(n)}(x)+o(|s|).
$$
因 $z,z+h$ 与 $x$ 相距至多 $n|h|$，该内商与 $f^{(n)}(x)$ 的差在范数内一致为 $o(1)$，不依赖中值点和 $\ell$。再次用范数表示，即得向量商的极限。$n=1$ 正是导数定义，也可由此证明取 $z=x$。

---
