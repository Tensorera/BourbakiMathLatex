## 题面

**第 14 题**

第 5 节的约定除非另有说明均有效。

设 V 为 K 上有限维向量空间，z 为 V 的自同态。我们采用第 3 节练习 3 的记号 $z_{q}^{p}$。V 的自同态 $z'$ 若对一切 p 和 q 使得 $z_{q}^{p}$ 的每个零点都是 $z_{q}^{\prime p}$ 的零点，则称为 z 的一个复本。证明若 $\operatorname{Tr}(zz') = 0$ 对每个复本 $z'$（$z$ 的复本）成立，则 z 幂零。（利用引理 3 的证明。在该证明的记号下，特别证明 t 是 z 的复本。）

## 解答

对给定 $p,q$，复本条件是线性约束：$z'_q{}^p$ 在固定子空间 $\ker z_q^p$ 上为零。$\operatorname{End}_K(V)$ 有限维，所以这些子空间条件的任意交已由有限子族确定。扩域与这些线性核和交交换（每个有限张量幂也与扩域交换），故扩到代数闭包后得到的复本空间正是原复本空间的标量扩张。迹假设是线性的，也随之扩张。于是可假设 $K$ 代数闭。

写 $z=s+n$ 为 Jordan 分解，取 $s$ 的本征基，设本征值为 $\lambda_i$。令 $W\subseteq K$ 为各 $\lambda_i$ 的 $\mathbb Q$-张成，对任意 $\mathbb Q$-线性形式 $f:W\to\mathbb Q$，令 $t$ 在该本征基的第 $i$ 个向量上取本征值 $f(\lambda_i)$。由 §3 第 3 题，$\ker z_q^p\subseteq\ker s_q^p$。后者由权和 $\lambda_{i_1}+\cdots+\lambda_{i_p}-\lambda_{j_1}-\cdots-\lambda_{j_q}=0$ 的张量基向量张成。对此权和施 $f$ 仍为零，所以 $t_q^p$ 消去该核。这证明 $t$ 是复本。

因 $n$ 保持 $s$ 的各本征空间且在其上幂零，$\operatorname{Tr}(nt)=0$。因此
$$
0=\operatorname{Tr}(zt)=\sum_i\lambda_i f(\lambda_i).
$$
对这等式施 $f$，得 $\sum_i f(\lambda_i)^2=0$ 于 $\mathbb Q$，所以所有 $f(\lambda_i)=0$。有理线性形式在有限维 $W$ 上分离向量，迫使所有 $\lambda_i=0$，故 $z$ 幂零。

---
