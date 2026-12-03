## 题面

设 $k$ 为一个交换环， $E$ 为 $k$ -模。证明存在唯一的同态 $\Delta$ ，由代数 $\Gamma(E)$ （练习 2）到代数 $\Gamma(E) \otimes_k \Gamma(E)$ ，使得

$$
(\Delta \circ \gamma_ {p}) (x) = \sum_ {r + s = p} \gamma_ {r} (x) \otimes \gamma_ {s} (x)
$$

对所有 $x \in E$ 以及所有 $p \in N$ 成立。证明余积 $\Delta$ 是余结合的、余交换的（III，第 580-581 页），并在 $\Gamma(E)$ 上定义了分次双代数结构（III，第 585 页）。证明在练习 2 c) 中定义的同态 $\varepsilon$ 是一个余单位。

## 解答

把对角线线性映射 $E\to E\times E$ 交给函子 $\Gamma$，再与第 2 题 (g) 的同构复合，得到 $\Delta$，且其在 $\gamma_p(x)$ 上的公式正如题述。因为这些元素生成 $\Gamma(E)$，这样的代数同态唯一，而且保持总次数。

对每个生成元，两种迭代余积都给出

$$
\sum_{a+b+c=p}\gamma_a(x)\otimes\gamma_b(x)\otimes\gamma_c(x).
$$

因此 $\Delta$ 余结合。交换张量两因子只交换指标 $r,s$，所以 $\Delta$ 余交换。由第 2 题 (c)，$\varepsilon\gamma_r(x)=0$ 当 $r>0$，而 $\varepsilon\gamma_0(x)=1$。因此对 $\Delta(\gamma_p(x))$ 的任一个张量因子施以 $\varepsilon$，得到的都是 $\gamma_p(x)$。三种恒等式都是代数同态之间的等式，在生成元上核实即对全代数成立。这样，余积与余单位皆为代数同态，并与给定分次相容，故得到分次双代数。

---
