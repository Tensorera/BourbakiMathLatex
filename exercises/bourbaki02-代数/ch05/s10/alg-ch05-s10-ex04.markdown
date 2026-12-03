## 题面

设 $\mathbf{N}$ 是域 $\mathbf{K}$ 的一个伽罗瓦扩张, $(\mathrm{E}_i)_{i\in I}$ 是 $\mathbf{N}$ 的一族在 $\mathbf{K}$ 上伽罗瓦的子扩张，使得： $1^{\circ}$ 对每个指标 $i$ ，如果 $\mathbf{F}_i$ 是由 $\mathbf{E}_j$ （ $j\neq i$ ）生成的域，则 $\mathbf{E}_i\cap \mathbf{F}_i = \mathbf{K}$ ; $2^{\circ}$ $\mathbf{N}$ 是由诸 $\mathbf{E}_i$ 的并生成的.

a) 证明： $\mathbf{N}$ 同构于张量积 $\otimes_{i\in I}\mathrm{E}_i$ （III，第470页）（定义一个

这个张量积到N上的同构，利用V中第71页的定理5。

b) 证明： $\operatorname{Gal}(\mathbf{N}/\mathbf{K})$ 同构于拓扑群的乘积 $\operatorname{Gal}(\operatorname{E}_{i}/\operatorname{K})$ .

## 解答

**(a)** 对有限个 $E_i$，按因子逐个加入。每次新因子与此前复合域的交为 $K$，并且这些扩张是 Galois 的，所以它们线性不交。可先对有限 Galois 子扩张用 Galois 对应下的次数公式，再取有向并得到无限情形。因而有限张量积的乘法映射同构到相应复合域。再取有限子集的有向极限，得到总张量积同构到 $N$，其中满射性正来自生成条件。

**(b)** 限制到各因子给出群同态，且各因子生成 $N$，所以单射。给定各因子的自同构，由 (a) 可取它们的张量积作用，得到 $N$ 的自同构，故也满射。限制映射连续，由 Krull 拓扑按有限个元素的稳定子定义可见。源紧、目标 Hausdorff，连续双射为同胚。

---
