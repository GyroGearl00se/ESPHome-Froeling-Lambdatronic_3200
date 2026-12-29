# Home Assistant Packages (`packages/` oder `integrations/`)

In diesem Ordner liegen optionale **Home Assistant Packages** für die Fröling Lambdatronic 3200 – komplett ohne externe Datenbank und neustartsicher:

| Datei | Funktion | Passende Dashboard-Ansicht |
|---|---|---|
| `froeling_tankbuch.yaml` | Pellet-Tankbuch inkl. optionaler Rechnungsnummer, Preis-Verlauf (`€/t`, `€/kWh`) & Reset-Erkennung | `ha_dashboard/view_dashboard_tankbuch.yaml` |
| `froeling_wartungsbuch.yaml` | Wartungs- & Reinigungsbuch (Komplettreinigung, Zyklon, Kaminkehrer, Betriebsstunden & Kosten) | `ha_dashboard/view_dashboard_wartung.yaml` |
| `froeling_push.yaml` | Push-Benachrichtigungen für bis zu 3 frei wählbare Geräte (Störungen, Druck, Asche, Pellets, Mischer) | `ha_dashboard/view_dashboard_wartung.yaml` |
| `froeling_puffer_zyklen.yaml` | Optional: Ø Heizdauer & Ø Puffer-Reichweite aus den letzten 30 Zyklen | automatisch in `ha_dashboard_2026.yaml` |
| `froeling_pellet_marktpreis.yaml` | Optional: Tagesgenauer HeizPellets24-Marktpreis (€/t, ohne API-Key) als Vergleichslinie im Tankbuch | automatisch in `ha_dashboard_2026.yaml` |
| `froeling_witterung.yaml` | Optional: Heizgradtage (HGT nach VDI 2067) & witterungsbereinigter Verbrauch (`kWh/HGT`) | automatisch in `ha_dashboard_2026.yaml` |

> Alle Packages sind komplett optional. Die passenden Karten im `ha_dashboard_2026.yaml` blenden sich automatisch ein, sobald das jeweilige Package vorhanden ist.

---

## Schritt-für-Schritt: Ordner `packages` (oder `integrations`) in Home Assistant anlegen

> **Hinweis zum Ordnernamen:** Standardmäßig wird in Home Assistant der Ordner **`packages`** genutzt. Viele Anwender nennen den Ordner aber auch **`integrations`**. Beides funktioniert identisch – wichtig ist nur, dass der Name in der `configuration.yaml` zum Ordnernamen passt.

### 1. Ordner in `/config/` erstellen
Öffne deinen Home Assistant Konfigurationsordner (`/config/`) über **Studio Code Server**, **File Editor** oder **Samba Share**:
- Lege direkt in `/config/` einen neuen Ordner an:
  - **`/config/packages`** *(oder alternativ **`/config/integrations`**)*

### 2. Ordner in der `/config/configuration.yaml` einbinden
Öffne `/config/configuration.yaml` und ergänze den `packages:`-Eintrag unter `homeassistant:`:

**Variante A – mit Ordnername `packages` (Standard):**
```yaml
homeassistant:
  packages: !include_dir_named packages
```

**Variante B – mit Ordnername `integrations`:**
```yaml
homeassistant:
  packages: !include_dir_named integrations
```

> [!IMPORTANT]
> Falls in deiner `configuration.yaml` bereits ein Block `homeassistant:` existiert, füge **kein zweites `homeassistant:`** hinzu, sondern ergänze die Zeile `packages: !include_dir_named ...` einfach mit **2 Leerzeichen Einrückung** direkt darunter.

### 3. Gewünschte YAML-Dateien kopieren
Kopiere eine oder mehrere Dateien aus diesem Ordner in deinen neu angelegten Ordner (`/config/packages/` bzw. `/config/integrations/`):
- `froeling_tankbuch.yaml`
- `froeling_wartungsbuch.yaml`
- `froeling_push.yaml`

### 4. Konfiguration prüfen & Home Assistant neu starten
1. In Home Assistant öffnen: **Entwicklerwerkzeuge → YAML**
2. Auf **„Konfiguration prüfen“** klicken → muss grün (**„Konfiguration hindert Home Assistant nicht am Starten!“**) sein.
3. **Home Assistant einmal vollständig neu starten** *(ein reiner YAML-Reload reicht beim erstmaligen Anlegen neuer `input_*`-Helfer nicht aus)*.

---

## Hinweise & Anpassung

- **ESPHome-Gerätename:** Alle Packages gehen vom Standard-Namen `esphome: name: froeling` aus `froeling.yaml` aus (`sensor.froeling_*`). Falls dein ESPHome-Gerät anders heißt, passe die entsprechenden `entity_id`-Namen in den Dateien kurz per Suchen & Ersetzen an.
- **Push-Center einrichten:** Nach dem Neustart kannst du deine Empfänger-Geräte (`notify.mobile_app_...`) direkt in der Dashboard-Ansicht `Wartung` unter **„Empfänger-Geräte auswählen“** eintragen und per **„Test-Push“** prüfen.
- **Tipp:** In `packages/` (bzw. `integrations/`) darfst du beliebig viele `.yaml`-Dateien ablegen – Home Assistant lädt automatisch alle Dateien aus diesem Ordner.

