## 题面

设 G 为紧群，$\pi$ 为 G 在希尔伯特空间 E 中的有限维酉表示。若 $\mathrm{M}_{4}(\pi) \leqslant 5$ ，则表示 $\pi$ 是不可约的。

## 解答

对非零表示 $\pi$，$M_4(\pi)=\dim\operatorname{End}_G(\operatorname{End}E)$。若 $E\simeq\bigoplus_\tau m_\tau E_\tau$ 为不可约分解，则平凡表示在 $\operatorname{End}E$ 中的重数是 $r=\sum_\tau m_\tau^2$。若 $\pi$ 可约且 $r\ge3$，已得 $M_4\ge r^2\ge9$。唯一尚需看的是 $r=2$，即 $E=E_{\tau_1}\oplus E_{\tau_2}$，两个不可约成分不等价。此时 End 除去两个平凡成分外还有两个非零的交叉块 $\operatorname{Hom}(E_{\tau_1},E_{\tau_2})$ 与 $\operatorname{Hom}(E_{\tau_2},E_{\tau_1})$。每块均无平凡成分；它们合计至少贡献二到平方重数和（若有重复成分则贡献更大）。所以 $M_4\ge4+2=6$。这与题设矛盾。若允许零维表示，则它的四阶矩为零而它不称为不可约，故原命题须取 $E\ne0$。

---
