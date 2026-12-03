## 题面

采用第 1 小节的记号，令 Q(x) = Φ(x, x)；向量空间 E 典范地等同于 C⁻(Q)（§ 9，第 1 小节）。对每个 z ∈ C⁺(Q) 与每个 x ∈ E，有 zx ∈ E；证明 x ↦ zx 是 A(Φ) 的一个元素，且 z ↦ sz 是 C⁺(Q) 到代数 A(Φ) 上的一个同构。

## 解答

记 $\alpha_i=\Phi(e_i,e_i)$，$\delta=-\alpha_2/\alpha_1$，令 $j=e_2e_1/\alpha_1$。Clifford 基定理给出 $C^-=Ae_1+Ae_2=E$，$C^+=A+Aj$。由 $e_1e_2=-e_2e_1$，有 $je_1=e_2$、$je_2=\delta e_1$。因此左乘 $a+bj$ 的矩阵为 $\begin{pmatrix}a&\delta b\\ b&a\end{pmatrix}$，这些恰是第 1 小节命题 1 中 $A(\Phi)$ 的元素。结合律保证左乘保持乘法，由矩阵公式又有线性双射，故为代数同构。

---
