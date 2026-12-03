## 题面

设 A 是环，M 是长度为 n 的有限长度 A-模，R 是 M 的一族对复合封闭的幂零自同态。

a) 若 n = 1，则 R 的每个元素均为零。若 n > 1，证明存在 M 的一个子模 N，它异于 0 与 M，且在 R 的所有元素下稳定。（可以假设 R 有一个元素 $s \neq 0$ ；选取一个使 $s(M)$ 具有最小长度的，并证明 srs = 0 对每个 $r \in R$ 成立。由此推出：可取 $N = s(M)$ （若 $Rs = \{0\}$ ），或取 $N = \sum_{r \in R} r(s(M))$ （若 $Rs \neq \{0\}$ 。）$^{(1)}$

b) 由 a) 推出，存在 M 的一个若尔当--赫尔德列 $(\mathrm{M}_{i})_{0\leqslant i\leqslant n}$ ，使得 $r(\mathrm{M}_{i})\subset\mathrm{M}_{i+1}$ 对所有 $r\in R$ 及 $0\leqslant i\leqslant n-1$ 成立。再推出：$r_{1}\cdots r_{n}=0$ 对 R 的 n 个元素的每个序列 $(r_{i})_{1\leqslant i\leqslant n}$ 成立。

## 解答

**a)** 简单模上非零自同态为自同构，故其中幂零自同态只有零。设 $n>1$。若 $R$ 只含零，任选非零真子模即可。否则取非零 $s\in R$ 使 $\ell(sM)$ 最小。若 $srs\ne0$，则 $srs\in R$ 且 $srsM\subset sM$，最小性与有限长度迫使 $srsM=sM$。于是 $sr$ 在 $sM$ 上为满射，与其幂零矛盾。因此 $srs=0$。

若 $Rs=0$，则 $sM$ 是非零真稳定子模。否则取 $N=\sum_{r\in R}rsM$，它非零，在 $R$ 下稳定（复合封闭），且 $N\subset\ker s\ne M$。

**b)** 分别对 $N$ 与 $M/N$ 的诱导自同态族按长度归纳，拼接 $N$ 中得到的列与从 $M/N$ 拉回的列，即得所需 Jordan–Hölder 列。每应用一次 $R$ 中的映射，元素就进入下一子模，因此任意 $n$ 个这样的映射之积为零。

---
