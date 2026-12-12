## 题面

设 G 为局部紧群，$\mu$ 为 G 上的左 Haar 测度，A 为 G 的一个可积子集，且 $\mu(A) > 0$。证明集合 H(A) 由满足 $s \in G$ 且 $\mu(A) = \mu(A \cap sA)$ 的元素组成，是一个紧群。（利用 Exer. 20，注意 H(A) 是 G 的闭子群。为证明其紧性，取 A 的一个紧子集 B，使 $\mu(B) > \mu(A)/2$，并证明 $H(A) \subset BB^{-1}$。）

## 解答

条件 $\mu(A)=\mu(A\cap sA)$ 等价于 $\mu(A\triangle sA)=0$，因为 $\mu(sA)=\mu(A)<\infty$。将该对称差条件在平移下搬运，并用三角不等式，便得 $H(A)$ 是子群。第 20 题 (a) 给出 $s\mapsto\mu(A\cap sA)$ 连续，所以该子群闭。

取紧集 $B\subset A$ 使 $\mu(B)>\mu(A)/2$。若 $s\in H(A)$，则 $sB\subset sA$，而 $sA$ 与 $A$ 只差零测集。故 $B,sB$ 都在 $A$ 内至多差零测集，其测度和严格超过 $\mu(A)$，必相交。于是 $s\in BB^{-1}$。$H(A)$ 是这紧集的闭子集，故紧。

---
