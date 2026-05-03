One of the main tools for this CLI is exporting a deck. This allows you to take a deck (URL or local), and export it into another service.

> **⚠ WARNING**  
> Until a final 1.0 version is released, all APIs, CLIs are not final and should not be treated as final.

## Usage
```ps
./wstools export /path/to/file/or/url  `
                  [/path/to/destination/folder]  `
                  [--parser encoredecks|other_parser_alias]  `
                  [--exporter tabletopsim|other_exporter_alias] `
                  [--out /path/to/executable]  `
                  [--with flag,aliases,separated,with,commas]  `
                  [--noninteractive false|true]  `
                  [--nowarn false|true]
```

### Examples

#### Export to Tabletop Simulator
```ps
# Default export (TTS) with TCP upload via ShareX
./wstools export https://www.encoredecks.com/deck/CW5ThLgZ7 --with sendtcp

# With ShareX output for image upload
./wstools export your_encore_decks_deck_link_here --with sendtcp --out sharex
```

#### Export to Weiss Schwarz Card Game Simulator (BlakeWS)
```ps
./wstools export https://www.encoredecks.com/deck/CW5ThLgZ7 --exporter bws
./wstools export your_encore_decks_deck_link_here --exporter blake
```

#### Export to DeckLog
```ps
./wstools export https://www.encoredecks.com/deck/CW5ThLgZ7 --exporter decklog
```

#### Export to Local JSON (.ws-dek)
```ps
./wstools export https://www.encoredecks.com/deck/CW5ThLgZ7 --exporter local
```

#### Export to Proxy Document (A4 Landscape)
```ps
./wstools export https://www.encoredecks.com/deck/CW5ThLgZ7 --exporter doc
```

#### Export from DeckLog URL
```ps
./wstools export https://decklog-en.bushiroad.com/view/EQ53 --with sendtcp
```

#### Export Local Deck File
```ps
./wstools export ./my_cool_deck.json --with sendtcp
```

#### Export with Cockatrice Format
```ps
# Use Cockatrice parser, export to Cockatrice format
./wstools export deck.cod --parser cockatrice --exporter cockatrice
```

#### Pipe JSON Input (stdin)
```ps
# Using "pipe" as sentinel
echo '{"Name":"My Deck","Ratios":{"EIS/SX07-054":4}}' | ./wstools export pipe --exporter local

# Using "-" as sentinel (Unix convention)
echo '{"Name":"My Deck","Ratios":{"EIS/SX07-054":4}}' | ./wstools export - --exporter local
```

## Technical Specifications
This tool contains 3 particular moving parts. These moving parts are, for the most part, independent of each other. This design is purposefully done so that anyone can create their own modules which would improve the overall service. All modules are stitched together using an IoC container (Lamar), so including it as a publicly available class should be more than enough for it to be included.

### Types

#### 1. Deck Parser
**Interface:** `IDeckParser<WeissSchwarzDeck, WeissSchwarzCard>`

The function of this module is to interpret if the provided input file or URL can be parsed, and if so, turn it into a `WeissSchwarzDeck` object.

**Properties:**
- `Alias` - String array of aliases to reference this parser
- `Priority` - Integer priority for auto-selection (higher = more preferred)
- `IsCompatible(string input)` - Checks if this parser can handle the input
- `Parse(string input, CancellationToken)` - Parses input and returns a deck

> **ℹ️ Stdin Input (Pipe)**
> You can pipe JSON deck data directly to `wstools export` using special sentinel values as the source:
> - `"pipe"` (case-insensitive) - Unix-style sentinel for stdin
> - `"-"` (single dash) - Traditional Unix convention for stdin
>
> When either sentinel is used, the CLI reads the stdin content, writes it to a temporary `.json` file, and then proceeds with normal parser selection. The temp file is automatically cleaned up after parsing.
>
> ```ps
> # Both commands are equivalent
> echo '{"Name":"My Deck","Ratios":{"EIS/SX07-054":4}}' | ./wstools export pipe --exporter local
> echo '{"Name":"My Deck","Ratios":{"EIS/SX07-054":4}}' | ./wstools export - --exporter local
> ```

##### `EncoreDecksParser`
**Aliases:** `"encoredecks"`, `"ed"` | **Priority:** 1

Parses decks from EncoreDecks website URLs or local CSV files exported from the site.

**`IsCompatible` checks:**
- Local files ending in `.csv`
- URLs starting with `https://www.encoredecks.com/deck/` or `http://www.encoredecks.com/deck/`

##### `CockatriceDeckParser`
**Aliases:** `"cockatrice"`, `"cckt3s"` | **Priority:** 1

Parses Cockatrice deck files (`.cod` XML format).

**`IsCompatible` checks:**
- Local files with `.cod` extension

##### `LocalDeckJSONParser`
**Aliases:** `"local"`, `"json"` | **Priority:** 1

Parses local JSON deck files (`.json` or `.ws-dek` extension) in the `SimpleDeck` format.

**`IsCompatible` checks:**
- Local files with `.json` or `.ws-dek` extension

##### `DeckLogParser`
**Aliases:** `"decklog"` | **Priority:** 1

Parses decks from DeckLog (Bushiroad) URLs.

**`IsCompatible` checks:**
- URLs matching DeckLog deck URL patterns (e.g., `https://decklog.bushiroad.com/view/...`)

##### `DefaultDeckParser`
**Aliases:** (none) | **Priority:** `int.MinValue`

Fallback parser that always returns `true` for `IsCompatible`. Throws `NotImplementedException` when `Parse` is called—used to provide a clear error message when no other parser matches.

#### 2. Deck Post-Processor
**Interface:** `ICardPostProcessor<WeissSchwarzCard>`  
**Location:** `Montage.Card.API/Interfaces/Services/ICardPostProcessor.cs`

Processes individual cards after parsing but before export. Used for tasks like fetching additional metadata, deduplication, or enrichment.

**Properties:**
- `Alias` - String array of aliases
- `Priority` - Integer priority (lower numbers run first)
- `IsCompatible(WeissSchwarzCard)` - Checks if processor applies to this card
- `Process(IAsyncEnumerable<WeissSchwarzCard>, CancellationToken)` - Transforms the card stream

**Implementations:**

| Class | File | Alias | Priority |
|-------|------|-------|----------|
| `DeckLogPostProcessor` | `Montage.Weiss.Tools/Impls/PostProcessors/DeckLogPostProcessor.cs` | "decklog" | 1 |
| `DuplicateCardPostProcessor` | `Montage.Weiss.Tools/Impls/PostProcessors/DuplicateCardPostProcessor.cs` | "duplicate" | 2 |
| `YuyuteiPostProcessor` | `Montage.Weiss.Tools/Impls/PostProcessors/YuyuteiPostProcessor.cs` | - | - |
| `JKTCGPostProcessor` | `Montage.Weiss.Tools/Impls/PostProcessors/JKTCGPostProcessor.cs` | - | - |

#### 3. Deck Exporter
**Interface:** `IDeckExporter<WeissSchwarzDeck, WeissSchwarzCard>`  
**Location:** `Montage.Card.API/Interfaces/Services/IDeckExporter.cs`

Takes a `WeissSchwarzDeck` and converts it to the target output format.

**Properties:**
- `Alias` - String array of aliases to reference this exporter
- `Export(WeissSchwarzDeck, IExportInfo, CancellationToken)` - Performs the export

**Implementations:**

| Class | File | Alias | Purpose |
|-------|------|-------|---------|
| `TTSDeckExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/TTS/TTSDeckExporter.cs` | "tts", "tabletopsim" | Tabletop Simulator mod |
| `LocalDeckJSONExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/LocalDeckJSONExporter.cs` | "local", "json" | JSON file (.ws-dek) |
| `BlakeWSExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/BlakeWSExporter.cs` | "blake", "bws" | Weiss Schwarz by Blake format |
| `DeckLogExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/DeckLogExporter.cs` | "decklog", "dl" | DeckLog format |
| `CockatriceDeckExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/CockatriceDeckExporter.cs` | "cockatrice", "cckt3s" | Cockatrice (.cod) |
| `DeckProxyDocumentExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/DeckProxyDocumentExporter.cs` | "doc", "proxy-doc" | Proxy document (A4 Landscape) |
| `DeckTranslationDocumentExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/DeckTranslationDocumentExporter.cs` | "trans-doc" | Translation document |
| `LocalDeckImageExporter` | `Montage.Weiss.Tools/Impls/Exporters/Deck/LocalDeckImageExporter.cs` | "local_image", "image" | Deck image for SNS/social media |

### Export Pipeline Flow

The export process follows this pipeline:

1. **Parse** - `ExportVerb.Parse()` uses the selected or auto-detected parser to convert input → `WeissSchwarzDeck`
2. **Post-Process** - Deck passes through registered `ICardPostProcessor` implementations (ordered by Priority)
3. **Inspect** - `IExportedDeckInspector` implementations validate/transform (e.g., `SanityImageInspector`, `EnglishDeckInspector`, `CachedImageInspector`)
4. **Export** - Selected exporter converts `WeissSchwarzDeck` → output format