## 题面

¶ 在习题11的记号下，设B为商环

$$
\mathrm{A} / (\mathrm{AX} ^ {2} + \mathrm{AY} ^ {2} + \mathrm{AZ} ^ {2})
$$

并设 G 为 B-模 E ⊗A B。证明在 T²(G) 中，模 $J_{2}^{\prime\prime}$ 不同于自同态 $z \mapsto az$ 的核（方法类似于习题 11 的方法）。

## 解答

现在 $G=B^3/Bx$，其中 $B=K[X,Y,Z]/(X^2,Y^2,Z^2)$，$x=(X,Y,Z)^{\mathsf T}$。仍有 $T^2(G)=\mathbf M_3(B)/R$，其中 $R=\{xu^{\mathsf T}+v x^{\mathsf T}\}$，而 $\mathfrak J_2''(G)$ 是对称矩阵的像。令 $C$ 是严格上三角矩阵，其第 $(i,j)$ 项在 $i<j$ 时为 $x_i x_j$。因 $x_i^2=0$，

$$
C+C^{\mathsf T}=xx^{\mathsf T}\in R,
$$

所以 $C$ 的类属于 $\ker a$。

若其类在 $\mathfrak J_2''(G)$ 中，则 $C$ 可以写成一个对称矩阵加上 $xu^{\mathsf T}+v x^{\mathsf T}$。取 $C+C^{\mathsf T}$，得到

$$
xx^{\mathsf T}=xw^{\mathsf T}+w x^{\mathsf T},\qquad w=u+v.
$$

右边可只取 $w$ 的一次部分来比较次数二的系数。记 $\lambda_i$ 为 $w_i$ 中 $x_i$ 的系数。比较每个 $(i,j)$ 项中的 $x_ix_j$（$i<j$），得 $\lambda_i+\lambda_j=1$。把三条等式相加，在特征 $2$ 中左边为零、右边为 $1$，矛盾。因此 $C$ 的类不在 $\mathfrak J_2''(G)$ 中，而确在 $\ker a$ 中，所以两个模不同。

---
