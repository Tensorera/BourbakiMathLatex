## 题面

**第 5 题**

设 $n$ 为整数 $\geq 1$，用 $\mathbf{Spin}(n, \mathbf{R})$ 表示对应于 $\mathbf{R}^n$ 上通常二次型的既约 Clifford 群（《代数》第 IX 章，§9，节 5）。

**a)** 证明 $\mathbf{Spin}(n,\mathbf{R})$ 是紧李群，且满同态 $\varphi:\mathbf{Spin}(n,\mathbf{R})\to\mathbf{SO}(n,\mathbf{R})$（同上）是解析的，其核为 $\{+1,-1\}$。

**b)** 证明当 $n \geq 2$ 时，$\mathbf{Spin}(n, \mathbf{R})$ 是连通且单连通的（利用习题 2）。群 $\pi_{1}(\mathbf{SO}(n, \mathbf{R}))$ 是 2 阶循环群。

**c)** 设 $Z_{n}$ 是 $\mathbf{Spin}(n,\mathbf{R})$ 的中心。证明当 n 为奇数时 $Z_{n}=\{+1,-1\}$，当 n 为偶数时 $Z_{n}=\{+1,-1,\varepsilon,-\varepsilon\}$，其中 $\varepsilon=e_{1}\ldots e_{n}$ 是 $R^{n}$ 的典则基中诸元素之积；当 r 为偶数（相应地奇数）时，群 $Z_{2r}$ 同构于 $(\mathbf{Z}/2\mathbf{Z})^{2}$（相应地 $Z/4Z$）。

**d)** 证明每个 $B_{n}$ 型（$n \geq 2$）的概单连通紧李群都同构于 $\mathbf{Spin}(2n + 1, \mathbf{R})$ 或 $\mathbf{SO}(2n + 1, \mathbf{R})$。

**e)** 若 r 为奇数（相应地偶数）且 $\geq 2$，则每个 $D_{r}$ 型的概单连通紧李群同构于 $\mathbf{Spin}(2r,\mathbf{R})$、$\mathbf{SO}(2r,\mathbf{R})$ 或 $\mathbf{SO}(2r,\mathbf{R})/\{\pm I_{2r}\}$（相应地同构于上述群之一或 $\mathbf{Spin}(2r,\mathbf{R})/\{1,\varepsilon\}$）。

## 解答

a) 在实 Clifford 代数中，既约自旋群由偶数个单位向量的乘积给出，其标准作用到 \(\mathrm{SO}(n)\)；Clifford 群的核计算给 \(\{\pm1\}\)，而正交变换的反射分解给满射。紧性也可从该分解直接看出：每个目标元素可用至多 \(n\) 个反射表示，且正行列式要求个数偶。每个原像差一个 \(\pm1\)，故自旋群是有限多个单位球面乘积的连续像的并（可另乘一个符号），从而紧。它是 Clifford 单位代数群的闭李子群，到 \(\mathrm{SO}(n)\) 的共轭作用由代数运算给出，故解析。有限核的满射是局部微分同构，给二重覆盖。

b) 题面结论的单连通与 \(\pi_1\) 应从 \(n\ge3\) 起。\(n=2\) 时自旋群由 \(\cos t+e_1e_2\sin t\) 组成，是圆群，二重覆盖 \(\mathrm{SO}(2)\)，而 \(\pi_1\mathrm{SO}(2)=\mathbb Z\)。\(n=3\) 时偶 Clifford 代数为四元数代数，自旋群为单位四元数（单位标量和单元双向量给出的圆覆盖各单位四元数），故为 \(S^3\)。固定一个单位向量的自旋群稳定子是 \(\mathrm{Spin}(n-1)\)：在正交群中的像为 \(\mathrm{SO}(n-1)\)，其全逆像已由子空间的自旋群及共同的核给出。于是有纤维化
\(\mathrm{Spin}(n-1)\to\mathrm{Spin}(n)\to S^{n-1}\)。
对 \(n\ge4\) 用同伦正合列归纳连通且单连通，故二重覆盖给 \(\pi_1(\mathrm{SO}(n))=C_2\)。

c) \(n\ge3\) 时，中心像落在 \(\mathrm{SO}(n)\) 中心，奇维仅 \(I\)，偶维为 \(\{\pm I\}\)。偶维体积元 \(\varepsilon=e_1\cdots e_n\) 反交换于每个向量但交换于偶 Clifford 元，故在自旋群中中心且映于 \(-I\)。这给所列各中心元。若 \(n=2r\)，逐次换序及 \(e_i^2=-1\) 给 \(\varepsilon^2=(-1)^r\)，故得到两种群结构。\(n=1\) 仍为 \(\{\pm1\}\)，但 \(n=2\) 的中心实际是整个圆自旋群。

d) \(B_n\) 的紧单代数为 \(\mathfrak{so}(2n+1)\)。其单连通紧群为 b) 的自旋群，中心按 c) 是二阶。连通群是其中心子群商，只得到自旋群或正交群。

e) 对简单型 \(D_r\)（\(r\ge3\)，题及的 \(D_2=A_1\times A_1\) 无概单群），同理由 \(\mathrm{Spin}(2r)\) 对中心取商。奇 \(r\) 时中心循环四阶，得到原群、除以 \(\{\pm1\}\) 后的 \(\mathrm{SO}(2r)\)、除以全中心后的 \(\mathrm{SO}(2r)/\{\pm I\}\)。偶 \(r\) 时另外两个二阶子群为 \(\{1,\varepsilon\},\{1,-\varepsilon\}\)，被一个反定向正交变换诱导的 Clifford 自同构互换，所以二商同构，得到额外的题列模型。

---
