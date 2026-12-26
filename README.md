# Decca Navigator Mk 12 emulator

A browser emulator of the Decca Navigator Mk 12 decometer bowl, working Decca chain 4C (North West Spanish) while a ship sails off the Costa da Morte, Galicia.

**Try it online:** https://deccanavigator.github.io/decca-mk12-emulator/ ([Castellano](https://deccanavigator.github.io/decca-mk12-emulator/#es) · [Galego](https://deccanavigator.github.io/decca-mk12-emulator/#gl))

The whole emulator is one file, `index.html`. Open it in any browser; it also works offline. It opens in English; the buttons at the top switch to Castellano or Galego, and adding `#es` or `#gl` to the address opens it in that language.

## What it does

- Draws the Mk 12 bowl: three decometers (red, green, purple), the L.I. sector and vernier, and the L.I. lamp.
- Works out the real Decca readings for the ship's position from the chain 4C station positions, calibrated against Spanish chart no. 125 A (Cabo Vilán–Touriñán).
- Push buttons LOCK, REF, TEST and HOLD, chain selector, V/MP switch, ZERO and RESET controls, PANEL and L.I. lamp dimmers.
- MP lane identification sequence: 5 flashes every 2.5 s, as in the Mk 12 manual.
- Chart of Galicia with the Decca lattice. Tap the chart to send the ship there, or follow the Camariñas–Muros route. Speed and time factor (×1, ×10, ×60) can be changed.
- Aids that the original set did not have are optional: start calibrated (on by default), show flash number and adjust decometers on lock (both off by default). With start calibrated off, the decometers, sector and vernier start with a random zero error, as on a set that has not been adjusted.

## Using it

1. Select chain 4C and set the switch to MP.
2. Hold LOCK for about 15 s, until the sector and vernier stop turning.
3. Press REF and zero the fractional pointers with the ZERO controls. Press REF again to release it.
4. After the first flash (master), zero the sector and one vernier arm. On flashes 2, 3 and 4 read red, green and purple.
5. Set each decometer's zone and lane with RESET.

The page has the full procedure.

## Sources

- Chain 4C data (master San Xoán de Río, red Noia, green Boal, purple Vitigudino; f = 14.138 kHz): Santiago Insua, [jproc.ca](https://jproc.ca).
- Coastline: © OpenStreetMap contributors, ODbL, simplified.
- Procedure: Decca Navigator Mk 12 operating manual.

## Licence

The code is under the MIT licence (see `LICENSE`). The coastline data stays under the ODbL of OpenStreetMap.

