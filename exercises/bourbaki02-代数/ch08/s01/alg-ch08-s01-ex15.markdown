## 题面

¶ 设 A 是交换环，M 是有限生成的 A-模。

a) 假设对 A 的理想的每个递增序列 $(\mathfrak{a}_{n})_{n\in\mathbf{N}}$ ，序列 $(\mathfrak{a}_{n}\mathrm{M})_{n\in\mathbf{N}}$ 都是平稳的。证明 A-模 M 是诺特的。（化归到 A-模 M 忠实、且对 A 的每个理想 $a\neq0$ ，A-模 M/aM 都是诺特的情形。此时存在 M 的一个子模 $N_{0}$ ，它在使 M/N 忠实的子模 $N\subset M$ 当中是极大的。证明 A-模 $M/N_{0}$ 是诺特的，再证明环 A 是诺特的，并由此完成证明。）

b) \*假设对 A 的理想的每个递降序列 $(\mathfrak{a}_n)_{n \in \mathbf{N}}$ ，序列 $(\mathfrak{a}_n\mathrm{M})_{n \in \mathbf{N}}$ 都是平稳的。证明 A-模 M 是阿廷的。（化归到 A-模 M 忠实的情形。证明此时 A 只有有限多个极大理想，并且借助 VIII, p. 173 命题 1 的证明可知 A 的根是幂零的。推出存在 A 的极大理想的一个有限序列 $(\mathfrak{m}_{1}, \mathfrak{m}_{2}, \cdots, \mathfrak{m}_{n})$ ，其乘积零化 M。对 $n.)_{*}$ 作归纳来完成证明。）

## 解答

**a)** 假设 $M$ 非诺特。在形如 $\mathfrak a M$ 且满足 $M/\mathfrak aM$ 非诺特的子模中可取极大者。否则可构造严格递增的此类子模链，把对应的理想逐项替换成此前各理想之和，便得到递增理想链而不改变作用子模，与假设矛盾。以对应的商模替换 $M$，并用其零化子取 $A$ 的商，可假定 $M$ 忠实且对任意非零理想 $\mathfrak b$，$M/\mathfrak bM$ 诺特。

使 $M/N$ 忠实的 $N$ 构成的集合有极大者 $N_0$。为用佐恩引理，若某个 $a\in A$ 将 $M$ 送入一条链中各 $N$ 的并，因为 $M$ 有限生成，$a$ 将所有生成元送入同一链项，故 $a=0$。因此链的并仍给出忠实商。设 $Q=M/N_0$。若 $Q'\subset Q$ 为非零子模，按极大性 $Q/Q'$ 非忠实，故存在 $a\ne0$ 使 $aQ\subset Q'$。$Q/aQ$ 是诺特模 $M/aM$ 的商；任一递增子模链到了非零项，此后模掉相应的 $aQ$ 就平稳。故 $Q$ 诺特。在其有限生成元上求值给出单射 $A\hookrightarrow Q^r$，因为 $Q$ 忠实。所以 $A$ 诺特，因而 $M$ 诺特，矛盾。

**b)** 商去 $\operatorname{Ann}_A M$ 后设 $M$ 忠实。若 $A$ 有无穷多个不同极大理想 $\mathfrak m_i$，则 $(\prod_{i\le n}\mathfrak m_i)M$ 严格递降：局部化到 $\mathfrak m_{n+1}$ 时，前一项为 $M_{\mathfrak m_{n+1}}$，后一项为其极大理想倍。这个局部模非零，因为忠实有限生成模局部化后仍忠实，由 Nakayama 引理两项不同。

设 $J$ 为 Jacobson 根。取 $r\ge1$ 使 $J^rM=J^{r+1}M$。若此模非零，从 $A$ 开始，在满足 $J^r\mathfrak aM\ne0$ 的理想中向下选取，直到得到 $\mathfrak a$，使没有更小的理想既有这一性质又使作用子模严格缩小，否则得到假设禁止的严格递降链。取 $x\in\mathfrak a$ 使 $J^r xM\ne0$，由这个性质 $\mathfrak a M=xM$，故有限生成。又 $J^r\mathfrak a\subset\mathfrak a$ 且 $J^{2r}\mathfrak a M=J^r\mathfrak a M\ne0$，所以同一极小性给出 $J^r\mathfrak aM=\mathfrak aM$，与 Nakayama 引理矛盾。故 $J^rM=0$，忠实性给出 $J^r=0$。

不同的极大理想彼此互素，其乘积等于交 $J$。所以有限个极大理想的乘积（允许重复）零化 $M$。对乘积长度归纳。设 $I$ 为前 $n-1$ 个理想的乘积，则 $M/IM$ 继承链条件，由归纳为阿廷。还需证明被最后一个极大理想 $\mathfrak m$ 零化的 $IM$ 有限维。设 $k=A/\mathfrak m$，取 $M$ 的有限生成元 $m_1,\ldots,m_d$，则 $IM$ 是 $I/\mathfrak m I$ 的 $d$ 个 $k$-线性像 $x\mapsto xm_j$ 之和。若总像无限维，取其上的一个线性泛函使至少一个像的取值非零，在定义域同时取这些复合泛函的核。所得子空间有限余维，对应于包含 $\mathfrak m I$ 的子理想 $I_1\subset I$，其总像 $I_1M$ 严格缩小（被泛函零化），但仍无限维（至多减少有限维）。重复便得到严格递降的作用子模链，矛盾。所以 $IM$ 有限维，短正合列给出 $M$ 阿廷。

---
