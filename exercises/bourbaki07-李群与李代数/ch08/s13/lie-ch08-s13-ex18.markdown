## 题面

**第 18 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 V 为有限维向量空间，Q 为 V 上的非退化二次型，$\Psi$ 为与 Q 相伴的对称双线性形式。以 g 表示李代数 $\mathfrak{o}(\varPsi)$，并把 $\varPsi$ 到 $\bigwedge^{2}(V)$ 上的扩张记作 $\varPsi_{2}$。

**a)** 证明存在向量空间同构 $\theta : \bigwedge^{2}(\mathrm{V}) \to \mathfrak{g}$，它由下列等价性质刻画：

**(i)** 对 $a, b$ 与 $x$（在 $\mathrm{V}$ 中），有 $\theta(a \wedge b). x = a. \Psi(x, b) - b. \Psi(x, a)$。

**(ii)** 对 $x, y$（在 V 中）及 $u$（在 $\bigwedge^2 (\mathrm{V})$ 中），有 $\varPsi_2(x\wedge y,u) = \varPsi (x,\theta (u).y)$。

令 $\sigma$ 为 $\mathfrak{g}$ 在 $V$ 上的恒等表示；则 $\theta$ 是 $\bigwedge^{2}(V)$ 与 $\mathfrak{g}$ 的伴随表示之间的同构。

**b)** 按第2节引理1 的方式定义线性映射 $f: \mathfrak{g} \to \mathrm{C}^{+}(\mathrm{Q})$。证明对 V 中的 a, b 有 $f\theta(a \wedge b) = \frac{1}{2}(ab - ba)$，并由此给出第2节引理1 的断言 (iii)、(iv) 与 (v) 的一个新证明。

**c)** 记号 $l, \mathrm{F}, \mathrm{F}', e_0, \mathrm{N}, \lambda$ 与 $\rho$ 沿用第2节的。取 $e \neq 0$（在 $\bigwedge (\mathrm{F}')$ 中），并用下式定义 $\varPhi$（$\mathrm{N}$ 上的双线性形式）：

$$
x \wedge y = (- 1) ^ {p (p + 1) / 2} \Phi (x, y). e \quad (x \in \bigwedge^ {p} (\mathrm{F} ^ {\prime}), y \in \mathrm{N}).
$$

证明 $\Phi(\lambda(a).x,y)+\Phi(x,\lambda(a).y)=0$（对 N 中的 x, y 及 $F\oplus F'$ 中的 a）。由此推出 $\Phi$ 在 g 的表示 $\rho$ 下不变（注意由上面的 a) 与 b)，李代数 $\rho(\mathfrak{g})$ 由 $\lambda(F\oplus F')$ 生成）。

## 解答

**a)** 用 $\Psi$ 把 $V^*$ 识别到 $V$，$\mathfrak o(\Psi)$ 对应到反对称张量，因此题述 $\theta$ 给同构。直接展开
$\Psi(x,\theta(a\wedge b)y)=\Psi(x,a)\Psi(y,b)-\Psi(x,b)\Psi(y,a)$，
即 $\Psi_2(x\wedge y,a\wedge b)$。取括号时 $\mathfrak o(\Psi)$ 保持 $\Psi$，所以括号等于在两个楔因子上的作用，给伴随等价。

**b)** 定义中的张量到 Clifford 乘法，把 $\theta(a\wedge b)$ 送到 $f=\tfrac12(ab-ba)$。用 $ab+ba=\Psi(a,b)$ 展开可得 $[\tfrac12(ab-ba),v]=a\Psi(b,v)-b\Psi(a,v)$，给 (iii)。括号对乘积为导子，直接对 $ab-ba$ 的两个因子作括号并用 a) 的等变性，得 (iv)。每个偶次 Clifford 单项式都是二次乘积的积，而 $ab=f(\theta(a\wedge b))+\Psi(a,b)/2$，所以这些像生成有单位的偶代数，给 (v)。

**c)** 令 $\tau(x)=(-1)^{p(p+1)/2}x$ 对 $p$ 次齐次项，$\Phi(x,y)$ 即 $\tau(x)\wedge y$ 的顶次系数。$\tau$ 是楔代数的反自同构，且在一次为负，所以外乘算子对 $\Phi$ 斜伴随。对收缩 $\iota$，$\tau(\iota x)=(-1)^p\iota\tau(x)$。若 $\deg x+\deg y=l+1$，对零元 $\tau(x)\wedge y$ 取收缩，用导子法则恰得 $\Phi(\iota x,y)+\Phi(x,\iota y)=0$；其他次数自动为零。因此两个各向同性空间给出的算子都斜伴随。在奇维构造中，由 $v\mapsto e_0v$ 的 Clifford 同构，这些一次算子对应含 $e_0$ 的二次生成元；其余二次生成元由括号及标量关系得到。因此整个 $\rho(\mathfrak g)$ 保持 $\Phi$。

---
