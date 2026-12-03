## 题面

¶ a) 设 A 是主理想环，其中只有一个极大理想 Aπ，且 2 不被 π 整除（第 VII 章 § 1 习题 4）。设 E 是 A 上维数为 n 的自由模。证明 E 上每个对称双线性型 Φ 都具有正交基。（设 r 是使 πr 整除所有元素 Φ(x, y) 的最大指数；证明存在 a ∈ E 使 Φ(a, a) = απr，其中 α 在 A 中可逆；由此推出 E 是 F = Aa 与 F 的正交子模 F⁰ 的直和。）

b) 举一个例子（对 n = 2），其中 $\Phi$ 非退化，且存在 E 的一个非迷向子模 F，秩为 1，在 E 中有补，但 $F^{0}$ 不是 F 的补。

c) 设 $(e_i)$ 是关于 $\Phi$ 的正交基，且 $\alpha_i = \Phi(e_i, e_i)$ 。证明：诸理想 $\mathbf{A}\alpha_i$ 在不计次序的意义下与所考虑的正交基无关（参见 § 5 定理 1）。

称这些理想为型 $\Phi$ 的不变因子。举两个具有相同不变因子而不等价的型的例子（取判别式之比不是平方的两个型）。

d) 设 F 是 E 的子模，$\Phi_{\mathrm{F}}$ 是 $\Phi$ 在 $\mathbf{F} \times \mathbf{F}$ 上的限制，$\mathbf{A}\alpha_{i}$ ( $1 \leqslant i \leqslant r$ ) 是 $\Phi$ 的非零不变因子，排列得使 $\alpha_{i}$ 整除 $\alpha_{i+1}$ ，$\mathrm{A}\beta_{i}$ ( $1 \leqslant i \leqslant s$ ) 是 $\Phi_{\mathrm{F}}$ 的非零不变因子，排列得使 $\beta_{i}$ 整除 $\beta_{i+1}$ 。证明有 $s \leqslant r$ ，且 $\beta_{i}$ 是 $\alpha_{i}$ 的倍式（对 $1 \leqslant i \leqslant s$ ）（方法同 § 5 习题 1 a)）。

e) 假设 $\Phi$ 非退化；设 F、G 是 E 的两个非迷向子模，使得 $F^{0}$ （相应地 $G^{0}$ ）是 F（相应地 G）的补。假设 $\Phi$ 在 F 与 G 上的限制等价；证明此时存在 E 的自同构 $u$ ，保持 $\Phi$ 不变，且使 $u(F) = G$ 。（利用 $a$ )，可归结为 $F = Aa$ 、$G = Ab$ 、$\Phi(a, a) = \Phi(b, b)$ 的情形。设 $(c_{j})$ 是 $G^{0}$ 的一个基，且设 $b'$ 、$c_{j}'$ ( $1 \leqslant j \leqslant n - 1$ ) 分别是 $b$ 与诸 $c_{j}$ 在 $F^{0}$ 中的分量；证明存在标量 $\mu_{j}$ ( $1 \leqslant j \leqslant n - 1$ )，使元素 $d_{j} = c_{j}' + \mu_{j}b'$ 对每对指标满足关系 $\Phi(d_{j}, d_{k}) = \Phi(c_{j}, c_{k})$ ；为此注意，对每个 $\lambda \in A$ ，元素 $1 \pm \lambda$ 之一在 A 中可逆。）

## 解答

**a)** 设形非零，取 $\pi$ 在所有矩阵条目中的最小赋值 $r$。若所有 $x$ 的 $\Phi(x,x)$ 都被 $\pi^{r+1}$ 整除，则
$$
2\Phi(x,y)=\Phi(x+y,x+y)-\Phi(x,x)-\Phi(y,y)
$$
以及 $2$ 为单位将否定 $r$ 的最小性。所以存在 $a$ 使 $d=\Phi(a,a)$ 等于 $\pi^r$ 乘单位。对任意 $x$，$\Phi(x,a)/d\in A$，减去这个标量乘 $a$ 后得到 $a^\perp$ 中的元素，且直和交为零。余补为有限自由模，对秩归纳即可。零型可用任意基。

**b)** 在 $A^2$ 上取下列矩阵给出的型。
$$
\begin{pmatrix}\pi&1\\1&0\end{pmatrix}
$$
及 $F=Ae_1$。该矩阵行列式为 $-1$，而 $F^\perp=A(1,-\pi)$。$F+F^\perp$ 的第二坐标都在 $\pi A$，故不是全模，而 $F$ 有通常补 $Ae_2$，且其限制非零、无根。

**c)** 对角矩阵的各非零条目理想按赋值排序就是 Smith 不变因子，且零因子个数由秩决定，所以不依赖正交基。例如取 $A=\mathbf Z_{(3)}$，一维系数为 $1$ 与 $2$ 的两型都有单位理想这个不变因子，但 $2$ 在分式域中不是平方，故不等价。

**d)** 在自由基下限制矩阵为 $P^tRP$。对每个 $k\ge1$，模 $\pi^k$ 考察矩阵的像。该像的最小生成元数恰等于其非零 Smith 因子中赋值小于 $k$ 的个数，因为每个非零循环因子贡献一个。在 $A/(\pi^k)$ 上，任一有限模的最小生成元数亦等于其被 $\pi$ 杀死的子模的剩余域维数，由有限生成主理想环模分解可见。因此子模不会增大最小生成元数，商也不会增大它。$\operatorname{im}(RP)$ 是 $\operatorname{im}(R)$ 的子模，而再乘 $P^t$ 得一个商。这样每个 $k$ 都有
$$
\#\{i:v_\pi(\beta_i)<k\}\le\#\{i:v_\pi(\alpha_i)<k\}.
$$
令 $k$ 任意大给出 $s\le r$，逐项比较给出 $v_\pi(\beta_i)\ge v_\pi(\alpha_i)$。

**e)** 先处理等范数向量 $a,b$ 生成的两个正交直因子，设 $d=\Phi(a,a)=\Phi(b,b)\ne0$、$\lambda=\Phi(a,b)/d\in A$。至少有一个 $1-\varepsilon\lambda$ 是单位（$\varepsilon=1$ 或 $-1$），因为两者之和为单位 $2$。反射
$$
s(x)=x-\frac{\Phi(x,a-\varepsilon b)}{d(1-\varepsilon\lambda)}(a-\varepsilon b)
$$
在 $A$ 上定义良好，因为与 $a$ 或 $b$ 的所有配对都在 $dA$ 内。它是保持 $\Phi$ 的对合并把 $a$ 送到 $\varepsilon b$。若需换号，再对 $b$ 作一次反射。并且若 $c_j\in b^\perp$，则 $s(c_j)\in a^\perp$，写 $b',c_j'$ 为在 $a^\perp$ 中的分量，就有
$$
s(c_j)=c_j'+\frac{\varepsilon\Phi(c_j,a)}{d(1-\varepsilon\lambda)}b'.
$$
所以题示的补基等距也成立。一般情形，按 a) 取 $F$ 的正交基，并由给定等距送到 $G$ 的正交基。先匹配第一对基向量，再在该直线的正交补内匹配余下各对。每条线在相应余补内仍有正交补，逐次用上一构造并在已匹配部分延拓恒等，合成即为所需自同构。

---
