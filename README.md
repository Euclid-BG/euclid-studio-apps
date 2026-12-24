# Euclid Studio

*[Read this page in English](README.en.md)*

> **Ogni risposta, una prova.**

Euclid Studio è un programma per Mac, Windows e Linux che legge i documenti pieni di
regole (leggi, regolamenti, procedure aziendali) e risponde a domande come
«questa regola vale per noi?». Accanto a ogni risposta mostra **perché**: le regole
applicate, i fatti usati e la frase esatta del documento da cui vengono.

**È un'idea sperimentale.** La stiamo facendo provare per capire se è utile. Se lo
sarà, potremmo valutare una versione di produzione, con i miglioramenti scelti fra
i suggerimenti di chi l'ha usata. Per ora non c'è una promessa né una data.

## Come funziona, in parole semplici

Un'intelligenza artificiale che risponde da sola può sbagliare con molta sicurezza.
Qui il lavoro è diviso in tre:

1. **L'intelligenza artificiale legge** il documento e propone le regole che ci trova.
2. **Una persona controlla** quelle proposte, una per una, e approva solo quelle giuste.
3. **Un motore logico risponde** usando solo le regole approvate. A parità di regole
   e di fatti la risposta è sempre la stessa, e si può controllare passo per passo.

Un esempio che trovi già pronto: un'azienda usa un programma per selezionare i
curriculum. Secondo il regolamento europeo sull'intelligenza artificiale è un
sistema ad alto rischio? Euclid Studio risponde, e mostra l'articolo e la frase che
portano a quella conclusione.

## A chi è rivolto

- a chi si occupa di norme, conformità, sicurezza o qualità, e deve saper spiegare
  da dove viene una risposta;
- a insegnanti e studenti che vogliono vedere un'intelligenza artificiale lavorare
  insieme a un sistema che dimostra quello che dice;
- a chi è curioso di capire che cosa si può fare con l'intelligenza artificiale sul
  proprio computer.

Non serve saper programmare.

## Scaricare e installare

I programmi sono nella pagina **[Releases](https://github.com/Euclid-BG/euclid-studio-apps/releases)**,
sotto «Assets».

| Il tuo computer | Il file da scaricare |
|---|---|
| Mac con chip Apple (M1 e successivi) | `Euclid-Studio-0.1.0-Mac-Apple-Silicon.dmg` |
| Mac con processore Intel | `Euclid-Studio-0.1.0-Mac-Intel.dmg` |
| Windows 10 o 11, a 64 bit | `Euclid-Studio-0.1.0-Windows.exe` |
| Linux a 64 bit (Debian 12, Ubuntu 22.04 e successive) | `Euclid-Studio-0.1.0-Linux.deb` |

Per sapere quale Mac hai: menu Apple › *Informazioni su questo Mac*. Serve macOS 13
o successivo. Se all'avvio il Mac avvisa che l'app non si aprirà nelle prossime versioni di
macOS, hai installato la versione Intel su un Mac con chip Apple: scarica l'altra.

**Il computer potrebbe mostrare un avviso.** Il programma non è ancora registrato
presso Apple e Microsoft, quindi al primo avvio può comparire un messaggio che dice
che l'autore non è verificato. Scaricalo solo da questa pagina, poi:

- **su Mac**: apri il file, trascina Euclid Studio in Applicazioni e aprilo. Se viene
  bloccato, vai in *Impostazioni di Sistema › Privacy e sicurezza*, scorri fino al
  messaggio su Euclid Studio e premi *Apri comunque*;
- **su Windows**: apri il file. Se compare «PC protetto da Windows», premi
  *Ulteriori informazioni* e poi *Esegui comunque*.

**Su Linux** apri un terminale nella cartella in cui hai scaricato il file e scrivi:

```bash
sudo apt install ./Euclid-Studio-0.1.0-Linux.deb
```

Euclid Studio compare nel menu delle applicazioni. Se la finestra resta bianca (succede
con alcune schede video), avvialo dal terminale con
`WEBKIT_DISABLE_DMABUF_RENDERER=1 euclid-studio`.

Chi vuole controllare che il file sia arrivato integro trova i codici in
`SHA256SUMS.txt`, accanto ai programmi.

## Che cosa funziona subito, e che cosa richiede Ollama

**Subito, senza installare altro**, ci sono quattro progetti già pronti: il
regolamento europeo sull'intelligenza artificiale (AI Act), DORA, NIS2 e la policy di
sicurezza di un'azienda immaginaria. Puoi fare le domande d'esempio, vedere le prove,
risalire al testo e scaricare un rapporto.

**Con [Ollama](https://ollama.com)**, un programma gratuito che fa girare i modelli di
intelligenza artificiale sul tuo computer, puoi anche scrivere domande con parole tue
e lavorare sui tuoi documenti. I modelli consigliati occupano circa 9 e 14 GB e
chiedono un computer con molta memoria; nelle Impostazioni se ne possono scegliere di
più piccoli, con risultati meno precisi.

**I tuoi documenti restano sul tuo computer.** Euclid Studio non li manda a noi né ad altri.

## Da sapere prima di fidarsi

- Le risposte **non sono una consulenza legale** e non sostituiscono un professionista.
- Le leggi incluse sono coperte **in parte**: il programma dice quali articoli sono stati
  trasformati in regole e quali no.
- È un software sperimentale, senza garanzie e senza un servizio di assistenza.

## Manuali

| Italiano | English |
|---|---|
| [Manuale d'uso](manuali/Manuale-Euclid-Studio.pdf) | [User manual](manuali/Euclid-Studio-Manual-EN.pdf) |
| [Dalla domanda alla risposta](manuali/Dalla-Domanda-alla-Risposta-Euclid-Studio.pdf), il percorso in breve | [From question to answer](manuali/Euclid-Studio-From-Question-to-Answer-EN.pdf) |
| [Compendio delle domande](manuali/Compendio-Domande-Euclid-Studio.pdf) | [Question compendium](manuali/Euclid-Studio-Question-Compendium-EN.pdf) |

## Dicci che cosa ne pensi

I suggerimenti sono il motivo per cui questa pagina esiste. Apri la scheda
**[Issues](https://github.com/Euclid-BG/euclid-studio-apps/issues/new/choose)** e scegli
«Un suggerimento» o «Qualcosa non funziona». Serve un account GitHub gratuito, e quello
che scrivi è pubblico: non incollare documenti riservati.

## Licenza

- **Gratis** per uso personale e didattico, scuole e musei compresi.
- **Aziende, enti e professionisti** possono provarlo gratis; per usarlo nel lavoro serve
  un accordo con noi: ginnamorato1961@gmail.com.
- **Non si può vendere né ridistribuire.** Per farlo conoscere, manda questa pagina.
- **Nessuna garanzia e nessuna responsabilità** degli autori per l'uso che se ne fa.

Questo è un riassunto: vale il testo completo in [LICENZA.txt](LICENZA.txt). I componenti
di altri usati dal programma sono elencati in [NOTICE.txt](NOTICE.txt).

Beppe Innamorato e Meo Bogliolo
