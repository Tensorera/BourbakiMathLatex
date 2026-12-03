## 题面

设 E 和 F 是希尔伯特空间，u 是从 E 到 F 的一个连续线性映射。证明 u 是弗雷德霍姆映射，当且仅当 u 的像是闭的且 u 和 $u^{*}$ 的核是有限维的。

## 解答

对连续线性映射 $u:E\to F$，总有 $(\operatorname{im}u)^\perp=\ker u^*$。若像闭，则 $F=\operatorname{im}u\oplus\ker u^*$，所以余核维数就是 $\dim\ker u^*$。又 $\ker u$ 闭，$E=\ker u\oplus(\ker u)^\perp$，且 $u|_{(\ker u)^\perp}:(\ker u)^\perp\to\operatorname{im}u$ 是 Banach 空间的连续线性双射，故逆连续。因而闭像和两个有限维核给出 Fredholm 分解。反向，Fredholm 映射的像闭、核与余核有限维，再用上述正交分解即得所需条件。

---
