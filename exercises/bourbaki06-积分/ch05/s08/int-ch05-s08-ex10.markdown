## 题面

设 $\mathbf{T}$ 与 $\mathbf{X}$ 为两个局部紧空间，$\lambda$ 为 $\mathbf{T}$ 上的正测度，$\mu$ 为 $\mathbf{X}$ 上的有界正测度且 $\mu(\mathbf{X}) = 1$。设 $f$ 为一个 $> 0$ 的数值函数（在 $\mathbf{T} \times \mathbf{X}$ 的每点），它与 $\log f$ 都关于测度 $\lambda \otimes \mu$ 可积。证明不等式

$$
\log \left(\int \exp (\int \log f d \mu) d \lambda\right) \leqslant \int (\log \int f d \lambda) d \mu
$$

并证明：除非 $f$ 等价于形如 $g \otimes h$ 的函数，否则等式不可能成立（对每个 $t \in \mathrm{T}$，对函数 $x \mapsto f(t,x) / (\int f(t,x)d\lambda (t))$ 应用几何平均不等式（Ch. IV, §6, 习题 7 d））。

## 解答

---
