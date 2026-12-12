## 题面

设 $f$ 是 $n$ 次可导的实值有限函数（在点 $x_0$ 处），$\mathbf{g}$ 是 $n$ 次可导的向量函数（在点 $y_0 = f(x_0)$ 处）。设

$$
\begin{array}{l} f (x _ {0} + h) = a _ {0} + a _ {1} h + \dots + a _ {n} h ^ {n} + r _ {n} (h) \\ \mathbf {g} (y _ {0} + k) = \mathbf {b} _ {0} + \mathbf {b} _ {1} k + \dots + \mathbf {b} _ {n} k ^ {n} + \mathbf {s} _ {n} (k) \end{array}
$$

分别是 f 在点 $x_{0}$ 处与 g 在点 $y_{0}$ 处的 n 阶泰勒展开。证明 $n+1$ 项之和（指复合函数 $g \circ f$ 在点 $x_{0}$ 处的 n 阶泰勒展开中的）等于下列多项式中次数 $\leqslant n$ 的项之和

$$
\mathbf {b} _ {0} + \mathbf {b} _ {1} (a _ {1} h + \dots + a _ {n} h ^ {n}) + \mathbf {b} _ {2} (a _ {1} h + \dots + a _ {n} h ^ {n}) ^ {2} + \dots + \mathbf {b} _ {n} (a _ {1} h + \dots + a _ {n} h ^ {n}) ^ {n}.
$$

由此推出下面两个公式：

a) 

$$
\mathrm{D} ^ {n} (\mathbf {g} (f (x))) = \sum \frac {n !}{m _ {1} ! m _ {2} ! \dots m _ {q} !} \mathbf {g} ^ {(p)} (f (x)) \left(\frac {f ^ {\prime} (x)}{1 !}\right) ^ {m _ {1}} \dots \left(\frac {f ^ {(q)} (x)}{q !}\right) ^ {m _ {q}}
$$

其中求和取遍一切满足如下条件的正整数组 $(m_{i})_{1\leqslant i\leqslant q}$：

$$
m _ {1} + 2 m _ {2} + \dots + q m _ {q} = n
$$

其中 p 表示和 $m_{1} + m_{2} + \cdots + m_{q}$。

b) 

$$
\mathrm{D} ^ {n} (\mathbf {g} (f (x))) = \sum_ {p = 1} ^ {n} \frac {1}{p !}   \mathbf {g} ^ {(p)} (f (x)) \left(\sum_ {q = 1} ^ {p} \binom {p} {q} (- f (x)) ^ {p - q}   \mathrm{D} ^ {n} ((f (x)) ^ {q}\right).
$$

## 解答

记 $P(h)=\sum_{j=1}^n a_jh^j$。则 $k=f(x_0+h)-f(x_0)=P(h)+o(h^n)=O(h)$。代入 $g$ 的 Taylor 展开，因 $s_n(k)=o(k^n)$，初始余项是 $o(h^n)$；又每个固定幂满足 $k^p-P(h)^p=o(h^n)$。因此只保留 $\sum_{p=0}^n b_p P(h)^p$ 的次数不超过 $n$ 的项便得到所需 Taylor 多项式，由唯一性等于复合的 Taylor 多项式。

**a)** 用多项式定理提取 $h^n$ 的系数并乘 $n!$。对 $P^p$，选择次数 $j$ 的项 $m_j$ 次，计数为 $p!/\prod_jm_j!$，且 $\sum_jjm_j=n$、$\sum_jm_j=p$。代入 $b_p=g^{(p)}(f(x))/p!$、$a_j=f^{(j)}(x)/j!$ 得题式。求和指标应允许 $m_j=0$；例如 $g'\,f^{(n)}$ 一项只取 $m_n=1$。

**b)** 可等价地在固定基点 $x$ 把该截断展开写为 $\sum_{p=0}^n g^{(p)}(f(x))(f(x+h)-f(x))^p/p!$。在每个 $p$ 的项中，对 $h$ 求 $n$ 阶导数并置 $h=0$，此处 $f(x)$ 固定为常数。二项展开给出题中内和，$q=0$ 项及 $p=0$ 项为常数，$n\ge1$ 时不贡献。

---
