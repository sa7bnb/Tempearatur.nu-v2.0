# Temperatur.nu v2.0

Wifi-ansluten temperaturgivare som rapporterar utetemperaturen till **[temperatur.nu](https://www.temperatur.nu/)**.
Byggd kring en **Seeed Studio XIAO ESP32C3** och en eller två **DS18B20**. Ingen display behövs: allt ställs in från mobilen eller datorn via givarens egna webbsidor.

Utvecklad av **A. Isaksson, SA7BNB** — 2026

<p align="center">
  <img src="3D.png" width="380" alt="Kretskortet TEMPERATUR.NU V2.0">
  &nbsp;&nbsp;
  <img src="images/03-oversikt.png" width="230" alt="Konfigurationssidan, översikt">
</p>

> *English: Wi-Fi temperature logger for the Swedish weather site temperatur.nu, built on a Seeed Studio XIAO ESP32C3 with one or two DS18B20 sensors. No display; setup and configuration are done in the browser. Documentation is in Swedish.*

## Ladda ner

| Fil | Innehåll |
|---|---|
| [`TempNuReporter.ino`](TempNuReporter.ino) | Firmware: wifi, sensorer, rapportering, webbserver |
| [`pages.h`](pages.h) | Webbsidorna som givaren visar |
| [`Manual.pdf`](Manual.pdf) | Användarmanual med bilder |
| [`Gerber_…V2.0_2026-12-03.zip`](Gerber_XIAO-ESP32-C5-TEMPERATUR.NU-V2.0_PCB_XIAO-ESP32-C5-TEMPERATUR.NU-V2.0_2026-12-03.zip) | Gerber-filer för tillverkning av kretskortet |
| [`BOM_…V2.0_2026-12-03.csv`](BOM_XIAO-ESP32-C5-TEMPERATUR.NU-V2.0_2026-12-03.csv) | Komponentlista för kretskortet |
| [`PickAndPlace_…V2.0_2026-12-03.csv`](PickAndPlace_PCB_XIAO-ESP32-C5-TEMPERATUR.NU-V2.0_2026-12-03.csv) | Placeringsfil för maskinmontering |
| [`2D.png`](2D.png), [`3D.png`](3D.png) | Kretskortet i 2D och 3D |
| [`Borrjigg.stl`](Borrjigg.stl) | 3D-utskrivbar borrjigg för USB-C-hålet i lådan |

Hämta allt på en gång med **Code → Download ZIP** uppe till höger.

## Vad den gör

Givaren mäter temperaturen var femte sekund och skickar mätvärdet till https://www.temperatur.nu/ med jämna mellanrum (varannan minut som standard). Där visas stationen tillsammans med andra mätpunkter i Sverige.

Sitter två givare på kortet rapporteras bara den som visar **lägst** temperatur. Med en givare i varje väderstreck slipper man på så sätt solpåverkan.

## Funktioner

- **Wifi-inställning utan app.** Givaren startar som accesspunkt, söker efter nätverk och låter dig välja och ange lösenord i webbläsaren.
- **Konfigurationssida** med aktuell temperatur, graf över de senaste timmarna, båda givarnas värden, wifi-styrka och svaret från temperatur.nu.
- **Två rapporteringsmetoder:** PIN (samma protokoll som Temperatur.nu Reporter) eller hashkod.
- **Valbart rapportintervall**, 1–30 minuter.
- **Kalibrering** av mätvärdet i steg om 0,1 °C.
- **Firmware-uppdatering** direkt från webbsidan.
- **Valfritt lösenord** för konfigurationssidan.
- **Två nivåer av återställning** via RESET-knappen, där den hårda ger enheten en helt ny identitet.
- **Återhämtar sig själv** efter strömavbrott och wifi-bortfall.

## Hårdvara

| Antal | Komponent | Kommentar |
|---|---|---|
| 1 | Seeed Studio XIAO ESP32C3 | Med tillhörande wifi-antenn |
| 1 | Kretskort TEMPERATUR.NU V2.0 | Se nedan |
| 1–2 | [Temperaturgivare DS18B20, vattentät metallsond, 1 m](https://www.electrokit.com/temperatursensor-vattentat-metall-ds18b20) | Electrokit 41019155 |
| 1 | [Apparatlåda 64×58×35 mm, IP65, grå ABS](https://www.electrokit.com/apparatlada-64x58x35mm-ip65-gra-abs) | Electrokit 41037672 (Gainta G302) |
| 1 | Borrjigg, 3D-utskriven | [`Borrjigg.stl`](Borrjigg.stl) |
| 1 | USB-C-kabel och USB-laddare 5 V | Strömförsörjning |

### Kretskort

Kretskortet är ett bärarkort som XIAO-modulen löds fast på. Det har pull-up-motståndet (R1, 4,7 kΩ), en RESET-knapp och två skruvplintar för givarna. Båda plintarna går till samma dataledning. Kortet passar XIAO ESP32-C3, -S3 och -C5.

<p align="center">
  <img src="images/kort-oversikt.png" width="820" alt="Kretskortets delar">
</p>

Med Gerber-filen beställer du tomma kort hos valfri kretskortstillverkare. Med BOM och placeringsfil kan tillverkaren även montera komponenterna.

<p align="center">
  <a href="2D.png"><img src="2D.png" width="420" alt="Kretskortet i 2D"></a>
</p>

### Koppling

Givarna ansluts i skruvplintarna. Följ märkningen på kortet.

<p align="center">
  <img src="images/koppling-givare.png" width="820" alt="Så ansluts DS18B20 i skruvplinten">
</p>

| DS18B20 | Plint | 
|---|---|
| Röd | +5V |
| Gul | D10 |
| Svart (eller vit) | GND |

| Funktion | Pinne på XIAO | GPIO på ESP32C3 |
|---|---|---|
| 1-Wire (DS18B20) | D10 | 10 |
| RESET-knapp | D1 | 3 |

Firmwaren anger pinnarna som GPIO-nummer för XIAO ESP32C3. På XIAO ESP32-S3 och -C5 har D10 och D1 andra GPIO-nummer, så `ONE_WIRE_PIN` och `BUTTON_PIN` i `TempNuReporter.ino` måste då ändras.

### Låda

Kortet monteras i apparatlådan. Skriv ut [`Borrjigg.stl`](Borrjigg.stl) och använd den som mall när du borrar eller fräser upp hålet för USB-C-porten. Gör även en tät genomföring för givarkablarna, till exempel med en kabelförskruvning. Montera lådan med USB-öppningen nedåt och skyddat från regn.

## Bygga och ladda upp

1. Installera **Arduino IDE** och ESP32-stödet (Boards Manager: *esp32* från Espressif).
2. Installera biblioteken **OneWire** (Paul Stoffregen) och **DallasTemperature** (Miles Burton) via Library Manager.
3. Skapa en mapp som heter `TempNuReporter` och lägg `TempNuReporter.ino` och `pages.h` i den. Arduino IDE kräver att mappen har samma namn som `.ino`-filen.
4. Öppna `TempNuReporter.ino` och välj inställningar under *Tools*:

   | Inställning | Värde |
   |---|---|
   | Board | XIAO_ESP32C3 |
   | USB CDC On Boot | Enabled |
   | Partition Scheme | Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS) |

5. Ladda upp via USB.

Utvecklad mot arduino-esp32 3.3.9.

## Kom igång

<p align="center">
  <img src="images/kom-igang.png" width="860" alt="Kom igång i fem steg">
</p>

1. Anslut antennen till XIAO-modulen och strömsätt givaren. Den öppnar wifi-nätverket **Temperatur-XXXXXX**.
2. Anslut med mobilen. Inställningssidan öppnas automatiskt, annars: `http://192.168.4.1/`
3. Välj ditt wifi, ange lösenordet och tryck **Anslut**.
4. Öppna konfigurationssidan på `http://temperatur-xxxxxx.local/` eller IP-adressen som visas.
5. Registrera stationen på [temperatur.nu/nystation](https://www.temperatur.nu/nystation) med **PIN-koden** från sidan.

<p align="center">
  <img src="images/01-wifi-natverk.png" width="230" alt="Välj nätverk">
  <img src="images/02-wifi-losenord.png" width="230" alt="Ange lösenord">
  <img src="images/04-installningar.png" width="230" alt="Inställningar">
</p>

Hela genomgången med bilder finns i **[användarmanualen (PDF)](Manual.pdf)**.

## Rapportering till temperatur.nu

| Metod | Adress |
|---|---|
| PIN (standard) | `http://report.temperatur.nu/rapportera_v2.php?pin=…&mac=…&t=…&n=…&u=…` |
| Hashkod | `https://www.temperatur.nu/rapportera.php?hash=…&t=…` |

- Temperaturen skickas med en decimal.
- Misslyckas en rapport görs ett nytt försök efter 60 sekunder.
- PIN-koden beräknas från enhetens MAC-adress.

## Återställning

<p align="center">
  <img src="images/aterstallning.png" width="860" alt="Återställning med RESET-knappen">
</p>

| RESET-knappen | Resultat |
|---|---|
| Håll minst 5 s och släpp | Alla inställningar raderas. PIN och MAC behålls. |
| Håll minst 15 s | Hård återställning: allt raderas och enheten får ny slumpad PIN och MAC. |

Kortet har ingen lysdiod som kvitterar, så räkna sekunderna med lite marginal. Efter en hård återställning uppträder givaren som en helt ny enhet, både mot temperatur.nu och mot routern, och nätverksnamnet **Temperatur-XXXXXX** får nya tecken. Båda återställningarna finns även som knappar under fliken *Underhåll*.

<p align="center">
  <img src="images/05-underhall.png" width="270" alt="Underhåll">
</p>

## Statuslampa (valfri)

XIAO ESP32C3 har ingen lysdiod som programmet kan styra, så firmwaren levereras med lampan avstängd (`LED_PIN -1`). Kopplar du in en egen lysdiod med motstånd på en ledig pinne och anger den i `LED_PIN` visar den:

| LED | Betydelse |
|---|---|
| Blinkar två gånger per sekund | Accesspunkt, väntar på wifi-inställning |
| Blinkar långsamt vid start | Ansluter till sparat wifi |
| Kort blink | En rapport skickas |
| Snabb blink, sedan fast sken | RESET-knappen hålls in. Fast sken betyder att 5 s har gått. |
| Släckt | Normal drift |

## Tack

Rapporteringsprotokollet med PIN följer [Temperatur.nu Reporter v2.5](https://www.temperatur.nu/), vars ESP32-C3-version var utgångspunkten för det här projektet.

Föregångaren för ESP32-C3 Super Mini finns kvar i [sa7bnb/Temperatur.nu-logger](https://github.com/sa7bnb/Temperatur.nu-logger).

---

Utvecklad av A. Isaksson, SA7BNB — 2026
