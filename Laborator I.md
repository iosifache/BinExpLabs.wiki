- [Suport](#suport)
- [Exerciții](#exerciții)
  - [1 - Număr de Șiruri de Caractere Printabile 🏁](#1---număr-de-șiruri-de-caractere-printabile-)
  - [2 - Tipuri de Șiruri de Caractere Printabile 💁](#2---tipuri-de-șiruri-de-caractere-printabile-)
  - [3 - Număr de Simboluri 🏁](#3---număr-de-simboluri-)
  - [4 - Proveniența Simbolurilor 💁](#4---proveniența-simbolurilor-)
  - [5 - Automatizarea Analizei Dinamice cu `pwntools` 🏁](#5---automatizarea-analizei-dinamice-cu-pwntools-)
  - [6 - Librării Dinamice 💁](#6---librării-dinamice-)
  - [7 - Dezasamblarea Programelor 💁](#7---dezasamblarea-programelor-)
  - [8 - Apeluri de Sistem 💁](#8---apeluri-de-sistem-)
  - [9 - Conexiuni 💁](#9---conexiuni-)

<hr/>

# Suport

<a href="https://github.com/iosifache/BinExpLabs/blob/main/Laboratoare/1%20-%20Introducere/Suport/export.pdf">
    <kbd>
        <img src="https://raw.githubusercontent.com/iosifache/BinExpLabs/main/Laboratoare/1%20-%20Introducere/Suport/preview.png" width="400px" alt="Support preview">
    </kbd>
</a>

# Exerciții

## 1 - Număr de Șiruri de Caractere Printabile 🏁

Câte șiruri de caractere cu lungime mai mare de 10 există în executabilul `lyrics.elf`?

*Flag*-ul este în format `[0-9]*`.

## 2 - Tipuri de Șiruri de Caractere Printabile 💁

De unde provin șirurile de caractere găsite în executabilul `lyrics.elf`?

## 3 - Număr de Simboluri 🏁

Identificați numărul de simboluri din segmentul de cod al executabilului `lyrics.elf`. 

*Flag*-ul este în format `[0-9]*`.

## 4 - Proveniența Simbolurilor 💁

Judecând după tipurile pe care comanda `nm` le produce asupra executabilului `lyrics.elf`, presupuneți de unde vin simbolurile `lyrics`, `puts` și `main`.

## 5 - Automatizarea Analizei Dinamice cu `pwntools` 🏁

Rulați programul `flag-checker.elf`. Cum operațiunile ce trebuiesc efectuate sunt prea multe, automatizați tot procesul de identificare a *flag*-ului cu ajutorul librăriei `pwntools`.

*Flag*-ul este în format `SI{[A-Z_]*}`.

## 6 - Librării Dinamice 💁

Identificați modalitatea prin care executabilul `flag-checker.elf` apelează funcția de verificare a *flag*-ului.

## 7 - Dezasamblarea Programelor 💁

Puteți identifica *flag*-ul de la sarcina de mai sus prin rularea comenzii `strings` asupra programului?

Dacă nu, vă puteți da seama de ce din dezasamblarea funcției `check_flag` din librăria `libcheckflag.so`? Încercați aceeași tip de dezasamblare în Ghidra, eventual folosind funcția de decompilare.

## 8 - Apeluri de Sistem 💁

Comanda `python3 -m http.server 8080` poate fi utilizată pentru crearea rapidă a unui server web pe portul 8080. Folosiți comanda `strace` pentru a identifica apelurile de sistem specifice creării unui *socket* și a acceptării conexiunilor pe el.

## 9 - Conexiuni 💁

Folosind aceeași comandă ca la exercițiul anterior, identificați portul deschis folosind comanda `netstat`. Puteți filtra în funcție de starea în care se află *socket*-ul și de protocolul folosit.