
**Ander Pavlov**
**09.02.2026**

---
### Kepleri seadused

Saksa astronoom Johannes Kepler (1571 - 1630) formuleeris oma ohtrate vaatlusandmete põhjal alljärgnevad planeetide liikumist kirjeldavad seadused:
#### I seadus

Ümber Päikese tiirleva planeeti orbiit on ellips, mille ühes fookuses asub Päike.

Veelgi üldisemalt nähtub, et satelliidid tiirlevad ümber tsentraalse massi koonuslõigete kujulistel orbiitidel, mille fookuses asub tsentraalne mass ning see, missugune on konkreetne koonuslõige, sõltub satelliidi mehaanilisest koguenergiast.

Alljärgnevalt on $E, e$ vastavalt orbiidi koguenergia ja orbiidi ektsentrilisus: 
* $E < 0  \iff 0\leq e<1$ vastab ellipsile;
* $E=0 \iff e = 1$ vastab paraboolile;
* $E > 0 \iff e > 1$ vastab hüperboolile.

#### II seadus

Võrdsetel ajaintervallidel katab planeeti ja Päikest (satelliiti ja tsentraalset massi) ühendav joon võrdse pindala.

$$\frac{\Delta A}{\Delta t} \approx \frac{1}{2} rv_{\perp} = \text{const}.$$
Infinitesimaalne suurus $\frac{\Delta A}{\Delta t}$ on ligikaudu kauguse ja ristuva kiiruse korrutis ehk Kepleri II seadus ongi seotud üldise impulsimomendi jäävusseadusega tsentraalsümmeetrilises väljas.
#### III seadus

Orbitaalperioodi ruut on võrdeline pika pooltelje $a$ kuubiga.
$$T^{2} \sim a^{3}.$$
Selle seose avastas Kepler ilma Newtoni (1643 - 1727) füüsikat tundmata. Teades Newtoni füüsikat on selle seose tõestamine ringorbiidi jaoks triviaalne:

$$\begin{align}
& \text{kesktõmbejõud: } F_{c}= \frac{mv^{2}}{R}, \\
& \text{gravitatsiooni jõud: }  F_{g} = \frac{GMm}{R^{2}}, \\
& v = \frac{2\pi R}{T} \implies F_{c} = \frac{m}{R} \frac{4\pi^{2}R^{2}}{T^{2}} , \\
& \therefore T^{2} = \frac{4\pi^{2}}{GM} R^{3}, 
\end{align}$$

kusjuures kinnise orbiidi ja $m \ll M$ puhul kehtib üldisemalt

$$T^{2} = \frac{4\pi^{2}}{GM}a^{3}.$$

---
### Jäävusseadused ja kiirused orbiidil

#### Energia jäävus

Ümber suure massiga taevakeha tiirleva satelliidi ($m \ll M$) mehaaniline koguenergia on selle satelliidi kineetilise ja potentsiaalse energia summa, kus kineetiline energia on kõige laialdasemalt defineeritud tsentraalsest massist kaugusel $r$ asetseva satelliidi jaoks kui töö, mis vaja teha, et tuua satelliit lõpmata kaugelt kauguseni $r$. Alljärgnevast järeldub, et $U(r) \sim -\frac{1}{r}$, mis ootuspäraselt on monotoonselt kasvav funktsionaalne seos ehk mida kaugemal on satelliit, seda suurem on selle potentsiaalne energia.
$$\begin{align}
&E = K(v) + U(r) = \text{const}. \\
&K(v) = \frac{m v^{2}}{2},  \\
& U(r) := - \int_{\infty}^{r} \vec{F}(s) \cdot d\vec{s},\\
& U(r) = -\int_{\infty}^{r} -\frac{GMm}{s^{2}}ds = -\frac{GMm}{r}. \\
\implies&  E = \frac{mv^{2}}{2} - \frac{GMm}{r} = \text{const}.
\end{align}$$

Kinnise orbiidi koguenergiat ja pikka pooltelge seob omavahel alljärgnev oluline valem:

$$E = -\frac{GMm}{2a}.$$
Kokkuvõtvalt kinnise orbiidi jaoks:

$$\underbrace{ E }_{ \text{koguenergia} } = \underbrace{ \frac{mv^{2}}{2} }_{ \text{kineetiline energia} } - \underbrace{ \frac{GMm}{r} }_{ \text{potentsiaalne energia} } = \underbrace{ -\frac{GMm}{2a} }_{ \text{koguenergia a kaudu} }.$$

#### Impulsimomendi jäävus

Impulsimoment on defineeritud kui kohavektori ja impulsi vektorkorrutise tulemusena saadud pseudovektor $$\vec{L} = \vec{r} \times \vec{p} = \text{const},$$
milles lihtsa punktmassi orbitaalliikumise puhul on impulss lihtsalt $\vec{p} = m \vec{v}$.

Olümpiaadiülesannetes vektorkorrutist pole (üldiselt) vaja ilmutatud kujul välja arvutada, kuid on tasub ikka meeles pidada, milliseid asukoha ja kiiruse vektori komponente lubab vektorkorrutis kokku korrutada.

Olgu $L:= |\vec{L}|$, $r_{\perp}$ kiirusega $\vec{v}$ ristuv asukoha komponent ning $v_{\perp}$ asukohavektoriga $\vec{r}$ ristuv kiiruse komponent. Impulsimomendi magnituudi leidmiseks piisab järgmisest valemipaarist

$$L = m r_\perp v = mr v_{\perp} = \text{const}.$$
Ainsad kohad elliptilisel orbiidil, kus võib impulsimomendi leidmiseks kogukiirust ja kaugust kokku korrutada on apoapsis ja periapsis.  
#### I ja II kosmiline kiirus

I kosmiline kiirus planeedi tsentrist mingil kaugusel $r$ ehk $v_{I}$ on tarvilik kiirus selleks, et kaugusel $r$ ringorbiit moodustada. Selle saab välja arvutada kui seada omavahel võrdseks gravitatsioonijõud ja kesktõmbekiirendus:

$$\begin{align}
& F_{c} = \frac{mv_{I}^{2}}{r}, \\
& F_{g} = \frac{GMm}{r^{2}}, \\
\implies & v_{I} = \sqrt{ \frac{GM}{r} }.
\end{align}$$
Veendume, et selline kiirus vastab kindla suurusega negatiivsele koguenergiale:

$$E_{I} = \frac{mv_{I}^{2}}{2} - \frac{GMm}{r} = \frac{GMm}{2r} -\frac{GMm}{r} = -\frac{GMm}{2r} < 0.$$

#### II kosmiline kiirus

II kosmiline kiirus planeedi tsentrist mingil kaugusel $r$ ehk $v_{II}$ on tarvilik kiirus selleks, et põgeneda planeedi gravitatsiooniväljast. See vastab olukorrale, mil orbiidi koguenergia on $E = 0$:

$$\begin{align}
&E_{II} = \frac{mv_{II}^{2}}{2} - \frac{GMm}{r} = 0, \\
\implies &v_{II} = \sqrt{ \frac{2GM}{r} }.
\end{align}$$

#### Gravitatsiooniväljast põgenemise järgne kiirus

Piiril $r\to \infty$ gravitatsiooni mõju muutub praktiliselt olematuks ning alles jäänud kineetiline energia on võrdne orbiidi koguenergiaga. Olgu $v_{0}$ II kosmilisest kiirusest suurem kiirus: 

$$\begin{align}
&v_{0} = v_{II} + \Delta v = \sqrt{ \frac{2GM}{r} } + \Delta v, \\
&E = \frac{mv_{0}^{2}}{2} - \frac{GMm}{r} = K\Big|_{r=\infty} +U(\infty) = \frac{mv_{\infty}^{2}}{2} - \cancelto{0}{\lim_{ r \to \infty } \frac{GMm}{r}} = \frac{mv^{2}_{\infty}}{2}, \Big| \frac{2}{m} \\
& \Big(\sqrt{ \frac{2GM}{r}} + \Delta v\Big)^{2} -\frac{2GM}{r} = v_{\infty}^{2}, \\
\implies& v_{\infty} = \sqrt{ \Delta v^{2} + 2\Delta v \sqrt{ \frac{2GM}{r} } } = \sqrt{ \Delta v^{2} + 2\Delta v \;v_{II}}.
\end{align}$$


---

### Ülesanded

**IOAA book 2020, 4.**
![[Pasted image 20260208180116.png]]

**EFO Lõppvoor, 7.**
![[Pasted image 20260208180037.png]]

**IOAA book 2020, 16.**
![[Pasted image 20260208180210.png]]

**NBPhO 2013.3**
![[Pasted image 20260208180543.png]]

**NBPhO 2019.1**
![[Pasted image 20260208182038.png]]

**NBPhO 2018.1**
![[Pasted image 20260208183005.png]]
![[Pasted image 20260208183018.png]]