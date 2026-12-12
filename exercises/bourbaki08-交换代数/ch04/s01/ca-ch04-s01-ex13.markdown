## 题面

**第 13 题** ¶

设 A 是 Noether 环，E 是有限生成 A-模，p、q 是 A 的两个素理想，满足 $p \subset q$ ，a 是 q 的一个元素。假设 $p \in \text{Ass}(E)$ 且位似映射 $a_{E}$ 是单射。证明存在素理想 $n \in \text{Ass}(E/aE)$ 使 $p + Aa \subset n \subset q$ 。（把 A 换成 $A_{q}$ ，可设 A 是以 q 为极大理想的局部环。设 $F \neq 0$ 是 E 中由满足 px = 0 的 x 组成的子模。证明关系 $F \subset aE$ 将导出 F = aF，并用 Nakayama 引理得出矛盾。然后用第 4 节命题 8。）

## 解答

先在 $\mathfrak q$ 处局部化。由 Noether 环的伴随素理想局部化定理，$\mathfrak pA_\mathfrak q$ 仍伴随；以下先以 $A$ 为局部环。令 $F=(0:_E\mathfrak p)$，它非零且有限生成。若 $F\subseteq aE$，对 $x=ay\in F$，由 $a$ 在 $E$ 上单射，$a\mathfrak py=0$ 蕴含 $\mathfrak py=0$，故 $F=aF$。$a\in\mathfrak q$，Nakayama 给出矛盾。故 $F$ 在 $E/aE$ 中的像非零且被 $\mathfrak p+Aa$ 零化。取该像的任一伴随素理想，即得到局部化中的所求素理想。收缩到原环，由同一局部化定理属于 $\operatorname{Ass}(E/aE)$，且介于 $\mathfrak p+Aa$ 与 $\mathfrak q$ 之间。

---
