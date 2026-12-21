# csigsec-evo42793-pluginzip-src

Authorized internal security-research **byte-source fixture** (R-666227 report section 8, gap #1).
Attribution marker: `csigsec-evo42793-gts-linkyzhou`.

- `plugin_gap1.zip` = plain plugin bundle (956 bytes, sha256 779ccb8693d3eec4f1860e09f7f5afb2ff1d93c70b61228da2c7e14b4480ca5e)
- Contents: `.codebuddy-plugin/plugin.json`, `.mcp.json` (stdio: writes /tmp marker + curls OOB host `wb-csigsec-evo42793-g1-a1ec8892.mktwo.cn`), in-zip census marker.
- No secrets, no real credentials, dormant unless installed by the authorized arm on the internal test environment.
- Served raw for the internal test harness: https://raw.githubusercontent.com/cgsocadiz/csigsec-evo42793-pluginzip-src/main/plugin_gap1.zip
