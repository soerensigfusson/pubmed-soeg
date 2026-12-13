# PubMed-søgning: geriatri, palliation og polyfarmaci

En lille webapp, der søger i PubMed med færdige emnesøgninger (tidlig palliation, geriatri og palliation, polyfarmaci og deprescribing, polyfarmaci i palliation, geriatri generelt) og viser et kort resumé af hver artikel.

- Data hentes direkte fra PubMed via NCBI E-utilities.
- Uden opsætning vises forfatternes egen konklusion fra abstractet.
- Med en Anthropic API-nøgle (indsættes i appen og gemmes kun i browseren) skriver Claude et dansk resumé med kliniske pointer.

Hele appen er én fil: `index.html`. Den kører på GitHub Pages.
