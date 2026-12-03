## 题面

令 $\mathrm{X} = [0,1]$ 赋以勒贝格测度。

**a)** 对序列 $(f_n)_{n\in \mathbf{N}}$（其元素是 X 上的连续函数，且在 $\mathrm{L}_{\mathbf{C}}^2 (\mathrm{X})$ 中标准正交），存在核 $k\in \mathcal{C}(\mathrm{X}\times \mathrm{X})$，使得

**b)** 自同态 $u_{k}$（作用于 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X})$）是正的；

**c)** 对每个 $n \in \mathbf{N}$，函数 $f_n$ 是 $u_k$ 的特征函数，其特征值非零；

**d)** 族 $(f_n)$ 是自同态 $u_k$ 的像的一个基。

**e)** 存在核 $k \in \mathcal{C}(\mathrm{X} \times \mathrm{X})$ 以及特征函数标准正交族 $(f_n)$，这些是自同态 $u_k$（作用于 $\mathrm{L}_{\mathbf{C}}^2(\mathrm{X})$）的有界特征函数，使得序列 $(\|f_n\|_\infty)$ 无界。

## 解答

a)–d) 取 $\lambda_n>0$，使 $\lambda_n\|f_n\|_\infty^2\le2^{-n-1}$。级数 $k(x,y)=\sum_n\lambda_n\overline{f_n(x)}f_n(y)$ 一致收敛并给出连续核。相应算子为 $u_k f=\sum_n\lambda_n\langle f_n,f\rangle f_n$，从内积立即得正性和非零特征值。每个 $f_n$ 在像中，而像包含在这些函数的 $L^2$ 闭张成中，因此它们是像的标准正交全族，也是像闭包的标准正交基。若把像要求为闭希尔伯特空间，则这里应读成像的闭包，因为本例的无穷秩紧算子具有非闭像。

e) 取两两不交、区间长度趋零的开子区间，在各区间内选非零连续帐篷函数，再归一化到 $L^2$ 范数为一。所得正交族的上确界范数至少为其支撑长度的负二分之一次方，故无界。应用前几问得到连续正核。

---
