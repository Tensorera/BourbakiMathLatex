## 题面

证明以下关系式

$$
\begin{array}{l} \binom {n} {0} \binom {n} {p} + \binom {n} {1} \binom {n - 1} {p - 1} + \binom {n} {2} \binom {n - 2} {p - 2} + \dots + \binom {n} {p} \binom {n - p} {0} = 2 ^ {p} \binom {n} {p}, \\ \binom {n} {0} \binom {n} {p} - \binom {n} {1} \binom {n - 1} {p - 1} + \binom {n} {2} \binom {n - 2} {p - 2} - \dots + (- 1) ^ {p} \binom {n} {p} \binom {n - p} {0} = 0. \end{array}
$$

（考虑 $p$ 元素子集（[1, n] 的子集）：它包含给定的 $k$ 元素子集（ $0 \leqslant k \leqslant p$ ），并使用练习2来证明第二个公式。）

## 解答

对有序对 $(H,P)$ 计数，其中 $H\subseteq P\subseteq[1,n]$ 且 $|P|=p$。若先定 $|H|=k$，则有 $\binom nk\binom{n-k}{p-k}$ 对；若先定 $P$，则可取其任意子集 $H$，有 $2^p$ 个选择。两种计数给出第一式。

若让每对带权 $(-1)^{|H|}$，按 $|H|$ 分类是第二式左端；按 $P$ 分类时，每个 $p$ 元集内偶数及奇数子集等多（第 2 题），故总权为零。这一式须有 $p\ge1$；若 $p=0$，左端为 $1$。

---
