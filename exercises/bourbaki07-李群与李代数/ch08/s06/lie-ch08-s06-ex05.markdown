## 题面

**第 5 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

证明若 $\mathfrak{g} = \mathfrak{sl}(2,k)$，则本段的模 $Z(\lambda)$ 同构于§1习题2中的模 $Z(\lambda)$。

## 解答

固定标准最高权向量 $v$，PBW 给基 $v_n=X_-^nv$。由 $[H,X_-]=-2X_-$ 和 $[X_+,X_-]=-H$ 归纳得
$$
X_-v_n=v_{n+1},\quad Hv_n=(\lambda-2n)v_n,\quad
X_+v_n=n(n-1-\lambda)v_{n-1}.
$$
以 $v_n\mapsto(-1)^n n!e_n$ 比较 §1 习题 2 即得同构。

---
