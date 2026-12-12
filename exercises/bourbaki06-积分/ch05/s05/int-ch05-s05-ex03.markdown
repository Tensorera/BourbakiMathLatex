## 题面

设 X 为局部紧空间，$\Lambda : t \mapsto \lambda_t$ 与 $\Lambda': t \mapsto \lambda_t'$ 为两个 $\mu$ -适宜映射，把 T 映入 $\mathcal{M}_+(X)$，并令 $\nu = \int \lambda_t d\mu(t)$，$\nu' = \int \lambda_t' d\mu(t)$。证明：若关于 $\mu$ 局部几乎处处 $\lambda_t'$ 是以 $\lambda_t$ 为基的测度，则 $\nu'$ 是以 $\nu$ 为基的测度。（考察 X 的一个 $\nu$ -可忽略紧子集 K。它在局部几乎处处是 $\lambda_t$ -可忽略的，从而在局部几乎处处是 $\lambda_t'$ -可忽略的。应用 §3 的命题 5。）

## 解答

任取 \(\nu\)-零测紧集 \(K\subset X\)。由 §3 命题 3 的推论，\(K\) 对局部 \(\mu\)-几乎所有 \(\lambda_t\) 为零测。对同时满足题设绝对连续条件的参数，零测紧集定理又给出 \(\lambda'_t(K)=0\)。因 \(1_K\) 是 \(\nu'\)-可测且适度的非负函数，§3 命题 5(a) 适用于核 \(\Lambda'\)，得到
\[
 \nu'(K)=\int^\bullet\lambda'_t(K)\,d\mu(t)=0.
\]
所以每个 \(\nu\)-零测紧集也是 \(\nu'\)-零测，由 Lebesgue–Nikodym 定理，\(\nu'\) 以 \(\nu\) 为基。

---
