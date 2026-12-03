## 题面

设 $\mathbf{K}$ 是特征为 $p > 0$ 的域，$\mathbf{E}$ 是 $\mathbf{K}$ 的一个扩张，$\mathbf{F}$ 是 $\mathbf{E}$ 的一个可分扩张。证明下列三个性质中的任意两个蕴含第三个：

a) B 是一个 $p$ -基（E 在 $\mathbf{K}(\mathbf{E}^p)$ 上的）；

b) C 是一个 $p$ -基（$\mathbf{F}$ 在 $\operatorname{E}(\mathbf{F}^p)$ 上的）；

c) $\mathbf{B} \subset \mathbf{E}$ ，$\mathbf{B} \cup \mathbf{C}$ 是一个 $p$ -基（$\mathbf{F}$ 在 $\mathbf{K}(\mathbf{F}^p)$ 上的），且 $\mathbf{B} \cap \mathbf{C} = \emptyset$ 。（利用如下事实：若 $(c_{\mu})$ 是向量 E-空间 $\mathbf{F}$ 的一组基，则 $(c_{\mu}^p)$ 是 $\mathbf{K}(\mathbf{E}^p)[\mathbf{F}^p]$ 在 $\mathbf{K}(\mathbf{E}^p)$ 上以及 $\mathbf{E}[\mathbf{F}^p]$ 在 $\mathbf{E}$ 上的一组基。）

## 解答

记 $D=K(E^p)$、$J=K(F^p)$、$H=E(F^p)$。由于 $F/E$ 可分，$F^p$ 与 $E$ 在 $E^p$ 上线性不相交。取 $F^p/E^p$ 的向量空间基 $(w_i)$，其标量扩张分别给出 $J/D$ 与 $H/E$ 的基。事实上相应张量积注入 $F$，又因 $E/E^p$ 及其中间域 $D/E^p$ 代数而为域。因此乘法诱导 $E\otimes_D J\simeq H$。特别地，$E$ 中一族元素是 $E/D$ 的基，当且仅当它在 $H/J$ 中为基，后者向前的结论可由标量扩张忠实性得到。对 $B$ 的 $p$-单项式应用此事实，a) 等价于 $B\subset E$ 且 $B$ 为 $H/J$ 的 $p$-基。

若 a)、b) 成立，则 $C$ 不含 $E$ 的元素，两个 $p$-基的单项式逐级相乘给出 $F/J$ 的基，故有 c)。若 a)、c) 成立，将关于 $B\cup C$ 的单项式按 $C$ 的指数分组，就得到 b)。最后设 b)、c) 成立。任意 $h\in H$ 可用 $C$ 的 $p$-单项式在 $J(B)$ 上展开，因为 $F=J(B,C)$ 且 $C^p\subset J$。比较它在 $H$ 上的唯一展开，常数项为 $h$，其余系数为零，故 $h\in J(B)$。于是 $H=J(B)$，而 c) 保证 $B$ 的单项式在 $J$ 上无关，故得 a)。

---
