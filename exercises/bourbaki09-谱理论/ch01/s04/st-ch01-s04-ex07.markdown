## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

**a)** 设 B 为复 Banach 空间，j 为 B 中满足 $\|j\| = 1$ 的一点。对每个 $x \in B$，极限

$$
\lim_{\substack{\alpha \to 0\\ \alpha >0}}\frac{1}{\alpha} (\| j + \alpha x\| -1)
$$

存在。令 $\varphi(x)$ 为这个极限。

**b)** 设

$$
\psi (x) = \sup_{\substack{\varepsilon \in \mathbf{C}\\ |\varepsilon | = 1}}\varphi (\varepsilon x).
$$

函数 $\psi$ 是一个被 B 的范数所控制的半范数。我们有

$$
\psi (x) = \sup _ {f} | f (x) |,
$$

其中 $f$ 取遍 B 的对偶中满足 $\|f\| = f(j) = 1$ 的元素所成的集合。

**c)** 现在假设 B 是一个 Banach 代数，且 $j = 1$ 是 B 的单位元。我们有：

$$
\varphi (x) = \lim_{\substack{\alpha \to 0\\ \alpha >0}}\frac{1}{\alpha}\log (\| \exp (\alpha x)\|) = \sup_{\alpha >0}\frac{1}{\alpha}\log (\| \exp (\alpha x)\|).
$$

（注意 $\log(\|\exp((\alpha+\alpha')x)\|) \leqslant \log(\|\exp(\alpha x)\|) + \log(\|\exp(\alpha' x)\|).$。）

**d)** 利用 c)，证明 $\|\exp(\lambda x)\| \leqslant \exp(|\lambda|\psi(x))$。在由 $\lambda \mapsto \lambda^{-2} \exp(\lambda x)$ 所确定的圆周上积分 $|\lambda| = \varrho$，推出

$$
\| x \| \leqslant \varrho^ {- 1} \exp (\varrho \psi (x)),
$$

从而令 $\varrho = \psi(x)^{-1}$，得 $\|x\| \leqslant e\psi(x)$，其中 $e = \exp(1)$。

**e)** 对 B 的每个非零元素 $x$，存在线性形式 $f \in \mathrm{B}'$，使 $f(1) = \| f \| = 1$ 且 $f(x) \neq 0$。

## 解答

**a)** $t\mapsto\|j+tx\|$ 凸，故 $t>0$ 的割线斜率对 $t$ 非减。而 $|\|j+tx\|-1|\le t\|x\|$，所以右极限存在且有限。

**b)** 记 $D=\{f\in B':\|f\|=f(j)=1\}$，Hahn–Banach 保证它非空。每个 $f\in D$ 给出 $\|j+tx\|\ge1+t\operatorname{Re}f(x)$，故 $\varphi(x)\ge\sup_D\operatorname{Re}f(x)$。反过来，对小 $t>0$ 选 $\|f_t\|=1$ 使 $f_t(j+tx)=\|j+tx\|$。有
$$
\frac{\|j+tx\|-1}{t}\le\operatorname{Re}f_t(x).
$$
在弱星紧的单位球内取趋 $t=0$ 的子网极限 $f$；由上式之前的等式和 $\|f_t\|\le1$ 可知 $f(j)=1$，于是 $f\in D$，并得到反向不等式。所以 $\varphi(x)=\sup_{f\in D}\operatorname{Re}f(x)$。再对单位复数取上确界得 $\psi(x)=\sup_{f\in D}|f(x)|$，给出半范数性及 $\psi(x)\le\|x\|$。

**c)** 在 $t=0$，$\exp(tx)=1+tx+O(t^2)$，且 $\log(1+s)=s+O(s^2)$，故所给对数商的极限是 $\varphi(x)$。对 $g(t)=\log\|\exp(tx)\|$，次乘性给出 $g(t)\le n g(t/n)$。除以 $t$ 令 $n\to\infty$，得到 $g(t)/t\le\varphi(x)$。而小 $t$ 逼近等号，故确是上确界。

**d)** 写 $\lambda=t\epsilon$、$t\ge0$、$|\epsilon|=1$，则 c) 对 $\epsilon x$ 给出 $\|\exp(\lambda x)\|\le\exp(t\psi(x))$。Cauchy 系数公式
$$
x=\frac1{2\pi i}\int_{|\lambda|=\rho}\lambda^{-2}\exp(\lambda x)\,d\lambda
$$
给出 $\|x\|\le\rho^{-1}e^{\rho\psi(x)}$。若 $\psi(x)>0$，取 $\rho=1/\psi(x)$；若 $\psi(x)=0$，令 $\rho\to\infty$。两者均得 $\|x\|\le e\psi(x)$。

**e)** 若 $x\ne0$，由 d) 有 $\psi(x)>0$，故 b) 的某个 $f\in D$ 满足 $f(x)\ne0$。

---
