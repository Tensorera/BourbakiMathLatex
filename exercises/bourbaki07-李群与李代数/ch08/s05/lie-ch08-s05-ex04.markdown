## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的嘉当子代数，令 $s$ 为 $\operatorname{Aut}(\mathfrak{g},\mathfrak{h})$ 中的一个元素，满足 $sH \neq H$ 对所有非零 $H$ 属于 $\mathfrak{h}$ 成立。证明 $s$ 的阶有限。（化归到 $\mathfrak{h}$ 分裂的情形，并选取整数 $n \geq 1$ 使得 $\varepsilon(s)^n = 1$。于是存在 $\varphi \in \mathrm{T}_{\mathrm{Q}}$ 使得 $f(\varphi) = s^n$。令 $\sigma$ 为 $s|\mathfrak{h}$ 的转置。证明 $1 + \sigma + \sigma^2 + \cdots + \sigma^{n-1} = 0$，并由此推出 $s^{n^2} = 1$。）

## 解答

扩到代数闭域可认为 $\mathfrak h$ 分裂。$s$ 在有限根集上诱导有限阶置换，取 $n$ 使其作用为一，于是 $s^n=f(\varphi)$，$\varphi:Q\to k^\times$。若 $\sigma$ 为其根格上的诱导作用，则 $\sigma^n=1$ 且 $\sigma$ 无特征值 $1$，因为在 $\mathfrak h$ 上没有不动向量。所以
$$
(1-\sigma)(1+\sigma+\cdots+\sigma^{n-1})=0
$$
给第二因子为零。因 $s$ 与 $s^n$ 交换，$\varphi$ 对 $\sigma$ 不变。故对任意 $\beta\in Q$，
$$
\varphi(\beta)^n=\varphi\!\left(\sum_{i=0}^{n-1}\sigma^i\beta\right)=1.
$$
从而 $s^{n^2}=1$，原域上也成立。

---
