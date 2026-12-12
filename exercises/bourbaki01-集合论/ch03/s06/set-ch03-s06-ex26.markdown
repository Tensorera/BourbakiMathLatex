## 题面

设 E 是一个无限集合，F 是 E 的子集族，使得对每个 $A \in F$ 我们拥有

$$
\operatorname{Card} (\mathrm{A}) = \operatorname{Card} (\mathfrak {F}) = \operatorname{Card} (\mathrm{E}) = \mathfrak {a} \geqslant \aleph_ {0}.
$$

证明存在一个划分 $(\mathbf{B}_{\iota})_{\iota\in\mathbf{I}}$ 使得

$$
\operatorname{Card} (\mathbf {I}) = \operatorname{Card} \left(\mathbf {B} _ {t}\right) = \mathfrak {a}
$$

对于所有 $\iota\in\mathbf{I}$ ，并且使得 $\mathbf{A}\cap\mathbf{B}_{\iota}\neq\phi$ 对于所有 $\mathbf{A}\in\mathfrak{F}$ 以及所有 $\iota\in\mathbf{I}$ .

（沿用练习24（a）的记号，首先考虑一个满射映射 $f$ （从 $\omega_{\alpha}$ 到 $\mathfrak{F}$ 上），使得对于每一个 $A \in \mathfrak{F}$ ，所有 $\xi \in \omega_{\alpha}$ （满足 $f(\xi) = A$ ）所组成的集合具有基数 $\mathfrak{a}$ 。然后，通过超限归纳法，定义一个双射 $g$ （从 $\omega_{\alpha}$ 到 $E$ 上），使得 $g(\xi) \in f(\xi)$ 对于每一个 $\xi \in \omega_{\alpha}$ .)

## 解答

选指标集 $I$ 大小为 $\mathfrak a$。把大小同为 $\mathfrak a$ 的 $\mathfrak F\times I$ 按 $\mathfrak a$ 的初始序数枚举。在遇到 $(A,i)$ 时，从 $A$ 取一个此前未用点 $x_{A,i}$。每阶段已用点小于 $\mathfrak a$，而 $|A|=\mathfrak a$，所以可取，无需正则性。令 $B_i^0=\{x_{A,i}:A\in\mathfrak F\}$。它们两两不交，大小均为 $\mathfrak a$，每个 $A$ 都与每块相交。将尚未选中的点悉数并入一固定块，其大小仍为 $\mathfrak a$，得到所求划分。

题示试图令每个 $g(\xi)$ 同时属于 $f(\xi)$ 并使 $g$ 满射到 $E$，这在 $\bigcup\mathfrak F\ne E$ 时不可行；上述最后补入剩余点消除了这一额外要求。

---
