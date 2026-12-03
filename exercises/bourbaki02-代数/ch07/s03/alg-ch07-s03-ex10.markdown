## 题面

设 M 为 p 进整数环 $Z_{p}$ 的一个非零 Z-子模，且是 Z-模 $Z_{p}$ （VII，第 55 页，习题 7）的纯 Z-子模。证明 $M + pZ_{p} = Z_{p}$ ；由此推出 M 是不可分解的（注意 $Z_{p}/pZ_{p}$ 同构于 Z/pZ）。给出 $Z_{p}$ 的一个可分解 Z-子模的例子（观察到 $Z_{p}$ 具有连续统的基数）。

## 解答

若 $M\subset p\mathbf Z_p$，由纯性 $M=pM$，于是 $M\subset\bigcap_np^n\mathbf Z_p=0$，矛盾。故 $M$ 模 $p$ 有非零像，自动映满 $\mathbf F_p$；其核是 $pM$，所以 $\dim_{\mathbf F_p} M/pM=1$。如果 $M$ 有两个非零直因子，则各直因子在 $M$ 中纯，纯性传递到 $\mathbf Z_p$；它们各贡献至少一维，矛盾。最后取 $a\in\mathbf Z_p\setminus\mathbf Q$（$\mathbf Z_p$ 不可数），则 $\mathbf Z+\mathbf Z a$ 是秩二自由子模，因而可分解。

---
