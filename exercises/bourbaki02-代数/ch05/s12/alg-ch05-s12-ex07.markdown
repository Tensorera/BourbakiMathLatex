## 题面

设 K 为有限域，E 为 K 的 n 次代数扩张，且 $(\alpha_{1}, \ldots, \alpha_{n})$ 为 E 在 K 上的正规基；假设循环伽罗瓦群 $\operatorname{Gal}(\operatorname{E}/\operatorname{K})$ 由循环置换 $\sigma = (\alpha_{1}\alpha_{2} \ldots \alpha_{n})$ 生成。设 $\tau$ 为向量 K-空间 E 的一个自同构，使得对每个 $x \in E$ ，$\tau(x)$ 在 E 上与 x 共轭（参见 V，第 154 页，习题 8）。

a) 证明：若 $\mathbf{K}$ 至少有 3 个元素，则 $\tau$ 是域 E 的 K-自同构（归结到 $\tau(\alpha_1) = \alpha_1$ 的情形，并考虑 $\tau(\alpha_1 + c\alpha_j)$ ，其中 $c \in \mathbf{K}$ ）。

b) 如果 $K = F_{2}$ ，证明对每个元素 $\rho \in \operatorname{Gal}(E/K)$ ，关系式 $\rho(\alpha_{r}) = \alpha_{r'}$ 与 $\rho(\alpha_{s}) = \alpha_{s'}$ 蕴含 $r' - r \equiv s' - s \pmod{n}$ 。由此推出，若 n > 5，则 $\tau$ 是域 E 的 K-自同构。（注意：若 $\tau(\alpha_{1}) = \alpha_{1}$ 且 $\tau(\alpha_{1} + \alpha_{h}) = \alpha_{1} + \alpha_{k}$ ，其中 $k \neq h$ ，则必有 $h + k = n + 2$ ；由此推出必然有 $\tau(\alpha_{2}) = \alpha_{n}$ 且 $\tau(\alpha_{4}) = \alpha_{4}$ 或 $\tau(\alpha_{4}) = \alpha_{n-2}$ ，这导致矛盾。）

c) 对于 $\mathbf{K} = \mathbf{F}_2$ 且 $3 \leqslant n \leqslant 5$ ，向量 K-空间 E 的下列自同构不是 E 的域自同构：

$$
\text { for } \quad n = 3, \tau : (\alpha_ {1}, \alpha_ {2}, \alpha_ {3}) \mapsto (\alpha_ {1}, \alpha_ {3}, \alpha_ {2})
$$

$$
\text { for } \quad n = 4, \tau : (\alpha_ {1}, \alpha_ {2}, \alpha_ {3}, \alpha_ {4}) \mapsto (\alpha_ {1}, \alpha_ {4}, \alpha_ {3}, \alpha_ {2})
$$

$$
\text { for } \quad n = 5, \tau : (\alpha_ {1}, \alpha_ {2}, \alpha_ {3}, \alpha_ {4}, \alpha_ {5}) \mapsto (\alpha_ {1}, \alpha_ {5}, \alpha_ {4}, \alpha_ {3}, \alpha_ {2})
$$

但它们满足 $\tau(x)$ 与 $x$ 共轭，对一切 $x \in E$ 成立。

## 解答

把下标视为 $\mathbf Z/n\mathbf Z$，正规基记为 $e_0,\ldots,e_{n-1}$，使 $\sigma(e_i)=e_{i+1}$。$\tau$ 将各基向量映为基向量，因此定义下标置换 $\pi$。先复合适当的 $\sigma$ 的幂，使 $\pi(0)=0$。

**a)** 取 $c\in K\setminus\{0,1\}$。对 $j\ne0$，$e_0+c e_{\pi(j)}$ 与 $e_0+c e_j$ 相差同一个循环平移。由于系数 $1,c$ 互异，该平移必须固定下标 $0$，所以 $\pi(j)=j$。恢复原平移即为域自同构。

**b)** 每个 $\rho=\sigma^h$ 在所有下标上同加 $h$，故所给差相等。对 $\mathbf F_2$ 上向量，其支集在 $\tau$ 作用下必须变为原支集的一次平移。由二元支集 $\{0,j\}$ 得 $\pi(j)=\pm j$。若 $\pi(1)=1$，由 $\{1,j\}$ 的平移条件得 $\pi(j)-1=\pm(j-1)$。若 $\pi(j)=-j$ 且不等于 $j$，该式要求 $2j=0$ 或 $2=0$ 于 $\mathbf Z/n\mathbf Z$，均矛盾（$n>5$）。故 $\pi$ 为恒等。若 $\pi(1)=-1$，对 $-\pi$ 同样应用二元条件（反射保持无向差），可知 $\pi(j)=-j$ 对所有 $j$ 成立。但当 $n>5$ 时，三元支集 $\{0,1,3\}$ 的循环间隔为 $(1,2,n-3)$，三个间隔互异。其镜像间隔的次序反转，不能是原序列的循环轮换，故镜像不是一次平移，排除该情形。

**c)** 三个给定置换都是 $j\mapsto-j$，它们固定 $0$ 却非恒等，所以并非域自同构。$n\le5$ 时，每个支集或其补集至多含两个点。空集和单点的镜像都是其平移，二点集 $\{i,j\}$ 的镜像是平移 $-i-j$ 的结果。平移与取补集相容，故每个支集的镜像都与原支集相差平移，证明共轭性。

---
