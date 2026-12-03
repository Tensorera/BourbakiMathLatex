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

---
