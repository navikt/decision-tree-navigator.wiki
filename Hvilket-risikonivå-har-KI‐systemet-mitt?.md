# Hvilket risikonivå har KI-systemet mitt?

## Start (`start`)
**Spørsmål:**  
Skal KI-systemet brukes på hjelpemiddelområdet?

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`highrisk`](#highrisk)  
  *KI-systemet skal brukes på hjelpemiddelområdet.*  
- **Nei** → [`node2`](#node2)  
  *KI-systemet skal ikke brukes på hjelpemiddelområdet.*

---

## Offentlig myndighetsutøvelse (`node2`)
**Spørsmål:**  
Skal du bruke KI-systemet til oppgaver som er en del av NAVs utøvelse av offentlig myndighet?

**Hjelp:**  
Skal du bruke systemet til å løse Navs lovfestede oppgaver, f.eks. i saksbehandling eller ved gjennomføring av tiltak, kontroll eller oppfølging av regelverk, svarer du «ja» her. Dette gjelder selv om KI-systemet ikke har noe grensesnitt mot borgerne eller Navs brukere.

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`profilering`](#profilering)  
  *KI-systemet skal brukes til offentlig myndighetsutøvelse.*  
- **Nei** → [`node3`](#node3)  
  *KI-systemet skal ikke brukes til offentlig myndighetsutøvelse.*

---

## Rekruttering og ansatt-monitorering (`node3`)
**Spørsmål:**  
Skal du bruke KI-systemet til rekruttering og ansettelse eller for å monitorere eller evaluere Nav-ansattes aktivitet eller innsats?

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`profilering`](#profilering)  
  *KI-systemet skal brukes til rekruttering/ansettelse eller for å monitorere/evaluere Nav-ansatte.*  
- **Nei** → [`lowrisk`](#lowrisk)  
  *KI-systemet skal ikke brukes til dette.*

---

## Profilering etter GDPR (`profilering`)
**Spørsmål:**  
Profilerer KI-systemet individer etter definisjonen i GDPR?

**Hjelp:**  
GDPR art. 4 nr. 4: automatisert behandling for å vurdere personlige aspekter (arbeidsprestasjoner, økonomi, helse, preferanser, interesser, pålitelighet, atferd, lokasjon, bevegelser).

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`highrisk`](#highrisk)  
  *KI-systemet profilerer individer.*  
- **Nei** → [`node4`](#node4)  
  *KI-systemet profilerer ikke individer.*

---

## Smalt prosessteg (`node4`)
**Spørsmål:**  
Skal KI-systemet kun utgjøre et smalt prosessteg?

**Hjelp:**  
Henvisning til KI-forordningen art. 6(3)(a) + fortalepunkt 53. Eksempler: strukturering av data, dokumentklassifisering, duplikatdeteksjon. NB: må registreres i EU-databasen (art. 71).

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`lowrisk`](#lowrisk)  
  *Systemet utfører kun et smalt prosessteg.*  
- **Nei** → [`node5`](#node5)  
  *Systemet utfører mer enn et smalt prosessteg.*

---

## Forbedring av tidligere menneskelig oppgave (`node5`)
**Spørsmål:**  
Skal KI-systemet brukes for å forbedre resultatet av en tidligere utført menneskelig oppgave eller aktivitet?

**Hjelp:**  
Typisk språkvask, strukturering, oppsummering, kobling til strategiske mål, osv.

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`lowrisk`](#lowrisk)  
  *Systemet brukes for å forbedre en tidligere menneskelig aktivitet.*  
- **Nei** → [`node7`](#node7)  
  *Systemet brukes ikke på denne måten.*

---

## Gjenkjenning av mønstre/avvik i avgjørelser (`node6`)
*(Denne noden er teknisk i JSON-en, men er ikke lenket inn fra flyten. Ta den med eller fjern den.)*

**Spørsmål:**  
Skal KI-systemet brukes for å gjenkjenne mønstre i avgjørelser eller avvik fra tidligere praksis?

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`highrisk`](#highrisk)  
- **Nei** → [`node7`](#node7)

---

## Forberede avgjørelse innen Billag 3-områder (`node7`)
**Spørsmål:**  
Skal KI-systemet brukes for å forberede en avgjørelse eller vurdering på et av områdene omtalt i Billag 3?

**Hjelp:**  
Filhåndtering, søk/gjenfinning, tekst-/talebehandling, kobling av dokumenter, oversettelser, oppsummeringer, osv. (jf. art. 6(3)(d)).

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`lowrisk`](#lowrisk)  
  *Systemet brukes for å forberede beslutning/vurdering.*  
- **Nei** → [`highrisk`](#highrisk)  
  *Systemet skal ikke brukes til dette.*

---

# Sluttnoder

## Høy risiko (`highrisk`)
**Konklusjon:**  
Høy risiko (high-risk system etter KI-forordningen)

**Hjelp:**  
Se art. 3 nr. 3 for definisjon av «tilbyder».

---

## Ikke høy risiko (`lowrisk`)
**Konklusjon:**  
Ikke høy risiko
