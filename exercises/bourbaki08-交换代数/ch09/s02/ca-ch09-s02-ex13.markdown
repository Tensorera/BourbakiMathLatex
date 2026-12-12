## 题面

**第 13 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是特征为零的完备离散赋值环，其剩余域的特征为 $p$。设 K 是 A 的分式域，$\overline{\mathbf{K}}$ 是 K 的一个代数闭包，赋以延拓 K 的赋值的唯一赋值 $v$（VI, § 8, n° 7），$\hat{\mathbf{K}}$ 是 $\overline{\mathbf{K}}$ 的完备化，$\hat{\mathbf{A}}$ 是 $\hat{\mathbf{K}}$ 的赋值环。置 $e = v(p)$。

**a)** 级数 $\log(1 + x) = \sum_{i=1}^{\infty} (-1)^{i-1} x^i / i$ 对 $v(x) > 0$ 收敛，并定义 $\mathbf{Z}_p$-模的同态（参见习题 12）

$$
\begin{array}{l} \log : 1 + \mathfrak {m} _ {\hat {\mathbf {A}}} \to \hat {\mathbf {K}}, \\ \log : 1 + \mathfrak {m} _ {\mathbf {A}} \to \mathbf {K}. \end{array}
$$

**b)** 级数 $\exp(x) = \sum_{i=0}^{\infty} x^{i}/i!$ 在理想 $a$（$\hat{K}$ 的，由赋值 $>e/(p-1)$ 的元素组成）上收敛，并定义 $\mathbf{Z}_{p}$-模的同态

$$
\begin{array}{l} \exp : a \to 1 + m _ {\hat {A}} \\ \exp : a \cap K \to 1 + m _ {A}. \end{array}
$$

**c)** 对 $x \in \mathfrak{a}$，有 $\log(\exp(x)) = x$，$\log(1 + x) \in \mathfrak{a}$，以及 $\exp(\log(1 + x)) = 1 + x$。于是 exp 定义 $\mathbf{Z}_p$-模的同构

$$
\begin{array}{l}\mathfrak {a} \rightarrow 1 + \mathfrak {a}\\\mathfrak {a} \cap \mathbf {K} \rightarrow 1 + (\mathfrak {a} \cap \mathbf {K})\end{array}
$$

其对逆由 log 定义。

**d)** log 在 $1 + m_{\hat{A}}$ 上的核由阶为 p 的幂的单位根组成。像 $\log(1 + m_{\hat{A}})$ 等于 $m_{\hat{A}}$。

## 解答

**a)** 对 $v(x)>0$，第 $i$ 项的赋值至少为 $iv(x)-e\log_p i$，趋于无穷，且在每个固定的正赋值下界上收敛一致。形式恒等式 $\log((1+X)(1+Y))=\log(1+X)+\log(1+Y)$ 可在两个这样的元素处代入。按总次数重排时，次数 $d$ 项中的分母只来自整数 $i\le d$，故其赋值仍有趋于无穷的下界。这给出乘法到加法的群同态。连续性、整数倍等式及整数在 $\mathbb Z_p$ 中稠密给出 $\mathbb Z_p$-线性。若输入在 $K$，各部分和与极限都在完备的 $K$ 中。

**b)** 令 $c=e/(p-1)$。由 $v_p(i!)\le(i-1)/(p-1)$，当 $v(x)>c$ 时各项的赋值趋于无穷。形式恒等式 $\exp(X+Y)=\exp(X)\exp(Y)$ 可以代入，因为固定赋值下界 $>c$ 时总次数越大的项一致趋零；这给出加法到乘法的同态。同样由连续性得到 $\mathbb Z_p$-线性，并可限制到 $K$。

**c)** 当 $v(x)>c$，上述估计和 $v_p(i)\le (i-1)/(p-1)$ 表明两级数的一次项之后每项的赋值都严格大于 $v(x)$。故 $v(\exp(x)-1)=v(\log(1+x))=v(x)$。形式复合等式可代入到该范围内：一次项后两级数的每个 $d$ 次项的赋值都至少为 $d(v(x)-c)+c$，复合的总次数截尾同样趋于零。因而两映射互逆，且可同时限制到 $K$。

**d)** 对 $u=1+x$，若 $v(x)>0$，则
$$
v(u^p-1)\ge\min\{pv(x),e+v(x)\}.
$$
迭代后，$u^{p^r}$ 要么等于 $1$，要么最终进入 c) 的范围，因为下界每一步至少增加 $\min\{(p-1)v(x),e\}>0$。故 $\log u=0$ 蕴含 $u^{p^r}=1$；反过来由 $p^r\log u=0$ 即知对数为零，且所有 $p$ 幂阶单位根约化为 $1$。

题写的像等于 $\mathfrak m_{\widehat A}$ 不成立，像实际是 $\widehat K$。任取 $y_0\in\overline K$，取 $r$ 使 $v(p^ry_0)>c$。$\exp(p^ry_0)$ 属于包含 $y_0$ 的有限完备扩张；在 $\overline K$ 中取其 $p^r$ 次根 $u$。$u$ 约化为 $1$，且 $p^r\log u=\log\exp(p^ry_0)=p^ry_0$，故 $\log u=y_0$。对于任意 $y\in\widehat K$，取 $y_0$ 使 $v(y-y_0)>c$，再用 $u\exp(y-y_0)$ 得到 $y$。

---
