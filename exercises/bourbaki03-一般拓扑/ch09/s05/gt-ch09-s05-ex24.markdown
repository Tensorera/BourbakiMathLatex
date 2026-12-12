## 题面

设 X、Y 是两个拓扑空间。映射 $f: \mathbf{X} \to \mathbf{Y}$ 称为几乎开的，如果对 Y 的每个闭子集 S，$\overline{f}(\mathbf{S})$ 在 X 中是几乎开集（习题 6）。

a) 设 $g: \mathbf{X} \to \mathbf{Y}$ 是具有下列性质的映射：存在贫集 $\mathbf{M}$（含于 $\mathbf{X}$），使 $g|_{\mathbf{CM}}$ 连续。试证 $g$ 是几乎开的。在 $\mathbf{Y}$ 的拓扑具有可数基的情形，考察其逆命题。

b) 假设 Y 是完备正规的（§ 4，习题 8）。设 $(f_n)$ 是 X 到 Y 的几乎开映射序列，使得

$$
\lim _ {n \rightarrow \infty} f _ {n} (x) = f (x)
$$

对每个 $x \in \mathbf{X}$ 存在。试证 $f$ 是几乎开的[按习题 21 a) 的方式论证]。

## 解答

**a)** 若 $g$ 在 $X\setminus M$ 上连续，则对任一闭 $S\subset Y$，逆像在 $X\setminus M$ 的迹相对闭，因而是 $X$ 的某个闭集的迹。所以 $g^{-1}(S)$ 与闭集相差一个 $M$ 的子集，故几乎开。反过来，若 $Y$ 有可数开基 $(V_n)$ 且 $g$ 几乎开，$g^{-1}(V_n)$ 由取余集也几乎开。取开 $O_n$ 使 $M_n=g^{-1}(V_n)\triangle O_n$ 贫。$M=\bigcup_nM_n$ 贫，在其补集上每个 $V_n$ 的逆像都是开迹，故 $g$ 的限制连续。

**b)** 固定闭集 $S\subset Y$。由完备正规性，选递减开集 $U_n$ 满足 $S=\bigcap_n\bar U_n$ 且 $S\subset U_n$。逐点极限与习题 21 a) 的论证给出
\[
f^{-1}(S)=\bigcap_{n\ge1}\bigcup_{j\ge n} f_j^{-1}(U_n).
\]
每个 $f_j^{-1}(U_n)$ 是几乎开集，因为其余集对应于闭集；几乎开集对可数并、可数交封闭（习题 6）。故 $f^{-1}(S)$ 几乎开，$f$ 是几乎开的。

---
