## 题面

设 $\Delta = \det(\alpha_{ij})$ 是一个 $n$ 阶行列式， $\Delta_{ij}$ 是 $n - 1$ 阶子式，即 $\alpha_{ij}$ 的余子式。证明

$$
\left| \begin{array}{c c c c c} \alpha_ {1 1} & \alpha_ {1 2} & \ldots & \alpha_ {1 n} & x _ {1} \\ \alpha_ {2 1} & \alpha_ {2 2} & \ldots & \alpha_ {2 n} & x _ {2} \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ \alpha_ {n 1} & \alpha_ {n 2} & \ldots & \alpha_ {n n} & x _ {n} \\ y _ {1} & y _ {2} & \ldots & y _ {n} & z \end{array} \right| = \Delta z - \sum_ {i, j} (- 1) ^ {i + j} \Delta_ {i j} x _ {i} y _ {j}.
$$

若 $\Delta = 0$ 且诸 $\alpha_{ij}$ 属于一个域，证明上述行列式是 $x_1, x_2, \ldots, x_n$ 的一个线性形式与 $y_1, y_2, \ldots, y_n$ 的一个线性形式的乘积（利用 §5 习题 5 与 II §6 习题 8）。

给出一个例子，说明当标量环 A 不是域时上述结果不再成立（取 A 为环 $\mathbf{Z} / (6)$ 且 $n = 2$）。

## 解答

记原方阵为 $U$，其伴随矩阵为 $\operatorname{adj}(U)$。增广矩阵的行列式等于
$$
\Delta z-y^t\operatorname{adj}(U)x.
$$
可在通用不定元的分式域对最后一行减去 $y^tU^{-1}$ 乘前 $n$ 行，得到 $\Delta(z-y^tU^{-1}x)$，再用 $\Delta U^{-1}=\operatorname{adj}(U)$。所得为整数系数多项式恒等式，故任意特化都成立。展开伴随矩阵即得到题中余子式的符号及乘积。

在域上且 $\Delta=0$ 时，若 $\operatorname{rank}U\le n-2$，伴随矩阵为零。若秩为 $n-1$，由 $U\operatorname{adj}(U)=0$，伴随矩阵的像落在一维核中，故可写为两个向量的外积。于是该式是分别关于 $x,y$ 的两个线性形式之积（可把负号吸收进一个形式）。$n=1$ 时直接为 $-x_1y_1$。

题中建议的 $\mathbb Z/6\mathbb Z$ 不能产生反例，因为它是两个域的乘积。在两个分量中分别分解，再按中国剩余定理合并系数，仍得到所需分解。反例可取 $A=\mathbb Z/4\mathbb Z$，$U=\operatorname{diag}(2,2)$，则 $\Delta=0$，双线性式是 $2x_1y_1+2x_2y_2$。若它分解成 $(a x_1+b x_2)(c y_1+d y_2)$，则 $ac=bd=2$，$ad=bc=0$。若 $a$ 或 $c$ 是单位，后一组等式会迫使 $d=0$ 或 $b=0$，矛盾。若二者都不是单位，则均为偶数，$ac=0$，仍矛盾。

---
