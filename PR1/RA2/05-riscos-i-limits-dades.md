[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.2.3 · LSSI-CE](04-lssi-ce.md) · [Índex de la RA2](README.md) · [2.4 · Comprovació de protocols de seguretat. Auditories →](06-protocols-i-auditories.md)

---

# 2.3 · Riscos i límits de la utilització de dades

## Els documents que posen els límits

Abans d'iniciar qualsevol prova, una auditoria requereix tres documents:

1. **Contracte i acord de confidencialitat (NDA).** Fixen l'encàrrec i obliguen l'auditor a no revelar el que trobi.
2. **Autorització escrita.** La signa algú que tingui poder real sobre els sistemes. Si l'administrador d'un servidor et dona permís però el servidor és d'un altre, aquell permís no serveix.
3. **Regles d'actuació (Rules of Engagement, RoE).** És el document operatiu que concreta com es farà la prova.

## Què ha de dir un RoE

Un bon RoE respon a aquestes preguntes:

- **Abast.** Quines adreces, dominis i serveis s'inclouen i, igual d'important, quins s'**exclouen** explícitament.
- **Quan.** Els dies i les hores en què es pot provar.
- **Com.** Quines tècniques es permeten (escaneig, explotació controlada) i quines es prohibeixen (denegació de servei, enginyeria social, esborrar dades).
- **Contactes.** Persona de contacte i procediment d'aturada d'emergència si es produeix una incidència.
- **Dades.** Què es pot copiar, com es protegeix, on es desa i quan es destrueix.
- **Informe.** A qui es lliura i amb quin nivell de confidencialitat.

## El risc de les dades que obtens

Durant una auditoria acumules informació molt valuosa: contrasenyes, hashes, fitxers de configuració i dades personals. Si aquesta informació es filtra des del teu ordinador, l'auditoria haurà provocat la bretxa que pretenia evitar. Per valorar-ho es fa servir la mateixa idea de sempre, *risc = probabilitat × impacte*. Quan el tractament pot tenir un risc alt per a les persones, la llei demana fer una **avaluació d'impacte** (AIPD, art. 35 del RGPD).

## Situacions límit

Durant una prova es poden trobar situacions no previstes: dades d'una altra empresa, credencials vàlides d'un servei extern o indicis d'un atac real en curs. La regla és sempre la mateixa:

```mermaid
flowchart LR
    A[Trobo informació<br/>fora de l'abast] --> B[M'aturo]
    B --> C[No hi entro<br/>ni la copio]
    C --> D[Ho comunico al<br/>contacte del RoE]
    D --> E[Ho documento]
```

## Al PR1

Un RoE d'exemple per al projecte seria aquest. **Abast:** de la 192.168.62.131 a la .134, més WS1 i WC1. **Exclòs:** la interfície Bridge d'US1, les xarxes d'altres grups, el Proxmox i la NAT. **Prohibit:** la denegació de servei i esborrar dades. **Contacte:** el professorat. **Dades:** només captures, xifrades a UD1 i esborrades en acabar el curs.

---

[← 2.2.3 · LSSI-CE](04-lssi-ce.md) · [Índex de la RA2](README.md) · [2.4 · Comprovació de protocols de seguretat. Auditories →](06-protocols-i-auditories.md)
