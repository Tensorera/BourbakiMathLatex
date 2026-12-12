## 题面

令 $q_{n,k}$ 为从 $[1, k]$ 到 $[1, n]$ 中的、满足以下条件的严格递增映射 $u$ 的个数：对于每个偶数（相应地，奇数） $x$ , $u(x)$ 是偶数（相应地，奇数）。证明 $q_{n,k} = q_{n-1, k-1} + q_{n-2, k}$ 并由此推出

$$
q _ {n, k} = \binom {\left[ \frac {n + k}{2} \right]} {k}.
$$

## 解答

由 $u(i)$ 与 $i$ 同奇偶且 $u$ 严格递增，可唯一写 $u(i)=i+2b_i$，其中 $0\le b_1\le\cdots\le b_k\le\lfloor(n-k)/2\rfloor$。反过来每个这样的 $(b_i)$ 都给出所需的 $u$。再令 $c_i=i+b_i$，则 $(c_i)$ 恰对应向上递增选取 $k$ 个数，最大的允许值为 $k+\lfloor(n-k)/2\rfloor=\lfloor(n+k)/2\rfloor$。于是
\[
q_{n,k}=\binom{\lfloor(n+k)/2\rfloor}{k}.
\]
由 Pascal 恒等式，右边等于
$\binom{\lfloor(n+k)/2\rfloor-1}{k-1}+\binom{\lfloor(n+k)/2\rfloor-1}{k}
=q_{n-1,k-1}+q_{n-2,k}$，其中超出范围的二项式取零。递推用于 $n\ge2,k\ge1$；初值由定义给出，例如 $q_{n,0}=1$。

---
