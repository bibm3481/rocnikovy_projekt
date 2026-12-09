# 🖥️ Domácí NAS na serveru HP ProLiant ML310e Gen8

> **Ročníkový projekt**
> **Autor:** Šimon Leštínský
> **Školní rok:** 2026/2027

---

## 📑 Obsah

* [Cíl projektu](#-cíl-projektu)
* [Výchozí stav](#-výchozí-stav)
* [Hardware](#-hardware)
* [Použitý software](#-použitý-software)
* [Co je NAS](#-co-je-nas)
* [Proč TrueNAS SCALE](#-proč-truenas-scale)
* [Návrh řešení](#-návrh-řešení)
* [Síťové schéma](#-síťové-schéma)
* [Architektura služeb](#-architektura-služeb)
* [Postup práce](#-postup-práce)

  * [1. Příprava serveru](#1-příprava-serveru)
  * [2. Instalace TrueNAS SCALE](#2-instalace-truenas-scale)
  * [3. Konfigurace úložiště](#3-konfigurace-úložiště)
  * [4. Nastavení síťového úložiště](#4-nastavení-síťového-úložiště)
  * [5. Nastavení Tailscale](#6-nastavení-tailscale)
  * [6. Testování](#7-testování)
* [Problémy a jejich řešení](#-problémy-a-jejich-řešení)
* [Výsledný stav](#-výsledný-stav)
* [Testování](#-testování)
* [Použité zdroje a citace](#-použité-zdroje-a-citace)
* [Doporučená literatura](#-doporučená-literatura)
* [Struktura repozitáře](#-struktura-repozitáře)

---

# 🎯 Cíl projektu

Cílem tohoto ročníkového projektu je vytvořit vlastní domácí serverové úložiště **NAS (Network Attached Storage)** využitím staršího serveru **HP ProLiant ML310e Gen8**.

Na server bude nainstalován operační systém **TrueNAS SCALE**, který bude sloužit jako základ celého řešení.

Projekt má několik hlavních částí:

* vytvoření síťového úložiště pro ukládání souborů,
* konfigurace diskového úložiště,
* zpřístupnění souborů v domácí síti,
* vytvoření bezpečného vzdáleného přístupu pomocí **Tailscale**,
* otestování funkčnosti celého systému,
* zdokumentování postupu, problémů a jejich řešení.

Výsledkem by měl být funkční domácí server, ke kterému bude možné přistupovat z počítačů a dalších zařízení v domácí síti a pomocí Tailscale také vzdáleně přes internet.

---

# 🖼️ Výchozí stav

## Stav před zahájením projektu

Před zahájením projektu mám k dispozici server:

**HP ProLiant ML310e Gen8**

Server bude využit jako základ domácího NAS.

Před samotnou instalací TrueNAS SCALE bude potřeba:

1. zkontrolovat hardware serveru,
2. zkontrolovat stav disků,
3. ověřit množství operační paměti,
4. zkontrolovat síťové připojení,
5. nastavit BIOS/firmware podle potřeby,
6. připravit instalační médium,
7. nainstalovat TrueNAS SCALE.

### Fotografie původního stavu

![HP ProLiant ML310e Gen8 – původní stav](hardware.jpg)



---

# 🔧 Hardware

## Server

| Součást    | Parametr                             |
| ---------- | ------------------------------------ |
| Výrobce    | HP                                   |
| Model      | ProLiant ML310e Gen8                 |
| Typ        | Tower server                         |
| Procesor   | Intel Xeon E3-1270 v3               |
| RAM        | 8gb ddr3                   |
| Disky      | 2 disky s 1 tera      |
| Síť        | Ethernet                             |
| RAID řadič | raid 1 mirroring |





---

## Proč jsem použil právě tento server

HP ProLiant ML310e Gen8 jsem zvolil jako základ projektu proto, že jde o skutečný serverový hardware, na kterém je možné vyzkoušet principy správy serveru, síťového úložiště a provozu dalších služeb.

Použití vlastního serveru je také vhodné pro praktické vyzkoušení technologií, které by se daly využít například v domácí síti nebo v menší firmě.

---

# 💻  software

| Software          | Účel                                                        |
| ----------------- | ----------------------------------------------------------- |
| **TrueNAS SCALE** | Operační systém a správa NAS                                |
| **ZFS**           | Souborový systém a správa úložiště                          |
| **SMB**           | Sdílení souborů v síti                                      |
| **Tailscale**     | Bezpečný vzdálený přístup k serveru                         |


---

# 📘 Co je NAS

**NAS (Network Attached Storage)** je zařízení připojené do počítačové sítě, které slouží především k ukládání a sdílení dat.

Na rozdíl od běžného externího disku není NAS určen pouze pro jeden počítač. Data mohou být dostupná více zařízením v síti.

NAS může například poskytovat:

* sdílení souborů,
* zálohování,
* multimediální knihovnu,
* streamování videa a hudby,
* vzdálený přístup,
* synchronizaci dat,
* další serverové služby.

V tomto projektu bude NAS vytvořen ze serveru **HP ProLiant ML310e Gen8**.

---

## Jak NAS funguje

Zjednodušeně funguje řešení následovně:

```text
                 ┌─────────────────┐
                 │     Internet    │
                 └────────┬────────┘
                          │
                     Tailscale
                          │
                    ┌─────▼─────┐
                    │   Router  │
                    └─────┬─────┘
                          │
                   Ethernet / LAN
                          │
                 ┌────────▼────────┐
                 │ HP ProLiant     │
                 │ ML310e Gen8     │
                 │                 │
                 │ TrueNAS SCALE   │
                 └────────┬────────┘
                          │
                 ┌────────▼────────┐
                 │    Úložiště     │
                 └─────────────────┘
```

Počítače v domácí síti mohou k serveru přistupovat například pomocí SMB.

Tailscale umožňuje přístup k serveru i mimo domácí síť bez nutnosti vystavovat jednotlivé služby přímo do veřejného internetu.

---

# 🟦 Proč TrueNAS SCALE

Pro projekt jsem si zvolil **TrueNAS SCALE**, protože je určený pro provoz síťových úložišť a poskytuje grafické rozhraní pro správu serveru.

Mezi důležité vlastnosti patří například:

* správa disků,
* ZFS,
* vytváření storage poolů,
* správa uživatelů a oprávnění,
* síťová sdílení,
* možnost provozovat další aplikace a služby,
* webové administrační rozhraní.

TrueNAS tak umožňuje vytvořit základní platformu, na které bude provozováno samotné NAS i další služby.

---

# 🏗️ Návrh řešení

Celý projekt je rozdělen do několika vrstev:

```text
┌──────────────────────────────────────┐
│              Uživatel                │
│ PC / Notebook / Mobil / TV           │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│              Síť                     │
│ LAN + Tailscale                      │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│       HP ProLiant ML310e Gen8        │
│                                      │
│            TrueNAS SCALE             │
│                                      │
│ ┌───────────┐                        │
│ │    SMB    │                        │
│ └───────────┘                        │
│                                      │
│             ZFS / Storage            │
└──────────────────────────────────────┘
```

---

# 🌐 Síťové schéma

```mermaid
flowchart LR
    Internet((Internet))
    Router[Router]
    Server["HP ProLiant ML310e Gen8"]
    TrueNAS["TrueNAS SCALE"]
    Storage["ZFS Storage"]
    PC["PC / Notebook"]
    Mobile["Mobil"]
    TV["Smart TV"]
    Tail["Tailscale"]

    Internet --> Router
    Router --> Server

    Server --> TrueNAS
    TrueNAS --> Storage

    Router --> PC
    Router --> Mobile
    Router --> TV

    Tail -. vzdálený přístup .-> Server
```

---

# 🧩 Architektura služeb

```mermaid
flowchart TD
    Hardware["HP ProLiant ML310e Gen8"]
    OS["TrueNAS SCALE"]
    ZFS["ZFS / Storage Pool"]
    SMB["SMB Share"]
    Tailscale["Tailscale"]

    Hardware --> OS
    OS --> ZFS
    ZFS --> SMB
    OS --> Tailscale
```

### Hlavní funkce

**TrueNAS SCALE**

Zajišťuje správu serveru, disků, úložiště a síťových služeb.Je založený na linuxové distribuci Debian a využívá souborový systém OpenZFS. nastaveni samotneho NAS se ale dela prez webove rozhrani . 

**SMB**

Je to protokol pro sdílení souborů . vytvoril ho ibm a pozdeji ho microsoft vylepšoval . aktualní verze protokolu je 3 která byla zavedena v roce 2008 . smb se narozdil od nfs pouziva na windows pocitacich .


**Tailscale**
je služba, která umožňuje připojit se k NAS přes internet,
aniž by připojované zařízení muselo být ve stejné místní síti. Vytváří
privátní VPN síť založenou na technologii **WireGuard**.

Tailscale používá princip peer-to-peer (P2P), takže se zařízení při
úspěšném navázání přímého spojení mohou spojovat přímo mezi sebou. Přímé
spojení může snížit latenci a zlepšit rychlost přenosu. Pokud přímé
spojení kvůli síťovým podmínkám není možné, může Tailscale využít přenos
přes zprostředkující servery.

WireGuard je open-source VPN protokol. Tailscale nad ním přidává řídicí
vrstvu, která zjednodušuje správu zařízení, kryptografických klíčů a
připojených koncových bodů.

Komunikace mezi zařízeními je šifrována. WireGuard používá šifrování
ChaCha20-Poly1305 a kryptografické klíče. Bezpečnost účtu Tailscale je
proto také důležitá -- je vhodné chránit jej silným heslem a
vícefaktorovým ověřením, pokud je dostupné.

Tailscale nabízí také bezplatný tarif, jehož limity se mohou měnit. Pro
osobní použití může být bezplatná varianta dostačující; aktuální počet
povolených zařízení a další podmínky je nutné ověřit na webu
poskytovatele.

---

# 🛠️ Postup práce

## 1. Příprava serveru

Nejdříve jsem připravil server HP ProLiant ML310e Gen8.

Kontrola zahrnuje:

* fyzický stav serveru,
* disky,
* RAM,
* síťové připojení,
* chlazení,
* napájení,
* BIOS a další nastavení.


---

## 2. Instalace TrueNAS SCALE

Nejdrive je potreba si pripravit bootovaci flashdisk ze ktereho budeme os instalovat . potrebujeme k tomu samotny iso soubor s operacnim system , ten najdeme na oficialnich strankach trunas
: https://www.truenas.com/docs/scale/24.10/gettingstarted/install/installingscale/
Poté je potřeba program která nám flashne image na flash disk . já jsem použil rufus která je open-source a zadarmo , je ale možné použit jiné programy jako třeba balena etcher.
Když máme bootovaci flashku tak ji zasuneme do pc , v biosu nastavime prioritu bootovani na flasku a mame hotovo .
instalace probiha podobne jako s jinymy os , je ale potreba si dat pozor na konfiguraci disku atd.
Když už máme os nainstalovany tak zbytek konfigurace delame prez webove rozhrani.
kdyz pc zapneme tak po chvily se nacte tato obrazovka 

nahore nad nabidkou bude ip adresa prez kterou se dostaneme do weboveho rozhrani kde budeme delat veskerou dalsi konfiguraci
dále si nastavíme statickou ip addresu a uzivatele . 

Po instalaci bylo potřeba:

* nastavit základní síťovou konfiguraci,
* zjistit IP adresu serveru,
* připojit se do webového rozhraní,
* nastavit administrátorský účet,
* provést základní konfiguraci.


![defaultni_obrazovka](btip%20-%20kopie.png)

---

## 3. Konfigurace úložiště

Pro konfiguraci disku je potreba si vybrat raid a vytvorit pool . ja jsem si vybral raid1(mirroring) a vytvoril pool z dostupnych 2 disků. pote vytvorime dataset kam budeme davat sve soubory . tady je dulezite zapnout smb nebo nfs , pro sdílení souborů . také je důležité nastavit acl a pridat ci odebrat uzivatele ktere maji mit opravneni k datasetu.

V této části projektu jsem řešil:

* detekci disků,
* vytvoření storage poolu,
* konfiguraci ZFS,
* vytvoření datasetů,
* nastavení oprávnění.

### Plánovaná struktura

```text
Storage Pool
│
├── data
│   ├── dokumenty
│   ├── fotografie
│   └── ostatní
│
└── media
    └── hudba
```

## 4. Nastavení síťového úložiště

Pro přístup k souborům z počítačů v síti jsem nastavil sdílení pomocí **SMB**.

Cílem bylo, aby bylo možné například z počítače ve stejné síti otevřít sdílenou složku NASu a pracovat se soubory podobně jako s běžnou síťovou složkou.
Pro připojení z windows v lokalní síti si otevřeme průzkumníka souborů a přidáme si umístění v síti . zadáme ip adresu serveru a cestu ke slozce například : \\192.168.1.111\slozka .
poté se přihlásíme uzivatelskymy udaji ktere jsme si vytvorily ve webovem rozhrani a uzivatel ma opravneni do slozky.

### Test

```text
PC
 │
 │ SMB
 ▼
TrueNAS SCALE
 │
 ▼
ZFS Dataset
```

> **TODO:** Doplnit screenshot konfigurace SMB a ukázku přístupu z Windows.

---



# 🌐 6. Nastavení Tailscale

Pro vzdálený přístup k serveru jsem zvolil **Tailscale**.

taiscale si naistalujeme na nas v kolonce aplikace . vytvoříme si ůčet a vygenerujeme klíč který poté zadáme do nas . poté jen pridáme jednotlivá zařízení . kdyz se budeme tedy chtit pripojit napřiklad z laptopu na dovolené , otevřeme si taiscale a spustíme ho . vybereme nas a zkopírujeme jeho ip adresu . pote budeme postupovat stejne jako by jsme byly v lokalni siti .

### Princip

```text
                 INTERNET
                     │
          ┌──────────┴──────────┐
          │                     │
       Notebook               Mobil
          │                     │
          └────── Tailscale ────┘
                     │
                     ▼
            HP ProLiant Server
                     │
                TrueNAS SCALE
                     │
               ┌─────┴
               │           
              SMB       
```

V této části jsem řešil:

* instalaci Tailscale,
* přihlášení zařízení,
* připojení serveru do Tailscale sítě,
* ověření přístupu z externí sítě,

![Tailscale](img/tailscale.jpg)

> **TODO:** Doplnit screenshot konfigurace.

---

# ⚠️ Problémy a jejich řešení

Důležitou součástí projektu není pouze výsledný stav, ale také problémy, které se během práce objevily.

| # | Problém   | Příčina   | Řešení    |
| - | --------- | --------- | --------- |
| 1 | nefunkční disk | stáří | výměna |


## Podrobnější popis problémů

### Problém 1 – *Název problému*

**Situace:**
všiml jsem si že system nerozpoznal disk 

**Příčina:**
disk byl dlouho nepoužívaná a byl už poměrně starý

**Řešení:**
vzhledem k tomu ze disk byl uz stary a ani po zapojeni do jineho pc nebyl rozpoznan jsem disk vyměnil

**Výsledek:**
měl jsem 2 funkční disky
---

# 🧪 Testování

Po dokončení konfigurace je potřeba ověřit, že jednotlivé části fungují samostatně i společně.

## Test 1 – Přístup k NAS v LAN

* [ ] PC se připojí k SMB sdílení
* [ ] lze vytvořit soubor
* [ ] lze soubor přečíst
* [ ] lze soubor smazat
* [ ] oprávnění fungují jak mají

---

---

## Test 3 – Tailscale

* [ ] server je dostupný přes Tailscale
* [ ] připojení funguje mimo domácí Wi-Fi

---



# 🏁 Výsledný stav

Po dokončení projektu by měl server poskytovat následující služby:

```text
                  HP ProLiant ML310e Gen8
                            │
                     TrueNAS SCALE
                            │
          ┌─────────────────┼
          │                 │                
       Storage              SMB           
          │                 │                 
          │                 │          
          │                 │                 
          └─────────────────┼
                            │
                         Tailscale
                            │
                     Vzdálený přístup
```


#

# 📚 Použité zdroje a citace

Při zpracování projektu budu používat především oficiální dokumentaci výrobců a autorů použitých technologií.

Každý důležitý externí zdroj použitý při řešení bude uveden také v této části.

## Zdroje použité při řešení

1. **TrueNAS **
   https://www.truenas.com/
   https://www.youtube.com/watch?v=67KtKoW4IM0&t=2s
   https://truenasguide.com/posts/truenas-scale-vs-core-2026/
   https://www.reddit.com/r/truenas/comments/1hyup36/difference_between_truenas_scale_and_truenas/
   https://www.danieldemmel.me/blog/installing-and-configuring-truenas-scale-for-home-use


3. **Tailscale ** 
   https://tailscale.com/
   https://www.makeuseof.com/i-put-my-entire-home-server-on-tailscalethen-it-became-a-burden/
   https://narrowlink.com/docs/comparisons/tailscale
   https://www.youtube.com/watch?v=o0Py62k63_c
   

# 📖 Doporučená literatura a další zdroje

Tato část obsahuje zdroje, ze kterých se lze o problematice dozvědět více, i když nemusely být přímo použity při řešení projektu.

* dokumentace TrueNAS : https://www.truenas.com/docs/
* dokumentace Tailscale : https://tailscale.com/docs
* materiály o síťových úložištích a zálohování.

---

# 📁 Struktura repozitáře

```text
.
├── README.md
│
├── img/
│   ├── puvodni-stav.jpg
│   ├── server.jpg
│   ├── hardware.jpg
│   ├── priprava-serveru.jpg
│   ├── instalace-truenas.jpg│  
│   └── tailscale.jpg
│
├── schemata/
│   ├── zapojeni.png
│   ├── architektura.png
│   └── myslenkova-mapa.png
│
├── docs/
│   ├── postup.md
│   ├── problemy.md
│   └── testovani.md
│
└── video/
    └── odkaz.md
``
