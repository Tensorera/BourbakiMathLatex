## 题面

设 $n \in N$ 。用 G 表示仿射群 $\mathrm{A}(\mathbf{R}^{n})$ （空间 $R^{n}$ 的）中由元素 $g \in \mathrm{A}(\mathbf{R}^{n})$ （其相伴线性映射 $g_{0}$ 属于 $\mathbf{SO}(\mathbf{R}^{n})$ ）所成的子群；它是一个实李群（参见 A, II, p. 131 与 LIE, III, p. 102, 例）。我们把 G 的元素记作 $g = (g_{0}, a)$ ，其中 $g_{0} \in \mathbf{SO}(\mathbf{R}^{n})$ ，$a \in R^{n}$ 。

**a)** 偶 $(\mathbf{G},\mathbf{SO}(\mathbf{R}^n))$ 是盖尔范德对。

**b)** 设 $\varphi \in \mathcal{H}(\mathrm{G},\mathbf{SO}(\mathbf{R}^n))$ 。用 $f\colon \mathbf{R}^n\to \mathbf{C}$ 表示由 $f(r) = \varphi (1_{\mathbf{R}^N},g(e_1))$ 定义的函数。映射 $u\colon \varphi \mapsto f$ 是从 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 到 $\mathcal{K}(\mathbf{R}^n)$ 的一个单射复代数态射；其像是 $\mathcal{K}(\mathbf{R}^n)$ 中由函数 $f$ （满足 $f(g_0(x)) = f(x)$ ，对所有 $g_0\in \mathbf{SO}(\mathbf{R}^n)$ 与每个 $x\in \mathbf{R}^n$ ）组成的子空间。

**c)** 我们用 $\Delta$ 表示 $\mathbf{R}^n$ 上的拉普拉斯算子。函数 $\varphi \in \mathcal{K}(\mathrm{G})$ 是球函数，当且仅当函数 $f = u(\varphi)$ 是 $\mathrm{C}^{\infty}$ 类的、满足 $f(0) = 1$ ，且存在 $\lambda \in \mathbf{C}$ 使得 $\Delta f = \lambda f$ 。（利用 $\Delta(f \circ g_0) = (\Delta f) \circ g_0$ 对所有 $g_0 \in \mathbf{SO}(\mathbf{R}^n)$ 成立这一事实。）

## 解答

设 $K=\mathrm{SO}(n)$，取 $K$ 的规范化 Haar 测度与 $\mathbb R^n$ 上的勒贝格测度之积为 $G$ 的左 Haar 测度。

**(a, b)** 正确的识别为 $f(x)=\varphi(I,x)$。双不变性首先给出 $\varphi(R,x)=f(x)$，再给出 $f(Rx)=f(x)$。因此该识别是从双不变紧支撑连续函数到旋转不变的紧支撑连续函数的线性双射。对另一个这样的函数 $\psi$，记它对应于 $h$。因为 $(R,y)^{-1}(I,x)=(R^{-1},R^{-1}(x-y))$，卷积公式和旋转不变性给
$$
(\varphi*\psi)(I,x)=\int_K\int_{\mathbb R^n}f(y)h(R^{-1}(x-y))\,dy\,dR
=\int_{\mathbb R^n}f(y)h(x-y)\,dy .
$$
故该识别为卷积代数同构，且后者交换。这同时证明 Gelfand 性。

**(c)** 应在连续双不变函数而非仅紧支撑函数中表述球性。先设 $n\ge2$。球函数积公式在此为
$$
\int_K f(x+Ry)\,dR=f(x)f(y).
$$
若 $f$ 球性，借支撑靠近零的旋转不变光滑密度 $\psi$，可使其球字符值非零，因而 $f$ 为 $\psi*f$ 的非零标量倍；这使 $f$ 光滑。然后对上式关于 $y$ 施 $\Delta$、令 $y=0$，由 $\Delta$ 与旋转交换得 $\Delta f(x)=f(x)\Delta f(0)$。乘积公式还给出 $f(0)=1$。

反过来，设 $f$ 光滑旋转不变、$f(0)=1$、$\Delta f=\lambda f$。对固定 $x$，左端作为 $y$ 的函数仍旋转不变、满足同一特征方程，且在零点值为 $f(x)$。旋转不变光滑解由零点值唯一决定。确实，它是半径函数 $F(r)$，在正拉普拉斯约定下满足 $(r^{n-1}F')'=-\lambda r^{n-1}F$，并有 $F'(0)=0$。若两个解之差 $D$ 在零点为零，积分两次给出 $\sup_{0\le r\le R}|D(r)|\le|\lambda|R^2/(2n)\sup_{0\le r\le R}|D(r)|$，所以小 $R$ 时差为零；再由常微分方程唯一性延拓到所有 $r>0$。因此左端等于 $f(x)f(y)$，得球性。

$n=1$ 时 $\mathrm{SO}(1)$ 平凡。球函数是连续乘法字符 $f(x)=e^{cx}$（$c\in\mathbb C$），均是归一化的 Laplace 特征函数；反向一般错误，如 $\cos x$。若再要求 $f$ 偶，反向仍不成立（此时只有常函数既偶又乘法）。$n=0$ 的平凡群只有球函数 $1$。对 $n\ge1$，非零球函数不会紧支撑（在上述刻画中直接可见）。

---
