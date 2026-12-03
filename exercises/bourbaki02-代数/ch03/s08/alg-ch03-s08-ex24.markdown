## 题面

设 $X_{i}$ ( $1 \leqslant i \leqslant m$ ) 是交换环 A 上具有相同阶 $n$ 的方阵。证明若 $m$ 是偶数，则（习题 23）

$$
\operatorname{Tr} \left[ X _ {1} X _ {2} \dots X _ {m} \right] = 0
$$

且若 $m$ 是奇数，则

$$
\operatorname{Tr} \left[ X _ {1} X _ {2} \dots X _ {m} \right] = m. \operatorname{Tr} \left(X _ {m} \left[ X _ {1} X _ {2} \dots X _ {m - 1} \right]\right).
$$

（若 $\lambda$ 是循环置换 $(1,2,\ldots,m)$ ，C 是 $\mathfrak{S}_m$ 的由 $\lambda$ 生成的循环子群，而 H 是 $\mathfrak{S}_m$ 的由保持 $m$ 不变的置换组成的子群，注意 $\mathfrak{S}_m$ 中的每个置换都可以唯一地写成 $\sigma\tau$ ，其中 $\sigma\in\mathrm{H}$ 且 $\tau\in\mathrm{C}$ ；然后利用矩阵乘积的迹在因子的循环置换下不变这一事实。）

## 解答

在置换的单行写法中，将字母串按位置作循环轮换。长度为 $m$ 的每个轨道有 $m$ 个置换，乘积的迹在轨道内相同，而一次轮换的符号因子为 $(-1)^{m-1}$。$m$ 偶数时轨道可把相邻的奇偶次轮换配对，贡献为零。$m$ 奇数时轨道内符号相同，且有唯一一个代表把指标 $m$ 放在首位。以这些代表求和，剩余 $m-1$ 个指标任意置换，而把 $m$ 从末位移到首位的符号为 $+1$。故总和是题给以 $X_m$ 为首因子之式的 $m$ 倍。

---
