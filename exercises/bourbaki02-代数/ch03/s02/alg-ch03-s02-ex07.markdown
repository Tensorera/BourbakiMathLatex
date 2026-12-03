## 题面

设 K 是一个交换域，其中 $2 \neq 0$ 且E为K上的代数，其基由四个元素1、i、j、k组成（1为单位元），乘法表如下：

$$
i ^ {2} = j ^ {2} = k ^ {2} = 1, \quad i j = j i = k, \quad j k = k j = i, \quad k i = i k = j.
$$

证明 E 同构于四个与 K 同构的域的乘积（考虑由元素 $(1 + \varepsilon i)(1 + \varepsilon'j)$ （其中 $\varepsilon$ 和 $\varepsilon'$ 等于 1 或 -1）组成的 E 的基）。

代数 E 是（域 K 上的）两个 2 阶循环群的乘积群的代数。将此推广到 n 个 2 阶循环群的乘积群的代数（参见 § 4，第 1 号，例 2）。

## 解答

对每组 $\varepsilon,\varepsilon'\in\{1,-1\}$，令 $p_{\varepsilon,\varepsilon'}=(1+\varepsilon i)(1+\varepsilon'j)/4$。由 $i,j$ 交换且平方为 $1$，这四个元素都是非零幂等元，任意两个不同的乘积为零，并且它们的和为 $1$。它们线性无关，因为线性关系乘任一个幂等元即可得到对应系数为零。由于 $\dim_K E=4$，它们组成一组基，在此基上乘法为坐标相乘，故 $E\simeq K^4$。

一般地，令 $g_1,\ldots,g_n$ 为 $C_2^n$ 的标准生成元。对 $\varepsilon\in\{1,-1\}^n$，令 $p_\varepsilon=\prod_{r=1}^n(1+\varepsilon_r g_r)/2$。它们也两两正交，和为单位，每个 $p_\varepsilon$ 的单位元系数是 $2^{-n}$，故非零。与前面相同，它们是 $2^n$ 个线性无关的元素，组成群代数的一组基，给出 $K[C_2^n]\simeq K^{2^n}$。

---
