## 题面

¶ 设 A' 是一个（结合且含幺的）k-代数，且 B = A ⊗k A'。

a) 设 M 为左 A-模，Q 为右 A-模，M' 为左 A'-模，Q' 为右 A'-模。设 (P, p)（相应地，(P', p')，(R, r)）为 A-模 M（相应地，A'-模 M'，B-模 M ⊗\_k M'）的一个投射分解。证明存在一个 B-复形的态射

$$
u: \mathbf {P} \otimes_ {k} \mathbf {P} ^ {\prime} \rightarrow \mathbf {R},
$$

在同伦意义下唯一，使得 $r \circ u = p \otimes p'$ 。利用 $u$ ，定义一个零次的分次 $k$ -同态

$$
\top : \operatorname{Tor} ^ {\mathbf {A}} (\mathrm{Q}, \mathrm{M}) \otimes_ {k} \operatorname{Tor} ^ {\mathbf {A} ^ {\prime}} (\mathrm{Q} ^ {\prime}, \mathrm{M} ^ {\prime}) \rightarrow \operatorname{Tor} ^ {\mathbf {B}} (\mathrm{Q} \otimes_ {k} \mathrm{Q} ^ {\prime}, \mathrm{M} \otimes_ {k} \mathrm{M} ^ {\prime}).
$$

证明 $\top$ 不依赖于分解 P、P'、R 以及态射 $u$ 的选择。如果 $a \in \operatorname{Tor}^{\mathbf{A}}(\mathbf{Q}, \mathbf{M})$ 且 $a' \in \operatorname{Tor}^{\mathbf{A}'}(\mathbf{Q}', \mathbf{M}')$ ，我们置 $\top(a \otimes a') = a \top a'$ 。

b) 我们进一步假设 $k$ -模 $\mathbf{A}$ 与 $\mathbf{A}'$ 是投射的，并且有 $\operatorname{Tor}_n^k (\mathbf{M},\mathbf{M}') = 0$ （其中 $n > 0$ ）。证明此时 $\mathbf{P} \otimes_k \mathbf{P}'$ 是 $\mathbf{B}$ -模 $\mathbf{M} \otimes_k \mathbf{M}'$ 的一个投射分解；由此推出，对每个 $\mathbf{A}$ -模 $\mathbf{N}$ 与每个 $\mathbf{A}'$ -模 $\mathbf{N}'$ ，存在一个零次的分次 $k$ -同态

$$
\vee : \operatorname{Ext} _ {\mathbf {A}} (\mathbf {M}, \mathbf {N}) \otimes_ {k} \operatorname{Ext} _ {\mathbf {A} ^ {\prime}} (\mathbf {M} ^ {\prime}, \mathbf {N} ^ {\prime}) \rightarrow \operatorname{Ext} _ {\mathbf {B}} (\mathbf {M} \otimes_ {k} \mathbf {M} ^ {\prime}, \mathbf {N} \otimes_ {k} \mathbf {N} ^ {\prime}).
$$

证明 $\vee$ 与分解 $\mathbf{P}$ 和 $\mathbf{P}'$ 的选择无关。如果 $b \in \operatorname{Ext}_{\mathbf{A}}(\mathbf{M}, \mathbf{N})$ 且 $b' \in \operatorname{Ext}_{\mathbf{A}'}(\mathbf{M}', \mathbf{N}')$ ，我们记 $\vee (b \otimes b') = b \vee b'$ 。

c) 设 A'' 是第三个 k-代数（结合的且有单位元），M'' 和 N'' 是左 A''-模，Q'' 是右 A''-模。我们将 k-代数 A ⊗\_k (A' ⊗\_k A'') 与 (A ⊗\_k A') ⊗\_k A'' 等同起来，同样将 k-模 M ⊗\_k (M' ⊗\_k M'') 与 (M ⊗\_k M') ⊗\_k M''，N ⊗\_k (N' ⊗\_k N'') 与 (N ⊗\_k N') ⊗\_k N''，Q ⊗\_k (Q' ⊗\_k Q'') 与 (Q ⊗\_k Q') ⊗\_k Q'' 等同起来。证明这些公式

$$
\begin{array}{l l} a \top (a ^ {\prime} \top a ^ {\prime \prime}) = (a \top a ^ {\prime}) \top a ^ {\prime \prime} & \text {for} \quad a \in \operatorname{Tor} ^ {\mathbf {A}} (\mathrm{Q}, \mathrm{M}), \quad a ^ {\prime} \in \operatorname{Tor} ^ {\mathbf {A} ^ {\prime}} (\mathrm{Q} ^ {\prime}, \mathrm{M} ^ {\prime}), \\ & \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad a ^ {\prime \prime} \in \operatorname{Tor} ^ {\mathbf {A} ^ {\prime \prime}} (\mathrm{Q} ^ {\prime \prime}, \mathrm{M} ^ {\prime \prime}) \end{array}
$$

$$
\begin{array}{r l} b \vee (b ^ {\prime} \vee b ^ {\prime \prime}) = (b \vee b ^ {\prime}) \vee b ^ {\prime \prime} & \text {for} \quad b \in \operatorname{Ext} _ {\mathbf {A}} (\mathbf {M}, \mathbf {N}), \quad b ^ {\prime} \in \operatorname{Ext} _ {\mathbf {A}} (\mathbf {M} ^ {\prime}, \mathbf {N} ^ {\prime}), \\ & \qquad \qquad \qquad \qquad \qquad \qquad b ^ {\prime \prime} \in \operatorname{Ext} _ {\mathbf {A} ^ {\prime \prime}} (\mathbf {M} ^ {\prime \prime}, \mathbf {N} ^ {\prime \prime}). \end{array}
$$

d) 设 $\sigma : \mathrm{Tor}^{\mathbf{A} \otimes_{\mathbf{k}} \mathbf{A}'}(\mathbf{Q} \otimes_{\mathbf{k}} \mathbf{Q}', \mathbf{M} \otimes_{\mathbf{k}} \mathbf{M}') \to \mathrm{Tor}^{\mathbf{A}' \otimes_{\mathbf{k}} \mathbf{A}}(\mathbf{Q}' \otimes_{\mathbf{k}} \mathbf{Q}, \mathbf{M}' \otimes_{\mathbf{k}} \mathbf{M})$ 与

$$
\tau : \operatorname{Ext} _ {\mathbf {A} \otimes_ {k} \mathbf {A} ^ {\prime}} (\mathrm{M} \otimes_ {k} \mathrm{M} ^ {\prime}, \mathrm{N} \otimes_ {k} \mathrm{N} ^ {\prime}) \rightarrow \operatorname{Ext} _ {\mathbf {A} ^ {\prime} \otimes_ {k} \mathbf {A}} (\mathrm{M} ^ {\prime} \otimes_ {k} \mathrm{M}, \mathrm{N} ^ {\prime} \otimes_ {k} \mathrm{N})
$$

为由交换同构推出的同构

$$
\mathrm{A} \otimes_ {k} \mathrm{A} ^ {\prime} \rightarrow \mathrm{A} ^ {\prime} \otimes_ {k} \mathrm{A}, \quad \mathrm{M} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} ^ {\prime} \otimes_ {k} \mathrm{M}, \quad \mathrm{N} \otimes_ {k} \mathrm{N} ^ {\prime} \rightarrow \mathrm{N} ^ {\prime} \otimes_ {k} \mathrm{N}, \quad \mathrm{Q} \otimes_ {k} \mathrm{Q} ^ {\prime} \rightarrow \mathrm{Q} ^ {\prime} \otimes_ {k} \mathrm{Q}.
$$

证明这些公式。

$$
\begin{array}{l l} \sigma (a \top a ^ {\prime}) = (- 1) ^ {p q} a ^ {\prime} \top a & \text { for } \quad a \in \operatorname{Tor} _ {p} ^ {A} (Q, M), \quad a ^ {\prime} \in \operatorname{Tor} _ {q} ^ {A ^ {\prime}} (Q ^ {\prime}, M ^ {\prime}) \\ \tau (b \vee b ^ {\prime}) = (- 1) ^ {p q} b ^ {\prime} \vee b & \text { for } \quad b \in \operatorname{Ext} _ {A} ^ {p} (M, N), \quad b ^ {\prime} \in \operatorname{Ext} _ {A ^ {\prime}} ^ {q} (M ^ {\prime}, N ^ {\prime}). \end{array}
$$

e) 设 $(\mathcal{E}):0\to \mathbf{M}_2\to \mathbf{M}_1\to \mathbf{M}_0\to 0$ 是 A-模的一个正合列，使得序列

$$
(\mathcal {E} \otimes \mathrm{M} ^ {\prime}): 0 \rightarrow \mathrm{M} _ {2} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} _ {1} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} _ {0} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow 0
$$

是正合的。设 δ（相应地，Δ）表示连接同态 δ(Q, ℰ)（相应地，δ(Q ⊗ₖ Q′, ℰ ⊗ M′)）。证明对于 a ∈ Tor^A(Q, M₀)，a′ ∈ Tor^A(Q', M')，有 (δa) ⊤ a′ = Δ(a ⊗ a′)。对乘积 ∨ 证明类似的公式。

f) 如果 k 是一个域，证明 $\top$ 是分次 k-模之间的同构；此外，若 A 和 A' 是左诺特的，且 A-模 M 与 A'-模 M' 是有限生成的，则对 ∨ 也有同样的结论。g) 若将模 $\operatorname{Tor}_{n}^{\mathbf{A}}(\mathbf{Q},\mathbf{M})$ 与习题 6 中定义的集合 $\operatorname{T}_{n}(\mathbf{Q},\mathbf{M})$ 等同起来，证明公式 $(\mathbf{P},p,q)\top(\mathbf{P}',p',q')=(\mathbf{P}\otimes_{k}\mathbf{P}',p\otimes p',q\otimes q')$ 。

## 解答

**a)** 每个 $P_i\otimes_k P'_j$ 是自由 $B$-模的直因子，因此总复形逐项投射。它到 $M\otimes M'$ 的增广可沿投射分解 $R$ 提升，逐项使用 $R$ 的增广正合性，所得提升在同伦下唯一；此处不需要源复形本身正合。对同调代表循环 $z\in Q\otimes_A P$、$z'\in Q'\otimes_{A'}P'$，取 $z\otimes z'$，用
$$
(Q\otimes_A P)\otimes_k(Q'\otimes_{A'}P')
\simeq (Q\otimes_k Q')\otimes_B(P\otimes_k P')
$$
识别后再施以比较映射。总微分公式说明循环的张量是循环，其中任一变成边界时结果也为边界；故给出所述分次双线性映射。各分解的比较映射在同伦下唯一，与上述提升复合时仍提升同一增广。张量保持这些链同伦，故映射与所有选择无关。

**b)** $P,P'$ 是逐项 $k$-投射的，因为 $A,A'$ 如此。两总复形张量因此计算 $M\otimes_k^{\mathbf L}M'$，题设使它只在零度有同调 $M\otimes M'$。结合 a) 的逐项 $B$-投射性可知是投射分解。将度 $p,q$ 的两个同调上链分别施在对应张量双次数上，在其他双次数取零，得到到 $N\otimes N'$ 的总上链，使用总 Hom 的 Koszul 约定。张量微分公式保证循环与边缘给出良定义的外积。比较映射及其同伦表明结果与分解无关。

**c)** 在三重总复形上，两种括号的同调张量代表相同。若还需投到一个投射分解，两种复合都是同一增广映射的提升，故同伦。上同调情形也是在同一个三重总复形上作张量上链的结合律；这里假定各次使用 b) 所需的 Tor 消失条件均成立，例如三个第一变元都在 $k$ 上平坦。

**d)** 复形交换同构在双次数 $(p,q)$ 上是 $x\otimes y\mapsto(-1)^{pq}y\otimes x$。它保持微分并提升零度的规范交换。对 a) 的循环代表和 b) 的张量上链分别施此交换，便得到两个符号公式。

**e)** 取 $\mathcal E$ 的逐项分裂投射分解短正合列（horseshoe 构造），再张量 $P'$。仍是逐项分裂的，并有到题设正合列 $\mathcal E\otimes M'$ 的增广比较映射。可用逐项投射性把这个短正合图与相应的投射分解短正合图比较，所以得到同调连接映射的自然性。若 $z,z'$ 是循环，提升 $z$ 到中间项为 $\tilde z$，则 $\tilde z\otimes z'$ 是新提升，其微分为 $d\tilde z\otimes z'$，第二微分项为零。故 $\Delta(a\top a')=(\delta a)\top a'$。对 $\vee$，在 b) 的正合与消失假设下同理用反变 Hom 的正合列，提升上链再取微分；连接在第一个因子上时也直接和外积相容。若移到第二个因子，则总微分给出通常的第一因子次数符号。

**f)** 在域上，b) 的复形为投射分解，且向量空间复形的 Künneth 同构就是循环外积，给出 $\top$ 的同构。若底环左诺特且模有限生成，可取逐项有限生成自由分解。此时
$$
\operatorname{Hom}_A(P_i,N)\otimes_k\operatorname{Hom}_{A'}(P'_j,N')
\simeq\operatorname{Hom}_B(P_i\otimes_kP'_j,N\otimes_kN')
$$
逐项成立（对有限自由模用坐标即可）。取总复形并用向量空间上同调 Künneth 同构，得到 $\vee$ 的同构。

**g)** 对有限自由复形，规范分次同构 $(P\otimes P')^*\simeq P^*\otimes(P')^*$ 按 Koszul 次序识别张量循环与张量对偶上链。故乘积三元组的循环代表正是两个代表循环的张量；通过 a) 的提升比较即得题示公式。

---
