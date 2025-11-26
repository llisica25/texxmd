# Rad s tekstom u Pythonu

Digitalni tekst je niz znakova i uz brojeve je najčešća vrsta vrijednosti. Tekst može sadržavati nula ili više znakova. Tekst od nula znakova naziva se prazni tekst (empty string).

U Pythonu se tekst sprema u tip podataka `str`. Svaka vrijednost zapisana u navodnicima smatra se tekstom.

## Tekst u Pythonu

```python
tekst = "ovo je u navodnicima"
tekst = 'ovo je u apostrofima'
tekst = "ako je ' u tekstu koristimo navodnike"
tekst = 'ako je " u tekstu koristimo apostrofe'
tekst = "ovaj \"tekst\" je ispravno zapisan"
```

## Česte pogreške s tekstom

```python
tekst = "ovo je string"
print(tekst)
print("tekst")

ovo_nije_broj = "1"
print(ovo_nije_broj)

ovo_nije_broj + 1
```

## Višeredni tekst

```python
dugi_tekst = """
Ovdje možemo pisati tekst
u više redaka

koristiti "navodnike" i 'apostrofe'
bez problema.
"""
```

## Unicode i hrvatska slova

```python
tekst = "Python radi s čžšćđ"
print(tekst)
```

## Rad s dijelovima teksta (indeksi)

```python
tekst = "Monty Python i značenje života."

tekst[0]
tekst[1]
tekst[0:5]
tekst[6:12]
tekst[-1]
tekst[-2]

tekst[0:tekst.find('y')]
```

## Promjena veličine slova

```python
tekst = "cvrči CVRČI 10-ak cvrčaka"

tekst.lower()
tekst.upper()
tekst.capitalize()
tekst.title()
tekst.swapcase()
```

## Uklanjanje razmaka

```python
tekst = " korisnički unos "

tekst.lstrip()
tekst.rstrip()
tekst.strip()
```

## Uklanjanje znakova

```python
tekst = ".! 2000 .!"

tekst.strip(".")
tekst.strip(".!")
tekst.strip(" .!")
```

## Posebni znakovi

```python
tekst = "Ovaj\ntekst\nima\nnove\nretke"
print(tekst)

tekst = "\tOvaj red počinje tabulatorom"
print(tekst)
```

## Escape znak

```python
tekst = "Ovaj tekst sadrži \\, \" i \'"
print(tekst)
```

## Umetanje teksta

```python
tekst = " Bi{} sam {} i {}"
tekst.format("o", "vani", "zadovoljna")
tekst.format("la", "na predavanju", "umorna")
```

## Imenovani parametri

```python
tekst = """
Bio sam u {mjesto}.
Tamo sam {radnja}.
Bilo mi je {kako}.
"""

tekst.format(mjesto="Zadar", radnja="se kupao", kako="odlično")
```

## Zamjena i provjera

```python
tekst = "Ne da mi se ovo čitati."

tekst.replace("a", "x")
tekst.replace("ne da mi se", "želim")

"o" in tekst
"ovo" in tekst

tekst.count("a")
tekst.find("a")
```
