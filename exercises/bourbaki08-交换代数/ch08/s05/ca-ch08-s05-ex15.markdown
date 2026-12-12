## 题面

**第 15 题**

设 X 为诺特空间，U 为 X 的子集。若对于 X 中每个与 U 相交的不可约闭子集 Y，U ∩ Y 都含有 Y 的一个非空开子集，则 U 在 X 中是开的。（反设 U 不是开集，考虑满足 Z ∩ U 不是开集的 X 的极小闭集 Z ⊂ X。）

## 解答

若 $U$ 不开，由 Noether 性可取极小闭集 $Z$，使 $U\cap Z$ 在 $Z$ 中不开。$Z$ 必不可约：若 $Z=Z_1\cup Z_2$ 且两者都是严格较小的闭集，则 $Z_i\setminus U$ 在 $Z_i$ 中闭，从而在 $Z$ 中闭，两者的并等于 $Z\setminus U$，矛盾。

又 $Z\cap U$ 非空，由假设它包含 $Z$ 中的一块非空开集 $V$。令 $F=Z\setminus V$，这是严格较小的闭集，所以 $F\setminus U$ 闭于 $F$ 从而闭于 $Z$。因为 $V\subset U$，有 $Z\setminus U=F\setminus U$，再次矛盾。故 $U$ 开。

---
