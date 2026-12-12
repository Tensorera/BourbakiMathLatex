## 题面

**第 19 题** \*

设 A 是高为 2 的赋值的环，$\Gamma$ 是它的阶群，$\Gamma_1$ 是 $\Gamma$ 的异于 $\{0\}$ 与 $\Gamma$ 的唯一孤立子群，$\gamma > 0$ 是 $\Gamma$ 中不属于 $\Gamma_1$ 的元素。设 $a$ 是由 $x \in A$ 中使 $v(x) \geqslant \gamma$ 的元素组成的理想，$b$ 是由 $x \in A$ 中使 $v(x) > \gamma$ 的元素组成的理想，$E = A/a$ ，$F = A/b$ 。证明 $\operatorname{Ass}_f(\operatorname{Hom}_A(E, F))$ 异于 $\operatorname{Ass}_f(F) \cap \operatorname{Supp}(E)$ 。 *

## 解答

原不等式在题列模下实际是等式。令 $\mathfrak p$ 为赋值为正且在 $\Gamma_1$ 外的元素组成的素理想，$\mathfrak m$ 为极大理想。高度二给 $\operatorname{Spec}A=\{0,\mathfrak p,\mathfrak m\}$，且 $\sqrt{\mathfrak a}=\mathfrak p$，故 $\operatorname{Supp}(E)=\{\mathfrak p,\mathfrak m\}$。

在 $F=A/\mathfrak b$ 中，非零类 $x+\mathfrak b$ 的赋值 $r$ 满足 $0\le r\le\gamma$，其零化子是所有值 $>\gamma-r$ 的元素。若 $\gamma-r\in\Gamma_1$，该理想的根为 $\mathfrak m$：$\Gamma_1$ 为秩一，其任一正值的某个倍数超过给定界，而外层正值已超过它。若 $\gamma-r\notin\Gamma_1$，其根为 $\mathfrak p$：内层值的倍数仍在 $\Gamma_1$，外层正值则在秩一商群 $\Gamma/\Gamma_1$ 中某个倍数足够大。相应的根本身就为素，故给出其唯一极小素。两者可由 $r=\gamma$ 和 $r=0$ 实现，所以 $\operatorname{Ass}_f(F)=\{\mathfrak p,\mathfrak m\}$。

$\mathfrak a$ 由任一赋值 $\gamma$ 的元素生成，所以 $\operatorname{Hom}_A(A/\mathfrak a,F)=(0:_F\mathfrak a)=\mathfrak m/\mathfrak b$。在其中仍可取值 $r=\gamma$ 给 $\mathfrak m$，也可取任意 $\Gamma_1$ 内的正值 $r$ 给 $\mathfrak p$，因为 $r<\gamma$ 且 $\gamma-r\notin\Gamma_1$。因此两边都等于 $\{\mathfrak p,\mathfrak m\}$。

若要在相同赋值环上构成题意所求的差异，可将 $E$ 换为 $A/\mathfrak p$，保持 $F=A/\mathfrak b$。此时 $\operatorname{Hom}_A(E,F)=(0:_F\mathfrak p)$。上述判据中若 $\gamma-r$ 在外层，存在值恰为 $\gamma-r$ 的元素属于 $\mathfrak p$ 却不在零化子；若在 $\Gamma_1$ 中，则所有 $\mathfrak p$ 中的元素都零化该类。因此 Hom 的非零类只给伴随根 $\mathfrak m$，且 $r=\gamma$ 保证有这种类，而 $\operatorname{Ass}_f(F)\cap\operatorname{Supp}(A/\mathfrak p)$ 仍为 $\{\mathfrak p,\mathfrak m\}$。

---
