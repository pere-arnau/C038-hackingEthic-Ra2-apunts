[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.4 · Comprovació de protocols de seguretat. Auditories](06-protocols-i-auditories.md) · [Índex de la RA2](README.md) · [Eina: Nmap →](07a-eina-nmap.md)

---

# 2.5 · Recollida d'informació tècnica

## Per què és la fase més important

Com més informació es té de l'objectiu, més probable és identificar-ne els punts febles. La recollida d'informació, o **reconeixement**, pot ser passiva o activa.

```mermaid
flowchart LR
    subgraph P["Passiu (OSINT): no interactua amb l'objectiu"]
        W[WHOIS i DNS públic]
        C[Certificats: crt.sh]
        G[Cercadors i Shodan]
    end
    subgraph A["Actiu: interactua i deixa rastre"]
        D[Descobriment d'equips]
        S[Escaneig de ports]
        E[Enumeració de serveis]
    end
    P --> A --> V[Anàlisi de vulnerabilitats]
```

## Reconeixement passiu (OSINT)

Consisteix a buscar informació pública sense connectar-se als sistemes de l'objectiu, de manera que no se n'assabenta. Algunes fonts habituals són aquestes:

- **WHOIS i DNS públic.** Diuen qui és el titular d'un domini i quines adreces i servidors fa servir.
- **Transparència de certificats.** Cada certificat TLS que s'emet queda registrat públicament. A crt.sh es poden veure tots els subdominis que tenen certificat.
- **Cercadors.** Amb operadors avançats (els *Google dorks*) es poden trobar documents o pàgines oblidades. **Shodan** i **Censys** són cercadors de dispositius connectats a Internet i mostren quins ports té oberts una adreça.
- **Xarxes socials i metadades** dels documents publicats.

## Reconeixement actiu

Aquí ja et connectes als sistemes. És més precís, però queda registrat als logs i pot disparar alertes. L'eina de referència és **Nmap**. Tens una guia pràctica amb totes les opcions a la pàgina [Eina: Nmap](07a-eina-nmap.md).

**Descobriment d'equips.** Primer cal saber quines màquines estan enceses. `nmap -sn` ho fa sense escanejar ports.

**Escaneig de ports.** Després es mira quins serveis escolta cada màquina. Hi ha diverses maneres de fer-ho:

- **Escaneig SYN** (`-sS`, també anomenat «mig obert»). Comença la connexió TCP però no l'acaba. És ràpid i discret, i és el que Nmap fa per defecte si tens permisos de root.
- **Connexió completa** (`-sT`). Acaba la connexió, de manera que queda registrada al servei. No necessita privilegis.
- **Escaneig UDP** (`-sU`). És necessari per trobar serveis com DNS, DHCP, TFTP o SNMP. És lent, i per això convé limitar els ports.

**Versions i sistema operatiu.** Les opcions `-sV` i `-O` intenten esbrinar quin programari i quina versió hi ha darrere de cada port, i quin sistema operatiu té la màquina. És la base per buscar vulnerabilitats.

**Scripts NSE.** Les opcions `-sC` o `--script` executen petits programes que obtenen més detalls o fan comprovacions concretes.

## Enumeració

Un cop saps que hi ha un servei, l'enumeració n'extreu tot el que pugui: usuaris i carpetes compartides d'SMB (amb `enum4linux-ng` o `netexec`), registres DNS, comunitats SNMP o directoris d'una web.

## Fer-ho amb discreció

Un escaneig massa agressiu pot saturar un servei fràgil, com un DHCP o un dispositiu IoT, o activar els sistemes de detecció. Un bon auditor limita l'abast, ajusta la velocitat (les plantilles van de `-T0`, la més lenta, a `-T5`, la més ràpida) i no repeteix escanejos complets sense motiu.

## Al PR1

```
nmap -sn 192.168.62.0/24 --exclude 192.168.62.1          # quines màquines hi ha (sense el portàtil)
sudo nmap -sS -sV -O -T3 -p- 192.168.62.131-134 -oA pr1_tcp   # tots els ports TCP amb versions
sudo nmap -sU --top-ports 50 192.168.62.131-134 -oA pr1_udp   # els 50 ports UDP més habituals
```

El resultat d'aquesta fase és el mapa de la xarxa (US1 com a porta d'enllaç i la resta de servidors) i la llista de serveis de cada màquina: SSH, DNS, DHCP, TFTP, HTTP, MariaDB, RADIUS...

---

[← 2.4 · Comprovació de protocols de seguretat. Auditories](06-protocols-i-auditories.md) · [Índex de la RA2](README.md) · [Eina: Nmap →](07a-eina-nmap.md)
