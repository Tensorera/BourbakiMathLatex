## 题面

设空间 T、T′、X 和测度 $\mu, \mu', \nu$ 的意义与习题 3 中相同，考虑乘积空间 Y = T × X = T × (T × T′)，以及 Y 上的乘积测度 $\varpi = \mu \otimes \nu$ 。若对 $t \in \mathrm{T}$ 置 $\rho_t = \varepsilon_t \otimes \nu$ ，则有 $\varpi = \int \rho_t d\mu(t)$ 。设 H 是 T 的一个对 $\mu$ 不可测的子集（Ch. IV, §4, 习题 8），并设 A 是由点 $(t_1, t_2, t_3)$ ——满足条件 $t_1 = t_3$ 、$t_2 \in \mathrm{H}$ ——组成的 Y 的子集。证明特征函数 $\varphi_A$ 对 $\varpi$ 是局部可忽略的，但 $\varphi_A$ 不是 $\rho_t$ -可测的（对任何 $t \in \mathrm{T}$ 的值）。

## 解答

将 \(Y\) 按离散第三坐标分成通常方形 \(T\times T\times\{s\}\) 的拓扑和，\(\varpi\) 在每份上为二维 Lebesgue 积测度。任一紧集只交有限份。第 \(s\) 份内 \(A\) 被包含于 \(\{s\}\times T\times\{s\}\)，其测度为零。因此 \(A\) 与每个紧集的交都零测，即 \(\varphi_A\) 局部 \(\varpi\)-可忽略。

但对固定 \(t\)，闭线段 \(L_t=\{t\}\times T\times\{t\}\) 上 \(\rho_t\) 的限制是中间坐标的 Lebesgue 测度。若 \(\varphi_A\) 对 \(\rho_t\) 可测，则它在此紧线段上的限制也对该限制测度可测。然而经 \(s\mapsto(t,s,t)\) 识别，该限制正是不可测集 \(H\) 的示性函数，矛盾。故对每个 \(t\) 都不可测。

---
