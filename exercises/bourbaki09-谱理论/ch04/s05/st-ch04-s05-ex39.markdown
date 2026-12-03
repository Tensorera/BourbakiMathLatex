## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 $n \geqslant 1$ 为整数。我们在 $\mathbf{R}^n$ 上配备勒贝格测度。

设 v 为 $R^{n}$ 上局部平方可积的正函数。我们用 $\Delta$ 表示 $\mathcal{D}(\mathbf{R}^{n})$ 上或 $\mathcal{D}'(\mathbf{R}^{n})$ 上的拉普拉斯算子，它由下式定义

$$
\Delta (f) = - \sum_ {i = 1} ^ {n} \partial_ {i} ^ {2} f.
$$

设 D 为 $L^{2}(\mathbf{R}^{n})$ 上以 $\mathcal{D}(\mathbf{R}^{n})$ 为定义域的部分算子，它满足

$$
\mathrm{D} (\varphi) = \Delta (\varphi + v \varphi).
$$

**a)** 部分算子 D 对称且正。

**b)** 设 $u \in \text{dom}(D^{*})$ 满足 $D^{*}u + u = 0$ 。我们有 $\Delta(u) + u = 0$ ，其中 $u \in \text{L}^{2}(\mathbf{R}^{n})$ 的拉普拉斯算子是在广义函数意义下计算的。

**c)** 广义函数 $\Delta(u)$ 与 $(v+1)u$ 是局部可积函数，且广义函数 $-\Delta(u)$ 是正的。（利用 IV 第 344 页习题 32。）

**d)** 我们有 u = 0。（把 $|u|$ 用无穷次可微函数 $w_{\varepsilon}$ 通过卷积正则化，使得 $\Delta(w_{\varepsilon}) \geqslant 0$ ，并应用上一问题。） e) 部分算子 D 是本质自伴的。

## 解答

法文原版 IV.370 的括号也排成 $D\varphi=\Delta(\varphi+v\varphi)$。这一般不定义以 $C_c^\infty$ 为定义域的 $L^2$ 算子，例如 $v=1+1_{[0,\infty)}$ 时，分布二阶导数通常含 Dirac 分布。即使 $v$ 光滑，$\Delta m_{1+v}$ 一般也不对称，因为其在测试函数上的形式伴随为 $m_{1+v}\Delta$。各小问一致对应的算子是 $D\varphi=\Delta\varphi+v\varphi$，以下证明这一版本。

**(a)** $v$ 局部平方可积，故 $v\varphi\in L^2$。由分部积分和 $v$ 为实非负，
$$
\langle\varphi,D\varphi\rangle=\|\nabla\varphi\|_2^2+\int v|\varphi|^2\ge0 ,
$$
且两项满足对称性。

**(b)** 若 $u\in\ker(D^*+1)$，用任意测试函数检验，得到分布等式
$$
\Delta u+(v+1)u=0
$$
（题面漏写 $vu$）。

**(c)** 局部 Cauchy–Schwarz 给出 $vu\in L^1_{\rm loc}$，所以 $\Delta u=-(v+1)u$ 也局部可积。需要正性的分布是 $-\Delta|u|$，并非 $-\Delta u$。Kato 不等式给出
$$
-\Delta |u|\ \ge\ \operatorname{Re}\big[\operatorname{sgn}(\bar u)(-\Delta u)\big]
=(v+1)|u|\ge0 .
$$
其中零点处令符号为零。该不等式可先对平滑的 $u$ 用凸函数 $\sqrt{|u|^2+\delta^2}$ 的链式法则得到，再对原 $u$ 作卷积正则化。固定 $\delta>0$ 时，凸函数梯度有界而连续，$u$ 及 $\Delta u$ 的正则化都在局部 $L^1$ 收敛，故可传到分布极限。最后令 $\delta\downarrow0$ 得上式。

**(d)** 取非负近似恒等核 $\rho_\varepsilon$，令 $w_\varepsilon=\rho_\varepsilon*|u|$。则 $w_\varepsilon$ 非负、光滑、在 $L^2$ 内，且 $-\Delta w_\varepsilon\ge0$。按 $\Delta$ 的正号约定，这表示 $w_\varepsilon$ 次调和。因此球平均值不等式给出
$$
w_\varepsilon(x)\le |B_R|^{-1}\int_{B_R(x)}w_\varepsilon
\le |B_R|^{-1/2}\|w_\varepsilon\|_2\longrightarrow0 .
$$
故各 $w_\varepsilon=0$，让 $\varepsilon\downarrow0$ 得 $u=0$。

**(e)** 因 $D$ 正对称，$\|(\bar D+1)x\|\ge\|x\|$，其像闭。像的正交补为 $\ker(D^*+1)=0$，故 $\bar D+1$ 满射。对 $y\in\operatorname{dom}D^*$，取 $x\in\operatorname{dom}\bar D$ 使 $(\bar D+1)x=(D^*+1)y$，则 $y-x\in\ker(D^*+1)=0$。故 $\bar D=D^*$，即 $D$ 本质自伴。

---
