## 题面

设 F、G 为两个集合，R 为 F 上的一个等价关系，p 为 F 到 F/R 的典范映射，且 f 为 G 到 F/R 的一个满射。证明存在一个集合 E、一个 E 到 F 的满射 g，以及一个 E 到 G 的满射 h，使得 $p \circ g = f \circ h$ .

## 解答

取纤维积
$$
E=\{(x,y)\in F\times G:p(x)=f(y)\},\qquad
g(x,y)=x,\qquad h(x,y)=y.
$$
在 $E$ 上 $pg=fh$。对给定 $x\in F$，由 $f$ 满射可取 $y$ 满足 $f(y)=p(x)$，所以 $g$ 满射。对给定 $y\in G$，由 $p$ 满射可取 $x$ 满足 $p(x)=f(y)$，所以 $h$ 满射。

---
