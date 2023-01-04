- [Suport](#suport)
- [Exerciții](#exerciții)
  - [1 - Fuzzing cu AFL++ 💁](#1---fuzzing-cu-afl-)
  - [2 - Code Review 💁](#2---code-review-)


<hr/>

# Suport

<a href="https://github.com/iosifache/BinExpLabs/blob/main/labs/bof-shellcode/support/export.pdf">
    <kbd>
        <img src="https://raw.githubusercontent.com/iosifache/BinExpLabs/main/labs/bof-shellcode/support/preview.png" width="400px" alt="Preview">
    </kbd>
</a>

# Exerciții

## 1 - Fuzzing cu AFL++ 💁

Plecând de la executabilul `essay-checker.elf`, identificați o intrare validă. Folosiți această intrare ca punct de plecare pentru fuzzing-ul cu AFL++. Scopul este de a obține un *crash*, pe care să îl analizați ulterior.

În cazul în care niciun crash nu este identificat în timp util, scădeți lungimea buffer-ului (constanta `BUFFER_LENGTH`), recompilați și relansați AFL++.

## 2 - Code Review 💁

Parcurgeți fiecare fișier sursă C din folder-ul `code-review` și identificați vulnerabilitatea fiecăruia. Opțional, validați presupunerile pe care le faceți rulând programul și oferind o intrare malițioasă acestuia.