## 题面

¶ a) 证明：域 K 上有限秩的两个弗罗贝尼乌斯代数（相应地弗罗贝尼乌斯且对称的代数）的张量积是弗罗贝尼乌斯代数（相应地弗罗贝尼乌斯且对称的代数）（参见 § 1，第 9 小节，命题 9）。

b) 设 B 是 K 上有限秩的代数，L 是 K 上有限次的扩张。证明：若 L 上的代数 $\mathrm{B}_{(\mathrm{L})} = \mathrm{B} \otimes_{\mathrm{K}} \mathrm{L}$ 是弗罗贝尼乌斯代数（相应地弗罗贝尼乌斯且对称的代数），则 B 也是。（利用上文的习题 2 c) 与 3 c)，以及第 VIII 章 § 2 习题 2。）

## 解答

**a)** 对两个代数取 Frobenius 同态 $\varphi_i$。对 $\varphi_1\otimes\varphi_2$，乘积配对的 Gram 矩阵是两 Gram 矩阵的张量积，故可逆。若两个原同态对称，则在纯张量上直接有 $(\varphi_1\otimes\varphi_2)(xy)=(\varphi_1\otimes\varphi_2)(yx)$，再由线性性推广。

**b)** 令 $B^\vee=\operatorname{Hom}_K(B,K)$。有限维下 $(B_L)^\vee\simeq (B^\vee)_L$，保持相应的左右作用。若扩标后为 Frobenius，则 $B_L$ 同构于 $(B_L)^\vee$ 作为左 $B_L$-模；若对称，则作为双模同构。限制至 $B$ 后，令 $d=[L:K]$，两者分别同构于 $B^{\oplus d}$ 和 $(B^\vee)^{\oplus d}$，因为可取 $L/K$ 的基。双模情形同样可视为 $B\otimes_K B^{\mathrm{op}}$-模。各模有限长度，由 Krull–Schmidt 定理，两侧的不可分解重数先相等再除以 $d$，得到 $B\simeq B^\vee$，保持对应的模作用。由习题 2 c)、3 c) 即得两种下降结论。

---
