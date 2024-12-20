Welcome to the OOPWorkshop wiki!

- Project: Currency converter

## Udvidet Kravspecifikation

1. **Funktionalitet**:
   - Programmet skal kunne konvertere DKK til følgende valutaer:
     - EUR (Euro)
     - USD (Amerikanske Dollar)
     - JPY (Japanske Yen)
   - Brugeren skal kunne indtaste et beløb i DKK, som derefter konverteres til den ønskede valuta.

2. **Brugervenlighed**:
   - Programmet skal have en simpel og intuitiv brugergrænseflade.
   - Der skal være klare instruktioner til brugeren om, hvordan man bruger programmet.

3. **Ydeevne**:
   - Konverteringen skal ske hurtigt, uden mærkbare forsinkelser.
   - Programmet skal kunne håndtere flere samtidige konverteringer.

4. **Sikkerhed**:
   - Programmet skal validere brugerens input for at sikre, at det er et gyldigt beløb.
   - Der skal implementeres fejlhåndtering for at håndtere ugyldige input.

## Verb/Noun Analyse

- **Verber**:
  - Konvertere
  - Indtaste
  - Vise
  - Validere

- **Substantiver**:
  - Valuta
  - Beløb
  - Bruger
  - Program

## CRC-kort

### ValutaConverter
- **Ansvar**: Konvertere beløb fra DKK til andre valutaer.
- **Samarbejdspartnere**: ValutaAPI (https://currencyapi.com/), Brugergrænseflade

### Brugergrænseflade
- **Ansvar**: Interagere med brugeren og vise resultater.
- **Samarbejdspartnere**: ValutaConverter

## Klassediagram
<img width="413" alt="image" src="https://github.com/user-attachments/assets/16e59c8a-48c4-406d-a580-009fdeff04d9" />