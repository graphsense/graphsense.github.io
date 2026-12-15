---
layout: page
title: News & Releases
nav_title: News
description: Latest GraphSense releases, updates, and announcements. Stay informed about new features, supported cryptocurrencies, and platform improvements.
---

<h2 id="release-26-12">
  Release GraphSense 26.12
  <small class="text-muted">(<time datetime="2026-12-15">2026-12-15</time>)</small>
</h2>

This release keeps large graphs readable: Pathfinder can now filter the graph by value, time and asset, focus on the trail of one or more addresses, and show an overview map of the whole graph. It also brings a side panel for multi-selections, more swap detection on Ethereum, and expanding that stops at CoinJoins and services.

* Graph filters: hide tiny transfers, pick a time range on an activity strip of transfers per day, or show only some assets; filtered transfers are hidden or greyed out, starting points always stay
* Focus mode (F): keeps only the sources and destinations of the selection, or the paths between two nodes, with an optional "keep time order" check
* Overview map of the whole graph when part of it is off screen
* Multi-selection panel with the value moved into, out of and within the selection, and a toolbar to align, annotate, open in a new tab or remove the selection
* Search in Pathfinder highlights matching nodes already on the graph; Shift+click adds to the selection
* Bridge routes: transfers through routers are drawn from the sender to the bridge
* More Ethereum swaps recognised: PancakeSwap v3, 0x, 1inch limit orders and UniswapX; swaps sent by a relayer are shown for the user, and a swap split over several pools appears as one
* Expanding stops at CoinJoin transactions and at addresses tagged as services that pool funds, with an explanation
* The best label of an address prefers attribution tags over mentions
* MCP tool results carry a readable UTC date next to every timestamp
* Plenty of fixes and minor improvements


<h2 id="release-26-11">
  Release GraphSense 26.11
  <small class="text-muted">(<time datetime="2026-11-25">2026-11-25</time>)</small>
</h2>

This release follows funds through six more bridge protocols, adds actor profiles to the dashboard, and brings a light and dark mode that follows your system.

* Bridges: Ethereum transactions through Across, deBridge, LayerZero (including Stargate and USDT0), Wormhole, Relay and Circle's CCTP are reported as bridges, with their protocol and transfer id; the dashboard names the protocol and links its explorer
* Bridges are laid out left to right in the order the money moves, and bridges with tokens outside the token list are still drawn
* Actor profiles: logo, legal name, websites, categories, jurisdictions and social links, plus a list of the actor's tags; actors can be found from the search boxes
* The search ranks actors by how well they match: exact name first, then name start, then alias
* Light and dark mode, following the system setting
* Tag tooltips rank labels, actor labels first, one per line
* Hovering an address highlights the same address on other chains in the graph
* Faster label search and best cluster tags; tag lists by actor or label are paged
* Plenty of fixes and minor improvements


<h2 id="release-26-10">
  Release GraphSense 26.10
  <small class="text-muted">(<time datetime="2026-10-29">2026-10-29</time>)</small>
</h2>

This release adds a daemon mode that replaces the old batch insert and update commands, for an easier setup and data that stays closer to the chain tip.

* Daemon mode (`graphsense-cli sync run`): one continuously running process per network, with scheduled tasks such as the weekly cross-chain public key update
* Delta Lake compaction no longer deletes files a running Spark job still reads
* New read-only `quality` commands find tagstore problems such as actor clashes and garbled text; tied cluster tags are picked deterministically
* REST API: the sunset `/entities` routes are gone (use `/clusters`); the neighbor search answers 400 for unsupported search keys, and the capabilities endpoint lists optional services
* Bech32 addresses written in upper case, as QR codes show them, are found and treated as the same address
* Security fix: a failing `graphsense-cli` command no longer prints local variables, which could include passwords and API keys
* Plenty of fixes and minor improvements


<h2 id="release-26-09">
  Release GraphSense 26.09
  <small class="text-muted">(<time datetime="2026-09-30">2026-09-30</time>)</small>
</h2>

This release adds support for lite networks, which are served by an external GraphSense-compatible backend with a reduced feature set, and with them eight new EVM chains in the dashboard. It also brings CoW Protocol swap detection, keyboard shortcuts, and better resilience when an external backend is unavailable.

* Eight new EVM networks: BNB Smart Chain, Arbitrum, Base, Optimism, Polygon, Avalanche, Gnosis, and Robinhood Chain (<a href="https://www.iknaio.com/insights/pathfinder-lite/" target="_blank" rel="noopener">read more</a>)
* Lite networks are marked with a "Lite" badge; the dashboard asks the new `/capabilities` endpoint which features each network supports and hides the missing ones
* External backends in the REST API: networks without a local Cassandra keyspace can be proxied to a GraphSense-compatible backend, with optional per-currency access roles
* CoW Protocol swaps reported in transaction conversions
* Swaps and bridges show per-leg assets and fiat values
* Keyboard shortcuts: Ctrl/Cmd+K focuses the search, Ctrl/Cmd+D duplicates the graph into a new tab, and holding Ctrl/Cmd shows a shortcut overlay
* Movable dialogs and a more compact status bar
* Mistyped BTC, LTC, BCH, ZEC, and TRX addresses are rejected with a checksum error instead of looking like unused addresses
* New `graphsense-cli monitoring check-consistency` command checks raw, Delta Lake, and transformed data against each other
* Plenty of fixes and minor improvements


<h2 id="release-26-08">
  Release GraphSense 26.08
  <small class="text-muted">(<time datetime="2026-09-02">2026-09-02</time>)</small>
</h2>

This release retires Pathfinder 1.0, the legacy cluster-centric graph tool, and introduces a new clustering engine for UTXO chains, alongside reliability and data-correctness work in the backend.

* Pathfinder 1.0 retired; investigations trace address by address in Pathfinder 2, so every step can be verified and reproduced (<a href="https://www.iknaio.com/insights/address-clustering-issues/" target="_blank" rel="noopener">read more</a>)
* New clustering engine for UTXO chains: a whole chain clusters in a single run and stays current with every data update; also available as the open-source <a href="https://pypi.org/project/graphsense-clustering/" target="_blank" rel="noopener">graphsense-clustering</a> package on PyPI (<a href="https://www.iknaio.com/insights/multi-input-clustering-bitcoin-on-a-laptop/" target="_blank" rel="noopener">read more</a>)
* Zcash data updates restored after the Ironwood network upgrade of 28 July 2026
* Open a saved graph by dropping it onto the start page
* Search terms copied from PDFs now match, including ligatures such as "ff" that PDFs render as a single character
* Signed-in username shown on the settings page
* Bulk requests, page size, and graph depth are now bounded (10,000 items per bulk list, 8 MB request body, 5,000 items per page, depth 7); the command-line and Python clients split longer lists automatically
* More reliable data updates and fewer intermittent API errors
* Plenty of fixes and minor improvements


<h2 id="release-26-07">
  Release GraphSense 26.07
  <small class="text-muted">(<time datetime="2026-07-13">2026-07-13</time>)</small>
</h2>

This release introduces CaseConnect 3.0, a rebuilt interface for spotting connections between cryptoasset investigations, along with Romanian language support and an improved relationship graph in the dashboard.

* CaseConnect 3.0: connected cases in a sortable table with connection types, bulk address import, and background connection computation (<a href="https://www.iknaio.com/insights/iknaio-caseconnect-3/" target="_blank" rel="noopener">read more</a>)
* Romanian language support in the dashboard
* Improved relationship graph with clearer layout, movable edges, and better handling of large graphs
* Highlighted selected nodes and edges for faster orientation
* Exchange rates now stay up to date, including over weekends
* Taproot addresses validate correctly when adding tags
* More robust data updates protect against inconsistencies after interrupted updates
* Plenty of fixes and minor improvements


<h2 id="release-26-06">
  Release GraphSense 26.06
  <small class="text-muted">(<time datetime="2026-06-01">2026-06-01</time>)</small>
</h2>

This release adds two new ways to work with GraphSense outside the dashboard: an MCP interface that lets AI assistants query GraphSense in natural language, and a new `graphsense` command-line client for bulk requests and automation.

* MCP interface built into the GraphSense API for AI assistants (e.g., Mistral Le Chat) (<a href="https://www.iknaio.com/insights/graphsense-mcp-le-chat/" target="_blank" rel="noopener">read more</a>)
* New `graphsense` command-line client for automating forensics workflows (<a href="https://www.iknaio.com/insights/graphsense-commandline/" target="_blank" rel="noopener">read more</a>)
* On-graph search for addresses, clusters, and transactions with keyboard navigation and smart edge dimming
* Recent searches saved and grouped by currency
* Faster rendering and better responsiveness for large graphs
* New hotkeys for undo, redo, save, and export


<h2 id="release-26-05">
  Release GraphSense 26.05
  <small class="text-muted">(<time datetime="2026-05-09">2026-05-09</time>)</small>
</h2>

This release improves transaction inspection in the dashboard with inline input/output expansion, a new transaction filter component, and clearer input/output terminology, along with cross-chain visibility enhancements and the deprecation of `/entities/` endpoints.

* Expand a transaction directly from the inputs/outputs table 
* 10 last recent changes are now saved and displayed
* New transaction filter component with tx-based quickfilters.
* Renamed "Sending/receiving addresses" to "Inputs/Outputs"
* Deprecated `/entities/` endpoints in favor of `/clusters/` 
* Cross-chain list shows a "more info" button that opens the public key table; collapsed cross-chain entries show three dots with a tooltip (<a href="https://www.iknaio.com/insights/cross-chain-kexy-reuse/" target="_blank" rel="noopener">read more</a>)
* Plenty of fixes and minor improvements


<h2 id="release-26-04">
  Release GraphSense 26.04
  <small class="text-muted">(<time datetime="2026-04-10">2026-04-10</time>)</small>
</h2>

This release introduces coinjoin and change address detection heuristics for UTXO transactions, along with mixing transaction visualization in the dashboard.

* Coinjoin detection heuristics for UTXO transactions (<a href="https://www.iknaio.com/insights/coinjoin-detection/" target="_blank" rel="noopener">read more</a>)
* Change address detection heuristics with configurable options (<a href="https://www.iknaio.com/insights/change-detection/" target="_blank" rel="noopener">read more</a>)
* Mixing transaction detection and visualization in the dashboard (<a href="https://www.iknaio.com/insights/coinjoin-detection/" target="_blank" rel="noopener">read more</a>)
* Indirect tags support (tags inherited through cluster membership)
* Cross-chain address indicator on address nodes (<a href="https://www.iknaio.com/insights/cross-chain-kexy-reuse/" target="_blank" rel="noopener">read more</a>)
* Privacy analysis link for BTC transactions (<a href="https://www.iknaio.com/insights/address-types/" target="_blank" rel="noopener">read more</a>)
* Infinite scrolling tags table


<h2 id="release-26-03">
  Release GraphSense 26.03
  <small class="text-muted">(<time datetime="2026-03-12">2026-03-12</time>)</small>
</h2>

This release adds a new FastAPI-based REST API module and improves export workflows and cluster visualization in the dashboard.

* New FastAPI-based REST API module in graphsense-lib
* Unified export options dialog in the dashboard
* Highlight cluster sibling addresses on hover
* Supported token currencies loaded on startup
* Added Python 3.12 and 3.13 support, dropped Python 3.9


<h2 id="release-26-01">
  Release GraphSense 26.01
  <small class="text-muted">(<time datetime="2026-01-30">2026-01-30</time>)</small>
</h2>

This release brings a major dashboard UX overhaul with graph export capabilities, multi-node annotation, and Spanish language support.

* Export graph as PDF and PNG with web worker offloading for better performance
* Download graph transactions as CSV with fees
* Display both fiat and crypto values on graph
* Annotate multiple nodes at once
* Spanish translation added
* Improved collision detection and node spacing
* Better UTXO edge label readability


<h2 id="release-25-11">
  Release GraphSense 25.11
  <small class="text-muted">(<time datetime="2025-11-06">2025-11-06</time>)</small>
</h2>

This release introduces cross-chain tag derivation and improved search capabilities for flexible address lookups.

* Tags are now derived across chains when addresses share the same public key (<a href="https://www.iknaio.com/insights/cross-chain-kexy-reuse/" target="_blank" rel="noopener">read more</a>)
* Enhanced search with support for short address prefixes/postfixes (e.g., 0x33d0...8f65)
* New tag concepts: funder, deployer, white_list, black_list, gov_white_list
* Added schema migration support for Cassandra
* Improved tag summary with transformation support before digest computation


<h2 id="release-25-09">
  Release GraphSense 25.09
  <small class="text-muted">(<time datetime="2025-09-04">2025-09-04</time>)</small>
</h2>

This release adds a unified services layer and integrates tagpack-tool functionality directly into graphsense-lib.

* Added services layer moved from gs-rest for better code organization
* Integrated tagpack-tool and gs-tagstore-cli functionality
* Improved swap and bridge decoding support (<a href="https://www.iknaio.com/insights/tracing-dexs-bridges-cross-chain-clusters/" target="_blank" rel="noopener">read more</a>)
* THORChain bridge transaction handling


<h2 id="release-24-08">
  Release GraphSense 24.08
  <small class="text-muted">(<time datetime="2024-08-20">2024-08-20</time>)</small>
</h2>

This release modernizes the data pipeline with Delta Lake integration for more efficient raw data handling.

* Raw data export now uses Delta Lake instead of CSV for better performance
* Streamlined delta lake CLI commands for ingest and optimization
* Removed disk-cache dependency for cleaner architecture
* Direct Delta Lake access for Tron and Ethereum delta updates


<h2 id="release-24-01">
  Release GraphSense 24.01
  <small class="text-muted">(<time datetime="2024-01-22">2024-01-22</time>)</small>
</h2>

This release adds full support for the Tron network, including TRX and major tokens like USDT, USDC, and WTRX.

* Added Tron (TRX) blockchain support (<a href="https://www.iknaio.com/insights/iknaio-graphsense-v24-01-tron-network-update/" target="_blank" rel="noopener">read more</a>)
* Integrated USDT, USDC, and WTRX token tracking on Tron
* Extended multi-chain analytics capabilities


<h2 id="release-23-09">
  Release GraphSense 23.09
  <small class="text-muted">(<time datetime="2023-09-20">2023-09-20</time>)</small>
</h2>

This release focuses on usability improvements and simplified deployment procedures for easier setup and contribution.

* Resolved multiple usability issues reported by users
* Simplified development and deployment setup
* Improved system stability and resilience
* Enhanced documentation for contributors


<h2 id="release-23-06">
  Release GraphSense 23.06
  <small class="text-muted">(<time datetime="2023-06-30">2023-06-30</time>)</small>
</h2>

This release introduces the refreshed "Pathfinder" user interface along with additional attribution tags and backend stability improvements.

* Launched new "Pathfinder" dashboard interface
* Added new attribution tags
* Improved backend stability
* New add-ons for case deconfliction and automated tracing (for institutional users) (<a href="https://www.iknaio.com/insights/improving-cryptoasset-investigations-by-connecting-cases/" target="_blank" rel="noopener">read more</a>)


<h2 id="release-23-01">
  Release GraphSense 23.01
  <small class="text-muted">(<time datetime="2023-02-14">2023-02-14</time>)</small>
</h2>

This release adds support for major stablecoins on Ethereum and introduces smart contract visibility in the dashboard.

* Added USDT, USDC, and WETH token support on Ethereum
* Token flows now annotated alongside Ether flows in the UI
* Smart contracts marked with a cog symbol for easy identification
* Check out the [walk-through video](https://youtu.be/UukSvbAUIh4) for key changes


<h2 id="release-22-10">
  Release GraphSense 22.10
  <small class="text-muted">(<time datetime="2022-10-22">2022-10-22</time>)</small>
</h2>

This release introduces periodic blockchain synchronization and improves dashboard usability with new interaction features.

* Cryptoasset addresses now synchronized periodically with blockchains
* Updated Ethereum client for post-merge proof-of-stake compatibility
* Address-level tracing made more intuitive
* Node removal via DEL button
* Duplicate node shadows can be toggled on/off


<h2 id="release-1-0-0">
  Release GraphSense 1.0.0
  <small class="text-muted">(<time datetime="2022-07-15">2022-07-15</time>)</small>
</h2>

The first production release of GraphSense, featuring a completely rewritten dashboard and Ethereum integration.

* Complete dashboard rewrite enabling third-party add-ons
* Integration of Ethereum account-to-account transactions


<h2 id="release-0-5-2">
  Release GraphSense 0.5.2
  <small class="text-muted">(<time datetime="2022-03-30">2022-03-30</time>)</small>
</h2>

This release redesigns tagpack handling with a new TagStore architecture for faster and more flexible tag management.

* Tags now maintained in dedicated PostgreSQL datastore (replacing Cassandra)
* Multiple TagStores supported by the Dashboard
* Private TagPacks with restricted access now possible
* Faster TagPack availability (decoupled from transformations)


<h2 id="release-0-5-1">
  Release GraphSense 0.5.1
  <small class="text-muted">(<time datetime="2021-11-30">2021-11-30</time>)</small>
</h2>

This release brings performance enhancements, improved attribution tags, and compatibility with the Bitcoin Taproot upgrade.

* Dashboard: transaction inspection between entities, visible request limits, faster path search
* REST API: performance improvements, unified "bulk" interface for mass data retrieval (CSV + JSON)
* Transformation: faster statistics and graph computation, upgraded to Spark 3.1.2 and Cassandra 4
* Tags: confidence scores added, Wasabi and Samourai transactions integrated and tagged


<h2 id="release-0-5">
  Release GraphSense 0.5
  <small class="text-muted">(<time datetime="2021-06-01">2021-06-01</time>)</small>
</h2>

A major release adding Ethereum transaction analysis as the first step towards integrating account-model ledgers.

* Ethereum transaction analysis support
* Dashboard: colored transaction path marking, faster path search, local in-browser tag store
* REST API: faster batch requests, example Jupyter notebooks for investigations
* Tags: quality improvements, entity- and address-level tag distinctions


<h2 id="release-0-4-5">
  Release GraphSense 0.4.5
  <small class="text-muted">(<time datetime="2020-11-19">2020-11-19</time>)</small>
</h2>

This release introduces a complete REST API rewrite following the OpenAPI specification and a new Python client.

* REST API rewritten to follow [OpenAPI specification](https://www.openapis.org/)
* [Python API Client](https://github.com/graphsense/graphsense-python) for advanced analytics
* Central [graphsense-setup](https://github.com/graphsense/graphsense-setup) repository for Docker Compose installation
* New API key-based access model (request via <a href="&#109;&#97;&#105;&#108;&#116;&#111;&#58;&#99;&#111;&#110;&#116;&#97;&#99;&#116;&#64;&#103;&#114;&#97;&#112;&#104;&#115;&#101;&#110;&#115;&#101;&#46;&#111;&#114;&#103;">contact&#64;graphsense&#46;org</a>)


<h2 id="release-0-4-4">
  Release GraphSense 0.4.4
  <small class="text-muted">(<time datetime="2020-06-16">2020-06-16</time>)</small>
</h2>

This release adds Tag Coherence scoring and improved entity visualization features.

* Tag Coherence score for heuristic clustering reliability
* Automated entity connection on the Dashboard
* Audit trails exportable as PDF reports


<h2 id="release-0-4-3">
  Release GraphSense 0.4.3
  <small class="text-muted">(<time datetime="2020-05-11">2020-05-11</time>)</small>
</h2>

This release brings address annotation, TagPack management, and infrastructure improvements.

**Dashboard:**
* Address annotation with TagPack import/export
* Local investigation logging for court-proof evidence
* Transaction details in entity graph relations
* Cross-ledger address/entity statistics
* Fine-grained path search conditions (e.g., totalReceived)

**TagPacks:**
* [INTERPOL Dark Web and Virtual Assets](https://interpol-innovation-centre.github.io/DW-VA-Taxonomy/) taxonomy concepts
* Dedicated [TagPack Management Tool](https://github.com/graphsense/graphsense-tagpack-tool)

**Infrastructure:**
* Docker Compose build and deployment
* Upgraded to Scala 2.12, Spark 2.4.5
* Clustering library reintegrated into transformation
