## 题面

**第 2 题**

设 D 为特征 $\neq2$ 的非交换域，Z 为其中心。假设 D 中每个包含 Z 的交换子域 K 在 Z 上的次数均 $\leqslant2$。

**(a)** 不使用引理 1，证明 。（取 $[\mathbf{D}:\mathbf{Z}] = 4$ 使得 $a\in \mathbf{D} - \mathbf{Z}$，并对所有 $a^2\in \mathbf{Z}$ 令 ；注意 $\sigma (x) = axa^{-1}$ 分解为 Z 上两个向量子空间 $x\in \mathbf{D}$$\mathbf{D}$ 与 $\mathbf{Z}$$\mathrm{D}_{+}$ 的直和，使得 $\mathrm{D}_{-}$ 在 $\sigma (x) = x$ 上成立，而 $\mathrm{D}_{+}$ 在 $\sigma (x) = -x$ 上成立；还注意 $\mathrm{D}_{-}$ 是 $\mathrm{D}_{+}$ 的子域，而 $\mathbf{D}$ 是 $\mathrm{D}_{-}$ 上的 1 维向量空间；最后证明 $\mathrm{D}_{+}$ 不可能不同于 $\mathrm{D}_{+}$。）$\mathbf{Z}(a)$。）

**(b)** 证明  是 Z 上的四元数代数。（借助 (a) 构造 $\mathbf{D}$ 在 Z 上的一组基。）$\mathbf{Z}$$\mathbf{D}$$\mathbf{Z}$ 在 Z 上的一组基。）

## 解答

**(a)** 对任意 $u\notin Z$，交换子域 $Z(u)$ 为二次扩张。减去 $u$ 的二次最小多项式的迹系数的一半，得到 $a\notin Z$ 且 $a^2\in Z^\times$。内自同构 $\sigma(x)=axa^{-1}$ 满足 $\sigma^2=1$，故利用投影 $(1\pm\sigma)/2$ 得 $D=D_+\oplus D_-$。$D_+$ 是 $a$ 的中心化除环。若 $x\in D_+$，因 $a$ 与 $x$ 交换，$Z(a,x)$ 是交换子域，包含次数已为二的 $Z(a)$，必等于 $Z(a)$，故 $D_+=Z(a)$。

由于 $\sigma\ne1$，取 $0\ne b\in D_-$。每个 $y\in D_-$ 满足 $\sigma(yb^{-1})=yb^{-1}$，所以 $D_-=D_+b$，从而 $[D:Z]=2+2=4$。

**(b)** $b$ 非中心，其最小多项式给出 $b^2=\lambda+\mu b$，其中 $\lambda,\mu\in Z$。施加 $\sigma$ 得 $b^2=\lambda-\mu b$，故 $\mu=0$，且 $\lambda\ne0$。又 $ab=-ba$。基 $1,a,b,ab$ 与关系 $a^2\in Z^\times,\ b^2\in Z^\times,\ ab=-ba$ 给出 $D$ 为相应的四元数代数。

---
