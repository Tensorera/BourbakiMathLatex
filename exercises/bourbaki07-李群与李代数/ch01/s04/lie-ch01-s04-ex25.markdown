## 题面

**第 25 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为李 $p$-代数。证明$\mathfrak{g}$的最大幂零理想是$p$-理想（参见 § 1，习题 22）。

## 解答

设 $\mathfrak n$ 为最大幂零理想。若 $x\in\mathfrak n$，则 $\operatorname{ad}x$ 把 $\mathfrak g$ 映到 $\mathfrak n$，且在 $\mathfrak n$ 上幂零，所以它在 $\mathfrak g$ 上幂零。由 Engel 定理可选同一完整旗，使 $\operatorname{ad}\mathfrak n$ 的所有算子严格三角。§1 第 22 题给出由 $\mathfrak n$ 生成的 $p$-理想 $\overline{\mathfrak n}$，它是 $\mathfrak n$ 中元素的迭代 $p$-幂的线性张成。其伴随像由严格三角算子的各次 $p$-幂张成，故仍严格三角，限制到 $\overline{\mathfrak n}$ 的每个伴随作用幂零。再次用 Engel 定理，$\overline{\mathfrak n}$ 是幂零理想，最大性给 $\overline{\mathfrak n}=\mathfrak n$。

---
