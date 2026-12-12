## 题面

设 F 是 Hausdorff 局部凸空间，$F'$ 是其对偶，$S'$ 是由这样的子集 $A' \subset F'$ 组成的集：$A'$ 的每个点序列都有对 $\sigma(\mathrm{F}',\mathrm{F})$ 收敛的子序列。试证：对 F 的有界子集 A，下列条件等价：$\alpha$ A 对 $S'$-拓扑是预紧的；$\beta$ 每个对 $\sigma(\mathrm{F}',\mathrm{F})$ 收敛的序列都在 A 上一致收敛。（设 S 是由 F 与 A 的有限子集组成的集；注意 $\beta$ 蕴含每个集 $A' \in S'$ 对 S-拓扑是预紧的，这里要用 GT，II，§4 习题 6。然后应用 TVS，IV，§1 习题 4。）

## 解答

写 $p_B(x)=\sup_{z'\in B}|\langle x,z'\rangle|$。若 $\alpha$ 成立，对弱收敛序列和其极限组成的集合 $B\in S'$，在 $A$ 中取一个有限 $p_B$-网。弱收敛在有限网点上一致，又因 $B$ 含各序列项和极限，网点估计给出在整个 $A$ 上一致收敛。

反之，对每个 $B\in S'$，由 $\beta$，$B$ 的任意点列有子列在 $A$ 上一致收敛，故 $B$ 对半范数 $z'\mapsto\sup_{x\in A}|\langle x,z'\rangle|$ 预紧。这里用的是逐对选出相距固定正值的序列即反证预紧性的判据。取 $B$ 的一个有限 $\varepsilon$-网 $z'_1,\ldots,z'_k$。$A$ 在这有限个测试下的像有界，故可分成有限多片，在每片上各测试振幅至多 $\varepsilon$。对于同片 $x,y\in A$ 和任意 $z'\in B$，选相应的网点，则
$$
|\langle x-y,z'\rangle|\le|\langle x-y,z'_i\rangle|+2\varepsilon\le3\varepsilon .
$$
于是 $A$ 对 $p_B$ 预紧，对有限个这样的半范数用分片的共同细化，得到 $\alpha$。

---
