## 题面

**第 17 题** ¶

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 R 为约化根系，B 为 R 的一个基。对 B 的任意子集 J，令 W $_{J}$ 为由反射 s $_{\alpha}$（其中 $\alpha \in J$）生成的 W(R) 的子群，并令 w $_{J}$ 为 W $_{J}$ 的最长元素。令 $\Phi$ 为所有 w $_{J}$ 所成的集合。

**a)** 证明，元素 $w \in \mathrm{W}(\mathbb{R})$ 属于 $\Phi$，当且仅当

$$
\mathrm{W} (\mathrm{B}) \subseteq \mathrm{R} _ {+} (\mathrm{B}) \cup (- \mathrm{B}).
$$

(为证明条件的充分性，令 $\mathrm{J}_1$ 为 $\alpha \in \mathrm{B}$ 且满足 $w(\alpha) \in -\mathrm{B}$ 的元素所成的集合，并置 $\mathrm{J} = -w(\mathrm{J}_1)$。若 $\alpha \in \mathrm{J}_1$，则 $w(\alpha) \in -\mathrm{J}$ 且 $w_{\mathrm{J}}w(\alpha) \in \mathrm{B}$；

若 $\alpha \in \mathrm{B} - \mathrm{J}_1$，则 $w_{\mathrm{J}}w(\alpha) \in \mathrm{R}_{+}$：否则 $w(\alpha)$ 将为正的而 $w_{\mathrm{J}}w(\alpha)$ 为负的，这将意味着 $w(\alpha)$ 属于由 $\beta \in J$ 生成的子系统，而 $\alpha$ 属于由 $\beta \in \mathrm{J}_1$ 生成的子系统，这是荒谬的。推出 $w_{\mathrm{J}}w = 1$。

## 解答

若 \(w=w_J\)，它把子系统的简单根 \(J\) 置换为 \(-J\)；对 \(\alpha\in B\setminus J\)，\(W_J\) 的作用不改动 \(J\) 之外的简单根坐标，故 \(w_J\alpha\) 仍为正。这给必要性。

反之，设 \(w(B)\subset R_+\cup(-B)\)，令 \(J_1=\{\alpha\in B:w\alpha\in-B\}\)，\(J=-w(J_1)\)。若 \(\alpha\in J_1\)，则 \(w_Jw\alpha\in J\)。若 \(\alpha\notin J_1\)，则 \(w\alpha\) 为正；若 \(w_Jw\alpha\) 为负，它的 \(J\) 外坐标本来就必须为零（因为不被 \(W_J\) 改变），故 \(w\alpha\in\operatorname{span}J\)。于是 \(\alpha\in\operatorname{span}J_1\)，与简单根独立性矛盾。故 \(w_Jw\) 将全部简单根送为正，从而保持正系统，只能是 \(1\)。因 \(w_J^2=1\)，即 \(w=w_J\)。

---
