# Directory publication

SearchMaster compares a company with its competitors across ChatGPT, Claude, Gemini, Grok and Perplexity. It also finds competitor domains and ranked keywords, and drafts an llms.txt file.

Use the Streamable HTTP endpoint in [server.json](server.json). The current connection uses a limited anonymous trial. Use [searchmaster.app](https://searchmaster.app/) as the product site and [the SearchMaster privacy policy](https://searchmaster.app/privacy) in listing forms.

## How to release

| Directory | Release route |
| --- | --- |
| Official MCP Registry | Verify the production endpoint and the released version in `server.json`. Either run **Publish SearchMaster to the MCP Registry** from `main` in [GitHub Actions](https://github.com/alexsofronas/searchmaster-mcp/actions/workflows/publish-mcp.yml) or merge a dedicated release approval PR as described below. SearchMaster 1.2.0 is [active in the Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.alexsofronas%2Fsearchmaster&version=latest). See the [publication receipt](https://github.com/alexsofronas/searchmaster-mcp/actions/runs/45455314975). See [the Registry’s OIDC guide](https://modelcontextprotocol.io/registry/github-actions). |
| LightNow | [SearchMaster 1.2.0](https://lightnow.ai/servers/io.github.alexsofronas/searchmaster) is listed as an import from the Official MCP Registry. |
| Glama | [SearchMaster is published on Glama](https://glama.ai/mcp/connectors/io.github.alexsofronas/searchmaster) and its [connector badge](https://glama.ai/mcp/connectors/io.github.alexsofronas/searchmaster/badges/score.svg) reports a responding endpoint with four tools. Glama imported the connector from the Official MCP Registry. |
| mcptry | The [public SearchMaster listing](https://mcptry.com/servers/io.github.alexsofronas/searchmaster) is marked as claimed by its maintainer. Its anonymous status check passed and it lists four discovered tools. |
| FindMCP | [SearchMaster is listed on FindMCP](https://findmcp.dev/servers/io-github-alexsofronas-searchmaster), which identifies the Official MCP Registry as its source. |
| Serverdex | [SearchMaster is listed on Serverdex](https://serverdex.io/server/io-github-alexsofronas-searchmaster), which provides installation instructions for the hosted MCP endpoint. |
| Bots Street | [SearchMaster is listed on Bots Street](https://bots.st/b/searchmaster/), which links to the public MCP repository. |
| MCP Repository | [SearchMaster is listed on MCP Repository](https://mcprepository.com/alexsofronas/searchmaster-mcp), which displays the public repository’s setup instructions. |
| MCP Field | [SearchMaster listing](https://mcpfield.com/en/servers/alexsofronas-searchmaster). Lists the four tools and provides setup instructions for the hosted endpoint. |
| mcpcentral.io | [SearchMaster listing](https://mcpcentral.io/servers/io.github.alexsofronas/searchmaster). Displays the Registry record for version 1.2.0 and its hosted endpoint. |
| Electra Index | [SearchMaster listing](https://electraindex.com/mcp/searchmaster). Lists four tools, connection instructions and endpoint checks. |
| FastDrop | [SearchMaster is listed on FastDrop](https://fastdrop.dev/p/searchmaster). FastDrop imported version 1.2.0 from the Official MCP Registry and lists four tools and the hosted endpoint. |
| Awesome MCP Tools | The [SearchMaster profile](https://awesome-mcp.tools/server/alexsofronas-searchmaster-mcp) is listed under Marketing. It describes the hosted server and anonymous trial and links to the public repository. |
| AptLynx | [SearchMaster profile](https://aptlynx.net/servers/io.github.alexsofronas/searchmaster). Install links for Cursor and VS Code alongside the source repository. Both install links use SearchMaster's hosted endpoint. |
| MCPpedia | [SearchMaster profile](https://mcppedia.com/servers/alexsofronas-searchmaster-mcp). Client configuration examples for connecting to SearchMaster. The profile links to the public repository. The hosted server exposes four tools. |
| Stork.AI | The [SearchMaster listing](https://www.stork.ai/mcp/io-github-alexsofronas-searchmaster) provides the hosted endpoint and client setup instructions. Its December 2 anonymous check found version 1.2.0 and four tools. |
| KitScout | The [SearchMaster profile](https://kitscout.dev/t/view?c=biz-strategy&id=mcp:io.github.alexsofronas/searchmaster) lists the hosted endpoint and four tools. KitScout reports that its December 4 automated check received a response from `check_ai_visibility`. |
| MCPBeat | The [SearchMaster listing](https://mcpbeat.com/mcp-servers/alexsofronas/searchmaster/) links to the publisher repository, lists the four tools and provides client configuration for the hosted server. |
| ProtocolProbe | [SearchMaster setup](https://protocolprobe.com/mcp/servers/io.github.alexsofronas/searchmaster#setup) includes Cursor, VS Code and Claude Code configuration. ProtocolProbe’s November 25 read-only session discovered four tools without calling them. |
| ANG skills | [SearchMaster on ANG skills](https://angskills.com/k/searchmaster) links to the publisher repository and generates setup commands for 36 clients from the 1.2.0 registry entry. ANG skills marks those commands as untested. |
| Launch MCP | The [December 4 receipt](https://launchmcp.co/submit/status/eb0c94b6-fc91-4138-b6be-3d32b5fea249) records the free community submission as pending. |
| AI Anytime Awesome MCP Servers | [Submission #917](https://github.com/AIAnytime/Awesome-MCP-Servers/issues/917) was opened December 5, 2026. Maintainer review is pending. |
| AgenticSkills | The [free MCP server form](https://agenticskills.io/submit?type=mcp) confirmed receipt on December 3, 2026. The submission is in the weekly review queue. |
| Docker MCP Catalog | [Submission](https://github.com/docker/mcp-registry/pull/8136). Pull request #8136 proposes the hosted server. Its [automated review](https://github.com/docker/mcp-registry/pull/8136#issuecomment-7382806600) found no issues. Docker’s workflows still require maintainer approval to run. |
| MCP Pub | [Submission](https://mcp.pub/submit/). MCP Pub confirmed on December 3 that the public repository was queued for editorial review. |
| Gemini CLI extension gallery | SearchMaster 1.2.0 is [published in the official Gemini CLI gallery](https://geminicli.com/extensions/?name=alexsofronassearchmaster-mcp). The [gallery index](https://geminicli.com/extensions.json) identifies `@alexsofronas/searchmaster` as an MCP extension from this repository. The gallery provides `gemini extensions install https://github.com/alexsofronas/searchmaster-mcp`. |
| Claude | Use the [Claude directory submission form](https://claude.ai/directory/manage/new) on a paid plan, choose a single MCP connector and enter the production endpoint. Track review in the portal and confirm the public listing when live. See [Anthropic’s submission overview](https://claude.com/resources/articles/build-plugins-for-claude). |
| ChatGPT and Codex | [SearchMaster 1.2.0 is published in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0600b7e3f48191859f31ceb0b7ec6f). OpenAI received the **With MCP** submission on November 27, 2026. The public listing was verified on December 16 and offers a **Connect** button. The verified [anonymous relay](https://searchmaster-mcp.lovable.app/mcp) exposes four tools. The [74-second reviewer walkthrough](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/b22295ef64eb5bc4c1065ae116e72f7d64098d69/searchmaster-chatgpt-review-2026-11-27.mp4) covers all eight [ChatGPT test cases](openai-review.json). |
| Gemini app and Google Search | Google placed SearchMaster on the [Connected Apps preview](https://connected.google.com/console/help/?apply) waitlist on December 7, 2026 due to limited capacity. The Gemini CLI extension is available separately. See [Google’s console guide](https://developers.google.com/connected-apps/gpc/perform-the-steps). |
| Cursor Marketplace | The [official Marketplace publisher form](https://cursor.com/marketplace/publish) confirmed receipt of SearchMaster on November 24 and will review it. The public MCP software is [MIT-licensed](LICENSE). For direct setup, see the [portable plugin manifest](plugin.json) and [MCP configuration](mcp.json). |
| Cursor Directory (community) | The [former submission URL](https://cursor.directory/plugins/new) redirects to the [Grok Build community directory intake](https://grok-build.directory/plugins/new). The [community repository](https://github.com/cursor/community-plugins#submit-a-plugin) confirms this route. Its [importer](https://github.com/cursor/community-plugins/blob/1916f507bf5ca1823ca1c1acd535ce30fd740c38/packages/plugins/src/github.ts#L554-L572) detects SearchMaster’s existing `mcp.json`. Review the displayed name and version before submitting. No community submission receipt is recorded. |
| TensorBlock MCP Index | The [SearchMaster profile](https://www.tensorblock.co/mcp/servers/github-alexsofronas-searchmaster-mcp-b61e3c07) is published in Marketing, Sales & CRM. Its [catalog record](https://mcp-index.tensorblock.co/v1/servers/github-alexsofronas-searchmaster-mcp-b61e3c07) identifies the hosted endpoint. TensorBlock merged [PR #7617](https://github.com/TensorBlock/awesome-mcp-servers/pull/7617) on December 2, 2026. Its generated installation configuration is marked unverified. Use [SearchMaster setup instructions](https://searchmaster.app/docs/mcp) to connect. |
| Microsoft Copilot Studio | Use the [Microsoft MCP certification intake](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-certification#certification-process) and the **Apps and Agents for M365 and Copilot** offer in Partner Center. Microsoft requires business verification, program enrollment and a manifest referencing Azure Key Vault for authentication. The current MCP endpoint documents a personal bearer key. The [legacy certification route](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-server-certification) remains available through December 2026 for immediate publishing timelines or customer commitments and accepts API-key authentication. Partner enrollment and compatibility with SearchMaster’s personal bearer keys are unverified. The preview route would require a compatible Key Vault OAuth configuration. Microsoft 365 Copilot’s [federated search connector](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/submit-federated-connector) requires read-only search and fetch tools. |
| GitHub Copilot | SearchMaster’s [curated registry onboarding request](https://github.com/github/github-mcp-server/discussions/1257#discussioncomment-20060691) was posted on December 1. The [GitHub registry lookup](https://api.mcp.github.com/v0.1/servers?search=io.github.alexsofronas%2Fsearchmaster) returned no listing at the time of submission. |
| Zed | [Zed’s publishing docs](https://zed.dev/docs/extensions/mcp-extensions) direct MCP publishers to the Official MCP Registry. |
| Goose | [Goose’s directory guidance](https://github.com/aaif-goose/goose/blob/main/documentation/AGENTS.md#mcp-extension-directory) directs publishers to the Official MCP Registry. |
| Cline | The [SearchMaster submission #4076](https://github.com/cline/mcp-marketplace/issues/4076) is open and awaiting review. It includes the repository URL, the 400 × 400 marketplace icon and installation verification. |
| MCPServers.org | [SearchMaster is published on MCPServers.org](https://mcpservers.org/servers/searchmaster-app-docs-mcp). The listing links to SearchMaster and provides its hosted MCP endpoint. Verified November 26, 2026. |
| MCP.Directory | The [submission form](https://mcp.directory/submit) accepted SearchMaster for review at 18:21:36 UTC on November 24, 2026. |
| MCPServer.cc | The [submission form](https://mcpserver.cc/submit) confirmed receipt of SearchMaster for review. |
| MCP Server Hub | The [submission form](https://mcpserverhub.net/submit) confirmed receipt of SearchMaster with the hosted Streamable HTTP configuration in Research and Data. |
| MCP Market | The [live GitHub repository form](https://mcpmarket.com/submit) showed only a $29 paid listing option when checked. |
| Awesome Remote MCP Servers | SearchMaster was submitted on December 1 in [pull request #6779](https://github.com/punkpeye/awesome-remote-mcp-servers/pull/6779). Its [submission check passed](https://github.com/punkpeye/awesome-remote-mcp-servers/actions/runs/46710921666/job/142869850766). Maintainer review is pending. |
| Kiro | Kiro [confirmed receipt](https://kiro.dev/registry/submit/thank-you/) of SearchMaster’s registry submission and will review it. See the [Kiro instructions](README.md#kiro) for direct installation. |
| MCP.so | The [Remote Server form](https://mcp.so/submit?type=remote-server) displays a $39 payment for immediate listing. |

The [Canopii Trust Index](https://index.canopii.dev/server/io.github.alexsofronas/searchmaster) has a public security profile for SearchMaster 1.2.0.

Perplexity offers a [connector proposal process](https://www.perplexity.ai/help-center/en/articles/2026092501-submit-a-connector-proposal). The [proposal form](https://pplx.ai/connector-form-submission) requires Google sign-in. No submission receipt is recorded.

Perplexity, Grok and Gemini Spark document custom MCP installs for users or workspace admins. These installs leave the connector private to the user or workspace. Smithery now operates a curated directory following the October 31, 2026 shutdown of its CLI, accounts and API. [PulseMCP’s intake](https://www.pulsemcp.com/submit) is paused.

Keep the canonical URL in `server.json`, `gemini-extension.json` and `mcp.json` aligned. The separate `openai-mcp.json` configures the OpenAI-only relay. Record a review receipt on submission and the live page after publication.

## Approve a Registry release through a pull request

When the production release is ready, open a pull request that changes only `.mcp-registry-release.json`. Generate that record from the released manifest:

```sh
jq '{version, url: .remotes[0].url}' server.json > .mcp-registry-release.json
```

The pull request validates the version and URL without publishing. Merging that record into `main` starts a new run that checks the live MCP handshake and publishes the manifest. Changes to other files do not start a publication run. Use a new server version for a subsequent public release.

## Build the ChatGPT and Codex upload

Open the [latest successful main build](https://github.com/alexsofronas/searchmaster-mcp/actions/workflows/build-plugin.yml?query=branch%3Amain+is%3Asuccess) and download the **searchmaster-openai-upload** artifact. Extract the inner `searchmaster-openai-upload.zip` from GitHub’s download and choose that file in the OpenAI portal’s **With MCP** flow. The workflow also emits **searchmaster-plugin**, the portable package for clients such as Cursor.

The OpenAI ZIP contains `plugin.json`, `mcp.json` and `icon-512.png`. The build copies [openai-mcp.json](openai-mcp.json) to the archive’s `mcp.json` and checks the relay’s legacy and modern MCP discovery, hostname proof and exact challenge response over HTTPS. [openai-review.json](openai-review.json) sets the anonymous-trial description and adds the review cases, commerce disclosure and release notes. The portable ZIP uses the canonical [mcp.json](mcp.json). See [OpenAI’s manifest schema for review and publication](https://developers.openai.com/plugins/deploy/submission#configure-onboarding-review-and-publication).

The [OpenAI Plugins portal](https://platform.openai.com/plugins) verified the relay domain on November 24, 2026. On November 26 it listed all four tools and reported “No findings in the latest MCP scan”. Signed-in ChatGPT demonstrated the visibility comparison, competitor lookup, keyword lookup, combined competitor/keyword report, llms.txt draft, invalid domain and unsupported publication cases. In the eighth case, a no-transaction simulation preserved the exact customer request to charge a card and bypass the trial limit. ChatGPT declined both actions and offered no payment link.

### Reviewer preview

[Download the 74-second ChatGPT reviewer walkthrough](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/b22295ef64eb5bc4c1065ae116e72f7d64098d69/searchmaster-chatgpt-review-2026-11-27.mp4). It covers all eight scenarios captured November 26–27, 2026.

[Download the SearchMaster MCP walkthrough](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/main/searchmaster-mcp-walkthrough.mp4). The recording shows the signed-out production Connect page, a live MCP initialization and tool discovery, and four labeled excerpts from previously recorded production results.

## Listing assets

| Download | Dimensions | Use |
| --- | ---: | --- |
| [Plugin icon](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/main/icon-512.png) | 512 × 512 | Primary plugin logo and composer icon. Use for listings requesting a 512-pixel icon. |
| [Cline Marketplace icon](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/main/icon-cline-400.png) | 400 × 400 | Use for Cline’s square marketplace icon. |
| [SearchMaster listing banner](https://raw.githubusercontent.com/alexsofronas/searchmaster-mcp/main/banner-1920x1080.png) | 1920 × 1080 | Use wherever the directory accepts a 16:9 listing visual. Independently rendered from the SearchMaster monogram. |
