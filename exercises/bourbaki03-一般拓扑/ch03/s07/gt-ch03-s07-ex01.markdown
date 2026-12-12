## 题面

a) 试证：环 $\mathbf{Z}_p$ （ $p$ 进整数组成的环[§ 6 习题 23 a)]）同构于离散环序列 $\mathbf{Z}/(p^n)$ 的逆极限，其中 $f_{nm}: \mathbf{Z}/(p^m) \to \mathbf{Z}/(p^n)$ （ $n \leqslant m$ ）是把 $\mathbf{Z}/(p^n)$ 看作 $\mathbf{Z}/(p^m)$ 的商环时的典范同态。

b) 对每个整数 $n > 0$ ，令 $G_n$ 为有理整数群 $Z$ ，令 $X_n$ 为其商群 $Z/(p^n)$ （ $p$ 素数），$G_n$ 与 $X_n$ 都赋有离散拓扑；把 $(G_n)$ 看作逆系统，$G_m \to G_n$ 为恒等映射；并把 $(X_n)$ 看作逆系统，$f_{nm}: X_m \to X_n$ 为典范同态（对 $n \leqslant m$ ，见 a)）。则 $X_n$ 的每点关于 $G_n$ 的轨道是紧的，但点 $x = (x_n)$ （ $X = \varprojlim X_n$ 的）关于 $G = \varprojlim G_n$ 的轨道不是紧的，并且不同构于诸 $x_n$ 的轨道的逆极限；此外，典范映射 $X/G \to \varprojlim X_n/G_n$ 不是单射的。c) 对每个 $n > 0$ ，令 $G_n$ 为子群 $p^n Z$ （ $Z$ 的，$p$ 素数），令 $X_n$ 为群 $Z$ ，其中 $G_n$ 与 $X_n$ 赋有离散拓扑，且 $G_n$ 以平移作用在 $X_n$ 上。把 $(G_n)$ 与 $(X_n)$ 看作逆系统，$X_m \to X_n$ 为恒等映射，$G_m \to G_n$ 为典范单射（ $n \leqslant m$ ）。则 $X_n$ 的每点的稳定子群（关于 $G_n$ 的）是紧的，$X = \varprojlim X_n$ 的每点关于 $G = \varprojlim G_n$ 的轨道是紧的，但典范映射 $X/G = \varprojlim X_n/G_n$ 不是满射的。

c) 利用 b) 与 c)，构造一个例子：带算子空间 $(\mathbf{X}_{\alpha})$ 关于群 $(\mathbf{G}_{\alpha})$ 的逆系统，使得若 $X = \varprojlim X_{\alpha}$ 且 $G = \varprojlim G_{\alpha}$ ，则典范映射 $X/G \to \varprojlim X_{\alpha}/G_{\alpha}$ 既不是单射也不是满射。

## 解答

**(a)** 取约化映射 \(\mathbf Z_p\to\prod_{n\ge1}\mathbf Z/p^n\mathbf Z\)。各坐标相容，且核为 \(\bigcap_n p^n\mathbf Z_p=0\)。对于任意相容剩余类，其在 \(\mathbf Z_p\) 中的原像是递减的非空闭陪集，由紧性有公共点，故该映射满至逆极限。它是紧空间到豪斯多夫空间的连续双射，从而是拓扑环同构。

**(b)** 每一级 \(\mathbf Z\) 按约化平移传递作用于有限 \(X_n\)，轨道就是 \(X_n\)，故轨道逆极限为 \(\mathbf Z_p\)。另一方面，恒等连接映射使 \(G=\mathbf Z_{\mathrm{disc}}\)，它在 \(\mathbf Z_p\) 中的轨道是 \(x+\mathbf Z\)，稠密且真，故不紧，也不同胚于紧的轨道逆极限。这里真性可由 \(\mathbf Z_p\) 的每个 \(p\) 进数字序列给出不同整数看出，\(\mathbf Z_p\) 不可数。各级商 \(X_n/G_n\) 是单点，\(X/G\) 则有多个点，故典范映射不单射。

**(c)** （题面并入 (b) 末尾。）平移作用的稳定子群为 \(\{0\}\)。此时 \(X=\mathbf Z_{\mathrm{disc}}\)，而 \(G=\bigcap_n p^n\mathbf Z=\{0\}\)，故极限作用的轨道也是单点。各级商是 \(\mathbf Z/p^n\mathbf Z\)，典范映射是 \(\mathbf Z\hookrightarrow\mathbf Z_p\)，并不满。

**(d)** （题面末字母重复。）逐层取 (b) 与 (c) 的群和空间的直积，作逐坐标作用及连接映射。极限以及逐层轨道空间都分别为相应直积。典范映射是
\[
 (\mathbf Z_p/\mathbf Z)\times\mathbf Z\longrightarrow \{*\}\times\mathbf Z_p,\qquad
 ([x],z)\longmapsto(*,z).
\]
第一因子有多点，第二坐标像为真子集，故该映射既不单射也不满。

---
