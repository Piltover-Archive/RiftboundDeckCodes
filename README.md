<div align="center">
  <img src="https://cdn.piltoverarchive.com/PiltoverArchive.webp" alt="Piltover Archive" width="200"/>

  # RiftboundDeckCodes

  **By [Piltover Archive](https://piltoverarchive.com)**
</div>

The RiftboundDeckCodes library can be used to encode/decode Riftbound TCG decks to/from simple strings. Below is an example code for a Kai'Sa deck with sideboard.

```
CIAAAAAAAAAQCAAAA4AACAIAABMQAAILAAAAICIMDMOVOX3AM5UHIAIDAAACO6XYAEAQKAAABX3QDGACUABKIAQAAEBQAAAWDBOQCAQAABMHE
```

These strings can be used to share decks across Riftbound TCG applications and the PiltoverArchive companion app.

## Cards & Decks

Every Riftbound TCG card has a corresponding card code. Card codes are comprised of a three-character set identifier, a card number with an optional prefix (`R` for runes, `SP` for special cards), and an optional single-character variant suffix.

```
OGN-007a
│   │  └ variant - a
│   └ card number - 007
└ set - OGN
```

The card number may carry an optional prefix on its own axis (independent of the variant suffix):

```
VEN-SP1a
│   │ │└ variant - a
│   │ └ card number - 1
│   └ number prefix - SP (special)
└ set - VEN
```

The deck code library accepts a Riftbound deck as a list of `Card` objects. This is simply the card code and an associated integer for the number of occurrences of the card in the deck.

## Process

Decks are encoded via arranging VarInts (little endian — least-significant 7-bit group first, as in LEB128) into an array and then base32 encoding into a string.

All encodings begin with 4 bits for format and 4 bits for version.

| Format | Version | Date              | About                                                                     |
| ------ | ------- | ----------------- | ------------------------------------------------------------------------- |
| 1      | 1       | April 1, 2025     | Initial release. Supports main deck encoding.                             |
| 1      | 2       | November 20, 2025 | Adds sideboard support.                                                   |
| 1      | 3       | January 10, 2026  | Adds chosen champion support.                                             |
| 1      | 4       | March 4, 2026     | Adds rune-card support with a normal/rune flag before each card number.   |
| 1      | 5       | July 15, 2026     | Adds high copy-count support (a single card may exceed the v1–4 count ceilings of main 12 / sideboard 3, via a sparse count encoding), `SP` special-card number-prefix support (flag byte `0x02`), and a deck-level prefix bit so all-normal decks omit per-card flag bytes. |
| 1      | 6       | September 19, 2026 | Adds additional-legend support: a legends block appended after the chosen-champion trailer, carrying the legends a deck brings alongside its starting legend. |

The list of cards are then encoded according to the following scheme:

1. Cards are grouped together based on how many copies of the card are in the deck (e.g., cards with twelve copies, cards with three copies, cards with two copies, and cards with a single copy are grouped together).
2. Within those groups, lists of cards are created which share the same set AND variant.
3. The set/variant lists are ordered by set identifier, then by variant identifier (both ascending). The contents of the set/variant lists are ordered alphanumerically by card number, comparing digit runs numerically.
4. Variable length integer ([varints](https://en.wikipedia.org/wiki/Variable-length_quantity)) (little endian) bytes for each ordered group of cards are written into the byte array according to the following convention:
   - [how many lists of set/variant combination have twelve copies of a card]
     - [how many cards within this set/variant combination follow]
     - [set]
     - [variant]
       - [card number]
       - [card number]
       - ...
     - [how many cards in this next set/variant combination follow]
     - [set]
     - [variant]
       - [card number]
       - [card number]
       - ...
   - [repeat for the groups of eleven copies of a card]
   - [repeat down to groups of a single copy of a card]
5. For Version 2 decks, the sideboard is encoded using the same scheme after the main deck, but **only processes counts 3, 2, and 1** (since sideboards cannot contain runes which may have higher counts). This optimization reduces sideboard encoding size by ~12%.
6. For Version 4 decks, each card number is preceded by a flag byte: `0x00` for a normal card number or `0x01` for an `R`-prefixed rune number.
7. The resulting byte array is base32 encoded into a string.

#### Version 5: high copy counts (sparse encoding)

The v1–4 scheme walks _every_ count from a fixed maximum (12 main, 3 sideboard) down to 1, so a card cannot have more copies than that maximum. Some cards (e.g. **Spiderling**, whose rules text is _"Your deck can have any number of cards named Spiderling"_) may legally appear far more often. A deck is encoded as **Version 5** whenever any single card exceeds those ceilings (`> 12` copies in the main deck or `> 3` in the sideboard), or contains an `SP` special card; otherwise it still encodes as Version 3 or 4, byte-for-byte identical to earlier releases.

A Version 5 code begins with a single **deck-level prefix bit** (one byte) immediately after the format/version byte:

- `0` — the deck contains **no** `R` or `SP` cards, so card numbers are written **without** the per-card flag byte (a bare varint each). This is the common high-copy case (e.g. a Spiderling deck of ordinary cards) and avoids paying a flag byte on every card.
- `1` — the deck contains at least one `R`/`SP` card, so **every** card number is preceded by its flag byte (`0x00`/`0x01`/`0x02`), exactly as in Version 4.

Then, rather than walking a fixed count range, each Version 5 section writes only the copy-counts that actually occur, ordered most-copies first:

- [how many distinct copy-counts occur in this section]
  - [copy-count]
  - [how many set/variant lists have this copy-count]
    - [how many cards within this set/variant combination follow]
    - [set]
    - [variant]
      - [flag byte, only if the deck prefix bit is `1`] [card number]
      - [flag byte, only if the deck prefix bit is `1`] [card number]
      - ...
  - [repeat for the next copy-count, descending]

Set/variant grouping and ordering are unchanged. The chosen champion follows the same prefix-bit convention. Because Version 5 is a new version number, libraries built before it reject v5 codes (see the version guard) rather than misreading them, and all Version 1–4 codes continue to decode unchanged.

#### Version 6: additional legends

Some decks bring legends *in addition* to their starting legend — a Neeko deck chooses three. The format had no concept of a legend at all: the starting legend rides in the main-deck array as an ordinary single-copy card and is recovered on decode by looking up the card's type. A fourth legend-typed card in that same array makes *which one is the starting legend* unrecoverable.

**Version 6** appends a legends block after the chosen-champion trailer, exactly as Version 3 appended the champion:

- [how many additional legends follow]
  - [set] [variant] [flag byte, only if the deck prefix bit is `1`] [card number]
  - ... repeated, **in the order supplied**

Order is preserved — the block is a list, not a set — so a caller that stores an explicit display order gets it back. Each legend is written with the same card reference layout as the chosen champion, and obeys the same deck-level prefix bit, so a rune or `SP` legend sets that bit for the whole deck.

A deck is encoded as **Version 6 only when it actually has additional legends**, following the same trigger-predicate pattern as Version 4 (rune decks) and Version 5 (high copy counts / `SP` cards). A deck without them still encodes as Version 3, 4 or 5, byte-for-byte identical to earlier releases. Version 6 reuses the Version 5 body wholesale — the deck-level prefix bit and the sparse count encoding — so a v6 deck gets high copy counts for free.

The starting legend still rides in the main deck. Because the additional legends are now in their own block and never appear in the main-deck array, the two are distinguishable without inspecting card types, which is what makes the starting legend recoverable again.

Decoding a Version 1–5 code reports `additionalLegends` as `undefined` rather than an empty array, so a caller can tell "this deck has none" from "this code cannot carry them".

### Set Identifiers

Sets are mapped as follows:

| Integer Identifier | Set Code | Set Name        |
| ------------------ | -------- | --------------- |
| 0                  | OGN      | Origins         |
| 1                  | OGS      | Proving Grounds |
| 2                  | ARC      | Arcane Box Set  |
| 3                  | SFD      | Spiritforged    |
| 4                  | UNL      | Unleashed       |
| 5                  | VEN      | Vendetta        |
| 6                  | RAD      | Radiance        |
| 7                  | LGC      | Legacy          |

### Number Prefix Identifiers

The card number sits on its own axis (introduced in Version 4). A flag byte identifies its prefix; the digits are stored as a varint, and the prefix and its zero-padding width are reconstructed on decode. In **Version 4** the flag byte always precedes every card number. In **Version 5** it is present only when the deck-level prefix bit is `1` (i.e. the deck contains at least one `R`/`SP` card); all-normal v5 decks omit it entirely.

| Flag byte | Prefix | Meaning | Number width on decode |
| --------- | ------ | ------- | ---------------------- |
| `0x00`    | (none) | Normal  | 3 (`001`)              |
| `0x01`    | `R`    | Rune    | 2 (`R01`)              |
| `0x02`    | `SP`   | Special | unpadded (`SP1`)       |

> **Note:** The prefix is independent of the variant suffix, so `VEN-SP1a` (special number `1`, variant `a`) is valid. Prefixes are uppercase only (`R`, `SP`). Special numbers are variable-width, so `VEN-SP01` normalises to `VEN-SP1` on round-trip. The `SP` flag was added in Version 5; a deck containing any `SP` card encodes as Version 5.

### Variant Identifiers

Variants are mapped as follows:

| Version | Integer Identifier | Variant Code | Variant Name    |
| ------- | ------------------ | ------------ | --------------- |
| 1       | 0                  | (none)       | Base variant    |
| 1       | 1                  | a            | Alternate art A |
| 1       | 2                  | s or \*      | Signed          |
| 2       | 3                  | b            | Alternate art B |
| 6       | 4                  | c            | Alternate art C |

> **Note:** Both `s` and `*` are valid suffixes for signed cards (e.g., `OGN-007s` and `OGN-007*` are equivalent). When decoding, `s` is used by default. See [Decoding Options](#decoding-options) for customization.

> **Note:** New variant identifiers are appended without a format version change: `c` (`4`) is written by every code version, not only Version 6. The Version column records the newest format version at the time the identifier was added. Decoders on 1.5.0 and 1.6.0 reject a `c` card with `Unknown variant code: 4`; decoders older than 1.5.0 silently drop the suffix and return the base card (e.g. `OGN-012c` decodes as `OGN-012`).

> **Note:** Decoding an unrecognised variant identifier throws rather than falling back to the base variant, so a code written by a library with a newer variant fails loudly instead of silently returning a different card. The same applies to unknown set identifiers and unknown number-prefix flags.

## Installation

```bash
npm install @piltoverarchive/riftbound-deck-codes
```

Or using other package managers:

```bash
yarn add @piltoverarchive/riftbound-deck-codes
pnpm add @piltoverarchive/riftbound-deck-codes
```

## Usage

### Encoding a Deck

```typescript
import { getCodeFromDeck } from "@piltoverarchive/riftbound-deck-codes";
import type { Deck } from "@piltoverarchive/riftbound-deck-codes";

// Kai'Sa deck
const mainDeck: Deck = [
  { cardCode: "OGN-007", count: 7 },
  { cardCode: "OGN-089", count: 5 },
  { cardCode: "OGN-004", count: 3 },
  { cardCode: "OGN-009", count: 3 },
  { cardCode: "OGN-012", count: 3 },
  { cardCode: "OGN-027", count: 3 },
  { cardCode: "OGN-029", count: 3 },
  { cardCode: "OGN-087", count: 3 },
  { cardCode: "OGN-095", count: 3 },
  { cardCode: "OGN-096", count: 3 },
  { cardCode: "OGN-103", count: 3 },
  { cardCode: "OGN-104", count: 3 },
  { cardCode: "OGN-116", count: 3 },
  { cardCode: "OGN-039", count: 2 },
  { cardCode: "OGN-122", count: 2 },
  { cardCode: "OGN-248", count: 2 },
  { cardCode: "OGN-013", count: 1 },
  { cardCode: "OGN-247", count: 1 },
  { cardCode: "OGN-280", count: 1 },
  { cardCode: "OGN-288", count: 1 },
  { cardCode: "OGN-292", count: 1 },
];

const sideboard: Deck = [
  { cardCode: "OGN-022", count: 2 },
  { cardCode: "OGN-024", count: 2 },
  { cardCode: "OGN-093", count: 2 },
  { cardCode: "OGN-088", count: 1 },
  { cardCode: "OGN-114", count: 1 },
];

// Encode with sideboard and chosen champion
const deckCode = getCodeFromDeck(mainDeck, sideboard, "OGN-103");
console.log(deckCode);

// Encode without chosen champion
const deckCodeNoChampion = getCodeFromDeck(mainDeck, sideboard);
console.log(deckCodeNoChampion);

// Encode without sideboard (pass empty array for sideboard)
const deckCodeNoSideboard = getCodeFromDeck(mainDeck, [], "OGN-103");
console.log(deckCodeNoSideboard);

// Encode with additional legends (e.g. a Neeko deck) — this and only this
// promotes the code to Version 6. The starting legend stays in the main deck.
const deckCodeWithLegends = getCodeFromDeck(mainDeck, sideboard, "OGN-103", [
  "OGN-280",
  "OGN-288",
  "OGN-292",
]);
console.log(deckCodeWithLegends);
```

### Decoding a Deck

```typescript
import { getDeckFromCode } from "@piltoverarchive/riftbound-deck-codes";
import type { DeckWithSideboard } from "@piltoverarchive/riftbound-deck-codes";

const code =
  "CIAAAAAAAAAQCAAAA4AACAIAABMQAAILAAAAICIMDMOVOX3AM5UHIAIDAAACO6XYAEAQKAAABX3QDGACUABKIAQAAEBQAAAWDBOQCAQAABMHE";

const decoded: DeckWithSideboard = getDeckFromCode(code);

console.log("Main Deck:", decoded.mainDeck);
// 21 cards including 7x OGN-007 (runes), 5x OGN-089 (runes), and various 1-3 copy cards

console.log("Sideboard:", decoded.sideboard);
// 8 cards: 2x OGN-022, 2x OGN-024, 2x OGN-093, 1x OGN-088, 1x OGN-114

console.log("Chosen Champion:", decoded.chosenChampion);
// The chosen champion card code (e.g., "OGN-103") or undefined if not set

console.log("Additional Legends:", decoded.additionalLegends);
// The legends the deck brings alongside its starting legend, in the order they
// were encoded (e.g. ["OGN-280", "OGN-288", "OGN-292"]).
// `undefined` for Version 1-5 codes, which carry no legends block.
```

### Decoding Options

You can customize how signed cards are decoded by passing an options object:

```typescript
import { getDeckFromCode } from "@piltoverarchive/riftbound-deck-codes";
import type { DecodeOptions } from "@piltoverarchive/riftbound-deck-codes";

const code = "YOUR_DECK_CODE";

// Default: signed cards use 's' suffix (e.g., OGN-007s)
const defaultDecode = getDeckFromCode(code);

// Use '*' suffix for signed cards (e.g., OGN-007*)
const starDecode = getDeckFromCode(code, { signedSuffix: "*" });
```

### Important Notes

- **No Game Rule Validation**: This library only encodes/decodes deck data. It does not validate Riftbound game rules (card limits, sideboard size, etc.). Validation should be done in your application.
- **Card Counts**: In Versions 1–4, the main deck supports counts 1-12 and the sideboard 1-3. Version 5 lifts this ceiling for high-copy cards (e.g. Spiderling), supporting any number of copies of a single card. Counts must be positive integers; `getCodeFromDeck` throws on a zero, negative, or non-integer count.
- **Format Versions**: New non-rune deck codes encode as Version 3. Decks containing `R`-prefixed rune card numbers encode as Version 4. Decks where a single card exceeds the count ceilings (`> 12` main / `> 3` sideboard), or that contain an `SP`-prefixed special card, encode as Version 5. Decks carrying additional legends encode as Version 6.
- **Additional Legends**: These are the legends a deck brings *alongside* its starting legend, outside the main deck. The starting legend itself is unchanged — it stays in `mainDeck`. Passing an empty array is the same as passing nothing: the emitted version is untouched.
- **Backward Compatibility**: Can decode Version 1, 2, 3, 4, 5, and 6 codes. Version 1 and 2 codes return `chosenChampion: undefined`. Version 1–5 codes return `additionalLegends: undefined`.

## Implementations

The TypeScript implementation in this repository is the reference implementation. Community implementations in other languages are welcome!

### Current Version

| Name               | Language   | Version\* | Maintainer      |
| ------------------ | ---------- | --------- | --------------- |
| RiftboundDeckCodes | TypeScript | 6         | PiltoverArchive |

\*Version refers to the MAX_KNOWN_VERSION supported by the implementation.

## Links

- **PiltoverArchive**: [https://piltoverarchive.com](https://piltoverarchive.com) - Comprehensive Riftbound TCG companion app
- **Riftbound TCG**: [https://riftbound.leagueoflegends.com/](https://riftbound.leagueoflegends.com/) Official game information and rules

## Credits

This library is adapted from [Riot Games' LoRDeckCodes](https://github.com/RiotGames/LoRDeckCodes) for use with Riftbound TCG.

This project is not affiliated with or endorsed by Riot Games.

## License

Apache 2.0 (see [LICENSE](LICENSE) for details)
