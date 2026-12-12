## 题面

**第 1 题**

设 R 是实向量空间 V 中的一个既约根系。给空间 V 赋以一个在 W(R) 下不变的内积，并给空间 S(V) 赋以相应的内积（《拓扑向量空间》第 V 章，§3，节 3，公式 (13) 与 (14)）；于是，对 V 中的 $x_{1},\ldots,x_{n},y_{1},\ldots,y_{n}$，

$$
(x _ {1} \dots x _ {n} | y _ {1} \dots y _ {n}) = \sum_ {\sigma \in \mathfrak {S} _ {n}} (x _ {1} | y _ {\sigma (1)}) \dots (x _ {n} | y _ {\sigma (n)}).
$$

选取 R 的一个房 C；置 $N = \text{Card}(R_{+})$，$\rho = \frac{1}{2} \sum_{\alpha \in R_{+}} \alpha$ 与 $w(R) = \text{Card}(W(R))$。设 P 是元素 $\prod_{\alpha \in R_{+}} \alpha$（$\mathbf{S}^{\mathrm{N}}(\mathrm{V})$ 中的）。

$a)$ 证明 $\mathrm{P} = \frac{1}{\mathrm{N!}}\sum_{w\in \mathrm{W(R)}}\varepsilon (w)(w\rho)^{\mathrm{N}}$（参见~第 VI 章，§3，节 3，命题 2）。

**b)** 推出等式 $(\mathrm{P}|\mathrm{P}) = w(\mathrm{R})\prod_{\alpha \in \mathrm{R}_{+}}(\rho |\alpha)$。

**c)** 证明 $(\mathrm{P}|\mathrm{P}) = 2^{-\mathrm{N}}w(\mathrm{R})\prod_{i = 1}^{l}m_i!\prod_{\alpha \in \mathrm{R}_+}(\alpha |\alpha) = 2^{-\mathrm{N}}\prod_{i = 1}^{l}(m_i + 1)!\prod_{\alpha \in \mathrm{R}_+}(\alpha |\alpha)$，其中 $m_{1},\ldots ,m_{l}$ 是 $\mathrm{W(R)}$ 的指数（利用第 VIII 章，§9 的习题 3）。

## 解答

**a)** Weyl 分母公式在完备对称代数中写为
$$
\prod_{\alpha>0}(e^{\alpha/2}-e^{-\alpha/2})
=\sum_{w\in W}\varepsilon(w)e^{w\rho}.
$$
左端最低非零齐次项的次数为 $N$，该项为 $P$。右端取次数 $N$ 就得到题式。

**b)** 给定的对称代数内积有
$(P|v^N)=N!\prod_{\alpha>0}(\alpha|v)$。
又 Weyl 群作用等距而 $wP=\varepsilon(w)P$。故对 a) 与 $P$ 取内积时，每一项在其符号乘入后都等于 $N!\prod_{\alpha>0}(\alpha|\rho)$，于是
$(P|P)=|W|\prod_{\alpha>0}(\rho|\alpha)$。

**c)** 利用 $(\rho|\alpha)=\frac12\langle\rho,\alpha^\vee\rangle(\alpha|\alpha)$。第 VIII 章 §9 习题 3 给出
$\prod_{\alpha>0}\langle\rho,\alpha^\vee\rangle=\prod_{i=1}^l m_i!$，因为高度恰为 $j$ 的结点数等于满足 $m_i\ge j$ 的指标数。代入 b) 即得第一个公式。再用 $|W|=\prod_i(m_i+1)$，得到第二个。

---
