## 题面

**第 1 题**

设 $\mathbf{G} = \mathbf{SU}(2, \mathbf{C})$，$\sigma$ 是 G 在 $C^{2}$ 上的恒等表示。

**a)** G 的不可约表示是诸表示 $\tau^{n} = S^{n}\sigma$（$n \geq 0$）。

**b)** 设 $e_{1}, e_{2}$ 是 $C^{2}$ 的典则基；证明 $\tau^{n}$ 在基 $(e_{1}^{i}e_{2}^{n-i})_{0\leq i\leq n}$ 下的系数是满足如下条件的函数 $\tau_{ij}^{n}$：对 $g=\begin{pmatrix}\alpha&\beta\\-\bar{\beta}&\bar{\alpha}\end{pmatrix}\in G$，有 $\tau_{ij}^{n}(g)=\frac{(-1)^{i}}{j!}\alpha^{i+j-n}\beta^{j-i}\mathrm{P}_{ij}^{n}(|\alpha|^{2})$，其中 $\mathrm{P}_{ij}^{n}(t)=\frac{d^{j}}{dt^{j}}\left[t^{n-i}(1-t)^{i}\right]$（「Jacobi 多项式」）。

**c)** 由 $b)$ 推出，诸函数 $(n + 1)^{1/2}\left(\frac{j!(n - j)!}{i!(n - i)!}\right)^{1/2}\tau_{ij}^n$（对整数 $i,j,n$，满足 $0\leq i\leq n$，$0\leq j\leq n$）构成 $\mathrm{L}^2 (\mathrm{G})$ 的一个标准正交基。

$d)$ 对 $g = \left( \begin{array}{cc}\alpha & \beta \\ -\bar{\beta} & \bar{\alpha} \end{array} \right)\in \mathrm{G}$，置 $\alpha = t^{1 / 2}e^{i(\varphi -\psi) / 2},\beta = (1 - t)^{1 / 2}e^{i(\varphi +\psi) / 2}$，其中 $0\leq t\leq 1,0\leq \varphi < 2\pi , - 2\pi \leq \psi < 2\pi$。证明规范化的 Haar 测度 $dg$（$\mathrm{G}$ 上的）等于 $(8\pi^2)^{-1}dtd\varphi d\psi$。

**e)** 设 $a, b$（属于 $\frac{1}{2}\mathbf{Z}$）满足 $a - b \in \mathbf{Z}$。由 $d$ ) 推出，多项式 $\mathrm{P}_{n/2 - a, n/2 - b}^n(t)$（$n$ 为与 $2a$ 同奇偶的整数，且 $n \geq \max(2a, 2b)$）构成 $\mathrm{L}^2([0,1])$ 关于测度 $t^{-a - b}(1 - t)^{a - b}dt$ 的一个正交基。

## 解答

**a)** $SU(2)$ 单连通，权格由标准最高权生成。外对称幂具有最高权 $n$，维数 $n+1$，与秩一简单模一致，因而给出全部不可约表示。

**b)** 令 $v_i=e_1^ie_2^{n-i}$，把 $\tau_{ij}$ 理解为 $gv_i$ 中 $v_j$ 的系数。在
$(\alpha e_1-\bar\beta e_2)^i(\beta e_1+\bar\alpha e_2)^{n-i}$
中抽取 $e_1^j e_2^{n-j}$。若前因子贡献 $a$ 个 $e_1$，该项为
$$
\binom ia\binom{n-i}{j-a}(-1)^{i-a}
\alpha^a\beta^{j-a}\bar\beta^{i-a}\bar\alpha^{n-i-j+a}.
$$
将外因子 $\alpha^{i+j-n}\beta^{j-i}$ 提出，余项为
$\binom ia\binom{n-i}{j-a}(-1)^{i-a}t^{n-i-j+a}(1-t)^{i-a}$。这是题中 $j$ 阶导数的 Leibniz 展开乘 $(-1)^i/j!$。若外因子有负指数，等式先在 $\alpha\beta\ne0$ 检验，再连续延拓。

**c)** 由对称张量的诱导内积，$\|v_i\|^2=i!(n-i)!/n!$。在单位基中的系数为 $\tau_{ij}\|v_j\|/\|v_i\|$。Schur 正交关系再乘维数的平方根 $\sqrt{n+1}$ 即为单位，Peter–Weyl 给完备性。

**d)** $(\alpha,\beta)$ 把群识别为单位三球面；左乘是实正交变换，故归一球面测度即 Haar。在 $\alpha=\sqrt t\,e^{i\theta_1},\beta=\sqrt{1-t}\,e^{i\theta_2}$ 下，$t$ 均匀，两个角独立均匀（直接算球面体元）。角的换元 $\theta_1=(\varphi-\psi)/2,\theta_2=(\varphi+\psi)/2$ 的绝对 Jacobian 为 $1/2$，题定矩形是相应角格的一个基本域，故得到所求密度。

**e)** 需有 $0\le n/2-a,n/2-b\le n$，因此下界应为 $n\ge2\max(|a|,|b|)$，且保留原奇偶要求。固定这一对指标差后，b) 的角模式是 $e^{-i(a+b)\theta_1+i(a-b)\theta_2}$，而径向乘子为 $t^{-(a+b)/2}(1-t)^{(a-b)/2}$。双角 Fourier 分解把 $L^2$ 分成各模式的正交直和；c) 中落在指定模式的全部矩阵系数恰好由这些 $n$ 枚举。其径向部分因此构成普通 $L^2(dt)$ 的正交基。除掉该乘子等价于改用题中加权测度，给所求多项式基。

---
