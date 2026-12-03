## 题面

设 E, F 为两个 A-模，且 $u: \mathbf{E} \to \mathbf{F}$ 为线性映射。设 M 为 E 的子模，N 为 F 的子模， $i: \mathbf{M} \to \mathbf{E}$ 为典范单射， $q: \mathbf{F} \to \mathbf{F} / \mathbf{N}$ 为典范满射。证明 $u(\mathbf{M}) = \operatorname{Im}(u \circ i)$ 和 $u^{-1}(\mathbf{N}) = \operatorname{Ker}(q \circ u)$ .

## 解答

因 $i$ 为包含映射，$\operatorname{Im}(u\circ i)=\{u(m):m\in M\}=u(M)$。另一方面，$\ker q=N$，所以 $x\in\ker(q\circ u)$ 当且仅当 $u(x)\in N$，即 $x\in u^{-1}(N)$。

---
