## 题面

设 $\mathbf{f}$ 是向量函数，在区间 $[a, b] \subset \mathbf{R}$ 上连续可微，取值于完备赋范空间中。

a) 证明：对 $a \leqslant t \leqslant b$，有

$$
\mathbf {f} (t) = \frac {1}{b - a} \int_ {a} ^ {b} \mathbf {f} (x) d x + \int_ {a} ^ {b} \frac {x - a}{b - a} \mathbf {f} ^ {\prime} (x) d x + \int_ {t} ^ {b} \frac {x - b}{b - a} \mathbf {f} ^ {\prime} (x) d x.
$$

b) 推出不等式

$$
\| \mathbf {f} (t) \| \leqslant \frac {1}{b - a} \int_ {a} ^ {b} \| \mathbf {f} (x) \| d x + \int_ {a} ^ {b} \left\| \mathbf {f} ^ {\prime} (x) \right\| d x
$$

及

$$
\left\| \mathbf {f} \left(\frac {1}{2} (a + b)\right) \right\| \leqslant \frac {1}{b - a} \int_ {a} ^ {b} \| \mathbf {f} (x) \| d x + \frac {1}{2} \int_ {a} ^ {b} \left\| \mathbf {f} ^ {\prime} (x) \right\| d x.
$$

## 解答

a) 题面第一个含 \(f'\) 的积分，其上端点应为 \(t\)。例如取 \([a,b]=[0,1]\)、\(f(x)=x\)、\(t=0\)，所给右边为 \(1/2\)，左边为零。分部积分给出正确恒等式
\[
f(t)=\frac1{b-a}\int_a^b f(x)\,dx+
\int_a^t\frac{x-a}{b-a}f'(x)\,dx+
\int_t^b\frac{x-b}{b-a}f'(x)\,dx .
\]
具体地，两段分部积分的边界项为 \((t-a)f(t)/(b-a)\) 与 \((b-t)f(t)/(b-a)\)，其余项总和为负的平均值。向量函数的分部积分可由乘积求导后积分直接得到。

b) 两个积分核在各自区间绝对值至多为 \(1\)。在 \(t=(a+b)/2\) 时，两个上界都降至 \(1/2\)。分别取范数并用三角不等式得到所给两式。

---
