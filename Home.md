**Ime projekta:** Pompen  
**Ime skupine:** BNA  

**Člani skupine:** 
- Blaž Pšeničnik (vodja)
- Nik Tomažič
- Alen Stopajnik

## Ideja projekta

Projekt Pompen zajema spletni uporabniški vmesnik in spletno storitev, ki obdeluje obdeuje podatke, ki jih pošiljajo črpališča odpadnih voda. Slednja pošiljajo podatke preko mobilnega omrežja 3G. Uporabniški vmesnik omogča napredno vizualizacijo črpališč in prikaz le-teh na zemljevidu, storitev pa hrani zgodovino podatkov in jih pretaka v živo do končnih uporabnikov.

## Struktura projekta

Projekt je razdeljen na sledeče dele:

1. [pompen-backend](https://github.com/BNA-team/pompen-backend) - zaledni del 
1. [pompen-frontend-nextjs](https://github.com/BNA-team/pompen-frontend-nextjs) - čelni del spletne aplikacije
1. [pompen-cicd](https://github.com/BNA-team/pompen-cicd) - CI/CD
1. [kasperc](https://github.com/BNA-team/kasperc) - domensko specifični jezik

> Wiki vsebuje navodila za vzpostavitev vsakega dela projekta.

## Ključni primeri uporabe

### Prijava v spletno aplikacijo

1. Uporabnik odpre svoj najljubši spletni brskalnik in navigira na [pompen.pompen.com](pompen.pompen.com).
1. Stran uporabnika preusmeri na `login/`.
1. Uporabnik vnese svoje uporabniško ime in geslo.
1. Uporabnik je ob kliku na "Login" prijavljen v spletno aplikacijo.

### Pregled črpališč na zemljevidu

1. Najprej uporabnik naredi vse korake opisane pri "Prijava v spletno aplikacijo".
1. Uporabnik v zgornjem meniju izbere "Map".
1. Uporabniku je prikazan zemljevid, ki vsebuje črpališča.

### Realno-časovni prikaz črpališča

1. Najprej uporabnik naredi vse korake opisane pri "Prijava v spletno aplikacijo".
1. Nato uporabnik izbere črpališče.
1. Uporabnik vidi vse podrobnosti o črpališču.

### Dodajanje novega črpališča

1. Najprej uporabnik naredi vse korake opisane pri "Prijava v spletno aplikacijo".
1. Uporabnik zgoraj desno klikne na "Add pump".
1. Izpolni vse podatke in stisne na "Save".
1. Novo črpališče se nato doda na naslovno stran.

### Urejanje obstoječega črpališča

1. Najprej uporabnik naredi vse korake opisane pri "Realno-časovni prikaz črpališča".
1. Uporabnik v spodnjem levem kotu stisne na "Edit" in spremeni podatke.
1. Ko je zadovoljen s spremembami, stisne na "Save".
1. Podatki črpališča se posodobijo.

## Dokumentacija izvedenih lastnosti

Dokumentacija posameznih lastnosti je vidna znotraj JIRA-e.

![pompen jira](https://i.ibb.co/j8FwgJf/skraa.png)
