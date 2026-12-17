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

Zdroj: [MTL Cable](https://eshop.mtlcable.cz/kabely-koaxialni-jake-pouzivat_d14848.html)

- **Středový vodič** – přenáší elektrický signál.
- **Dielektrikum** – izoluje středový vodič od stínění.
- **Fólie** – zajišťuje ochranu před elektromagnetickým rušením.
- **Opletení** – tvoří další vrstvu stínění a slouží jako vnější vodič.
- **Plášť** – chrání kabel před poškozením a vnějšími vlivy.

### Použité zdroje

- [Blackmagic Design – technické specifikace ATEM](https://www.blackmagicdesign.com/products/atemtelevisionstudio/techspecs)
- [Belden – 3G-SDI kabely](https://www.belden.com/products/cable/broadcast-cable/sdi-video-coax-cable/3g-sdi)
