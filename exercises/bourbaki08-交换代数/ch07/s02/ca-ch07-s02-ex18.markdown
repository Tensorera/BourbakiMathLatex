## 题面

**第 18 题**

设 A 是一个环，它是由一族右有向的子环 $A_{\alpha}$ 的并，而这些子环都是 Dedekind 整环。假设：对于 $A_{\alpha}$ 的每个素理想 p，存在 $\beta \geqslant \alpha$，使得 $A_{\beta}$ 中至少有两个不同的素理想位于 p 之上。

**(a)** 证明所有代数整数构成的环（$\mathbf{Z}$ 在 $\mathbf{C}$ 中的整闭包）满足上述条件（参见第五章，§ 2，习题 6）。

**(b)** $v$设  是  上的真赋$\mathbf{A}$$z \in \mathbf{A}$ 设 $v(z) > 0$$\mathfrak{a}$  是$\mathbf{A}$ $x$$v(x) \geqslant v(z)$ $\mathbf{A}: \mathfrak{a} = \mathbf{A}$是$\mathfrak{a}$  上的真赋值， 且 ，并$m$$\mathbf{A}$$\mathfrak{a}\mathrm{A}_{m}$ 设  是  上的真赋值， 且$\mathrm{A}_{\mathfrak{m}}$ ，并设  是  中由满足  的 x 组成的理想。证明 ，从而  不可逆，尽管对于  的每个极大理想 m， 是赋值环  中的主理想（参见第二章，§ 5，第 6 节，定理 4）。

**(c)** 由 (a) 和 (b) 得到一个完全整闭但不是 Krull 整环的 Prüfer 整环例子（参见习题 15 (c) 和 17 (b) 以及第五章，§ 1，习题 14）。

## 解答

**(a)** 这里的分裂条件须指非零素理想：整扩张的整环层中，零理想不能分裂。对任意数域 $E$ 的整数环及一个非零素理想 $\mathfrak p$，取另一个奇剩余特征的素理想 $\mathfrak q$。用中国剩余定理选 $d$，使 $d\equiv0\bmod\mathfrak p$，且 $1+4d$ 模 $\mathfrak q$ 是非平方。$T^2-T-d$ 在 $E$ 上不可约（若有根，根整于整数环，归约便会在 $\mathfrak q$ 处有根）。但模 $\mathfrak p$ 为 $T(T-1)$，两根在任何特征均互异。所以在该二次扩张的整数环中有两个不同素理想位于 $\mathfrak p$ 之上，见第 V 章 §2 习题 6 的上升论证。

**(b)** 原题仅假设定向并及在某个有限层分裂，尚不能推出 $A:\mathfrak a=A$。反例是在 $\overline{\mathbb Q}$ 上固定一个扩张 $\ell$ 阶赋值 $v$，并写 $V$ 为其赋值环。对各有限数域 $E$，取整数环 $O_E$ 及把其任意有限个 $v$ 值为零的元素倒置所得的所有局部化。它们是 $V$ 的 Dedekind 子环，构成定向族（取合成域并同时倒置原有元素）。其并就是 $V$，因为 $V\cap E=(O_E)_{\mathfrak p_E}$，其中 $\mathfrak p_E$ 是该赋值的中心。每个有限层的非零素理想仍可在更高层分裂：按 (a) 取相应二次扩张，再倒置同一批分母，两个上方素理想均避开它们。但在这个并环中取 $z=\ell$，则 $\mathfrak a=zV$，故 $V:\mathfrak a=z^{-1}V$ 严格大于 $V$。问题在于有限层的另一个分支可被未来的局部化消去。

补充每一层的素理想都能上提到 $A$（例如各层包含都是整扩张）后，题意中的主张成立。先由习题 15 (c)，$A$ 为 Prüfer 环。其每个非零素理想都极大：若有 $0\ne P\subseteq M$，取 $0\ne x\in P$，则自包含 $x$ 的一层起，两素理想的收缩都是非零素理想，因而相等，故 $P=M$。令 $\mathfrak p$ 为 $v$ 的中心。它非零且极大，而 $V_v=A_{\mathfrak p}$：后者是包含于 $V_v$ 的赋值环，二者中心相同；若 $x\in V_v\setminus A_{\mathfrak p}$，则 $x^{-1}$ 在其极大理想中，因而在 $V_v$ 中不可逆，与 $x\in V_v$ 矛盾。

所以 $\mathfrak a A_{\mathfrak p}=zA_{\mathfrak p}$。若 $\mathfrak m\ne\mathfrak p$，选 $y\in\mathfrak p\setminus\mathfrak m$；$y,z$ 同在一 Dedekind 层，而 $v$ 限制到该层分式域等价于其中心的离散赋值（包含相应的离散赋值环，且中心非零）。故某个 $y^n$ 在 $\mathfrak a$ 中而在 $\mathfrak m$ 外，得到 $\mathfrak a A_{\mathfrak m}=A_{\mathfrak m}$。这些局部主性在不加上提条件时也成立。

若 $u\in A:\mathfrak a$，则 $u\in A_{\mathfrak m}$ 对每个 $\mathfrak m\ne\mathfrak p$ 成立。若 $u\notin A$，只能有 $u\notin A_{\mathfrak p}$。取一个含有 $z$ 及 $u$ 的分式表示的有限层，则 $u$ 在其 $\mathfrak p$ 的收缩处取负值。按题设在更高层有两个不同分支，至少一个不同于 $\mathfrak p$ 的收缩。将这个分支上提到 $A$ 的极大理想 $\mathfrak m\ne\mathfrak p$，$u$ 在该层分支仍取负值，且 $A_{\mathfrak m}$ 在此分式域上的限制正是该分支的离散赋值环（同样由包含关系与非零中心）。所以 $u\notin A_{\mathfrak m}$，矛盾。故 $A:\mathfrak a=A$，而 $\mathfrak a\ne A$，所以 $\mathfrak a$ 不可逆。

**(c)** 对所有代数整数构成的环，整数环各层的包含为整扩张，上提条件满足。它是 Prüfer 环（习题 15 (c)），并且是 $\mathbb Z$ 在代数扩张中的整闭包，故由第 V 章 §1 习题 14 完全整闭。由 (b) 存在非零不可逆理想；若它还为 Krull 环，由习题 17 (b) 应是 Dedekind 环，全部非零理想可逆，矛盾。

---
