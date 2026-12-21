# How AI makes charts and dashboards

A source-linked field guide to ten popular open-source projects that turn natural-language requests or agent plans into charts, visualizations, and data dashboards.

**Published guide:** [Open the GitHub Pages site](https://sandeshbagmare.github.io/ai-chart-generation-guide/)

## The short answer

There is no single output format. Projects use four common patterns:

1. **Generate code.** The model writes Python or JavaScript that draws the chart. This is flexible, but generated code needs a restricted execution environment.
2. **Generate a chart specification.** The model returns structured fields such as mark, axes, encodings, aggregation, and formatting. A trusted renderer turns that spec into a chart.
3. **Generate SQL, then render results.** The model answers a question with SQL; application code queries the database and maps the result to a chart.
4. **Call typed chart tools.** The model chooses a chart tool and sends validated arguments. A fixed renderer owns the drawing behavior.

Full HTML generation is uncommon for chart systems. HTML is usually the page shell; chart content is code, a chart specification, SQL plus a renderer, or a tool request.

## What is covered

The site compares ten repositories, with direct links to their source, usage examples, and implementation details. Star counts are a dated snapshot from **December 21, 2026** and change over time. They indicate project visibility, not quality or chart accuracy.

| Repository | Stars snapshot | Main pattern |
|---|---:|---|
| [PandasAI](https://github.com/Sinaptik-AI/pandas-ai) | 24.0k | Generated Python analysis; chart results returned as `ChartResponse` |
| [Vanna](https://github.com/vanna-ai/vanna) | 23.8k | Vanna 2.0 tool-generated Plotly components; legacy API generated code |
| [DB-GPT](https://github.com/eosphoros-ai/DB-GPT) | 20.4k | Data-agent workflows, ECharts options, and saved dashboard schemas |
| [WrenAI](https://github.com/Canner/WrenAI) | 18.6k | OSS GenBI apps over MDL; separate Commercial chart API |
| [Data Formulator](https://github.com/microsoft/data-formulator) | 17.8k | Agent transform code and structured chart request |
| [Evidence](https://github.com/evidence-dev/evidence) | 7.2k | SQL and chart components; AI authoring is Studio-only |
| [Flint](https://github.com/microsoft/flint-chart) | 4.7k | Semantic chart specs compiled by renderers |
| [AntV MCP Server Chart](https://github.com/antvis/mcp-server-chart) | 4.4k | Typed MCP chart-generation tool calls |
| [LIDA](https://github.com/microsoft/lida) | 3.3k | Generated, executed, edited, and evaluated chart code |
| [Lumen](https://github.com/holoviz/lumen) | 380 | SQL and chart specs; YAML dashboard specs rendered by Lumen |

Counts are rounded and should be checked against GitHub before reuse. The guide is a curated shortlist of popular and implementation-relevant chart and dashboard projects, not a claim that these are the ten largest repositories on GitHub. Some entries are renderers or dashboard frameworks rather than standalone AI products; the page labels those boundaries.

## Build the guide locally

This is a static GitHub Pages site. Open `index.html` directly or serve this directory with any static file server. There is no build step and no runtime API dependency.

## Source and research method

Each project entry links to its repository and primary implementation documentation or source files. The comparison classifies what the model or agent emits, what the application executes, and what component renders the chart. Where a repository is mainly a database/chat product rather than a chart-generation library, that scope is called out in the page.

Research snapshot: December 21, 2026. Recheck linked repositories for current APIs, star counts, and license terms before adopting code.

## License

The guide text and page code in this repository are MIT licensed. Referenced projects retain their own licenses; links do not grant permission to copy their code.
