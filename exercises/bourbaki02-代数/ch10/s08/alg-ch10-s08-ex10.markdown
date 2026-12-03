## 题面

假设 $\mathbf{A}$ 是整环；设 $\mathbf{K}$ 为其分式域。我们说一个理想 $\mathfrak{a}$ （$\mathbf{A}$ 的）是 $invertible$ （可逆的），如果存在元素 $x_{1},\ldots ,x_{n}$ （$\mathbf{K}$ 中的），使得 $x_{i}\mathfrak{a}\subset \mathbf{A}$ （$1\leqslant i\leqslant n$ ）且 $\sum x_i\mathfrak{a} = \mathbf{A}$ 。

a) 证明每个可逆理想都是有限生成的。

b) 证明 A 的非零理想是投射 A-模当且仅当它是可逆的。

c) 设 a 是 A 的一个可逆理想，D 是一个可除 A-模。证明 $\operatorname{Ext}_A^i(A/a, D) = 0$ （$i \geqslant 1$ ）。

## 解答

**a)** 由可逆性，取 $u_i\in\mathfrak a$ 使 $\sum_i x_i u_i=1$。对任意 $u\in\mathfrak a$，有 $u=\sum_i(x_i u)u_i$ 且各系数 $x_i u\in A$，故 $\mathfrak a=\sum_i A u_i$。

**b)** 上式也给出有限对偶基 $(u_i,u\mapsto x_i u)$，所以可逆理想投射。反之，每个线性映射 $\lambda:\mathfrak a\to A$ 是乘以某个 $x\in K$：固定 $0\ne v\in\mathfrak a$，由 $v\lambda(u)=u\lambda(v)$ 可取 $x=\lambda(v)/v$。若 $\mathfrak a$ 投射，取投射模的对偶基；对固定 $v$ 只有有限项，故 $v=\sum_i \lambda_i(v)u_i$。以 $v$ 除之得 $1=\sum_i x_i u_i$，而每个 $x_i\mathfrak a\subset A$，得可逆性。

**c)** $0\to\mathfrak a\to A\to A/\mathfrak a\to0$ 是投射分解，故高于一次的 Ext 消失。给定 $f:\mathfrak a\to D$，取 $d\ne0$ 使 $dx_i\in A$，并由可除性选 $y_i\in D$ 使 $d y_i=f(u_i)$。设 $y=\sum_i (dx_i)y_i$。则对 $u\in\mathfrak a$，
$$
u y=\sum_i(x_i u)d y_i=\sum_i (x_i u)f(u_i)=f(u).
$$
乘以 $y$ 延拓 $f$ 到 $A$，故一次 Ext 也消失。

---
