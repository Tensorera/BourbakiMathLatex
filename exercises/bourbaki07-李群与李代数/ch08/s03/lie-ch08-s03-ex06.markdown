## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

半单李代数 $\mathfrak{a}$ 的两个 Borel 子代数若其交是嘉当子代数，则称它们相反。证明，如果 $\mathfrak{b}$ 是 $\mathfrak{a}$ 的一个 Borel 子代数，且 $\mathfrak{h}$ 是 $\mathfrak{b}$ 的一个嘉当子代数，则存在唯一的 $\mathfrak{a}$ 的 Borel 子代数，它与 $\mathfrak{b}$ 相反且包含 $\mathfrak{h}$。（归约到分裂情形。）

## 解答

先到代数闭包。$\mathfrak h$ 同时为大代数的 Cartan，可把 $\mathfrak b$ 写成 $\mathfrak h+\sum_{\alpha\in R_+}\mathfrak a^\alpha$。任何包含 $\mathfrak h$ 的 Borel 都对应一个正根系 $P$；与 $\mathfrak b$ 的交为 Cartan 等价于 $P\cap R_+=\varnothing$，故必为 $P=-R_+$，且它确实满足条件。因 $\mathfrak h,\mathfrak b$ 定义在 $k$，这一唯一相反 Borel 在 Galois 作用下不变，故下降。唯一性也由扩域后立得。

---
