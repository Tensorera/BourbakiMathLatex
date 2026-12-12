## 题面

设 E 与 F 是两个 Hausdorff 局部凸空间，$E'$ 与 $F'$ 分别是它们的对偶。证明：若对 F 的每个向量子空间 N，$\tau(\mathrm{F}, \mathrm{F}')$ 在 N 上诱导的拓扑都与 $\tau(\mathrm{N}, \mathrm{F}'/\mathrm{N}^{\circ})$ 相同 (IV, 第 51 页, exerc. 20)，则每个对于拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 与 $\sigma(\mathrm{F}, \mathrm{F}')$ 的从 E 到 F 中的严格态射，也是对于拓扑 $\tau(\mathrm{E}, \mathrm{E}')$ 与 $\tau(\mathrm{F}, \mathrm{F}')$ 的严格态射（参见 IV, 第 10 页, 命题 11）。考察 F 可度量的情形。

## 解答

记 $M=\ker u$，$N=u(E)$。严格弱态射首先是弱连续，所以其转置定义在连续对偶之间。Mackey 拓扑使 $u$ 连续，因为每个绝对凸弱紧圆盘在转置下的像仍是绝对凸弱紧圆盘。严格性在弱拓扑下说 $E/M$ 与 $N$ 的弱对偶对由 $u$ 识别。Mackey 拓扑对对偶对的同构不变，而 $E/M$ 的 Mackey 拓扑正是 $E$ 的 Mackey 拓扑的商。由题设，$N$ 的 Mackey 拓扑又与从 $F$ 的 Mackey 拓扑诱导者相同。所以商到像的双射是同胚，即严格性。

当 $F$ 可度量时，它及其任意向量子空间都是可度量局部凸空间，因而有界型、次桶型、从而是 Mackey 空间（§2 第 1 题）。由 Hahn–Banach，子空间对偶为 $F'/N^\circ$。故该情形自动满足假设。

---
