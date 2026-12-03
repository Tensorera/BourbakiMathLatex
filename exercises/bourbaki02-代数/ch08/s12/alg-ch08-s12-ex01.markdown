## 题面

设 A 与 B 是 K-代数，M 是一个 A-模；把 $M \otimes B$ 视为代数 $C = A \otimes B$ 上的模。把 M 等同为 $M \otimes B$ 的一个 A-子模。

a) 证明包含关系 $M \cap \mathfrak{R}_{\mathrm{C}}(\mathrm{M} \otimes \mathrm{B}) \subset \mathfrak{R}_{\mathrm{A}}(\mathrm{M})$（考虑一个从 M 到某个单 A-模的 A-线性同态）。

b) 证明在下列每种情形中等号成立：

(i) A 在 $\mathbf{K}$ 上是有限维的。

(ii) A-模 M 是有限生成的，且 A 是一个由在 K 上有限维的子代数组成的右向定向族的并。

(iii) $M = A_{s}$，且 A 的根是幂零的。

（在情形 (i) 中，可证明每个从 $\mathrm{M} \otimes \mathrm{B}$ 到单 C-模 S 的同态都在 $\Re_{\mathrm{A}}(\mathrm{M})$ 上为零，办法是注意到 $\Re_{\mathrm{C}}(\mathrm{S})$ 为零。）

## 解答

记 $\operatorname{rad}_R N$ 为所有从 $R$-模 $N$ 到单 $R$-模的同态的核之交。

**(a)** 若 $m\notin\operatorname{rad}_A M$，取满射 $f:M\to T$ 到单 $A$-模，使 $t=f(m)\ne0$。$T\otimes_K B$ 是由 $t\otimes1$ 生成的非零循环 $C$-模，所以有极大子模，且任何真子模都不含此生成元。取一个单商，再与 $f\otimes1_B$ 复合，就得到一个在 $m\otimes1$ 上非零的同态。因此 $M\cap\operatorname{rad}_C(M\otimes_K B)\subset\operatorname{rad}_A M$。

**(b)(i)** 令 $J=\operatorname{rad} A$。有限维代数的 $J$ 幂零且 $A/J$ 半单，所以任意 $A$-模 $M$ 有 $\operatorname{rad}_A M=JM$。$J\otimes_K B$ 是 $C$ 的幂零双边理想，故消去每个单 $C$-模。于是 $(JM)\otimes_K B=(J\otimes_K B)(M\otimes_K B)$ 包含于 $\operatorname{rad}_C(M\otimes_K B)$，与 (a) 合并得等号。

**(b)(ii) 的部分结果。** 设 $f:M\otimes_K B\to S$ 到单 $C$-模，且 $m\in\operatorname{rad}_A M$。$f(m\otimes1)\in\operatorname{rad}_A S$，因为任意 $A$-线性映射保持模的根基。$B$ 的作用也保持 $\operatorname{rad}_A S$，故它是 $C$-子模，从而只能为 $0$ 或 $S$。所需的关键是排除后者时出现 $f(m\otimes1)\ne0$。

若额外假设 $B$ 也为有限维子代数的定向并，可如下排除。写 $s=f(m\otimes1)\ne0$，则 $S=Cs$。取 $M$ 的有限生成元 $m_i$，用 $C$ 的元素将各 $f(m_i\otimes1)$ 写成 $s$ 的像；这些元素中出现的有限个 $B$ 系数落在一个有限维子代数 $B_0$ 中。于是 $T=(A\otimes_K B_0)s$ 包含 $f(M\otimes1)$，且 $T$ 为有限生成的 $A$-模。因而 $s\in\operatorname{rad}_A T$。该根基是 $A\otimes_K B_0$-子模，含生成元 $s$ 就等于 $T$，与有限生成非零模有极大子模矛盾。原题只假设 $A$ 为定向并，以上有限生成性论证还不能处理任意 $B$。

若 $B$ 是交换代数，题中对 $A$ 的假设足以得到等号。先证对任意扩域 $L/K$，$m\otimes1$ 仍在 $(A\otimes_K L)$-模 $M\otimes_K L$ 的根基中。可化到 $M$ 为循环模：若 $M$ 由 $n$ 个元素生成，取矩阵环 $A'=M_n(A)$ 上的列模 $M^n$，它由生成元组成的一列生成。矩阵环的模等价把单模和根基相应地传送，且 $A'$ 仍为有限维子代数的定向并。于是设 $M=A/I$，其中 $I$ 是左理想，且 $m=a+I$。根基判别是对每个 $r\in A$，$1-ra$ 的类生成 $A/I$：一个不生成的类落在极大子模中，反之若某个单商中 $m$ 非零，便可选 $r$ 使 $rm$ 等于生成元的像。

固定含 $a$ 的有限维子代数 $A_0$，以其一组基为 $r$ 的坐标，暂让这些坐标为参数。对每个含 $A_0$ 的有限维阶段 $A_i$，令 $I_i=I\cap A_i$。$1-ra$ 不在此阶段生成 $A_i/I_i$ 的条件是闭的行列式条件。具体地，给 $A_i^\vee$ 赋予左作用 $(c\ell)(x)=\ell(xc)$，令 $W_i$ 为其中被 $I_i$ 消去的子空间。非生成等价于左乘 $1-ra$ 在 $W_i$ 上有非零核。事实上，若 $I_i+A_i(1-ra)$ 是 $A_i$ 的真左理想，可取一个消去该理想的非零线性形式，反过来也成立。取列满秩的最大阶子式即得闭条件，扩域后描述不变。

随 $i$ 增大，生成条件只能保持，故这些坏参数集合在代数闭包上递减。有限维仿射空间的 Noether 性使这一定向族稳定。任一代数闭包上的参数都在某个有限扩域 $L_0$ 中，按上一段已证的有限 $B_0=L_0$ 情形，$m\otimes1$ 仍在根基中。因此对应的 $1-ra$ 生成全模，而证明生成只使用有限多个 $A$ 元素，在某个 $A_i$ 中即成立。稳定的坏集合因此为空。对应最大阶子式生成单位理想的性质也沿域扩张下降，所以对任意扩域 $L$、任意 $r\in A_0\otimes_K L$，坏条件在该阶段也不成立。$A_0$ 可任选，推出 $m\otimes1$ 在任意扩域后的根基中。

最后，若 $B$ 交换，则在任一单 $C$-模 $S$ 上，$B$ 的作用嵌入 $\operatorname{End}_C(S)$ 中的一个交换整域（先除以作用的核）。其非零元素在这个除环中可逆，故作用延拓到其分式域 $L$，并仍与 $A$ 交换。$S$ 对 $A\otimes_K L$ 也是单的，因为其任何子模必为 $C$-子模。$M\to S$ 延拓为 $M\otimes_K L\to S$，扩域根基性质说明它消去 $m\otimes1$。这证明交换 $B$ 情形。对一般非交换 $B$，本小问仍缺证明。

**(b)(iii)** 此时 $\operatorname{rad}_A(A)=J$，而 $M\otimes_K B=C$ 是左正则模。题设使 $J\otimes_K B$ 幂零，故 $J\otimes1\subset\operatorname{rad} C$，用 (a) 即得等号。

---
