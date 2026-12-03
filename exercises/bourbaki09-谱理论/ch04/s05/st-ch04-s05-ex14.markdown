## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 $n \in \{1, 2, 3\}$ 。我们用 $\Delta$ 表示 $\mathrm{L}^2(\mathbf{R}^n)$ 上的拉普拉斯算子，用 D 表示其定义域。它是一个正的部分算子。

**a)** 存在实数 $c \geqslant 0$ ，使对每个 $f \in D$ ，我们有

$$
\| f \| _ {\infty} \leqslant c (\| \Delta f \| + \| f \|).
$$

**b)** 对每个实数 $a > 0$ ，存在实数 $b \geqslant 0$ ，使对每个 $f \in \mathrm{D}$ ，我们有

$$
\| f \| _ {\infty} \leqslant a \| \Delta f \| + b \| f \|.
$$

（对 $x \mapsto f(\alpha x)$ 应用上一问题，其中 $\alpha \in \mathbf{R}_{+}^{*}$ 。）

**c)** 设 $g \in \mathcal{L}^{\infty}(\mathbf{R}^{n}) + \mathcal{L}^{2}(\mathbf{R}^{n})$ 。若 $g$ 是实值的，则部分算子 $\Delta + m_{g}$ 自伴。

**d)** 设 $\alpha$ 为满足 $0 \leqslant \alpha < n/2$ 的实数。设 N 为 $\mathbf{R}^n$ 上的欧几里得范数，$g$ 为 $\mathbf{R}^n$ 上由 $g(x) = 1/\mathrm{N}(x)^\alpha$ （$x \neq 0$ 时）与 $g(0) = 0$ 定义的函数。部分算子 $\Delta + m_g$ 自伴。

## 解答

**a)** 在 Fourier 表示中，$\Delta$ 乘以 $4\pi^2|\xi|^2$。若 $f\in D$，Cauchy–Schwarz 不等式给出
$$
\|\widehat f\|_1\le
\|(1+4\pi^2|\xi|^2)^{-1}\|_2
\|(1+4\pi^2|\xi|^2)\widehat f\|_2
\le c(\|f\|_2+\|\Delta f\|_2).
$$
第一个因子有限，因为 $n<4$。逆 Fourier 积分给出 $f$ 的有界连续代表，并且 $\|f\|_\infty\le\|\widehat f\|_1$，所以结论成立。

**b)** 令 $f_\alpha(x)=f(\alpha x)$，则
$$
\|f_\alpha\|_\infty=\|f\|_\infty,\quad
\|f_\alpha\|_2=\alpha^{-n/2}\|f\|_2,\quad
\|\Delta f_\alpha\|_2=\alpha^{2-n/2}\|\Delta f\|_2.
$$
将 a) 用于 $f_\alpha$，选择 $\alpha>0$ 足够小使 $c\alpha^{2-n/2}\le a$，然后取 $b=c\alpha^{-n/2}$。

**c)** 写 $g=g_\infty+g_2$，对 $f\in D$ 有
$$
\|m_g f\|_2\le\|g_\infty\|_\infty\|f\|_2+\|g_2\|_2\|f\|_\infty.
$$
由 b)，可取得相对界任意小，特别地取 $\|m_g f\|\le a_0\|\Delta f\|+b_0\|f\|$ 且 $a_0<1$。因 $g$ 实值，$m_g$ 在此定义域上对称。对 $t>0$，谱演算给出 $\|(\Delta\pm it)^{-1}\|\le1/t$ 与 $\|\Delta(\Delta\pm it)^{-1}\|\le1$，故 $t$ 充分大时 $\|m_g(\Delta\pm it)^{-1}\|<1$。Neumann 级数使 $1+m_g(\Delta\pm it)^{-1}$ 可逆，所以 $\Delta+m_g\pm it$ 都满射。对稠定对称算子，这两满射性蕴含自伴，于是 $\Delta+m_g$ 在 $D$ 上自伴。

**d)** 在 $\|x\|\ge1$ 部分，$g$ 有界；在 $\|x\|<1$ 部分，$\int_0^1 r^{n-1-2\alpha}\,dr<\infty$，故 $g$ 在该部分平方可积。由 c) 即得。

---
