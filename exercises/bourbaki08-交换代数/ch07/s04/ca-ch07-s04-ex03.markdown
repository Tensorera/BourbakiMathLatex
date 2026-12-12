## 题面

**第 3 题**

设 A 为整闭 Noether 整环，K 为其分式域，M 为 K 上某有限秩向量空间的自反格，L 为包含 M 的 V 的自由格。证明存在 V 的自由格 $L_{1}$ 使 $M = L \cap L_{1}$。（考虑使 $L_{p} \neq M_{p}$ 的 A 的高度为 1 的素理想 p 所成的有限集 I，以及主理想整环 $S^{-1}A$，其中 $S = \bigcap_{p \in I} (A - p)$；证明存在 V 的自由格 $L_{0}$，使 $M_{p} = (L_{0})_{p}$ 对所有 $p \in I$ 成立，且存在 $s \in S$，使 $M \subset s^{-1}L_{0} \subset L_{1}$。）

## 解答

选 $a\ne0$ 使 $aL\subset M$，则 $L_{\mathfrak p}\ne M_{\mathfrak p}$ 的高度一素理想只可能是 $(a)$ 的有限多个素因子。记它们的集合为 $I$；若 $I$ 为空，$M=L$。否则令 $S=A\setminus\bigcup_{\mathfrak p\in I}\mathfrak p$。由有限素理想回避，$S^{-1}A$ 的非零素理想正是 $I$ 中素理想的扩张。因此它是半局部 Dedekind 环，故为主理想整环（对每个极大理想用中国剩余定理选赋值恰为一、在其余极大理想处为单位的生成元）。

取 $S^{-1}M$ 在该主理想整环上的一组基。这也是 $V$ 的 $K$-基，其 $A$-张成记为 $L_0$。于是 $(L_0)_{\mathfrak p}=M_{\mathfrak p}$ 对 $\mathfrak p\in I$ 成立。由于 $M$ 有限生成，可取同一个 $s\in S$ 使 $M\subset s^{-1}L_0$。令 $L_1=s^{-1}L_0$。对 $\mathfrak p\in I$，有 $(L_1)_{\mathfrak p}=M_{\mathfrak p}$；对其余高度一素理想，有 $L_{\mathfrak p}=M_{\mathfrak p}\subset (L_1)_{\mathfrak p}$。由自反格等于其高度一局部格之交，得 $L\cap L_1=M$。

---
