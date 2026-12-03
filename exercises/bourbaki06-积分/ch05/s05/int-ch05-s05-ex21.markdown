## 题面

**a)** 设 $(f_n)$ 为 $\mathcal{L}^1$ 中函数的一个序列，满足：$1^\circ \liminf_{n \to \infty} f_n(t) \geqslant 0$ 在 T 中几乎处处成立；$2^\circ$ 对每个 $\varepsilon > 0$，存在 $\eta > 0$，使关系 $\mu^*(A) \leqslant \eta$ 蕴含 $\limsup_{n \to \infty} \int_A^* |f_n| d\mu \leqslant \varepsilon$；$3^\circ$ 对每个 $\varepsilon > 0$，存在一个可积集 B，使 $\int_{T-B} |f_n| d\mu \leqslant \varepsilon$ 对一切 $n$ 成立；$4^\circ \lim_{n \to \infty} \int f_n d\mu = 0$。证明序列 $(f_n)$ 平均收敛于 0。（注意，对每个 $\varepsilon > 0$，若 $C_m$ 为 $t \in T$ 中使 $f_n(t) \geqslant -\varepsilon$（对至少一个 $n \geqslant m$）成立的点所成之集，则序列 $(C_m)$ 递减且其交可忽略。）

**b)** 设 $(f_n)$ 为 $\mathcal{L}^1$ 中函数的一个序列，满足：$1^\circ$ 存在一个可积函数 $g$，使 $f_n \geqslant g$ 对一切 $n$ 成立；$2^\circ \liminf_{n \to \infty} f_n(t) \geqslant 0$ 几乎处处成立；$3^\circ \limsup_{n \to \infty} \int f_n d\mu \leqslant 0$。证明序列 $(f_n)$ 平均收敛于 0。（先证对每个可测集 A，$\liminf_{n \to \infty} \int_{A} f_n d\mu \geqslant 0$；然后注意，对每个可测集 A，

$$
\limsup _ {n \to \infty} \int f _ {n} d \mu \geqslant \limsup _ {n \to \infty} \int_ {\mathrm{A}} f _ {n} d \mu + \liminf _ {n \to \infty} \int_ {\mathrm{T-A}} f _ {n} d \mu .
$$

## 解答

---
