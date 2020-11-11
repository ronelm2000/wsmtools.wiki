One of the main tools for this CLI is exporting a deck. This allows you to take a deck (URL or local), and export it into another service.

> **⚠ WARNING**  
> This page is currently still in construction.  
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

## Technical Specifications
This tool contains 3 particular moving parts. These moving parts are, for the most part, independent of each other. This design is purposefully done so that anyone can create their own modules which would improve the overall service.  All modules are stitched together using an IoC container, so including it as a publicly available class should be more than enough for it to be included 

### Types
1. Deck Parser
   - The function of this module is to interpret if the provided input file or URL can be parsed, and if so, turn it into a `WeissSchwarzDeck` object.
2. Deck Post-Processor
3. Deck Exporter

### Modules
> Currently in construction! Sorry...