## 题面

设 G 为紧群，K 为 G 的闭子群。假设 (G, K) 是盖尔范德对。我们用 $\nu$ （相应地 $\mu$ ）表示 G（相应地 K）上的规范化哈尔测度。

设 $\varphi$ 为 G 上的一个 K-球函数。

**a)** 我们用 $E_{\varphi}$ 表示 $\mathcal{C}(G)$ 中形如 $\alpha * \varphi$ 的函数所成的子空间，其中 $\alpha$ 是 G 上有限支集的测度。对每个 $\psi \in \mathcal{H}(G, K)$ ，自同态 $v_{\psi}: f \mapsto f * \psi$ （$\mathcal{C}(G)$ 的）是紧的，且 $E_{\varphi}$ 含于 $v_{\psi}$ 的一个特征空间。

**b)** 空间 $E_{\varphi}$ 是有限维的。它与正则表示 $\gamma_{G}$ 的 G-有限向量所成空间的一个含 $\varphi$ 的子空间等同。

**c)** $E_{\varphi}$ 的 K 不变向量所成的空间是一维的，且 G 在 $E_{\varphi}$ 中的表示是不可约的。

**d)** 设 $(f_i)_{i\in I}$ 为 $\mathrm{E}_{\varphi}$ 的规范正交基，$k\colon \mathbf{G}\times \mathbf{G}\to \mathbf{C}$ 为由

$$
k (x, y) = \sum_ {i \in \mathrm{I}} \overline {{f _ {i} (x)}} f _ {i} (y).
$$

定义的函数。有

$$
f (x) = \int_ {\mathrm{G}} k (x, y) f (y) d \nu (y)
$$

对所有 $f \in \mathrm{E}_{\varphi}$ 与 $x \in \mathrm{G}$ 成立。

**e)** 有 $k(x,y)=\dim(\mathrm{E}_{\varphi})\varphi(y^{-1}x)$ 对所有 $(x,y)\in\mathrm{G}\times\mathrm{G}$ 成立。

**f)** 函数 $\varphi$ 是正定型的。

**g)** 设 $\varphi$ 为 G 上的 K-球函数，$(\pi, x)$ 为 $\varphi$ 的一个希尔伯特实现。表示 $\pi$ 是不可约的；我们有

$$
\varphi (x) = \int_ {\mathrm{K}} \chi_ {\pi} (x ^ {- 1} k) d \mu (k)
$$

对所有 $x \in \mathrm{G}$ 成立，且 $\int_{\mathrm{G}} |\varphi|^2 d\nu = \dim(\pi)^{-1}$ 。

## 解答

**(a)** 算子 $v_\psi$ 的连续积分核为 $\psi(y^{-1}x)$（积分变量为 $y$）。核在紧空间 $G\times G$ 上一致连续，故 $C(G)$ 单位球的像一致有界且等度连续，由 Arzelà–Ascoli 得紧性。球函数条件表明 $\psi*\varphi=c_\psi\varphi$，且紧群上的双不变卷积交换，故 $\varphi*\psi=c_\psi\varphi$。卷积结合律使每个 $f=\alpha*\varphi$ 也满足 $f*\psi=c_\psi f$。

**(b)** 取 $c_\psi\ne0$ 的一个 $\psi$，存在性来自球函数定义。紧算子的非零本征空间有限维，故 $E_\varphi$ 有限维。它是 $\varphi$ 的所有左平移所张成的空间，因而在左正则表示下不变；包括到 $L^2$ 后仍单射，所以是所述 $G$ 有限空间。

**(c)** 将每个左平移 $x\mapsto\varphi(g^{-1}x)$ 按左 $K$ 平均，球函数公式给出 $\varphi(g^{-1})\varphi(x)$。因此 $K$ 固定子空间恰为 $\mathbb C\varphi$，且 $\varphi$ 循环。第 26 题 (b) 的一维版本给出不可约性。

**(d)** 按题面写出的核共轭位置反了。对给出的 $\{f_i\}$，正确的重生核为
$$
k_0(x,y)=\sum_i f_i(x)\overline{f_i(y)} .
$$
由正交基展开，$\int k_0(x,y)f(y)\,d\nu(y)=f(x)$。若保留题面 $k=\overline{k_0}$，则应把积分式里的核换为 $\bar k$。例如 $G=S^1,K=\{e\},E_\varphi=\mathbb C(z\mapsto z)$，题面的 $k$ 对 $f(z)=z$ 积分为零，并不重生。

**(e)** 由于左移为酉且保持 $E_\varphi$，对角同时左移保持 $k_0$，故 $k_0(x,y)=k_0(y^{-1}x,e)$。又 $k_0(\cdot,e)$ 属于 $E_\varphi$，且在左乘 $K$ 下不变，所以是 $\varphi$ 的标量倍。$k_0(x,x)$ 为常数，积分得 $\dim E_\varphi$，而 $\varphi(e)=1$，故 $k_0(x,y)=\dim E_\varphi\,\varphi(y^{-1}x)$。题面按其 $k$ 的定义应取相应共轭。

**(f)** $k_0$ 的任意有限点矩阵为 Gram 矩阵，半正定。从 (e) 归一化便得 $\varphi$ 正定。

**(g)** 任一循环实现都与其 GNS 实现等价，由第 28 题不可约，且其单位循环向量 $x$ 张成 $E_\pi^K$。按照 $\varphi(g)=\langle\pi(g)x,x\rangle$ 的约定，记 $P=\int_K\pi(k)\,dk$，有
$$
\varphi(g)=\operatorname{tr}(\pi(g^{-1})P)=\int_K\chi_\pi(g^{-1}k)\,d\mu(k).
$$
归一化 Haar 下的 Schur 正交关系给出 $\int_G|\varphi|^2\,d\nu=1/\dim\pi$。若“实现”未要求循环，则应先限制到循环子空间；否则可任意另添一个不参与系数的直和分量。

---
