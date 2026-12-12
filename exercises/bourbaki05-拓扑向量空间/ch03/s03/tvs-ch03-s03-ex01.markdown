## 题面

设 X 是一个 Hausdorff 拓扑空间，F 是一个拓扑向量空间（在 R 或 C 上）。证明：在从 X 到 F 中的全体连续映射所组成的空间 $\mathcal{C}(X; F)$ 上，紧收敛拓扑与向量空间结构相容。

## 解答

紧收敛拓扑的零邻域由有限个条件 $u(K)\subset V$ 给出，其中 $K\subset X$ 紧、$V$ 是 $F$ 的零邻域。取 $W+W\subset V$ 即得加法连续。对标量乘法，固定 $(\lambda_0,u_0)$。$u_0(K)$ 紧，故有界，因而当 $\lambda$ 足够接近 $\lambda_0$ 时，$(\lambda-\lambda_0)u_0(K)\subset W$。再由 $F$ 的标量乘法连续性，可取 $\lambda_0$ 的一个邻域 $D$ 和 $F$ 的零邻域 $Z$，使 $DZ\subset W$。当 $\lambda\in D$ 且 $(u-u_0)(K)\subset Z$ 时，
$$
(\lambda u-\lambda_0u_0)(K)\subset
\lambda(u-u_0)(K)+(\lambda-\lambda_0)u_0(K)\subset W+W.
$$
对有限多个 $K,V$ 条件取交，即得所需的联合连续性。

---
