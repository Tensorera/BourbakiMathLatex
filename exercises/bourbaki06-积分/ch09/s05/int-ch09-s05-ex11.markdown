## 题面

设 T 是一个完全正则空间。假设对每个紧空间 K 与每个 T 到 K 中的连续映射 f，都给定 K 上的一个正测度 $\mu_{f,K}$；假设 $g(\mu_{f,K}) = \mu_{g \circ f,L}$（对任意紧空间 K 与 L 以及任意连续映射 $f : T \to K$ 与 $g : K \to L$）；再假设对任意 f 与 K，测度 $\mu_{f,K}$ 集中在 $f(T)$ 上。证明存在唯一的 T 上的有界正测度 $\pi$，使得对任意 f 与 K 有 $\mu_{f,K} = f(\pi)$（利用 T 的 Stone--Čech 紧化的泛性质）。

## 解答

令 $i:T\hookrightarrow\beta T$ 为 Stone–Čech 紧化，取 $\nu=\mu_{i,\beta T}$。由假设，$\nu$ 集中于 $i(T)$，此处集中指 $\nu^\bullet(\beta T\setminus i(T))=0$。故 $i(T)$ 对 $\nu$ 完备可测，诱导测度送回 $T$ 得有限正测度 $\pi$，满足 $i_*\pi=\nu$。任意连续 $f:T\to K$（$K$ 紧 Hausdorff）有唯一连续延拓 $\bar f:\beta T\to K$。由相容性及换元，
\[
\mu_{f,K}=\bar f_*\mu_{i,\beta T}=\bar f_*i_*\pi=f_*\pi .
\]
若另一个测度满足题设，把 $f=i$ 即得其像也是 $\nu$，在 $i(T)$ 诱导回来便是 $\pi$，故唯一。

---
