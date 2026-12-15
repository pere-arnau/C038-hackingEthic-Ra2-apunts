[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← Eina: Nmap](07a-eina-nmap.md) · [Índex de la RA2](README.md) · [2.7 · Explotació de vulnerabilitats →](09-explotacio.md)

---

# 2.6 · Anàlisi de vulnerabilitats

Un cop saps quins serveis i versions hi ha a cada màquina (apartat 2.5), cal determinar quins d'aquests serveis són vulnerables i quina importància té cada problema.

## Què és una vulnerabilitat

Una **vulnerabilitat** és una debilitat d'un programari, d'una configuració o d'un procés que un atacant pot aprofitar. No totes vénen d'un error de programació: una contrasenya per defecte, un servei obert a tothom o una transferència de zona DNS permesa també ho són.

Cal distingir tres paraules que sovint es barregen:

- **Vulnerabilitat:** la debilitat (per exemple, Apache mostra `server-status` a qualsevol).
- **Amenaça:** qui o què la pot aprofitar (un usuari intern curiós, un programa maliciós).
- **Risc:** la combinació de la probabilitat que passi i l'impacte que tindria.

## CVE, CWE i NVD

- **CVE** (*Common Vulnerabilities and Exposures*) és l'identificador únic d'una vulnerabilitat concreta d'un producte, amb el format `CVE-any-número` (per exemple, CVE-2024-6387, la vulnerabilitat «regreSSHion» d'OpenSSH).
- **CWE** (*Common Weakness Enumeration*) és el tipus d'error que hi ha darrere (per exemple, CWE-287, autenticació incorrecta). Un CWE agrupa molts CVE.
- **NVD** (*National Vulnerability Database*, del NIST) és la base de dades on cada CVE té la descripció, les versions afectades i la puntuació CVSS.

## CVSS: com es puntua la gravetat

El **CVSS** (*Common Vulnerability Scoring System*) dona una nota de 0 a 10 a cada vulnerabilitat. La versió actual és la **4.0** (2023), tot i que encara trobaràs moltes puntuacions en 3.1. **Indica sempre la versió** quan escriguis una nota.

El CVSS 4.0 té quatre grups de mètriques:

- **Base:** les característiques pròpies de la vulnerabilitat (si s'ataca per xarxa, si cal estar autenticat, si cal interacció de l'usuari, l'impacte en confidencialitat, integritat i disponibilitat). És l'única obligatòria.
- **Threat (amenaça):** si ja hi ha exploits públics o s'està fent servir.
- **Environmental (entorn):** com afecta al teu sistema concret.
- **Supplemental:** informació extra que no canvia la nota.

| Nota | Gravetat |
|---|---|
| 0.0 | Cap |
| 0.1 – 3.9 | Baixa |
| 4.0 – 6.9 | Mitjana |
| 7.0 – 8.9 | Alta |
| 9.0 – 10.0 | Crítica |

La nota va acompanyada d'un **vector**, una cadena com `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/...` que explica d'on surt el número. El pots calcular a la calculadora oficial de FIRST.

## Prioritzar: no tot és igual d'urgent

Una nota alta no vol dir necessàriament que s'hagi de corregir primer. Per prioritzar es fan servir també:

- **CISA KEV** (*Known Exploited Vulnerabilities*): catàleg de vulnerabilitats que se sap que s'estan aprofitant en atacs reals. Si un CVE hi és, és urgent.
- **EPSS** (*Exploit Prediction Scoring System*): probabilitat (de 0 a 1) que una vulnerabilitat s'aprofiti en els propers 30 dies.
- **Context:** un servei exposat a tota la xarxa és més urgent que un d'accessible només des de la màquina mateixa.

## Escàners de vulnerabilitats

Un **escàner de vulnerabilitats** compara els serveis i versions que troba amb una base de dades de vulnerabilitats conegudes i genera un informe.

- **Nessus Essentials:** versió gratuïta de Nessus (fins a 16 IP). Interfície senzilla; és programari propietari i requereix registre.
- **OpenVAS / Greenbone Community Edition:** alternativa **lliure i de codi obert**, sense límit d'IP. És l'escàner de referència quan no es vol una eina propietària.
- **Scripts NSE de Nmap:** per exemple `nmap --script vuln 192.168.62.131`. Útils per a comprovacions ràpides.

### Nessus i OpenVAS: en què s'assemblen i en què es diferencien

Tots dos fan el mateix cicle (descobrir serveis → comparar amb una base de vulnerabilitats → informe amb CVE i CVSS), i pots fer servir qualsevol dels dos per a la RA2.

| | Nessus Essentials | OpenVAS / Greenbone CE |
|---|---|---|
| Llicència | Propietària, gratuïta amb registre | Lliure i de codi obert |
| Límit | Fins a 16 IP | Sense límit |
| Base de vulnerabilitats | *Plugins* de Tenable | *Feed* de la comunitat Greenbone (NVTs) |
| Interfície | Web (port 8834) | Web (GSA, port 9392) |
| Instal·lació | Un paquet, ràpida | Més passos (el *feed* triga a sincronitzar) |

**OpenVAS** és en realitat el motor d'escaneig dins de la suite **Greenbone**; la part web s'anomena **GSA** (Greenbone Security Assistant). El vocabulari propi: una **Target** és la màquina o rang a escanejar, una **Task** és l'escaneig configurat, i els *plugins* s'anomenen **NVT** (*Network Vulnerability Tests*).

## Com llegir un informe de Nessus

Quan obres un escaneig acabat, Nessus mostra una llista de troballes (*plugins*). Abans de mirar cap camp, tingues clara una idea:

> L'escàner **no** indica que el sistema hagi estat compromès. Indica: «**aquest servei té una configuració o una versió feble coneguda**». Per a cada troballa has de saber respondre quatre preguntes: **què és**, **on és**, **com de greu és** i **com es corregeix**.

### Camps imprescindibles

| Camp | Què t'explica |
|---|---|
| **Sev** (*Severity*) | La gravetat: **Critical**, **High**, **Medium**, **Low** o **Info**. |
| **Name** | El nom de la troballa, és a dir, què ha detectat. |
| **Host** i **port/servei** | On és: la màquina i el servei afectat (per exemple, `25/tcp smtp`). |
| **Description** i **Solution** | Què passa i com es corregeix. |
| **Output** | L'evidència: el que l'escàner ha vist realment (versió, algorismes, resposta del servei). |
| **CVSS base score** | La nota de gravetat de 0 a 10 (vegeu l'escala de l'apartat anterior). |

La gravetat de Nessus segueix la mateixa escala CVSS: **Low** 0.1–3.9, **Medium** 4.0–6.9, **High** 7.0–8.9 i **Critical** 9.0–10. **Info** no és una vulnerabilitat: és informació d'inventari (sistema operatiu, serveis, certificats…).

### Camps que només cal conèixer

- **CVE:** l'identificador d'una fallada concreta d'un producte.
- **CWE:** el tipus de debilitat que hi ha darrere (per exemple, **CWE-327**, ús d'una criptografia feble o trencada).
- **Vector CVSS:** la cadena que explica com s'ha calculat la nota.
- **VPR** (*Vulnerability Priority Rating*, propi de Tenable) i **EPSS:** serveixen per a una priorització avançada. En aquest mòdul es poden ometre.

### Exemple: TLS 1.0 al servidor de correu

| Camp | Valor |
|---|---|
| Sev | Medium |
| Name | TLS Version 1.0 Protocol Detection (plugin 104743) |
| Host i port | `25/tcp` · `smtp` |
| CVSS v3 base score | 6.5 |
| CWE | CWE-327 |

**Interpretació:** el servidor de correu encara accepta TLS 1.0, un protocol antic amb debilitats criptogràfiques conegudes. No vol dir que algú hi hagi entrat, sinó que les comunicacions es podrien negociar amb una protecció feble. **Solució:** desactivar TLS 1.0 (i 1.1) a la configuració del servei SMTP i deixar només TLS 1.2 o 1.3.

Un altre cas habitual són les troballes **SSH amb algorismes febles** (xifrats, MAC o intercanvi de claus antics): el servei funciona, però accepta opcions que convé treure de la configuració de `sshd`.

### Bones pràctiques en llegir l'informe

1. **Separa les Info de les Medium o superiors.** Les Info serveixen per conèixer el sistema; les Medium, High i Critical són les que demanen actuar.
2. **Verifica a mà** cada troballa important per descartar falsos positius. Per exemple, per comprovar quines versions de TLS i quins xifrats accepta el port 25:

   ```bash
   nmap --script ssl-enum-ciphers -p 25 <host>
   ```

3. **Redacta cada troballa** amb quatre parts: **descripció**, **evidència**, **impacte** i **recomanació**.

## Falsos positius

Un **fals positiu** és una vulnerabilitat que l'escàner diu que hi és, però en realitat no hi és. El cas més habitual a Ubuntu és el **backporting**: Canonical corregeix l'error però manté el número de versió (per exemple, OpenSSH 8.9p1 amb el pegat aplicat). L'escàner veu «8.9p1» i creu que és vulnerable.

Per això **cada troballa s'ha de verificar** abans d'acceptar-la com a vàlida: comprovar el paquet instal·lat (`apt changelog openssh-server`, el web d'Ubuntu Security), provar-ho a mà o mirar la configuració. Per contra, un **fals negatiu** és una vulnerabilitat real que l'escàner no detecta.

```mermaid
flowchart LR
    A[Escaneig<br/>Nessus / OpenVAS / NSE] --> B[Llista de troballes]
    B --> C{Es pot verificar?}
    C -- No, és fals positiu --> D[Es descarta<br/>i s'explica per què]
    C -- Sí --> E[CVSS amb versió<br/>+ KEV / EPSS + context]
    E --> F[Taula prioritzada]
```

---

[← Eina: Nmap](07a-eina-nmap.md) · [Índex de la RA2](README.md) · [2.7 · Explotació de vulnerabilitats →](09-explotacio.md)
