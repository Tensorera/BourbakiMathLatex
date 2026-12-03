## 题面

设 A 是一个环，M 是一个 A-模，N 是 M 的一个子模。证明若 A-模 M/N 是生成模，则 A-模 M 亦然。用一个例子证明 N 可以是生成模而 M 不是。

## 解答

若 $M/N$ 是生成模，某个有限直和 $(M/N)^r$ 满射到左正则模 $A$。与 $M^r\to(M/N)^r$ 复合，得 $M^r\to A$ 满射，所以 $M$ 是生成模。

反例取 $A=\mathbf Z$、$N=\mathbf Z\subset M=\mathbf Q$。$N$ 是生成模。任一同态 $\mathbf Q\to\mathbf Z$ 的像为可除子群，故为零。因此 $\mathbf Q$ 的任意直和都不能满射到 $\mathbf Z$，$M$ 不是生成模。

---
