## 题面

\* 在射影平面 $\mathbf{P}(\mathbf{V})$ （在域 $\mathbf{K}$ 上，特征 $\neq 2$ ）中，设 $a, b, c, d$ 是构成一个射影基的四个点（习题 10）；记 $\mathbf{D}_{xy}$ 为过两个不同点 $x, y$ （属于 $\mathbf{P}(\mathbf{V})$ ）的直线，设 $e, f, g$ 分别是直线 $\mathbf{D}_{ab}$ 与 $\mathbf{D}_{cd}$ 、 $\mathbf{D}_{ac}$ 与 $\mathbf{D}_{bd}$ 、 $\mathbf{D}_{ad}$ 与 $\mathbf{D}_{bc}$ 的交点；令 $h$ 为 $\mathbf{D}_{bc}$ 与 $\mathbf{D}_{ef}$ 的交点；证明 $\begin{bmatrix} b & c \\ h & g \end{bmatrix} = \{-1\}$ （“完全四边形定理”；把它归结为 $\mathbf{D}_{ad}$ 是一个仿射平面的无穷远直线的情形）。当 $\mathbf{K}$ 的特征为 $2?_{*}$

## 解答

取非零代表使 $b=\pi(e_1)$、$c=\pi(e_2)$、$a=\pi(e_3)$、$d=\pi(e_1+e_2+e_3)$。这是由射影基的标准表示保证的。逐个计算两个平面向量子空间的交，得

$$
e=\pi(e_1+e_3),\quad f=\pi(e_2+e_3),\quad
g=\pi(e_1+e_2),\quad h=\pi(e_1-e_2).
$$

例如 $D_{ef}$ 与 $D_{bc}$ 的交要求两项的 $e_3$ 系数相反，故交点就是 $h$。因此在基 $(e_1,e_2)$ 中，$(b,c,g,h)$ 的交比参数为 $-1$。它是中心元素，故共轭类为 $\{-1\}$。特征为二时，$h=g$，四点不再互异，因而交比不定义。此时的几何结论是 $e,f,g$ 共线。

---
