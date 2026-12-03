## 题面

设 $\mathrm{A}$ 是一个环，其中双边理想的每个递增序列 $(\mathfrak{a}_n)_{n\in \mathbf{N}}$ 都是平稳的（例如，左或右诺特环）。证明环 $\mathrm{A}$ 的每个满射自同态都是双射。

## 解答

设 $f:A\to A$ 满射。理想链 $\ker f\subseteq\ker f^2\subseteq\cdots$ 平稳，取 $r$ 使 $\ker f^r=\ker f^{r+1}$。若 $x\in\ker f$，由满射取 $y$ 使 $f^r(y)=x$。于是 $f^{r+1}(y)=0$，故 $y\in\ker f^r$，即 $x=0$。所以 $f$ 双射。

---
