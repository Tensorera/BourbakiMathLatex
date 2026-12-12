## 题面

**第 4 题**

设 A 是一个（交换）环，B 是一个包含 A 的（不必交换的）环。假设左 A-模 B 是投射的且有限生成的。证明 A 是 B 的直因子。（归结到 A 是局部环的情形，并利用 § 3 第 2 节命题 5 的推论 1。）

## 解答

需构造左 $A$-线性泛函 $B\to A$ 将 $1$ 送到 $1$。对任一极大理想 $\mathfrak m$，$1\notin\mathfrak mB$：若 $1=\sum_i a_i b_i$，$a_i\in\mathfrak m$，在右边乘任意 $b\in B$ 即得 $B=\mathfrak m B$。局部化并用 Nakayama 得 $B_\mathfrak m=0$，却与 $A_\mathfrak m\hookrightarrow B_\mathfrak m$ 矛盾。因 $B_\mathfrak m$ 是有限自由左 $A_\mathfrak m$-模，$1$ 的剩余类非零，故某个坐标为单位。取相应坐标泛函并除以该单位，得到局部泛函在 $1$ 处为 $1$。

因 $B$ 有限投射，$\operatorname{Hom}_A(B,A)$ 与局部化交换。于是求值映射 $f\mapsto f(1)$ 的像理想在每个极大理想处都是全环，故原像理想就是 $A$。取一个求值为 $1$ 的泛函，其限制到 $A\subset B$ 是恒等，故 $A$ 为直因子。

---
