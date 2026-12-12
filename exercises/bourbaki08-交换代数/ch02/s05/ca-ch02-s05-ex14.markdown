## 题面

**第 14 题**

设 A 是一个（交换）环，B 是一个 A-代数，使得 A-模 B 是忠实平坦的且有限表示的。证明下列条件等价：

(α) 对 A 的每个极大理想 m，A/m-代数 B/mB 都是单的且中心的。

(β) B 是一个投射 A-模，且若 $B^{0}$ 表示 B 的反代数，则典范同态 $B \otimes_{A} B^{0} \to \operatorname{End}_{A}(B)$ 是双射。

（归结到 A 是局部环的情形，并应用习题 13。）这时称 B 是 A 上的一个 Azumaya 代数。

## 解答

忠实平坦且有限表示的 $A$-模 $B$ 是有限生成投射模（有限表示平坦判准）。因此典范映射 $\eta:B\otimes_A B^0\to\operatorname{End}_A(B)$ 的 End 项在任意基变换下都可用有限投射对偶公式换基。对每个极大理想 $\mathfrak m$，$B_\mathfrak m$ 是有限自由且忠实的 $A_\mathfrak m$-代数，有一组基；其模 $\mathfrak m$ 的像仍是一组基。由第 13 题，$\eta_\mathfrak m$ 是同构当且仅当 $B/\mathfrak m B$ 单中心。再由局部同构判准，$\eta$ 是同构当且仅当这些条件对所有 $\mathfrak m$ 成立。这就是所求等价性。

---
