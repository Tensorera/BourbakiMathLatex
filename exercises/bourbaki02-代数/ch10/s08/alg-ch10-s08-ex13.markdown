## 题面

假设A是左且右诺特的。证明以下条件是等价的：

$\alpha)\ \mathrm{dh}(\mathbf{A}) \leqslant 2.$

β) 对于所有整数 $p, q$ 以及每个 A-线性映射 $u: \mathbf{A}^p \to \mathbf{A}^q$ ， $u$ 的核是投射 A-模。

γ) 每个有限生成A-模的对偶都是投射的。

## 解答

由 $\alpha$，把 $u$ 的核视为 $\operatorname{coker}u$ 的第二合冲模，即知它投射，故有 $\beta$。若 $\beta$ 成立，对左理想 $I$ 取有限生成组，得到 $A^p\to A\to A/I\to0$，其中第一箭头之核投射。于是所有循环左模的投射维数至多 $2$；习题 6 给出 $\alpha$。

对有限生成左模 $M$，由于左诺特，有有限表示 $A^p\to A^q\to M\to0$，对偶化得 $M^*=\ker((A^q)^*\to(A^p)^*)$。反过来，任一有限秩自由右模间的映射都是一个左模映射的对偶，因此其核也是某个有限表示左模的对偶。于是 $\gamma$ 等价于 $\beta$ 的右侧版本，从而等价于 $\operatorname{dh}(A^\circ)\le2$。两侧诺特时，习题 8 给出 $\operatorname{dh}(A^\circ)=\operatorname{td}(A^\circ)=\operatorname{td}(A)=\operatorname{dh}(A)$，结论成立。

---
