# Git
# GitHub
# LaTeX
# Úlohy
Přehled typů úloh v MKi
| úloha | typ | počet bodů |
|-------|-----| ---------- |
| U1  | Poznávačka/přiřazovačka | 3 |
| U2  | *Kroužkovací* | 2 |
| U3  | **Random úloha** | 2 |
| U4  | Problémovka | 3 |
| U5  | *Hard* | 5 |
| A   | Astronomie | 2 |
| K   | Kvantovka | 2 |
| B   | Bonus | 5 |
# Makra
## Příkazy
### `\firstpage[]{}{}`
Funkce - Vytvoří úvodní stránku zadání série/řešení série s logem MKi a qr kódem na zadání/řešení na webu.

Argumenty - 1 nepovinný `[t]` - _task_ - default, `[s]` - _solution_, 2 povinné 

Syntax - `\firstpage[t]{cesta-k-logu}{cesta-ke-qr-kódu-s-el.-verzí-zadání}` nebo `\firstpage[s]{cesta-k-logu}{cesta-ke-qr-kódu-s-el.-verzí-řešení}`

### `\proborigin{}`
Funkce - Vytvoří text původu úlohy v kurzívě zarovnaný doprava a horizontální čárou pod ním

Argumenty - 1 povinný

Syntax - `\proborigin{původ-úlohy}`

### `\imagearray[]{}{}{}{}{}{}`
Funkce - Vytvoří řadu obrázků a centrované popisy pod nimy

Argumenty - 1 nepovinný [0.25] - default, 6 povinných

Syntax - `\imagearray[škálování-obrázků]{cesta-k-obr.-1}{popis-obr.-1}{cesta-k-obr.-2}{popis-obr.-2}{cesta-k-obr.-3}{popis-obr.-3}`

### `\taskframe{}{}`
Funkce - Vytvoří rámeček s nadpisem a obsahem pro 1. úlohu (poznávačka/přiřazovačka)

Argumenty - 2 povinné

Syntax - `\taskframe{nadpis-rámečku}{obsah-rámečku}`

### `\question{}`
Funkce - Vytvoří text otázky s `\item` podle potřeby

Argumenty - 1 povinný

Syntax - `\question{text-otázky}`

### `\multiplechoice[]{}[][][][][]`
Funkce - Vytvoří text otázky a možnosti odpovědí s `\item` podle potřeby

Argumenty - 6 nepovinných, 4 - default, 1 povinný

Syntax - `\multiplechoice[počet-možností]{otázka}[možnost1][možnost2][možnost3][možnost4][možnost5]`

### `\tasktext[]`
Funkce - Vytvoří text _Úloha:_/_Úlohy:_ se správným odsazením

Argumenty - 1 nepovinný `[s]` - _single_ - default, `[m]` - _multiple_

Syntax - `\tasktext[s]` nebo `\tasktext[m]`

### `\endqrcodes`
Funkce - Vytvoří řadu tří qr kódů pro koncovou stránku série

Argumenty - 1 nepovinný [0.3] - deafult, 6 povinných

Syntax - `\imagearray[škálování-qr-kódu]{cesta-ke-qr-kódu-1}{popis-qr-kódu-1}{cesta-ke-qr-kódu-2}{popis-qr-kódu-2}{cesta-ke-qr-kódu-3}{popis-qr-kódu-3}`

### `\sign`
Funkce - Vytvoří podpis

Argumenty - 3 nepovinné [mail] - default, [nomail], [Jindřich Anderle, Vojtěch Kubrycht, Michal Stroff] - default, [kvantuminformaci@gmail.com] - default

Syntax - `\sign[mainl/nomail][jméno/a][email]`

## Prostředí
### `questions`
Funkce - Vytvoří `enumerate` prostředí (s custom parametry) pro několik otázek (`\question`, `\multiplechoice`)

Argumenty - 0

Syntax:

```
\begin{questions}
   \question
   \multiplechoice
\end{questions}
```
