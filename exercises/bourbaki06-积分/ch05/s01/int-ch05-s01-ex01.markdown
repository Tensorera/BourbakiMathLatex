## 题面

证明：若 $f$ 和 $g$ 是两个数值函数 $\geqslant 0$ ，则

$$
\mu^ {\bullet} (\sup (f, g)) + \mu^ {\bullet} (\inf (f, g)) \leqslant \mu^ {\bullet} (f) + \mu^ {\bullet} (g)
$$

（参见 Ch. IV, §1, 习题 1）。

## 解答

对同一个紧集 \(K\) 先证明上积分不等式。取非负下半连续主函数 \(u\ge f\varphi_K\)、\(v\ge g\varphi_K\)。两者的最大值、最小值仍下半连续，分别支配 \(\sup(f,g)\varphi_K,\inf(f,g)\varphi_K\)。因 \(\sup(u,v)+\inf(u,v)=u+v\)，下半连续非负函数的积分相加性给出
\[
 \mu^*(\sup(f,g)\varphi_K)+\mu^*(\inf(f,g)\varphi_K)\le\mu(u)+\mu(v).
\]
对两主函数取下确界，右侧至多为 \(\mu^*(f\varphi_K)+\mu^*(g\varphi_K)\le\mu^\bullet(f)+\mu^\bullet(g)\)。最后由紧集按包含有向，可对左边两项同时取上确界：任取两个紧集，取其并就同时支配对应的两项。于是得到题述不等式。

---
