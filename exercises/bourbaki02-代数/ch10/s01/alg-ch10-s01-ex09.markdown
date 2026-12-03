## 题面

设 P 是一个 A-模。证明以下条件是等价的：

α) 为使右 A-模的序列 $M' \xrightarrow{u} M \xrightarrow{v} M''$ 正合，必要且充分条件是序列

$$
\mathbf {M} ^ {\prime} \otimes_ {\mathbf {A}} \mathbf {P} \xrightarrow {u \otimes 1} \mathbf {M} \otimes_ {\mathbf {A}} \mathbf {P} \xrightarrow {v \otimes 1} \mathbf {M} ^ {\prime \prime} \otimes_ {\mathbf {A}} \mathbf {P}
$$

是正合的。

$\beta)$ P 是平坦的，并且对于每一个非零右 A-模 M，有 M $\otimes_{A} P \neq (0)$ .

γ) P 是平坦的，且对所有右 A 模 M、N，典范同态

$$
\operatorname{Hom} _ {\mathbf {A}} (\mathbf {M}, \mathbf {N}) \rightarrow \operatorname{Hom} _ {\mathbf {Z}} (\mathbf {M} \otimes_ {\mathbf {A}} \mathbf {P}, \mathbf {N} \otimes_ {\mathbf {A}} \mathbf {P})
$$

是单射。

δ) P 是平坦的，并且对于 A 的每一个极大右理想 m，都有 mP ≠ P。

此时称 P 为忠实平坦 A-模。

## 解答

α) 中“保持”给平坦性，“反映”应用于 $0\to M\to0$ 给非零模张量后非零。反过来，在 β) 下，张量若使一列正合，则复合经张量为零。因为平坦保持同态的像，且张量不杀非零模，原复合即为零；再把商 $\ker v/\operatorname{Im}u$ 张量，得零，故原列正合。这给 α)↔β)。

同样，若一个同态的张量为零，平坦使其像张量后为零，再由 β) 得原像模为零，故 γ)。反过来 γ) 用于非零模的恒等同态即给 β)。

β) 应用于简单右模 $A/\mathfrak m$ 即给 $\operatorname{coker}(\mathfrak m\otimes P\to P)=P/\mathfrak mP\ne0$，即 δ)。反过来，非零右模含非零循环子模 $A/I$，它满射到某 $A/\mathfrak m$。用张量右正合和平坦分别沿满射与嵌入传递非零性，得 β)。

---
