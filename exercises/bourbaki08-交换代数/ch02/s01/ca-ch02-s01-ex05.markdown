## 题面

**第 5 题**

**(a)** 设 A 是 Noether 环，$\mathfrak{a}$ 是 A 的理想。证明存在有限多个素理想 $\mathfrak{p}_i$ ( $1 \leqslant i \leqslant r$ )，使得 $\mathfrak{p}_1\mathfrak{p}_2 \ldots \mathfrak{p}_r \subset \mathfrak{a}$ 。（用反证法，在包含 $\mathfrak{a}$ 、异于 A 且不含任何素理想有限积的理想之中考虑一个极大元；

另一方面注意，若理想 b 不是素的，则存在两个包含 b、异于 b 且满足 cd ⊂ b 的理想 c、d。）（参见第 IV 章。）

若 A 是整环且 $a \neq 0$ ，则可设诸 $p_{i} \neq 0$ 。

**(b)** 给出一个非 Noether 环 A 的例子，使 (a) 的结论不成立。（例如取 A 为 [0, 1] 上连续实值函数所成的环。）

## 解答

**(a)** 若结论对某个真理想 $\mathfrak a$ 不成立，由升链条件在所有此类包含 $\mathfrak a$ 的理想中取极大者 $\mathfrak b$。它自身不是素理想，否则一个因子就已足够。取 $x,y\notin\mathfrak b$ 且 $xy\in\mathfrak b$。两严格扩张 $\mathfrak c=\mathfrak b+(x)$、$\mathfrak d=\mathfrak b+(y)$ 满足 $\mathfrak c\mathfrak d\subseteq\mathfrak b$（于是两者都是真理想）。由极大性，各包含素理想的有限积，于是两积相乘得到 $\mathfrak b$ 包含一个素理想有限积，矛盾。若 $\mathfrak a=A$，可直接用空积。若 $A$ 为整环且 $\mathfrak a\ne0$，以上过程得到的素理想都可选为包含 $\mathfrak a$ 的理想，因此非零：在反证中只考虑这种素因子，若 $\mathfrak b$ 自身素它也符合条件。

**(b)** 取 $A=\prod_{n\ge1} k$，其中 $k$ 为域。单坐标幂等元 $e_n$ 所生成的有限支撑理想给出严格升链 $(e_1)\subsetneq(e_1,e_2)\subsetneq\cdots$，故 $A$ 非 Noether。任一素理想至多遗漏一个 $e_n$，因 $e_ne_m=0$ 对 $n\ne m$ 成立。因此任取有限多个素理想，总有某个 $e_n$ 在它们之中全部出现。其乘积 $e_n^r=e_n\ne0$ 属于该素理想积。因此零理想不包含任何素理想有限积。

---
