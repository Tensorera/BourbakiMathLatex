## 题面

**第 1 题**

设 I 是一个非空的右滤预序集，并设 $(\mathbf{A}_{\alpha}, \varphi_{\beta\alpha})$ 是关于 I 的环的归纳系统。对于 I 中的每个指标 $\alpha$，给定 $q_{\alpha}$（$A_{\alpha}$ 的一个理想）。假设 $\varphi_{\beta\alpha}(q_{\alpha}) A_{\beta} = q_{\beta}$ 对于 $\beta \geqslant \alpha$ 成立。记 A 为 $A_{\alpha}$ 的归纳极限，并且对于 $\alpha \in I$，记 $\varphi_{\alpha}: A_{\alpha} \to A$ 为典范同态。置

$$
\mathfrak {q} = \varinjlim \mathfrak {q} _ {\alpha}.
$$

**a)** 若对于每个 $\alpha \in I$，$q_{\alpha}$ 是 $A_{\alpha}$ 的极大理想，则 $q$ 是 $A$ 的极大理想。

**b)** 若对于每个 $\alpha \in I$，$\mathfrak{q}_{\alpha}$ 包含于 $A_{\alpha}$ 的根基中，则 $\mathfrak{q}$ 包含于 $A$ 的根基中。

**c)** 若对于每个 $\alpha\in\mathbf{I}$ 和每个 $\beta\in\mathbf{I}$，当 $\beta\geqslant\alpha$ 时，同态 $\varphi_{\beta\alpha}$ 都是忠实平坦的，则对于所有 $\alpha\in\mathbf{I}$，$\varphi_{\alpha}$ 都是忠实平坦的。

以下设 c) 的假设成立。

$d)$ 若对于每个 $\alpha\in I$，$\mathbf{A}_{\alpha}$ 关于 $\mathfrak{q}_{\alpha}$-进拓扑是分离的，则 A 关于 $\mathfrak{q}$-进拓扑是分离的。

**e)** 若对于每个 $\alpha \in I$，$A_{\alpha}$ 是诺特的，且 A/q 是诺特的，则 $(1 + q)^{-1}A$ 是诺特的。（理由同附录命题 1 的证明，此外使用下面的结果，该结果将被证明：

设 B 是一个交换环，p 是 B 的一个理想，$\widehat{B}$ 是 B 关于 p-进拓扑的分离完备化，且 $i: B \to \widehat{B}$ 是典范映射。则存在唯一一个环同态 $j: (1 + p)^{-1}B \to \widehat{B}$，它延拓 $i$。对于 $(1 + p)^{-1}B$ 的每个极大理想 m，都有 $j(m)\widehat{B} \neq \widehat{B}$。

## 解答

**a)** 由滤过余极限的正合性，$A/\mathfrak q=\varinjlim A_\alpha/\mathfrak q_\alpha$。右方为域的单射系统之并，因而为域。

**b)** 给定 $a\in A$ 与 $x\in\mathfrak q$，在公共阶段表示它们，可令 $x_\alpha\in\mathfrak q_\alpha$。因 $\mathfrak q_\alpha$ 在 Jacobson 根基中，$1-a_\alpha x_\alpha$ 可逆，故 $1-ax$ 可逆。这是 $x$ 属于 Jacobson 根基的判据。

**c)** 固定 $\alpha$，可在 $\beta\ge\alpha$ 的共尾系统上取极限，所以 $A$ 是平坦 $A_\alpha$-模。对任意真理想 $L\subset A_\alpha$，$A_\beta/LA_\beta$ 非零，且其转移映射单射，因为它是忠实平坦转移的基变换。故 $A/LA\ne0$，证明忠实性。

**d)** 对任意 $\alpha$，有 $\mathfrak q_\alpha A=\mathfrak q$。若 $x=\varphi_\alpha(x_\alpha)\in\bigcap_n\mathfrak q^n$，忠实平坦给出 $\mathfrak q^n\cap A_\alpha=\mathfrak q_\alpha^n$。于是 $x_\alpha$ 由分离性为零，故 $x=0$。

**e)** 先证提示的断言。$1+\mathfrak p$ 的像在 $\widehat B$ 中可逆，逆元由几何级数给出，于是可唯一延拓至 $B'=(1+\mathfrak p)^{-1}B$。$\mathfrak p B'$ 包含在 Jacobson 根基中：若 $u=x/s\in\mathfrak p B'$，$1-u=(s-x)/s$ 可逆（$s,s-x\in1+\mathfrak p$）。所以任何极大理想 $\mathfrak m$ 来自 $B'/\mathfrak p B'\simeq B/\mathfrak p$ 的极大理想。沿 $\widehat B\to B/\mathfrak p$ 再到其剩余域，得到将 $j(\mathfrak m)$ 映为零的满射，故 $j(\mathfrak m)\widehat B$ 为真理想。

现在 $\mathfrak q=\mathfrak q_\alpha A$ 有限生成，因为 $A_\alpha$ Noether。故 $\mathfrak q$-进完备化 $C=\widehat A$ 满足 $C/\mathfrak q^n C=A/\mathfrak q^n$，且对 $\mathfrak q C$ 分离完备（有限生成理想的完备化性质）。$C/\mathfrak q C$ Noether，$\mathfrak q C$ 有限生成，故 $C$ Noether：其分次环是 $C/\mathfrak q C$ 上有限变量多项式环的商，分次理想的有限生成元可经逐层提升和完备性生成原理想。

固定 $\alpha$，$C/\mathfrak q_\alpha^n C=A/\mathfrak q^n$ 对 $A_\alpha/\mathfrak q_\alpha^n$ 平坦，这是 c) 的基变换。由于 $C$ 对 $\mathfrak q_\alpha$ 分离完备，Noether 基环上的进拓扑平坦性判别给出 $C$ 在 $A_\alpha$ 上平坦。遂 $C$ 在滤过极限 $A$ 上平坦（有限个系数的线性关系可在某一级检验）。因 $1+\mathfrak q$ 在 $C$ 中可逆，$C$ 也在 $A'=(1+\mathfrak q)^{-1}A$ 上平坦。提示断言说明它忠实。Noether 性沿忠实平坦下降：任何理想升链在 $C$ 中稳定，收缩即原链，故 $A'$ Noether。

---
