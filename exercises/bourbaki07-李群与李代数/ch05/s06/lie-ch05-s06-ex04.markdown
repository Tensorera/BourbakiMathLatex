## 题面

**第 4 题**

在下面的习题中（Exerc. 3 除外），假设与记号均取自 §6。

在 no. 1 的假设与记号下，用 $n_{ij}$ 表示 $s_{\mathrm{H}_i}s_{\mathrm{H}_j}$ 的阶，并置 $a_{ij} = -2\cos \frac{\pi}{n_{ij}}$。于是 $a_{ii} = 2$，且 $a_{ij} \leqslant 0$（若 $i \neq j$），cf.~§3。利用前一习题的方法证明 $^{12}$：

$$
\left| \begin{array}{c c c c} X & a _ {1 2} & \ldots & a _ {1 l} \\ a _ {2 1} & X & \ldots & a _ {2 l} \\ \vdots & \vdots & \ddots & \vdots \\ a _ {l 1} & a _ {l 2} & \ldots & X \end{array} \right| = \prod_ {i = 1} ^ {l} (X - 2 \cos (\pi m _ {i} / h)),
$$

其中 $m_{1},\ldots ,m_{l}$ 是 W 的指数。

## 解答

有限 Coxeter 图是森林。取单位法向量为简单基，则生成反射的公式系数正是 \(a_{ij}\)，其中 \(a_{ii}=2\)。用习题 3 d) 的 \(a_{ii}=2\) 公式，令 \(P\) 为题左多项式，得
\[
\lambda^lP(\lambda+\lambda^{-1})=\det(\lambda^2I-c).
\]
取 \(z_i=\exp(\pi i m_i/h)\)。右边为 \(\prod_i(\lambda^2-z_i^2)\)。指数的重数满足 \(m\leftrightarrow h-m\) 对称（\(c\) 的实特征多项式，且无特征值 \(1\)），所以 \(\{-z_i\}\) 与 \(\{z_i^{-1}\}\) 两个重集相同。于是
\[
\prod_i(\lambda^2-z_i^2)=\prod_i(\lambda-z_i)(\lambda-z_i^{-1})
=\lambda^l\prod_i(\lambda+\lambda^{-1}-z_i-z_i^{-1}).
\]
消去 \(\lambda^l\) 后比较在 \(\lambda+\lambda^{-1}\) 的多项式，且 \(z_i+z_i^{-1}=2\cos(\pi m_i/h)\)，即可得到。

---
