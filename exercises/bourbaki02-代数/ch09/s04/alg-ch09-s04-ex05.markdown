## 题面

a) 设 B 是一个环，$\xi \to \overline{\xi}$ 是 B 的一个对合反自同构，$\varepsilon$ 是 B 的中心中使 $\varepsilon \varepsilon = 1$ 的元素。证明：若 $\beta$ 是 B 中使 $\beta + \varepsilon \overline{\beta} \neq 0$ 的可逆元素，则 B 中存在可逆元素 $\mu \neq 1$ ，使得 $\mu (\beta + \varepsilon \overline{\beta}) \mu = \beta + \varepsilon \overline{\beta}$ （证明可取 $\mu$ 使得 $\mu \beta \overline{\mu} = \beta$ ）。

b) 设 A 是一个体，E 是 A 上的向量空间，$\Phi$ 是 E 上的非退化 ε-埃尔米特半双线性型，满足 (T)。证明：若 Φ 不是交错的，则对 E 的每个非迷向超平面 H，存在 E 的一个异于恒等映射的度量自同构，它保持 H 的每个元素不变（利用 a））。

## 解答

**a)** 法文原式首要等式右端的乘子为 $\bar\mu$。在这一读法下，令 $\mu=-\varepsilon\bar\beta\beta^{-1}$。它可逆，且 $\mu\ne1$，否则 $\beta+\varepsilon\bar\beta=0$。由 $\varepsilon\bar\varepsilon=1$ 直接算得 $\mu\beta\bar\mu=\beta$，取反对合又得 $\mu\bar\beta\bar\mu=\bar\beta$，相加得到
$$
\mu(\beta+\varepsilon\bar\beta)\bar\mu=\beta+\varepsilon\bar\beta.
$$
若照题面两边都乘 $\mu$ 而右乘不加横线，结论为假。例如在 $\mathbb F_4$ 上取非平凡反对合、$\varepsilon=1$、$\beta+\bar\beta=1$，则所谓等式要求 $\mu^2=1$，故 $\mu=1$。

**b)** 当 $H$ 有非零正交补时，结论成立，尤其 $E$ 有限维时如此。因为 $H$ 为超平面且限制非退化，$H^0=Aa$ 是非退化直线，$E=H\perp Aa$。用 (T) 写 $\Phi(a,a)=\beta+\varepsilon\bar\beta\ne0$，故 $\beta$ 可逆。由 a) 取 $\mu$，定义 $u|_H=1$、$u(a)=\mu a$，它保持直线上的型、也保持正交分解，是所求非恒等等距。

若允许无限维，非迷向超平面未必有非零正交补。取 $E=\mathbb R^{(\mathbb N)}$ 的标准点积、$H=\{x:\sum_i x_i=0\}$。若 $z$ 与 $H$ 正交，测试 $e_i-e_j$ 可知 $z$ 的坐标皆相等，因有限支撑故 $z=0$。所以 $H$ 非退化。任一逐点固定 $H$ 的等距 $u$ 满足 $u(x)-x\in H^0=0$，必为恒等。这给出原题无限维表述的反例。

---
