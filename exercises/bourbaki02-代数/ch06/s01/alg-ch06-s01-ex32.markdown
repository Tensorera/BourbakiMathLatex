## 题面

a) 设 G 是一个完全格序群，H 是 G 的一个子群。对群 H 的每个主子集 A，令 $x_{\mathbf{A}}$ 表示 A 在 G 中的下确界；证明映射 $\mathbf{A} \mapsto x_{\mathbf{A}}$ 从 $\mathfrak{M}(\mathbf{H})$ 到 G 是单射（证明 A 恰是那些 $y \in \mathbf{H}$ （满足 $y \geqslant x_{\mathbf{A}}$ ）所成的集合）。

b) 对 H 的每个在 H 中有下界的子集 B，令 $\langle B\rangle$ 表示由 B 在 H 中生成的主集（$\mathfrak{M}(H)$ 的一个元素）。如果对 H 的每个在 H 中有下界的子集 B，等式 $\inf B = \inf \langle B \rangle$ 成立（下确界在 G 中取），证明映射 $A \mapsto x_{A}$ 是从序群 $\mathfrak{M}(H)$ 到 G 的一个子群上的同构（参见习题 30，e)）。

c) 如果 G 的每个元素都是 H 的某个子集的下确界，证明对 H 的每个在 H 中有下界的子集 B，有 inf B = inf $\langle B\rangle$ （下确界在 G 中取）。（注意，当 inf B ∈ H 时这是成立的；一般情形，考虑一个元素 $x \in G$ ，使得 $x + inf B \in H$ ，并利用 x 是 G 的某个子集的下确界这一事实，以及习题 30，e)。

$d) ^{*}$ 设 $G$ 是完全格序群 $\mathbf{Z} \times \mathbf{Z} \times \mathbf{R}$ 。设 $\theta > 0$ 是一个无理数；设 $H$ 是由 $(x, y, z)$ （满足 $\theta(z - x) + y = 0$ ）组成的子群。证明不存在序群 $\mathfrak{M}(H)$ 到 $G$ 的任何子群上的、其在 $H$ 上的限制为恒等映射的同构（注意 $\mathfrak{M}(H)$ 同构于 $K = Z \times R$ ；考虑 $K$ 中由这样的元素 $u$ 组成的子群：对每个整数 $n > 0$ 存在 $v \in K$ 使得 $nv = u$ ，以及 $G$ 的类似子群）。 \*

## 解答

**a)** 对主集 $A=M_H(B)$，每个 $b\in B$ 都是 $A$ 在 $G$ 中的下界，故 $b\le x_A$。所以 $x_A\le y\in H$ 蕴含 $y\in A$，而 $y\in A$ 显然蕴含 $x_A\le y$。于是 $A=\{y\in H:y\ge x_A\}$，并且 $A\supseteq A'$ 当且仅当 $x_A\le x_{A'}$，故这是序嵌入。

**b)** 由习题 31，$H$ 作为完全格序群的子群是阿基米德的，故 $\mathfrak M(H)$ 确为群。由假设及平移保持下确界，
$$
x_{A\oplus C}=\inf_G\langle A+C\rangle=\inf_G(A+C)=x_A+x_C.
$$
结合 a) 得所述序群同构。

**c)** 取负可知，$G$ 的每个元素也都是 $H$ 的某子集的上确界。设 $x=\inf_G B$，则 $m_H(B)=\{h\in H:h\le x\}$，其在 $G$ 中的上确界恰为 $x$。每个 $\langle B\rangle$ 的元素都支配 $m_H(B)$，故都不小于 $x$。另一方面 $B\subset\langle B\rangle$，因此 $\inf_G\langle B\rangle=x$。

**d)** 对 $H$ 中的 $(x,y,z)$ 有 $x=z+y/\theta$，故其非负性等价于 $y,z\ge0$。于是 $(x,y,z)\mapsto(y,z)$ 给出到 $K=\mathbb Z\times\mathbb R$ 的子群 $J=\{(y,x-y/\theta):x,y\in\mathbb Z\}$ 的序同构。任一 $(n,t)\in K$ 都是 $\{(y,z)\in J:y\ge n,\ z\ge t\}$ 在 $K$ 中的下确界。第一坐标可取 $n$（取足够大的 $x$），而第二坐标可从上方逼近 $t$，因为无理数 $1/\theta$ 的整数倍模 $1$ 在任意正向尾部仍稠密。该稠密性来自无理数旋转的稠密性：其生成的闭子群不能是有限循环群，故是整个圆周，而任意尾部有同一闭包。由 b)、c) 可知 $A\mapsto\inf_K A$ 将 $\mathfrak M(J)$ 序同构到整个 $K$，对 $J$ 的单元素生成主集给出原元素。

若有所求同构，便得到群同态 $K\to G$，在 $J$ 上将 $(y,z)$ 送到对应的 $(x,y,z)$。但 $K$ 的能被所有正整数整除的元素构成 $\{0\}\times\mathbb R$，而 $G$ 中相应的子群为 $\{0\}\times\{0\}\times\mathbb R$，任何群同态都将前者送入后者。取 $(0,1)\in J$，其指定的像是 $(1,0,1)$，矛盾。

---
