## 题面

**第 15 题** ¶

设 B 是一个 Azumaya A-代数（习题 14）。

**(a)** 证明 B 的中心与 B 的子环 A 相同，并且是 A-模 B 的一个直因子（参看第 I 章 § 2 习题 21 及第 II 章 § 5 习题 4）。

**(b)** 证明：对 B 的每个双边理想 $\mathfrak{b}$ ，有 $\mathfrak{b} = (\mathfrak{b} \cap A)B$ 。（首先注意 B 在 A-模 B 的每个自同态下稳定，并利用 B 到 A 的投射的存在性。）

## 解答

**(a)** 忠实性使 $A\to B$ 单射。由第 4 题，存在 $A$-线性投射 $\pi:B\to A$，且 $\pi(1)=1$。若 $z\in Z(B)$，则右乘 $z$ 与每个左右二侧乘法 $x\mapsto bxb'$ 交换，从而因 Azumaya 的包络作用满射，与每个 $A$-线性自同态都交换。对 $\pi$ 视为 $B$ 的自同态，在 $1$ 处代入交换关系得 $\pi(z)=z\pi(1)=z$，故 $z\in A$；反向由 $A$-代数定义成立。所求直因子就是该投射。

**(b)** 双边理想 $\mathfrak b$ 对所有 $x\mapsto bxb'$ 保持稳定，因而对于所有 $A$-线性自同态稳定（题面的稳定对象应为 $\mathfrak b$）。取 $B$ 的有限投射对偶族 $(x_i,f_i)$，即 $z=\sum_i x_i f_i(z)$。对 $z\in\mathfrak b$，线性自同态 $x\mapsto f_i(x)1$ 给 $f_i(z)\in A\cap\mathfrak b$，所以 $z\in(A\cap\mathfrak b)B$。反向由理想性显然。

---
