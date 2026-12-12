## 题面

**第 21 题**

设 S 是交换环，R 是交换 S-代数，B 是 S-代数（交换或非交换）， $\mathrm{B}_{(\mathrm{R})}$ 是由 B 经纯量扩张得到的 R-代数。假设 R 是平坦 S-模且 B 是有限生成 S-模。若 Z 是 B 的中心，证明从 $Z_{(R)} = Z \otimes_{S} R$ 到 $\mathrm{B}_{(\mathrm{R})}$ 的典范同态是 $Z_{(R)}$ 到 $\mathrm{B}_{(\mathrm{R})}$ 的中心上的同构。（利用正合序列

$$
0 \longrightarrow \mathrm{Z} \longrightarrow \mathrm{B} \stackrel {\theta} {\longrightarrow} \operatorname{Hom} _ {\mathrm{s}} (\mathrm{B}, \mathrm{B})
$$

其中 $\theta (x)(y) = xy - yx$ ，以及第 10 目的命题 11。）

## 解答

取 $B$ 的有限个 $S$-模生成元 $b_1,\ldots,b_n$。$Z$ 是 $S$-线性映射 $B\to B^n$、$z\mapsto(zb_i-b_i z)_i$ 的核，因为只须与这组生成元交换。与平坦模 $R$ 张量保核，得到 $Z\otimes_S R$ 同构到同一组交换子映射在 $B_{(R)}$ 中的核。$b_i\otimes1$ 生成 $B_{(R)}$ 为 $R$ 模，而 $R$ 的作用中央，故这个核恰为 $B_{(R)}$ 的中心。

---
