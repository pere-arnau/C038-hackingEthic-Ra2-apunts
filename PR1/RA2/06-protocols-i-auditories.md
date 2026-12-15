[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.3 · Riscos i límits de la utilització de dades](05-riscos-i-limits-dades.md) · [Índex de la RA2](README.md) · [2.5 · Recollida d'informació tècnica →](07-recollida-informacio.md)

---

# 2.4 · Comprovació de protocols de seguretat. Auditories

## Tipus d'auditoria

No totes les auditories busquen el mateix. Una **auditoria tècnica** revisa configuracions i vulnerabilitats. Una **auditoria de compliment** comprova si l'organització segueix una norma concreta. També poden ser **internes** o **externes**, i **puntuals** o **contínues**.

Per no inventar-se els criteris, els auditors es basen en estàndards reconeguts:

- **ISO/IEC 27001 i 27002.** Són la norma internacional de gestió de la seguretat de la informació i el seu catàleg de controls.
- **Esquema Nacional de Seguretat (ENS, RD 311/2022).** És obligatori per a l'Administració pública espanyola i per a les empreses que li presten serveis.
- **CIS Benchmarks.** Són guies de configuració segura per a cada sistema i servei concret (Ubuntu, Windows Server, Apache...).
- **NIST SP 800-115.** És una guia de com fer proves tècniques de seguretat.

## Què fa que un protocol sigui segur

Un protocol de comunicació és segur quan garanteix tres coses:

- **Confidencialitat.** Les dades viatgen xifrades i ningú les pot llegir pel camí.
- **Integritat.** Si algú modifica les dades pel camí, es detecta.
- **Autenticació.** El client pot comprovar que parla amb el servidor real i no amb un impostor.

Si en falta una, el protocol és vulnerable encara que «vagi xifrat». Per exemple, una connexió TLS en què el client no comprova el certificat es pot interceptar.

## Protocols insegurs i les seves alternatives

**Telnet, FTP i HTTP** envien les contrasenyes i les dades en text pla. Amb Wireshark es poden llegir directament a la captura. Se substitueixen per **SSH, SFTP i HTTPS**.

**TLS antic** (SSLv3, TLS 1.0 i 1.1) fa servir algorismes que ja s'han trencat. Ara s'ha de fer servir **TLS 1.2 o 1.3**. Es pot comprovar amb `nmap --script ssl-enum-ciphers -p 443 <IP>`.

**SSH mal configurat**, amb accés per contrasenya, login de root o algorismes antics, és vulnerable a la força bruta. El més segur és entrar amb **claus** (per exemple ed25519). L'eina `ssh-audit <IP>` en revisa la configuració.

**Un DNS amb la transferència de zona (AXFR) oberta** deixa que qualsevol descarregui tots els noms i adreces del domini. Només s'hauria de permetre als servidors secundaris. Es comprova amb `dig axfr <domini> @<IP>`.

**SNMP v1 i v2c** protegeixen l'accés amb una paraula («comunitat», sovint `public`) que viatja en clar. **SNMPv3** hi afegeix autenticació i xifratge.

**SMBv1 i LDAP sense xifrar** permeten interceptar o reenviar credencials. Se substitueixen per **SMBv3 amb signatura** i **LDAPS** (port 636).

**TFTP i DHCP** no tenen autenticació per disseny. No es poden substituir fàcilment, però sí que es poden **limitar a la xarxa que els necessita**.

## Al PR1

Al teu projecte hi ha protocols insegurs que hi són a propòsit, com el TFTP i el DHCP per a l'arrencada per xarxa o l'HTTP de les pàgines *systeminfo* i *systemstatus*. També n'hi ha que cal revisar: la transferència de zones entre US1 i US2, l'SSH de Vagrant o els certificats Let's Encrypt de la web. Has de saber explicar per què alguns són acceptables si es limiten i altres no ho són.

---

[← 2.3 · Riscos i límits de la utilització de dades](05-riscos-i-limits-dades.md) · [Índex de la RA2](README.md) · [2.5 · Recollida d'informació tècnica →](07-recollida-informacio.md)
