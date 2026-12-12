# Old Cars Data MCP Server

Old Cars Data exposes collector-car auction history, live auctions, dealer classifieds, bid trails, and market statistics through a remote Model Context Protocol (MCP) server.

## Remote Server

```text
https://api.oldcarsdata.com/mcp
```

Transport: Streamable HTTP

## Authentication

Old Cars Data supports OAuth-based authentication for compatible MCP clients. Developer tools that do not support OAuth may use an Old Cars Data API key where the client allows custom authorization headers.

## Available Data

- Completed collector-car auction results
- Live auction listings
- Classified listings and asking prices
- Bid history
- Vehicle makes and models
- Pricing statistics and market trends

Coverage includes Bring a Trailer, Cars & Bids, Hagerty, PCAR Market, All Collector Cars, Gooding & Co, and RM Sotheby's.

## Documentation

- MCP setup guide: https://oldcarsdata.com/docs/mcp
- API documentation: https://oldcarsdata.com/docs
- Product website: https://oldcarsdata.com

## Registry

This repository contains the `server.json` manifest used to publish Old Cars Data to the official MCP Registry under:

```text
com.oldcarsdata/mcp
```

## Example questions

- Which Porsche 911s sold at auction? Group prices by currency and exclude unmet reserves.
- Compare current dealer asking prices with reported auction sales for a Ford Mustang. Show the two groups separately.

[Tools and setup](https://oldcarsdata.com/docs/mcp) · [Source coverage](https://oldcarsdata.com/docs/sources)
