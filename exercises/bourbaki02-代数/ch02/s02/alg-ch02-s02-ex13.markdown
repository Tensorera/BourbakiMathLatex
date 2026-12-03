## 题面

¶ (a) 设 A 为一个环，I 为一个内射 A-模（习题 11），使得对于每一个非零单生成 A-模 E，都存在一个从 E 到 I 的非零 A-同态。设 M 为一个 A-模，N 为 M 的一个子模，且 $\tilde{\mathbf{N}}$ 为由 $u \in \operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{I})$ （满足 $u(x) = 0$ 于 N 中）组成的集合。证明对于所有 $y \notin N$ ，存在一个 $u \in \tilde{\mathbf{N}}$ ，使得 $u(y) \neq 0$ 。

(b) 设 A 为一个环。对于每个 (A, A)-双模 T 以及每个左（相应地，右）A-模 M， $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{T})$ 典范地具有一个右（相应地，左）A-模结构，它源自 T 上的模结构，并且存在一个典范 A-同态 $c_{M,T}: M \to \operatorname{Hom}_{\mathbf{A}}(\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{T}), \mathbf{T})$ ，使得 $c_{M,T}(x)$ 是 A-同态 $u \mapsto u(x)$ 。证明：若 I 是一个 (A, A)-双模，且作为左 A-模满足 (a) 中的条件，则典范同态 $c_{M,I}$ 对每个左 A-模 M 都是单射。

(c) 设 I 是一个 (A, A)-双模，它作为左 A-模和右 A-模都是内射的，并且对于每一个（左或右）单生成 A-模 $E \neq 0$ ，都存在从 E 到 I 的非零 A-同态。证明在这些条件下，若 P 是左（相应地，右）投射 A-模，则 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{P}, \mathbf{I})$ 是右（相应地，左）内射 A-模。（假设 P 是左投射 A-模。注意对右 A-模 N 的每个子模 $N'$ ， $\operatorname{Hom}_{\mathbf{A}}(\mathbf{N}', \mathbf{I})$ 同构于 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{N}, \mathbf{I})$ 的一个商模，并将 (b) 应用于右模 N 和左模 P。）

(d) 设 C 为交换环，A 为 C-代数，I 为内射 C-模，使得对每个单生成 C-模 $E \neq \{0\}$ 存在一个从E到I的非零C-同态。对于每个A-模M， $\operatorname{Hom}_{\mathbf{C}}(\mathbf{M}, \mathbf{I})$ 是一个A-模；证明对于每个投射A-模P， $\operatorname{Hom}_{\mathbf{C}}(\mathbf{P}, \mathbf{I})$ 是一个内射A-模（论证与(c)相同）。

## 解答

**(a)** $M/N$ 中 $y$ 的像 $\bar y$ 非零。取 $A\bar y\to I$ 的非零同态，它在 $\bar y$ 上非零。由内射性延拓至 $M/N$，再与商映射复合，得到所求 $u$。

**(b)** 若 $M$ 是左模，右作用为 $(u a)(x)=u(x)a$，由双模的相容律仍是左线性映射。右模情形对称。求值 $c_{M,T}(x)(u)=u(x)$ 对 $u$ 右线性，对 $x$ 左线性。取 $T=I$ 时，(a) 应用于 $N=0$ 表明每个非零 $x$ 有非零求值，故 $c_{M,I}$ 单射。

**(c)** 左投射模 $P$ 是一个自由模 $A^{(J)}$ 的直因子。取 $\operatorname{Hom}_A(-,I)$ 后，$\operatorname{Hom}_A(P,I)$ 成为 $\operatorname{Hom}_A(A^{(J)},I)\simeq I^J$ 的右模直因子。同构取各基向量的像。由习题 12，右模 $I$ 的积及其直因子内射。若 $P$ 为右模，则对称地用左模 $I$ 的内射性。

**(d)** 以右投射 $A$-模 $P$ 为例，$\operatorname{Hom}_C(P,I)$ 的左作用是 $(a f)(p)=f(pa)$。对左 $A$-模 $X$，自然同构
$$
\operatorname{Hom}_A(X,\operatorname{Hom}_C(P,I))
\simeq \operatorname{Hom}_C(P\otimes_A X,I)
$$
由 $g\mapsto(p\otimes x\mapsto g(x)(p))$ 给出。由于 $P$ 是自由模的直因子，$P\otimes_A-$ 保持单射。故对于 $X\subseteq Y$，右侧的映射能由 $I$ 的 $C$-内射性延拓到 $P\otimes_A Y$，翻回左侧即得所需延拓。左投射模的情形同理，用 $X\otimes_A P$。

---
