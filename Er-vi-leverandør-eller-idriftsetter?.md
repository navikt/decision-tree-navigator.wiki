# Er vi leverandør eller idriftsetter?

## Start (`start`)
**Spørsmål:**  
Har Nav utviklet eller spesialbestilt KI-systemet?

**Hjelp:**  
Et eksempel på det motsatte er der Nav kjøper hyllevare, altså et ferdigutviklet KI-system eller en GKI-modell som allerede finnes på markedet hos en leverandør. I disse tilfellene kan du svare nei her.

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`provider`](#provider)  
  *Du utvikler eller spesialbestiller KI-systemet.*  
- **Nei** → [`node2`](#node2)  
  *Du hverken utvikler eller spesialbestiller KI-systemet.*

---

## Vesentlige endringer (`node2`)
**Spørsmål:**  
Gjør du trening, finjustering ("fine-tuning"), parameterendring eller annet som vesentlig endrer KI-systemet?

**Hjelp:**  
En vesentlig endring er en endring i et KI-system etter at det har blitt satt på markedet eller tatt i bruk, som ikke var planlagt under den opprinnelige samsvarsvurderingen (Conformity Assessment). En slik endring kan påvirke om KI-systemet fremdeles oppfyller kravene i KI-forordningen, og kan endre den tiltenkte bruken.  
Eksempler på vesentlig endring: endringer i operativsystem eller programvarearkitektur som påvirker etterlevelse.  
Eksempler på *ikke* vesentlig endring: endringer som var planlagt av leverandøren, f.eks. ytelsesendringer gjennom videre læring etter markedsføring.

Dersom Nav gjør en vesentlig endring, må vi gjøre en ny samsvarsvurdering.

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`provider`](#provider)  
  *Du gjør en vesentlig endring ("substantial modification").*  
- **Nei** → [`node3`](#node3)  
  *Du gjør ingen vesentlig endring ("substantial modification").*

---

## Endret tiltenkt bruk (`node3`)
**Spørsmål:**  
Skal du bruke KI-systemet til noe annet enn det er bestemt at KI-systemet kan brukes til?

**Hjelp:**  
Du finner informasjon om systemets tiltenkte bruk i instruksjoner, teknisk dokumentasjon, avtaler eller salgsmateriale.

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`provider`](#provider)  
  *Du skal bruke KI-systemet til noe annet enn det tilbyderen har beskrevet ("intended purpose").*  
- **Nei** → [`node4`](#node4)  
  *Du skal bruke KI-systemet i tråd med tilbyders anvisninger.*

---

## Navs navn og logo (`node4`)
**Spørsmål:**  
Skal KI-systemet tas i bruk under Navs navn eller logo?

**Begrunnelse (valgfri):** Begrunn svaret ditt

**Alternativer:**  
- **Ja** → [`provider`](#provider)  
  *KI-systemet benyttes under Navs navn og logo.*  
- **Nei** → [`deployer`](#deployer)  
  *KI-systemet benyttes ikke under Navs navn og logo.*

---

# Sluttnoder

## Provider (`provider`)
**Konklusjon:**  
Nav har rollen som **tilbyder/leverandør (provider)** av KI-systemet.

**Hjelp:**  
Se art. 3 nr. 3 i KI-forordningen for definisjon av "provider".

---

## Deployer (`deployer`)
**Konklusjon:**  
Nav har rollen som **bruker/idriftsetter (deployer)** av KI-systemet.

**Hjelp:**  
Se art. 3 nr. 4 i KI-forordningen for definisjon av "deployer".  
Se *Støtte til etterlevelse* for hvilke krav som gjelder basert på risikoklassifisering.

