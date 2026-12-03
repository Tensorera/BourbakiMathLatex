## 题面

设 $I = [a, b]$ 是 R 的一个紧区间。对每个连续函数 $f: I \to C$ 和每个 $y \in I$，令

$$
\mathrm{V} (f) (y) = \int_ {a} ^ {y} f (x) d x.
$$

证明从 $\mathcal{C}(\mathrm{I})$ 到 $\mathcal{C}(\mathrm{I})$ 的线性映射 V 是紧的（“沃尔泰拉算子”）。

## 解答

对 $f\in C(I)$，有 $\|Vf\|_\infty\le(b-a)\|f\|_\infty$，故 $V$ 连续。若 $\|f\|_\infty\le1$，则
$$
|(Vf)(y)-(Vf)(z)|=\left|\int_z^y f(x)\,dx\right|\le |y-z|.
$$
于是单位球的像有一致上界，且一致等度连续。由 Arzelà–Ascoli 定理，此像在 $C(I)$ 中相对紧，故 $V$ 紧。

---
