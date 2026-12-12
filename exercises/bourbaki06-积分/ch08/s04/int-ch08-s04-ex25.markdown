## 题面

设 G 为局部紧群，$\beta$ 为 G 上的一个左 Haar 测度，$\mu$ 为 G 上的一个正测度。若 A 是一个 $\mu$ -可积集而 B 是 G 中的一个 Borel 集，则函数

$$
u: s \mapsto \mu (\mathrm{A} \cap s \mathrm{B})
$$

在 G 中是 $\beta$ -可测的；此外，若 $B^{-1}$ 是 $\beta$ -可积的，则 $u$ 也是，且

$$
\int \mu (\mathrm{A} \cap s \mathrm{B}) d \beta (s) = \mu (\mathrm{A}) \beta (\mathrm{B} ^ {- 1}).
$$

给出一个测度 $\mu$ 的例子，使得 $s \mapsto \mu(A \cap sB)$ 不连续；若 $\mu$ 是一个以 $\beta$ 为基的测度，且 A 是 $\mu$ -可积的而 B 是一个 Borel 集，则函数 $s \mapsto \mu(A \cap sB)$ 在 G 上连续。

## 解答

置 $\eta=1_A\mu$，是有限正测度。则 $u(s)=\int 1_B(s^{-1}x)\,d\eta(x)$。对紧的 $s$ 范围及紧的 $x$ 范围，此 Borel 核的截面积分可测，由 Radon 乘积测度的 Fubini 定理得到。由于 $\eta$ 有限，可取一列紧集，其并承载 $\eta$ 的全部质量，扩展得 $u$ 局部 Haar 可测。

对固定 $x$，使 $s^{-1}x\in B$ 的 $s$ 构成 $xB^{-1}$，故其 Haar 测度为 $\beta(B^{-1})$。对紧 $s$ 范围用 Tonelli 得总积分至多为 $\eta(G)\beta(B^{-1})$。反向不等式可用紧集近似得到：任取 $\eta$ 的紧集 $K$ 和 $B^{-1}$ 的紧子集 $L$，把 $s$ 积分限制于 $KL$，对 $x\in K$，积分至少为 $\beta(xL)=\beta(L)$。取内紧近似就得到题中等式及可积性。

不连续的例子为 $G=\mathbb R$、$\mu=\varepsilon_0$、$A=\{0\}$、$B=[0,1]$，于是 $u=1_{[-1,0]}$。若 $\mu$ 以 $\beta$ 为基，则 $\eta=k\beta$，其中 $k\in L^1$。换元 $x=sy$ 给
$$
u(s)=\int 1_B(y)k(sy)\,d\beta(y).
$$
因此 $|u(s)-u(t)|\le\|k(s\cdot)-k(t\cdot)\|_1$，由左平移在 $L^1$ 中的连续性得 $u$ 连续。

---
