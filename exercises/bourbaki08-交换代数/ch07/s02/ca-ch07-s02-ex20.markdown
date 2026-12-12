## 题面

**第 20 题**

设 A 是 Dedekind 整环，K 是其分式域，L 是 K 的有限代数扩张，B 是 A 在 L 中的整闭包，它是 Dedekind 整环。设 f 是 B 的一$A \subset C \subset B$$p'$$B/p'$$A/(p' \cap A)$ Dedekind 整环，K 是其分式域，L 是$p'$$p'$设 A 是 Dedekind 整环，K 是其分式域，L 是 K 的有$C_{0} = A + f$$A + f$是 K 的有限代数扩张，B 是 A 在 L 中的整闭包，它是 Dedekind 整环。设 f 是 B 的一个理想。要存在一个环 C，使得 ，且 f 是 B 在 A 中的导子（第五章，§ 1，第 5 节），必要且充分条件是：对于 B 的每个包含 f 的素理想 ，若域  同构于 （剩余次数为 1 的素理想），则 f 与 p' 在 f 中的传递子 f:  在 A 中的交相等。（注意：如果存在这样的环 C，则 B 在环  中的导子也等于 f；因此 C 的存在等价于这样的事实： 不包含异于 f 且包含 f 的 B 理想。要证明后一条件等价于命题中的条件，将问题化为 A 是离散赋值环的情形。）

## 解答

题意是使 $\mathfrak f$ 成为 $B$ 在中间环 $C$ 中的导子。先取 $\mathfrak f\ne0$。若有这样的 $C$，必有 $C_0=A+\mathfrak f\subseteq C$，所以 $C_0$ 的导子仍是 $\mathfrak f$。反之若 $C_0$ 有所需导子，本身即可取作 $C$。因此问题等价于：$A+\mathfrak f$ 不含任何严格大于 $\mathfrak f$ 的 $B$ 理想。

$B/\mathfrak f$ 是有限个离散赋值商环的积。对每个 $\mathfrak p'\supseteq\mathfrak f$，写
$$
J_{\mathfrak p'}=(\mathfrak f:\mathfrak p')/\mathfrak f .
$$
在 $\mathfrak p'$ 的因子中它正是最后一个非零极大理想幂的剩余层，在其他因子中为零。因此这些 $J_{\mathfrak p'}$ 恰是全部极小非零理想，每个是 $k'=B/\mathfrak p'$ 上的一维向量空间，且任一非零理想至少含一个。故只须判定何时 $C_0/\mathfrak f$ 含 $J_{\mathfrak p'}$。

置 $\mathfrak p=\mathfrak p'\cap A$、$k=A/\mathfrak p$。$C_0/\mathfrak f$ 与这个一维 $k'$ 空间的交，是由 $A$ 的像给出的 $k$ 向量空间
$$
(\,A\cap(\mathfrak f:\mathfrak p')\,)/(\,A\cap\mathfrak f\,).
$$
它被 $\mathfrak p$ 零化，因为 $\mathfrak p(\mathfrak f:\mathfrak p')\subseteq\mathfrak f$。所以在 $\mathfrak p$ 处局部化不改变它；而在 $A_{\mathfrak p}$ 中它是两个嵌套理想的商，且被极大理想零化，故由离散赋值只可能有维数 $0$ 或 $1$。因此若 $[k':k]>1$，全体 $J_{\mathfrak p'}$ 不会被包含；若 $[k':k]=1$，则全体被包含恰当这个交非零，亦即两收缩不同。排除所有这种包含，恰得到题列的等式判据。

若 $\mathfrak f=B$，取 $C=B$，条件空泛。若 $\mathfrak f=0$，则 $L\ne K$ 时可取 $C=A$：若非零 $b$ 使 $bB\subset A$，则 $b\in A$ 且 $B\subset K$，矛盾。若 $L=K$，则 $B=A$，唯一导子为 $A$，所以零导子不出现；以非零素理想的剩余域表述的题列判据应限于非零 $\mathfrak f$。

---
