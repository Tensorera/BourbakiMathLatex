## 题面

**第 16 题**

设 $(\mathbf{A}_{\lambda}, f_{\mu \lambda})$ 是局部环的一个正向系，使得诸 $f_{\mu \lambda}$ 都是局部同态；设 $m_{\lambda}$ 是 $\mathbf{A}_{\lambda}$ 的极大理想，$\mathbf{K}_{\lambda} = \mathbf{A}_{\lambda} / m_{\lambda}$ 。则 $\mathbf{A} = \varinjlim \mathbf{A}_{\lambda}$ 是一个局部环，其极大理想为 $m = \varinjlim m_{\lambda}$ ，剩余域为 $\mathbf{K} = \varinjlim \mathbf{K}_{\lambda}$ 。此外，若 $m_{\mu} = \mathbf{A}_{\mu} m_{\lambda}$ 对 $\lambda < \mu$ 成立，则 $m = Am_{\lambda}$ 对所有 $\lambda$ 成立。

## 解答

取正向极限于各短正合列 $0\to\mathfrak m_\lambda\to A_\lambda\to K_\lambda\to0$，由有向极限正合，得到 $0\to\mathfrak m\to A\to K\to0$。局部同态在剩余域之间给出保单位的单射，故 $K$ 是这些域的有向并（按典范识别），仍为域。因此 $\mathfrak m$ 极大。若 $a\in A$ 不在 $\mathfrak m$，取某 $A_\lambda$ 中的代表 $a_\lambda$；其剩余类非零，故 $a_\lambda$ 是单位，$a$ 亦是。故 $\mathfrak m$ 唯一，$A$ 局部。

若给定极大理想沿各映射扩张，固定 $\lambda$。任意 $\mathfrak m$ 中的类来自某个 $\mathfrak m_\nu$，取共同上界 $\mu$，其像属于 $\mathfrak m_\mu=A_\mu f_{\mu\lambda}(\mathfrak m_\lambda)$，故在极限中属于 $A\mathfrak m_\lambda$。反向由 $\mathfrak m$ 的理想性得出。

---
