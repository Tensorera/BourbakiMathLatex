## 题面

**第 19 题**

设 A 为 Dedekind 整环，a、b 为 A 的分式理想。证明 A-模 A ⊕ ab 与 a ⊕ b 同构。

## 解答

可以分别乘以非零分式域元素，先使 $\mathfrak b$ 为整理想，再把 $\mathfrak a$ 换成与它互素的整理想。具体地，对每个包含 $\mathfrak b$ 的极大理想 $\mathfrak p$，在 $\mathfrak a^{-1}/\mathfrak p\mathfrak a^{-1}$ 中选非零类；这些素理想有限多个。由中国剩余定理可取非零 $u\in\mathfrak a^{-1}$ 满足所有条件，则 $u\mathfrak a\subseteq A$ 且在每个所选 $\mathfrak p$ 处为单位理想。这样两个整理想和为 $A$，交等于积。

互素时，和映射 $\mathfrak a\oplus\mathfrak b\to A$ 满射，核由 $x\mapsto(x,-x)$ 识别为 $\mathfrak a\cap\mathfrak b=\mathfrak a\mathfrak b$。由于 $A$ 自由，该正合列分裂。恢复原来的分式理想只改变各秩一模一个乘法同构，给出 $A\oplus\mathfrak a\mathfrak b\simeq\mathfrak a\oplus\mathfrak b$。

---
