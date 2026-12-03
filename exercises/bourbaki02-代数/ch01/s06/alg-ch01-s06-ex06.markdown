## 题面

设 I 是一个集合；记 $\mathbf{F} = \mathbf{Z}, \mathbf{E} = \mathbf{Z} \times (\mathbf{Z}/2\mathbf{Z})^{\mathrm{I}}$ 和 $\mathbf{G} = \mathbf{Z}/2\mathbf{Z} \times (\mathbf{Z}/2\mathbf{Z})^{\mathrm{I}}$。

(a) 定义一个非平凡扩张 $\mathbf{F} \xrightarrow{i} \mathbf{E} \xrightarrow{p} \mathbf{G}$。

(b) 证明：若 I 是无限的，则 E 同构于 $F \times G$。

## 解答

**(a)** 设 $B=(\mathbf Z/2\mathbf Z)^I$，用加法记号。定义 $i(n)=(2n,0)$，以及 $p(m,b)=(m\bmod2,b)$。$i$ 单射，$p$ 满射，且 $\ker p=i(\mathbf Z)$。若截面存在，则 $G$ 中的二阶元素 $(1,0)$ 必有阶为 $2$ 的提升。但它的每个提升都有奇数第一坐标，因而具有无限阶，矛盾。故此扩张不平凡。

**(b)** 若 $I$ 无限，则 $I\sqcup\{\ast\}$ 可与 $I$ 双射。例如，从 $I$ 选取一列不同元素，把新点置于该列的首位并顺移其余各点。重排坐标得到 $B\simeq\mathbf Z/2\mathbf Z\times B$，所以 $E=\mathbf Z\times B\simeq F\times G$。这个群同构不改变 (a) 中关于指定的 $i,p$ 的结论。

---
