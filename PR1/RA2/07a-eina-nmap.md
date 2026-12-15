[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.5 · Recollida d'informació tècnica](07-recollida-informacio.md) · [Índex de la RA2](README.md) · [2.6 · Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)

---

# Eina: Nmap

Guia pràctica de Nmap per a l'apartat [2.5 · Recollida d'informació tècnica](07-recollida-informacio.md). Els exemples fan servir les adreces de la xarxa Host-Only del PR1 (US1 és 192.168.62.131); canvia-les per les del teu grup.

## Instal·lació

### Linux (Debian/Ubuntu)

Instal·la Nmap des dels repositoris oficials de la distribució:

```bash
sudo apt update
sudo apt install nmap -y
```

### Linux (RHEL/CentOS/AlmaLinux)

Instal·la Nmap amb el gestor de paquets yum (a les versions recents, `dnf`, que accepta la mateixa sintaxi):

```bash
sudo yum install nmap -y
```

### Windows

1. Descarrega'l des de la [pàgina oficial](https://nmap.org/download.html).
2. Executa l'instal·lador i segueix les instruccions.

## Escaneig bàsic

Nmap s'executa des de la línia d'ordres. Aquí tens exemples pràctics amb diferents opcions.

### Escaneig bàsic d'un sistema amb adreça IP

- Escaneja els 1.000 ports més comuns de l'adreça IP 192.168.62.131.

```bash
nmap 192.168.62.131
```

### Escaneig d'un rang d'IP

- Escaneja tota la subxarxa (254 dispositius potencials).

```bash
nmap 192.168.62.0/24
```

### Escaneig de ports específics

- Escaneja els ports 80 (HTTP) i 443 (HTTPS) en una adreça IP específica.

```bash
nmap -p 80,443 192.168.62.131
```

### Escaneig de tots els ports

- Escaneja els 65.535 ports en lloc dels 1.000 més comuns que revisa per defecte.

```bash
nmap -p- 192.168.62.131
```

### Escaneig ràpid

- Escaneja només els 100 ports més habituals.

```bash
nmap -F 192.168.62.131
```

## Descobriment d'hosts

### Descobrir dispositius en una xarxa local

- Fa un «ping scan» per identificar quins dispositius estan actius a la subxarxa, sense escanejar ports.

```bash
nmap -sn 192.168.62.0/24
```

Exemple de resultat:

```text
Nmap scan report for 192.168.62.131
Host is up (0.0010s latency).
MAC Address: 08:00:27:3A:5B:1C (Oracle VirtualBox virtual NIC)
```

### Escaneig sense descobriment d'hosts

- Omet el ping previ i considera que l'equip està actiu. És útil si el dispositiu bloqueja l'ICMP.

```bash
nmap -Pn 192.168.62.131
```

## Tipus d'escaneig

### Escaneig TCP Connect (-sT)

- Completa la connexió TCP sencera (*three-way handshake*). Es fa servir quan no es tenen permisos root.
- És més lent i més fàcil de detectar, perquè la connexió queda registrada als logs de l'aplicació.

```bash
nmap -sT 192.168.62.131
```

### Escaneig TCP SYN (-sS, escaneig «sigil·lós»)

- Envia paquets SYN sense completar la connexió TCP (SYN → SYN/ACK → RST). És ràpid i genera menys registres.
- Necessita permisos root/sudo. És el mode per defecte quan s'executa amb root.

```bash
sudo nmap -sS 192.168.62.131
```

```mermaid
sequenceDiagram
    participant N as Nmap (UD1)
    participant S as Servidor
    Note over N,S: -sT (connexió completa)
    N->>S: SYN
    S-->>N: SYN/ACK
    N->>S: ACK (connexió oberta, queda al log)
    N->>S: RST
    Note over N,S: -sS (mig obert)
    N->>S: SYN
    S-->>N: SYN/ACK
    N->>S: RST (no s'arriba a obrir)
```

### Escaneigs TCP especials: NULL, FIN i Xmas (-sN, -sF, -sX)

- Envien paquets amb flags TCP inusuals per analitzar com respon el sistema. Serveixen per comprovar regles de tallafocs i IDS.
- No funcionen bé amb sistemes Windows, que responen RST a tot.

```bash
sudo nmap -sN 192.168.62.131
sudo nmap -sF 192.168.62.131
sudo nmap -sX 192.168.62.131
```

### Escaneig ACK (-sA)

- No determina si un port és obert, sinó si està filtrat per un tallafocs.

```bash
sudo nmap -sA 192.168.62.131
```

### Escaneig UDP (-sU)

- Escaneja ports UDP (DNS, SNMP, DHCP, etc.). És molt més lent que l'escaneig TCP.

```bash
sudo nmap -sU 192.168.62.131
```

### Idle Scan o escaneig amb zombie (-sI)

L'idle scan (també «idle/zombie scan») és la tècnica d'escaneig **més sigil·losa** que té Nmap: permet escanejar un objectiu **sense que els paquets surtin mai amb la teva IP**. L'objectiu només veu el trànsit d'una tercera màquina, el **zombie**, i no pot identificar l'origen real de l'escaneig. Per això és un exemple adequat per entendre com funciona TCP/IP per dins.

#### Per què funciona: l'IPID

Cada paquet IP porta un camp **IPID** (identificador de fragment). Alguns sistemes antics assignen aquest número **de forma incremental i global**: cada paquet que envien, sigui a qui sigui, puja l'IPID en 1. Aquest comportament és el que permet deduir l'estat dels ports.

La idea és:

1. L'atacant pregunta l'IPID actual del zombie.
2. L'atacant envia a l'objectiu un paquet SYN **falsificant la IP d'origen** perquè sembli que ve del zombie.
3. Segons si el port de l'objectiu està obert o tancat, el zombie acaba enviant (o no) un paquet, cosa que fa pujar el seu IPID.
4. L'atacant torna a preguntar l'IPID del zombie i mira quant ha pujat.

| Resultat | IPID del zombie | Port de l'objectiu |
|---|---|---|
| Ha pujat **2** | +2 | **Obert** |
| Ha pujat **1** | +1 | Tancat o filtrat |

```mermaid
sequenceDiagram
    participant A as Atacant (UD1)
    participant Z as Zombie (Windows 7)
    participant O as Objectiu (US4)
    A->>Z: SYN/ACK (sondeig)
    Z-->>A: RST (IPID = X)
    A->>O: SYN amb IP d'origen falsa del zombie
    Note over O,Z: Si el port és OBERT
    O-->>Z: SYN/ACK
    Z-->>O: RST (IPID puja a X+1)
    A->>Z: SYN/ACK (sondeig)
    Z-->>A: RST (IPID = X+2 → el port era obert)
```

#### Què ha de complir el zombie

Perquè la tècnica funcioni, el zombie ha de tenir **dues** propietats:

- **IPID incremental i global.** És la condició clau. Els sistemes operatius moderns (Windows 10/11, Linux i macOS actuals) generen l'IPID de manera **aleatòria o per connexió**, precisament per evitar aquest atac, i per tant **no serveixen de zombie**.
- **Poc o gens de trànsit.** Si el zombie envia paquets per altres motius, el seu IPID s'incrementa i altera la mesura. Per això s'anomena *idle* (inactiu): no ha de generar trànsit propi.

Comprova si un candidat serveix amb l'script `ipidseq`:

```bash
sudo nmap -O -v 192.168.62.90
sudo nmap --script ipidseq -p 445 192.168.62.90
```

Si la sortida diu **`Incremental!`**, el zombie serveix. Si diu `All zeros`, `Randomized` o similar, busca'n un altre.

#### Com muntar un zombie a classe (Windows 7)

Com que les màquines modernes no serveixen, **per fer la demo en directe caldrà afegir a la xarxa una màquina adient**. Un **Windows 7** compleix les dues condicions: la seva pila de xarxa fa servir IPID incremental global i, amb una instal·lació neta i sense activitat, genera molt poc trànsit.

Passos per preparar-lo:

1. **Crea una màquina virtual** amb Windows 7 (per exemple a VirtualBox), amb l'adaptador de xarxa en mode **Host-Only**, la mateixa que la resta del PR1 (192.168.62.0/24). Assigna-li una IP lliure, per exemple **192.168.62.90**.
2. **Desactiva el tallafocs de Windows** (Panell de control → Sistema i seguretat → Tallafocs de Windows → Activa o desactiva). Amb el tallafocs actiu, el zombie no respon i la tècnica falla.
3. **Deixa'l ociós:** sense navegador obert ni actualitzacions en marxa, perquè l'IPID no pugi sol. Convé desconnectar-lo d'Internet (és el que ja fa el mode Host-Only).
4. **Obre un port que respongui amb RST**, com el 445 (SMB). Windows 7 el sol tenir disponible; si no, en val qualsevol port tancat que respongui.

> ⚠️ **Seguretat:** Windows 7 no té suport i és insegur. Posa'l **només a la Host-Only, aïllat i sense sortida a Internet**, i apaga'l quan acabis la demo. No s'ha de mantenir en funcionament fora de la demostració.

#### L'escaneig

Un cop tens el zombie (192.168.62.90) comprovat, escaneja l'objectiu del PR1 (per exemple US4, 192.168.62.134):

```bash
sudo nmap -Pn -sI 192.168.62.90:445 -p 22,80,445 192.168.62.134
```

- `-sI 192.168.62.90:445` indica el zombie i el port que s'hi sondeja.
- `-Pn` evita que Nmap faci ping a l'objectiu amb la teva IP real (trencaria l'anonimat).
- A la sortida, els ports que surtin `open` s'han deduït **mirant l'IPID del zombie**, sense que l'objectiu hagi vist mai la IP de l'atacant.

Per demostrar l'anonimat a classe, pots capturar amb Wireshark **a l'objectiu**: només hi apareix la IP del zombie, mai la de UD1.

## Detecció de serveis i sistema operatiu

### Detecció de versions de serveis (-sV)

- Identifica el programari i la versió que s'executa en cada port obert (per exemple, Apache 2.4.52).

```bash
nmap -sV 192.168.62.131
```

### Detectar el sistema operatiu (-O)

- Detecta el sistema operatiu del dispositiu (Linux, Windows, etc.). Necessita permisos root/sudo.

```bash
sudo nmap -O 192.168.62.131
```

### Escaneig agressiu (-A)

- Combina detecció de sistema operatiu, detecció de versions, scripts per defecte i traceroute.

```bash
sudo nmap -A 192.168.62.131
```

## Nmap Scripting Engine (NSE)

### Escaneig amb scripts

- Executa scripts del Nmap Scripting Engine per detectar vulnerabilitats conegudes.
- Es poden utilitzar també categories com default, safe o discovery.

```bash
nmap --script vuln 192.168.62.131
```

## Rendiment i resultats

### Control de la velocitat (timing)

- Ajusta la velocitat de l'escaneig, de -T0 (paranoic, molt lent) a -T5 (molt agressiu). -T4 és un bon equilibri en xarxes locals.

```bash
nmap -T4 192.168.62.131
```

### Guardar els resultats en un fitxer

- Desa la sortida en format text. També existeixen -oX (XML), -oG (grepable) i -oA (els tres formats principals alhora).

```bash
nmap -oN resultat.txt 192.168.62.131
```

> **Nota:** només s'han d'escanejar sistemes propis o amb autorització explícita, ja que escanejar xarxes alienes pot ser il·legal. Al PR1, només la xarxa Host-Only del teu grup.

---

[← 2.5 · Recollida d'informació tècnica](07-recollida-informacio.md) · [Índex de la RA2](README.md) · [2.6 · Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)
