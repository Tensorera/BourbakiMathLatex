## 题面

**第 12 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $k'$ 是 $k$ 的有限扩域，$\mathfrak{a}'$ 是半单 $k'$-李代数，且 $\mathfrak{a}$ 是其底层 $k$-李代数。证明 $\mathfrak{a}$ 的抛物（分别为 Borel）子代数与 $\mathfrak{a}'$ 的相同。（将标量扩张到 $k$ 的代数闭包，并利用习题 11。）

## 解答

特征零下 $k'/k$ 可分，在代数闭包 $\bar k$ 上有
$$
\bar k\otimes_k k'\simeq\prod_{\sigma:k'\hookrightarrow\bar k}\bar k,\qquad
\mathfrak a_{\bar k}\simeq\prod_\sigma(\bar k\otimes_{k',\sigma}\mathfrak a').
$$
若 $\mathfrak q\subset\mathfrak a$ 为 $k$ 抛物（或 Borel），其扩域由上一题分成这些因子的相应子代数之积。因此被 $k'$ 的纯量乘法保持（在右边各因子为纯量 $\sigma(a)$），由忠实扩域性知 $\mathfrak q$ 本来就是 $k'$-子空间。各扩域分量正是按不同嵌入对这个 $k'$-子代数扩域，因而它在 $\mathfrak a'$ 中具有相应性质。反向一个 $k'$ 抛物（或 Borel）按所有嵌入扩域均如此，积由上一题给 $k$ 侧所需性质。

---
