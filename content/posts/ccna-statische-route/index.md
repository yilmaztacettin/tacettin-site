+++
title = "Statische Routen und Default Route"
date = 2026-12-08
draft = false
tags = ["CCNA", "Cisco", "Routing", "Static Route", "Packet Tracer"]
summary = "Zwei Router, drei Netzwerke: Wie statische Routen, eine Host-Route und eine Default Route den Weg der Pakete festlegen."

[cover]
  image = "kapak.svg"
  alt = "Statische Routen und Default Route"
+++

In diesem Lab verbinde ich zwei Router über eine **serielle Leitung**. Ein Router kennt nur seine **eigenen** Netzwerke. Damit er auch fremde Netzwerke erreicht, trage ich **statische Routen** und eine **Default Route** von Hand ein.

| Auf einen Blick | |
|---|---|
| 🛠️ **Tool** | Cisco Packet Tracer |
| 🖧 **Geräte** | 2 Router (1841), 3 Switches (2960), 5 PCs |
| 📚 **Themen** | Serielle Verbindung, statische Route, Host-Route, Default Route |


## Ziel

- Zwei Router über eine serielle Leitung verbinden
- Auf **R1** eine statische Route und eine Host-Route einrichten
- Auf **R2** eine Default Route einrichten
- Mit `ping` testen, welche Netzwerke erreichbar sind – und welche nicht

## Was ist eine statische Route?

Ein Router kennt automatisch nur die Netzwerke, die **direkt an ihm angeschlossen** sind (Code **C**). Für alle anderen Netzwerke braucht er eine Route.

Eine **statische Route** trägt der Administrator **von Hand** ein:

```text
ip route <Zielnetz> <Subnetzmaske> <Ausgangs-Interface oder Next-Hop-IP>
```

Es gibt drei Varianten, die ich in diesem Lab benutze:

| Art | Beispiel | Bedeutung |
|---|---|---|
| **Netzwerk-Route** | `10.0.3.0 255.255.255.0` | Gilt für ein ganzes Netzwerk |
| **Host-Route** | `10.0.2.11 255.255.255.255` | Gilt nur für **einen** Host (/32) |
| **Default Route** | `0.0.0.0 0.0.0.0` | Gilt für **alle** unbekannten Ziele |

> 💡 **Einfach erklärt:** Die Routing-Tabelle ist wie ein **Wegweiser**. Steht ein Ziel nicht auf dem Wegweiser, weiß der Router nicht, wohin – und verwirft das Paket. Die Default Route ist das Schild **„Alle anderen Richtungen“**.

## Topologie

![Topologie: zwei Router, drei Netzwerke](topologie.png)

| Netzwerk | Adressbereich | Geräte |
|---|---|---|
| LAN 1 | `10.0.1.0/24` | PC0, PC1 an Switch0 (hinter R1) |
| LAN 2 | `10.0.2.0/24` | PC2, PC3 an Switch1 (hinter R2) |
| LAN 3 | `10.0.3.0/24` | PC4 an Switch2 (hinter R2) |
| Serielle Leitung | `209.165.202.0/24` | Verbindung R1 ↔ R2 |

## IP-Adressen

| Gerät | Interface | IP-Adresse | Subnetzmaske | Default Gateway |
|---|---|---|---|---|
| R1 | Fa0/0 | 10.0.1.1 | 255.255.255.0 | – |
| R1 | Se0/1/0 | 209.165.202.15 | 255.255.255.0 | – |
| R2 | Se0/1/0 | 209.165.202.14 | 255.255.255.0 | – |
| R2 | Fa0/1 | 10.0.2.1 | 255.255.255.0 | – |
| R2 | Fa0/0 | 10.0.3.1 | 255.255.255.0 | – |
| PC0 | Fa0 | 10.0.1.10 | 255.255.255.0 | **10.0.1.1** |
| PC1 | Fa0 | 10.0.1.11 | 255.255.255.0 | **10.0.1.1** |
| PC2 | Fa0 | 10.0.2.10 | 255.255.255.0 | **10.0.2.1** |
| PC3 | Fa0 | 10.0.2.11 | 255.255.255.0 | **10.0.2.1** |
| PC4 | Fa0 | 10.0.3.10 | 255.255.255.0 | **10.0.3.1** |

## Schritt 1: R1 konfigurieren

**1. Ausgangslage prüfen:**

```text
R1> enable
R1# show ip interface brief
```

Alle Interfaces sind `unassigned` und `administratively down`.

**2. Serielles Interface (Richtung R2):**

```text
R1# configure terminal
R1(config)# interface serial 0/1/0
R1(config-if)# ip address 209.165.202.15 255.255.255.0
R1(config-if)# no shutdown
```

![R1: serielles Interface konfigurieren](r1-serial.png)

> ⚠️ **Hinweis:** Das Interface bleibt noch `down`. Das ist normal – die Gegenseite (R2) ist noch nicht konfiguriert.

**3. LAN-Interface Fa0/0 (LAN 1):**

```text
R1(config-if)# interface fastEthernet 0/0
R1(config-if)# ip address 10.0.1.1 255.255.255.0
R1(config-if)# no shutdown
```

![R1: Interface Fa0/0 konfigurieren](r1-fa00.png)

**4. Kontrolle:**

```text
R1# show ip interface brief
```

![R1: Fa0/0 ist up, Serial0/1/0 wartet auf R2](r1-interfaces.png)

## Schritt 2: R2 konfigurieren

**1. Hostname setzen und serielles Interface konfigurieren:**

```text
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# interface serial 0/1/0
R2(config-if)# ip address 209.165.202.14 255.255.255.0
R2(config-if)# no shutdown
```

![R2: serielles Interface konfigurieren](r2-serial.png)

Jetzt sind beide Seiten konfiguriert: Die serielle Leitung geht auf **up / up**.

> 💡 **Clock Rate:** R2 ist die **DCE-Seite** (Uhr-Symbol am Kabel). Die DCE-Seite gibt den Takt vor. Packet Tracer setzt die Clock Rate hier automatisch. Auf echter Hardware braucht man dafür `clock rate 64000`.

**2. LAN-Interface Fa0/0 (LAN 3):**

```text
R2(config-if)# interface fastEthernet 0/0
R2(config-if)# ip address 10.0.3.1 255.255.255.0
R2(config-if)# no shutdown
```

![R2: Interface Fa0/0 konfigurieren](r2-fa00.png)

**3. LAN-Interface Fa0/1 (LAN 2):**

```text
R2(config-if)# interface fastEthernet 0/1
R2(config-if)# ip address 10.0.2.1 255.255.255.0
R2(config-if)# no shutdown
```

![R2: Interface Fa0/1 konfigurieren](r2-fa01.png)

**4. Kontrolle:**

```text
R2# show ip interface brief
```

![R2: alle benutzten Interfaces sind up / up](r2-interfaces.png)

## Schritt 3: Statische Routen auf R1

Ohne Routen kennt R1 nur zwei Netzwerke: `10.0.1.0/24` und `209.165.202.0/24` (beide Code **C**). Die LANs hinter R2 kennt er nicht.

**1. Netzwerk-Route zu LAN 3 (mit Ausgangs-Interface):**

```text
R1(config)# ip route 10.0.3.0 255.255.255.0 serial 0/1/0
```

![R1: statische Route zu 10.0.3.0/24](r1-statische-route.png)

**2. Host-Route nur zu PC3 (mit Next-Hop-IP):**

```text
R1(config)# ip route 10.0.2.11 255.255.255.255 209.165.202.14
```

- `255.255.255.255` (/32) → die Route gilt **nur für die IP 10.0.2.11**
- `209.165.202.14` → der **nächste Router** (Next Hop), also R2

> ✅ **Ausgangs-Interface oder Next Hop?** Bei einer seriellen Punkt-zu-Punkt-Leitung funktionieren beide. Mit Interface steht die Route als *directly connected* in der Tabelle, mit Next-Hop-IP als `via 209.165.202.14`.

## Schritt 4: Default Route auf R2

R2 muss die Antworten zurück zu LAN 1 schicken. Statt einer einzelnen Route richte ich eine **Default Route** ein: Alles, was R2 nicht kennt, geht über die serielle Leitung zu R1.

```text
R2(config)# ip route 0.0.0.0 0.0.0.0 serial 0/1/0
```

![R2: Default Route einrichten](r2-default-route.png)

## Schritt 5: Routing-Tabellen kontrollieren

```text
R1# show ip route
R2# show ip route
```

**R1:**

![Routing-Tabelle von R1](r1-route.png)

| Code | Netzwerk | Bedeutung |
|---|---|---|
| **C** | 10.0.1.0/24 | Direkt angeschlossen (Fa0/0) |
| **C** | 209.165.202.0/24 | Direkt angeschlossen (Serial0/1/0) |
| **S** | 10.0.3.0/24 | Statische Route über Serial0/1/0 |
| **S** | 10.0.2.11/32 | Host-Route über 209.165.202.14 |

**R2:**

![Routing-Tabelle von R2](r2-route.png)

| Code | Netzwerk | Bedeutung |
|---|---|---|
| **C** | 10.0.2.0/24 | Direkt angeschlossen (Fa0/1) |
| **C** | 10.0.3.0/24 | Direkt angeschlossen (Fa0/0) |
| **C** | 209.165.202.0/24 | Direkt angeschlossen (Serial0/1/0) |
| **S\*** | 0.0.0.0/0 | Default Route über Serial0/1/0 |

Bei R2 steht außerdem: `Gateway of last resort is 0.0.0.0 to network 0.0.0.0` – die Default Route ist aktiv.

## Schritt 6: Testen

**Test 1: PC0 → PC4 (`10.0.3.10`)**

```text
C:\> ping 10.0.3.10
```

![Ping von PC0 zu PC4: erfolgreich](ping-10-0-3-10.png)

Das erste Paket geht verloren (ARP), danach kommen die Antworten an. ✅

- Hinweg: R1 kennt `10.0.3.0/24` durch die **statische Route**.
- Rückweg: R2 schickt die Antwort über die **Default Route** zurück.

> 💡 **Warum TTL=126?** PC4 startet mit **TTL 128**. Auf dem Weg liegen **zwei Router** (R2 und R1). Jeder zieht 1 ab: 128 − 2 = **126**.

**Test 2: PC0 → PC3 (`10.0.2.11`)**

```text
C:\> ping 10.0.2.11
```

![Ping von PC0 zu PC3: erfolgreich über die Host-Route](ping-10-0-2-11.png)

Erfolgreich – R1 benutzt die **Host-Route** `10.0.2.11/32`. ✅

**Test 3: PC0 → PC2 (`10.0.2.10`)**

```text
C:\> ping 10.0.2.10
```

![Ping von PC0 zu PC2: Destination host unreachable](ping-10-0-2-10.png)

Dieser Ping **muss fehlschlagen** – und das ist richtig so. ❌

R1 antwortet selbst mit `Reply from 10.0.1.1: Destination host unreachable`. Der Grund: R1 hat **keine Route** für `10.0.2.10`. Die Host-Route gilt nur für `10.0.2.11`, und eine Default Route gibt es auf R1 nicht.

> ✅ **Merke:** Eine Host-Route (/32) öffnet den Weg nur für **genau eine** IP-Adresse. Die Nachbarn im gleichen Netzwerk bleiben unerreichbar.

## Fehler und Lösung

Beim ersten Versuch habe ich die Host-Route mit einem **Tippfehler** eingegeben:

```text
R1(config)# ip route 10.0.2.11 255.255.255.255 209.165.204.14
```

![Tippfehler in der Next-Hop-Adresse](r1-host-route-fehler.png)

Richtig wäre 209.165.**202**.14. Der Router hat den Befehl **ohne Fehlermeldung** angenommen, aber die Route erscheint **nicht** in der Routing-Tabelle. Die Adresse `209.165.204.14` liegt in keinem bekannten Netzwerk – R1 weiß nicht, wie er diesen Next Hop erreichen soll.

**Lösung:** falsche Route löschen, richtige Route eintragen.

```text
R1(config)# no ip route 10.0.2.11 255.255.255.255 209.165.204.14
R1(config)# ip route 10.0.2.11 255.255.255.255 209.165.202.14
```

Kontrolle:

```text
R1# show ip route static
```

> ⚠️ **Lektion:** Nach jeder Route mit `show ip route` prüfen, ob sie wirklich in der Tabelle steht. Cisco IOS meldet einen falschen Next Hop **nicht**.

## Befehle im Überblick

| Befehl | Wofür? |
|---|---|
| `hostname R2` | Namen des Routers ändern |
| `interface serial 0/1/0` | Serielles Interface auswählen |
| `ip address 209.165.202.15 255.255.255.0` | IP-Adresse vergeben |
| `no shutdown` | Interface einschalten |
| `ip route 10.0.3.0 255.255.255.0 serial 0/1/0` | Statische Route mit Ausgangs-Interface |
| `ip route 10.0.2.11 255.255.255.255 209.165.202.14` | Host-Route mit Next-Hop-IP |
| `ip route 0.0.0.0 0.0.0.0 serial 0/1/0` | Default Route |
| `no ip route ...` | Statische Route löschen |
| `show ip interface brief` | Interfaces und Status anzeigen |
| `show ip route` | Routing-Tabelle anzeigen |
| `show ip route static` | Nur statische Routen anzeigen |

## Was ich gelernt habe

- Ein Router kennt nur **direkt angeschlossene** Netzwerke automatisch.
- Für alle anderen Netzwerke braucht er eine **Route** – sonst verwirft er das Paket.
- Eine **Host-Route** (/32) gilt nur für **eine** IP-Adresse.
- Eine **Default Route** (`0.0.0.0/0`) fängt **alle unbekannten** Ziele auf.
- Routing muss in **beide Richtungen** funktionieren: Hinweg **und** Rückweg.
- Einen falschen Next Hop nimmt der Router still an – darum immer mit `show ip route` kontrollieren.
