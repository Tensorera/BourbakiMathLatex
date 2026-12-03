## 题面

假设环 A 是诺特的；设 M 是一个有限生成的 A-模，其投射维数为 n。证明 k-模 Ext $_{A}^{n}$ (M, A) 是非零的。

## 解答

可取长 $n$ 的有限生成投射分解 $P_\bullet\to M$。的确，逐次用有限秩自由模满射，核因诺特性有限生成，第 $n$ 个合冲模因维数平移而投射。若 $n>0$ 且 $\operatorname{Ext}^n_A(M,A)=0$，则每个 $P_n\to A$ 延拓到 $P_{n-1}$。取 $P_n$ 的有限对偶基 $(v_i,\lambda_i)$，并分别延拓 $\lambda_i$ 为 $\widetilde\lambda_i$。于是 $v\mapsto\sum_i\widetilde\lambda_i(v)v_i$ 左逆于 $P_n\hookrightarrow P_{n-1}$。分裂后可缩短分解，与 $n$ 的定义矛盾。

若 $n=0$ 且 $M\ne0$，有限对偶基至少有一个非零泛函，故 $\operatorname{Hom}_A(M,A)\ne0$。若采用 $\operatorname{dp}(0)=0$ 的约定，题中须排除 $M=0$。

---
