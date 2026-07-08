# Privatlivspolitik — TV MIDTVEST Mobilvisning

*Senest opdateret: 8. juli 2026*

## Kort fortalt

Udvidelsen **indsamler, gemmer eller videresender ingen persondata**. Der er
ingen analytics, ingen tracking og ingen kommunikation med eksterne servere.
Al funktionalitet kører lokalt i din browser.

## Hvilke data gemmes — og hvor

Udvidelsen gemmer udelukkende dine egne indstillinger:

- Listen over domæner, du har valgt at vise i mobilvisning
- Valgt skærmstørrelse (enhed) og zoomniveau
- Valgt standardvisning (desktop/mobil)

Indstillingerne gemmes via `chrome.storage.sync`, dvs. lokalt i browseren og —
hvis du er logget ind med browser-synkronisering — i din egen browserprofils
synkroniserede lager (Google/Microsoft). TV MIDTVEST har ikke adgang til dem.

## Hvad udvidelsen gør teknisk

- Ændrer User-Agent-headeren og fjerner indlejringsblokerende headers
  (`X-Frame-Options`/CSP) **udelukkende** for de domæner, du selv har sat på
  listen, og kun når siden vises i udvidelsens egen mobilfremviser.
- Justerer cookie-indstillinger for de listede domæner, så dit cookie-samtykke
  på siden huskes på tværs af mobil- og desktopvisning. Udvidelsen læser ikke
  selv cookies og sender dem ikke videre.
- Indlæser kun scripts på de domæner, der står på din liste — ikke på andre
  hjemmesider.

## Hvad udvidelsen IKKE gør

- Indsamler ikke browserhistorik, søgninger eller sidens indhold
- Sender ingen data til TV MIDTVEST eller tredjeparter
- Indeholder ingen reklamer, analytics eller fjern-kode

## Kontakt

Spørgsmål om udvidelsen eller denne politik: TV MIDTVEST, maor@tvmidtvest.dk

---

# Privacy Policy — TV MIDTVEST Mobile View (English)

*Last updated: July 8, 2026*

This extension **does not collect, store, or transmit any personal data**.
There is no analytics, no tracking, and no communication with external servers.

The extension only stores your own settings (the list of domains you choose to
display in mobile view, the selected device size, zoom level, and default view
mode) via `chrome.storage.sync` — locally in your browser and, if browser sync
is enabled, in your own browser profile's synced storage. TV MIDTVEST has no
access to this data.

Technically, the extension modifies the User-Agent header and removes
frame-blocking headers (`X-Frame-Options`/CSP) **only** for domains you have
explicitly added to your list, and only when the page is displayed inside the
extension's own mobile viewer. It adjusts cookie settings for listed domains so
your cookie-consent choice is remembered across mobile and desktop view; it
does not read or transmit cookies. Scripts are injected only on listed domains.

Contact: TV MIDTVEST, maor@tvmidtvest.dk
