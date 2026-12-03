## 题面

设 E 与 F 是两个实 Hilbert 空间。

**a)** 证明存在一个连续线性映射 $\varphi$（$\mathbf{E} \otimes_2 \mathbf{F}$ 到 $\mathcal{L}(\mathbf{E}; \mathbf{F})$ 中的），它由下列条件刻画：$\varphi(x \otimes y)(x') = (x|x') \cdot y$（对 $x, x'$（$\mathbf{E}$ 中的）与 $y$（$\mathbf{F}$ 中的））。证明 $\varphi$ 的范数为 1，且 $\varphi(\mathbf{E} \otimes \mathbf{F})$ 是 $\mathbf{E}$ 到 $\mathbf{F}$ 中的有限秩连续线性映射所成的集合。

**b)** 证明 $\varphi$ 是 $E \otimes_2 F$ 到 E 到 F 中的 Hilbert--Schmidt 线性映射所成的集合 HS (E, F) 上的一个双射（利用 Exer. 8 c) 与 Prop. 3）。给 HS (E, F) 赋以从 $E \otimes_2 F$ 的 Hilbert 空间结构借助双射 $\varphi$ 导出的结构；相应的范数记作 $\|u\|_2$。设 $u \in \mathrm{HS}(E, F)$；定义 E 上的正二次型 $Q_u$ 与 H 如下：$Q_u(x) = \|u(x)\|^2$ 与 $H(x) = \|x\|^2$。证明 $\|u\|_2^2 = \operatorname{Tr}(Q_u / H)$。

**c)** 设 $\mathbf{E}_1$ 与 $\mathbf{F}_1$ 是两个实 Hilbert 空间，$u: \mathbf{E}_1 \to \mathbf{E}$、$v: \mathbf{F} \to \mathbf{F}_1$ 是连续线性映射。设 $\varphi_1$ 是 $\mathbf{E}_1 \otimes_2 \mathbf{F}_1$ 到 $\mathrm{HS}(\mathbf{E}_1, \mathbf{F}_1)$ 上的按类似于 $\varphi$ 的方式定义的同构。证明 $v \circ \varphi(t) \circ u = \varphi_1((u^* \otimes v)(t))$ 对所有 $t \in \mathbf{E} \otimes_2 \mathbf{F}$ 成立。由此推出，对每个 Hilbert-Schmidt 映射 $w$（$\mathbf{E}$ 到 $\mathbf{F}$ 中的），线性映射 $v \circ w \circ u$（$\mathbf{E}_1$ 到 $\mathbf{F}_1$ 中的）是 Hilbert-Schmidt 的，且 $\|v \circ w \circ u\|_2 \leqslant \|v\| \cdot \|w\|_2 \cdot \|u\|$。

## 解答

---
