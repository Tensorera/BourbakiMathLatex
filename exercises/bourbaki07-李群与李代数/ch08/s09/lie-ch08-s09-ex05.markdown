## 题面

**第 5 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

a) 令 $\alpha \in \mathrm{R}, x \in \mathfrak{g}^{\alpha}, y \in \mathfrak{g}^{-\alpha}$，且 E 为 $\mathfrak{g}$-模。证明对所有 $\lambda \in \mathrm{P}$，

$$
\operatorname{Tr} ((x y) _ {\mathrm{E}} | \mathrm{E} ^ {\lambda}) = \operatorname{Tr} ((x y) _ {\mathrm{E}} | \mathrm{E} ^ {\lambda + \alpha}) + \lambda ([ x, y ]) \dim \mathrm{E} ^ {\lambda}.
$$

推出

$$
\sum_ {\lambda \in P} \lambda ([ x, y ]) \dim E ^ {\lambda}. e ^ {\lambda} = (1 - e ^ {- \alpha}) \sum_ {\lambda \in P} \operatorname{Tr} ((x y) _ {E} | E ^ {\lambda}). e ^ {\lambda}.
$$

**b)** 在 $\mathfrak{h}^*$ 上取一个非退化的 W-不变对称双线性形式 $\langle ,\rangle$。令 $\Delta$ 为向量空间 $k[\mathrm{P}]$ 的自同态，使得对所有 $\Delta(e^{\mu}) = \langle \mu ,\mu \rangle e^{\mu}$，都有 $\mu \in \mathrm{P}$；若 $a,b\in k[\mathrm{P}]$，置

$$
\Delta^ {\prime} (a, b) = \Delta (a b) - a \Delta (b) - b \Delta (a).
$$

证明

$$
\Delta (\mathrm{J} (e ^ {\mu})) = \langle \mu , \mu \rangle \mathrm{J} (e ^ {\mu}) \quad \text { for } \mu \in \mathrm{P},
$$

$$
\Delta^ {\prime} (e ^ {\lambda}, e ^ {\mu}) = 2 \langle \lambda , \mu \rangle e ^ {\lambda + \mu} \quad \mathrm{for} \lambda , \mu \in \mathrm{P},
$$

$$
\Delta^ {\prime} (a b, c) = a \Delta^ {\prime} (b, c) + b \Delta^ {\prime} (a, c) \quad \text { for } a, b, c \in k [ P ].
$$

$c)$ 令 $\lambda \in \mathrm{P}_{++}$，$c_{\lambda} = \operatorname{ch}(\operatorname{E}(\lambda))$ 且 $d = \mathrm{J}(e^{\rho})$。证明

$$
\Delta (c _ {\lambda} d) = \langle \lambda + \rho , \lambda + \rho \rangle c _ {\lambda} d.
$$

（使用 $a$、$b$、§6命题7的推论，以及第VI章§3第3节的公式 (3)。）

$d)$ 由上述结果和§7第2节命题5 (iii) 推出 H. Weyl 公式的另一种证明。

**e)** 对所有 $\lambda \in \mathfrak{h}^*$，置 $\dim \mathrm{E}^{\lambda} = m(\lambda)$。由 $a$ 推出

$$
\begin{array}{c} \operatorname{Tr} ((x y) _ {\mathrm{E}} | \mathrm{E} ^ {\lambda}) = \sum_ {i = 0} ^ {+ \infty} (\lambda + i \alpha) ([ x, y ]) m (\lambda + i \alpha) \\ \sum_ {i = - \infty} ^ {+ \infty} (\lambda + i \alpha) ([ x, y ]) m (\lambda + i \alpha) = 0. \end{array}
$$

$f)$ 令 $\langle\cdot,\cdot\rangle$ 为 $\mathfrak{g}$ 上的非退化不变对称双线性形式，其在 $\mathfrak{h}$ 上的限制是上面所选形式的逆。令 $\Gamma$ 为相应的 Casimir 元。假设 E 是单的；置 $\Gamma_{\mathrm{E}}=\gamma.1$，其中 $\gamma\in k$。利用 $e$ 和§2第3节命题6，证明

$$
\gamma m (\lambda) = \langle \lambda , \lambda \rangle m (\lambda) + \sum_ {\alpha \in \mathrm{R}} \sum_ {i = 0} ^ {+ \infty} \langle \lambda + i \alpha , \alpha \rangle m (\lambda + i \alpha)
$$

对所有 $\lambda \in \mathfrak{h}^*$，并进而证明

$$
\begin{array}{l} \gamma m (\lambda) = \langle \lambda , \lambda \rangle m (\lambda) + \sum_ {\alpha \in \mathrm{R} _ {+}} m (\lambda) \langle \lambda , \alpha \rangle + 2 \sum_ {\alpha \in \mathrm{R} _ {+}} \sum_ {i = 1} ^ {+ \infty} m (\lambda + i \alpha) \langle \lambda + i \alpha , \alpha \rangle \\ = \langle \lambda , \lambda + 2 \rho \rangle m (\lambda) + 2 \sum_ {\alpha \in \mathrm{R} _ {+}} \sum_ {i = 1} ^ {+ \infty} m (\lambda + i \alpha) \langle \lambda + i \alpha , \alpha \rangle . \end{array}
$$

$g)$ 继续假设 E 是单的；令 $\omega$ 为其最高权。由 $f)$ 推出，对所有 $\lambda \in \mathfrak{h}^*$，

$$
(\langle \omega + \rho , \omega + \rho \rangle - \langle \lambda + \rho , \lambda + \rho \rangle) m (\lambda) = 2 \sum_ {\alpha \in \mathrm{R} _ {+}} \sum_ {i = 1} ^ {+ \infty} m (\lambda + i \alpha) \langle \lambda + i \alpha , \alpha \rangle .
$$

（回忆由§7的命题5，若 $\langle\omega+\rho,\omega+\rho\rangle>\langle\lambda+\rho,\lambda+\rho\rangle$ 是 E 的不同于 $\lambda$ 的权，则 $\omega$。因此，上式给出了逐步计算 $m(\lambda)$ 的方法。） $^{18}$

## 解答

---
