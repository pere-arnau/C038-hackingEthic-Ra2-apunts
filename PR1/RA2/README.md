[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

# RA2 · Analitza la seguretat aplicant les tècniques d'una possible amenaça

Apunts de consulta del mòdul **C038 (MP22) Ciberseguretat i hacking ètic** (CFGS ASIX, curs 2026-27). Una pàgina per apartat, amb conceptes, esquemes, ordres d'exemple i bones pràctiques sobre la infraestructura del Projecte 1.

> **Regla d'or:** sense autorització escrita no hi ha hacking ètic. Totes les proves es fan només en un laboratori aïllat i propi (per exemple, Kali contra Metasploitable 2 o DVWA a la xarxa Host-Only), mai contra xarxes ni serveis reals. Cada prova ofensiva comença pel marc legal (autorització, abast, art. 197 bis del Codi Penal) i acaba amb la contramesura o la detecció.

Versió 1.2 · 15/12/2026 · En PDF: [`pdf/PR1_C038_RA2_Guia.pdf`](pdf/PR1_C038_RA2_Guia.pdf) · Resum: [`RESUM.md`](RESUM.md) ([PDF](pdf/PR1_C038_RA2_Resum.pdf))

## Índex

| Apartat | Pàgina |
|---|---|
| — | [Context, infraestructura i glossari](00-context.md) |
| 2.1 | [Introducció al hacking ètic](01-hacking-etic.md) |
| 2.2 | [Normativa vigent](02-codi-penal.md) |
| 2.2.2 | [Protecció de dades (RGPD i LOPDGDD)](03-proteccio-dades.md) |
| 2.2.3 | [LSSI-CE](04-lssi-ce.md) |
| 2.3 | [Riscos i límits de la utilització de dades](05-riscos-i-limits-dades.md) |
| 2.4 | [Comprovació de protocols de seguretat. Auditories](06-protocols-i-auditories.md) |
| 2.5 | [Recollida d'informació tècnica](07-recollida-informacio.md) |
| — | [Eina: Nmap](07a-eina-nmap.md) |
| 2.6 | [Anàlisi de vulnerabilitats](08-analisi-vulnerabilitats.md) |
| 2.7 | [Explotació de vulnerabilitats](09-explotacio.md) |
| 2.8 | [Informe i proposta de millora](10-informe.md) |
| — | [Activitats opcionals](11-activitats-opcionals.md) |
| — | [Bibliografia](12-bibliografia.md) |

## Bones pràctiques que surten a tots els apartats

- Abans de cap prova: autorització escrita, abast tancat (adreces i horari) i instantània de les màquines.
- Indica sempre la versió de l'eina (`nmap --version`, `msfconsole --version`...): els resultats canvien d'una versió a l'altra.
- Desa la sortida de cada ordre (`-oA`, captures, exportacions) amb data i hora.
- Cada troballa va amb la seva mitigació i amb la manera de detectar-la.
