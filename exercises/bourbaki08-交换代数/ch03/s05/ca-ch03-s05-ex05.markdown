## 题面

**第 5 题**

取 $\mathbf{A} = \mathbf{Z}$ 及 $\mathfrak{I} = p\mathbf{Z}$，其中 $p$ 为素数。

**(a)** 证明，如果 $q$ 是不同于 $p$ 的素数，则 $\mathbf{Z}$-模 $\mathbf{Z} / q\mathbf{Z}$ 满足定理 1 的性质 (ii)，但不满足性质 (i)。

**(b)** 证明 $\mathbf{Z}$-模 $\mathbf{Q} / \mathbf{Z}$ 满足定理 1 的性质 (iv)，但不满足性质 (ii)。

## 解答

**(a)** 若 $pN=0$，则 $q$ 在 $N$ 上可逆（模 $p$ 非零）。用 $\mathbb Z/q$ 的标准长为一自由解消，$\operatorname{Tor}_1^{\mathbb Z}(N,\mathbb Z/q)=\ker(q:N\to N)=0$，故 (ii) 成立。$\mathbb Z/q$ 有非零挠元，因此在 $\mathbb Z$ 上不平坦，(i) 不成立。

**(b)** $\mathbb Q/\mathbb Z$ 被 $p$ 乘后仍是自身，故模 $p$ 为零，其进伴随分次也为零，(iv) 的平坦性及典范同构均自动成立。但 $\operatorname{Tor}_1^{\mathbb Z}(\mathbb Z/p,\mathbb Q/\mathbb Z)$ 等于其中的 $p$-挠子群，含 $1/p+\mathbb Z$，非零，故 (ii) 失败。

---
