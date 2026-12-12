# Core Web Vitals & Ladezeit-Check

Ein interaktives Google-Colab-Tool zur automatischen Analyse von **Core Web Vitals** (**LCP**, **CLS**, **TBT**) und Web-Performance. Das Skript crawlt ausgehend von einer oder mehreren Start-URLs automatisch wichtige Unterseiten, ruft die **Google PageSpeed Insights API** ab, bündelt wiederkehrende Probleme ohne doppelte To-Dos, ergänzt bei Bedarf zusätzliche Aufgaben über die **Gemini API** und startet den **Excel-Export (`Core_Web_Vitals_Anweisungen.xlsx`)** automatisch.

## Features

* **Automatisches Crawlen wichtiger Unterseiten:** Sammelt interne Seiten ab einer Start-URL und filtert unwichtige Pfade/Dateien (z. B. Impressum, Datenschutz, AGB, Login/Warenkorb, Medien- oder Skriptdateien) heraus. Die maximale Seitenzahl lässt sich per Regler festlegen.
* **Klare Anweisungen statt Technik-Wirrwarr:** Ordnet Probleme direkt **LCP**, **CLS** oder **TBT** zu und liefert verständliche Handlungsempfehlungen (z. B. Bilder komprimieren, WebP nutzen, Caching aktivieren, Skripte verzögern).
* **Keine doppelten To-Dos:** Globale Probleme (z. B. Server-Caching oder Stylesheets/Skripte) werden gebündelt aufgeführt; seiten- oder ressourcenspezifische Funde werden mit kurzem Dateinamen und Einsparpotenzial ergänzt.
* **Optionale Gemini-Ergänzung:** Nutzt bei vorhandenem Gemini-API-Key aktuelle Flash-/Hydrogen-Modelle mit Fallback-Kette (`gemini-3.8-flash`, `gemini-3.5-flash-lite`, `gemini-4-hydrogen`), um weitere Auffälligkeiten aus PageSpeed in zusätzliche, klare Aufgaben umzuwandeln.
* **Colab Secrets & Eingabe-UI:** Liest API-Keys automatisch aus Google Colab Secrets aus und erlaubt es Dritten, eigene Keys direkt in der Oberfläche einzutragen.
* **Automatischer Excel-Download:** Schreibt Übersicht und Aufgabenplan auf das Blatt `Auswertung` in `Core_Web_Vitals_Anweisungen.xlsx` und löst den Browser-Download automatisch aus.

## Voraussetzungen & API-Keys

1. **Google Colab** (empfohlen für `userdata` Secrets und den automatischen Download).
2. **Google PageSpeed Insights API-Key** (optional für einzelne Tests, empfohlen für mehrere Seiten und höhere Limits).
3. **Gemini API-Key** (optional für zusätzliche KI-generierte To-Dos).

### API-Keys in Google Colab Secrets hinterlegen

Klicke in der linken Seitenleiste von Google Colab auf das **Schlüssel-Symbol (Secrets)** und lege die gewünschten Einträge an (und aktiviere den Zugriff für das Notebook):

* **PageSpeed-Key:** `PAGESPEED_API_KEY` (alternativ werden auch `GOOGLE_PAGESPEED_API_KEY`, `PSI_API_KEY`, `PAGESPEED`, `MY_API_KEY`, `GOOGLE_API_KEY` oder `API_KEY` geprüft)
* **Gemini-Key:** `GEMINI_API_KEY` (alternativ `GOOGLE_API_KEY` oder `API_KEY`)

## Nutzung

1. Code in eine Zelle deines Google-Colab-Notebooks einfügen und ausführen. Das Skript installiert benötigte Pakete (`requests`, `pandas`, `openpyxl`, `ipywidgets`, `google-genai`) automatisch.
2. Prüfen, ob die Keys aus den Secrets geladen wurden, oder bei Bedarf eigene Keys in die Eingabefelder eintragen.
3. Eine oder mehrere **Start-URLs** (eine pro Zeile) in das Textfeld eingeben.
4. Mit **Max. Seiten** festlegen, wie viele Unterseiten gecrawlt und geprüft werden sollen.
5. Auf **„🚀 Crawlen & Check starten“** klicken. Nach Abschluss wird `Core_Web_Vitals_Anweisungen.xlsx` erstellt und der Download gestartet.

## Aufbau der Excel-Datei

Die Datei `Core_Web_Vitals_Anweisungen.xlsx` enthält das Arbeitsblatt **`Auswertung`** mit zwei Abschnitten:

* **Übersicht:** URL, Gesamtnote (`0–100`), Ampel-Bewertung für **LCP**, **CLS** und **TBT** sowie die Kurzangabe, woran es liegt.
* **Aufgabenplan:** Wo das Problem auftritt (`Gesamte Webseite` oder konkrete URL), Priorität (`🔴 Hoch` / `🟡 Mittel`), betroffener Bereich (`LCP`, `CLS`, `TBT`), kurze Aufgabe, konkrete Dateien/Details und Anleitung.

## Hinweis für GitHub / Teilen

Vor dem Speichern oder Hochladen auf GitHub unbedingt **Edit → Clear all outputs** ausführen, damit keine aus Secrets geladenen oder in Widgets eingegebenen API-Keys im Notebook-Output verbleiben.
