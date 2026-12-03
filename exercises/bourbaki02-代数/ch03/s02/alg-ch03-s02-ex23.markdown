## 题面

设 K 为一个交换域；证明不存在形式幂级数 $u(\mathbf{X}, \mathbf{Y}) \in \mathbf{K}[[\mathbf{X}, \mathbf{Y}]]$ 使得，对于某个整数 $m > 0$ ,

$$
(\mathrm{X} + \mathrm{Y}) u (\mathrm{X}, \mathrm{Y}) = \mathrm{X} ^ {m} \mathrm{Y} ^ {m}.
$$

## 解答

代换 $X\mapsto X$、$Y\mapsto-X$ 给出 $K[[X,Y]]\to K[[X]]$ 的环同态。它对形式级数有定义，因为得到 $X^d$ 的系数时只用到总次数为 $d$ 的有限多项，并且乘法逐次可由有限和核对。若题中等式成立，应用此同态，左边为零，右边为 $(-1)^mX^{2m}$。后者的系数 $(-1)^m$ 在域 $K$ 中非零，即使特征为 $2$ 也是如此。矛盾，所以不存在这样的 $u$。

---
