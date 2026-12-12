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

**a)** 算子 $y$ 把 $E_{\lambda+\alpha}$ 送到 $E_\lambda$，$x$ 反向。矩形矩阵的两个乘积迹相同，故 $\operatorname{Tr}(yx|E_\lambda)=\operatorname{Tr}(xy|E_{\lambda+\alpha})$。加上括号 $[x,y]$ 在 $E_\lambda$ 上的标量，得到第一式。用 $e^\lambda$ 加总并在第二个迹换指标，得第二式。

**b)** $J$ 是带符号的 Weyl 和，$\Delta$ 因二次型 Weyl 不变而与之交换。对两个单项式，展开 $\|\lambda+\mu\|^2-\|\lambda\|^2-\|\mu\|^2$ 得 $2\langle\lambda,\mu\rangle$。对第三个乘积用该双线性式，对基单项式得 Leibniz 恒等式，再双线性延拓。

**e)** 沿 $\lambda+i\alpha$ 从任一项向上把 a) 的迹差式相加，末尾为零，得到第一式。由足够负的起点再加，即得到整个双向权串的和为零。

**f)** 取相互对偶的 Cartan 基，并取互对偶的根向量 $x_\alpha,y_{-\alpha}$。不变型给 $[x_\alpha,y_{-\alpha}]$ 对应于 $\alpha$。于是 Casimir 在 $E_\lambda$ 上取迹时，Cartan 项为 $\|\lambda\|^2m(\lambda)$，每条根的项由 e) 给出，得第一个公式。用双向串和为零把负根项改写为同一正根上从 $i=1$ 开始的和。将 $i=0$ 项对所有正根相加，等于 $\langle\lambda,2\rho\rangle m(\lambda)$，即第二、三式。

**g)** 在最高权 $\omega$ 处，f) 的末项为零，故 $\gamma=\|\omega+\rho\|^2-\|\rho\|^2$。代回 f) 即为递推。对正定型，若 $\lambda\ne\omega$ 是权，则 $\lambda$ 位于 $W\omega$ 的凸包。二次型在全凸包的最大值只能在极点取得，且占优的严格正 $\rho$ 使 $\|\lambda+\rho\|^2$ 在 Weyl 轨道中只于 $\omega$ 达到最大。因此其余权可按下降高度逐步求出重数。

**c)** 写 $\nabla(e^\mu)=\mu e^\mu$，于是 $\Delta'(a,b)=2\langle\nabla a,\nabla b\rangle$。由分母公式，
$$
\frac{\nabla d}{d}=\rho+\sum_{\alpha>0}\frac{e^{-\alpha}}{1-e^{-\alpha}}\alpha,
\qquad
\Delta(d)=\|\rho\|^2d.
$$
在逐正根向下的形式展开中，f) 的最后一式等价于
$$
\Delta c_\lambda+2\left\langle\nabla c_\lambda,\frac{\nabla d}{d}\right\rangle=\gamma c_\lambda,
$$
因为 $\sum_{i\ge1}e^{-i\alpha}\langle\nabla c_\lambda,\alpha\rangle$ 在 $e^\mu$ 的系数正是 f) 的内和。乘 $d$，由 b) 与 g) 的 Casimir 标量得 $\Delta(c_\lambda d)=\|\lambda+\rho\|^2c_\lambda d$。

**d)** 取正定 Weyl 型检验。$c_\lambda d$ 是交替元，最高项 $e^{\lambda+\rho}$ 系数一，全部指数都在 $\lambda+\rho-Q_+$ 内。交替元按正则占优权的 $J(e^\eta)$ 唯一展开。若 $\eta$ 是其中另一正则占优权，则 $\lambda+\rho-\eta$ 是非零正根和，且 $\lambda+\rho+\eta$ 严格占优，所以 $\|\eta\|^2<\|\lambda+\rho\|^2$。c) 的特征值方程排除了它。于是 $c_\lambda d=J(e^{\lambda+\rho})$。

---
