# Vilken hör inte hit?

Vilken hör inte hit? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vilkenhorintehit.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vilkenhorintehit

> Fyra saker på hyllan, tre hör ihop. Barnet trycker på den som inte hör dit och Kotten säger varför med kategoriens ord.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Matematik årskurs 1–3, Problemlösning: ”Strategier för att lösa matematiska problem i elevnära situationer.” (MA.1-3.6.1)
- Svenska årskurs 1–3, Tala, lyssna och samtala: ”Att lyssna aktivt och återberätta viktiga delar av ett innehåll.” (SV.1-3.2.2)
- Svenska årskurs 1–3, Språkbruk: ”Ord och begrepp för att på ett varierat sätt uttrycka känslor, kunskaper och åsikter.” (SV.1-3.4.2)

## About this app

Fyra saker på hyllan och tre hör ihop. Barnet trycker på den som **inte** hör dit, Kotten
säger varför med kategoriens ord ("Snigeln hör inte hit – de andra kan flyga") och en stjärna
flyger upp till stjärnraden. Sex frågor, sedan fest.

Live: https://spel.shipholm.dev/vilkenhorintehit/ (spelar från startside-appen tills en egen
Shipholm-plats finns — kontot har 50 av 50 appar, så `vilkenhorintehit.shipholm.dev` väntar på
en ledig plats. Repot `enzotown/vilkenhorintehit` är pushat och redo.)

Kopian som serveras ligger i `hubben/vilkenhorintehit/`; `spel/vilkenhorintehit/` är källan.
Vid ändring: kopiera mappen till hubben, byt `og:image` till `https://spel.shipholm.dev/...`
och bumpa hubbens cache.

## Mekaniken

Odd-one-out: till skillnad från Sopsortering och Två sätt att sortera sorteras ingenting —
gruppen är redan given och barnet ska hitta **undantaget**. Det tränar kategoribegrepp,
jämförelse och negationen "inte", som är svårare än att para ihop lika.

Sex kategorier:

| Fråga | De tre | Undantaget |
| --- | --- | --- |
| kan flyga | fågel, fjäril, bi | snigel |
| har hjul | bil, cykel, vagn | stövel |
| kan man äta | äpple, banan, bröd | sten |
| bor i vattnet | fisk, krabba, sjöstjärna | katt |
| är runda | boll, sol, apelsin | penna |
| kan man spela på | trumma, gitarr, flöjt | kudde |

Ordningen bland de fyra slumpas varje gång, så undantaget sitter aldrig på samma plats.

## Ingen förlust

- Fel kort: ett vänligt "Titta igen!", korten skakar lite, inga poäng dras.
- Efter två fel lyser rätt kort med en grön streckad ring.
- Rätt svar: guldkant, andra kort dämpas, stjärna flyger upp, förklaringen sägs högt.
- Efter sex frågor: fest där varje förklaring kan höras igen.

## Filer

- `index.html`, `app.js` — allt i en canvas, ingen build, inga beroenden.
- `kotten.js` — figuren (KOTTEN.drawAtFeet) med fjällklippningen.
- `ljud/` — 12 färdiga röstfiler från Shipholms TTS (`nst`, fart 0.9) och `rosten.js`.
  `roster.txt` är meningarna; `lines.js` är mappningen mening → fil.
- `sma-ljud.js` — tyst pet när ett tryck inte låter något.
- `sw.js`, `manifest.webmanifest`, ikoner — app-skalet för hemskärmen och offline.

## Testkrok

```js
window.__vh.state()      // fas, runda, kort, ratt, fel, kortPos, errs
window.__vh.start()      // börja om
window.__vh.tap(i)       // tryck på kort i
window.__vh.tapRatt()    // rätt svar
window.__vh.runda(i)     // hoppa till fråga i
window.__vh.fest()       // till festen
```

## AI

Innehållet (frågorna och förklaringarna) är skrivet av modellen när spelet byggdes, och
ligger som data i `app.js`. Inget skickas till AI när barnet spelar, inget barns data lämnar
enheten och barnet kan inte få ett oväntat svar.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
