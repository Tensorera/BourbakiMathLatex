## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

证明 $Z(\lambda)$ 可以定义为§4习题1中的表示 $\rho_{\lambda}$ 的一个商。

## 解答

$\rho_\lambda$ 的空字向量 $v$ 满足 $X_\alpha v=0$ 和 $Hv=\lambda(H)v$。把字 $(\alpha_1,\dots,\alpha_n)$ 送到 $X_{-\alpha_1}\cdots X_{-\alpha_n}z_\lambda$，其中 $z_\lambda$ 是 $Z(\lambda)$ 的标准生成元。负生成元的左乘、嘉当元的权公式以及 $[X_\alpha,X_{-\beta}]=-\delta_{\alpha\beta}H_\alpha$ 都与 §4 的字递推吻合，故这是 $\mathfrak a$-模同态。负根代数由负单根向量生成，PBW 说明这些像张成 $Z(\lambda)$，故为满射；在商上作用降到 $\mathfrak g$。

---
