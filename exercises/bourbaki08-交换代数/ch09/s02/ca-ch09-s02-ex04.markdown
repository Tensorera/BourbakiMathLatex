## 题面

**第 4 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 C 是无限长度的 $p$-Cohen 环，$k$ 是其剩余域。设 A 是环，$(\mathbf{J}_n)_{n \in \mathbb{N}}$ 是 A 的理想的递降序列，满足 $p\mathbf{J}_n + \mathbf{J}_n^p \subset \mathbf{J}_{n+1}$（对每个 $n \in \mathbb{N}$）。最后，设 $\overline{\varphi}: k \to \mathrm{A} / \mathrm{J}_0$ 是环同态，$(\xi_\lambda)_{\lambda \in \Lambda}$ 是一个 $p$-基（$k$ 的），$(x_\lambda)_{\lambda \in \Lambda}$ 是 C 中提升该 $p$-基的元素族，而 $(a_\lambda)_{\lambda \in \Lambda}$ 是 A 中元素的族，使得 $a_\lambda$ 在 $\mathrm{A} / \mathrm{J}_0$ 中的像为 $\overline{\varphi}(\xi_\lambda)$。

**a)** 对每个 $n\in\mathbf{N}$，存在唯一的同态 $\varphi_{n}$（从 $\mathrm{C}/p^{n+1}\mathrm{C}$ 到 $\mathrm{A}/\mathrm{J}_{n}$），使得 $\varphi_{n}\circ\rho_{n,i}^{\mathrm{C}}=\rho_{n,i}^{\mathrm{A}}\circ\overline{\varphi}$，且使得 $\varphi_{n}$ 把 $x_{\lambda}$ 的类映为 $a_{\lambda}$ 的类。（利用习题 2 与习题 3。）

**b)** 假设 A 对滤过 $(\mathrm{J}_{n})_{n\in\mathbb{N}}$ 所定义的拓扑是分离的且完备的。则存在唯一的从 C 到 A 的环同态 $\varphi$，使得 $\varphi(x_{\lambda}) = a_{\lambda}$（对 $\lambda \in \Lambda$），且 $\varphi$ 通过过渡到商诱导 $\overline{\varphi}$。这一同态是连续的。

**c)** 假设环 A 是局部的、分离的且完备的，有 $J_{n} = m_{A}^{n+1}$（对每个 $n \in N$），有 $A/J_{0} = k$，且 $\overline{\varphi}$ 是恒等映射。证明在 $\varphi$ 之下 C 在 A 中的像是 $A'$ 的包含每个元素 $a_{\lambda}$ 的唯一 Cohen 子环，从而给出 § 2, n° 2 定理 1 的 a) 款的另一个证明；若 k 是完美的且 C 是环 W(k)，则得到 § 2, n° 4 定理 2 的另一个证明。

## 解答

**a)** 剩余同态给出 $p\in J_0$。对有限环第 3 题的生成元，作题设指定的赋值。第 2 题证明 (i)–(iv) 在目标成立，而 (v) 由第 2 题 b) 的乘幂等式及 $a_\lambda$ 的剩余类得到。由生成元与关系得唯一同态。反过来，任何给定剩余同态的环同态都必须把 $p^i\widetilde a^{p^{n-i}}$ 送到其像的同一表达式，所以必与上述赋值一致。

**b)** 将第 $n+1$ 层的同态投影到 $A/J_n$ 后，$p^{n+1}$ 为零，所以可通过源的第 $n$ 层。它有指定的剩余同态与提升元，由 a) 等于 $\varphi_n$。对两边取逆极限得 $\varphi$，且 $\varphi(p^{n+1}C)\subset J_n$，故连续。任何符合题意的同态在每一有限商都是 $\varphi_n$，由分离性即得唯一性。

**c)** $\varphi$ 的像 $D$ 是 $C$ 模去 $0$ 或某个 $p$ 的幂理想所得的 $p$-环，且其剩余域通过 $D\to k$ 同构到 $k$，因此是所求的 Cohen 子环。若 $E$ 是另一个含有各 $a_\lambda$ 的 Cohen 子环，把 a) 或 b) 应用于 $E$ 的 $p$-进滤过，得 $C\to E$，给定同一个剩余域恒等映射及提升元。此映射逐次提升每个 $p$-进分次层，故满射。与 $E\hookrightarrow A$ 复合后由 b) 的唯一性等于 $\varphi$，所以 $E=D$。完美域的 $p$-基为空，取 $C=W(k)$ 即得所述完美剩余域的结论。

---
