## 题面

**第 1 题**

设 $\mathbf{G} = \mathbf{SU}(2, \mathbf{C})$，$\sigma$ 是 G 在 $C^{2}$ 上的恒等表示。

**a)** G 的不可约表示是诸表示 $\tau^{n} = S^{n}\sigma$（$n \geq 0$）。

**b)** 设 $e_{1}, e_{2}$ 是 $C^{2}$ 的典则基；证明 $\tau^{n}$ 在基 $(e_{1}^{i}e_{2}^{n-i})_{0\leq i\leq n}$ 下的系数是满足如下条件的函数 $\tau_{ij}^{n}$：对 $g=\begin{pmatrix}\alpha&\beta\\-\bar{\beta}&\bar{\alpha}\end{pmatrix}\in G$，有 $\tau_{ij}^{n}(g)=\frac{(-1)^{i}}{j!}\alpha^{i+j-n}\beta^{j-i}\mathrm{P}_{ij}^{n}(|\alpha|^{2})$，其中 $\mathrm{P}_{ij}^{n}(t)=\frac{d^{j}}{dt^{j}}\left[t^{n-i}(1-t)^{i}\right]$（「Jacobi 多项式」）。

**c)** 由 $b)$ 推出，诸函数 $(n + 1)^{1/2}\left(\frac{j!(n - j)!}{i!(n - i)!}\right)^{1/2}\tau_{ij}^n$（对整数 $i,j,n$，满足 $0\leq i\leq n$，$0\leq j\leq n$）构成 $\mathrm{L}^2 (\mathrm{G})$ 的一个标准正交基。

$d)$ 对 $g = \left( \begin{array}{cc}\alpha & \beta \\ -\bar{\beta} & \bar{\alpha} \end{array} \right)\in \mathrm{G}$，置 $\alpha = t^{1 / 2}e^{i(\varphi -\psi) / 2},\beta = (1 - t)^{1 / 2}e^{i(\varphi +\psi) / 2}$，其中 $0\leq t\leq 1,0\leq \varphi < 2\pi , - 2\pi \leq \psi < 2\pi$。证明规范化的 Haar 测度 $dg$（$\mathrm{G}$ 上的）等于 $(8\pi^2)^{-1}dtd\varphi d\psi$。

**e)** 设 $a, b$（属于 $\frac{1}{2}\mathbf{Z}$）满足 $a - b \in \mathbf{Z}$。由 $d$ ) 推出，多项式 $\mathrm{P}_{n/2 - a, n/2 - b}^n(t)$（$n$ 为与 $2a$ 同奇偶的整数，且 $n \geq \max(2a, 2b)$）构成 $\mathrm{L}^2([0,1])$ 关于测度 $t^{-a - b}(1 - t)^{a - b}dt$ 的一个正交基。

## 解答

---
