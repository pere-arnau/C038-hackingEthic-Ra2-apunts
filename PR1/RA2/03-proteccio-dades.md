[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.2 · Normativa vigent](02-codi-penal.md) · [Índex de la RA2](README.md) · [2.2.3 · LSSI-CE →](04-lssi-ce.md)

---

# 2.2.2 · Protecció de dades (RGPD i LOPDGDD)

## Quines lleis s'apliquen

A Europa, la norma principal és el **Reglament general de protecció de dades (RGPD)**, el Reglament (UE) 2016/679. Com que és un reglament europeu, s'aplica directament a tots els països. A Espanya el completa la **Llei orgànica 3/2018 (LOPDGDD)**, que hi afegeix detalls i els anomenats *drets digitals*.

Sovint encara se sent a parlar de la «LOPD». Era la llei de 1999 i ja està derogada: la vigent és la LOPDGDD. Qui vetlla perquè es compleixi és l'**Agència Espanyola de Protecció de Dades (AEPD)** i, per al sector públic de Catalunya, l'**Autoritat Catalana de Protecció de Dades (APDCAT)**.

## Què són les dades personals

Una **dada personal** és qualsevol informació que identifica o pot identificar una persona: nom i cognoms, adreça electrònica, telèfon, DNI o NIE, matrícula, ubicació, una IP... No cal que una sola dada identifiqui algú; si combinada amb altres ho permet, també és personal.

Un grup té **protecció reforçada**, les **dades especialment sensibles** (art. 9): salut, origen racial o ètnic, opinions polítiques, creences, orientació sexual, dades biomètriques o genètiques. El seu tractament està molt més restringit.

Cal distingir entre **seguretat de dades** i **protecció de dades**: la seguretat (xifrar, controlar accessos) és una *part* de la protecció de dades, no un sinònim. Es poden tenir dades molt ben protegides tècnicament i, tot i així, estar incomplint la llei (per exemple, usant-les per a una finalitat no permesa).

## Qui intervé

No totes les persones que tracten les dades tenen el mateix paper:

- **Interessat:** la persona a qui pertanyen les dades (el client).
- **Responsable del tractament:** qui decideix *per què* i *com* es tracten les dades (l'empresa). Tria la base jurídica, informa les persones i ha de poder demostrar que compleix.
- **Encarregat del tractament:** qui tracta les dades *per compte* del responsable, seguint les seves instruccions documentades (un proveïdor, o **tu com a auditor**, art. 28). No pot reutilitzar les dades per a una finalitat pròpia no autoritzada.
- **Autoritat de control:** supervisa el compliment i pot investigar incompliments (AEPD, APDCAT).

Per això, el contracte entre el responsable i l'encarregat ha d'incloure una clàusula que digui què pot fer amb les dades i com les ha de protegir.

## Per què afecta un auditor

Durant una auditoria és habitual trobar dades personals: usuaris de l'Active Directory, correus, IP de visitants d'una web o bases de dades de clients. Encara que no les busquis, quan les tens davant les estàs **tractant**, i per tant has de complir la llei. Davant del client, ets l'**encarregat del tractament**.

## Els principis que has de conèixer

L'article 5 del RGPD fixa els principis bàsics, que s'apliquen durant **tot el cicle de vida** de les dades:

- **Licitud, lleialtat i transparència.** Tenir una base jurídica i explicar què es fa.
- **Limitació de la finalitat.** Les dades només es poden fer servir per a allò per a què es van obtenir. Les dades obtingudes en una auditoria només es poden utilitzar per a l'auditoria.
- **Minimització.** Només es recull el que és imprescindible. Per demostrar que una base de dades és accessible n'hi ha prou amb una captura d'una fila, no cal copiar-la sencera.
- **Exactitud.** Mantenir les dades correctes i actualitzades.
- **Limitació del termini.** Les dades s'esborren quan ja no calen.
- **Integritat i confidencialitat.** S'han de protegir, per exemple xifrant els informes i les evidències.
- **Responsabilitat proactiva.** No n'hi ha prou amb complir: has de poder **demostrar** que compleixes.

## Per què es poden tractar les dades: la base jurídica

Per tractar dades personals cal sempre una **base jurídica** (art. 6). Les principals són:

- **Consentiment:** la persona accepta el tractament de manera vàlida.
- **Contracte:** les dades són necessàries per prestar el servei contractat.
- **Obligació legal:** una norma obliga l'empresa a tractar-les.
- **Altres:** interessos vitals, missió d'interès públic o interès legítim, quan es compleixen els requisits.

El consentiment **no és l'única base**; la base aplicable depèn de la finalitat i les circumstàncies. Quan es fa servir el consentiment, ha de ser **lliure, específic, informat i inequívoc**: una acció afirmativa clara, com una casella *no* premarcada. El silenci, la inacció o una casella ja marcada no són un consentiment vàlid.

## El cicle de vida de les dades

Les obligacions no s'acaben en recollir la informació. A cada fase cal una finalitat clara, accés limitat, seguretat adequada i un termini justificat:

**Recollida → Emmagatzematge → Ús → Comunicació → Supressió.**

Per exemple, si una comanda ja s'ha completat, l'empresa no pot conservar-ne indefinidament totes les dades sense justificació.

## Els drets de les persones

Les persones poden exercir els seus drets sobre les seves dades:

- **Accés:** saber si es tracten les seves dades i obtenir-ne informació.
- **Rectificació:** corregir dades inexactes.
- **Supressió:** demanar que s'eliminin quan es compleixen els requisits.
- **Limitació:** restringir temporalment determinats usos.
- **Portabilitat:** rebre les dades en un format estructurat.
- **Oposició:** oposar-se a determinats tractaments.

L'empresa necessita un **procediment** per atendre'ls: rebre la petició, verificar la identitat, localitzar les dades, respondre i registrar-ho. Cal respondre sense dilació indeguda i, en general, dins **d'un mes**.

## Bretxes de seguretat

Una **bretxa** és qualsevol incident que fa que unes dades personals es perdin, es filtrin o les vegi qui no hauria de veure-les (per exemple, un correu amb un full de càlcul de clients enviat a un destinatari no autoritzat). L'ordre d'actuació és:

```mermaid
flowchart LR
    A[Detectar] --> B[Contenir<br/>limitar l'accés]
    B --> C[Avaluar el risc]
    C --> D[Documentar<br/>sempre, encara que no es notifiqui]
    D --> E[Notificar si cal]
```

El responsable ha de notificar la bretxa a l'autoritat de control, sense dilació indeguda i dins de **72 hores** des que en té constància, quan és probable que comporti un risc per als drets de les persones (art. 33). Si el risc és **alt**, també ho ha de comunicar a les persones afectades (art. 34), llevat d'una excepció legal. La bretxa **es documenta sempre**, encara que no s'hagi de notificar. Si durant una prova en provoques o en descobreixes una, ho has de comunicar de seguida.

## Privacitat des del disseny i avaluació d'impacte

El RGPD prioritza la prevenció per davant de la correcció:

- **Privacitat des del disseny i per defecte** (art. 25): incorporar la protecció de dades des de la planificació d'un producte (minimització, accés restringit, configuració privada per defecte).
- **Avaluació d'impacte (AIPD/EIPD)** (art. 35): fer-la *abans* del tractament quan és probable que comporti un risc alt per als drets de les persones, per detectar i reduir els riscos a temps.

### Exemple d'AIPD

Imagina que l'empresa del cas vol afegir a l'aplicació un sistema que **analitza el comportament de compra** per recomanar productes (elaboració de perfils). Com que és un tractament a gran escala que avalua aspectes personals, probablement cal fer una AIPD. Un esquema mínim seria:

| Pas | Què s'hi posa |
|---|---|
| 1. Descripció | Què es tracta (historial de compres), finalitat (recomanacions), qui hi accedeix i la base jurídica. |
| 2. Necessitat i proporcionalitat | Es recullen només les dades justes? Hi ha una alternativa menys intrusiva? |
| 3. Riscos | Per exemple: perfils que discriminen, accés indegut, conservació excessiva. |
| 4. Mesures | Minimització, seudonimització, control d'accés, procediment senzill per exercir el dret d'oposició, termini de conservació. |
| 5. Risc residual i decisió | Si després de les mesures el risc segueix sent alt, cal consultar l'autoritat de control abans de començar. |

## El contracte amb l'encarregat

Quan el responsable confia dades a un encarregat (un proveïdor, o tu com a auditor), l'article 28 exigeix un **contracte per escrit**. Les clàusules mínimes que hi han de constar són:

- L'**objecte, la durada, la naturalesa i la finalitat** del tractament, i el tipus de dades i de persones afectades.
- Que l'encarregat tracta les dades **només seguint instruccions documentades** del responsable.
- **Confidencialitat** de tothom qui hi accedeix.
- Aplicar les **mesures de seguretat** de l'article 32.
- No subcontractar sense **autorització** i, si ho fa, traslladar-hi les mateixes obligacions.
- **Ajudar** el responsable amb els drets de les persones i amb les bretxes.
- En acabar, **esborrar o retornar** les dades i les còpies.
- Permetre **auditories** i inspeccions del responsable.

En una auditoria de seguretat, aquestes clàusules van de la mà de les regles d'enfrontament (RoE) de l'apartat 2.3.

## Demostrar el compliment i el DPD

La responsabilitat proactiva vol dir poder provar que es compleix: mantenir el registre d'activitats de tractament, documentar les bases jurídiques i els terminis, aplicar mesures tècniques i organitzatives i formar el personal. En els casos previstos pel RGPD cal designar un **delegat de protecció de dades (DPD/DPO)**, que assessora i supervisa el compliment. No és obligatori per a totes les organitzacions.

## Àmbit territorial

El RGPD té abast **extraterritorial**: no només obliga les empreses establertes a la UE, sinó també les de fora que ofereixen béns o serveis a persones que es troben a la UE o que en fan un seguiment. Les transferències internacionals de dades tenen condicions específiques.

## Dades sensibles a l'auditoria

Si durant una prova trobes dades especialment sensibles (art. 9), **no les copiïs**: documenta només que s'hi podia accedir.

## Les sancions

Les multes poden arribar a **20 milions d'euros o al 4 % de la facturació anual mundial** de l'empresa (art. 83). Aquesta és una de les raons per les quals les empreses paguen auditories.

## Al PR1

Els laboratoris s'han de dissenyar amb **dades inventades**: usuaris de prova a l'AD i bases de dades MariaDB d'exemple. Si algun escaneig mostra dades reals, per exemple IP de visitants al Webalizer d'US1, a l'informe les has d'anonimitzar.

---

[← 2.2 · Normativa vigent](02-codi-penal.md) · [Índex de la RA2](README.md) · [2.2.3 · LSSI-CE →](04-lssi-ce.md)
