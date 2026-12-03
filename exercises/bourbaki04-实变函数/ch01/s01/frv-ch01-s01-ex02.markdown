## 题面

在区间 I = [0, 1] 上，我们归纳地定义一个连续实函数序列 $(f_{n})$ 如下：取 $f_{0}(x) = x$；对每个整数 $n \geqslant 1$，函数 $f_{n}$ 在 $3^{n}$ 个区间 $\left[\frac{k}{3^{n}}, \frac{k+1}{3^{n}}\right]$（对于 $0 \leqslant k \leqslant 3^{n}-1$）的每一个上都是仿射线性的；此外，取

$$
f _ {n + 1} \left(\frac {k}{3 ^ {n}}\right) = f _ {n} \left(\frac {k}{3 ^ {n}}\right)
$$

$$
f _ {n + 1} \left(\frac {k}{3 ^ {n}} + \frac {1}{3 ^ {n + 1}}\right) = f _ {n} \left(\frac {k}{3 ^ {n}} + \frac {2}{3 ^ {n + 1}}\right), f _ {n + 1} \left(\frac {k}{3 ^ {n}} + \frac {2}{3 ^ {n + 1}}\right) = f _ {n} \left(\frac {k}{3 ^ {n}} + \frac {1}{3 ^ {n + 1}}\right).
$$

证明序列 $(f_{n})$ 在 I 上一致收敛于一个连续函数，它在区间 ]0, 1[ 的任何点上都没有导数（有限的或无限的）（利用习题 1）。

## 解答

---
