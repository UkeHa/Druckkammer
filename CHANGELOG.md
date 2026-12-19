# Changelog

Alle relevanten Änderungen und neuen Funktionen von **Druckkammer** werden in dieser Datei dokumentiert.  
Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

---

## [Unreleased]

### Geändert (Changed)
- NuGet-Pakete aktualisiert:
  - `Druckkammer.Web`:
    - `Microsoft.AspNetCore.Authentication.OpenIdConnect` (`11.0.0` → `11.0.1`)
    - `Microsoft.AspNetCore.Identity.EntityFrameworkCore` (`11.0.0` → `11.0.1`)
    - `Microsoft.EntityFrameworkCore.Sqlite` (`11.0.0` → `11.0.1`)
    - `MudBlazor` (`9.14.0` → `9.16.0`)
    - `QRCoder` (`1.8.1` → `1.10.0`)
  - `Druckkammer.Tests`:
    - `coverlet.collector` (`6.0.4` → `10.1.1`)
    - `Microsoft.NET.Test.Sdk` (`17.14.1` → `18.13.0`)
    - `xunit.runner.visualstudio` (`3.1.5` → `4.0.2`)

### Behoben (Fixed)
- Transitive Sicherheitswarnung `NU1903` ([GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)) durch explizites Anheben von `Microsoft.Bcl.Cryptography` auf `11.0.1` in `Druckkammer.Web.csproj` behoben.
- EF-Core-Analyzer-Warnung `EF1003` in `ManagedStorageService.CreateSqliteBackupBytesAsync` durch Umstellung auf parametrisiertes `ExecuteSqlAsync($"VACUUM INTO {tempBackupFile};")` behoben.

---

## [0.3.0] – 2026-11-18

### Hinzugefügt (Added)
- **Kuratoren-Editor & Tag-Manager**:
  - Direktes Bearbeiten von Modell-Metadaten (*Titel*, *Creator/Studio*, *Release-Monat*, *Beschreibung*, *D&D-Kreaturengröße*) sowie Live-Zuordnung zu **Collections** und **Tags** auf der Modell-Detailseite ([`ModelDetail.razor`](src/Druckkammer.Web/Components/Pages/Library/ModelDetail.razor)).
  - Löschen einzelner Dateien oder ganzer Modelle sowie Löschen von Collections ([`CollectionsPage.razor`](src/Druckkammer.Web/Components/Pages/Library/CollectionsPage.razor)).
  - Integrierter **Tag-Manager** im Modell-Katalog ([`LibraryCatalog.razor`](src/Druckkammer.Web/Components/Pages/Library/LibraryCatalog.razor)) und Schnell-Tag-Anlage auf der Modell-Detailseite.
- **Multi-Modell-ZIP-Splitter**:
  - Neuer Modus beim ZIP-Bundle-Upload ([`UploadModelDialog.razor`](src/Druckkammer.Web/Components/Shared/UploadModelDialog.razor) & [`ManagedStorageService.cs`](src/Druckkammer.Web/Services/ManagedStorageService.cs)), der große Monats-Archive anhand ihrer Unterordner automatisch in mehrere eigenständige `ModelItem`-Einträge innerhalb einer gemeinsamen Collection aufteilt.
- **Automatischer Hintergrund-Ordnerscanner (`BackgroundService`)**:
  - Zeitgesteuerter [`LibraryScannerBackgroundService`](src/Druckkammer.Web/Services/LibraryScannerBackgroundService.cs) für periodische Scans des `/import`-Verzeichnisses (im Admin-Menü unter `/admin` aktivierbar mit frei wählbarem Minuten-Intervall und Anzeige des letzten automatischen Laufs).
- **Drucker im eigenen Benutzerprofil & Live-Bauraum-/Druckplatten-Check**:
  - Jeder Benutzer kann unter `/account` bzw. `/account/security` ([`AccountSecurity.razor`](src/Druckkammer.Web/Components/Pages/Auth/AccountSecurity.razor)) sowie unter `/inventory` seine eigenen **Resin- (SLA) und Filament-Drucker (FDM)** mit exakter Druckplattengröße ($X \times Y$ in mm) und Bauhöhe ($Z$ in mm) hinterlegen – inklusive **Schnell-Vorlagen (Presets)** für gängige Modelle (*Elegoo Saturn 4 Ultra*, *Mars 5 Ultra*, *Anycubic Photon Mono M7 Pro*, *Phrozen Mighty Revo*, *Bambu Lab P1S/X1C/A1 Mini*, *Prusa MK4S*).
  - **Live-Bauraum-Prüfung im Maßstabs-Umrechner** ([`CreateRequestDialog.razor`](src/Druckkammer.Web/Components/Shared/CreateRequestDialog.razor)): Prüft beim Skalieren und Ändern der Stückzahl in Echtzeit gegen alle eingerichteten Drucker, ob das Modell auf die Druckplatte passt (inkl. Erkennung einer 90°-Drehung auf der $X/Y$-Platte und Warnung bei Überschreitung der maximalen $Z$-Bauhöhe).
  - **Druckplatten-Flächenbelegung ($X \times Y$) & $Z$-Limit auf Buildplates** ([`BuildplatesPage.razor`](src/Druckkammer.Web/Components/Pages/Queue/BuildplatesPage.razor)): Zeigt beim Zusammenstellen einer Buildplate den prozentualen Flächenverbrauch auf der Druckplatte des gewählten Druckers sowie die höchste Figur im Verhältnis zum $Z$-Limit an.
- **Resin-Belichtungsprofile (`ExposureProfile`)**:
  - Speichern erprobter Slicer-Parameter (*Layerhöhe in mm*, *Normal Exposure in s*, *Bottom Exposure in s*, *Bottom Layers*, *Lift-Distanz & Speed*, *Notizen*) pro Drucker- und Resin-Kombination unter `/inventory` ([`InventoryPage.razor`](src/Druckkammer.Web/Components/Pages/Inventory/InventoryPage.razor)).
  - Automatische Einblendung des passenden Belichtungs-Spickzettels direkt auf den Buildplates unter `/batches` ([`BuildplatesPage.razor`](src/Druckkammer.Web/Components/Pages/Queue/BuildplatesPage.razor)).
- **Echtes Drag-&-Drop auf dem Kanban-Board (`MudDropContainer`)**:
  - Druckwünsche lassen sich auf [`KanbanBoard.razor`](src/Druckkammer.Web/Components/Pages/Queue/KanbanBoard.razor) per Maus-Drag-&-Drop direkt zwischen den Status-Spalten verschieben.
- **1-Klick SQLite-Datenbank-Backup**:
  - Neuer Admin-Endpunkt (`/api/admin/backup-db`) und Download-Button in [`AdminPage.razor`](src/Druckkammer.Web/Components/Pages/Admin/AdminPage.razor), der im laufenden Betrieb mittels `VACUUM INTO` ein konsistentes SQLite-Backup erzeugt.

### Behoben & Verbessert (Fixed)
- Sämtliche MudBlazor-v9-Analyzer-Hinweise (`MUD0002`), EF-Core-SplitQuery-Hinweise und Blazor-JS-Interop-Guards bereinigt (**0 Compiler-Warnungen, 0 Fehler**).

---

## [0.2.0] – 2026-11-18

### Hinzugefügt (Added)
- **OpenID Connect (OIDC / Single Sign-On)**:
  - Unterstützung für externe Identity-Provider (z.B. *Authentik*, *Keycloak*, *Pocket ID*, *Authelia*, *Google*, *Microsoft Entra*) über Authorization-Code-Flow mit **PKCE (`S256`)** und automatischer `.well-known/openid-configuration`-Discovery (`/auth/oidc-login` & `/auth/oidc-callback`).
  - Live-Konfiguration im Admin-Menü (`/admin` → Tab **„🔐 OpenID Connect (SSO)“**) ohne Container-Neustart sowie alternativ per Umgebungsvariablen (`Druckkammer__OpenIdConnect__*`).
  - Automatische Kontoverknüpfung über E-Mail oder Subject-ID sowie konfigurierbare Standardrolle und Auto-Freischaltung für neue SSO-Benutzer.
- **Zwei-Faktor-Authentifizierung (TOTP 2FA)**:
  - Neue Sicherheitsseite unter `/account/security` ([`AccountSecurity.razor`](src/Druckkammer.Web/Components/Pages/Auth/AccountSecurity.razor)) zum Aktivieren/Deaktivieren von TOTP-2FA mit scannbarem **SVG-QR-Code** und Base32-Schlüssel für *Google Authenticator*, *Bitwarden*, *1Password*, *Ente Auth*, *Authy* u.a.
  - Generierung von **8 Notfall-Recovery-Codes** bei der 2FA-Aktivierung.
  - Zweistufiger Login-Dialog unter `/login-2fa` ([`Login2fa.razor`](src/Druckkammer.Web/Components/Pages/Auth/Login2fa.razor)) inkl. *„Diesem Browser 30 Tage vertrauen“* und Recovery-Code-Unterstützung.
  - 2FA-Statusanzeige und Notfall-Reset-Funktion für Administratoren in der Benutzerverwaltung (`/admin`).
- **Ersteinrichtungs-Workflow (`/setup`)**:
  - Neue Einrichtungsseite ([`Setup.razor`](src/Druckkammer.Web/Components/Pages/Auth/Setup.razor)), die beim allerersten Start einer leeren Instanz automatisch aufgerufen wird, damit der erste Benutzer das **Administrator- & Operator-Konto** anlegt.
- **Projekt-Logo, Favicon & Dokumentation**:
  - Neues isometrisches 3D-Druckkammer-Projektlogo (`docs/logo.png`, `wwwroot/logo.png`) und Vektor-Favicon (`wwwroot/favicon.svg`) in AppBar, Login, Setup und README.
  - Screenshots aller Hauptansichten unter `docs/screenshots/` in die `README.md` aufgenommen.

### Geändert (Changed)
- Vorinstallierte Demo-Benutzerkonten und Demo-Schnell-Logins aus [`DatabaseInitializer.cs`](src/Druckkammer.Web/Data/DatabaseInitializer.cs) und [`Login.razor`](src/Druckkammer.Web/Components/Pages/Auth/Login.razor) entfernt – neue Instanzen starten sauber mit dem `/setup`-Assistenten.

---

## [0.1.0] – 2026-11-17

### Hinzugefügt (Added)
- **Grundarchitektur & Deployment**:
  - **.NET 11** (`net11.0`) Blazor Interactive Server Anwendung mit **MudBlazor** (Dark/Light Mode) und **SQLite** via Entity Framework Core.
  - Multi-Stage [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml) und GitHub Actions Workflow ([`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml)) für Multi-Arch Container-Builds (`linux/amd64`, `linux/arm64`) nach `ghcr.io`.
- **Verwaltete 3D-Modell-Bibliothek**:
  - Kanonischer Copy-on-Import Dateispeicher (`/data/storage/{Studio}/{Collection}/{Modell}/`) mit **SHA-256 Datei-Hashing** zur Duplikat-Vermeidung ([`ManagedStorageService`](src/Druckkammer.Web/Services/ManagedStorageService.cs)).
  - Einzeldatei- und `.zip`-Bundle-Upload sowie Hintergrund-Verzeichnis-Scanner für gemountete NAS-/Import-Ordner (`/import`) mit automatischer Dateiklassifizierung (*Presupported*, *Unsupported*, *Base*, *Slicer-Projekt*, *Release-Poster*).
  - Serverseitiger Binär-/ASCII-STL- und OBJ-Parser ([`StlAnalysisService`](src/Druckkammer.Web/Services/StlAnalysisService.cs)) zur automatischen Berechnung von **Volumen ($\text{cm}^3$/$\text{ml}$)** und **Bounding-Box ($X \times Y \times Z$ in mm)**.
  - Interaktiver **3D-Viewer** ([`Model3DViewer.razor`](src/Druckkammer.Web/Components/Shared/Model3DViewer.razor)) mit Varianten-Umschaltung, Wireframe-Modus und automatischer Canvas-Thumbnail-Generierung.
  - Hierarchische **Collections** inkl. großem Bundle-Poster im Kopfbereich, Tagging, Favoriten, D&D-Kreaturengrößen-Filtern, Smart-Filtern, **Printability-Ampel** und **Makes-/Bemal-Galerie**.
  - **OpenGraph URL-Importer** ([`OpenGraphService`](src/Druckkammer.Web/Services/OpenGraphService.cs)) für Links von *MyMiniFactory*, *Printables*, *Thingiverse* u.a.
- **Session-Warenkorb, Maßstabs-Rechner & Kanban-Druckjobverwaltung**:
  - **Session-Warenkorb (`PrintOrder`)** zum Bündeln mehrerer Figuren für einen Tabletop-/D&D-Spielabend mit gemeinsamem Wunschtermin.
  - Integrierter **Tabletop-Maßstabs-Umrechner** (`28mm ↔ 32mm ↔ 54mm ↔ 75mm` sowie freie Zielhöhe in mm) mit kubischer Volumen- und Kostenschätzung ($s^3$).
  - **Kanban-Board** (`Offen` → `Auf Buildplate` → `Druckt gerade` → `Waschen & Härten` → `Abholbereit`) mit Kommentar-Threads.
  - **Buildplate-Batching (`PrintBatch`)** inkl. Resin-Warteschlangen-Füllstandsanzeige, Sammel-ZIP-Download für den Slicer, Slicer-Tresor (`.lys`/`.ctb`) und **Teil-Fehldruck-Recovery** (automatisches Wiedereinreihen fehlgeschlagener Figuren).
- **Werkstatt, Kaffeekasse, RBAC & Webhooks**:
  - Drucker- und Material-/Resin-Verwaltung sowie freundschaftliche **Kaffeekassen-Übersicht** und **Hall of Fame** Dashboard.
  - Rollenbasiertes Rechtesystem (`Admin`, `Drucker-Operator`, `Bibliotheks-Kurator`, `Anforderer`) mit live anpassbarer Berechtigungs-Matrix und Einladungs-Tokens (`InviteToken`).
  - Webhook-Benachrichtigungen für Discord, Telegram, generisches JSON und SMTP ([`NotificationService`](src/Druckkammer.Web/Services/NotificationService.cs)).
