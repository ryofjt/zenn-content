---
title: "math14"
---

Triangulated Categories in The Representation of Finite Dimensional Algebras

https://zenn.dev/link/comments/f82219d6d38fcd

# 前三角圏と三角関手

$C$: 加法圏
$T: C \xrightarrow{\sim} C$: 加法圏の圏同型
$X[n] \coloneqq T^n X \quad (X \in C, n \in \mathbb{Z})$

$$
X \to Y \to Z \to X[1]
$$

を三角という。三角の射とは

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow && \downarrow && \downarrow{\scriptsize{f[1]}} \\
  X' &\to& Y' &\to& Z' &\to& X'[1]
\end{array}
$$

特三角と呼ばれる三角たちの部分クラス $\mathcal{T}$ があって、以下の (TR1) 〜 (TR3) を満たす時、$(C, T, \mathcal{T})$ を前三角圏という

(TR1)

- 特三角と同型な三角は特三角
- $X \to Y$ は特三角に延長できる
- $X = X \to 0 \to X[1]$ は特三角

(TR2)

$$
X \xrightarrow{u} Y \to Z \xrightarrow{w} X[1]
$$

が特三角ならば

$$
\begin{aligned}
  Y \to Z \to X[1] \xrightarrow{-u[1]} Y[1] \\
  Z[-1] \xrightarrow{-w[-1]} X \to Y \to Z
\end{aligned}
$$

も特三角

(TR3)
行が特三角の図式

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow && && \\
  X' &\to& Y' &\to& Z' &\to& X'[1]
\end{array}
$$

は三角の射に延長できる

$C, C'$: 前三角圏
関手 $F: C \to C'$ と自然同型 $\alpha: F \circ T \xrightarrow{\sim} T' \circ F$ の組で、$X \to Y \to Z \to X[1]$ が $C$ の特三角ならば、$FX \to FY \to FZ \to F(X[1]) \simeq (FX)[1]$ が特三角になるものを三角関手という

$F$ は圏同値で、$G: C' \to C$ を逆関手とする。$\varepsilon: F \circ G \to \mathrm{Id}_{C'}$ とする。自然同型 $\beta: G \circ T' \xrightarrow{\sim} T \circ G$ を、$F$ の忠実充満性を使って

$$
F\beta \coloneqq F \circ G \circ T' \xrightarrow{\varepsilon T'} T' \xrightarrow{T'\varepsilon^{-1}} T' \circ F \circ G \xrightarrow{\alpha^{-1}G} F \circ T \circ G
$$

で定義する。$(G, \beta)$ が三角関手になることを示す。$X' \to Y' \to Z' \xrightarrow{w'} X'[1]$ を $C'$ の特三角とする。$GX' \to GY' \to GZ' \xrightarrow{\beta_{X'} \circ Gw'} (GX')[1]$ が特三角を示せば良い。特三角 $GX' \to GY' \xrightarrow{v} Z \xrightarrow{w} (GX')[1]$ が存在する。$FGX' \to FGY' \xrightarrow{Fv} FZ \xrightarrow{\alpha_{GX'} \circ Fw} (FGX')[1]$ は特三角。$h: FZ \to Z'$ が存在して

$$
\begin{array}{ccccccc}
  FGX' &\to& FGY' &\xrightarrow{Fv}& FZ &\xrightarrow{\alpha_{GX'} \circ Fw}& (FGX')[1] \\
  \downarrow{\scriptsize{\varepsilon_{X'}}} && \downarrow{\scriptsize{\varepsilon_{Y'}}} && \downarrow{\scriptsize{h}} && \downarrow{\scriptsize{\varepsilon_{X'}[1]}} \\
  X' &\to& Y' &\to& Z' &\xrightarrow{w'}& X'[1]
\end{array}
$$

5 項補題から、$h$ は同型

$$
\begin{array}{ccccccc}
  FGX' &\to& FGY' &\xrightarrow{Fv}& FZ &\xrightarrow{Fw}& F((GX')[1]) \\
  \parallel && \parallel && \downarrow{\scriptsize{\varepsilon_{Z'}^{-1} \circ h}} && \downarrow{\scriptsize{\varepsilon_{X'[1]}^{-1} \circ \varepsilon_{X'}[1] \circ \alpha_{GX'} = F\beta_{X'}^{-1}}} \\
  FGX' &\to& FGY' &\to& FGZ' &\xrightarrow{FGw'}& FG(X'[1])
\end{array}
$$

よって

$$
\begin{array}{ccccccc}
  FGX' &\to& FGY' &\xrightarrow{Fv}& FZ &\xrightarrow{Fw}& F((GX')[1]) \\
  \parallel && \parallel && \downarrow{\scriptsize{\varepsilon_{Z'}^{-1} \circ h}} && \parallel \\
  FGX' &\to& FGY' &\to& FGZ' &\xrightarrow{F(\beta_{X'} \circ Gw')}& F((GX')[1])
\end{array}
$$

あとは、$F$ の忠実充満性から従う

# (TR2')

(TR2) は以下の (TR2') に置き換えることができる

(TR2')

$$
X \xrightarrow{u} Y \to Z \to X[1]
$$

が特三角ならば

$$
Y \to Z \to X[1] \xrightarrow{-u[1]} Y[1]
$$

も特三角

$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ は特三角とする。$Z[-1] \xrightarrow{-w[-1]} X \to Y \to Z$ は特三角を示せば良い。まず、$Z \to X[1] \xrightarrow{-u[1]} Y[1] \xrightarrow{-v[1]} Z[1]$ は特三角。また、特三角 $Z[-1] \xrightarrow{-w[-1]} X \xrightarrow{a} P \xrightarrow{b} Z$ が存在する。よって、$Z \to X[1] \xrightarrow{-a[1]} P[1] \xrightarrow{-b[1]} Z[1]$ は特三角。よって、$f: Y[1] \to P[1]$ が存在して

$$
\begin{array}{ccccccc}
  Z &\to& X[1] &\xrightarrow{-u[1]}& Y[1] &\xrightarrow{-v[1]}& Z[1] \\
  \parallel && \parallel && \downarrow{\scriptsize{f}} && \parallel \\
  Z &\to& X[1] &\xrightarrow{-a[1]}& P[1] &\xrightarrow{-b[1]}& Z[1]
\end{array}
$$

下の補題から、任意の $M$ に対して、$f \circ -: \mathrm{Hom}_C(M, Y[1]) \to \mathrm{Hom}_C(M, P[1])$ は同型。よって、$f$ は同型。$T^{-1}$ を適用して、符号を調整すれば

$$
\begin{array}{ccccccc}
  Z[-1] &\xrightarrow{-w[-1]}& X &\to& Y &\to& Z \\
  \parallel && \parallel && \downarrow{\scriptsize{f[-1]}} && \parallel \\
  Z[-1] &\xrightarrow{-w[-1]}& X &\to& P &\to& Z
\end{array}
$$

[Lem]
(TR2) の代わりに (TR2') を仮定する。$X \xrightarrow{u} Y \xrightarrow{v} Z \to X[1]$ が特三角ならば、任意の $M \in C$ に対して

$$
\mathrm{Hom}_C(M, X) \to \mathrm{Hom}_C(M, Y) \to \mathrm{Hom}_C(M, Z)
$$

は完全

[前半]
$f: M \to X$ とする

$$
\begin{array}{ccccccc}
  M &=& M &\to& 0 &\to& M[1] \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{u \circ f}} && \downarrow && \downarrow{\scriptsize{f[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

と延長できることから従う

[後半]
$g: M \to Y$ は $v \circ g = 0$ とする

$$
\begin{array}{ccccccc}
  M &\to& 0 &\to& M[1] &\xrightarrow{-1}& M[1] \\
  \downarrow{\scriptsize{g}} && \downarrow && \downarrow && \downarrow{\scriptsize{g[1]}} \\
  Y &\to& Z &\to& X[1] &\xrightarrow{-u[1]}& Y[1]
\end{array}
$$

あとは、$T^{-1}$ を適用すれば良い

# $T$ が圏同値の場合

$(C, T, \mathcal{T})$ は $T$ が加法圏の圏同値で、(TR1), (TR2'), (TR3) を満たすとする。このとき、$\tilde{T}$ が加法圏の圏同型となる前三角圏 $(\tilde{C}, \tilde{T}, \tilde{\mathcal{T}})$ と前三角圏の圏同値 $(C, T, \mathcal{T}) \simeq (\tilde{C}, \tilde{T}, \tilde{\mathcal{T}})$ が存在する

まず、$\mathrm{ob}\tilde{C} \coloneqq \{ X_n \in C, \varphi_n: X_n[1] \xrightarrow{\sim} X_{n + 1} \ (n \in \mathbb{Z}) \}$ で圏 $\tilde{C}$ を定義する。$\tilde{T}$ は $\tilde{T}(X_\cdot) \coloneqq X_{\cdot + 1}$ で定義する。$F: \tilde{C} \ni X_\cdot \mapsto X_0 \in C$ と定義する。$F$ の逆関手を定義する。$S$ を $T$ の逆関手とし、$\varepsilon: T \circ S \xrightarrow{\sim} \mathrm{Id}_C$ とする。$G: C \to \tilde{C}$ を

$$
G(X)_n \coloneqq \begin{cases}
  X[n] &\quad (n \ge 0) \\
  S^{-n}X &\quad (n < 0)
\end{cases}
$$

$$
(G(X)_n[1] \to G(X)_{n + 1}) \coloneqq \begin{cases}
  \mathrm{id}_{X[n + 1]} &\quad (n \ge 0) \\
  \varepsilon_{S^{-n - 1}X} &\quad (n < 0)
\end{cases}
$$

で定義する。$F \circ G = \mathrm{Id}_C$。$G \circ F \xrightarrow{\sim} \mathrm{Id}_{\tilde{C}}$ を構成する。$X_\cdot \in \tilde{C}$ に対して、$f_\cdot: G(X_0)_\cdot \xrightarrow{\sim} X_\cdot$ を構成する。$f_0 = \mathrm{id}_{X_0}$。$f_n \ (n \ge 0)$ まで構成できたとする。$f_{n + 1}: G(X_0)_{n + 1} = G(X_0)_n[1] \xrightarrow{f_n[1]} X_n[1] \xrightarrow{\varphi_n} X_{n + 1}$ とすれば良い。また、$f_n \ (n \le 0)$ まで構成できたとする。$f_{n - 1}: G(X_0)_{n - 1} = SG(X_0)_n \xrightarrow{Sf_n} SX_n \xrightarrow{S\varphi_{n - 1}^{-1}} STX_{n - 1} \xrightarrow{\eta_{X_{n - 1}}} X_{n - 1}$。ただし、$\eta: S \circ T \xrightarrow{\sim} \mathrm{Id}_C$ は $T$ の忠実充満性を用いて $T\eta \coloneqq T \circ S \circ T \xrightarrow{\varepsilon T} T$ で定義する。以上から、$F, G$ は互いに逆関手。$F \circ \tilde{T} \simeq T \circ F$ は容易。$G \circ T \xrightarrow{\sim} \tilde{T} \circ G$ を構成する。$X \in C$ に対して、$p_\cdot: G(X[1])_\cdot \xrightarrow{\sim} G(X)_{\cdot + 1}$ を構成する。$p_n \coloneqq \mathrm{id}_{X[n + 1]} \ (n \ge 0)$, $p_n \coloneqq S^{-n - 1}\eta \ (n < 0)$ とすれば良い。$\tilde{C}$ の特三角を、$F$ で送ると $C$ の特三角になるものと定義する。$C$ の特三角を $G$ で送ると $\tilde{C}$ の特三角になることは容易。$\tilde{C}$ が前三角圏になることも $C$ が前三角圏なことから従う

# 特三角の直和

特三角 $X \to Y \to Z \to X[1]$, $X' \to Y' \to Z' \to X'[1]$ に対して

$$
X \oplus X' \to Y \oplus Y' \to Z \oplus Z' \to X[1] \oplus X'[1]
$$

は特三角

特三角 $X \oplus X' \to Y \oplus Y' \to W \to X[1] \oplus X'[1]$ が存在する。(TR3) から

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow && \downarrow && \downarrow \\
  X \oplus X' &\to& Y \oplus Y' &\to& W &\to& X[1] \oplus X'[1]
\end{array}
$$

と

$$
\begin{array}{ccccccc}
  X' &\to& Y' &\to& Z' &\to& X'[1] \\
  \downarrow && \downarrow && \downarrow && \downarrow \\
  X \oplus X' &\to& Y \oplus Y' &\to& W &\to& X[1] \oplus X'[1]
\end{array}
$$

が存在する。よって

$$
\begin{array}{ccccccc}
  X \oplus X' &\to& Y \oplus Y' &\to& Z \oplus Z' &\to& X[1] \oplus X'[1] \\
  \parallel && \parallel && \downarrow && \parallel \\
  X \oplus X' &\to& Y \oplus Y' &\to& W &\to& X[1] \oplus X'[1]
\end{array}
$$

あとは、5 項補題から従う

特に、$X = X \to 0 \to X[1]$ と $0 \to Y = Y \to 0$ を直和すると

$$
X \to X \oplus Y \to Y \xrightarrow{0} X[1]
$$

は特三角なことがわかる

逆に、三角 $X \to Y \to Z \to X[1]$, $X' \to Y' \to Z' \to X'[1]$ に対して

$$
X \oplus X' \to Y \oplus Y' \to Z \oplus Z' \to X[1] \oplus X'[1]
$$

が特三角ならば、元の三角たちは特三角

$X \to Y \to Z \to X[1]$ が特三角を示す。特三角 $X \to Y \to W \to X[1]$ が存在する

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& W &\to& X[1] \\
  \downarrow && \downarrow && \downarrow && \downarrow \\
  X \oplus X' &\to& Y \oplus Y' &\to& Z \oplus Z' &\to& X[1] \oplus X'[1]
\end{array}
$$

が取れる。よって

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& W &\to& X[1] \\
  \parallel && \parallel && \downarrow && \parallel \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

# 分裂三角

特三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ に対して、以下は同値

(1) $w = 0$
(2) $u': Y \to X$ が存在して、$u' \circ u = \mathrm{id}_X$
(3) $v': Z \to Y$ が存在して、$v \circ v' = \mathrm{id}_Z$
(4) 特三角 $X \to X \oplus Z \to Z \xrightarrow{0} X[1]$ に同型

(1) $\Rightarrow$ (2)
$\mathrm{Hom}_C(-, X)$ を適用すれば、$\mathrm{Hom}_C(Y, X) \xrightarrow{- \circ u} \mathrm{Hom}_C(X, X)$ は全射

(1) $\Rightarrow$ (3)
$\mathrm{Hom}_C(Z, -)$ を適用すれば、$\mathrm{Hom}_C(Z, Y) \xrightarrow{v \circ -} \mathrm{Hom}_C(Z, Z)$ は全射

(2) $\Rightarrow$ (4)
まず、$w = (u' \circ u)[1] \circ w = 0$

$$
\begin{array}{ccccccc}
  X &\to& X \oplus Z &\to& Z &\xrightarrow{0}& X[1] \\
  \parallel && \uparrow{\scriptsize{\begin{pmatrix}
    u' \\
    v
  \end{pmatrix}}} && \parallel && \parallel \\
  X &\xrightarrow{u}& Y &\xrightarrow{v}& Z &\xrightarrow{w}& X[1]
\end{array}
$$

${}$(3) $\Rightarrow$ (4)
まず、$w = w \circ v \circ v' = 0$

$$
\begin{array}{ccccccc}
  X &\to& X \oplus Z &\to& Z &\xrightarrow{0}& X[1] \\
  \parallel && \downarrow{\scriptsize{(u, v')}} && \parallel && \parallel \\
  X &\xrightarrow{u}& Y &\xrightarrow{v}& Z &\xrightarrow{w}& X[1]
\end{array}
$$

${}$(4) $\Rightarrow$ (1)
明らか

# 八面体公理

$C$: 前三角圏
以下の同値な公理を満たすとき、$C$ を三角圏という

(TR4)

$$
\begin{aligned}
  X &\xrightarrow{u} Y \xrightarrow{a_1} Z' \to X[1] \\
  Y &\xrightarrow{v} Z \xrightarrow{a_2} X' \xrightarrow{b_2} Y[1] \\
  X &\xrightarrow{v \circ u} Z \xrightarrow{a_3} Y' \xrightarrow{b_3} X[1]
\end{aligned}
$$

を特三角とすると、$Z' \to Y'$ と $Y' \to X'$ が存在して、$Z' \to Y' \to X' \xrightarrow{a_1[1] \circ b_2} Z'[1]$ は特三角かつ

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow && \downarrow && \parallel \\
  X &\xrightarrow{v \circ u}& Z &\to& Y' &\to& X[1] \\
  \downarrow && \parallel && \downarrow && \downarrow{\scriptsize{u[1]}} \\
  Y &\to& Z &\to& X' &\to& Y[1]
\end{array}
$$

が可換

(MV)
$X \xrightarrow{u} Y \xrightarrow{a_1} Z' \xrightarrow{b_1} X[1]$ を特三角とし、$v: Y \to Z$ とする。行が特三角の図式

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow && \downarrow{\scriptsize{f}} && \parallel \\
  X &\xrightarrow{v \circ u}& Z &\xrightarrow{a_2}& Y' &\xrightarrow{b_2}& X[1]
\end{array}
$$

が存在して、$Y \to Z \oplus Z' \xrightarrow{(a_2, -f)} Y' \xrightarrow{u[1] \circ b_2} Y[1]$ は特三角

(TR4) $\Rightarrow$ (MV)
まず、$(Y \to Z' \oplus Z) = (Y \xrightarrow{p \coloneqq \begin{pmatrix} \mathrm{id}_Y \\ v \end{pmatrix}} Y \oplus Z \xrightarrow{q \coloneqq \begin{pmatrix} a_1 & 0 \\ 0 & \mathrm{id}_Z \end{pmatrix}} Z' \oplus Z)$ と分解する

$$
\begin{array}{ccccccc}
  Y &\xrightarrow{p}& Y \oplus Z &\xrightarrow{(-v, \mathrm{id}_Z)}& Z &\xrightarrow{0}& Y[1] \\
  \parallel && \downarrow{\scriptsize{\begin{pmatrix}
    1 & 0 \\
    -v & 1
  \end{pmatrix}}} && \parallel && \parallel \\
  Y &\to& Y \oplus Z &\to& Z &\xrightarrow{0}& Y[1]
\end{array}
$$

であり、直和を考えれば、$Y \oplus Z \xrightarrow{q} Z' \oplus Z \xrightarrow{(b_1, 0)} X[1] \xrightarrow{\begin{pmatrix} -u[1] \\ 0 \end{pmatrix}} Y[1] \oplus Z[1]$。また、$Y \to Z' \oplus Z \xrightarrow{(f, g)} W \to Y[1]$ が存在する。よって、特三角 $Z \to W \xrightarrow{\alpha} X[1] \xrightarrow{(v \circ u)[1]} Z[1]$ が存在して

$$
\begin{array}{ccccccc}
  Y &\xrightarrow{p}& Y \oplus Z &\xrightarrow{(-v, \mathrm{id}_Z)}& Z &\xrightarrow{0}& Y[1] \\
  \parallel && \downarrow{\scriptsize{q}} && \downarrow && \parallel \\
  Y &\to& Z' \oplus Z &\to& W &\to& Y[1] \\
  \downarrow{\scriptsize{p}} && \parallel && \downarrow && \downarrow{\scriptsize{p}[1]} \\
  Y \oplus Z &\xrightarrow{q}& Z' \oplus Z &\xrightarrow{(b_1, 0)}& X[1] &\xrightarrow{\begin{pmatrix}
    -u[1] \\
    0
  \end{pmatrix}}& Y[1] \oplus Z[1]
\end{array}
$$

よって

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow && \downarrow{\scriptsize{-f}} && \parallel \\
  X &\xrightarrow{v \circ u}& Z &\to& W &\xrightarrow{-\alpha}& X[1]
\end{array}
$$

かつ $Y \to Z \oplus Z' \to W \xrightarrow{-u[1] \circ \alpha} Y[1]$ は特三角

(MV) $\Rightarrow$ (TR4)
$X \to Y \to Z' \to X[1]$ と $Y \to Z$ に (MV) を適用して

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow && \downarrow{\scriptsize{f}} && \parallel \\
  X &\xrightarrow{v \circ u}& Z &\to& Y' &\to& X[1]
\end{array}
$$

が存在して、$Y \to Z \oplus Z' \xrightarrow{(a_3, -f)} Y' \xrightarrow{u[1] \circ b_3} Y[1]$ は特三角。この特三角と $Z \oplus Z' \to Z$ に再度 (MV) を適用して

$$
\begin{array}{ccccccc}
  Y &\to& Z \oplus Z' &\xrightarrow{(a_3, -f)}& Y' &\xrightarrow{u[1] \circ b_3}& Y[1] \\
  \parallel && \downarrow && \downarrow{\scriptsize{g}} && \parallel \\
  Y &\to& Z &\to& X' &\to& Y[1]
\end{array}
$$

かつ $Z \oplus Z' \xrightarrow{\begin{pmatrix} \mathrm{id}_Z & 0 \\ a_3 & -f \end{pmatrix}} Z \oplus Y' \xrightarrow{(a_2, -g)} X' \xrightarrow{\begin{pmatrix} 0 \\ a_1[1] \circ b_2 \end{pmatrix}} Z[1] \oplus Z'[1]$ は特三角。この特三角は

$$
\begin{array}{ccccccc}
  Z \oplus Z' &\xrightarrow{\begin{pmatrix}
    \mathrm{id}_Z & 0 \\
    a_3 & -f
  \end{pmatrix}}& Z \oplus Y' &\xrightarrow{(a_2, -g)}& X' &\xrightarrow{\begin{pmatrix}
    0 \\
    a_1[1] \circ b_2
  \end{pmatrix}}& Z[1] \oplus Z'[1] \\
  \parallel && \downarrow{\scriptsize{\begin{pmatrix}
    \mathrm{id}_Z & 0 \\
    -a_3 & \mathrm{id}_{Y'}
  \end{pmatrix}}} && \parallel && \parallel \\
  Z \oplus Z' &\xrightarrow{\begin{pmatrix}
    \mathrm{id}_Z & 0 \\
    0 & -f
  \end{pmatrix}}& Z \oplus Y' &\xrightarrow{(0, -g)}& X' &\xrightarrow{\begin{pmatrix}
    0 \\
    a_1[1] \circ b_2
  \end{pmatrix}}& Z[1] \oplus Z'[1]
\end{array}
$$

で三角 $Z = Z \to 0 \to Z[1]$ と $Z' \xrightarrow{-f} Y' \xrightarrow{-g} X' \xrightarrow{a_1[1] \circ b_2} Z'[1]$ の直和に同型。よって、$Z' \to Y' \to X' \to Z'[1]$ は特三角

# Exact category

https://www.esi.ac.at/preprints/esi2063.pdf

$B$: 加法圏

$X \xrightarrow{i} Y \xrightarrow{p} Z$ が kernel-cokernel pair とは、$i$ が $p$ の kernel かつ $p$ が $i$ の cokernel になることをいう。$S$ を同型で閉じた kernel-cokernel pair たちの部分クラスとする。$X \to Y$ が $S$-単射とは、$(X \to Y \to Z) \in S$ と延長できることをいう。また、$Y \to Z$ が $S$-全射とは、$(X \to Y \to Z) \in S$ と延長できることをいう

$(B, S)$ が exact category とは、以下の条件を満たすことをいう

(E0) $\mathrm{id}_X$ は $S$-単射かつ $S$-全射
(E1) $S$-単射の合成は $S$-単射であり、$S$-全射の合成は $S$-全射
(E2) $S$-単射 $X \to Y$ と射 $X \to M$ に対して、pushout

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow && \downarrow \\
  M &\to& E
\end{array}
$$

が存在して、$M \to E$ は $S$-単射。また、$S$-全射 $Y \to Z$ と射 $N \to Z$ に対して、pullback

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \uparrow && \uparrow \\
  F &\to& N
\end{array}
$$

が存在して、$F \to N$ は $S$-全射

$A$: Abel 圏
$B \subset A$ は充満加法部分圏で、$0 \to X \to Y \to Z \to 0$ が $A$ の短完全列で $X, Z \in B$ ならば $Y \in B$ だとする。$B$ の対象で構成された短完全列たちを $S$ とする。$(B, S)$ は exact category

(E0) 容易

(E1) 後半のみ示す。$0 \to X' \to Y \xrightarrow{f} Z \to 0$, $0 \to Z' \to X \xrightarrow{g} Y \to 0$ を $B$ の完全列とする

$$
\begin{array}{ccccccccc}
  0 &\to& X' &\to& Y &\to& Z &\to& 0 \\
  && \uparrow && \uparrow && \parallel && \\
  0 &\to& \mathrm{Ker}(f \circ g) &\to& X &\xrightarrow{f \circ g}& Z &\to& 0
\end{array}
$$

に蛇の補題を適用すると、$0 \to Z' \to \mathrm{Ker}(f \circ g) \to X' \to 0$。よって、$\mathrm{Ker}(f \circ g) \in B$

(E2) 後半のみ示す。$B$ の完全列 $0 \to X \to Y \to Z \to 0$ がある

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \uparrow && \uparrow \\
  F &\to& N
\end{array}
$$

を $A$ 内での pullback とする

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \uparrow && \uparrow \\
  X &\xrightarrow{0}& N
\end{array}
$$

だから $X \to F$ が取れる

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \parallel && \uparrow && \uparrow && \\
  0 &\to& X &\to& F &\to& N &\to& 0
\end{array}
$$

は可換だが、下の行も完全列になる。$B$ は拡大で閉じているから、$F \in B$

$P \in B$ が $S$-射影的とは、以下の同値な条件を満たすことをいう

(1) 任意の $S$-全射 $Y \to Z$ と射 $P \to Z$ が

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \uparrow & \nearrow & \\
  P &&
\end{array}
$$

と分解できる

(2) 任意の $S$ の列 $X \to Y \to P$ が分裂する

[(1) $\Rightarrow$ (2)]

$$
\begin{array}{ccc}
  Y &\to& P \\
  \uparrow & \nearrow{\scriptsize{=}} & \\
  P &&
\end{array}
$$

[(2) $\Rightarrow$ (1)]
$S$ の列 $X \to Y \to Z$ がある

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \uparrow && \uparrow \\
  F &\to& P
\end{array}
$$

を pullback とする。$F \to P$ は $S$-全射だから、section を持つ

$I \in B$ が $S$-単射的とは、以下の同値な条件を満たすことをいう

(1) 任意の $S$-単射 $X \to Y$ と射 $X \to I$ が

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  I &&
\end{array}
$$

と拡張できる

(2) 任意の $S$ の列 $I \to Y \to Z$ が分裂する

# 埋め込み定理

$(B, S)$ が小さな exact category ならば、小さな Abel 圏 $A$ と忠実充満関手 $i: B \to A$ が存在して、以下を満たす

- $B$ の列 $X \to Y \to Z$ に対して、$(X \to Y \to Z) \in S$ $\Leftrightarrow$ $0 \to i(X) \to i(Y) \to i(Z) \to 0$ が完全
- $X, Z \in B$ と $A$ の完全列 $0 \to i(X) \to M \to i(Z) \to 0$ に対して、$Y \in B$ が存在して、$M \simeq i(Y)$

$A$ が小さな Abel 圏ならば、単位的環 $R$ と忠実充満関手 $i: A \to R\text{--}\mathrm{Mod}$ が存在して、以下を満たす

- $A$ の列 $X \to Y \to Z$ に対して、$0 \to X \to Y \to Z \to 0$ が完全 $\Leftrightarrow$ $0 \to i(X) \to i(Y) \to i(Z) \to 0$ が完全

# Frobenius 圏

$(B, S)$: exact category

$(B, S)$ が充分 $S$-射影的対象を持つとは、任意の $Z \in B$ に対して、$S$-射影的な $P$ と $S$-全射 $P \to Z$ が存在することをいう。同様に、$(B, S)$ が充分 $S$-単射的対象を持つとは、任意の $X \in B$ に対して、$S$-単射的な $I$ と $S$-単射 $X \to I$ が存在することをいう

$(B, S)$ が Frobenius 圏とは、充分 $S$-射影的対象と $S$-単射的対象を持ち、$S$-射影的なことと $S$-単射的なことが同値になることをいう

# $R\text{--}\mathrm{Mod}$ が Frobenius 圏になる例

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E5%AF%BE%E7%A7%B0%E4%BB%A3%E6%95%B0

この節では、単位的な環を考える

半単純環 $R$ に対して、$R\text{--}\mathrm{Mod}$ は Frobenius 圏

任意の短完全列が分裂することから従う

体 $K$ 上の有限次元代数 $A$ が Frobenius とは、非退化双線形形式 $(-, -): A \times A \to K$ で結合的なものを持つことをいう。さらに $(-, -)$ が対称なら、対称代数という

$K$: 体
$G$: 有限群
$K[G]$ は対称代数

$K$: 体
$n \ge 1$
$A \coloneqq K[x] / (x^n)$
$(f, g)$ を $fg$ の $x^{n - 1}$ の係数で定めれば、対称代数になる

体 $K$ 上の有限次元 Frobenius 代数 $A$ に対して、$A\text{--}\mathrm{Mod}$ は Frobenius 圏

[射影加群は単射的]
自由加群が単射的なことを示せば良い。自由加群は $K$ 線形空間 $V$ を用いて、$A \otimes_K V$ と表せる。$\mathrm{Hom}_K(A, V)$ は $af \coloneqq f(- \cdot a)$ で左 $A$ 加群になる。$A$ 加群の準同型 $A \otimes_K V \ni a \otimes v \mapsto (-, a)v \in \mathrm{Hom}_K(A, V)$ があるが、$\mathrm{Hom}_K(A, V) \simeq \mathrm{Hom}_K(A, K) \otimes_K V$ だから同型。よって、$\mathrm{Hom}_K(A, V)$ が単射的を示せば良い。$A\text{--}\mathrm{Mod}$ から $\mathsf{Ab}$ への関手として、$\mathrm{Hom}_A(-, \mathrm{Hom}_K(A, V)) \simeq \mathrm{Hom}_K(-, V)$。右辺は完全関手だから、$\mathrm{Hom}_K(A, V)$ は単射的

[単射加群は射影的]
$I$ を単射加群とする。$I \ni x \mapsto (a \mapsto ax) \in \mathrm{Hom}_K(A, I)$ は $A$ 加群の準同型で単射。よって、$I$ は自由加群 $\mathrm{Hom}_K(A, I) \simeq A \otimes_K I$ の直和因子

# $T(A)$

$K$: 体
$A$: 有限次元 $K$ 代数
$Q \coloneqq \mathrm{Hom}_K(A, K)$
$Q$ は $aqb \coloneqq q(b \cdot - \cdot a)$ で両側 $A$ 加群
$K$ 線形空間として $T(A) \coloneqq A \oplus Q$ とし、積を

$$
(a, q)(a', q') \coloneqq (aa', aq' + qa')
$$

で定めれば、$T(A)$ は $K$ 代数になる。$K$ 線形写像 $\lambda: T(A) \ni (a, q) \mapsto q(1) \in K$ を用いて

$$
((a, q), (a', q')) \coloneqq \lambda((a, q)(a', q'))
$$

と定義すれば、$((a, q), (a', q')) = q'(a) + q(a')$ だから、$T(A)$ は対称代数になる

# $C^\star(A)$

$A$: 加法圏
$\star \in \{ b, -, +, \sqcup \}$
$C^\star(A)$ も加法圏。$k$ シフトでは微分に符号 $(-1)^k$ を入れることに注意

$S$ を $C^\star(A)$ の kernel-cokernel pair で各次数で分裂するものたちとする

$(C^\star(A), S)$ は Frobenius 圏

Exact category になることは容易。$C \in A$ に対して、$I^k(C) \coloneqq (\cdots \to 0 \to \overset{k - 1}{C} = \overset{k}{C} \to 0 \to \cdots)$ とする。$C^\star(A)$ から $\mathsf{Ab}$ への関手として、$\mathrm{Hom}_{C^\star(A)}(I^k(C), -) \simeq \mathrm{Hom}_A(C, -^{k - 1})$, $\mathrm{Hom}_{C^\star(A)}(-, I^k(C)) \simeq \mathrm{Hom}_A(-^k, C)$。右辺は共に $S$-完全関手だから、$I^k(C)$ は $S$-射影的かつ $S$-単射的。$X \in C^\star(A)$ に対して

$$
I(X) \coloneqq \bigoplus_n I^n(X^n) \in C^\star(A)
$$

とすれば、$I(X)$ も $S$-射影的かつ $S$-単射的。$S$-完全列

$$
X \xrightarrow{a} I(X) \xrightarrow{b} X[1]
$$

が構成できる。$a^n: X^n \xrightarrow{\begin{pmatrix} 1 \\ d_X^n \end{pmatrix}} X^n \oplus X^{n + 1}$, $b^n: X^n \oplus X^{n + 1} \xrightarrow{(-d_X^n, 1)} X^{n + 1}$ とすれば良い。よって、充分 $S$-射影的対象と $S$-単射的対象を持つことは明らか。また、$P \in C^\star(A)$ が $S$-射影的ならば、$P$ は $I(P)[-1]$ の直和因子だから、$S$-単射的。同様に、$I \in C^\star(A)$ が $S$-単射的ならば、$I$ は $I(I)$ の直和因子だから、$S$-射影的

$X \in C^\star(A)$ に対して、以下は同値

(1) $X$ は $S$-射影的
(2) $X$ は $S$-単射的
(3) $X \sim 0$。つまり、$h^n: X^n \to X^{n - 1}$ が存在して、$dh + hd = 1$

(1) $\Leftrightarrow$ (2) は示した

(2) $\Rightarrow$ (3)
$I^k(C) \sim 0$ であり、$I(Y) \sim 0$。$X$ は $I(X)$ の直和因子だから、$X \sim 0$

(3) $\Rightarrow$ (2)
$(dh, h)$ を考えれば、$X \to I(X) \to X[1]$ は左分裂する

# 安定圏

$(B, S)$: Frobenius 圏

$X, Y \in B$ に対して、$I(X, Y) \subset \mathrm{Hom}_B(X, Y)$ を $S$-単射的対象を経由するもの全体とする。$I(X, Y)$ は両側イデアル

加法圏 $\underline{B}$ を、対象は $B$ と同じで $\mathrm{Hom}_{\underline{B}}(X, Y) \coloneqq \mathrm{Hom}_B(X, Y) / I(X, Y)$ となるように定義する

[Lem]
$X \xrightarrow{i} P \xrightarrow{p} Z$, $X' \xrightarrow{i'} Y' \xrightarrow{p'} Z'$ は $S$-完全列で、$P$ は $S$-射影的とする。$f: Z \to Z'$ とすると

$$
\begin{array}{ccccc}
  X &\to& P &\to& Z \\
  \downarrow{\scriptsize{b}} && \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{f}} \\
  X' &\to& Y' &\to& Z'
\end{array}
$$

と延長できるが、$\underline{b}$ は延長の仕方に依らない

$f = 0$ ならば、$\underline{b} = 0$ を示せば良い。$p'a = 0$ だから、$h: P \to X'$ が存在して、$a = i'h$。よって、$i'b = ai = i'hi$。$i'$ は単射だから、$b = hi$

$X \xrightarrow{i} I \xrightarrow{p} Z$, $X' \xrightarrow{i'} Y' \xrightarrow{p'} Z'$ は $S$-完全列で、$I$ は $S$-単射的とする。$f: X' \to X$ とすると

$$
\begin{array}{ccccc}
  X &\to& I &\to& Z \\
  \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{a}} && \uparrow{\scriptsize{b}} \\
  X' &\to& Y' &\to& Z'
\end{array}
$$

と延長できるが、$\underline{b}$ は延長の仕方に依らない

$(B, S)$ は充分 $S$-単射的対象を持つから、各 $X \in B$ に対して、$S$-単射的対象 $I_X$ と $S$-完全列 $X \to I_X \to TX$ を固定する。各 $f: X \to Y$ に対して

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{f}} && \downarrow && \downarrow{\scriptsize{Tf}} \\
  Y &\to& I_Y &\to& TY
\end{array}
$$

を選ぶ。$\underline{Tf}$ は ($X \to I_X \to TX$, $Y \to I_Y \to TY$ の固定の仕方と) $f$ にしか依らない。よって、加法的関手 $T: B \to \underline{B}$ ができる。さらに、$I$ が $S$-単射的ならば、$TI$ も $S$-単射的だから、加法的関手 $T: \underline{B} \to \underline{B}$ が誘導される

$(B, S)$ は充分 $S$-射影的対象を持つから、同様にして、加法的関手 $T^{-1}: \underline{B} \to \underline{B}$ が誘導される。$T$ は加法圏の圏同値であり、$T^{-1}$ は $T$ の逆関手

$f: X \to Y$ に対して、pushout を考えると、行が $S$-完全な図式ができる

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{f}} && \downarrow && \parallel \\
  Y &\to& C_f &\to& TX
\end{array}
$$

$\underline{B}$ の三角で $X \to Y \to C_f \to TX$ と $\underline{B}$ 内で同型なものを特三角と定義する

$\underline{B}$ は三角圏

射のラベルを、$X \xrightarrow{i_X} I_X \xrightarrow{p_X} TX$

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{j_f}} && \parallel \\
  Y &\xrightarrow{i_f}& C_f &\xrightarrow{p_f}& TX
\end{array}
$$

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{I_f}} && \downarrow{\scriptsize{Tf}} \\
  Y &\to& I_Y &\to& TY
\end{array}
$$

とする。$C_f$ の普遍性から、$c_f: C_f \to TY$ が誘導される

(TR1)
$X = X$ から特三角 $X = X \to I_X \to TX$ ができる。この特三角と $X = X \to 0 \to TX$ は $\underline{B}$ 内で同型

(TR3)

$$
\begin{array}{ccccccc}
  X &\xrightarrow{f}& Y &\to& C_f &\to& TX \\
  \downarrow{\scriptsize{\alpha}} && \downarrow{\scriptsize{\beta}} &&&& \\
  X' &\xrightarrow{f'}& Y' &\to& C_{f'} &\to& TX'
\end{array}
$$

が $\underline{\beta}\underline{f} = \underline{f'}\underline{\alpha}$ を満たせば、$\underline{B}$ 内で延長できることを示せば良い。まず、$\beta f = f'\alpha$ の場合に、$B$ 内で延長できることを示す。図式

$$
\begin{array}{ccccccc}
  Y && \to && C_f && \\
  & \nwarrow{\scriptsize{f}} &&& \uparrow & \searrow & \\
  && X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{\beta}} && \downarrow{\scriptsize{\alpha}} && \downarrow && \downarrow \\
  && X' &\to& I_{X'} &\to& TX' \\
  & \swarrow{\scriptsize{f'}} &&& \downarrow & \nearrow & \\
  Y' && \to && C_{f'} &&
\end{array}
$$

を追えばわかる。一般の場合を示す。$s: X \to I$, $t: I \to Y'$ が存在して、$\beta f - f'\alpha = ts$。$\tilde{f} \coloneqq \begin{pmatrix} f \\ s \end{pmatrix}: X \to Y \oplus I$, $\tilde{\beta} \coloneqq (\beta, -t): Y \oplus I \to Y'$ とすれば

$$
\begin{array}{ccccccc}
  X &\xrightarrow{\tilde{f}}& Y \oplus I &\to& C_{\tilde{f}} &\to& TX \\
  \downarrow{\scriptsize{\alpha}} && \downarrow{\scriptsize{\tilde{\beta}}} &&&& \\
  X' &\xrightarrow{f'}& Y' &\to& C_{f'} &\to& TX'
\end{array}
$$

は $B$ 内で可換

$$
\begin{array}{ccc}
  X &\to& I_X \\
  & \searrow & \downarrow{\scriptsize{u}} \\
  && I
\end{array}
$$

と分解できる

$$
\begin{aligned}
  C_{\tilde{f}} &= (Y \oplus I \oplus I_X) / \{ (-f(x), -s(x), i_X(x)) \mid x \in X \} \\
  &= (Y \oplus I \oplus I_X) / \{ (-f(x), -u(i(x)), i_X(x)) \mid x \in X \} \\
  &\simeq (Y \oplus I \oplus I_X) / \{ (-f(x), 0, i_X(x)) \mid x \in X \} \\
  &\simeq C_f \oplus I
\end{aligned}
$$

だから

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow{\scriptsize{\tilde{f}}} && \downarrow{\scriptsize{\begin{pmatrix}
    j_f \\
    u
  \end{pmatrix}}} && \parallel \\
  Y \oplus I &\xrightarrow{\begin{pmatrix}
    i_f & 0 \\
    0 & 1
  \end{pmatrix}}& C_f \oplus I \simeq C_{f'} &\xrightarrow{(p_f, 0)}& TX
\end{array}
$$

よって、最初の場合に帰着される

(TR2')
$f: X \to Y$ とする。$Y \xrightarrow{i_f} C_f \to TX \xrightarrow{-Tf} TY$ が特三角を示せば良い

$$
\begin{aligned}
  C_{i_f} &\simeq ((Y \oplus I_X) / \{ (-f(x), i_X(x)) \mid x \in X \} \oplus I_Y) / \{ (y, 0, -i_Y(y)) \mid y \in Y \} \\
  &\simeq ((Y \oplus I_Y) / \{ (y, -i_Y(y)) \mid y \in Y \} \oplus I_X) / \{ (-f(x), 0, i_X(x)) \mid x \in X \} \\
  &\simeq ((Y \oplus I_Y) / \{ (y, 0) \mid y \in Y \} \oplus I_X) / \{ (-f(x), -i_Y(f(x)), i_X(x)) \mid x \in X \} \\
  &\simeq (I_Y \oplus I_X) / \{ (-I_f(i_X(x)), i_X(x)) \mid x \in X \} \\
  &\simeq (I_Y \oplus I_X) / \{ (0, i_X(x)) \mid x \in X \} \\
  &\simeq TX \oplus I_Y
\end{aligned}
$$

$$
\begin{array}{ccccc}
  Y &\to& I_Y &\to& TY \\
  \downarrow{\scriptsize{i_f}} && \downarrow && \parallel \\
  C_f &\xrightarrow{\begin{pmatrix}
    p_f \\
    c_f
  \end{pmatrix}}& TX \oplus I_Y \simeq C_{i_f} &\xrightarrow{(-Tf, p_Y)}& TY
\end{array}
$$

(MV)
$f: X \to Y$, $g: Y \to Z$ とする

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& C_f &\to& TX \\
  \parallel && \downarrow && \downarrow{\scriptsize{t}} && \parallel \\
  X &\xrightarrow{gf}& Z &\to& C_{gf} &\to& TX
\end{array}
$$

$h \coloneqq (g, i_f): Y \to Z \oplus C_f$ とする

$$
\begin{aligned}
  C_h &\simeq ((Y \oplus I_X) / \{ (-f(x), i_X(x)) \mid x \in X \} \oplus Z \oplus I_Y) / \{ (y, 0, g(y), -i_Y(y)) \mid y \in Y \} \\
  &\simeq ((Y \oplus Z \oplus I_Y) / \{ (y, g(y), -i_Y(y)) \mid y \in Y \} \oplus I_X) / \{ (-f(x), 0, 0, i_X(x)) \mid x \in X \} \\
  &\simeq ((Y \oplus Z \oplus I_Y) / \{ (y, 0, 0) \mid y \in Y \} \oplus I_X) / \{ (-f(x), g(f(x)), -i_Y(f(x)), i_X(x)) \mid x \in X \} \\
  &\simeq (Z \oplus I_Y \oplus I_X) / \{ (g(f(x)), -I_f(i_X(x)), i_X(x)) \mid x \in X \} \\
  &\simeq (Z \oplus I_Y \oplus I_X) / \{ (g(f(x)), 0, i_X(x)) \mid x \in X \} \\
  &\simeq (Z \oplus I_Y \oplus I_X) / \{ (g(f(x)), 0, -i_X(x)) \mid x \in X \} \quad (I_X \text{ だけ反転}) \\
  &\simeq C_{gf} \oplus I_Y
\end{aligned}
$$

$$
\begin{array}{ccccc}
  Y &\to& I_Y &\to& TY \\
  \downarrow{\scriptsize{h}} && \downarrow && \parallel \\
  Z \oplus C_f &\xrightarrow{\begin{pmatrix}
    i_{gf} & -t \\
    0 & c_f
  \end{pmatrix}}& C_{gf} \oplus I_Y &\xrightarrow{(Tf \circ p_{gf}, p_Y)}& TY
\end{array}
$$

最後に、$Tf \circ p_{gf} \circ t = p_Y \circ c_f$ だけ示しておく。$C_f$ の普遍性から、$Y \to C_f \to TX \to TY$ と $Y \to I_Y \to TY$ が一致すれば良いが、共に $0$

# $K^\star(A)$

https://zenn.dev/link/comments/a5dfad008452a6

$A$: 加法圏
$\star \in \{ b, -, +, \sqcup \}$
$(C^\star(A), S)$ は Frobenius 圏だった

$f: X \to Y$ に対して
$f \in I(X, Y)$ $\Leftrightarrow$ $f \sim 0$ ($h^n: X^n \to Y^{n - 1}$ が存在して $dh + hd = f$)

$\Rightarrow$
$f$ は $X \xrightarrow{a} I \xrightarrow{b} Y$ と表せる。$f = b \circ \mathrm{id}_I \circ a \sim b \circ 0 \circ a = 0$

$\Leftarrow$
$I(X) \to Y$ を $X^n \oplus X^{n + 1} \xrightarrow{(dh, h)} Y_n$ で定めれば、$f$ は $X \to I(X) \to Y$ と一致する

よって、圏として $\underline{C^\star(A)} = K^\star(A)$

$X \to I(X) \to X[1]$ は $S$-完全だから、シフトは整合的

$f: X \to Y$ とする

$$
\begin{array}{ccccc}
  X &\to& I(X) = X_\cdot \oplus X_{\cdot + 1} &\to& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{\begin{pmatrix}
    -d & 1 \\
    f & 0
  \end{pmatrix}}} && \parallel \\
  Y &\to& C_f = X_{\cdot + 1} \oplus Y_\cdot &\to& X[1]
\end{array}
$$

$C_f$ の微分は $\begin{pmatrix} -d & 0 \\ f & d \end{pmatrix}: X_{\cdot + 1} \oplus Y_\cdot \to X_{\cdot + 2} \oplus Y_{\cdot + 1}$ だから、$C_f$ と $\mathrm{cone}(f)$ は整合的。よって、三角圏として $\underline{C^\star(A)} = K^\star(A)$

# $S$-完全列から誘導される特三角

$(B, S)$: Frobenius 圏

$X \xrightarrow{f} Y \xrightarrow{g} Z$: $S$-完全列
$I_X$ は $S$-単射的だから

$$
\begin{array}{ccccc}
  X &\to& Y &\to& Z \\
  \parallel && \downarrow{\scriptsize{h}} && \downarrow{\scriptsize{w}} \\
  X &\to& I_X &\to& TX
\end{array}
$$

が誘導されるが、$X \to Y \to Z \xrightarrow{-w} TX$ は特三角

$$
\begin{aligned}
  C_f &\simeq Y \oplus I_X / \{ (f(x), -i_X(x)) \mid x \in X \} \\
  &\simeq Y \oplus I_X / \{ (f(x), -h(f(x))) \mid x \in X \} \\
  &\simeq Y \oplus I_X / \{ (f(x), 0) \mid x \in X \} \\
  &\simeq Z \oplus I_X
\end{aligned}
$$

$$
\begin{array}{ccccc}
  X &\to& I_X &\to& TX \\
  \downarrow && \downarrow && \parallel \\
  Y &\xrightarrow{\begin{pmatrix}
    g \\
    h
  \end{pmatrix}}& C_f \simeq Z \oplus I_X &\xrightarrow{(-w, p_X)}& TX
\end{array}
$$

# 完全関手

$(B, S), (B', S')$: Exact category
加法的関手 $F: B \to B'$ が完全とは、$X \to Y \to Z$ が $S$-完全ならば $F(X) \to F(Y) \to F(Z)$ も $S'$-完全になることをいう

$(B, S), (B', S')$: Frobenius 圏
$F: B \to B'$ は完全関手で、$S$-単射的対象を $S'$-単射的対象に写すとする。加法的関手 $\underline{F}: \underline{B} \to \underline{B}'$ が誘導されるが、標準的な自然同型 $\underline{F} \circ T \xrightarrow{\sim} T' \circ \underline{F}$ が存在して、$\underline{F}$ は三角関手になる

[Lem]
$(B, S)$: Exact category

$$
\begin{array}{ccccc}
  X &\to& Y &\to& Z \\
  \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{b}} && \downarrow{\scriptsize{c}} \\
  X' &\to& Y' &\to& Z'
\end{array}
$$

は行が $S$-完全だとする。$a, b, c$ のうち 2 つが同型ならば、残りの 1 つも同型

$a, c$ が同型ならば、$b$ も同型を示せば良い。上の行が $S$-完全かつ $i'$ が $p'$ の kernel に一致する図式

$$
\begin{array}{ccccc}
  X &\xrightarrow{i}& Y &\xrightarrow{p}& Z \\
  \parallel && \downarrow{\scriptsize{b}} && \parallel \\
  X &\xrightarrow{i'}& Y' &\xrightarrow{p'}& Z
\end{array}
$$

に対して、$b$ が同型を示す。加群での証明を書き直す。$p$ は $S$-全射だから、$E \coloneqq Y' \times_Z Y$ が存在して、$E \to Y'$ は $S$-全射

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{0}} && \downarrow \\
  Y' &\to& Z
\end{array}
$$

だから、$E$ の普遍性から $s: X \to E$ がある。$X \xrightarrow{s} E$ は $E \to Y'$ の kernel に一致する。$E \to Y'$ は $S$-全射だから、$X \xrightarrow{s} E \to Y'$ は kernel-cokernel pair

$E \xrightarrow{\mathrm{pr}_{Y'} - b \circ \mathrm{pr}_Y} Y' \to Z$ は $0$ だから、$X$ の普遍性から $r: E \to X$ がある。$X \xrightarrow{s} E \xrightarrow{\mathrm{pr}_Y + i \circ r} Y$ は $0$ を示す。$r \circ s = -1$ を示せば良い。$i'$ は単射だから

$$
i' \circ r \circ s = (\mathrm{pr}_{Y'} - b \circ \mathrm{pr}_Y) \circ s = -i'
$$

から従う。よって、$Y'$ の普遍性から $c: Y' \to Y$ がある。$b \circ c = 1$ は、$\mathrm{pr}_{Y'}: E \to Y'$ が全射だから

$$
\begin{aligned}
  b \circ c \circ \mathrm{pr}_{Y'} &= b \circ (\mathrm{pr}_Y + i \circ r) \\
  &= b \circ \mathrm{pr}_Y + i' \circ r \\
  &= b \circ \mathrm{pr}_Y + (\mathrm{pr}_{Y'} - b \circ \mathrm{pr}_Y) \\
  &= \mathrm{pr}_{Y'}
\end{aligned}
$$

から従う。最後に、$c \circ b = 1$ を示す

$$
\begin{array}{ccc}
  Y &=& Y \\
  \downarrow && \downarrow \\
  Y' &\to& Z
\end{array}
$$

だから、$E$ の普遍性から $v: Y \to E$ がある

$$
c \circ b = c \circ \mathrm{pr}_{Y'} \circ v = (\mathrm{pr}_Y + i \circ r) \circ v = 1 + i \circ r \circ v
$$

よって、$r \circ v = 0$ を示せば良い。$i'$ は単射だから

$$
i' \circ r \circ v = (\mathrm{pr}_{Y'} - b \circ \mathrm{pr}_Y) \circ v = b - b = 0
$$

から従う

[Lem]
$(B, S)$: Exact category
$X \xrightarrow{i} Y$: $S$-単射

可換図式

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{g}} \\
  A &\xrightarrow{j}& E
\end{array}
$$

に対して、以下は同値

(1) $E$ が pushout
(2) $X \to A \oplus Y \xrightarrow{(j, -g)} E$ が $S$-完全
(3) $E$ が pushout かつ $X$ が pullback
(4) 行が $S$-完全な図式

$$
\begin{array}{ccccc}
  X &\to& Y &\to& Z \\
  \downarrow && \downarrow && \parallel \\
  A &\to& E &\to& Z
\end{array}
$$

に延長できる

$X \to Y \to Z$ は $S$-完全とする

[(1) $\Rightarrow$ (2)]
まず、$X \to A \oplus Y \xrightarrow{(j, -g)} E$ で $E$ が cokernel になることは容易。よって、$X \to A \oplus Y$ が $S$-単射になることを示せば良い。$X \to A \oplus Y$ を $X \xrightarrow{\begin{pmatrix} f \\ 1 \end{pmatrix}} A \oplus X \xrightarrow{\begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}} A \oplus Y$ と分解する

$$
\begin{array}{ccc}
  A &=& A \\
  \downarrow{\scriptsize{0}} && \downarrow \\
  X &\xrightarrow{\begin{pmatrix}
    0 \\
    1
  \end{pmatrix}}& A \oplus X
\end{array}
$$

は pushout だから、$X \xrightarrow{\begin{pmatrix} 0 \\ 1 \end{pmatrix}} A \oplus X \xrightarrow{(1, 0)} A$ は $S$-完全列

$$
\begin{array}{ccccc}
  X &\xrightarrow{\begin{pmatrix}
    0 \\
    1
  \end{pmatrix}}& A \oplus X &\xrightarrow{(1, 0)}& A \\
  \parallel && \downarrow{\scriptsize{\begin{pmatrix}
    1 & f \\
    0 & 1
  \end{pmatrix}}} && \parallel \\
  X &\xrightarrow{\begin{pmatrix}
    f \\
    1
  \end{pmatrix}}& A \oplus X &\xrightarrow{(1, -f)}& A
\end{array}
$$

は同型だから、$X \xrightarrow{\begin{pmatrix} f \\ 1 \end{pmatrix}} A \oplus X$ は $S$-単射。$A \oplus X \xrightarrow{\begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}} A \oplus Y$ も

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{\begin{pmatrix}
    0 \\
    1
  \end{pmatrix}}} && \downarrow \\
  A \oplus X &\xrightarrow{\begin{pmatrix}
    1 & 0 \\
    0 & i
  \end{pmatrix}}& A \oplus Y
\end{array}
$$

が pushout になることから $S$-単射。$S$-単射の合成は $S$-単射だから、$X \to A \oplus Y$ は $S$-単射

[(2) $\Rightarrow$ (3)]
$X \to A \oplus Y \xrightarrow{(j, -g)} E$ が kernel-cokernel pair なことから従う

[(3) $\Rightarrow$ (1)]
明らか

[(1) $\Rightarrow$ (4)]

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow && \downarrow \\
  A &\xrightarrow{0}& Z
\end{array}
$$

だから、$E$ の普遍性から $E \to Z$ がある。$Z, E$ の普遍性から、$E \to Z$ は $A \to E$ の kernel と一致することがわかる。$A \to E$ は $S$-単射だから、$A \to E \to Z$ は $S$-完全列

[(4) $\Rightarrow$ (1)]

$$
\begin{array}{ccccc}
  A &\to& A \oplus_X Y &\to& Z \\
  \parallel && \downarrow && \parallel \\
  A &\to& E &\to& Z
\end{array}
$$

だから、5 lemma から従う

# 導来圏

https://zenn.dev/link/comments/f778090281ce66

$A$: Abel 圏

$I \in K^\star(A)$ が $K$-injective とは、任意の acyclic (= 完全) な $N \in K^\star(A)$ に対して、$\mathrm{Hom}_{K^\star(A)}(N, I) = 0$ が成り立つことをいう。$P \in K^\star(A)$ が $K$-projective とは、任意の acyclic な $N \in K^\star(A)$ に対して、$\mathrm{Hom}_{K^\star(A)}(P, N) = 0$ が成り立つことをいう

$I \in K^\star(A)$ が $K$-injective なことと、任意の $M \in K^\star(A)$ に対して

$$
\mathrm{Hom}_{K^\star(A)}(M, I) \to \mathrm{Hom}_{D^\star(A)}(M, I)
$$

が同型なことは同値

$K^\star(A)_\mathrm{inj} \subset K^\star(A)$ を $K$-injective な対象からなる充満部分圏とする。$K^\star(A)_\mathrm{inj} \subset K^\star(A)$ は充満三角部分圏であり、$K^\star(A)_\mathrm{inj} \to D^\star(A)$ は忠実充満な三角関手

$I \in K^\star(A)$ が下に有界で、単射的対象からなるならば、$K$-injective。また、$P \in K^\star(A)$ が上に有界で、射影的対象からなるならば、$K$-projective

$K^\star(A)$ が充分 $K$-injective な対象を持つとは、任意の $M \in K^\star(A)$ に対して、$K$-injective な対象 $I \in K^\star(A)$ と擬同型 $M \to I$ が存在することをいう。$K^\star(A)$ が充分 $K$-injective な対象を持てば、$K^\star(A)_\mathrm{inj} \to D^\star(A)$ は三角圏の圏同値。$A$ が充分単射的対象を持てば、任意の $M \in K^+(A)$ に対して、単射的対象からなる $I \in K^+(A)$ と擬同型 $M \to I$ が存在する。特に、$K^+(A)$ は充分 $K$-injective な対象を持つ

$K^\star(A)$ は充分 $K$-injective な対象を持つとする。三角関手 $K^\star(A) \to E$ に対して、三角関手 $RF: D^\star(A) \to E$ と三角関手の自然変換 $\theta: F \to RF \circ Q$ で普遍的なものが存在する。ただし、$Q: K^\star(A) \to D^\star(A)$

任意の $M \in K^\star(A)$ に対して、$K$-injective な対象 $I(M) \in K^\star(A)$ と擬同型 $\iota(M): M \to I(M)$ を固定する。Resolution functor $I: K^\star(A) \to K^\star(A)_\mathrm{inj}$ は三角関手であり、$\iota$ は $\mathrm{id}_{K^\star(A)}$ から $K^\star(A) \xrightarrow{I} K^\star(A)_\mathrm{inj} \subset K^\star(A)$ への三角関手の自然変換。$I$ は擬同型を同型に写すから、三角関手 $\tilde{I}: D^\star(A) \to K^\star(A)_\mathrm{inj}$ が誘導される。$\tilde{I}$ は $K^\star(A)_\mathrm{inj} \subset K^\star(A) \to D^\star(A)$ の逆関手。$RF$ を $D^\star(A) \xrightarrow{\tilde{I}} K^\star(A)_\mathrm{inj} \subset K^\star(A) \to E$ で定義し、$\theta = F\iota$ とすれば良い

# 単射的対象からなるが $K$-injective でない複体の例

$k$: 体
$A = k[x] / (x^2)$ は有限次元 Frobenius $k$ 代数

$$
N \coloneqq (\cdots \xrightarrow{x \cdot} A \xrightarrow{x \cdot} A \xrightarrow{x \cdot} \cdots) \in K(A)
$$

は単射的かつ射影的な対象からなる acyclic な複体。$\mathrm{id}_N \not\sim 0$ だから $\mathrm{Hom}_{K(A)}(N, N) \ne 0$。よって、$N$ は $K$-injective でも $K$-projective でもない

# 短完全列から誘導される特三角

https://zenn.dev/link/comments/0519ac1d2cb350

$A$: Abel 圏
$A$ が充分単射的対象を持つことや充分射影的対象を持つことは適宜仮定する

$0 \to L \xrightarrow{\alpha} M \to N \to 0$: $C(A)$ の短完全列
$q: \mathrm{cone}(\alpha) \to N$ を

$$
\mathrm{cone}(\alpha)^\cdot = M^\cdot \oplus L^{\cdot + 1} \to M^\cdot \to N^\cdot
$$

で定義する。蛇の補題のような議論で $q$ が擬同型なことがわかる。よって

$$
L \to M \to N \xrightarrow{\delta \coloneqq Q(\mathrm{cone}(\alpha) \to L[1])Q(q)^{-1}} L[1]
$$

は $D(A)$ の特三角。$\delta$ は $H^\cdot(\delta): H^\cdot(N) \to H^{\cdot + 1}(L)$ を誘導するが、通常の長完全列の連結準同型の $-1$ 倍に一致する

$X, Y \in K(A)$
$X$ は上に有界とし、$K$-projective な $P$ と擬同型 $P \to X$ をとる

$$
\begin{aligned}
  \mathrm{Hom}_{D(A)}(X, Y[i]) &\simeq \mathrm{Hom}_{D(A)}(P, Y[i]) \\
  &\simeq \mathrm{Hom}_{K(A)}(P, Y[i]) \\
  &\simeq H^0(\mathrm{Hom}^\cdot_A(P, Y[i])) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_A(P, Y)) \\
  &\simeq \mathrm{Ext}_A^i(X, Y)
\end{aligned}
$$

$N, L \in A$
集合 $E(N, L)$ を $E(N, L) \coloneqq \{ 0 \to L \to M \to N \to 0 \} / \sim$ で定義する

$$
\Phi: E(N, L) \to \mathrm{Hom}_{D(A)}(N, L[1]) \simeq \mathrm{Ext}_A^1(N, L)
$$

は同型

$\Psi: \mathrm{Hom}_{D(A)}(N, L[1]) \to E(N, L)$ を定義する。$w \in \mathrm{Hom}_{D(A)}(N, L[1])$ とする。特三角 $L \to M \to N \xrightarrow{w} L[1]$ に延長できる。$H^0(-)$ を取れば、$\Psi(w) \coloneqq (0 \to L \to H^0(M) \to N \to 0)$ ができる。$\Psi \circ \Phi = 1$ は明らか。$\Phi \circ \Psi = 1$ は $A$ とコホモロジーが $0$ 次に集中した複体のなす $D(A)$ の充満部分圏が圏同値なことから従う

# Krull–Schmidt 圏

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#krull%E2%80%93schmidt-%E3%81%AE%E5%AE%9A%E7%90%86

加法圏 $A$ が Krull–Schmidt 圏とは、任意の $X \in A$ が分解 $X = X_1 \oplus \cdots \oplus X_n$ で $\mathrm{End}_A(X_i)$ が局所環になるものを持つことをいう

$X$ が直既約 $\Leftrightarrow$ $\mathrm{End}_A(X)$ が局所環
$\Leftarrow$ は任意の加法圏で成り立つことに注意

[Krull–Schmidt–Azumaya の定理]
$A$: 加法圏
$M \in A$

$$
M = N_1 \oplus \cdots \oplus N_n = L_1 \oplus \cdots \oplus L_l
$$

を有限直和への 2 通りの分解とする。$\mathrm{End}_A(N_i), \mathrm{End}_A(L_j)$ が局所環とすると、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}
$$

単なる同型ではなく $M$ での内部直和として等号で成り立つことに注意する

$R \coloneqq \mathrm{End}_A(M)$ とする。加法的関手 $F \coloneqq \mathrm{Hom}(M, -): A \to \mathrm{Mod}\text{--}R$ を考える。$X, Y \in A$ に対して、$X$ が $M$ の直和因子ならば

$$
F: \mathrm{Hom}_A(X, Y) \to \mathrm{Hom}_R(F(X), F(Y))
$$

は全単射を示す。$i: X \to M$, $p: M \to X$ とする。$F(f)(p) \circ i = f$ だから単射。また、任意の $\varphi \in \mathrm{Hom}_R(F(X), F(Y))$ に対して、$\varphi(p) \circ i: X \to Y$ を考えれば、任意の $a: M \to X$ に対して

$$
F(\varphi(p) \circ i)(a) = \varphi(p) \circ (i \circ a) = \varphi(p \circ i \circ a) = \varphi(a)
$$

$\mathrm{End}_R(F(N_i)) \simeq \mathrm{End}_A(N_i), \mathrm{End}_R(F(L_j)) \simeq \mathrm{End}_A(L_j)$ は局所環。$R$ 加群に関する Krull–Schmidt–Azumaya の定理から、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
F(M) = F(N_1) \oplus \cdots \oplus F(N_i) \oplus F(L_{\sigma(i + 1)}) \oplus \cdots \oplus F(L_{\sigma(n)})
$$

よって、$M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}$

Krull–Schmidt 圏において、直既約分解の一意性が成り立つ

$k$: 体
$k$ 線形圏 $C$ が Hom-finite とは、任意の $X, Y \in C$ に対して、$\mathrm{dim}_k \mathrm{Hom}_C(X, Y) < \infty$ が成り立つことをいう

Hom-finite な $k$ 線形圏 $C$ に対して、直既約な $X \in C$ の $\mathrm{End}_C(X)$ が局所環ならば、Krull–Schmidt 圏

任意の $M \in C$ が直既約分解を持つことを示せば良い。$\mathrm{dim}_k \mathrm{End}_C(X)$ に関する帰納法を使えば良い

$0$ でない左 Artin 環 $R$ の冪等元が $0$ と $1$ のみならば、$R$ は局所環

${}_RR$ は長さ有限かつ直既約だから、$\mathrm{End}_R({}_RR) \simeq R^\mathrm{op}$ は局所環

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$K^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏

Hom-finite なことは明らか。$X \in K^b(A\text{--}\mathrm{mod})$ は直既約とする。$\bar{e} \in \mathrm{End}_{K^b(A\text{--}\mathrm{mod})}(X) = \mathrm{End}_{C^b(A\text{--}\mathrm{mod})}(X) / \sim$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E7%9B%B4%E6%97%A2%E7%B4%84%E5%8A%A0%E7%BE%A4

Fitting lemma から、$C^b(A\text{--}\mathrm{mod})$ 内で $X = \mathrm{Im}(e^n) \oplus \mathrm{Ker}(e^n)$。$X$ は $K^b(A\text{--}\mathrm{mod})$ 内で直既約だから、$\bar{e}$ は同型または $0$

と同様の証明で $\mathrm{End}_{K^b(A\text{--}\mathrm{mod})}(X)$ が局所環になることがわかる

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$D^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏

まず、Hom-finite を示す。$X, Y \in D^b(A\text{--}\mathrm{mod})$ とする。$A\text{--}\mathrm{mod}$ は充分射影的対象を持つから、$K$-projective な $P \in K^-(A\text{--}\mathrm{mod})$ と擬同型 $P \to X$ が存在する。$\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{D^-(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{K^-(A\text{--}\mathrm{mod})}(P, Y)$ から従う

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal とは、$d(M^n) \subset J(A)M^{n + 1}$ が成り立つことと定義する

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal ならば、両側イデアル $I(M) \coloneqq \{ f \sim 0 \} \subset \mathrm{End}_{C(A\text{--}\mathrm{mod})}(M)$ は冪零

$J(A)$ が冪零なことから従う

$P \in C^-(A\text{--}\mathrm{mod})$ は射影加群からなるとする。$J(A)$-minimal な $Q \in C^-(A\text{--}\mathrm{mod})$ と可縮な $N \in C^-(A\text{--}\mathrm{mod})$ が存在して、$P \simeq Q \oplus N$。特に、$Q$ は射影加群からなり、$K^-(A\text{--}\mathrm{mod})$ 内で $P \simeq Q$

$P^n = 0 \ (n > 0)$ として良い。$Q_0 \coloneqq P$ とする。$Q_k \in C^-(A\text{--}\mathrm{mod}) \ (k < 0)$ を

$$
Q_{k + 1} \simeq Q_k \oplus (\cdots 0 \to \overset{k}{N_k} = \overset{k + 1}{N_k} \to 0 \cdots)
$$

かつ $d(Q_k^j) \subset J(A)Q_k^{j + 1} \ (j \ge k)$ が成り立つように構成する。$Q_k \ (k \le 0)$ まで構成できたとする。$Q_k^k = R_1 \oplus \cdots \oplus R_l$ と PIM に分解する。$\bar{d}_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1 / J(A)R_1$ が $0$ でないとする。$R_1 / J(A)R_1$ は単純だから、$\bar{d}_1$ は全射。$d_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1$ とすると、$\mathrm{Im}d_1 + J(A)R_1 = R_1$ だから $R_1 / \mathrm{Im}d_1 = J(A)(R_1 / \mathrm{Im}d_1)$。よって、中山の補題から $R_1 / \mathrm{Im}d_1 = 0$ となり、$d_1: Q_k^{k - 1} \to R_1$ は全射。$R_1$ は射影加群だから、section $s: R_1 \to Q_k^{k - 1}$ が取れる

$$
\begin{aligned}
  Q_k &= (\cdots \to 0 \to \overset{k - 1}{s(R_1)} \xrightarrow{\sim} \overset{k}{d(s(R_1))} \to 0 \to \cdots) \\
  &\qquad \oplus (\cdots \to Q_k^{k - 2} \to \mathrm{Ker}d_1 \to \bigoplus_{i \ne 1} R_i \to Q_k^{k + 1} \to \cdots)
\end{aligned}
$$

この操作を繰り返せば良い

[$D^b(A\text{--}\mathrm{mod})$ が Krull–Schmidt なことの証明]
$X \in D^b$ は直既約とする。$\mathrm{End}_{D^b}(X)$ が局所環を示せば良い。射影加群からなる $P \in C^-$ と擬同型 $P \to X$ をとる。$P$ は $J(A)$-minimal として良い。$P$ は $K^-$ 内で直既約なことを示す。$K^-$ 内で $P = A \oplus B$ とする。ある $N$ が存在して、$A \to \mathrm{smt}^{\ge -N} A$, $B \to \mathrm{smt}^{\ge -N} B$ は擬同型。$X$ は $D^b$ 内で直既約だから、$D^b$ 内で $\mathrm{smt}^{\ge -N} A = 0$ or $\mathrm{smt}^{\ge -N} B = 0$。$\mathrm{smt}^{\ge -N} A = 0$ とする。$A$ は acyclic だが、$K$-projective だから、$\mathrm{Hom}_{K^-}(A, A) = \mathrm{Hom}_{D^-}(A, A) = 0$。よって、$K^-$ 内で $A = 0$。$\mathrm{End}_{D^b}(X) \simeq \mathrm{End}_{D^-}(P) \simeq \mathrm{End}_{K^-}(P)$ が局所環を示せば良い。$\bar{e} \in \mathrm{End}_{K^-}(P) = \mathrm{End}_{C^-}(P) / I(P)$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E5%86%AA%E7%AD%89%E5%85%83

$I(P)$ は冪零な両側イデアルだから、$\bar{e}$ の持ち上げ $e \in \mathrm{End}_{C^-}(P)$ で冪等なものが存在する。$P$ は $K^-$ 内で直既約だから、$\bar{e} = 0$ or $\bar{e} = 1$

[おまけ]
$M \in C(A\text{--}\mathrm{mod})$ は $J(A)$-minimal とする。$f: M \to M$ がホモトピー同値ならば、$f$ は $C(A\text{--}\mathrm{mod})$ の同型

$g: M \to M$ と $u, v \in I(M)$ が存在して、$fg = 1 - u$ かつ $gf = 1 - v$。$u, v$ が冪零なことから従う

# $\mathrm{rad}_A(X, Y)$

$A$: 加法圏

[Lem]
$a: X \to Y$, $b: Y \to X$ に対して、$1 - ab$ が可逆ならば、$1 - ba$ も可逆

$u \coloneqq (1 - ab)^{-1}$ とする。$v \coloneqq 1 + bua$ とすると、$v(1 - ba) = (1 - ba)v = 1$

$X, Y \in A$ に対して

$$
\begin{aligned}
  \mathrm{rad}_A(X, Y) &\coloneqq \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall s \in \mathrm{Hom}_A(Y, X), 1 - sf \text{ が可逆} \} \\
  &= \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall r \in \mathrm{Hom}_A(Y, X), 1 - fr \text{ が可逆} \}
\end{aligned}
$$

と定義する

以下が成り立つ
(A) $\mathrm{rad}_A(X, Y) \subset \mathrm{Hom}_A(X, Y)$ は部分群
(B) $f \in \mathrm{rad}_A(X, Y)$, $g: X' \to X$, $h: Y \to Y'$ とすると、$hfg \in \mathrm{rad}_A(X', Y')$
(C) $f \in \mathrm{Hom}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ に対して、$f \in \mathrm{rad}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ $\Leftrightarrow$ $f_{ij} \in \mathrm{rad}_A(Y_j, X_i)$

(A) $f_1, f_2 \in \mathrm{rad}_A(X, Y)$ とすると、任意の $s: Y \to X$ に対して

$$
1 - s(f_1 + f_2) = (1 - sf_1)(1 - (1 - sf_1)^{-1}sf_2)
$$

${}$(B) 任意の $s: Y' \to X'$ に対して、$1 - shfg$ が可逆 $\Leftrightarrow$ $1 - gshf$ が可逆

(C) (A), (B) から従う

以降、$A$ は Krull–Schmidt 圏とする

$X, Y \in A$ が直既約ならば

$$
\mathrm{rad}_A(X, Y) = \{ f \in \mathrm{Hom}_A(X, Y) \mid f \text{ は同型でない} \}
$$

$f \in \mathrm{Hom}_A(X, Y)$ が同型ならば、$f \not\in \mathrm{rad}_A(X, Y)$。$f \not\in \mathrm{rad}_A(X, Y)$ とする。ある $s: Y \to X$ が存在して、$1 - sf$ は可逆でない。$\mathrm{End}_A(X)$ は局所環だから、$sf$ は可逆。$t \coloneqq (sf)^{-1}s$ とする。$tf = 1$。$ft$ は冪等。$Y$ は直既約だから、$ft = 1$ or $ft = 0$。$ft = 0$ と仮定すると、$1 = tftf = 0$ となって矛盾する

$X = \bigoplus_i X_i$, $Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ に対して、$f \in \mathrm{rad}_A(X, Y)$ $\Leftrightarrow$ 全ての $f_{ij}$ が同型でない

$X$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ が retraction $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Y, X)$ とも同値

$\Leftarrow$ は容易。$f: Y \to X$ は retraction とする。ある $s: X \to Y$ が存在して、$fs = 1$。$\sum_j f_j s_j = 1$ だから、ある $j_0$ が存在して、$f_{j_0} s_{j_0}$ は同型。上と同じ議論で、$f_{j_0}$ は同型になる

$Z$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Z \to Y$ が section $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Z, Y)$ とも同値

# Auslander-Reiten 三角

$k$: 体
$C$: Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏 (シフト関手 $T$ は $k$ 線形関手とする)

分裂三角の特徴付けから、retraction は $X \oplus Y \to X$ と section は $Y \to X \oplus Y$ と同型

特三角 $X \to Y \to Z \xrightarrow{w} X[1]$ が AR 三角とは、以下の (AR1) 〜 (AR3) を満たすことをいう

(AR1) $X, Z$ は直既約
(AR2) $w \ne 0$ ($\Leftrightarrow$ 分裂三角でない)
(AR3) $W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(AR3) は以下の (AR3') と同値

(AR3') $f: W \to Z$ が retraction でないならば、$wf = 0$

$\mathrm{Hom}_C(W, -)$ がコホモロジー的なことから従う

また、(AR3) は以下の (AR3'') とも同値

(AR3'') 任意の直既約な $W$ と同型でない $W \to Z$ に対して、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

$C$ が AR 三角を持つとは、任意の直既約な $Z \in C$ に対して、AR 三角 $X \to Y \to Z \to X[1]$ が存在することをいう

# AR 三角の双対性

$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ を AR 三角とする。$f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(MV) から

$$
\begin{array}{ccccccc}
  Z[-1] &\xrightarrow{-w[-1]}& X &\to& Y &\to& Z \\
  \parallel && \downarrow && \downarrow{\scriptsize{h}} && \parallel \\
  Z[-1] &\xrightarrow{-f \circ w[-1]}& W &\xrightarrow{a}& E &\xrightarrow{b}& Z
\end{array}
$$

かつ

$$
X \to W \oplus Y \xrightarrow{(a, -h)} E \xrightarrow{-w \circ b} X[1]
$$

は特三角。$\mathrm{Hom}_C(-, W)$ はコホモロジー的だから、$f \circ w[-1] = 0$ を示せば良い。回転すると

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow{\scriptsize{h}} && \parallel && \downarrow{\scriptsize{f[1]}} \\
  W &\xrightarrow{a}& E &\xrightarrow{b}& Z &\xrightarrow{f[1] \circ w}& W[1]
\end{array}
$$

下の特三角が分裂すること、つまり $b$ が retraction になることを示せば良い。$b$ が retraction でないと仮定する。(AR3) から、$s: E \to Y$ が存在して、$b = vs$。$wb = wvs = 0$ だから、(MV) の特三角が分裂する。よって、$(p, q): W \oplus Y \to X$ が存在して、$pf + qu = \mathrm{id}_X$。$f$ は section ではないから、$pf$ は可逆でない。$\mathrm{End}_C(X)$ は局所環だから、$qu$ は可逆。よって、元の AR 三角も分裂してしまい、矛盾する。よって、$b$ は retraction

# AR 三角の性質

$h: X \to Y$ が既約とは、$h$ が section でも retraction でもなく、$h = h_2 \circ h_1$ とすると、$h_1$ が section または $h_2$ が retraction になることをいう

$X, Y$: 直既約
$f: X \to Y$ が既約 $\Leftrightarrow$ $f \in \mathrm{rad}_C(X, Y) \setminus \mathrm{rad}^2_C(X, Y)$

AR 三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ に対して、以下が成り立つ

(1) $Z$ に対して、AR 三角は一意的
(2) $Y \ne 0$ ならば、$u, v$ は既約
(3) $W \to Z$ が既約ならば、section $W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(4) $f: X \to W$ が既約ならば、retraction $Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(1) $X' \xrightarrow{u'} Y' \xrightarrow{v'} Z \xrightarrow{w'} X'[1]$ も AR 三角だとする。$Y' \to Z$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X' &\to& Y' &\to& Z &\to& X'[1]
\end{array}
$$

$f$ が同型を示せば良い。$f$ が同型でないと仮定する。$s: Y' \to X$ が存在して、$f = su'$。$w = f[1]w' = s[1]u'[1]w' = 0$ だから、元の AR 三角が分裂してしまう

(2) $v$ が既約のみ示す。$v$ は retraction ではない。$v$ が section だとすると、$Y \to Z \to X[1] \xrightarrow{-u[1]} Y[1]$ は分裂する。$Z \simeq Y \oplus X[1]$ だから、矛盾する。$v$ が $Y \xrightarrow{v_1} W \xrightarrow{v_2} Z$ と表せるとする。$v_2$ が retraction でないとすると、$s: W \to Y$ が存在して、$vs = v_2$

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{s \circ v_1}} && \parallel && \downarrow \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$f$ が同型でないと仮定すると、(1) と同じ議論で、AR 三角が分裂してしまう。よって、$f$ は同型で、$s \circ v_1$ も同型。よって、$v_1$ は section

(3) (4) と同様

(4) $f$ は section ではないから、$s: Y \to W$ が存在して、$f = su$。$u$ は section ではないから、$s$ は retraction

[Lem]
$X \to Y \to Z \xrightarrow{w} X[1]$ は分裂三角ではなく、$Z$ は直既約とする

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{g}} \\
  X &\to& Y
\end{array}
$$

は可換かつ $f$ が同型ならば、$g$ も同型

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow && \downarrow{\scriptsize{h}} && \downarrow{\scriptsize{f[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

と延長する。$h$ が同型を示せば良い。$h$ が同型でないと仮定する。$\mathrm{End}_C(Z)$ は有限次元の局所環だから、$h^n = 0$。よって、$0 = wh^n = f[1]^nw$。$f$ は同型だから、$w = 0$ となって矛盾する

$X \to Y \to Z \xrightarrow{w} X[1]$ は分裂三角ではなく、$X$ は直既約とする

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \downarrow{\scriptsize{g}} && \downarrow{\scriptsize{h}} \\
  Y &\to& Z
\end{array}
$$

は可換かつ $h$ が同型ならば、$g$ も同型

# Source and sink morphisms

$u: X \to Y$ が source morphism とは、以下の条件を満たすことをいう
(1) $u$ は section ではない
(2) $f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(3) $g: Y \to Y$ が $gu = u$ を満たせば、$g$ は同型

$v: Y \to Z$ が sink morphism とは、以下の条件を満たすことをいう
(1) $v$ は retraction ではない
(2) $f: W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  Y &\to& Z \\
  & \nwarrow & \uparrow \\
  && W
\end{array}
$$

${}$(3) $g: Y \to Y$ が $v = vg$ を満たせば、$g$ は同型

[Lem]
$u: X \to Y$ が source morphism ならば、$X$ は直既約。また、$v: Y \to Z$ が sink morphism ならば、$Z$ は直既約

後半のみ示す。$v$ は retraction ではないから、$Z \ne 0$。非自明な分解 $Z = Z_1 \oplus Z_2$ があると仮定する。$i_1: Z_1 \to Z$ は retraction ではないから、$g_1: Z_1 \to Y$ が存在して、$i_1 = vg_1$。$g_2: Z_2 \to Y$ も同様に取れば、$\mathrm{id}_Z = (i_1, i_2) = v \circ (g_1, g_2)$。よって、$v$ が retraction になって矛盾する

$C$ が source morphism を持つとは、任意の直既約な $X$ に対して、source morphism $X \to Y$ が存在することをいう。$C$ が sink morphism を持つとは、任意の直既約な $Z$ に対して、sink morphism $Y \to Z$ が存在することをいう

[Prop]
$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ が AR 三角ならば、$u$ は source morphism かつ $v$ は sink morphism。逆に、source morphism $X \to Y$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長でき、sink morphism $Y \to Z$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長できる

前半は容易。後半を sink morphism に関して示す。まず、特三角 $X \to Y \to Z \to X[1]$ をとる。$X$ が直既約を示せば良い。$X = X_1 \oplus X_2$ とする。$w = \begin{pmatrix} w_1 \\ w_2 \end{pmatrix}: Z \to X_1[1] \oplus X_2[1]$ とする。$w \ne 0$ だから、$w_1 \ne 0$ として良い。特三角 $X_1 \xrightarrow{u_1} Y' \xrightarrow{v_1} Z \xrightarrow{w_1} X_1[1]$ をとる。$v_1$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  && \uparrow && \parallel && \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  &&&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

延長すれば

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{g}} && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  \uparrow{\scriptsize{p_1}} && \uparrow{\scriptsize{g'}}　&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$v = vgg'$ だから、$gg'$ は同型。よって、$fp_1$ も同型であり、$X_2 = 0$

# 中山関手

$k$: 体
$A$: 有限次元 $k$ 代数

$D \coloneqq \mathrm{Hom}_k(-, k): A\text{--}\mathrm{mod} \to \mathrm{mod}\text{--}A$
$\mathrm{Hom}_k(-, k): \mathrm{mod}\text{--}A \to A\text{--}\mathrm{mod}$ も $D$ で表す

[Lem]
$D$ は射影加群を単射加群に写す

$P$ を射影的 $A$ 加群とする。$\mathrm{Hom}_A(-, \mathrm{Hom}_k(P, k)) \simeq \mathrm{Hom}_k(- \otimes_A P, k)$ が完全関手なことから従う

[Lem]
$D^2: A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$ は $\mathrm{id}_{A\text{--}\mathrm{mod}}$ と自然同型

$M \in A\text{--}\mathrm{mod}$ とする。$M \ni x \xmapsto{\sim} (\varphi \mapsto \varphi(x)) \in D^2(M)$

[Lem]
$A$ 加群 $I$ に対して、$I$ が有限単射加群 $\Leftrightarrow$ $D(A)^n$ の直和因子

$\Rightarrow$ を示す。全射 $A_A^n \to D(I)$ をとる。$I \simeq D^2(I) \to D(A)^n$ は単射。$I$ は単射的だから、$I$ は $D(A)^n$ の直和因子

[Lem]
$D$ は有限単射加群を有限射影加群に写す

$D^2(A) = A$ が有限射影加群になることから従う

$\nu \coloneqq D(\mathrm{Hom}_A(-, A)): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$
$\mathrm{Hom}_A(M, A)$ は $fa \coloneqq f(\cdot)a$ で右 $A$ 加群とみなす

[Lem]
$\nu$ は有限射影加群を有限単射加群に写す

$\nu(A) = D(A)$ が有限単射加群になることから従う

$\nu^{-1} \coloneqq \mathrm{Hom}_A(D(A), -): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$

[Lem]
$\nu^{-1}$ は有限単射加群を有限射影加群に写す

$\nu^{-1}(D(A)) = \mathrm{Hom}_A(D(A), \mathrm{Hom}_k(A, k)) \simeq \mathrm{Hom}_k(A \otimes_A D(A), k) = D^2(A) \simeq A$ が有限射影加群になることから従う

[Lem]
$t_M: D(A) \otimes_A M \ni \varphi \otimes x \mapsto (u \mapsto \varphi(u(x))) \in D(\mathrm{Hom}_A(M, A)) = \nu(M)$ は自然同型

$t_M$ が同型になることを示す。$t_R$ は同型。よって、$t_{R^n}$ も同型。$M \in A\text{--}\mathrm{mod}$ とする。完全列 $A^n \to A^m \to M \to 0$ が存在する

$$
\begin{array}{ccccccc}
  D(A)^n &\to& D(A)^m &\to& D(A) \otimes_A M &\to& 0 \\
  \parallel && \parallel && \downarrow{\scriptsize{t_M}} && \\
  D(A)^n &\to& D(A)^m &\to& \nu(M) &\to& 0
\end{array}
$$

よって、$t_M$ は同型

[Lem]
$M, N \in A\text{--}\mathrm{mod}$ に対して

$$
\mathrm{Hom}_A(\nu(M), N) \simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
$$

$$
\begin{aligned}
  \mathrm{Hom}_A(\nu(M), N) &\simeq \mathrm{Hom}_A(D(A) \otimes_A M, N) \\
  &\simeq \mathrm{Hom}_A(M, \mathrm{Hom}_A(D(A), N)) \\
  &\simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
\end{aligned}
$$

[Prop]
自然変換

$$
\begin{aligned}
  &\eta_M: M \ni \\
  &\qquad x \mapsto (\varphi \mapsto (u \mapsto \varphi(u(x)))) \\
  &\in \mathrm{Hom}_A(D(A), D(\mathrm{Hom}_A(M, A))) = \nu^{-1}(\nu(M))
\end{aligned}
$$

$$
\begin{aligned}
  &\varepsilon_M: \nu(\nu^{-1}(M)) = D(A) \otimes_A \mathrm{Hom}_A(D(A), M) \ni \\
  &\qquad \varphi \otimes f \mapsto f(\varphi) \\
  &\in M
\end{aligned}
$$

があるが、有限射影加群 $P$ に対して

$$
\eta_P: P \xrightarrow{\sim} \nu^{-1}(\nu(P))
$$

また、有限単射加群 $I$ に対して

$$
\varepsilon_I: \nu(\nu^{-1}(I)) \xrightarrow{\sim} I
$$

$\nu^{-1}(\nu(A)) \simeq \nu^{-1}(D(A)) \simeq A$, $\nu(\nu^{-1}(D(A))) \simeq \nu(A) \simeq D(A)$ から従う

# 中山同型

$A\text{--}\mathrm{mod} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然変換

$$
\alpha: D(\mathrm{Hom}_A(N, M)) \to \mathrm{Hom}_k(\mathrm{Hom}_A(N, A) \otimes_A M, k) \simeq \mathrm{Hom}_A(M, \nu(N))
$$

を

$$
\alpha_{N, M}(\varphi)(u \otimes m) \coloneqq \varphi(n \mapsto u(n)m)
$$

で定義する。有限射影加群 $P$ と $M \in A\text{--}\mathrm{mod}$ に対して、$\alpha_{P, M}$ は同型

$\alpha_{A, M}: D(M) \to D(M)$ が同型なことから従う

# $K^b(R)$ 内での射影分解

$R$: 単位的環
$d \coloneqq \mathrm{gl. dim} R < \infty$
$M \in K^b(R)$ に対して、射影加群からなる $P \in K^b(R)$ と擬同型 $P \to M$ が存在する

$M^n = 0 \ (n < a \text{ or } b < n)$ とする。$Q^n = 0 \ (b < n)$ を満たす $Q \in K^-(R)$ と擬同型 $Q \to M$ が存在する

$$
P \coloneqq \mathrm{smt}^{\ge a - d}(Q) = (\cdots \to 0 \to \mathrm{Coker}(Q^{a - d - 1} \to Q^{a - d}) \to Q^{a - d + 1} \to \cdots)
$$

とする。$P \to X$ が誘導され、擬同型。あとは、$P^{a - d}$ が射影的なことを示せば良い。完全列

$$
0 \to P^{a - d} \to Q^{a - d + 1} \to \cdots \to Q^a \to C \to 0
$$

がある。射影分解を補って

$$
\begin{array}{ccccccc}
  & 0 &&&& 0 & \\
  && \searrow && \nearrow && \\
  &&& P^{a - d} &&& \\
  && \nearrow && \searrow && \\
  \tilde{Q}^{a - d - 2} \to \tilde{Q}^{a - d - 1} \to & \tilde{Q}^{a - d} && \to && \tilde{Q}^{a - d + 1} & \to \cdots \to \tilde{Q}^a \to C \to 0
\end{array}
$$

任意の $N$ に対して

$$
\begin{aligned}
  \mathrm{Ext}^1(P^{a - d}, N) &= H^{-1}(\mathrm{Hom}_R(\tilde{Q}_{a - d + \cdot}, N)) \\
  &= H^{-d - 1}(\mathrm{Hom}_R(\tilde{Q}_{a + \cdot}, N)) \\
  &= \mathrm{Ext}^{d + 1}(C, N) \\
  &= 0
\end{aligned}
$$

よって、$P^{a - d}$ は射影加群

$P$ は $P^n = 0 \ (n < a - d \text{ or } b < n)$ を満たす

# 三角圏の反対圏

$C$: 三角圏

加法圏 $C^\mathrm{op}$ には標準的な三角圏の構造が入る。シフト関手を $T_{C^\mathrm{op}} \coloneqq (T_C^{-1})^\mathrm{op}: C^\mathrm{op} \to C^\mathrm{op}$ とし、$C$ の特三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ (回転すると、$Z[-1] \xrightarrow{-w[-1]} X \xrightarrow{u} Y  \xrightarrow{v} Z$) で

$$
Z^\mathrm{op} \xrightarrow{v^\mathrm{op}} Y^\mathrm{op} \xrightarrow{u^\mathrm{op}} X^\mathrm{op} \xrightarrow{-(w[-1])^\mathrm{op}} Z^\mathrm{op}[1] = (Z[-1])^\mathrm{op}
$$

と表せる三角を $C^\mathrm{op}$ の特三角と定義すれば良い

# 関手の整理

$k$: 体
$A$: 有限次元 $k$ 代数

${}_A\mathcal{P} \subset A\text{--}\mathrm{mod}$: 有限射影加群のなす充満 $k$ 線形部分圏
${}_A\mathcal{I} \subset A\text{--}\mathrm{mod}$: 有限単射加群のなす充満 $k$ 線形部分圏

$\nu: {}_A\mathcal{P} \ni P \xmapsto{\sim} D(\mathrm{Hom}_A(P, A)) \in {}_A\mathcal{I}$: $k$ 線形圏の同値
$\alpha_{P, M}: D(\mathrm{Hom}_A(P, M)) \to \mathrm{Hom}_A(M, \nu(P))$: $k$ 線形双関手 ${}_A\mathcal{P} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

まず、$D: ({}_A\mathcal{P})^\mathrm{op} \xrightarrow{\sim} \mathcal{I}_A$ は $D: C^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in C^b(\mathcal{I}_A)$ を誘導する。$\mathrm{Hom}_k^\cdot(P, k)$ の微分は

$$
(d\varphi)(x) \coloneqq -(-1)^{|\varphi|}\varphi(dx) \quad (\varphi \in \mathrm{Hom}_k^\cdot(P, k))
$$

なことに注意。$D: K^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in K^b(\mathcal{I}_A)$ も誘導されるが、$DT^{-1} \xrightarrow{\sim} TD$ を $\mathrm{Hom}^n_k(P[-1], k) = \mathrm{Hom}_k(P^{-n - 1}, k) \xrightarrow{(-1)^n} \mathrm{Hom}_k(P^{-n - 1}, k) = (\mathrm{Hom}^\cdot_k(P, k)[1])^n$ で定義すれば、$k$ 線形三角圏の同値になる

$\nu$ から $\nu: C^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in C^b({}_A\mathcal{I})$ が誘導される。さらに、$k$ 線形三角圏の同値 $\nu: K^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in K^b({}_A\mathcal{I})$ が誘導される

$\alpha$ から $k$ 双線形関手 $C^b({}_A\mathcal{P}) \times C^b(A\text{--}\mathrm{mod})^\mathrm{op} \to C^b(k\text{--}\mathrm{mod})$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_A^\cdot(P, M)) \xrightarrow{\sim} \mathrm{Hom}_A^\cdot(M, \nu(P))$ が誘導される。$H^0$ をとれば、$k$ 双線形関手 $K^b({}_A\mathcal{P}) \times K^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, \nu(P))$ が誘導される

以降、$\mathrm{gl. dim} A < \infty$ とする

$$
K^b({}_A\mathcal{P}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod}) \xleftarrow{\sim} K^b({}_A\mathcal{I})
$$

よって、$k$ 線形三角圏の同値

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と $k$ 双線形関手 $D^b(A\text{--}\mathrm{mod}) \times D^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

が誘導される

# $D^b(A\text{--}\mathrm{mod})$ が AR 三角を持つこと

$k$: 体
$A$: $\mathrm{gl. dim} A < \infty$ な有限次元 $k$ 代数

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

があった

[Thm]
$\mathrm{D}^b(A\text{--}\mathrm{mod})$ は AR 三角を持つ

$P \in D^b(A\text{--}\mathrm{mod})$ は直既約とする。$\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ は局所環だが、$\varphi \in D(\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)) \setminus \{0\}$ を極大イデアル上で消えるように取る。$\alpha_{P, P}(\varphi): P \to \nu(P)$ は $0$ でない。$D^b(A\text{--}\mathrm{mod})$ の射 $f: W \to P$ は retraction でないとする。任意の $g: P \to W$ に対して、$f \circ g$ は同型でないから $\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ の極大イデアルに入る。$\alpha$ の自然性から $\alpha_{P, P}(\varphi) \circ f = \alpha_{P, W}(g \mapsto \varphi(f \circ g)) = 0$。よって、特三角

$$
\nu(P)[-1] \to C \to P \xrightarrow{\alpha_{P, P}(\varphi)} \nu(P)
$$

は AR 三角

# Basic ring

左 Artin 環 $R$ に対して、$R$ が basic とは、PIM への分解 ${}_RR = \bigoplus_i P_i$ において、$P_i$ が互いに同型でないことをいう

左 Artin 環 $R$ に対して、$R$ が basic なことと $R / J(R)$ が斜体の直積に同型なことは同値

$R = \bigoplus_i P_i = \bigoplus_i Re_i$ と PIM に分解する。$\bar{R} \coloneqq R / J(R)$ とする。$S_i \coloneqq P_i / J(R)P_i = \bar{R}\bar{e}_i$ は $P_i$ に対応する単純加群であり、$P_i \simeq P_j \Leftrightarrow S_i \simeq S_j$。${}_{\bar{R}}\bar{R} = \bigoplus_i S_i = \bar{R}\bar{e}_i$。さらに、Abel 群として $\bar{R} = \bigoplus_{i, j} \bar{e}_iR\bar{e}_j$ と分解する

$$
\mathrm{Hom}_{\bar{R}}(S_i, S_j) = \mathrm{Hom}_{\bar{R}}(\bar{R}\bar{e}_i, \bar{R}\bar{e}_j) = \bar{e}_i\bar{R}\bar{e}_j
$$

$\Rightarrow$
$P_i$ たちは互いに同型でないから、$S_i$ たちも互いに同型でない。よって、$\bar{e}_i\bar{R}\bar{e}_j = 0 \ (i \ne j)$ であり、環として

$$
\bar{R} = \prod_i \bar{e}_i\bar{R}\bar{e}_i
$$

と分解する。$\bar{e}_i\bar{R}\bar{e}_i = \mathrm{End}_{\bar{R}}(S_i)$ は斜体

$\Leftarrow$
$\bar{R}$ の単純加群たちが同型でないことから従う

$R$: 左 Artin 環
(左 Artin な) basic ring $S$ と圏同値 $R\text{--}\mathrm{Mod} \simeq S\text{--}\mathrm{Mod}$ が存在する

$R = \bigoplus_i Re_i$ を PIM への分解とする。左 $R$ 加群 $Re_i$ たちの同型類の完全代表系 $Re_{i_j}$ を選ぶ。$e \coloneqq \sum_j e_{i_j}$ とする

$$
\begin{aligned}
  F &\coloneqq eR \otimes_R -: R\text{--}\mathrm{Mod} \to eRe\text{--}\mathrm{Mod} \\
  G &\coloneqq Re \otimes_{eRe} -: eRe\text{--}\mathrm{Mod} \to R\text{--}\mathrm{Mod}
\end{aligned}
$$

が互いに逆関手なことを示す。両側 $R$ 加群の射 $\mu: Re \otimes_{eRe} eR \to R$ と両側 $eRe$ 加群の射 $\nu: eR \otimes_R Re \to eRe$ が同型なことを示せば良い。まず、$\nu$ に関しては、$eRe \ni x \mapsto x \otimes e = e \otimes x \in eR \otimes_R Re$ が逆写像になる。次に、$\mu$ が同型を示す。まず、$1 \in ReR$ を示す。各 $i_0$ に対して、$e_{i_0} \in ReR$ を示せば良い。$j_0$ と同型 $\varphi: Re_{i_0} \xrightarrow{\sim} Re_{j_0}$ が存在する

$$
e_{i_0} = \varphi^{-1}(\varphi(e_{i_0})) = \varphi^{-1}(r e_{i_{j_0}} e_{i_{j_0}}) = r e_{i_{j_0}} \varphi^{-1}(e_{i_{j_0}}) \in R e_{i_{j_0}} R \subset ReR
$$

よって、$1 \in ReR$。分解 $1 = \sum_k r_k e s_k$ を固定する。$R \ni x \mapsto \sum_k x r_k e \otimes e s_k = \sum_k r_k e \otimes e s_k x \in Re \otimes_{eRe} eR$ が逆写像になる。等号だけ示しておく

$$
\begin{aligned}
  \sum_k x r_k e \otimes e s_k &= \sum_{k, l} r_l e s_l x r_k e \otimes e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x r_k e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x
\end{aligned}
$$

最後に $eRe$ が basic なことを示す。${}_{eRe}eRe = \bigoplus_j eRe_{i_j}$ は PIM への分解。$F(eRe_{i_j}) = Re_{i_j}$ だから、$eRe_{i_j}$ たちは互いに同型でない

# 単位元の直交する原始的冪等元への分解の持ち上げ

$R$: 環
$I \subset R$: 冪零な両側イデアル
$\bar{1} = \bar{e}_1 + \cdots + \bar{e}_n$ を $R / I$ 内での単位元の直交する原始的冪等元への分解とする。$\bar{e}_i$ の持ち上げ $e_i \in R$ で、$1 = e_1 + \cdots + e_n$ が $R$ 内での単位元の直交する原始的冪等元への分解になるものが存在する

$n$ に関する帰納法を使う。$n = 0$ の場合は、$I = R$ だから、$I$ が冪零なことから $R = 0$。$n \ge 0$ で成り立つとする。$\bar{e}_1$ の冪等元 $e_1 \in R$ への持ち上げが存在する。$e \coloneqq 1 - e_1$ とする。$eIe \subset eRe$ は冪零で $eRe / eIe = \bar{e}(R / I)\bar{e}$ だから、持ち上げ $e_2, \dots, e_n \in eRe$ で $e = e_2 + \cdots + e_n$ が直交する冪等元への分解になるものが存在する。よって、$1 = e_1 + \cdots + e_n$ も直交する冪等元への分解。あとは、$e_i$ が原始的なことを示せば良い。$e_i = p + q$ と直交する冪等元に分解したとする。$p \in I$ or $q \in I$ が成り立つ。$I$ は冪零だから、$p = 0$ or $q = 0$ が成り立つ

# Quiver

Quiver とは、有向グラフのこと。つまり、集合 $Q_0, Q_1$ と写像 $s: Q_1 \to Q_0$, $e: Q_1 \to Q_0$ の組のこと。Quiver $Q$ が有限とは、$Q_0, Q_1$ が有限集合になっていることをいう

$k$: 体

Quiver $Q$ に対して、単位元を持つとは限らない $k$ 代数 $kQ$ を以下で定義する。$k$ 線形空間としては $Q$ のパス全体で生成される $k$ 線形空間とし、積をパスの結合で定義する。ただし、結合できないパスの積は $0$ とする

$Q_0$ が有限集合なら、$kQ$ は単位的

$R_Q \subset kQ$ を、長さ $1$ 以上のパスたちが張る部分空間とする。$R_Q$ は両側イデアル

イデアル $I \subset kQ$ が admissible とは、ある $N$ が存在して $R_Q^N \subset I \subset R_Q^2$ が成り立つことをいう

Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ に対して、$kQ / I$ は有限次元かつ basic

$kQ / I$ は長さ $N - 1$ 以下のパスで張られるから、有限次元。あとは、basic なことを示せば良い。まず、$J(kQ / I) = R_Q / I$ を示す。$R_Q / I$ は冪零だから、$J(kQ / I) \supset R_Q / I$。一方、$(kQ / I) / (R_Q / I) \simeq kQ / R_Q \simeq k^{Q_0}$ は半単純だから、$J(kQ / I) \subset R_Q / I$。Basic なことも明らか

$k$: 代数閉体
$A$: basic な有限次元 $k$ 代数
Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ が存在して、$A \simeq kQ / I$

${}_AA = \bigoplus_{i = 1}^n Ae_i$ を PIM への分解とする。$J \coloneqq J(A)$ とする。$A$ は basic だから

$$
A / J = \prod_i \bar{e}_i(A / J)\bar{e}_i \simeq \prod_i (e_iAe_i / e_iJe_i)
$$

$k$ は代数閉体だから、$e_iAe_i / e_iJe_i \simeq k$。よって、$A = \bigoplus_i ke_i \oplus J$。$k$ 線形空間としての分解

$$
J / J^2 = \bigoplus_{i, j} \bar{e}_i(J / J^2)\bar{e}_j = \bigoplus_{i, j} e_iJe_j / e_iJ^2e_j
$$

がある。各 $i, j$ に対して、$f^{ij}_1, \dots, f^{ij}_{m_{ij}} \in e_iJe_j$ を $k$ 線形空間 $e_iJe_j / e_iJ^2e_j$ の基底に落ちるように固定する。$x_1, \dots, x_n$ を頂点とし、$x_i$ から $x_j$ に $m_{ij}$ 本の辺 $\alpha^{ij}_1, \dots, \alpha^{ij}_{m_{ij}}$ を生やした quiver を $Q$ とする。単位的 $k$ 代数の射 $\varphi: kQ \to A$ を $\varphi(x_i) = e_i$, $\varphi(\alpha^{ij}_l) \coloneqq f^{ij}_l$ となるように定義できる。

まず、$\varphi$ が全射を示す。$J \subset \mathrm{Im}\varphi$ を示せば良い。$B \coloneqq \bigoplus_{i, j, l} kf^{ij}_l$ とすると、$J = B \oplus J^2$。帰納的に $J^r = B^r + J^{r + 1} \ (r \ge 1)$ を示す。$r \ge 1$ で成り立つとすると

$$
\begin{aligned}
  J^{r + 1} &\subset (B^r + J^{r + 1})(B + J^2) \\
  &\subset B^{r + 1} + B^rJ^2 + J^{r + 1}B + J^{r + 3} \\
  &\subset B^{r + 1} + J^rJ^2 + J^{r + 1}J + J^{r + 3} \\
  &\subset B^{r + 1} + J^{r + 2}
\end{aligned}
$$

$J^N = 0$ とすると

$$
J \subset B + B^2 + \cdots + B^{N - 1} \subset \mathrm{Im}\varphi
$$

あとは、$\mathrm{Ker}\varphi$ が admissible なことを示せば良い。まず、$\varphi(R_Q^N) = \varphi(R_Q)^N \subset J^N = 0$ だから $R_Q^N \subset \mathrm{Ker}\varphi$。$y \in \mathrm{Ker}\varphi$ とする

$$
y = \sum_i c_i x_i + \sum_{i, j, l} d^{ij}_l \alpha^{ij}_l + y' \quad (c_i, d^{ij}_l \in k, y \in R_Q^2)
$$

と表示して $\varphi$ を適用すると

$$
\sum_i c_i e_i + \sum_{i, j, l} d^{ij}_l f^{ij}_l + \varphi(y') = 0
$$

$\varphi(y') \in J^2$ だから $\mod J$ で見ると $c_i = 0$ であり、さらに $\mod J^2$ で見ると、$d^{ij}_l = 0$

# $(Q, I)$ の表現

$k$: 体
$Q$: quiver
$I \subset kQ$: イデアル

$Q$ の $k$ 上の表現とは、各頂点 $x \in Q_0$ に $k$ 線形空間 $M_x$ を対応させ、各辺 $\alpha \in Q_1$ に $k$ 線形写像 $\varphi_\alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ を対応させたもの

$(M_x, \varphi_\alpha), (M'_x, \varphi'_\alpha)$: $Q$ の $k$ 上の表現
$(M_x, \varphi_\alpha)$ から $(M'_x, \varphi'_\alpha)$ への射とは、各頂点 $x \in Q$ に $k$ 線形写像 $f_x: M_x \to M'_x$ が対応して、各辺 $\alpha \in Q_1$ に対して

$$
\begin{array}{ccc}
  M_{s(\alpha)} &\xrightarrow{f_{s(\alpha)}}& M'_{s(\alpha)} \\
  \downarrow{\scriptsize{\varphi_\alpha}} && \downarrow{\scriptsize{\varphi'_\alpha}} \\
  M_{e(\alpha)} &\xrightarrow{f_{e(\alpha)}}& M'_{e(\alpha)}
\end{array}
$$

が可換になるもの

$I = \bigoplus_{x, y \in Q_0} xIy$ と分解する

$(Q, I)$ の $k$ 上の表現とは、$Q$ の $k$ 上の表現 $(M_x, \varphi_\alpha)$ であって、任意の $x, y \in Q_0$ と $\rho \in xIy$ に対して、$\rho$ から定まる $k$ 線形写像 $\varphi_\rho: M_x \to M_y$ が $0$ になるものをいう

(単位元を持つとは限らない) 右 $kQ$ 加群 $M$ に対して、以下の同値な条件を課す
(1) $M \cdot kQ = M$
(2) $M = \bigoplus_{x \in Q_0} Mx$

$\mathrm{Mod}\text{--}kQ \simeq \mathrm{Rep}_k(Q)$

まず、$M$ を右 $kQ$ 加群とする。$x \in Q_0$ に対して、$M_x \coloneqq Mx$ とし、$\alpha \in Q_1$ に対して、$\varphi_\alpha \coloneqq \cdot \alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ とすれば、$Q$ の表現 $(M_x, \varphi_\alpha)$ が定まる
逆に、$(M_x, \varphi_\alpha)$ を $Q$ の表現とする。$M \coloneqq \bigoplus_{x \in Q_0} M_x$ とし、$\varphi: kQ \to \mathrm{End}_k(M)$ を $\varphi(x) = i_x \circ p_x \ (x \in Q_0)$, $\varphi(\alpha) \coloneqq i_{e(\alpha)} \circ \varphi_\alpha \circ p_{s(\alpha)} \ (\alpha \in Q_1)$ で定めれば、$kQ$ 加群が定まる

$\mathrm{Mod}\text{--}(kQ / I) \simeq \mathrm{Rep}_k(Q, I)$

$\mathrm{Mod}\text{--}(kQ / I)$ と $I$ が $0$ で作用する右 $kQ$ 加群たちがなす $\mathrm{Mod}\text{--}kQ$ の充満部分圏が一致することから従う
