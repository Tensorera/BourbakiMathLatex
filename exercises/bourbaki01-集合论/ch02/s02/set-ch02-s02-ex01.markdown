## 题面

设 $R\{x, y\}$ 是一个关系，字母x和y互不相同；设z为与x和y均不同的字母，且不出现在

$R\{x, y\}$ 。证明关系 $(\exists x)(\exists y)R\{x, y\}$ 等价于

$(\exists z)(z$ 是一个有序对，且 $R\{\mathrm{pr}_1z, \mathrm{pr}_2z\}$ )

并且关系 $(\forall x)(\forall y)R\{x, y\}$ 等价于

$$
(\forall z) ((z \text {   是有序对 }) \Longrightarrow R \{\mathrm{pr} _ {1} z, \mathrm{pr} _ {2} z \}).
$$

## 解答

任意 $(x,y)$ 是有序对，且其投影为 $x,y$。反之，若 $z$ 是有序对，则 $z=(\operatorname{pr}_1z,\operatorname{pr}_2z)$。因此，对存在量词可分别将见证 $x,y$ 换成 $z=(x,y)$，或将见证 $z$ 换成其两个投影。对全称量词，若对所有 $x,y$ 成立，则对每个有序对代入两投影；若对每个有序对成立，则把任意 $x,y$ 代入 $z=(x,y)$。$z$ 不出现在原关系中，保证这些代入不捕获自由字母。

---
