# Sprint 3

## Maximilian Waidelich

[Issue #27](https://github.com/re-quest-team/request/issues/27)

### Was gut gelaufen ist

Next.js hat schon sehr gutes eingebautes Support für Internationalized Routing (i18n). Man muss nur eine library auswählen die die richtige Features für uns hat.

Es ging sehr schnell auf 3 Wahlen herunter:
- [`react-intl`](https://formatjs.io/docs/getting-started/installation/)
- [`react-i18next`](https://react.i18next.com/)
- [`next-intl`](https://github.com/amannn/next-intl)

[`react-i18next`](https://react.i18next.com/) ist am Ende weggefallen weil diese kein [Fast Refresh](https://nextjs.org/docs/basic-features/fast-refresh) support hat.

Ich habe mich für [`react-intl`](https://formatjs.io/docs/getting-started/installation/) entschieden weil das setup sehr leicht ist und die extra Features von [`next-intl`](https://github.com/amannn/next-intl) hier nicht gebraucht werden.

Durch Prisma ließ sich die Datenbank ohne Probleme um neue Felder erweitern die für i18n nötig sind.

### Was nicht gut gelaufen ist

Am Anfang habe ich versucht [`react-i18next`](https://react.i18next.com/) zu verwenden, ich habe aber dann erst spät bemerkt dass es kein [Fast Refresh](https://nextjs.org/docs/basic-features/fast-refresh) support hat, und man deshalb bei jeder Änderungen den Server neu starten muss.

Da die App schon weit entwickelt ist, war es viel Arbeit durch jede Datei zu gehen und zu schauen ob es denn da Texte gibt wo i18n eingebaut werden muss.

## Niko Pavlovic

[Issue #30](https://github.com/re-quest-team/request/issues/30)

## lixl99

[Issue #34](https://github.com/re-quest-team/request/issues/34)

## Korbinian Wiesner

[Issue #35](https://github.com/re-quest-team/request/issues/35)

## Abtin Darbandy

[Issue #36](https://github.com/re-quest-team/request/issues/36)

## Michi Paranoia

[Issue #41](https://github.com/re-quest-team/request/issues/41)

## Adrian Prawda

[Issue #42](https://github.com/re-quest-team/request/issues/42)

## Thomas Rottenfusser

[Issue #44](https://github.com/re-quest-team/request/issues/44)
[Instagram Embed Module](https://github.com/re-quest-team/request/wiki/Instagram_Embed_Module)

## Denis Stocker

[Issue #45](https://github.com/re-quest-team/request/issues/45)

## Konstantin Geiger

Krank