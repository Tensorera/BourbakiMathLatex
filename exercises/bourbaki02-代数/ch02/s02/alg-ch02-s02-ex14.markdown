## 题面

设 A 为一个环。证明：对于每一个 A-模 M，都存在一个内射 A-模 I，使得 M 同构于 I 的一个子模。（取 C = Z，应用习题 13(d)，并利用习题 11(b) 以及每个 A-模都是某个自由 A-模的商模这一事实。）

## 解答

取 $J=\mathbb Q/\mathbb Z$，它内射，且每个非零循环群都有到 $J$ 的非零同态。对有限阶 $n>1$ 的生成元可取值 $1/n+\mathbb Z$，对无限阶生成元可取值 $1/2+\mathbb Z$。再由内射性延拓，知 $J$-值同态能分离任意阿贝尔群中的点。

若 $M$ 为左 $A$-模，令 $M^\vee=\operatorname{Hom}_{\mathbb Z}(M,J)$，赋予右作用 $(f a)(x)=f(ax)$。求值映射 $M\to\operatorname{Hom}_{\mathbb Z}(M^\vee,J)$ 左线性且单射。取右自由 $A$-模 $P$ 满射到 $M^\vee$，转置给出 $\operatorname{Hom}_{\mathbb Z}(M^\vee,J)\hookrightarrow\operatorname{Hom}_{\mathbb Z}(P,J)$。后者由习题 13(d) 为内射左模，故两单射复合即为所求。对右模交换左右即可。

---
