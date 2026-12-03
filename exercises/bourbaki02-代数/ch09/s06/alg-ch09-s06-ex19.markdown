## 题面

设 A 是一个体，E 是 A 上维数 > 零的有限维向量空间，$\Phi$ 是 E 上的非退化且非交错的 $\varepsilon$ -埃尔米特半双线性型。设 u 是 E 的一个自同构，使得

$$
\Phi (u (x), u (x)) = \alpha \Phi (x, x)
$$

对一切 $x \in \mathbf{E}$ 成立，其中 $\alpha \in \mathbf{A}$ 。证明 $u$ 是乘子为 $\alpha$ 的相似变换，除非下列条件同时成立：A 交换且特征为 2，并且 J 是恒等映射（利用 § 1 习题 8）。

## 解答

取 $x$ 使 $\Phi(x,x)\ne0$。将 $x$ 换成 $\lambda x$，半双线性给出 $\lambda\alpha\Phi(x,x)\bar\lambda=\alpha\lambda\Phi(x,x)\bar\lambda$，故 $\alpha$ 居中。再对角元取埃尔米特对合，由 $\Phi(x,x)\ne0$ 得 $\bar\alpha=\alpha$。此外 $\alpha\ne0$，否则 $u$ 满射会使所有自配对为零。

令 $\Psi(x,y)=\Phi(ux,uy)-\alpha\Phi(x,y)$，它是同类的 $\varepsilon$-埃尔米特型且各自配对为零。若它非零，取 $x,y$ 并缩放使 $\Psi(x,y)=1$。展开 $\Psi(x+y,x+y)=0$ 给出 $1+\varepsilon=0$。再展开 $\Psi(\lambda x+y,\lambda x+y)$，得到 $\lambda=\bar\lambda$ 对所有 $\lambda$ 成立。于是 $J$ 是恒等映射，$A$ 交换，$\varepsilon=-1$。若特征不为 $2$，这样的原型本就是交错型，违背假设。因此只有题列例外可能有 $\Psi\ne0$。其余情形 $\Psi=0$，即 $u$ 是乘子 $\alpha$ 的相似变换。

---
