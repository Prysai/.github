<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lab-cover-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/lab-cover-light.svg" />
  <img src="assets/lab-cover-light.svg" alt="Prysai Lab — Image models and applied AI" width="100%" />
</picture>

Prysai Lab develops image models, builds software for working with AI, and publishes the methods behind its releases.

### Model releases

<table width="100%">
  <tr>
    <td width="100%" valign="top">
      <sub>PUBLIC MODEL CATALOG</sub><br />
      <strong><a href="https://prysai.com/models/">REED model releases</a></strong><br />
      Public checkpoints, release notes, Civitai downloads, and SeaArt access.
    </td>
  </tr>
</table>

### Software and learning

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <sub>IN ACTIVE DEVELOPMENT</sub><br />
      <strong><a href="https://docs.prysai.com/piko/">Piko</a></strong><br />
      A personal AI assistant for Apple devices, the web, and browser extensions, with editable memory and user approval for actions.
    </td>
    <td width="50%" valign="top">
      <sub>PUBLIC CANDIDATE</sub><br />
      <strong><a href="https://docs.prysai.com/llm-playbook/">Prysai LLM Playbook</a></strong><br />
      A curriculum for writing clear requests and checking model output.<br />
      <a href="https://github.com/Prysai/Prysai-LLM-Playbook">Source and exercises</a>
    </td>
  </tr>
</table>

### Research and methods

Read the [model workflow notes](https://prysai.com/model-workflows/) or the [PESA technical report](https://piko.prysai.com/research/pesa) on cross-device personal AI agents.

<details>
<summary>See the model release workflow</summary>

The studio documents data preparation, training and evaluation, prompt behavior checks, and release packaging and versioning. This diagram summarizes the [workflow notes](https://prysai.com/model-workflows/); it is not a release checklist or a test result.

```mermaid
---
config:
  theme: neutral
---
flowchart TB
    A[Prepare data] --> B[Train and evaluate]
    B --> C[Check prompt behavior]
    C --> D[Package and version the release]
```

</details>

[All research notes](https://prysai.com/research/) / [Prysai Lab website](https://prysai.com/)
