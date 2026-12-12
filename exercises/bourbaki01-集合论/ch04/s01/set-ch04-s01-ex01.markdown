## 题面

设 S 为符号 P, X, 的集合， $x_{1}, \ldots, x_{n}$ ，这些字母 $x_{i}$ 权重为0，P权重为1，X权重为2。设T为L(S)中的一个平衡词。这样的词将被称为上的梯队类型 $x_{1}, \ldots, x_{n}$ .

让 $\mathbf{E}_1, \ldots, \mathbf{E}_n$ 是 $n$ 理论中比集合论更强的项。对于每个层级类型 $\mathbf{T}$ （在 $x_1, \ldots, x_n$ 上），如下定义项 $\mathbf{T}(\mathbf{E}_1, \ldots, \mathbf{E}_n)$ ：

(i) 如果 $\mathbf{T}$ 是一个字母 $x_{i}$ ，那么 $\mathbf{T}(\mathbf{E}_{1},\ldots,\mathbf{E}_{n})$ 是集合 $\mathbf{E}_i$ .

(ii) 如果 $\mathbf{T}$ 具有形式 $\mathsf{PU}$ ，那么 $\mathbf{T}(\mathbf{E}_1, \ldots, \mathbf{E}_n)$ 是集合

$$
\mathfrak {P} (\mathrm{U} (\mathrm{E} _ {1}, \dots , \mathrm{E} _ {n})).
$$

(iii) 如果T具有XUV的形式，其中U和V是T的前驱组装，则 $\mathrm{T}(\mathrm{E}_{1},\ldots,\mathrm{E}_{n})$ 是集合 $\mathrm{U}(\mathrm{E}_{1},\ldots,\mathrm{E}_{n})\times\mathrm{V}(\mathrm{E}_{1},\ldots,\mathrm{E}_{n})$ 。证明，对于每个关于 $x_{1},\ldots,x_{n}$ , $\mathrm{T}(\mathrm{E}_{1},\ldots,\mathrm{E}_{n})$ 是各项上的阶梯形 $E_{1},\ldots,E_{n}$ ，反之亦然（通过对阶梯类型长度或阶梯构造方案长度进行归纳证明）。 $\mathrm{T}(\mathrm{E}_{1},\ldots,\mathrm{E}_{n})$ 被称为阶梯类型T在项上的实现 $E_{1},\ldots,E_{n}$ 更精确地说，n 个不同字母上的每个梯队都可以唯一地写成如下形式 $\mathrm{T}(x_{1},\ldots,x_{n})$ ，其中 T 是一个梯队类型。

还说明如何将 n 个映射与 n 个字母上的梯队类型 T 关联起来 $f_{1}, \ldots, f_{n}$ ，并给出这些映射的一个典范扩张。由此推出，如果 n 个字母上的两个梯队构造方案 S， $S'$ 满足 $\mathrm{S}(x_{1}, \ldots, x_{n}) = \mathrm{S}'(x_{1}, \ldots, x_{n}) (x_{1}, \ldots, x_{n} \text{ 为互不相同的字母})$ ，那么 $\langle f_{1}, \ldots, f_{n} \rangle^{S} = \langle f_{1}, \ldots, f_{n} \rangle^{S'}$ .

## 解答

从左向右读取一个类型词，起初有一个待填位置。读到权重 $m$ 的符号便填去一个位置，再产生 $m$ 个子位置。平衡条件恰好保证读完前总有位置，读完时位置全满。这给出唯一的有序树，其叶是 $x_i$，内部节点分别是幂集和有序积。尤其在 $\mathsf XUV$ 中，$\mathsf U$ 的末端是从其首字母起首次填完一个位置之处。

对树归纳，叶、幂集节点和积节点分别用基集、幂集、积的构造规则，得到一个阶梯；反过来对任一阶梯构造方案归纳，每增加一个幂集或积就加上相应根节点。基字母两两不同时，从构造所得项的外层符号恢复根节点，再恢复子项，直至识别各叶，故类型唯一。这里唯一性是形式阶梯的唯一性，给具体基集取值后，不同的阶梯可以得到相等的集合。

在树的叶取对应的 $f_i$，在幂集节点取子映射的直接像，在积节点取两个子映射的直积。按构造方案归纳，方案所给典范扩张就是对结果项这样递归计算所得的映射。因而两个方案在互异基字母上得到同一阶梯时，它们的典范扩张都等于该唯一类型给出的映射。

---
