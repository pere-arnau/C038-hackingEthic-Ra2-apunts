[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.7 · Explotació de vulnerabilitats](09-explotacio.md) · [Índex de la RA2](README.md) · [Activitats opcionals →](11-activitats-opcionals.md)

---

# 2.8 · Informe i proposta de millora

L'informe és el resultat final de l'auditoria. Una troballa que no consta a l'informe no arriba al client i, per tant, no es corregeix.

## Dos lectors diferents

Un informe té dos públics, i cadascun necessita una part diferent:

- **La direcció** vol saber quin és el risc i què ha de decidir, sense detalls tècnics. Per a ella hi ha el **resum executiu**: una pàgina, llenguatge clar, el risc global i les tres o quatre accions més urgents.
- **L'equip tècnic** necessita saber exactament què passa i com corregir-ho. Per a ell hi ha les **fitxes de troballes** i el pla de remediació.

## Estructura de l'informe

```mermaid
flowchart TD
    A[Portada i control de versions] --> B[Resum executiu]
    B --> C[Abast, metodologia i RoE]
    C --> D[Fitxes de troballes<br/>ordenades per gravetat]
    D --> E[Pla de remediació<br/>què, qui i quan]
    E --> F[Annexos<br/>sortides d'eines, captures]
```

## La fitxa d'una troballa

Cada troballa es descriu sempre amb els mateixos camps. Un exemple:

| Camp | Contingut |
|---|---|
| Identificador | PR1-03 |
| Títol | Transferència de zona DNS permesa a qualsevol |
| Màquina i servei | US1, BIND9 (53/TCP) |
| Gravetat | Mitjana, CVSS 3.1 5.3 (`AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`) |
| Descripció | El servidor respon a peticions AXFR des de qualsevol IP i revela tots els noms i adreces del domini. |
| Evidència | `dig axfr grupo3.devasix.cloud @192.168.62.131` i captura de la sortida |
| Impacte | Un atacant obté el mapa complet de la xarxa sense escanejar. |
| Recomanació | `allow-transfer { none; };` o només als servidors secundaris, amb TSIG. |
| Estat | Pendent / Mitigada (retest) |

## Bones pràctiques

- Escriu de manera **objectiva i verificable**: cada afirmació amb la seva evidència.
- **Ordena per gravetat**, de crítica a baixa.
- Cada troballa té una **recomanació concreta**, no «millorar la seguretat».
- **Protegeix l'informe**: conté informació sensible (contrasenyes, IP, vulnerabilitats). Oculta les contrasenyes a les captures i no el publiquis en cap espai d'accés públic.
- Revisa l'ortografia i la coherència de noms, IP i notes en tot el document.

---

[← 2.7 · Explotació de vulnerabilitats](09-explotacio.md) · [Índex de la RA2](README.md) · [Activitats opcionals →](11-activitats-opcionals.md)
