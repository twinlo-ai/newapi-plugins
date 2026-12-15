# newapi-plugins

Task plugins for [new-api](https://github.com/QuantumNous/new-api) used by Twinlo, modified from the official new-api plugins and released under AGPL-3.0 (see `LICENSE`).

Twinlo 基于 new-api 官方插件修改的任务插件，沿用 AGPL-3.0 许可证（见 `LICENSE`）。

| Plugin | Based on | Notes |
|---|---|---|
| `plugins/twinlo-doubao` | official `plugins/tasks/doubao/plugin.js` | Seedance video and Seedream images; by the caller's region, a transfer service can copy finished videos to your own storage, with the upstream link as fallback |
| `plugins/twinlo-wan` | official `plugins/tasks/alibaba/plugin.js` | Wan3.0 video, billed per second of reference and generated video; the same optional transfer as `twinlo-doubao` |
