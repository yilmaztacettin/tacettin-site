+++
title = "Zwei Netzwerke mit einem Router verbinden"
date = 2026-12-07
draft = false
tags = ["CCNA", "Cisco", "Routing", "Packet Tracer"]
summary = "Zwei Netzwerke, ein Router: Wie PCs mit Hilfe des Default Gateways andere Netzwerke erreichen."
[cover]
  image = "kapak.svg"
  alt = "Zwei Netzwerke mit einem Router verbinden"
+++


In diesem Lab zeige ich, wie zwei Netzwerke über einen Router verbunden werden und welche Rolle das **Default Gateway** dabei spielt.

## Ziel

- Router-Interfaces mit IP-Adressen konfigurieren.
- PCs mit IP-Adresse, Subnetzmaske und Default Gateway einrichten.
- Mit `ping` testen, ob beide Netzwerke miteinander sprechen.

## Was ist ein Default Gateway?

Ein PC kennt nur sein **eigenes Netzwerk**. Will er ein Gerät in einem **anderen Netzwerk** erreichen, schickt er das Paket an sein **Default Gateway** – meistens der Router.

> 💡 **Einfach erklärt:** Das Default Gateway ist wie die **Tür eines Hauses**. Alles, was im Haus bleibt, braucht keine Tür. Alles, was nach draußen soll, geht **durch die Tür**.

## Topologie

![Netzwerktopologie](topologie.png)

| Netzwerk | Adressbereich | Geräte |
|---|---|---|
| Netzwerk 1 | `10.0.1.0/24` | PC0, PC1 an Switch0 |
| Netzwerk 2 | `10.0.2.0/24` | PC2, PC3 an Switch1 |

Der Router (ISR4331) verbindet beide Netzwerke.

## IP-Adressen

| Gerät | Interface | IP-Adresse | Subnetzmaske | Default Gateway |
|---|---|---|---|---|
| Router0 | Gig0/0/0 | 10.0.1.1 | 255.255.255.0 | – |
| Router0 | Gig0/0/1 | 10.0.2.1 | 255.255.255.0 | – |
| PC0 | Fa0 | 10.0.1.10 | 255.255.255.0 | **10.0.1.1** |
| PC1 | Fa0 | 10.0.1.11 | 255.255.255.0 | **10.0.1.1** |
| PC2 | Fa0 | 10.0.2.20 | 255.255.255.0 | **10.0.2.1** |
| PC3 | Fa0 | 10.0.2.21 | 255.255.255.0 | **10.0.2.1** |

## Schritt 1: Ausgangslage prüfen

Zuerst schaue ich mir die Interfaces des Routers an:

```text
Router> enable
Router# show ip interface brief
```

![Router vor der Konfiguration](router-vorher.png)

Beide Interfaces haben **keine IP-Adresse** (`unassigned`) und sind **ausgeschaltet** (`administratively down`).

> ⚠️ **Wichtig:** Bei Cisco-Routern sind alle Interfaces am Anfang **ausgeschaltet**. Ohne `no shutdown` funktioniert nichts.

## Schritt 2: Router konfigurieren

**1. In den Konfigurationsmodus wechseln:**

```text
Router# configure terminal
```

**2. Interface Gig0/0/0 (Netzwerk 1) konfigurieren:**

```text
Router(config)# interface gigabitEthernet 0/0/0
Router(config-if)# ip address 10.0.1.1 255.255.255.0
Router(config-if)# no shutdown
```

**3. Interface Gig0/0/1 (Netzwerk 2) konfigurieren:**

```text
Router(config-if)# interface gigabitEthernet 0/0/1
Router(config-if)# ip address 10.0.2.1 255.255.255.0
Router(config-if)# no shutdown
```

**4. Konfigurationsmodus verlassen:**

```text
Router(config-if)# end
```

![Router-Konfiguration](router-config.png)

Nach `no shutdown` meldet der Router: `changed state to up` – das Interface ist jetzt aktiv.

## Schritt 3: Router kontrollieren

```text
Router# show ip interface brief
Router# show ip route
```

![Kontrolle der Router-Konfiguration](router-kontrolle.png)

Ergebnis:

- Gig0/0/0 → `10.0.1.1` → **up / up**
- Gig0/0/1 → `10.0.2.1` → **up / up**

In der Routing-Tabelle sieht man beide Netzwerke:

| Code | Netzwerk | Bedeutung |
|---|---|---|
| **C** | 10.0.1.0/24 | *Connected*: direkt angeschlossenes Netzwerk |
| **L** | 10.0.1.1/32 | *Local*: eigene IP des Routers |
| **C** | 10.0.2.0/24 | *Connected*: direkt angeschlossenes Netzwerk |
| **L** | 10.0.2.1/32 | *Local*: eigene IP des Routers |

Der Router kennt **beide Netzwerke automatisch** – ohne zusätzliche Routen.

## Schritt 4: PCs konfigurieren

In Packet Tracer: PC anklicken → **Desktop** → **IP Configuration** → **Static**.

**PC0:**
- IP-Adresse: `10.0.1.10`
- Subnetzmaske: `255.255.255.0`
- Default Gateway: `10.0.1.1`

**PC1:**
- IP-Adresse: `10.0.1.11`
- Subnetzmaske: `255.255.255.0`
- Default Gateway: `10.0.1.1`

**PC2:**
- IP-Adresse: `10.0.2.20`
- Subnetzmaske: `255.255.255.0`
- Default Gateway: `10.0.2.1`

**PC3:**
- IP-Adresse: `10.0.2.21`
- Subnetzmaske: `255.255.255.0`
- Default Gateway: `10.0.2.1`



## Schritt 5: Testen

Von **PC1** (Netzwerk 1) pinge ich **PC3** (Netzwerk 2):

```text
C:\> ping 10.0.2.21
```

![Ping von PC1 zu PC3](ping.png)

**4 von 4 Paketen** kommen an – die beiden Netzwerke können miteinander sprechen. ✅



## Befehle im Überblick

| Befehl | Wofür? |
|---|---|
| `enable` | In den privilegierten Modus wechseln |
| `configure terminal` | In den Konfigurationsmodus wechseln |
| `interface gigabitEthernet 0/0/0` | Ein Interface auswählen |
| `ip address 10.0.1.1 255.255.255.0` | IP-Adresse vergeben |
| `no shutdown` | Interface einschalten |
| `end` | Konfigurationsmodus verlassen |
| `show ip interface brief` | Interfaces und Status anzeigen |
| `show ip route` | Routing-Tabelle anzeigen |


