
## 回転座標系と慣性力

前回、振り子が一つの鉛直面内だけで動く場合を考えた。ここでは、おもりが水平面内の任意の方向に動けるとして3次元に拡張し、その運動を調べてみることにする。以下、鉛直上向きを $z$ 軸、水平面内に $x, y$ 軸をとる。支点を原点とし、おもりの位置を $\bm r = (x, y, z)$ とする。また、おもりの質量を $m$、重力加速度を $g$、張力を $F_T$ とすると、各成分の運動方程式は $F_T$ が支点向き、すなわち $-\bm r/l$ の向きに働くことを考慮して

$$
    m\dd{^2\bm r}{t^2} = -\frac{F_T}{l}\,
    \bm r - mg\,\hat{\bm z}、x^2+y^2+z^2 = l^2
$$

である（$\hat{\bm z}$ は $z$ 方向の単位ベクトル）。振れが小さいとき、$|x|,\ |y| \ll l$ なので $z \approx -l$ であり、張力は $F_T \approx mg$ としてよい。このとき水平成分は

$$
    \dd{^2x}{t^2} = -\omega_0^2\,x、
    \dd{^2y}{t^2} = -\omega_0^2\,
    y\qquad\left(
        \omega_0=\sqrt{\frac{g}{l}}
    \right)
$$

となる。$x$ と $y$ は互いに独立な、同じ角振動数の単振動である。たとえば $x$ 方向に $a$ だけ引いて静かに放すと

$$x = a\cos\omega_0 t、y = 0$$

となり、おもりは $x$ 軸に沿って往復し続ける。しかし、実際は**フーコーの振り子**でも知られているように軸から段々とずれていくことが分かる。この食い違いの原因を調べるには、まず運動方程式がどのような座標系で成り立つのかを考える必要がある。

簡単な例として、Aさんが電車の中でつり革につかまらずに立っており、その様子をホームにいるBさんが見ているとする。電車が一定の速度で走っている間は、Aさんは停車中と同じように立っていられる。一方、停車していた電車が急に動き出すと、Aさんは誰にも押されていないのに、後ろへ引っ張られたようによろける。この様子をBさんから見ると、不思議なことは何も起きていない。Aさんの体は慣性によってその場に静止し続けようとしているのに、足元の床だけが電車とともに前へ動いたのである。つまり、Bさんから見た運動は慣性の法則で説明できるが、加速している電車を基準にしたAさんから見ると、後ろ向きに押す相手がいないのに体が後ろへ動き出し、慣性の法則が成り立っていないように見えてしまう。このことを踏まえて、今度は電車の天井から振り子を吊るした場合を考えよう。車内にいるAさんと、ホームにいるBさんがこれを見ているとする。電車が一定の速度で走っている間は、おもりは停車中と同じく真下に垂れている。ところが、電車が停止した状態から一定の加速度 $A$ で加速している間は振り子は後ろへ角度 $\beta$ だけ傾いた位置でつり合う。おもりに働く力は、重力 $mg$ と糸の張力 $F_T$ だけである。Bさんから見ると、おもりは電車とともに前へ加速度 $A$ で運動しているので、運動方程式は

$$
    mA=F_T\sin\beta、\quad 0=F_T\cos\beta-mg
$$

となり、傾いた糸の張力がおもりを前へ引っ張っていると説明できる。この2式から、傾きは

$$
    \tan\beta=\frac{A}{g}
$$

と求まる。一方、Aさんから見ると、おもりは傾いたまま静止している。加速度は $0$ なのに、水平方向には張力の成分 $F_T\sin\beta$ が残っており、運動方程式 $m\bm{a}=\bm{F}$ が成り立っていない。働く力は同じでも、どの座標系から見るかによって、運動方程式が成り立つ場合と成り立たない場合があるのである。そこで、力を受けていない質点が静止または等速直線運動を続けるように見える座標系を**慣性系**、そうではない座標系を**非慣性系**と呼ぶ。運動方程式が成り立つのは慣性系であり、ここではBさんの座標系が慣性系、加速する電車に乗ったAさんの座標系が非慣性系に当たる。なお、Aさんから見ると、重力と慣性力を合わせた大きさ $m\sqrt{g^2+A^2}$ の力が、糸の傾いた方向に働いているように見える。これを**見かけの重力**という。

<p align="center">
    <img width="30%" 
    src="images/train_pendulum_A.svg">　　
    <img width="30%" 
    src="images/train_pendulum_B.svg">
</p>

では、地上はどうだろうか。地上は地球とともに地軸を中心として回転しているので、厳密には慣性系ではなく非慣性系となる。ただ、その影響は小さいため、これまでのように短い時間の運動を扱う場合は慣性系とみなしてよかった。フーコーの振り子では、その小さな影響が長い時間をかけて積み重なり、目に見える形で現れるのである。そのため、非慣性系（一つの軸を中心に回転している座標系）で運動方程式を記述する必要があることになる。それを進めていく前に、まず地上のある地点と地軸とのなす角を $\alpha$ として、$z$ 軸が地軸と一致するようにとりなおす。

 <p align="center">
    <img width="30%" 
    src="images/axes_1_earth.svg">　　
    <img width="30%" 
    src="images/axes_2_tilt.svg">
</p>

ここで $x$ 軸のまわりに角 $\alpha$ だけ回した座標を $(x',y',z')$ とすると、

$$
    x'=x、
    y'=y\cos\alpha-z\sin\alpha、
    z'=y\sin\alpha+z\cos\alpha
$$

であり、$\alpha$ は緯度 $\varphi$ と $\alpha=\pi/2-\varphi$ という関係にあるため、

$$
    x'=x、
    y'=y\sin\varphi-z\cos\varphi、
    z'=y\cos\varphi+z\sin\varphi
$$

となる。力の成分 $(F'_x,F'_y,F'_z)$ についても同じ式で変換される。また、$\varphi$ は定数なので時間で2回微分した $\ddot{y}$ なども同じ式で変換され、

$$
    m\ddot{y'}=
    m(\ddot y\sin\varphi-\ddot z\cos\varphi)=
    F_y\sin\varphi-F_z\cos\varphi=F'_y
$$

となる。$x',z'$ についても同様なので、$m\ddot{x'}=F'_x$、$m\ddot{z'}=F'_z$ が成り立つ。そのため、運動方程式の形が変わらず慣性系となっていることが分かる。これを踏まえた上で、次に置き換えた慣性系を K として座標系 K' を K と原点を共有しており $z'$ 軸のまわりに一定の角速度 $\omega$ で回転する座標 $(x'',y'',z'')$ で見ているものとする。

<p align="center">
    <img width="30%" 
    src="images/axes_3_rotation.svg">
</p>


K' の軸は、K の軸に対して時刻 $t$ に角 $\omega t$ だけ反時計回りに回っている。同じ点を K' から見ると、座標は逆に時計回りに回って見えるので、

$$
    x''=x'\cos\omega t+y'\sin\omega t、
    y''=-x'\sin\omega t+y'\cos\omega t、
    z''=z'
$$

である。 K' の軸に沿った成分は

$$
    F_x''=F'_x\cos\omega t+F'_y\sin\omega t、F_y''=-F'_x\sin\omega t+F'_y\cos\omega t、
    F_z''=F'_z
$$

である。そして、各成分を時間で微分すると

$$
    \dot x''=
    (\dot x'\cos\omega t+\dot y'\sin\omega t)+
    \omega(-x'\sin\omega t+y'\cos\omega t)=
    (\dot x'\cos\omega t+\dot y'\sin\omega t)+
    \omega y''
$$

$$
    \dot y''=
    (-\dot x'\sin\omega t+\dot y'\cos\omega t)+
    \omega(-x'\cos\omega t-y'\sin\omega t)=
    (-\dot x'\sin\omega t+\dot y'\cos\omega t)-
    \omega x''
$$

$$
    \dot z''=\dot z'
$$

となる。ここで、位置や力と違い速度の場合は余分に $\omega y''$ および $-\omega x''$ といったものが出てくるが、これは $\dot x'=\dot y'=0$ と質点が静止していた場合にも表れるため、座標系が回転したことで生じる K'' からの見かけの速度（**相対速度**）であると考えられる。そこで、この速度を

$$
    \bm{v}_{\mathrm{rel}}=
    (\omega y'',-\omega x'',0)
$$

とおくと、このベクトルは $\bm{r}=(x'',y'',z'')$ として $\bm{r}$ と $z''$ 軸のなす角を $\theta$ とすると

$$
    |\bm{v}_{\mathrm{rel}}|=
    \omega \sqrt{x''^2+y''^2}=
    \omega|\bm{r}|\sin\theta、
    \bm{v}_{\mathrm{rel}}\cdot\bm{r}=0
$$

という性質を満たすことから、外積の形をしていることが予想される。例えば、ベクトル $\bm{a},\bm{b}$ が以下の図のように角度 $\theta$ をなしていて
$$
    \bm{a}=(a_x,a_y,a_z)、
    \bm{b}=(b_x,b_y,b_z)、
    \bm{a}\cdot\bm{b}=
    |\bm{a}||\bm{b}|\cos\theta
$$

となっているものとすると、外積 $\bm{b}$ に関して以下の関係式が成り立つ。

$$
    \bm{c}=\bm{a}\times\bm{b}=
    (a_yb_z-a_zb_y,a_zb_x-a_xb_z,a_xb_y-a_yb_x)、
    |\bm{c}|=|\bm{a}||\bm{b}|\sin\theta
$$

<p align="center">
    <img height="200px"  
        style="background-color:white;"
        src="images/cross_product.svg">
</p>

試しに、角速度ベクトル $\omega$ を導入して

$$
    \bm{a}=\bm{r}=(x'',y'',z'')、
    \bm{b}=\bm{\omega}=(0,0,\omega)
$$

と置いてみると、これらの外積は

$$
    \bm{c}=
    \bm{r}\times\bm{\omega}=
    (\omega y'',-\omega x'',0)=
    \bm{v}_{\mathrm{rel}}
$$

というように $\bm{v}_{\mathrm{rel}}$ と一致していることが分かる。また、外積の大きさについても

$$
    |\bm{c}|=
    |\bm{v}_{\mathrm{rel}}|=
    |\bm{r}||\bm{\omega}|\sin\theta=
    \omega|\bm{r}|\sin\theta、
    |\bm{\omega}|=\omega
$$

も満たしていることが分かる。このことを踏まえて、さらに速度をもう一度微分すると

$$
    \ddot x''=
    (\ddot x'\cos\omega t+\ddot y'\sin\omega t)+
    \omega(-\dot x'\sin\omega t+\dot y'\cos\omega t)+
    \omega\dot y''=
    (\ddot x'\cos\omega t+\ddot y'\sin\omega t)+
    2\omega\dot y''+\omega^2x''
$$
$$
    \ddot y''=
    (-\ddot x'\sin\omega t+\ddot y'\cos\omega t)-
    \omega(\dot x'\cos\omega t+\dot y'\sin\omega t)-
    \omega\dot x'=
    (-\ddot x'\sin\omega t+\ddot y'\cos\omega t)-
    2\omega\dot x''+\omega^2y''
$$
$$
    \ddot z''=\ddot z'
$$ 

となる。慣性系 K では $m\ddot x'=F'_x,\ m\ddot y'=F'_y,\ m\ddot z'=F'_z$ が成り立つ。したがって

$$
    m(\ddot x'\cos\omega t+\ddot y'\sin\omega t)=
    F'_x\cos\omega t+F'_y\sin\omega t=
    F_x''
$$
$$
    m(-\ddot x'\sin\omega t+\ddot y'\cos\omega t)=
    F_y''
$$

である。これを上の2式に代入して $m$ をかけると、K' での運動方程式は

$$
\begin{aligned}
    m\ddot x''&=
    F_x''+2m\omega\,\dot y''+m\omega^2x''\\
    m\ddot y''&=
    F_y''-2m\omega\,\dot x''+m\omega^2y''\\
    m\ddot z''&=
    F_z''
\end{aligned}
$$

となる。回転座標系で運動を見ると、実際に働く力 $F$ 以外に2種類の力が加わったように見える。これらは、以下の通り第2項目は**コリオリ力** $\bm{F}_{\mathrm{cor}}$、第３項目は**遠心力** $\bm{F}_{\mathrm{cen}}$ と呼ばれている。

$$
    \bm{F}_{\mathrm{cor}}=
    (2m\omega\dot y'',-2m\omega\dot x'',0)、
    \bm{F}_{\mathrm{cen}}=
    (m\omega^2x'',m\omega^2y'',0)
$$

これらは物体どうしの相互作用から生じる力ではなく、回転する座標系から見たために現れる**慣性力**（見かけの力）である。加えて、コリオリ力の形が先ほどの相対速度を同じものとなっていることから、以下のように書けることが分かる。

$$
    \bm{F}_{\mathrm{cor}}=
    2m(\omega\dot y'',-\omega\dot x'',0)=
    2m(\bm{v}''\times\bm{\omega})、
    \bm{v}''=(\dot x'',\dot y'',\dot z'')
$$

また、遠心力についても大きさが

$$
    |\bm{F}_{\mathrm{cen}}|=
    m\omega^2\sqrt{x''^2+y''^2}=
    m\omega(\omega|\bm{r}|\sin\theta)=
    m\omega|\bm{v}_\mathrm{rel}|
$$

であり、$\bm{\omega}$ と $\bm{v}_\mathrm{rel}$ は直交していることから遠心力は $m(\bm{v}_\mathrm{rel}\times\bm{\omega})$ という形になっていると予想される。実際、計算してみると $\bm{F}_{\mathrm{cen}}$ に関係していることが分かる。

$$
    m(\bm{v}_\mathrm{rel}\times\bm{\omega})＝
    (m\omega(-\omega x''),-m\omega(\omega y''),0)=
    -m\omega^2(x'',y'',0)=
    -\bm{F}_{\mathrm{cen}}
$$

このことから、遠心力は以下のようになっている。

$$
    \bm{F}_{\mathrm{cen}}=
    m(\bm{\omega}\times\bm{v}_\mathrm{rel})=
    m\LR{\bm{\omega}\times(\bm{r}\times\bm{\omega})}
$$

微小振動では $\dot z$ は $\dot x,\ \dot y$ に比べてずっと小さいので $\dot z$ を含む項は無視でき、$z$ 方向の項は重力や張力に比べて極めて小さいので無視できる。（遠心力も小さく、重力加速度 $g$ の中に含めて考えてよい。）残るのは水平成分で、

$$
    \dd{^2x''}{t^2}=
    -\omega_0^2x'' + 2\omega\dot y''、
    \dd{^2y''}{t^2}= 
    -\omega_0^2y'' - 2\omega\,\dot x''、
$$

となる。この式は $x''$ と $y''$ が絡み合っているので、複素数 $u = x'' + \mathrm{i}y''$ を使ってまとめる。第1式と第2式の $\mathrm{i}$ 倍を足すと、

$$
    \ddot u = 
    -\omega_0^2u - 2\mathrm{i} \omega \dot u
    \rightarrow
    \ddot u + 2\mathrm{i}\,
    \omega \dot u + \omega_0^2u = 0
$$

となる。ここで $u = r\mathrm{e}^{-\mathrm{i}\omega t}$ と置くと、

$$
    \ddot r + 
    \left(\omega_0^2 + \omega ^2\right)r = 0
$$

となり、$r$ は単振動の方程式を満たす。$\omega  \ll \omega_0$ なので $r$ の角振動数は $\omega_0$ とみなしてよい。初期条件として、$x$ 軸方向（東）に $a$ だけ引いて静かに放す場合、$u(0)=a$、$\dot u(0)=0$ であり、解は

$$
    u(t) \approx a\cos(\omega_0t)\,
    \mathrm{e}^{-\mathrm{i}\omega t}
$$

となる。実部と虚部に分けると、

$$
    x''(t) = a\cos\omega_0t\cdot\cos\omega t、
    y''(t) = -a\cos\omega_0t\cdot\sin\omega t
$$

である。また、$r$ の値も $u$ が複素数であるから

$$
    r=\sqrt{uu^{*}}=
    a\cos(\omega_0t)
$$

となるため、伸び縮みしつつ時計回りに回る軌道をすることが分かる。

<p align="center">
    <img width="30%" 
    src="images/foucault_path_plane.svg">
</p>

**結果の解釈**　この解は、$\cos\omega_0t$ で往復運動しながら、その運動の向きが $x$ 軸から角度 $-\omega t$ だけ回転していくことを表す。つまり、振動面は一定の角速度

$$\omega  = \omega\sin\varphi$$

で回転する。北半球では（上から見て）時計回り、南半球では反時計回りで、赤道では回転しない。振動面が一周する時間は

$$T_{\mathrm{F}} = \frac{2\pi}{\omega\sin\varphi} = \frac{1\text{恒星日}}{\sin\varphi}$$

である。極（$\varphi = 90^\circ$）では約1日、緯度 $35^\circ$ では $\sin 35^\circ \approx 0.57$ なので約42時間かかる。

なお、慣性系から見ると、振り子は同じ鉛直面内で振動し続けているだけで、その面の下で地球が自転している。地上にいる私たちから見ると、この面が逆向きに回って見える。


地球の自転の角速度の大きさを $\omega = 2\pi/(1\text{恒星日}) \approx 7.29\times10^{-5}\ \mathrm{rad/s}$