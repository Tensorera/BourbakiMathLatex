## 题面

**第 18 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{a}$ 为半单李代数，$l = \mathrm{rk}(\mathfrak{a})$，I 为 $\mathfrak{a}$ 上不变多项式函数的代数，且 $\mathrm{P}_1, \ldots, \mathrm{P}_l$ 为 I 的齐次元素，并且作为代数生成 I。$\mathrm{P}_i$ 定义多项式映射 $\mathrm{P} : \mathfrak{a} \to k^l$。若 $x \in \mathfrak{a}$，以 $\mathrm{D}_x\mathrm{P} : \mathfrak{a} \to k^l$ 表示 P 在 $x$ 处的切线性映射（第VII章附录I第2节）。

**a)** 令 $\mathfrak{h}$ 为 $\mathfrak{a}$ 的 Cartan 子代数，令 $x \in \mathfrak{h}$。证明以下条件等价：

**(i)** $D_{x}P|\mathfrak{h}$ 是从 $\mathfrak{h}$ 到 $k^{l}$ 的同构；

**(ii)** $x$ 是正则的。

（将情形化归为分裂情形。取 $\mathfrak{h}$ 的一个基，并记 $d(x)$ 关于此基的矩阵的行列式为 $\mathrm{D}_x\mathrm{P}|\mathfrak{h}$。利用第V章§5第4节的命题5证明，存在 $c \in k^*$，使得 $d(x)^2 = c \prod_{\alpha \in \mathrm{R}} \alpha(x)$，

其中 $\alpha$ 属于 $R$ 的根集 $(\mathfrak{a},\mathfrak{h})$。）

若满足这些条件，则 $\mathfrak{a} = \mathfrak{h} \oplus \operatorname{Im} \operatorname{ad}(x)$，且 $\operatorname{Ker} D_x P = \operatorname{Im} \operatorname{ad}(x)$（使用习题6证明 $D_x P$ 在 $\operatorname{Im} \operatorname{ad}(x)$ 上为零）。

**b)** 证明满足 $x \in a$ 秩为 l 的 $D_{x}P$ 的集合是 a 在 Zariski 拓扑中的稠密开子集。

## 解答

---
