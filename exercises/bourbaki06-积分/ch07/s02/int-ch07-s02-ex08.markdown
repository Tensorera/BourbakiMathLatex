## 题面

设 $\mathfrak{G}$ 为局部紧群，G 和 H 为 $\mathfrak{G}$ 的两个闭子群。假设每个 $s \in \mathfrak{G}$ 都能且只能以一种方式写成 $s = \xi x = y\eta$ $(\xi, \eta \in \mathbf{G}, x, y \in \mathbf{H})$，并且 $\xi, x, y, \eta$ 连续地依赖于 $s$。每个 $\xi \in \mathbf{G}$ 定义 H 到 H 的同胚 $\widehat{\xi}$，其定义为 $\xi x \in \widehat{\xi}(x)\mathbf{G} (x \in \mathbf{H})$。每个 $x \in \mathbf{H}$ 定义 G 到 G 的同胚 $\widehat{x}$，其定义为 $\xi x \in \mathrm{H}\widehat{x}(\xi) (\xi \in \mathbf{G})$。令 $\mu, \alpha, \beta$ 分别为 $\mathfrak{G}, \mathbf{G}, \mathbf{H}$ 上的左 Haar 测度。证明

$$
\begin{array}{c} d \widehat {x} ^ {- 1} (\alpha) (\xi) = \frac {\Delta_ {\mathfrak {G}} (\widehat {\xi} (x)) \Delta_ {\mathrm{G}} (\widehat {x} (\xi))}{\Delta_ {\mathrm{H}} (\widehat {\xi} (x)) \Delta_ {\mathrm{G}} (\xi)} d \alpha (\xi), \\ d \widehat {\xi} ^ {- 1} (\beta) (x) = \frac {\Delta_ {\mathrm{G}} (\widehat {x} (\xi))}{\Delta_ {\mathfrak {G}} (\widehat {x} (\xi))} d \beta (x). \end{array}
$$

（取 $f \in \mathcal{K}(G)$。说明如下事实：借助 (23) 计算的 $\int f(u) d\mu(u)$，无论取 $X = G$、$Y = H$，还是取 $X = H$、$Y = G$，当 $f$ 受到 $G$ 中元素或 $H$ 中元素的左平移时都保持不变。）

## 解答

记 $D=\Delta_{\mathfrak G}$，$w(\eta)=D(\eta)/\Delta_G(\eta)$（$\eta\in G$）。将 $s$ 写成 $y\eta$ 后，由公式 (23)，忽略共同的正规化常数，$\mu$ 写为
\[
d\beta(y)\,w(\eta)\,d\alpha(\eta).
\]
以下的积分比较可以先对 $H\times G$ 上两个紧支连续函数的乘积做，再令其中一因子的积分非零以消去它。

固定 $\xi_0\in G$。左乘 $\xi_0$ 在上述坐标中将 $(y,\eta)$ 送为
\[
(\widehat{\xi_0}(y),\ \widehat y(\xi_0)\eta).
\]
在第二坐标用 $\alpha$ 左不变和 $w$ 乘法性换元，得到因子 $w(\widehat y(\xi_0))^{-1}$。从 $\mu$ 左不变，遂有对所有紧支 $\phi$
\[
\int_H \phi(\widehat{\xi_0}(y))\,w(\widehat y(\xi_0))^{-1}\,d\beta(y)
=\int_H\phi(y)\,d\beta(y).
\]
即 $(\widehat{\xi_0}^{-1})_*\beta$ 对 $\beta$ 的密度为 $w(\widehat y(\xi_0))^{-1}$，正是题中第二式。

固定 $x_0\in H$。右乘 $x_0$ 将 $(y,\xi)$ 变为
\[
(y\,\widehat\xi(x_0),\ \widehat{x_0}(\xi)).
\]
在第一坐标用左 Haar 的右平移公式换元，因子为 $\Delta_H(\widehat \xi(x_0))^{-1}$。在整个 $\mathfrak G$ 上，右乘 $x_0$ 的推前却是 $D(x_0)^{-1}\mu$。比较第二坐标（先消去第一坐标的非零积分）得到
\[
(\widehat{x_0})_*
\left(\frac{w(\xi)}{\Delta_H(\widehat\xi(x_0))}\alpha\right)
=D(x_0)^{-1}w\,\alpha.
\]
把测度搬回原坐标即给
\[
\frac{d(\widehat{x_0}^{-1})_*\alpha}{d\alpha}(\xi)
=\frac{D(x_0)w(\xi)}
{\Delta_H(\widehat\xi(x_0))\,w(\widehat{x_0}(\xi))}.
\]
由 $\xi x_0=\widehat\xi(x_0)\widehat{x_0}(\xi)$ 及 $D$ 的乘法性，右侧化为
\[
\frac{D(\widehat\xi(x_0))\,\Delta_G(\widehat{x_0}(\xi))}
{\Delta_H(\widehat\xi(x_0))\,\Delta_G(\xi)}.
\]
这就是第一式。两式的密度均严格正且连续。

---
