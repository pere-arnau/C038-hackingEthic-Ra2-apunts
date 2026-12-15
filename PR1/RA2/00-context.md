[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[Índex de la RA2](README.md) · [2.1 · Introducció al hacking ètic →](01-hacking-etic.md)

---

# Context, infraestructura i glossari

## On treballarem

Tota la RA2 es fa sobre la infraestructura que ja has muntat al PR1. Tu fas d'**auditor** des d'**UD1** (o des d'una Kali, si ho prefereixes) i analitzes les màquines del teu grup com si fossin les d'una empresa que t'ha contractat. Tot el trànsit circula per la **xarxa Host-Only**, que és interna a l'equip amfitrió: per això els escanejos no afecten cap altre equip ni cap altra xarxa.

```mermaid
flowchart LR
    subgraph HO["Xarxa Host-Only 192.168.62.0/24 (dins del portàtil)"]
        UD1["UD1 · auditor<br/>.50"]
        US1["US1 · DNS, DHCP, Apache<br/>.131"]
        US2["US2 · DNS secundari, NGINX<br/>.132"]
        US3["US3 · FOG, iPXE, RADIUS<br/>.133"]
        US4["US4<br/>.134"]
        WS1["WS1 · Active Directory<br/>.60"]
        WC1["WC1 · Windows 11<br/>.70"]
        MS2["Metasploitable 2 (opcional)<br/>.81"]
    end
    UD1 -- escaneja --> US1 & US2 & US3 & US4 & WS1 & WC1 & MS2
    US1 -. Bridge: FORA DE L'ABAST .-> AULA[(Xarxa de l'aula)]
```

Les adreces són d'exemple: fes servir les del teu grup. Els servidors de Vagrant porten Ubuntu Server 22.04 i les instal·lacions manuals, Ubuntu 26.04 LTS.

**Metasploitable 2** és una màquina virtual feta expressament vulnerable. És opcional i serveix per practicar l'explotació sense risc per al PR1, però mai l'has de connectar a NAT ni a Bridge: només a la Host-Only.

## Conceptes bàsics

**Actiu.** És qualsevol cosa que té valor per a l'organització i que, per tant, cal protegir: un servidor, un servei, unes dades o fins i tot una persona.

**Vulnerabilitat.** És una debilitat d'un actiu: un error de programació, una configuració deixada per defecte o una contrasenya feble. Per si sola no causa cap dany, però fa possible un atac.

**Amenaça.** És qui o què pot aprofitar aquesta debilitat: un atacant, un programari maliciós o un error humà.

**Risc.** És la combinació de les dues coses anteriors: com de probable és que l'amenaça aprofiti la vulnerabilitat i quin dany causaria si ho fes. Per això es diu que *risc = probabilitat × impacte*.

**Exploit i payload.** L'exploit és la tècnica o el codi que aprofita la vulnerabilitat per entrar. El payload és el que s'executa un cop obtingut l'accés: una ordre, una consola remota o un programa.

**CVE i CWE.** Un CVE és el nom públic i únic d'una vulnerabilitat concreta (per exemple, CVE-2024-6387). Un CWE és la *família* a què pertany (per exemple, CWE-89, injecció SQL).

**CVSS.** És la nota de 0 a 10 que indica com de greu és una vulnerabilitat. La versió vigent és la 4.0.

**RoE (Rules of Engagement).** És l'acord que fixa què pots provar, quan i fins on. Sense aquest acord, el que fas no és una auditoria.

**PoC (Proof of Concept).** És la demostració controlada que una vulnerabilitat es pot aprofitar realment, feta sense causar danys.

**Fals positiu.** Passa quan una eina avisa d'una vulnerabilitat que en realitat no existeix. El contrari, quan l'eina no detecta una vulnerabilitat que sí que hi és, s'anomena **fals negatiu**.

**OSINT.** És la informació que s'obté de fonts obertes i públiques (cercadors, registres DNS, xarxes socials) sense interactuar amb els sistemes de l'objectiu.

---

[Índex de la RA2](README.md) · [2.1 · Introducció al hacking ètic →](01-hacking-etic.md)
