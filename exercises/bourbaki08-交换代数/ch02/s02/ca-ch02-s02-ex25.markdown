## 题面

**第 25 题** ¶

沿用习题 24 的记号，假设 A 是一个左 neat 环。

**(a)** 证明典范映射 $j_{\mathbf{A}}: \mathbf{A} \to \mathbf{A}_{\mathcal{F}}$ 是单射的，这使我们可以把 A 等同于 $\mathbf{A}_{\mathcal{F}}$ 的一个子群。设 $\mathcal{F}'$ 是左理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 的，满足 $l'_{\mathcal{F}} = \mathbf{A}_{\mathcal{F}}$ ）组成的集合；证明 $\mathcal{F}'$ 是左理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 中满足 $l' \cap m' \neq 0$ （对每个左理想 $m' \neq 0$ ， $\mathbf{A}_{\mathcal{F}}$ 的））组成的集合。（先证明对每个左理想 $m' \neq 0$ （ $\mathbf{A}_{\mathcal{F}}$ 的），有 $A \cap m' \neq 0$ ；另一方面注意诸理想 $l' \in \mathcal{F}'$ 恰是 $\mathbf{A}_{\mathcal{F}}$ 的包含某个理想 $m \in \mathcal{F}$ 的左理想。）证明环 $\mathbf{A}_{\mathcal{F}}$ 是左 neat 环。

**(b)** 证明 $\mathbf{A}_{\mathcal{F}}$ 是一个内射 A-模，也就是说（《代数》第 II 章 §2 习题 11），对 A 的每个左理想 I 以及所有

$$
u \in \operatorname{Hom} _ {\mathbf {A}} (\mathfrak {l}, (\mathrm{A} _ {\mathcal {F}}) _ {s}),
$$

存在 $a' \in \mathbf{A}_{\mathcal{F}}$ 使 $u(x) = xa'$ （对所有 $x \in \mathfrak{l}$ ）。（利用习题 24 (b) 与习题 19 (c)。）由此推出，A-模 $\mathbf{A}_{\mathcal{F}}$ 的每个自同态都形如 $u: x \mapsto xa'$ ，其中 $a' \in \mathbf{A}_{\mathcal{F}}$ （注意由习题 19 (e)，$\operatorname{Hom}_{\mathbf{A}}(\mathbf{A}, \mathbf{A}_{\mathcal{F}}) = \operatorname{Hom}_{\mathbf{A}_{\mathcal{F}}}(\mathbf{A}_{\mathcal{F}}, \mathbf{A}_{\mathcal{F}})$ ）；同样有 $\operatorname{Ker}(u) = (\operatorname{Ker}(u))_{\mathcal{F}}$ 。

**(c)** 证明对每个左理想 $\mathfrak{l}$ （ $\mathbf{A}$ 的），$\mathfrak{l}_{\mathcal{F}}$ 是 $\mathbf{A}_{\mathcal{F}}$ 的一个直因子。（设 $\mathfrak{m}$ 是 $\mathbf{A}$ 的一个左理想，满足 $\mathfrak{m} \cap \mathfrak{l} = 0$ 且 $\mathfrak{m} + \mathfrak{l} \in \mathcal{F}$ ；把 $\mathfrak{m} + \mathfrak{l}$ 到 $\mathfrak{m}$ 上的、在 $\mathfrak{l}$ 上为零的投射延拓为一个自同态 $p$ （ $\mathbf{A}_{\mathcal{F}}$ 的）；证明 $p^2 = p$ 且 $\operatorname{Ker}(p) = \mathfrak{l}_{\mathcal{F}}$ 。）

**(d)** 证明 $A_{F}$ 是一个绝对平坦环（第 I 章 §2 习题 17）。（化为 $A = A_{F}$ 的情形。若 u 是自同态 $x \mapsto xa$ （左 A-模 $A_{s}$ 的），则 $\operatorname{Ker}(u) = (\operatorname{Ker}(u))_{\mathcal{F}}$ ，因而 $\operatorname{Ker}(u)$ 在 $A_{s}$ 中有一个补理想 m；注意 $\operatorname{Im}(u)$ 同构于 m，从而是内射的（《代数》第 II 章 §2 习题 11），因此是 $A_{s}$ 的一个直因子（同上）。最后，利用《代数》第 II 章 §1 习题 13。）

## 解答

写 $Q=A_{\mathcal F}$，所论 $\mathcal F$ 由 $A$ 的本质左理想组成，且因 $A$ 左 neat 而幂等（练习 24）。

**(a)** $\ker j_A=\mathcal F A=0$，故将 $A$ 视为 $Q$ 的子环。若 $I'\subset Q$ 为非零左理想，取 $0\ne x\in I'$，选 $\mathfrak m\in\mathcal F$ 使 $\mathfrak m x\subseteq A$。$Q$ 无可忽略元素，故 $\mathfrak m x\ne0$，从而 $I'\cap A\ne0$。由练习 19(d)，$\mathfrak l'_{\mathcal F}=Q$ 当且仅当 $Q/\mathfrak l'$ 可忽略：正合性给出一向；反向可对任一模 $M$ 用 $\ker j_M=t(M)$，所以 $M_{\mathcal F}=0$ 等价于可忽略。这里的正合性足够，因为 $Q/\mathfrak l'$ 的元素来自 $Q$，若局部化像为零，则自然性使它们在 $j_{Q/\mathfrak l'}$ 下全为零。依练习 19(h)，这又等价于 $\mathfrak l'\cap A$ 包含本质左理想，即它本身本质。此条件蕴含 $\mathfrak l'$ 在 $Q$ 中本质，因为任意非零 $I'\subset Q$ 与 $A$ 有非零交。反之，若 $\mathfrak l'$ 在 $Q$ 中本质，对任意非零左理想 $I\subset A$，其像 $I_{\mathcal F}$ 是 $Q$ 的非零左理想。取 $0\ne x\in \mathfrak l'\cap I_{\mathcal F}$。因 $I_{\mathcal F}/I$ 可忽略，可取 $\mathfrak m\in\mathcal F$ 使 $\mathfrak m x\subseteq I$，且 $\mathfrak m x\ne0$，便有 $\mathfrak l'\cap I\ne0$。这证明两种本质性族的对应。最后 $\mathcal F' Q=\mathcal FQ=0$（练习 19(h)），故 $Q$ 左 neat。

**(b)** 对 $A$ 的左理想 $I$，由练习 24(b) 取 $J$ 使 $I\oplus J$ 本质。将 $u:I\to Q$ 延为在 $J$ 上为零，再沿 $I\oplus J\hookrightarrow A$ 延拓；此包含的余核可忽略，故练习 19(c) 适用。所得 $A\to Q$ 必是右乘其在 $1$ 处的值 $a'$。Baer 判准即给 $Q$ 内射。任一 $A$-线性 $Q\to Q$ 按练习 19(c) 由它在 $A$ 上的限制唯一决定，而右乘 $a'$ 给出所需延拓。又对这样的映射，$Q$ 两侧都已局部化。将练习 19(d) 用于核正合列，即知其核也等于自己的局部化（作为 $Q$ 的同一子模）。

**(c)** 对 $\mathfrak l$，由练习 24(b) 取 $\mathfrak m$ 使 $\mathfrak m\oplus\mathfrak l\subseteq A$ 本质。此包含局部化后为同构，且局部化保持有限直和，故 $Q=\mathfrak m_{\mathcal F}\oplus\mathfrak l_{\mathcal F}$。所需投射就是原投射的局部化，它平方等于自身，核为 $\mathfrak l_{\mathcal F}$。

**(d)** 由 (a) 和练习 19(h)，对左 neat 环 $Q$ 的本质左理想族再局部化，所得仍为 $Q$。因此可对 $Q$ 作为基环应用 (b)、(c)，它的左正则模内射。对 $a\in Q$，右乘 $a$ 的核按 (b) 已局部化，按 (c) 有补左理想；其像 $Qa$ 与这个补左理想同构，故内射（为内射模的直因子），因此 $Qa$ 在 $Q$ 内也是直因子。于是 $Qa=Qe$，$e$ 幂等。写 $e=ba$，从 $a\in Qe$ 得 $a=ae=aba$。这就是 von Neumann 正则判准，等价于绝对平坦。

---
