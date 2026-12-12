# Årstiderna med Kotten – väder och kläder

Årstiderna med Kotten – väder och kläder is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://arstiderna.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/arstiderna

> Klä barnet efter vädret, sortera bilder till rätt årstid, följ trädet genom året och gissa vad som händer sen i naturen. Allt läses upp.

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

## About this app

Klä barnet efter vädret, sortera bilder till rätt årstid, följ trädet genom året och gissa vad som händer sen i naturen. Allt läses upp.

![Årstiderna med Kotten – väder och kläder](https://www.skolappar.org/images/7a5e27359506d1b307274f700ebabca2.png)

**Spela:** https://arstiderna.skolappar.org · **På Skolappar:** [skolappar.org/app/arstiderna](https://www.skolappar.org/app/arstiderna) · öppen källkod (MIT)

## Om appen

Kotten tar med barnet ut i årstiderna och vädret. Det regnar, snöar eller är soligt, och barnet drar rätt kläder till barnet på bilden. I de andra lekarna drar barnet snögubben, tussilagon, blåbären eller löven till rätt årstid, väljer hur trädet ser ut härnäst genom året och gissar vad som händer sen: snön smälter till vatten, pölen fryser till is, fröet blir en blomma. Allt läses upp med inspelad röst och visas med bilder, så barnet behöver inte kunna läsa. Ingen tidtagning och inga poäng att förlora.

## Läroplanen

Årstiderna med Kotten är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

No centralt innehåll in förskolan, so `curriculum.json` is `[]`. The app supports these goals
(Lpfö 18, 2.2 Utveckling och lärande), in plain words:

- förståelse för naturens kretslopp och för hur människor, natur och samhälle påverkar varandra
  (the seasons in order, dressing for the weather)
- förmåga att urskilja, utforska, ställa frågor om och samtala om naturvetenskap
- kunskap om växter och djur samt enkla kemiska processer och fysikaliska fenomen (snow melts,
  water freezes, a seed grows, eggs hatch, a caterpillar becomes a butterfly)

## Om Skolappar

Årstiderna med Kotten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Årstiderna med Kotten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Activities (a round is 4–6 pictures, then Kotten cheers and asks "en gång till?")

1. **Klä barnet efter vädret** – rain, snow or sun behind a child; drag (or tap) the two things the
   child needs: regnjacka + gummistövlar, mössa + vantar, keps/sandaler/solglasögon.
2. **Vilken årstid?** – drag a picture to one of four seasons (the same tree in winter, spring,
   summer, autumn): snögubbe, pulka, tussilago, fågelbo med ägg, bad i sjön, blåbär, löv som faller,
   äpplen.
3. **Trädet genom året** – "here is the tree in winter, what comes next?": the child follows the tree
   once round the year.
4. **Vad händer sen?** – snögubbe i solen → vatten, vattenpöl när det blir kallt → is, frö + regn →
   blomma, ägg → fågelungar, larv → fjäril, mörka moln → regn.

A wrong try: the card wiggles, a ✗ shows, and Kotten says a hint. After two tries Kotten shows the
answer (a pulsing ring and a pointing hand) and the child puts it in place. No timer, nothing to lose.

## Files

- `tasks.js` – the content: the four activities, their banks and every spoken line
- `app.js` – the engine: rounds, drag and tap (pointer events, both everywhere), recorded speech,
  Kotten's moods, the reward, progress kept on the device (`localStorage`: sound and rounds played)
- `art.js` – pictures drawn in code: the child and its clothes, the weather, the tree in four
  seasons, weather symbols
- `bilder/kotten-*.svg` – Kotten, the official pictures from skolappar.org/kotten/
- `bilder/*.svg` – the other pictures (snögubbe, pulka, tussilago …), drawn for this app as SVG in
  the same flat picture-book style (Shipholm's `draw` did not answer while the app was built)
- `ljud/*.mp3` – 48 recorded lines, Shipholm `speak`, voice `omni` (texts in `ljud/lines.json`).
  OmniVoice is CC BY-NC; the attribution is in the "För vuxna" box and in short on the start screen.

Play data through Skolappar's snippet: `round_start`, `level` (activity 1–4), `hint` (a wrong try),
`round_done` (percent right on the first try), `sound_off`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
