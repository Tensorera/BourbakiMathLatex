## 题面

**第 2 题**

记号和假设采用第 2、3、4 号中的记号和假设。

令 $P'$ 为 $P(R)$ 中包含 $Q(R)$ 的子群。证明 $P'$ 在 W 下稳定。构造一个使代数 $A[P]^{W}$ 不同构于多项式代数的例子（取 R 为两个秩 1 系统的乘积）。

## 解答

对 \(p\in P'\)，简单反射给 \(s_\alpha p-p=-\langle p,\alpha^\vee\rangle\alpha\in Q(R)\subset P'\)，故 \(P'\) 在 \(W\) 下稳定。

第二句应为 \(A[P']^W\)；若仍写整个 \(P\)，定理 1 说明它总是多项式代数。取 \(R=A_1\times A_1\)、\(A=\mathbb Q\)、\(P=\mathbb Z\omega_1+\mathbb Z\omega_2\)、\(Q=2P\)，并取 \(P'=\{a\omega_1+b\omega_2:a+b\text{ 偶}\}\)。令 \(x=e^{\omega_1},y=e^{\omega_2}\)。\(W\) 各自倒置 \(x,y\)，全不变量为 \(\mathbb Q[u,v]\)，其中 \(u=x+x^{-1},v=y+y^{-1}\)。子群代数 \(A[P']\) 是 \((x,y)\mapsto(-x,-y)\) 的固定环，且该变换与 \(W\) 交换。在 \(\mathbb Q[u,v]\) 上它将 \(u,v\) 同时变号，故
\[
A[P']^W=\mathbb Q[u^2,uv,v^2]\simeq \mathbb Q[a,b,c]/(ac-b^2).
\]
后一个表示可从单项式奇偶和将 \(b\) 的幂降到至多一次看出。该环维数为 \(2\)，而原点的余切空间维数为 \(3\)，故原点非正则，不能是多项式代数。

---
