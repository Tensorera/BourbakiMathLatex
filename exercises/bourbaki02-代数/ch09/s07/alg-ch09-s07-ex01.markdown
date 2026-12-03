## 题面

假设 § 7 开头的诸假设成立；设 $\Phi$ 是 E 上的一个正埃尔米特型。

a) 要使 $\Phi(x,x)\Phi(y,y)=\Phi(x,y)\overline{\Phi(x,y)}$，必须且只需 $x$ 与 $y$ 线性相关，或由 $x$ 与 $y$ 生成的平面是迷向的。

b) 假设对一切 $x \in E$，$\Phi(x, x)$ 是 K 中的一个平方。证明对 E 中任意两个向量 x、y，我们有

$$
\sqrt {\Phi (x + y , x + y)} \leqslant \sqrt {\Phi (x , x)} + \sqrt {\Phi (y , y)}.
$$

若 $\Phi$ 非退化，则这个不等式的两边仅当 $\alpha x + \beta y = 0$ 时才能相等，其中 $\alpha$ 与 $\beta$ 是 K 中两个不全为零的元素，且满足 $\alpha \beta \leqslant 0$。

## 解答

**a)** 若 $x,y$ 相关，等式由半双线性直接成立。若独立，它们是所张平面的一组基，平面的 Gram 行列式就是 $\Phi(x,x)\Phi(y,y)-|\Phi(x,y)|^2$。此值为零当且仅当限制退化，即该平面迷向。

**b)** Cauchy–Schwarz 给出 $\operatorname{Re}\Phi(x,y)\le|\Phi(x,y)|\le\sqrt{\Phi(x,x)}\sqrt{\Phi(y,y)}$。把 $\Phi(x+y,x+y)$ 展开并开非负平方根，即得三角不等式。若 $\Phi$ 非退化，则正性使任一子空间限制也非退化。若 $x,y$ 都非零且等号成立，由 a) 它们成比例，并且 $\Phi(x,y)$ 是非负实数。以 $y=\lambda x$ 代入，得到 $\lambda\in K$ 且 $\lambda>0$，所以有题示的实数线性关系。若有一个向量为零，也有该关系。反过来，所述关系意味着有一向量为零或两者为非负实比例，此时确有等号。

---
