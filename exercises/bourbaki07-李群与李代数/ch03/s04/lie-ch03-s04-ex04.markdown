## 题面

**第 4 题** ¶

(a) 设 K = R 或 C, 或剩余域特征为 >0 的超度量域. 设 G 是 K 上的李群, U 是 L(G) 中 0 的开邻域, $\phi: U \to G$ 是在 0 处可微的映射, 并且
满足 $\phi(0) = e$, $T_0(\phi) = \mathrm{Id}_{L(G)}$, 且当 $\phi((\lambda + \lambda')b) = \phi(\lambda b)\phi(\lambda'b)$$\lambda b$, $\lambda'b$, $(\lambda + \lambda')b$ 属于 U 时有 . 则 $\phi$ 在 0 的某个邻域上与一个指数映射重合.

**(b)** 设 k 是特征为 0 的域. 令 $k$$\mathbf{K}$ 为赋值域 $k((\mathbf{X}))$, 它的特征为 0. 令 $\mathbf{G}$ 为加法李群 $k[[\mathbf{X}]]$. 设 $\phi$ 是从 $k$$\mathbf{G}$ 到 $\mathbf{G}$ 的连续 k-线性映射, 满足对每个整数  都有 $\phi(\mathbf{X}^n) = \mathbf{X}^n + \mathbf{X}^{2n}$. 则 $n \geqslant 0$$\phi$ 满足 (a) 的条件, 但在 0 的任何邻域上都不与指数映射重合.

## 解答

**(a)** 在单位指数坐标内令 $F=\log_G\circ\phi$，则 $F(x)=x+o(\|x\|)$。选取一个足够小的平衡球，使 $\phi$ 的像落在该坐标域。沿任何直线，题设加法式允许将整数的多次和写成 $\phi$ 的相应乘幂，只要所涉及的点都在该球中。

当 $K=\mathbb R$ 或 $\mathbb C$，固定充分小的 $x$，取正整数 $m\to\infty$，则 $\phi(x)=\phi(x/m)^m$。因 $mF(x/m)\to x$，对充分大的 $m$，$F(x/m)$ 的所有 $j$ 倍（$0\le j\le m$）仍在指数坐标的球中。指数沿该直线的乘法公式于是给出 $F(x)=mF(x/m)$，取极限得 $F(x)=x$。

若剩余特征为 $p>0$，取 $m=p^k$，则 $|m|\to0$。对固定小 $x$，中间各 $jx$ 的范数至多 $\|x\|$，所以 $\phi(mx)=\phi(x)^m$。同样 $jF(x)$ 都留在指数坐标球内，故 $F(mx)=mF(x)$。除以非零 $m$ 并令 $k\to\infty$，由零点微分得 $F(x)=x$。两种情形均在某个零邻域得到 $\phi=\exp_G$。

**(b)** $G=k[[X]]$ 是 $K=k((X))$ 的加法群中的开子群。所给映射由 $\phi(a(X))=a(X)+a(X^2)$ 定义，连续且 $k$-线性，尤其是加法的，故满足沿直线的加法式。若 $\operatorname{ord}_X(a)=r$，则 $\operatorname{ord}_X(\phi(a)-a)=2r$，所以在 $a\to0$ 时误差比 $|a|$ 高一阶，$D\phi(0)=1$。但 $G$ 的指数在加法坐标中就是恒等，而任意邻域里都有足够高次的 $X^n$，其像多出 $X^{2n}\ne0$。这说明 (a) 对剩余特征零的超度量域不能推广。

---
