## 题面

**第 2 题**

证明 $\mathbf{H}(\mathbf{U},\mathbf{V}) = \sum_{n = 0}^{\infty}\frac{1}{n!} (\operatorname {ad}\mathbf{U})^{n}(\mathbf{H}(\mathbf{V},\mathbf{U}))$。（应用习题 1，注意 $\mathbf{H}(\mathbf{U},\mathbf{H}(\mathbf{H}(\mathbf{V},\mathbf{U}), - \mathbf{U})) = \mathbf{H}(\mathbf{U},\mathbf{V}).$）

## 解答

由定义 $e^{H(V,U)}=e^Ve^U$，所以
$$
e^U e^{H(V,U)}e^{-U}=e^U e^V=e^{H(U,V)}.
$$
对左端运用第 1 题的共轭公式（以 $H(V,U)$ 代入 $V$），再对两边取形式对数，即得
$H(U,V)=\sum_{n\ge0}(\operatorname{ad}U)^n(H(V,U))/n!$。

---
