## 题面

设 K 是一个交换域，L 是 K 的一个次数 > 1 的有限根式扩张。设 V 是 L 上的一个无限维向量空间，A 是 $\operatorname{End}_{\mathrm{L}}(\mathrm{V})$ 的由有限秩自同态与恒等映射生成的 K-子代数。证明 L-代数 $\mathrm{A}_{(\mathrm{L})}$ 具有非零根，尽管其中心等于 L（利用习题 7）。

## 解答

记 $F$ 为 $V$ 的有限秩 $L$ 线性算子理想。则 $A=K\cdot1+F$，且 $F\cap L\cdot1=0$，因为 $V$ 维数无限。任何与全部有限秩算子交换的 $L$ 线性算子都是 $L$ 的标量乘法：它与每条直线上的投影交换，故保持每条直线；再比较独立向量及其和可知各线上标量相同。因此 $Z(A)=K$。

若 $x=\sum_i a_i\otimes\lambda_i$ 在 $A\otimes_K L$ 的中心，可取 $\lambda_i$ 在 $K$ 上线性无关。对任意 $a\in A$，与 $a\otimes1$ 的交换子为零，故每个 $[a_i,a]=0$。所以 $a_i\in K$，即 $Z(A\otimes_K L)=L$。

根式扩张在这里指纯不可分扩张。取 $u\in L\setminus K$ 及 $p^r$ 使 $u^{p^r}\in K$。则 $c=u\otimes1-1\otimes u$ 是交换环 $L\otimes_K L$ 中的非零幂零元。在 $A\otimes_K L$ 中有双边理想 $F\otimes_K L=F\otimes_L(L\otimes_K L)$。子空间 $F\otimes_L c(L\otimes_K L)$ 是其中一个非零幂零双边理想，且也在外部标量 $1\otimes L$ 下稳定，故为整个 $A\otimes_K L$ 的双边理想。非零性来自在域 $L$ 上张量积的忠实性，而其 $(p^r)$ 次幂由 $c^{p^r}=0$ 消灭。因而它包含于 Jacobson 根，根非零。

---
