<div align="center">

# 🃏 Scala 40 Online

**Mescola, cala, scarta. In buona compagnia!**

Il classico gioco di carte italiano, da giocare nel browser con amici e familiari, ovunque siate.
Crea una stanza, condividi il codice e inizia la partita. Niente installazioni, niente registrazione.

<br>

[![Gioca ora](https://img.shields.io/badge/▶_Gioca_ora-e2b65c?style=for-the-badge&labelColor=0b1411)](https://miller0202.github.io/Scala40/)

![Giocatori](https://img.shields.io/badge/giocatori-2--4-18493a?style=flat-square)
![Browser](https://img.shields.io/badge/gira_nel-browser-18493a?style=flat-square)
![Mobile](https://img.shields.io/badge/ottimizzato_per-mobile-18493a?style=flat-square)
![Single file](https://img.shields.io/badge/codice-un_solo_file-18493a?style=flat-square)

</div>

---

## ✨ Cosa trovi

- **Multigiocatore online** da 2 a 4 giocatori: ti basta un codice stanza di 4 lettere.
- **Con o senza jolly**: chi crea la stanza sceglie, con un interruttore, se giocare con i 4 jolly (108 carte) o senza (104 carte).
- **Bot a quattro livelli** (Facile, Normale, Difficile, Esperto) per riempire il tavolo o allenarti da solo.
- **Grafica moderna**: tavolo in feltro verde, carte eleganti, animazioni leggere e layout pensato anche per il telefono.
- **Trascina le carte**: ordina la mano, cala le combinazioni sul tavolo o scarta direttamente con il dito o il mouse.
- **Musica jazz da casinò** di sottofondo, da accendere e spegnere con un pulsante.
- **Zero attese**: si gioca direttamente da GitHub Pages, senza server da configurare.

## 🎮 Come si gioca

1. Apri **[miller0202.github.io/Scala40](https://miller0202.github.io/Scala40/)**.
2. Scrivi il tuo nome.
3. **Crea una stanza** scegliendo quanti giocatori siete, oppure **entra con un codice** che ti ha mandato un amico.
4. Se manca qualcuno, l'host può aggiungere dei bot dalla lobby.
5. Quando il tavolo è pieno, l'host preme **Inizia la partita**.

### Il tuo turno

| Azione | Come farla |
| --- | --- |
| **Pescare** | Tocca il mazzo oppure l'ultima carta dello scarto |
| **Calare una combinazione** | Seleziona le carte e trascinale sul tavolo, poi conferma |
| **Attaccare carte** | Dopo l'apertura, trascina una carta su una combinazione già calata |
| **Scambiare un jolly** | Attiva "Scambia jolly" e usa la carta che lo sostituisce |
| **Scartare** | Trascina una carta sulla zona "Trascina qui per scartare" |

## 📖 Le regole in breve

- Si gioca con **due mazzi da 52 carte**, più **4 jolly** se chi crea la stanza li attiva (108 carte con i jolly, 104 senza). Ogni giocatore riceve **13** carte.
- A ogni turno si **pesca** (dal mazzo o dallo scarto), si possono **calare combinazioni** e poi si **scarta** una carta.
- Le combinazioni valide sono:
  - **Tris o poker**: carte dello stesso valore e di semi diversi.
  - **Scala**: almeno 3 carte consecutive dello stesso seme. L'asso vale 1 in A-2-3 e 11 in Q-K-A, senza giro.
- Il **jolly** (se la stanza lo prevede) sostituisce qualsiasi carta, al massimo uno per tris.
- La **prima apertura** deve valere almeno **40 punti**. Dopo aver aperto puoi attaccare carte alle combinazioni sul tavolo.
- Se peschi dallo scarto, devi usare quella carta oppure rimetterla giù.
- **Chiude la mano** chi resta senza carte.
- Gli altri prendono i punti delle carte che hanno in mano: **asso 11, figure 10, jolly 25**. Chi non ha ancora aperto prende **100 punti**.
- La partita finisce quando qualcuno arriva a **101 punti** e **vince chi ne ha meno**.

## 🤖 I bot

| Livello | Come gioca |
| --- | --- |
| **Facile** | Pesca dal mazzo e scarta quasi a caso. Ideale per imparare. |
| **Normale** | Cala le combinazioni che trova e scarta le carte meno utili. |
| **Difficile** | Cerca la migliore combinazione di carte da calare e usa i jolly. |
| **Esperto** | Calcola quali carte lo aiutano di più, evita di regalare carte utili agli avversari, scambia i jolly sul tavolo e accelera quando un avversario sta per chiudere. |

## 🎵 Musica e crediti

Il sottofondo musicale del gioco è il brano **`JazzMusic.mp3`**.

> **Musica:** Casino-Music1
> **Canale:** [youtube.com/@Casino-Music1](http://www.youtube.com/@Casino-Music1)

Tutti i diritti sul brano appartengono al suo autore. Il file è usato come sottofondo del gioco e viene riprodotto in loop, dopo il primo tocco o clic sulla pagina, perché i browser non permettono l'audio automatico. Si può spegnere in qualsiasi momento con il pulsante **Musica** in alto a destra. Se il file non viene trovato, il gioco ripiega su un breve jingle jazz generato dal browser.

## 🛠️ Dietro le quinte

- **Un solo file**: tutto il gioco (grafica, regole e bot) è in [`index.html`](index.html), in HTML, CSS e JavaScript puro, senza framework.
- **Stanze online** tramite MQTT su WebSocket: i giocatori di una stanza si scambiano lo stato della partita attraverso un broker pubblico (`broker.emqx.io`). Non scrivere nel gioco informazioni personali o riservate.
- **Hosting** su [GitHub Pages](https://pages.github.com/).

### Provarlo sul tuo computer

```bash
git clone https://github.com/miller0202/Scala40.git
cd Scala40
# apri index.html nel browser
```

Per avere anche la musica serve che `JazzMusic.mp3` sia nella stessa cartella di `index.html`.

### Struttura della repo

```
Scala40/
├── index.html      # il gioco
├── JazzMusic.mp3   # musica di sottofondo
└── README.md       # questa pagina
```

## 🤝 Contribuire

Hai trovato un errore o hai un'idea per migliorare il gioco? Apri una **issue** o proponi una **pull request**: ogni suggerimento è benvenuto.

---

<div align="center">

Fatto con ♠ ♥ ♦ ♣ per giocare insieme.

</div>
