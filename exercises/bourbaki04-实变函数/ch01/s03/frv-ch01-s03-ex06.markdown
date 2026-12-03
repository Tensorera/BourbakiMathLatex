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

---
