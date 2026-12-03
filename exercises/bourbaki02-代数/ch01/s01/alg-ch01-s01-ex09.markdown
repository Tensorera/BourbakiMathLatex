## 题面

在集合 E 上，映射 $(x,y)\mapsto x$ 与 $(x,y)\mapsto y$ 是互为相反的结合律。

## 解答

记 $L(x,y)=x$、$R(x,y)=y$。对每个 $x,y,z\in E$，

$$
L(L(x,y),z)=x=L(x,L(y,z)),\qquad
R(R(x,y),z)=z=R(x,R(y,z)).
$$

所以两律都结合。由于 $R(x,y)=L(y,x)$，它们互为反合成律。

---
