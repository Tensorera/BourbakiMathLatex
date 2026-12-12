## 题面

8. 设 G 为局部紧群，A 为 G 的稠密子集，$\alpha$ 为 G 上的左 Haar 测度，H 为 G 的一个 $\alpha$-可测子集，具有如下性质：对每个 $s \in A$，$sH \cap (\mathbb{C}H)$ 和 $H \cap (\mathbb{C}sH)$ 都是局部 $\alpha$-零测的。证明 H 或者是局部 $\alpha$-零测的，或者其补集是局部 $\alpha$-零测的。（证明 $\varphi_{H} \cdot \alpha$ 是左不变的。）

## 解答

令 $\eta=1_H\cdot\alpha$，这是正 Radon 测度。左 Haar 测度搬运不变，故 $\gamma(s)\eta=1_{sH}\cdot\alpha$。按假设对 $s\in A$ 此式等于 $\eta$。对任意 $f\in C_c(G)$，$s\mapsto\int f(sx)\,d\eta(x)$ 连续：$s$ 在任一相对紧邻域内时，$f(sx)$ 的支集落在同一紧集内，其对 $s$ 的变化在这紧集上一致连续。故由 $A$ 稠密，$\gamma(s)\eta=\eta$ 对所有 $s$ 成立。

若 $\eta=0$，则 $H$ 局部 $\alpha$-零测。否则由 Haar 唯一性 $\eta=c\alpha$，$c>0$。密度唯一性给出 $1_H=c$ 局部几乎处处，又 $1_H$ 只取 $0,1$，而 $\alpha$ 在非空开集上非零，故 $c=1$。于是 $G\setminus H$ 局部 $\alpha$-零测。

---
