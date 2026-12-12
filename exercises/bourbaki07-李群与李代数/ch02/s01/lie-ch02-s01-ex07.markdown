## 题面

**第 7 题**

假设 K 是域。令 E 为满足以下条件的双代数：

**(i)** E 是余交换的；

**(ii)** E 有逆运算（《代数》，第 III 章，§ 11，习题 4）；

**(iii)** $\mathrm{P(E)} = \{0\}$；

**(iv)** E 在 K 上有限秩。

令 $\mathbf{E}'$ 表示余代数 E 的对偶 K-代数。令 G 表示满足 $g \in \mathbf{E}$ 且 $\varepsilon(g) = 1$ 的 $c(g) = g \otimes g$ 所成的集合；它是一个群（参见习题 4）。

**(a)** 令 $g \in \mathbf{G}$，令 $\mathfrak{m}_g$ 为从 $u \mapsto u(g)$ 到 $\mathbf{E}'$ 的同态 $\mathbf{K}$ 的核。证明 $\mathfrak{m}_g = \mathfrak{m}_g^2$（使用习题 6 将其归结为 $g = 1$ 的情形；然后应用习题 5）。

**(b)** 假设 K 代数闭。证明理想 $m_{g}$ 是 $E'$ 的唯一极大理想；推出它们的交为 $\{0\}$，$E'$ 可认作乘积 $K^{G}$，并且 E 可认作有限群 G 的双代数 K[G]（参见习题 3）。

## 解答

**(a)** 在 $g=1$ 时，第 5 题给出 $\dim\mathfrak m_1/\mathfrak m_1^2=\dim P(E)=0$。对任意 $g\in G$，第 6 题的 $L_g$ 对偶为 $E'$ 的自同构，且 $(L_g^*u)(1)=u(g)$，故它把 $\mathfrak m_g$ 及其平方分别送到 $\mathfrak m_1$ 及其平方，得到 $\mathfrak m_g=\mathfrak m_g^2$。

**(b)** 余交换性使 $A=E'$ 为有限维交换 $K$-代数。对任一极大理想 $\mathfrak m$，商域 $A/\mathfrak m$ 是 $K$ 的有限扩张；由代数闭性，它等于 $K$。商同态是 $A$ 上的线性泛函。用有限维对偶，可唯一写成 $u\mapsto u(g)$。它保持单位给出 $\varepsilon(g)=1$，保持乘法给出 $c(g)=g\otimes g$（用 $A\otimes A$ 与 $E\otimes E$ 的完全对偶）。故极大理想恰为 $\mathfrak m_g$。

局部化在每个 $\mathfrak m_g$ 处，极大理想等于其平方，又有限生成，故由 Nakayama 引理该局部极大理想为零。于是 $\bigcap_g\mathfrak m_g$ 的每个元素在全部极大理想处局部化为零，因而自身为零：若元素非零，其真零化理想包含在某个极大理想中，在该处不会变零。$G$ 由第 4 题线性无关，故它是有限集。中国剩余定理给出求值同构 $E'\simeq K^G$。其对偶表明各 $g$ 构成 $E$ 的基；在此基上的代数乘法为群乘法，余乘法为 $g\mapsto g\otimes g$，故 $E\simeq K[G]$ 为双代数同构。

---
