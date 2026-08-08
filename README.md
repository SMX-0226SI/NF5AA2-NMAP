# NF5AA2. Exploració de xarxa: inventariat d'equips i serveis actius

## Presentació de l'activitat

Conèixer els equips i serveis actius en una xarxa és una tasca fonamental per a l'administració i la seguretat de la mateixa. Aquesta activitat té com a objectiu aprendre a utilitzar eines d'exploració i inventariat de la xarxa per detectar equips i serveis actius.

### Durada de l'activitat

Durada: 2 hores

### Objectius de l'activitat

Aprendre a utilitzar eines d'exploració i inventariat de la xarxa per detectar equips i serveis actius.

### Competències treballades

j) Elaborar documentació tècnica i administrativa del sistema, complint les normes i reglamentació del sector, per al seu manteniment i l’assistència al client.

### Resultats d'aprenentatge i criteris d'avaluació

RA4. Assegura la privadesa de la informació transmesa en xarxes informàtiques descrivint vulnerabilitats i instal·lant programari específic.

4.1 Identifica la necessitat d'inventariar i controlar els serveis de xarxa.

### Continguts

4.3 Control del monitoratge en xarxes cablejades.

### Capacitats clau

|             |                         |                    |
|------       |---------                |----------          |
|Autonomia    |Organització del treball |~~Treball en equip~~|
|~~Innovació~~|Resolució de problemes   |Responsabilitat     |
|             |~~Relació interpersonal~~|                    |

## Enunciat de l'activitat

En aquesta activitat veurem com podem explorar una xarxa per determinar els equips connectats i els diferents serveis que estan actius en aquests equips. Per fer-ho, farem servir dues eines diferents: `netdiscover` i `nmap`.

`Netdiscover` és una eina que ens permet descobrir equips connectats a la xarxa local. Pot funcionar en mode `actiu` (enviant paquets ARP) o en mode `passiu` (escoltant el tràfic de la xarxa). Aquesta eina és útil per identificar adreces IP i MAC dels dispositius connectats, d'un forma ràpida.

Per contra, `nmap` és una eina més avançada que ens permet explorar la xarxa i descobrir serveis actius en els equips. Amb ella també podem fer la descoberta i inventariat d'equips, però a més ens permet identificar quins serveis estan actius en aquests equips i quines versions d'aquests serveis s'estan executant i quins sistemes operatius estan utilitzant. És un de les eines més utilitzades en el món de la seguretat informàtica i l'administració de xarxes. Disposa de moltes opcions i paràmetres que ens permeten fer exploracions molt detallades i específiques (és útil disposar d'una guia d'ús per veure les diferents opcions).

Totes dues eines són de línia de comandes, tot i que en el cas de `nmap` existeixen interfícies gràfiques com `Zenmap` que ens permeten fer exploracions de forma més visual.

### Entorn de treball

En aquesta activitat usareu la distribució Kali Linux, que ja porta incorporades les eines d'exploració de la xarxa.

La màquina virtual haurà d'estar configurada en adaptador en mode pont (bridge) per poder accedir a la xarxa cablejada.

Configuració de la màquina virtual:

- Adreça IP: 192.168.2.x (2n A) 192.168.4.x (2n B)
- Màscara de subxarxa: /24
- Porta d'enllaç: 192.168.2.254 (2n A) 192.168.4.254 (2n B)
- Servidor DNS: 8.8.8.8

> 💡Abans de començar l'activitat comproveu que teniu connectivitat

A més a l'aula caldrà que estigui encès el router virtual que fa de porta d'enllaç de les màquines virtuals i un servidor Ubuntu amb diferents serveis actius.

### Instruccions de l'activitat

#### Netdiscover

Eina de terminal que permet fer exploracions en xarxa local, tant actives (enviaments ARP) com passives. Es pot indicar un rang d'adreces IP a explorar, o bé deixar que l'eina detecti automàticament la xarxa local.

Exemples exploració activa:

```bash
netdiscover -r 192.168.2.0/24
netdiscover -i eth0
```

Per fer una exploració passiva, només cal executar l'eina sense cap paràmetre:

```bash
netdiscover -p
```

Netdiscover mostrarà una llista d'equips detectats amb la seva adreça IP, adreça MAC i fabricant del dispositiu (identificat a partir de l'adreça MAC).

#### Nmap

Podeu usar `nmap`o instal·lar `zenmap` si preferiu una interfície gràfica. Als enllaços teniu una guia de com fer aquesta instal·lació.

A diferència de `netdiscover`, `nmap` permet fer exploracions més detallades i específiques, com ara descobrir quins serveis estan actius en els equips detectats, quines versions d'aquests serveis s'estan executant i quins sistemes operatius estan utilitzant. Això implica que té moltes opcions i paràmetres a configurar.

Algunes de les opcions bàsiques són:

- Descoberta d'equips i serveis actius:

```bash
nmap -sn 192.168.2.0/24
```

- Descoberta de ports i serveis actius amb detecció de sistema operatiu:

```bash
nmap -sVO 192.168.2.0/24
```

### Documentació i Informe Final

1. Documenteu els resultats d'explorar la xarxa local amb `netdiscover` en mode actiu i passiu. Incloeu captures de pantalla dels resultats obtinguts.
2. Indiqueu les diferències entre els resultats obtinguts amb les dues exploracions (quantitat, temps, etc.)
3. Exploreu la vostra xarxa amb `nmap` i documenteu els resultats obtinguts. Incloeu captures de pantalla dels resultats obtinguts.
4. Exploreu amb detall els ports, serveis i versions del router virtual i del servidor Ubuntu. Documenteu els resultats obtinguts. Incloeu captures de pantalla dels resultats obtinguts.

## Enllaços d'interès

1. [Kali Linux Tutorials. Netdiscover – Live Host Identification](https://kalilinuxtutorials.com/netdiscover-scan-live-hosts-network/)

2. [Guía de referencia Nmap](https://nmap.org/man/es/)

3. [Cyber Zaintza. Nmap Cheat Sheet](https://ciberseguridad.euskadi.eus/contenidos/enlace/cyb_cheatsheet_3/es_def/adjuntos/CheatSheet_Nmap.pdf)

4. [#NetworkScanning. How to install Zenmap on Linux (YouTube)](https://youtu.be/f7Vamva-OpY?si=wspz2vH5w2DsZaAK)
