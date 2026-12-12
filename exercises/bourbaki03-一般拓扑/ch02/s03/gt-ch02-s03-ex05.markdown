## 题面

设 X 是 Hausdorff 一致空间，且 X 是 $\hat{X}$ 的可数个开集之交。证明若 Y 是任一以 X 为一致子空间的 Hausdorff 一致空间，则 X 是 Y 的一个闭子集与 Y 的可数个开集之交。

## 解答

把 $Y$ 一致嵌入其 Hausdorff 完备化 $\widehat Y$。$\widehat Y$ 中 $X$ 的闭包是完备 Hausdorff 一致空间，且含有稠密的一致子空间 $X$，故是 $X$ 的完备化。由完备化唯一性，可把题设的开集转为该闭包中的开集 $G_n$，使 $X=\bigcap_n G_n$。

与 $Y$ 相交后，$\overline X^{\,Y}=\overline X^{\,\widehat Y}\cap Y$ 是 $Y$ 的闭集，每个 $G_n\cap Y$ 在该闭子空间内相对开。取 $Y$ 的开集 $U_n$ 使 $U_n\cap\overline X^{\,Y}=G_n\cap Y$，即有 $X=\overline X^{\,Y}\cap\bigcap_n U_n$。

---
