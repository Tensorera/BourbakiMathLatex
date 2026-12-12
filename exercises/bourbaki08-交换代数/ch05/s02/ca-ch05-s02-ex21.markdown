## 题面

**第 21 题**

设 A 是包含域 Q 的整闭整环，K 是它的分式域，L 是 K 的代数扩张，B 是 A 在 L 中的整闭包。证明：对 A 的每个理想 a，有 $A \cap aB = a$。

## 解答

取 $x=\sum_i a_i b_i\in A\cap\mathfrak a B$，其中 $a_i\in\mathfrak a$、$b_i\in B$。在特征零下，$E=K(b_i:i)$ 是有限可分扩张。归一化迹
$$
T:E\to K,\qquad T(u)=\operatorname{Tr}_{E/K}(u)/[E:K]
$$
在 $K$ 上为恒等。整元的迹整于 $A$ 且属于 $K$，故在 $A$ 内；又 $[E:K]$ 在含 $\mathbb Q$ 的 $A$ 中可逆，故每个 $T(b_i)\in A$。于是 $x=T(x)=\sum_i a_iT(b_i)\in\mathfrak a$。反向包含显然。

---
