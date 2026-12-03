## 题面

设 A 是一个整环。A-模 E 称为可除的，如果对所有 $x \in E$ 以及 A 中所有 $\alpha \neq 0$ ，存在 $y \in E$ 使得 $\alpha y = x$ 。

(a) 设 E、F 是两个 A-模。证明：若 E 是可除的，则 $E \otimes_{A} F$ 也是可除的。若 E 是可除的且 F 是无挠的，则 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{F})$ 是无挠的。若 E 是一个挠 A-模而 F 是可除的，则 $E \otimes_{A} F = \{0\}$ 。若 E 是一个挠 A-模而 F 是无挠的，则 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{F}) = \{0\}$ 。

(b) 证明每个内射 A-模（§ 2，习题 11）都是可除的；反之，每个可除的无挠 A-模都是内射的（利用 § 2 习题 11 的判据 (δ)）。

## 解答

**(a)** $E$ 可除时，对非零 $\alpha$，任一张量和 $\sum_i x_i\otimes y_i$ 可逐项写为 $\alpha\sum_i x_i'\otimes y_i$，因为可选 $\alpha x_i'=x_i$。故张量积可除。若 $F$ 无挠，且 $\alpha f=0$ 于 $\operatorname{Hom}_A(E,F)$，则 $\alpha f(x)=0$ 对所有 $x$，故 $f(x)=0$，所以此 Hom 无挠，这一结论并不要求 $E$ 可除。

若 $E$ 是挠模、$F$ 可除，取纯张量 $x\otimes y$，选 $\alpha\ne0$ 消去 $x$，再写 $y=\alpha y'$。则 $x\otimes y=\alpha x\otimes y'=0$。纯张量生成，故张量积为零。若 $E$ 挠而 $F$ 无挠，则任意同态的像仍由挠元组成，而 $F$ 无非零挠元，故 Hom 为零。

**(b)** 设 $D$ 内射。对 $\alpha\ne0$、$x\in D$，在理想 $\alpha A$ 上定义线性映射 $\alpha a\mapsto ax$，由 $A$ 整知良定。内射性使它延到 $A$ 上；若 $1$ 的像为 $y$，就有 $\alpha y=x$，所以 $D$ 可除。

反向设 $D$ 可除又无挠。按 §2 习题 11 的判据，只须证明任意理想 $I\subseteq A$ 上的线性映射 $f:I\to D$ 可延到 $A$。若 $I=0$ 取零延拓。否则固定 $0\ne a\in I$，由可除性取 $y\in D$ 使 $ay=f(a)$。对每个 $b\in I$，有
$$
a f(b)=f(ab)=b f(a)=ab y.
$$
由无挠性消去 $a$，得 $f(b)=by$。因此映射 $A\to D,\ b\mapsto by$ 是所需延拓，故 $D$ 内射。

---
