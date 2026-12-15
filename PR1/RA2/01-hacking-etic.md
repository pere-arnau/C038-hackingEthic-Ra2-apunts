[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← Context, infraestructura i glossari](00-context.md) · [Índex de la RA2](README.md) · [2.2 · Normativa vigent →](02-codi-penal.md)

---

# 2.1 · Introducció al hacking ètic

## Què és el hacking ètic

El hacking ètic consisteix a fer servir les mateixes tècniques que un atacant per trobar els punts febles d'un sistema **abans** que algú els aprofiti. Les eines són les mateixes que faria servir un delinqüent. El que canvia són tres condicions:

1. **Autorització.** El propietari del sistema t'ha donat permís per escrit.
2. **Abast.** Està pactat què pots provar i què no.
3. **Confidencialitat i informe.** El que trobes no surt de l'encàrrec i acaba en un informe amb propostes per corregir-ho.

Si no es compleix alguna d'aquestes condicions, l'activitat deixa de ser hacking ètic i pot constituir un delicte (vegeu l'apartat [2.2.1](02-codi-penal.md)).

## Els perfils: white, black i grey hat

Els termes provenen de la convenció del cinema de l'oest, en què el barret blanc identificava el protagonista i el barret negre, l'antagonista.

- **White hat (barret blanc).** És el professional que treballa amb permís: el pentester, l'auditor o l'equip que una empresa contracta per posar-se a prova.
- **Black hat (barret negre).** És qui ataca sense permís per treure'n diners, sabotejar o espiar. És delinqüència informàtica.
- **Grey hat (barret gris).** Entra sense permís però sense mala intenció, i sovint avisa després de la fallada. Tot i la bona intenció, continua sent un accés il·legal.

Dins de les organitzacions també es parla de colors d'equip. El **red team** simula l'atacant, el **blue team** defensa i detecta, i el **purple team** fa que tots dos treballin junts per aprendre l'un de l'altre.

## Tipus de prova

Segons **quanta informació** té l'auditor al començament:

- **Caixa negra.** No sap res del sistema, com un atacant extern.
- **Caixa grisa.** Té una part de la informació, per exemple un usuari sense privilegis o el mapa de la xarxa.
- **Caixa blanca.** Té accés a la configuració, al codi i a la documentació.

Segons **des d'on** es fa la prova, pot ser **externa** (des d'Internet, com qualsevol visitant) o **interna** (des de dins de la xarxa, com un treballador o un atacant que ja hi ha entrat).

Al PR1 fas una prova **interna de caixa grisa**: coneixes la topologia, però no les contrasenyes dels serveis.

## Les fases d'una auditoria

Una auditoria segueix un ordre. Les metodologies més conegudes, com la guia NIST SP 800-115 o PTES, el descriuen de manera semblant:

```mermaid
flowchart LR
    A[1. Planificació<br/>i acord d'abast] --> B[2. Reconeixement]
    B --> C[3. Escaneig<br/>i enumeració]
    C --> D[4. Anàlisi de<br/>vulnerabilitats]
    D --> E[5. Explotació]
    E --> F[6. Post-explotació]
    F --> G[7. Informe]
```

Un atacant real afegiria dues fases més: **mantenir l'accés** (instal·lar un mecanisme d'accés persistent o *backdoor*) i **esborrar el rastre**. L'auditor actua a la inversa: ho documenta tot i, en acabar, retira qualsevol cosa que hagi deixat al sistema.

## El cicle de vida d'un atac

Per entendre com pensa un atacant es fan servir dos models.

La **Cyber Kill Chain**, de Lockheed Martin, divideix un atac en set passos. Si el defensor talla qualsevol baula de la cadena, l'atac falla.

```mermaid
flowchart LR
    R[Reconeixement] --> W[Armament] --> D[Lliurament] --> X[Explotació] --> I[Instal·lació] --> C[Comandament<br/>i control] --> O[Accions sobre<br/>l'objectiu]
```

**MITRE ATT&CK** és una base de coneixement molt més detallada. Organitza el que fan els atacants reals en **tàctiques** (què volen aconseguir, per exemple «accés inicial» o «escalada de privilegis») i **tècniques** (com ho fan, per exemple *T1110 Brute Force*). És el llenguatge comú que fan servir atacants i defensors per entendre's.

---

[← Context, infraestructura i glossari](00-context.md) · [Índex de la RA2](README.md) · [2.2 · Normativa vigent →](02-codi-penal.md)
