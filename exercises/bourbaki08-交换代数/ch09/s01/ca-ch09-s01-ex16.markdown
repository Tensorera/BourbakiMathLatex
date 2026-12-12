## 题面

**第 16 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

**a)** 设 A、B 是两个环，$\varphi$ 是从 A 到 B 的同态。则映射 $\mathrm{W}(\varphi)$ 使集合 $\mathrm{W(B)}$ 以及对一切 $m \in \mathbf{N}$ 的集合 $\mathrm{W}_{m}(\mathrm{B})$ 都得以赋以 $\mathrm{W(A)}$ -模结构。若 $m$、$n$ 是两个 $\geqslant 0$ 的整数且 $n \geqslant m$，则从 $\mathrm{W}_{n}(\mathrm{B})$ 到 $\mathrm{W}_{m}(\mathrm{B})$ 上的典范映射是 $\mathrm{W(A)}$ -线性的。此外，$\mathrm{W(B)}$（作为 $\mathrm{W(A)}$ -模）是诸 $\mathrm{W}_{m}(\mathrm{B})$ 的投影极限。

**b)** 设 A、B 是两个环，$\psi$ 是从 W(A) 到 B 的同态。令 $\tilde{\psi} = \mathbf{W}(\psi) \circ s_{\mathbf{A}}$（参见习题 15）。从 W(A) 到 W(B) 的映射 $\tilde{\psi}$ 使集合 W(B) 以及对每个 $m \in \mathbf{N}$ 的集合 W $_{m}$ (B) 都得以赋以 W(A) -模结构，且 a) 中最后两个断言仍然成立。若 $\varphi$ 是从 A 到 B 的同态且满足 $\psi = \varphi \circ \Phi_{0}$，则有 $\tilde{\psi} = \mathbf{W}(\varphi)$。

## 解答

**a)** 通过 $W(\varphi)$ 限制标量，$W(B)$ 自然是 $W(A)$-模。其截断 $W_n(B)$ 从 $W(B)\twoheadrightarrow W_n(B)$ 得商模结构，因为截断的核是理想。截断间的投影保这些结构，因此 $W(B)\simeq\varprojlim W_n(B)$ 的逐坐标识别也是 $W(A)$-线性的，包含 $n=0$ 的零模。

**b)** 改用环同态 $\widetilde\psi=W(\psi)s_A$ 限制标量，论证完全相同。若 $\psi=\varphi\Phi_0$，则
$$
W(\psi)s_A=W(\varphi)W(\Phi_0)s_A.
$$
这里 $W(\Phi_0)s_A=\operatorname{Id}_{W(A)}$：在无 $p$-挠的泛环上，其第 $i$ 鬼分量为 $\Phi_0F_A^i=\Phi_i$，再用鬼映射单射并特化。故 $\widetilde\psi=W(\varphi)$。

---
