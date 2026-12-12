## 题面

让 $\mathfrak{F}$ 为集合 $E$ 的一个子集族，使得对于每一个 $A \in \mathfrak{F}$ 我们拥有 $\operatorname{Card}(A) = \operatorname{Card}(\mathfrak{F}) = a \geqslant \aleph_0$ . 证明 $E$ 有一个子集 $P$ 使得 $\operatorname{Card}(P) = a$ 并且使得 $\mathfrak{F}$ 中没有集合包含于 $P$ 。 （如果 $a = \aleph_{\alpha}$ ，通过超限归纳定义两个单射映射 $\xi \to f(\xi)$ 与 $\xi \to g(\xi)$ （从 $\omega_{\alpha}$ 到 $E$ 中），使得集合 $P = f(\omega_{\alpha})$ 与 $Q = g(\omega_{\alpha})$ 互不相交，并且使得它们每一个都与每个子集 $A \in \mathfrak{F}$ 相交.)

(b) 进一步假设，对于每个子集 $\mathfrak{G}$ （ $\mathfrak{F}$ 的子集）——它满足 $\operatorname{Card}(\mathfrak{G}) < \mathfrak{a}$ ——在 $\mathbf{E}$ 中，诸集合 $\mathbf{A} \in \mathfrak{G}$ 的并的补集具有基数 $\geqslant \mathfrak{a}$ . 证明 $\mathbf{E}$ 则有一个子集 $\mathbf{P}$ 使得 $\operatorname{Card}(\mathbf{P}) = \mathfrak{a}$ 并且使得，对于每个 $\mathbf{A} \in \mathfrak{G}$ , $\operatorname{Card}(\mathbf{P} \cap \mathbf{A}) < \mathfrak{a}$ （类似方法）。

## 解答

**(a)** 写 $\kappa=\omega_\alpha$ 为 $\mathfrak a$ 的初始序数，列 $\mathfrak F=(A_\xi)_{\xi<\kappa}$。在第 $\xi$ 步从 $A_\xi$ 取两个此前均未用过且互异的点 $f(\xi),g(\xi)$。此前至多用了 $2|\xi|<\mathfrak a$ 个，而 $A_\xi$ 大小为 $\mathfrak a$，所以可取。两个像 $P,Q$ 互不相交且各大小 $\mathfrak a$，各自遇到每个 $A_\xi$。由于 $Q$ 的相交点不在 $P$，没有 $A_\xi$ 包含于 $P$。

**(b)** 仍用此枚举，在第 $\xi$ 步选 $p_\xi$，避开 $\bigcup_{\eta\le\xi}A_\eta$ 及所有此前选点。假设保证第一个禁集的补集大小至少 $\mathfrak a$，而此前选点小于 $\mathfrak a$，故可行。$P=\{p_\xi:\xi<\kappa\}$ 大小为 $\mathfrak a$。固定任意 $A_\eta\in\mathfrak F$，只有 $\xi<\eta$ 的选点有可能落入其中，故 $|P\cap A_\eta|\le|\eta|<\mathfrak a$。这对每个 $\mathfrak F$ 的成员成立，故也涵盖题中末句写的任一子族。

---
