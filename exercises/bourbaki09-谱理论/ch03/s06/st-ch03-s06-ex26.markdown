## 题面

我们沿用前面的记号与假设，并另外假设条件 (iv) 成立。

**a)** 设 $\lambda \in \mathrm{U}_f$ 。我们定义一个序列 $(x_n)_{n \in \mathbf{N}}$ ：$x_0 = 0$ 且 $x_{n+1} = \lambda u(x_n) + f$ （对所有 $n \in \mathbf{N}$ ）。它递增且上有界；我们有 $x_n \in \mathring{\mathrm{C}}$ （对 $n \geqslant 1$ ）。

**b)** 由条件 (iv)，序列 $(x_{n})$ 收敛；用 $x(\lambda)$ 表示它的极限。证明 $x(\lambda) \in \mathring{\mathrm{C}}$ 与 $x(\lambda) = \lambda u(x(\lambda)) + f$ 。

**c)** 设 $\lambda \in \mathrm{U}_f$ ，并设 $y \in \mathrm{C}$ 满足 $y \succcurlyeq_{\mathrm{C}} \lambda u(y) + f$ ；由 $x_0 = y$ 、$x_{n+1} = \lambda u(x_n) + f$ 所定义的序列是递减的，取值于 C 中，其极限 $x$ 满足方程 $x = \lambda u(x) + f$ 。

$d)$ $\mathrm{U}_{f}$ 在 $\mathbf{R}_{+}$ 中的上确界不属于 $\mathrm{U}_{f}$ 。

**e)** $U_{g} = U_{f}$ 对所有 $g \in \mathring{C}$ 成立（对每个 $\lambda \in U_{f}$ ，设 $x \in C$ 满足 $x \succsim_{C} \lambda u(x) + f$ ；则存在 M > 0 使得 y = Mx 满足 $y \succsim_{C} \lambda u(y) + g$ 。） f) 设 $\lambda \leqslant \mu$ 是实数。设 $x$ 是方程 $y = \lambda u(y) + f$ 的一个下解，设 $x'$ 是方程 $y = \mu u(y) + f$ 的一个上解。则 $x \preccurlyeq_{C} x'$ 。（证明由 $\varepsilon \in [0,1]$ （使 $\varepsilon x \preccurlyeq_{C} x'$ ）组成的集与 [0,1] 重合。）

**f)** 若 C 是尖锥，则对每个 $\lambda \in \mathrm{U}_f$ ，存在唯一的元素 $x \in \mathring{\mathrm{C}}$ 使得 $x = \lambda u(x) + f$ 。

$h$ ) 设 $\mu\in\mathbf{R}_{+}$ 满足 $f\preccurlyeq_{\mathrm{C}}\mu u(f)$ 。则 $\mu\notin\mathrm{U}_{f}$ 。（序列 $(x_{n})_{n\in\mathbf{N}}$ （由 $x_{0}=0$ 与 $x_{n+1}=\mu u(x_{n})+f$ 定义）满足 $x_{n+1}-x_{n}\succcurlyeq_{\mathrm{C}}f$ （对所有 $n\in\mathbf{N}$ ）。）特别地，区间 $\mathrm{U}_{f}$ 有界。此后我们用 $\lambda_{\mathrm{m}}$ 表示 $\mathrm{U}_{f}$ 的上确界。

**i)** 设 $z \in \mathrm{C} - \{0\}$ 与 $\mu \in \mathbf{R}_+$ 满足 $\mu u(z) \succsim_{\mathrm{C}} z$ 。则 $\lambda_{\mathrm{m}} \leqslant \mu$ ，从而

$$
\lambda_ {\mathrm{m}} \leqslant \inf _ {z \in \mathrm{C} - \{0 \}} \inf \{\mu \mid z \leqslant \mu u (z) \}.
$$

**j)** 映射 $\lambda \mapsto x(\lambda)$ （其中 $x(\lambda)$ 在问题 $a$ 中定义）是递增的。

$k)$ 映射 $\lambda \mapsto x(\lambda)$ 当 $\lambda$ 趋于 $\lambda_{\mathrm{m}}$ 时没有极限。更确切地说，若 $(\lambda_n)_n$ 是 $\mathrm{U}_f$ 中趋于 $\lambda_{\mathrm{m}}$ 的一个序列，则序列 $(x(\lambda_n))_n$ 不收敛。

## 解答

以下有关非零正量的严格比较按尖锥 $C\cap(-C)=\{0\}$ 理解。若无尖性，诸如 h) 的有界性会失效（例如取全空间为锥）。

a) 记 $T_\lambda(x)=\lambda u(x)+f$。从零开始，$x_1=f\ge0$，单调性递推得 $x_{n+1}\ge x_n$。任一上解 $y$ 比所有 $x_n$ 大，由同一递推。各 $x_n\ge f$（$n\ge1$），因 $f$ 内点且 $C+\operatorname{int}C\subset\operatorname{int}C$，故 $x_n$ 是内点。

b) 由 (iv) 收敛。闭锥使极限仍 $\ge f$，连续性使它等于 $T_\lambda(x(\lambda))$，故是所求内点。

c) 以任意上解为起点，首次迭代下降，此后用单调性重复，各项仍在 $C$，由 (iv) 得极限并传递方程。

d) 若 $\lambda\in U_f$，取 b) 的解 $x$。对足够小的 $\delta>0$，$f-\delta u(x)\ge f/2$。这使 $x$ 成为参数 $\lambda+\delta$、强迫项 $f/2$ 的上解。乘以 2 即为强迫项 $f$ 的上解，所以有限上确界不能属于 $U_f$。

e) 如 $y\ge\lambda u(y)+f$，由习题 25 a) 取 $M$ 使 $Mf\ge g$。正齐次给 $My\ge\lambda u(My)+g$。交换 $f,g$ 即得相等。

比较小问) 对 $0\le\lambda\le\mu$，上解 $x'$ 至少为 $f$。令 $\theta$ 为 $[0,1]$ 中满足 $\theta x\le x'$ 的最大值，它存在且集合包含零。若 $\theta<1$，单调性及上下解条件给
$$
x'\ge\mu u(x')+f\ge\theta\lambda u(x)+f\ge\theta x+(1-\theta)f.
$$
因 $f$ 内点，仍可把 $\theta$ 增大一点，矛盾。故 $x\le x'$。题面此处应限制参数非负，因为迭代单调性用到了这一点。

唯一性小问) 两个解分别为对方的上下解，故双向比较；尖锥给相等。

h) 若 $\mu u(f)\ge f$，通过齐次、单调递推得迭代值 $x_n\ge nf$。若有上解 $y$，则 $y\ge nf$ 对所有 $n$，除以 $n$ 取极限得 $-f\in C$，与尖性矛盾。$u(f)$ 是内点，故习题 25 a) 保证存在满足条件的 $\mu$。不需要提示中所写的差分不等式。

i) 若 $z\le\mu u(z)$，则参数 $\lambda\ge\mu$ 时，每个 $t z$ 都是下解，因为 $f\in C$。若有上解，比较小问迫使它支配所有 $tz$，除以 $t$ 取极限与尖性矛盾。因此 $\lambda_m\le\mu$，再取两个下确界。

j) 直接在从零开始的迭代中对两个参数比较，再取极限。k) 若 $x(\lambda_n)$ 收敛且 $\lambda_n\to\lambda_m$，传到极限给 $\lambda_m$ 的解，与 d) 冲突。

---
