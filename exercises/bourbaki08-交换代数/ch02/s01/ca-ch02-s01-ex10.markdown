## 题面

**第 10 题**

给出一个环 A 及其互异极大理想的无穷族 $(\mathfrak{m}_n)_{n\in \mathbf{N}}$ 的例子，使得 $\bigcap_{n}\mathfrak{m}_{n} = 0$ ，但典范映射

$$
\mathrm{A} \rightarrow \prod_ {n} (\mathrm{A} / \mathrm{m} _ {n})
$$

不是满射的。

## 解答

取 $A=\mathbb Q[X]$，$\mathfrak m_n=(X-n)$。求值于 $n$ 识别 $A/\mathfrak m_n$ 与 $\mathbb Q$，极大理想彼此不同。一个多项式若在所有 $n$ 处为零，就只能是零多项式，所以 $\bigcap_n\mathfrak m_n=0$。但序列在 $n=1$ 处为 $1$、其他处全为零，不能由一个多项式给出，因为这样的多项式将有无限多个根。这给出所求非满射。

---
