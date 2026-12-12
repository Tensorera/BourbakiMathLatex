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

**a)** 扩到分裂域不会改变导数矩阵的秩。Chevalley 限制给 $P_i|_{\mathfrak h}$ 一组 Weyl 不变量的多项式生成元。它们的 Jacobian 行列式是非零常数乘 $\prod_{\alpha\in R^+}\alpha$：反射使行列式反号，故每个反射超平面的线性方程整除它；其次数 $\sum_i(\deg P_i-1)$ 就是正根数。于是行列式平方为题给乘积的非零常数倍。非零等价于所有根在 $x$ 上非零，即 $x$ 正则。这时根空间分解给 $\mathfrak a=\mathfrak h\oplus\operatorname{Im}\operatorname{ad}x$，导数在后项为零而在前项为同构。

**b)** 满秩由某个 $\ell$ 阶子式非零刻画，故为开条件。在代数闭包上可取正则 Cartan 元，故至少有一个子式不是零多项式。在无限基域上这样的开集非空且稠密。

---
