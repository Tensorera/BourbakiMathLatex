## 题面

证明8个不定元中的多项式恒等式

$$
\begin{array}{r l} & (\mathrm{X} _ {1} ^ {2} + \mathrm{X} _ {2} ^ {2} + \mathrm{X} _ {3} ^ {2} + \mathrm{X} _ {4} ^ {2}) (\mathrm{Y} _ {1} ^ {2} + \mathrm{Y} _ {2} ^ {2} + \mathrm{Y} _ {3} ^ {2} + \mathrm{Y} _ {4} ^ {2}) \\ & \qquad = (\mathrm{X} _ {1} \mathrm{Y} _ {1} - \mathrm{X} _ {2} \mathrm{Y} _ {2} - \mathrm{X} _ {3} \mathrm{Y} _ {3} - \mathrm{X} _ {4} \mathrm{Y} _ {4}) ^ {2} \\ & \qquad + (\mathrm{X} _ {1} \mathrm{Y} _ {2} + \mathrm{X} _ {2} \mathrm{Y} _ {1} + \mathrm{X} _ {3} \mathrm{Y} _ {4} - \mathrm{X} _ {4} \mathrm{Y} _ {3}) ^ {2} \\ & \qquad + (\mathrm{X} _ {1} \mathrm{Y} _ {3} + \mathrm{X} _ {3} \mathrm{Y} _ {1} + \mathrm{X} _ {4} \mathrm{Y} _ {2} - \mathrm{X} _ {2} \mathrm{Y} _ {4}) ^ {2} \\ & \qquad + (\mathrm{X} _ {1} \mathrm{Y} _ {4} + \mathrm{X} _ {4} \mathrm{Y} _ {1} + \mathrm{X} _ {2} \mathrm{Y} _ {3} - \mathrm{X} _ {3} \mathrm{Y} _ {2}) ^ {2}. \end{array}
$$

（将第 5 号的公式 (32) 应用于一个适当的四元数代数。）

## 解答

在基环 $A=\mathbf Z[X_1,\ldots,X_4,Y_1,\ldots,Y_4]$ 上取类型 $(-1,-1)$ 的四元数代数。写 $x=X_1+X_2i+X_3j+X_4k$ 与 $y=Y_1+Y_2i+Y_3j+Y_4k$。此代数的范数为四个坐标的平方和。乘法给出 $i^2=j^2=k^2=-1$，以及 $ij=k$、$jk=i$、$ki=j$，反序积取负。因此 $xy$ 的标量坐标是

$$
X_1Y_1-X_2Y_2-X_3Y_3-X_4Y_4,
$$

三个纯坐标依次是

$$
\begin{aligned}
&X_1Y_2+X_2Y_1+X_3Y_4-X_4Y_3,\\
&X_1Y_3+X_3Y_1+X_4Y_2-X_2Y_4,\\
&X_1Y_4+X_4Y_1+X_2Y_3-X_3Y_2.
\end{aligned}
$$

故题式的两边分别为 $N(x)N(y)$ 与 $N(xy)$。由 $\overline{xy}=\bar y\bar x$ 和 $y\bar y=N(y)\in A$，有 $(xy)\overline{xy}=xN(y)\bar x=N(x)N(y)$，从而恒等式成立。

---
