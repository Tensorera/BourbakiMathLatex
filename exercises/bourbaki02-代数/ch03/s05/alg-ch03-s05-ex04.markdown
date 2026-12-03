## 题面

设 M 是有限生成的投射 A-模；对每个双线性映射 $u$ （从 $\mathbf{M} \times \mathbf{M}$ 到 $\mathbf{M}$ 中），用 $\tilde{u}$ 表示张量 $\theta_{\mathbf{M}}^{-1}(u)$ （属于 $\mathsf{T}_{(1,2)}^{(3)}(\mathbf{M})$）。证明：$\mathbf{M}$ 上由 $u$ 定义的代数结构是结合的，当且仅当张量 $c_4^3 (\tilde{u} \otimes \tilde{u})$ 与 $c_2^6 (\tilde{u} \otimes \tilde{u})$ 在从 $\mathsf{T}_{(1,2,3)}^{(4)}(\mathbf{M})$ 到 $\mathsf{T}_{(1,3,4)}^{(2)}(\mathbf{M})$ 上的典范结合同构下互相对应。

## 解答

将 $\tilde u$ 写成 $\sum_i f_i\otimes g_i\otimes a_i$，则 $u(x,y)=\sum_i f_i(x)g_i(y)a_i$。在 $\tilde u\otimes\tilde u$ 中缩并第 3 位的 $a_i$ 与第 4 位的 $f_j$，得到的张量所对应的三线性映射为
$$
(x,y,z)\longmapsto\sum_{i,j}f_i(x)g_i(y)\,f_j(a_i)g_j(z)a_j=u(u(x,y),z).
$$
反过来缩并第 6 位的 $a_j$ 与第 2 位的 $g_i$，再按题意把三个输入和一个输出因子放到同一标准位置，所得映射为
$$
(x,y,z)\longmapsto\sum_{i,j}f_i(x)g_i(a_j)\,f_j(y)g_j(z)a_i=u(x,u(y,z)).
$$
由于有限投射性，三个对偶因子与一个输出因子的张量积典范同构于三线性映射空间。因此两张量对应相等恰当且仅当结合律成立。

---
