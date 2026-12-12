## 题面

**第 8 题**

设 A 是环，$(\mathrm{S}_{\lambda})_{\lambda \in L}$ 是 A 的乘性子集族，$M = \bigoplus_{\lambda \in L} S_{\lambda}^{-1}A$ 。证明下面两个性质等价：( $\alpha$ ) M 是忠实平坦 A-模；( $\beta$ ) 对 A 的每个极大理想 m，存在 $\lambda \in L$ 使 $m \cap S_{\lambda} = \varnothing$ 。特别地，若 S 是 A 的乘性子集，则 A-模 $S^{-1}A$ 只有当 S 的元素都可逆时才是忠实平坦的，这时 $S^{-1}A$ 等同于 A。

## 解答

每个 $S_\lambda^{-1}A$ 平坦，故其直和平坦。平坦模 $M$ 忠实平坦当且仅当对每个极大理想 $\mathfrak m$，$M/\mathfrak mM\ne0$。事实上必要性来自忠实性；为证明充分性，在任意非零模 $N$ 中取非零循环子模 $A/\mathfrak a$，再取包含 $\mathfrak a$ 的极大理想 $\mathfrak m$。张量后由平坦性和张量的右正合性，$N\otimes_A M$ 有一个子模 $M/\mathfrak aM$，它满射到非零的 $M/\mathfrak mM$，故 $N\otimes_A M\ne0$。

本题中 $M/\mathfrak mM=\bigoplus_\lambda S_\lambda^{-1}(A/\mathfrak m)$；每项在 $S_\lambda$ 避开 $\mathfrak m$ 时是域 $A/\mathfrak m$，否则是零。这正给出所求等价性。只有一个 $S$ 时，条件是它避开每个极大理想，恰等于它的元素都可逆；此时局部化不改变 $A$。

---
