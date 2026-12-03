## 题面

除非另有明确说明，本文所考虑的所有环均假定为交换环。

a) 设 $\mathbf{K}$ 是一个域，其代数闭包 $\mathbf{E}$ 是 $\mathbf{K}$ 的素数次 $q$ 扩张。证明 $\mathbf{K}$ 是完全域（V，第 7 页）。

b) 证明 q 不同于 K 的特征（V，第 162 页，习题 9）。

c) 证明K包含q次单位根，且E是形如 $X^{q}-a$ 的不可约多项式的分裂域；由此推出q=2（否则，利用习题5，V，第161页推出 $X^{q^{2}}-a$ 将是不可约的）。同时证明 -a 在 K 中是平方（见 V，前引），-1 在 K 中不是平方，并且 $E = K(i)$ ( $i^{2} = -1$ ).

d) 现在假设 K 的代数闭包 E 在 K 上具有任意有限次数 $\neq1$ 。证明 $i\notin K$ 且 $\mathrm{E}=\mathrm{K}(i)$ （若 $\mathrm{E}\neq\mathrm{K}(i)$ ，用伽罗瓦理论证明会存在一个域 F 使得 $\mathrm{K}(i)\subset\mathrm{F}\subset\mathrm{E}$ ，并且 E 在 F 上的次数为素数；然后应用 c)）。由此推出 K（在某个适当的序下）是一个极大序域（用归纳法证明 K 中任意 n 个平方的和是 K 中的平方；为了证明 $a^{2}+b^{2}$ 是平方，考虑平方根 $x+iy$ （ $a+ib$ 在 $\mathrm{K}(i)$ 中的）).

## 解答

**(a)** 若 $\operatorname{char}K=p>0$ 且 $K$ 不完全，可取 $a\in K\setminus K^p$。对每个 $r\ge1$，$a$ 的 $p^r$ 次根的纯不可分次数为 $p^r$，因为它的任何较低 $p$ 次幂若属于 $K$，都会给出 $a$ 在 $K$ 中的一个 $p$ 次根。这与它们全属于有限扩张 $E$ 矛盾。特征 $0$ 时当然完全。因而 $E/K$ 是 Galois 扩张。

**(b)** 若 $q=\operatorname{char}K=p$，Galois 群是循环群，取生成元 $\sigma$。有限可分扩张的迹 $\operatorname{Tr}_{E/K}:E\to K$ 为非零 $K$-线性映射，故满射。$\sigma-1$ 的像包含于迹的核，二者维数同为 $p-1$，所以相等。因 $\operatorname{Tr}(1)=p=0$，可取 $u\in E$ 使 $\sigma(u)-u=1$。则 $a=u^p-u$ 固定于 $\sigma$，属于 $K$，但方程 $z^p-z=a$ 在 $K$ 中无解。否则 $u-z\in\mathbb F_p\subset K$，与 $\sigma(u)-u=1$ 矛盾。现在取 $b\in E$ 使 $\operatorname{Tr}(b)=a$，并在代数闭域 $E$ 中取 $c$ 使 $c^p-c=b$。取迹即得 $\operatorname{Tr}(c)^p-\operatorname{Tr}(c)=a$，矛盾。因此 $p\ne q$。

**(c)** 若 $\zeta\in E$ 是本原 $q$ 次单位根，则 $[K(\zeta):K]$ 整除 $q$，且由 $\zeta$ 满足 $1+T+\cdots+T^{q-1}=0$，这次数小于 $q$。故 $\zeta\in K$。Galois 生成元 $\sigma$ 的 $K$-线性作用满足 $T^q-1$，此式在 $K$ 中分解为互异一次因子。因为 $\sigma\ne1$，存在非零向量 $u$ 的特征值是一非平凡 $q$ 次单位根，记为 $\xi$。于是 $u^q=a\in K$ 且 $u\notin K$，故 $E=K(u)$，$T^q-a$ 不可约且在 $E$ 中分裂。

取 $v\in E$ 使 $v^q=u$，则 $N(v)^q=N(u)=a\xi^{q(q-1)/2}$，其中 $N=N_{E/K}$。若 $q$ 为奇数，末项等于 $a$，使 $a$ 成为 $K$ 中的 $q$ 次幂，与不可约性矛盾。所以 $q=2$，式子变为 $N(v)^2=-a$。令 $b=N(v)$，则 $i=u/b$ 满足 $i^2=-1$。$i\notin K$，因为 $u\notin K$，且 $E=K(i)$。

**(d)** 对任意有限非平凡的代数闭包扩张 $E/K$，由 (a) 的同一证明，$K$ 完全且 $E/K$ 是有限 Galois 扩张。取 $i\in E$ 满足 $i^2=-1$。若 $E\ne K(i)$，有限群 $\operatorname{Gal}(E/K(i))$ 含有一个素数阶子群，令 $F$ 为它的固定域。则 $[E:F]$ 为素数且 $i\in F$，与 (c) 矛盾。因此 $E=K(i)$ 且 $i\notin K$。特征于是不同于 $2$。

对 $a,b\in K$，在 $E$ 中取 $x+iy$ 为 $a+ib$ 的平方根。取范数得 $a^2+b^2=(x^2+y^2)^2$，归纳得每个平方和都是平方。又 $-1$ 不是平方，故平方锥是正规的。对任意 $t\in K^\times$，取其平方根 $x+iy$，则 $2xy=0$，所以 $t$ 或 $-t$ 在 $K$ 中为非零平方。平方锥因此给出全序。代数闭包为 $K(i)$ 的这个序域，按实闭域的判据即为极大序域。

---
