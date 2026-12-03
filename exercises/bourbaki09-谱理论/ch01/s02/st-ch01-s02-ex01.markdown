## 题面

设 (A, e) 为一个复幺代数。

**a)** 对于线性型 $\lambda \in \mathrm{A}^*$，当 $\lambda(e) = 1$ 时，下列条件等价：

**(i)** 对每个 $x \in \operatorname{Ker}(\lambda)$，有 $x^2 \in \operatorname{Ker}(\lambda)$；

**(ii)** 对每个 $x \in \mathbb{A}$，有 $\lambda(x^{2}) = \lambda(x)^{2}$；

**(iii)** $\lambda$ 的核是 A 的一个右理想；

**(iv)** 线性型 $\lambda$ 是从 A 到 C 的保单位元态射。

（注意 $\lambda(x - \lambda(x)e) = 0$ 对所有 $x\in A$ 成立。）

**b)** 设 $\lambda \in \mathrm{A}^*$ 为满足 $\lambda(1) = 1$ 的线性型，且使得对每个 $x \in \mathrm{A}$，有 $\lambda(x) \in \mathrm{Sp}_{\mathrm{A}}(x)$。设 $x \in \mathrm{Ker}(\lambda)$ 满足 $\lambda(x^{2}) \neq 0$，则 $x$ 的谱在 $\mathbf{C}$ 中无界。（取整数 $n \geqslant 2$，考虑多项式 $p \in \mathbf{C}[\mathrm{X}]$，使 $p(z) = \lambda((ze - x)^{n})$ 对所有 $z \in \mathbf{C}$ 成立；注意它的根都属于 $x$ 的谱，并用 $|\lambda(x^{2})|$ 给出它们的欧氏范数的下界。）

**c)** 假设 A 是 Banach 代数。为使 A 上的线性型 $\lambda$ 是从 A 到 C 的保单位元态射，充要条件是 $\lambda(e)=1$，且 $\lambda(x)\in\mathrm{Sp}_{\mathrm{A}}(x)$ 对所有 $x\in A$ 成立。

## 解答

a) 将 $x$ 换成 $x-\lambda(x)e$ 展开平方，得 (i) 与 (ii) 等价。(ii) 极化得 $\lambda(xy+yx)=2\lambda(x)\lambda(y)$。又 $xyx$ 可写成两个 Jordan 乘法的组合，即 $2x\circ(x\circ y)-x^2\circ y$，其中 $x\circ y=(xy+yx)/2$，故 $\lambda(xyx)=\lambda(x)^2\lambda(y)$。把极化式用于 $xyx,y$，得 $\lambda((xy)^2+(yx)^2)=2\lambda(x)^2\lambda(y)^2$。结合 (ii)，这说明 $\lambda(xy)^2+\lambda(yx)^2=2\lambda(x)^2\lambda(y)^2$；且两值之和是 $2\lambda(x)\lambda(y)$，所以两者相同且等于 $\lambda(x)\lambda(y)$。这就是 (iv)，显然蕴含 (iii)，而 (iii) 蕴含 (i)。

b) 令 $p(z)=\lambda((ze-x)^n)$；其最高系数为 1，次高系数为零，而再下一项系数为 $\binom n2\lambda(x^2)$。任一根 $z_j$ 满足 $0\in\operatorname{Sp}((z_je-x)^n)$，所以 $z_j\in\operatorname{Sp}(x)$。按重数计，Viète 公式给 $\sum z_j=0$、$\sum_{j<k}z_j z_k=\binom n2\lambda(x^2)$，故 $\sum z_j^2=-n(n-1)\lambda(x^2)$。由三角不等式至少一个 $|z_j|\ge\sqrt{(n-1)|\lambda(x^2)|}$，让 $n$ 增大即得无界。

c) Banach 代数各元素谱有界，故 b) 排除 (i) 失败的可能，由 a) 得乘法性。反之若 $\lambda$ 是含幺特征，则 $x-\lambda(x)e$ 被它消去，不可逆，所以 $\lambda(x)$ 属于谱。

---
