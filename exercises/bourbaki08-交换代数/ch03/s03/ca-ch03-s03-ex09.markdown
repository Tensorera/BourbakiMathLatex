## 题面

**第 9 题** ¶

(a) 设 A 为 Zariski 环，m 为 A 的拓扑的定义理想，B 为满足 $A \subset B \subset \hat{A}$ 且是有限生成 A-模的环；证明若 mB 关于 $\hat{A}$ 上的拓扑在 B 中是开的，则必有 B = A（使用 Nakayama 引理）。

\* (b) 设 A 为交换 Noether 环，m 为 A 的理想。证明若 A 关于 m-进拓扑的 Hausdorff 完备化 $\hat{\mathbf{A}}$ 是有限生成 A-模，则 A 关于 m-进拓扑完备（将其化约到 A 为 Hausdorff 的情形；使用第五章，第 2 节，第 1 节，命题 1 和定理 1，证明 A 带 m-进拓扑是 Zariski 环，再借助 (a) 得出结论）。*

## 解答

**(a)** $A$ 在 $\hat A$ 中稠密，且 $\mathfrak mB$ 在 $B$ 中开，所以每个余类 $b+\mathfrak mB$ 都遇到 $A$，即 $B=A+\mathfrak mB$。于是有限生成 $A$ 模 $B/A$ 由 $\mathfrak m$ 乘后仍等自身。$\mathfrak m\subseteq\operatorname{Jac}(A)$，由 Nakayama 引理 $B/A=0$。

**(b)** 先除以 $J=\bigcap_n\mathfrak m^n$，这不改变 Hausdorff 完备化及所给有限性；分离化完备等价于原来的可能非分离拓扑完备。现在 $A\to\hat A$ 单射且有限，故整。$\mathfrak m\hat A$ 在完备环的 Jacobson 根内，因为对该理想内的任意 $x$，几何级数给出 $1-x$ 的逆。由整扩张的躺上定理，每个 $A$ 的极大理想是 $\hat A$ 的某个极大理想的收缩，故 $\mathfrak m\subseteq\operatorname{Jac}(A)$。因此 $A$ 是所需 Zariski 环，而且 $\mathfrak m\hat A$ 是 $\hat A$ 的开理想，由 Noether 环的完备化定理。对 $B=\hat A$ 应用 (a)，得到 $A=\hat A$。

---
