## 题面

¶ 设 X 是紧空间，A 是赋范 C-代数 C(X; C)。对 A 的每个闭理想 a，证明关系 $f \in a$ 蕴含 $\overline{f} \in a$ （注意 $\overline{f}$ 是形如 $g f$ 的函数的一致极限）。把习题 13 的结果推广到代数 A。

## 解答

若 \(f\in\mathfrak a\)，令 \(g_\epsilon=\overline f^{\,2}/(|f|^2+\epsilon)\)。则 \(g_\epsilon f\in\mathfrak a\)，且
\[
 |\overline f-g_\epsilon f|
 =\frac{\epsilon|f|}{|f|^2+\epsilon}\le\sqrt\epsilon/2.
\]
令 \(\epsilon\to0\)，由闭性得 \(\overline f\in\mathfrak a\)。

第 13 题的结论都适用于 \(C(X;\mathbf C)\)。其中关于公共零集、反序、并交和积的等式，按第 13(a) 题一样逐点评价，使用复数域无零因子以及同样的有限和约定。说明闭包等式时，若 \(f\) 在 \(V(\mathfrak a)\) 为零，取有限个 \(g_i\in\mathfrak a\) 使 \(h=\sum_i|g_i|^2\in\mathfrak a\) 在紧集 \(\{|f|\ge\epsilon\}\) 上有正下界，\(fh/(h+t)\) 的同一估计便使它们一致逼近 \(f\)。反向由点评价连续。实值分离函数也属于复函数代数，故 \(V(\Im(Y))=\overline Y\)。真理想若无公共零，则有限个元素的模方之和为单位，矛盾，因而极大理想恰为点评价核，商为 \(\mathbf C\)。闭理想是这些极大理想的交，所有极大理想的交为零。复数幂等元只有 \(0,1\)，所以幂等函数仍对应开闭集。若一个点的点评价核由 \(f\) 生成，则 \(\sqrt{|f|}\) 属该核，对 \(y\ne x\) 作除法得到乘数的模为 \(|f(y)|^{-1/2}\)，同第 13 题迫使 \(x\) 孤立。反之用补集示性函数作生成元。

---
