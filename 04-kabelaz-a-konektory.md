# 4. Kabeláž a konektory

Při zapojování videorežie používáme několik druhů kabelů, které slouží k přenosu obrazu, zvuku, dat nebo k napájení jednotlivých zařízení. Pro správné zapojení techniky je důležité vědět, k čemu jednotlivé kabely slouží a kam se zapojují.

## 4.1 SDI

SDI (Serial Digital Interface) je rozhraní používané především v profesionální televizní a kamerové technice. Slouží k přenosu digitálního obrazového signálu a zároveň umožňuje přenášet také zvuk.

K přenosu používáme koaxiální kabel s charakteristickou impedancí 75 Ω, který je zakončen BNC konektory. Výhodou těchto konektorů je jejich otočný zajišťovací mechanismus, díky kterému nedochází tak snadno k nechtěnému odpojení kabelu.

### Základní technické parametry

| Parametr | Hodnota |
|---|---|
| Typ kabelu | Koaxiální |
| Konektor | BNC |
| Charakteristická impedance | 75 Ω |
| Typ signálu | Digitální |
| Přenos obrazu a zvuku | Ano |

Existuje několik standardů SDI, které se liší především přenosovou rychlostí.

| Standard | Přenosová rychlost | Příklad rozlišení |
|---|---:|---|
| HD-SDI | 1,485 Gb/s | 1080i50 |
| 3G-SDI | 2,97 Gb/s | 1080p50 |
| 6G-SDI | 5,94 Gb/s | 2160p25 |
| 12G-SDI | 11,88 Gb/s | 2160p50 |

Námi používaná videorežie podporuje HD-SDI a 3G-SDI.

### Využití v praxi

SDI kabely využíváme především k propojení kamer a optických převodníků s videorežií. Kabel zapojujeme z výstupu (SDI OUT) jednoho zařízení do vstupu (SDI IN) druhého zařízení.

### Výhody

- Pevné zajištění konektoru.
- Možnost přenosu obrazu na větší vzdálenosti.
- Přenos obrazu a zvuku jedním kabelem.

### Nevýhody

- Omezená délka kabelu v závislosti na jeho kvalitě a přenosové rychlosti.
- Na velké vzdálenosti je výhodnější použít optický přenos.

### Vnitřní konstrukce koaxiálního kabelu

![Konstrukce koaxiálního kabelu](koaxiální_kabel.jpg)

*Obr. 1 – Konstrukce koaxiálního kabelu.*

Zdroj: MTL CABLE. *Koaxiální kabely pro televizní příjem: co byste měli vědět a jaké jsou nejlepší?* [online]. 24. 2. 2026 [cit. 2027-01-01]. Dostupné z: https://eshop.mtlcable.cz/kabely-koaxialni-jake-pouzivat_d14848.html

- **Středový vodič** – přenáší elektrický signál.
- **Dielektrikum** – izoluje středový vodič od stínění.
- **Fólie** – zajišťuje ochranu před elektromagnetickým rušením.
- **Opletení** – tvoří další vrstvu stínění a slouží jako vnější vodič.
- **Plášť** – chrání kabel před poškozením a vnějšími vlivy.

### Použité zdroje

- BLACKMAGIC DESIGN. *ATEM Television Studio HD8 ISO – Technical Specifications.* [online]. Technický list, 7 stran. Bez uvedení data vydání. [cit. 2027-01-01]. Dostupné z: [Technický list](https://www.blackmagicdesign.com/api/print/to-pdf/products/atemtelevisionstudio/techspecs/W-APS-21?filename=atem-television-studio-hd8-iso-techspecs.pdf).
- BELDEN. *3G SDI.* [online]. Bez uvedení data vydání. [cit. 2027-01-01]. Dostupné z: https://www.belden.com/products/cable/broadcast-cable/sdi-video-coax-cable/3g-sdi


## 4.2 Optické kabely a převodníky

Optické kabely využíváme především v případech, kdy se kamera nachází ve větší vzdálenosti od videorežie.

Na rozdíl od SDI kabelu, který přenáší elektrický signál, využívá optický kabel k přenosu informací světlo. To prochází tenkým optickým vláknem, které je nejčastěji vyrobeno ze skla.

### Princip optického přenosu

Uvnitř optického vlákna se nachází jádro a optický plášť. Díky rozdílným indexům lomu těchto materiálů dochází k úplnému odrazu světla, které je tak vedeno uvnitř vlákna.

### Typy optických vláken

| Typ | Využití |
|---|---|
| Singlemode (jednovidové) | Přenos na velké vzdálenosti |
| Multimode (mnohovidové) | Přenos na kratší vzdálenosti |

### Optické převodníky

Optický převodník je zařízení, které umožňuje převádět elektrický SDI signál na optický signál nebo naopak.

Pokud kamera nemá vlastní optický výstup, je nutné použít převodník na straně kamery a druhý převodník na straně videorežie.

### Využití v praxi

Optický přenos využíváme například u kamery, která pořizuje celkový záběr pódia a nachází se ve větší vzdálenosti od režie.

Optický kabel připojíme k převodníku, ze kterého následně vedeme SDI kabel do jednoho ze vstupů videorežie.

### Výhody

- Možnost přenosu signálu na velké vzdálenosti.
- Nízký útlum signálu.
- Odolnost proti elektromagnetickému rušení.
- Malá hmotnost kabelu.

### Nevýhody

- Citlivost na přílišné ohýbání kabelu.
- Citlivost optických konektorů na nečistoty.
- Nutnost použití kompatibilních optických modulů nebo převodníků.

### Schéma zapojení

![Schéma optického přenosu](a8c83f2a-6ebf-4a60-9034-9bc4d0e38f23.png)

*Obr. 2 – Princip přenosu obrazového signálu pomocí optického kabelu.*

Zdroj: Vlastní návrh, grafické zpracování pomocí ChatGPT.

### Použité zdroje

- THE FIBER OPTIC ASSOCIATION. *The FOA Reference Guide to Fiber Optics – Optical Fiber.* [online]. © 1999–2018. [cit. 2027-01-01]. Dostupné z: https://www.thefoa.org/tech/ref/basic/fiber.html
- BLACKMAGIC DESIGN. *Mini Converters.* [online]. Bez uvedení data vydání. [cit. 2027-01-01]. Dostupné z: https://www.blackmagicdesign.com/products/miniconverters

## 4.3 HDMI

HDMI (High-Definition Multimedia Interface) je rozhraní sloužící k přenosu digitálního obrazu a zvuku. Nejčastěji se s ním setkáváme u televizorů, počítačů, monitorů a kamer.

Oproti SDI se HDMI využívá především k propojení zařízení na kratší vzdálenosti.

### Základní technické parametry

| Parametr | Hodnota |
|---|---|
| Typ signálu | Digitální |
| Přenos obrazu a zvuku | Ano |
| Počet kontaktů běžného konektoru | 19 |
| Podporované rozlišení | Závisí na verzi rozhraní a kabelu |

### Typy konektorů

- **HDMI (typ A)** – běžný konektor používaný u monitorů, televizorů a další techniky.
- **Mini HDMI (typ C)** – menší konektor používaný například u fotoaparátů a kamer.
- **Micro HDMI (typ D)** – nejmenší z těchto tří konektorů, používaný u kompaktních zařízení.

<img src="Srovnání tří typů HDMI konektorů.png" width="500" alt="Typy HDMI konektorů">
*Obr. 3 – Porovnání typů HDMI konektorů.*

Zdroj: Ilustrace vytvořená pomocí ChatGPT.

### Využití v praxi

U videorežie můžeme HDMI využít především k připojení monitoru, na kterém sledujeme Multiview. Díky tomu máme přehled o obrazu z jednotlivých kamer, připraveném záběru a výsledném přenosu.

HDMI lze využít také k propojení kamery s vysílačem bezdrátového přenosu obrazu.

### Výhody

- Přenos obrazu a zvuku jedním kabelem.
- Široká dostupnost.
- Podpora vysokého rozlišení.
- Jednoduché zapojení.

### Nevýhody

- Běžné konektory nemají zajišťovací mechanismus jako BNC.
- Omezená délka běžného pasivního kabelu.
- Možnost nechtěného odpojení konektoru.

<img src="kabel-premiumcord-gold-hdmi-10m-high-speed-ethernet-zlacene-konektory-image1-big_ies2803405.jpg" width="350" alt="HDMI kabel">
*Obr. 4 – HDMI kabel s konektory typu A.*
Zdroj: ABCTECH. *Kabel PremiumCord GOLD HDMI 10m High Speed + Ethernet, zlacené konektory.* [online]. [cit. 2027-01-01]. Dostupné z: [ABCtech.cz](https://www.abctech.cz/kabel-premiumcord-gold-hdmi-10m-high-speed-ethernet-zlacene-konektory_d2478.html).


### Použité zdroje

- HDMI LICENSING ADMINISTRATOR. *HDMI Cables – Different Cable Types.* [online]. Bez uvedení data vydání. [cit. 2027-01-01]. Dostupné z: https://www.hdmi.org/resource/cables
- BLACKMAGIC DESIGN. *ATEM Television Studio HD8 ISO – Technical Specifications.* [online]. Technický list, 7 stran. Bez uvedení data vydání. [cit. 2027-01-01]. Dostupné z: [Technický list](https://www.blackmagicdesign.com/api/print/to-pdf/products/atemtelevisionstudio/techspecs/W-APS-21?filename=atem-television-studio-hd8-iso-techspecs.pdf).
