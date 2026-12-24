# Fahrzeugakte – Downloads

[🇩🇪 Deutsch](README.md) · 🇬🇧 English

Diagnosis and repair documentation per vehicle for workshops and car dealerships (“Fahrzeugakte” means “vehicle file”): vehicles, orders, entries with
fault codes, work carried out and parts, photos and documents, material order list, users with roles and permissions.
Used in the browser (PC, tablet, phone); all data stays in your business.

The files are available under [Releases](https://github.com/areadox/Fahrzeugakte-Downloads/releases/latest).

Menu items and buttons are given here with their German names, followed by a translation where needed.

## Windows

Download and run `Fahrzeugakte-Setup-<Version>.exe`. The program window shows the addresses at which
Fahrzeugakte can be reached on the network (default port 8090). `Fahrzeugakte-portable.exe` runs without installation.

## Linux (service)

```
curl -fsSL https://github.com/areadox/Fahrzeugakte-Downloads/releases/latest/download/install.sh | sudo sh
```

Creates the service `fahrzeugakte` (starts with the computer) and asks for the name and password of the first admin.
Program in `/opt/fahrzeugakte`, data in `/var/lib/fahrzeugakte`, log: `journalctl -u fahrzeugakte`.

Options go after `sh -s --`, e.g. `… | sudo sh -s -- --port 8095`:

| Option | Effect |
|---|---|
| `--port N` | different port (can also be changed later in the browser under *Admin → Einstellungen* (settings)) |
| `--docker` | as a Docker container instead of a service |
| `--deinstallieren` | remove service and program, data is kept |

Running it again updates or repairs the installation. Works on any x86_64 distribution.

## Linux (Docker)

```
curl -fsSL https://github.com/areadox/Fahrzeugakte-Downloads/releases/latest/download/install.sh | sudo sh -s -- --docker
```

or manually: put `Dockerfile`, `start.sh` and `compose.yml` from the release into a folder and run
`docker compose up -d --build`. Data is stored in the subfolder `daten`.

## First start

Open `http://<computer>:8090` in the browser. If there is no user yet, create the first admin under *Admin → Benutzer*
(users) – after that everyone logs in with their own name and password.

## Features (selection)

- Vehicles with VIN, licence plate and **key number (HSN/TSN)**: manufacturer, model and engine are taken from the built-in
  KBA directory “Hersteller und Typen – Pkw” (manufacturers and types – passenger cars) – offline, without access to a portal.
- Orders with their own order number, containing tasks with their own forms: **diagnosis** (work steps with target/actual/result,
  duration, fault codes), **repair** (straight from the diagnosis, with test drive and “fault memory cleared”),
  **maintenance/inspection** (checklist, next service), **document** and **other**; close the order when everything is done.
- For Renault and Dacia the order also has **MCS code**, **catalogue function** and **warranty code** (also in print and on the diagnosis card).
- **Warranty and goodwill:** guided process in six phases with checklist, receipts, locks and deadlines – what is still
  to be done is clearly highlighted in a box “Noch zu erledigen” (still to do) on the order and on every phase page.
- **High-voltage isolation protocol** for electric and hybrid vehicles: can be selected when creating the order (electric vehicles are detected),
  with test steps, measured values, recommissioning and signature fields – print it on its own or with the order.
- **Diagnosis card** for printing, for Renault and Dacia additionally the Renault “Allgemeine Diagnosekarte” (general diagnosis card);
  photos and PDFs of the diagnosis are printed as attachments.
- **Print order** with all tasks, diagnosis cards and documents (photos, PDFs as attachments) – each individually selectable.
- Assign documents from the inbox directly to the right task in the order (e.g. to the diagnosis).
- “← Zurück” (back) on every page always leads to the last page viewed.
- Users with roles and permissions as well as first and last name, employee number and phone; material order list, parts and prices, inbox.

## Linking with simplyDMS (optional, from 0.18)

If you use simplyDMS, create a **pairing code** there under *Admin → Programme* (from 0.19) and paste it under
*Admin → Einstellungen → simplyDMS* – or enter the address, API key and fingerprint of the DMS certificate
manually. simplyDMS can also install Fahrzeugakte directly on its server, in which case it is already linked. Once linked,
Fahrzeugakte takes over the **users from simplyDMS** (login with the simplyDMS password, local users remain
as emergency access; user management including names, employee number, phone and email
is then handled entirely by simplyDMS) and can be **updated** from there (immediately or automatically at night). Then:

- **Neuer Auftrag** (new order) shows the open DMS orders – *Übernehmen* (accept) creates the order and vehicle (with keeper).
- When **closing** an order (or with *Jetzt an simplyDMS melden* (report to simplyDMS now)), the mileage and the working times of the tasks are sent as
  line items to the DMS order, which is then “fertig” (finished).
- **Parts & prices** can be imported from simplyDMS.
- **Hand over existing data** (from 0.19.4): send vehicles with keepers that are already in Fahrzeugakte to simplyDMS with one click
  (*Admin → Einstellungen → simplyDMS*) – data is only added there, nothing is created twice.

Without this setting, Fahrzeugakte works on its own as before.

## Printing into Fahrzeugakte

Print from any program (DMS, test reports, diagnosis reports …) to the printer **“Fahrzeugakte”** – the document
arrives in the **inbox** (*Posteingang*), and the matching vehicle is suggested based on VIN or licence plate.

- **Windows program:** set up the printer in the program window under *Drucker* (printer).
- **Other PCs / Linux server:** in the browser under *Posteingang*, click *Drucker für diesen PC herunterladen* (download printer for this PC),
  double-click the file on the PC and confirm the administrator prompt. Printing goes over the network
  (port 9100, switch on and off under *Admin → Einstellungen*). With an active firewall: `sudo ufw allow 9100/tcp`;
  with Docker add `"9100:9100"` under `ports` in `compose.yml`.

## Updates

In the browser under *Admin → Update*: *Nach Updates suchen* (check for updates), then *Jetzt installieren* (install now). The database is
backed up first and the checksum verified; Fahrzeugakte then restarts by itself.

## Checksums

There is a `.sha256` file for every program file, e.g. `sha256sum -c fahrzeugakte-server-linux-x86_64.sha256`.

## Third-party licences

Fahrzeugakte contains open-source libraries under permissive licences. Their licence notices are in
`LIZENZEN-DRITTER.html` (included with every release), in the program at the bottom of every page under *Lizenzen Dritter* and in the
start menu (Windows).

All rights reserved.
