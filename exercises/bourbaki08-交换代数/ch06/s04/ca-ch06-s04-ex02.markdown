## 题面

**第 2 题**

设 G 为全序群。

**(a)** 对于 G 的每个元素 a > 0，令 $\mathrm{H}(a)$ 为包含 a 的最小孤立子群，令 $\mathrm{H}^{-}(a)$ 为不包含 a 的最大孤立子群；证明 $\mathrm{H}(a)/\mathrm{H}^{-}(a)$ 同构于 R 的一个子群。

**(b)** 反之，若 H 是 G 的孤立子群，且包含于 H 的 G 的孤立子群所成集合中存在关于包含关系的最大元 $H'$ $\neq H$，则 $\mathrm{H} = \mathrm{H}(a)$ 且 $\mathrm{H}' = \mathrm{H}^{-}(a)$，对所有 $a \in H_{+} \cap CH_{+}'$ 均成立。这样的孤立子群 H 称为主孤立子群，$H'$ 称为它的前驱。

**(c)** 若 $\mathbf{H}_1, \mathbf{H}_2$ 是 $\mathbf{G}$ 的两个不同孤立子群，且 $\mathbf{H}_1 \subset \mathbf{H}_2$，证明存在 $\mathbf{H}, \mathbf{H}'$ 的两个孤立子群 $\mathbf{G}$，使得 $\mathbf{H}_1 \subset \mathbf{H}' \subset \mathbf{H} \subset \mathbf{H}_2$，并且 $\mathbf{H} / \mathbf{H}'$ 同构于一个非零的 $\mathbf{R}$ 子群。

**(d)** 令 $\Sigma$ 为 $G$ 的孤立子群所成的集合（按包含关系全序），令 $\Theta \subset \Sigma$ 为主孤立子群所成的集合。证明 $\Sigma$ 同构于 $\Theta$ 的完备化（集合论，第三章 § 1，习题 15）。

## 解答

**(a)** 对 $a>0$，
$$
H(a)=\{x:|x|\le na\text{ 对某个 }n\ge1\},\qquad
H^{-}(a)=\{x:n|x|<a\text{ 对每个 }n\ge1\}.
$$
二者是凸子群；对第二个可用 $n|x+y|\le2n\max(|x|,|y|)$ 验证加法。由凸性，任何含 $a$ 的凸子群含第一集合，任何不含 $a$ 的凸子群中的正 $x$ 都满足 $nx<a$，故含于第二集合。商中，$\bar a$ 的倍数控制所有绝对值，且任一正 $\bar x$ 都有某个倍数不小于 $\bar a$（否则 $x\in H^-(a)$）。故商非零且 Archimedean，由 Hölder 定理保序同构于 $\mathbb R$ 的一个加法子群。

**(b)** 若 $a\in H\setminus H'$ 为正，则 $H(a)\subseteq H$。若严格包含，因为它真含于 $H$ 就必须在最大真凸子群 $H'$ 中，矛盾，所以 $H(a)=H$。任何不含 $a$ 的凸子群也不可能包含 $H$，因此都包含于 $H'$，而 $H'$ 本身不含 $a$，故 $H^-(a)=H'$。

**(c)** 选 $0<a\in H_2\setminus H_1$，取 $H=H(a)$、$H'=H^-(a)$。按定义 $H_1\subseteq H'\subsetneq H\subseteq H_2$，由 (a) 得所需商。首尾的包含只能一般保证非严格，例如当两组相邻时必可能取等。

**(d)** 一般成立的是 $\Sigma$ 同构于 $\Theta$ 的**所有初始子集**按包含排序所得的完全链（包括空初段）。映射为 $H\mapsto\{J\in\Theta:J\subseteq H\}$，其逆为取族的并（空族对应零子群）。因为每个正元素在它生成的主凸子群中，任意 $H$ 是所含主凸子群的并；反之若 $H(a)$ 包含于某初段的并，则 $a$ 落在该初段的某项内，故 $H(a)$ 也属于该初段。

若“完备化”专指引用的《集合论》练习 15 中的 Dedekind–MacNeille 完备化，结论并非一般成立：$G=\mathbb Z$ 时 $\Theta=\{G\}$ 的该完备化仍只有一个元素，但 $\Sigma$ 有 $0,G$ 两项。初段链形式保留了原题需要的各个凸子群。

---
