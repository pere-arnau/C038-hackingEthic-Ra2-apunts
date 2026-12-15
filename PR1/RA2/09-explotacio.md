[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 1 (PR1)](../../README.md#projecte-1-pr1) > [RA2 · Anàlisi de la seguretat](README.md)

[← 2.6 · Anàlisi de vulnerabilitats](08-analisi-vulnerabilitats.md) · [Índex de la RA2](README.md) · [2.8 · Informe i proposta de millora →](10-informe.md)

---

# 2.7 · Explotació de vulnerabilitats

Explotar una vulnerabilitat és demostrar que és real i que té conseqüències. En una auditoria ètica l'objectiu no és obtenir accés a qualsevol preu, sinó fer una **prova de concepte (PoC)** controlada i proposar com evitar-ho.

## Conceptes bàsics

- **Exploit:** el codi o la tècnica que aprofita una vulnerabilitat.
- **Payload:** el que s'executa després d'aprofitar-la (per exemple, obrir una consola a la màquina atacada).
- **Explotació remota:** es fa des d'una altra màquina, per la xarxa.
- **Explotació local:** cal tenir ja accés a la màquina (per exemple, un usuari sense privilegis).
- **Escalada de privilegis:** passar d'un usuari normal a `root` o administrador, per exemple aprofitant un binari amb el bit **SUID** o una tasca `cron` mal configurada.
- **Prova de concepte (PoC):** demostració mínima que la vulnerabilitat és explotable, sense causar cap dany addicional al sistema.

## Metasploit

**Metasploit Framework** és l'eina d'explotació més coneguda. S'organitza en mòduls:

- **auxiliary:** escàners i proves que no exploten res (per exemple, provar contrasenyes SSH).
- **exploit:** aprofiten una vulnerabilitat.
- **payload:** el que s'executa després (per exemple, *meterpreter*).
- **post:** accions posteriors a l'accés (recollir informació, escalar privilegis).

El flux habitual a `msfconsole` és `search` → `use` → `show options` → `set RHOSTS ...` → `run`.

## Diferència entre un professional i un *script kiddie*

Un **script kiddie** executa eines sense entendre què fan. Un professional sap què explota, per què funciona, quin impacte pot tenir abans de llançar-ho i com es mitiga. Per això, a cada PoC has d'explicar el perquè, no només les ordres.

```mermaid
sequenceDiagram
    participant A as Auditor (UD1)
    participant S as Servidor del PR1
    A->>S: 1. Comprova que el servei és vulnerable
    A->>S: 2. Llança l'exploit (PoC controlada)
    S-->>A: 3. Evidència (accés, dades, captura)
    A->>A: 4. Documenta i atura's
    A->>S: 5. Aplica la mitigació
    A->>S: 6. Torna a provar: ja no funciona
```

## Atacs habituals al PR1 i com es mitiguen

Cada atac té una defensa. Saber-la és tan important com saber fer l'atac.

| Atac | Què passa | Mitigació |
|---|---|---|
| Transferència de zona DNS (AXFR) | Qualsevol pot descarregar tots els noms del domini | `allow-transfer` només als secundaris, o TSIG |
| Força bruta SSH | Es proven contrasenyes fins encertar-ne una | Autenticació amb claus, Fail2ban, desactivar l'accés de root |
| LLMNR/NBT-NS i SMB relay | Windows respon a peticions de noms falses i envia credencials | Desactivar LLMNR i NBT-NS per GPO, signatura SMB obligatòria |
| Kerberoasting i AS-REP roasting | Es demanen tiquets Kerberos i es trenquen les contrasenyes fora de línia | Contrasenyes llargues als comptes de servei, gMSA, preautenticació activada |
| SUID i cron mal configurats | Un usuari sense privilegis aconsegueix executar ordres com a root | Revisar els binaris SUID i els permisos dels scripts de cron |
| NFS amb `no_root_squash` | El root d'un client és root també a la carpeta compartida | Fer servir `root_squash` i limitar els clients |
| Escapada de Docker | Des d'un contenidor es controla la màquina amfitriona | No usar `--privileged`, Docker *rootless* |
| IPMI (RAKP, cipher 0) | Es pot obtenir el hash de la contrasenya o entrar sense contrasenya | Desactivar cipher 0, posar IPMI en una VLAN aïllada |
| Impressora pel port 9100 | Qualsevol pot enviar treballs o ordres a la impressora | Filtrar el port amb el tallafoc |
| TFTP i `server-status` d'Apache | Es descarreguen fitxers o es veu l'activitat del servidor | Limitar a la Host-Only, `Require ip` a Apache |

## Màquines opcionals

Si vols practicar sense risc, pots afegir **Kali Linux** com a màquina atacant i **Metasploitable 2** com a víctima, sempre connectades només a la Host-Only. Metasploitable és expressament vulnerable i no s'ha de connectar mai a una xarxa real.

---

[← 2.6 · Anàlisi de vulnerabilitats](08-analisi-vulnerabilitats.md) · [Índex de la RA2](README.md) · [2.8 · Informe i proposta de millora →](10-informe.md)
