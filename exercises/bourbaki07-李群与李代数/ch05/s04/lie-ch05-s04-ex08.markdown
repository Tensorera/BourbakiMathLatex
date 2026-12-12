## 题面

**第 8 题**

在下面的习题中，(W, S) 表示一个 Coxeter 系统。我们假设 S 是有限的；它的基数称为 (W, S) 的秩。我们把 W 与 $\mathbf{GL}(\mathbf{E})$ 的一个子群借助 $\sigma$ 等同起来（cf.~nos. 3 与 4）。

设 $s \in S$，$w \in W$。证明：若 $l(ws) > l(w)$，则元素 $w(e_s)$ 是系数 $\geqslant 0$ 的、诸 $e_t$（$t \in S$）的线性组合；证明：若 $l(ws) < l(w)$，则 $w(e_s)$ 是系数 $\leqslant 0$ 的、诸 $e_t$ 的线性组合。（把 no. 4 的性质 $(\mathbf{P}_n)$ 应用于 $w^{-1}$，并用对偶性论证。）

## 解答

对每个 \(x^*\in C\)，有 \(\langle x^*,we_s\rangle=\langle w^{-1}x^*,e_s\rangle\)。因为 \(\ell(sw^{-1})=\ell(ws)\)、\(\ell(w^{-1})=\ell(w)\)，由 no. 4 的符号性质，前式在 \(\ell(ws)>\ell(w)\) 时为正，在相反情形为负。闭锥 \(\overline C\) 的对偶锥是非负线性组合 \(\sum_t\mathbb R_{\ge0}e_t\)：等价地，令 \(x^*\) 趋于各对偶基向量即可读出各坐标。因此得到两个情形的系数符号。

---
