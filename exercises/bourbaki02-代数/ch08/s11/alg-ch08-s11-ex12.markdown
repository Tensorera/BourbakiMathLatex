## 题面

设 $f: \mathrm{A} \to \mathrm{B}$ 是一个满射环同态，$\mathfrak{a}$ 是其核，且 $i$ 是从 $\mathfrak{a}$ 到 $\mathrm{A}$ 的典范单射。构造一个同态 $\partial: \mathrm{K}_1(\mathrm{B}) \to \mathrm{K}_0(\mathfrak{a})$，使得序列

$$
\mathrm{K} _ {1} (\mathrm{A}) \xrightarrow {f ^ {*}} \mathrm{K} _ {1} (\mathrm{B}) \xrightarrow {\partial} \mathrm{K} _ {0} (\mathfrak {a}) \xrightarrow {i ^ {*}} \mathrm{K} _ {0} (\mathrm{A}) \xrightarrow {f ^ {*}} \mathrm{K} _ {0} (\mathrm{B})
$$

是正合的（按习题 11, c) 的方式论证）。

## 解答

令 $I=\ker f$，并取双环 $D=A\times_B A$，其投影记为 $p_1,p_2$。$p_2$ 有对角截面，核就是嵌入第一坐标的 $I$。单位化 $\widetilde I$ 可写为拉回 $D\times_A\mathbb Z$，其中 $\mathbb Z\to A$ 为标量映射。按第 9 题 (c) 的论证，对此拉回使用第 8 题的分裂结论，得到自然同构
$$
K_0(I)\simeq\ker(p_2^*:K_0(D)\to K_0(A)),
$$
且 $i^*$ 在此同构下对应于 $p_1^*$ 的限制。

对双环图 $A\xrightarrow{f}B\xleftarrow{f}A$，第 11 题的边界同态 $\delta:K_1(B)\to K_0(D)$ 落在 $(p_1^*,p_2^*)$ 的核中，特别落在 $p_2^*$ 的核中。定义 $\partial$ 为 $\delta$ 经上述识别后的同态。第 11 题在 $K_1(B)$ 处给出
$$
\ker\partial=\operatorname{im}\bigl((x,y)\mapsto f^*x-f^*y\bigr)=\operatorname{im}f^* .
$$
在 $K_0(D)$ 处，该题给出 $\operatorname{im}\delta=\ker p_1^*\cap\ker p_2^*$，所以在 $K_0(I)$ 处得到 $\operatorname{im}\partial=\ker i^*$。

最后，若 $z\in K_0(A)$ 且 $f^*z=0$，则 $(z,0)$ 在双环图对应的差映射的核中，由第 8 题来自某个 $x\in K_0(D)$。于是 $p_2^*x=0$，且 $z=p_1^*x$，故 $z\in\operatorname{im}i^*$。反向包含由 $fi=0$。所给序列遂正合。

---
