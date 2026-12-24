# Euclid Studio

*[Leggi questa pagina in italiano](README.md)*

> **Every answer, a proof.**

Euclid Studio is a program for Mac, Windows and Linux that reads documents full of rules
(laws, regulations, company procedures) and answers questions such as "does this rule
apply to us?". Next to every answer it shows **why**: the rules it applied, the facts it
used and the exact sentence of the document they come from.

**It is an experimental idea.** We are letting people try it to find out whether it is
useful. If it is, we might consider a production version, with improvements chosen from
the suggestions of the people who used it. For now there is no promise and no date.

## How it works, in plain words

An artificial intelligence answering on its own can be wrong with great confidence. Here
the work is split in three:

1. **The AI reads** the document and proposes the rules it finds.
2. **A person checks** those proposals, one by one, and approves only the right ones.
3. **A logic engine answers** using only the approved rules. With the same rules and the
   same facts the answer is always the same, and it can be checked step by step.

One example is ready for you: a company uses a program to screen CVs. Is it a high-risk
system under the EU Artificial Intelligence Act? Euclid Studio answers, and shows the
article and the sentence that lead to that conclusion.

## Who it is for

- people who deal with regulations, compliance, security or quality, and must be able to
  explain where an answer comes from;
- teachers and students who want to see an AI work side by side with a system that proves
  what it says;
- anyone curious about what can be done with artificial intelligence on their own computer.

You do not need to know how to program.

## Download and install

The programs are on the **[Releases](https://github.com/Euclid-BG/euclid-studio-apps/releases)**
page, under "Assets".

| Your computer | File to download |
|---|---|
| Mac with an Apple chip (M1 and later) | `Euclid-Studio-0.1.0-Mac-Apple-Silicon.dmg` |
| Mac with an Intel processor | `Euclid-Studio-0.1.0-Mac-Intel.dmg` |
| Windows 10 or 11, 64-bit | `Euclid-Studio-0.1.0-Windows.exe` |
| 64-bit Linux (Debian 12, Ubuntu 22.04 and later) | `Euclid-Studio-0.1.0-Linux.deb` |

To find out which Mac you have: Apple menu › *About This Mac*. macOS 13 or later is required.
If at start-up your Mac warns that the app will not open in a future release of macOS, you have
installed the Intel version on a Mac with an Apple chip: download the other one.

**Your computer may show a warning.** The program is not yet registered with Apple and
Microsoft, so at the first start a message may say that its author is not verified.
Download it only from this page, then:

- **on a Mac**: open the file, drag Euclid Studio into Applications and open it. If it is
  blocked, go to *System Settings › Privacy & Security*, scroll down to the message about
  Euclid Studio and press *Open Anyway*;
- **on Windows**: open the file. If "Windows protected your PC" appears, press *More info*
  and then *Run anyway*.

**On Linux** open a terminal in the folder where you downloaded the file and type:

```bash
sudo apt install ./Euclid-Studio-0.1.0-Linux.deb
```

Euclid Studio appears in the applications menu. If the window stays white (it happens with
some graphics cards), start it from the terminal with
`WEBKIT_DISABLE_DMABUF_RENDERER=1 euclid-studio`.

If you want to check that the file arrived intact, the codes are in `SHA256SUMS.txt`, next
to the programs.

## What works straight away, and what needs Ollama

**Straight away, with nothing else to install**, you have four ready-made projects: the EU
Artificial Intelligence Act, DORA, NIS2 (the Italian implementing decree) and the security
policy of an imaginary company. You can ask the example questions, see the proofs, go back
to the text and download a report. The interface is in Italian and English.

**With [Ollama](https://ollama.com)**, a free program that runs AI models on your own
computer, you can also write questions in your own words and work on your own documents. The
recommended models take about 9 and 14 GB and need a computer with plenty of memory; in
Settings you can choose smaller ones, with less accurate results.

**Your documents stay on your computer.** Euclid Studio does not send them to us or to anyone else.

## Before you rely on it

- The answers are **not legal advice** and do not replace a professional.
- The laws included are covered **in part**: the program tells you which articles have been
  turned into rules and which have not.
- It is experimental software, with no warranty and no support service.

## Manuals

| English | Italiano |
|---|---|
| [User manual](manuali/Euclid-Studio-Manual-EN.pdf) | [Manuale d'uso](manuali/Manuale-Euclid-Studio.pdf) |
| [From question to answer](manuali/Euclid-Studio-From-Question-to-Answer-EN.pdf), the short version | [Dalla domanda alla risposta](manuali/Dalla-Domanda-alla-Risposta-Euclid-Studio.pdf) |
| [Question compendium](manuali/Euclid-Studio-Question-Compendium-EN.pdf) | [Compendio delle domande](manuali/Compendio-Domande-Euclid-Studio.pdf) |

## Tell us what you think

Suggestions are the reason this page exists. Open the
**[Issues](https://github.com/Euclid-BG/euclid-studio-apps/issues/new/choose)** tab and choose
"A suggestion" or "Something does not work". You need a free GitHub account, and what you
write is public: do not paste confidential documents.

## Licence

- **Free** for personal and educational use, schools and museums included.
- **Companies, organisations and professionals** may try it free of charge; using it in their
  work requires an agreement with us: ginnamorato1961@gmail.com.
- **It may not be sold or redistributed.** To tell others about it, send them this page.
- **No warranty and no liability** of the authors for the use made of it.

This is a summary: the full text in [LICENCE.txt](LICENCE.txt) applies. Third-party
components used by the program are listed in [NOTICE.txt](NOTICE.txt).

Beppe Innamorato and Meo Bogliolo
