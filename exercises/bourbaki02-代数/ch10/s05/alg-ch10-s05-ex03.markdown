## 题面

设 M 是一个 A-模，n 为整数且 n ≥ 1。证明以下条件等价：

α) M 具有有限 n-表示（X，第 180 页，习题 6）。

β) 对于每个滤过归纳系统 $(\mathrm{N}_{\alpha})_{\alpha\in I}$ ，典范同态

$$
\varinjlim \operatorname{Ext} _ {\mathbf {A}} ^ {i} (\mathbf {M}, \mathbf {N} _ {\alpha}) \rightarrow \operatorname{Ext} _ {\mathbf {A}} ^ {i} (\mathbf {M}, \varinjlim \mathbf {N} _ {\alpha})
$$

对 i &lt; n 是双射的。

γ) 对于右 A-模的每一个族 $(\mathbf{P}_{\beta})_{\beta \in J}$ ，典范同态

$$
\operatorname{Tor} _ {i} ^ {\mathbf {A}} \left(\prod_ {\beta \in J} \mathrm{P} _ {\beta}, \mathrm{M}\right)\rightarrow \prod_ {\beta \in J} \operatorname{Tor} _ {i} ^ {\mathbf {A}} \left(\mathrm{P} _ {\beta}, \mathrm{M}\right) \quad \text { is   bijective   for } \quad i <   n.
$$

δ) 对于每个集合 I，典范同态 $A_{d}^{I} \otimes_{A} M \to M^{I}$ 是双射的，并且我们有

$$
\operatorname{Tor} _ {i} ^ {\mathbf {A}} \left(\mathrm{A} _ {d} ^ {\mathrm{I}}, \mathrm{M}\right) = 0 \quad \text { for } \quad 0 <   i <   n.
$$

（对 n 作归纳论证，利用第 170 页练习 18。）

## 解答

若有直到次数 $n$ 都有限生成自由的分解，可继续成一个自由分解。用它计算 $i<n$ 的 Ext 和 Tor，只用次数不超过 $n$ 的项。有限自由模的 Hom 与滤过直极限交换，张量与积交换；滤过直极限及乘积都正合。因此 $\alpha$ 推出 $\beta$ 和 $\gamma$。取所有 $P_\beta=A_A$ 得 $\gamma\Rightarrow\delta$。

**从 $\beta$ 出发。** 当 $n=1$，$\operatorname{Hom}_A(M,-)$ 与滤过直极限交换正是有限表示判据。设 $n>1$，取有限自由满射 $F\to M$，记其核为 $K$。对任意 $N$，
$$
0\to\operatorname{Hom}(M,N)\to\operatorname{Hom}(F,N)
\to\operatorname{Hom}(K,N)\to\operatorname{Ext}^1(M,N)\to0.
$$
对此列使用比较图，$\beta$ 及 $F$ 有限自由给出 $\operatorname{Hom}(K,-)$ 的比较同构。又对 $i\ge1$，$\operatorname{Ext}^i(K,-)\simeq\operatorname{Ext}^{i+1}(M,-)$。故 $K$ 满足 $n-1$ 的条件，由归纳有有限 $(n-1)$-表示，拼接 $F\to M$ 即得所求。

**从 $\delta$ 出发。** $A^I\otimes M\to M^I$ 的满射性（取 $I$ 为 $M$ 的元素集）意味着这些元素都在同一有限个元素所生成的子模中，故 $M$ 有限生成。取上面的 $F,K$。比较 $A^I\otimes K\to A^I\otimes F\to A^I\otimes M\to0$ 与积后的 $0\to K^I\to F^I\to M^I\to0$，中、右竖箭头是同构，因此 $A^I\otimes K\to K^I$ 满射。同一论证给出 $K$ 有限生成，证明 $n=1$ 的情形。若 $n>1$，$\operatorname{Tor}_1^A(A^I,M)=0$ 还使左箭头成为同构；对 $i\ge1$，
$$
\operatorname{Tor}_i^A(A^I,K)\simeq\operatorname{Tor}_{i+1}^A(A^I,M).
$$
故 $\delta$ 对 $K,n-1$ 成立，归纳完成证明。

---
