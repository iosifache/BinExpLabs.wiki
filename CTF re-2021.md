# Descriere

CTF-ul reevaluează practic cunoștințele deprinse la aceste laboratoare. El se desfășoară pe o durată de 21 de zile.

# Componență

CTF-ul este format din 2 probleme ce pot fi rezolvate individual (fără vreo dependență între ele).

## `cat_bofs`

- **Scop**: Exploatarea executabilului prin deducerea intrării ce trebuie oferită executabilului pentru a afișa flag-ul
- **Puncte**: `5`

## `seh_bof`

- **Scop**: Explicarea detaliată a modului în care un [exploit Python](https://0day.today/exploit/34263) este folosit pentru a ataca programul Atomic Alarm Clock 6.3. Nu este necesară analiza dinamică, fiind de ajuns una statică (atât a programului vulnerabil, cât și a exploit-ului). De menționat aici este că accentul cade pe explicațiile pentru fiecare secțiune a documentului de rezolvare.
- **Puncte**: `4`

# Trimiterea Rezolvărilor

După rezolvarea exercițiilor, se va crea o arhivă ZIP numită `GRUPĂ_NUME_PRENUME.zip`, unde `GRUPĂ` este indicativul grupei de studiu (de exemplu, `C124`). Ea va fi încărcată pe Moodle.

Arhiva trebuie să respecte următoarea structură:

```
.
├── cat_bofs
│   ├── WRITEUP.md               Fișier de detaliere a rezolvării
│   └── ...                      Alte fișiere care demonstrează rezolvarea
└── seh_bof
    ├── WRITEUP.md               Fișier de detaliere a rezolvării
    └── ...                      Alte fișiere care demonstrează rezolvarea
```

`WRITEUP.md` reprezintă un fișier Markdown în care se detaliază modalitatea în care problema a fost rezolvată. El trebuie să respecte structura fișierului [`Writeup.md`](Writeup.md) (cu *preview* [aici](Writeup)) pentru primul exercițiu și a [`Writeup pentru Explicarea unui Exploit.md`](Writeup%20pentru%20Explicarea%20unui%20Exploit.md) (cu *preview* [aici](Writeup%20pentru%20Explicarea%20unui%20Exploit)) pentru al doilea.

# Corectare

Corectarea va presupune notarea pe o scară de la 1 la 5 a primei probleme și oferirea, într-o manieră binară (fie punctaj complet, fie 0), a punctajului pentru a doua problemă. În final, aceste punctaje vor fi adunate pentru a obține nota finală a temei. 

În cazul în care fișierul de detaliere a rezolvării unei probleme nu este trimis, problema respectivă nu va fi corectată și punctată.