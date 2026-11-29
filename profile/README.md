<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prysai-wordmark-white.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/prysai-wordmark-black.svg" />
  <img src="assets/prysai-wordmark-black.svg" alt="Prysai" width="196" />
</picture>

**Independent studio for image models and applied AI**

We develop image models, build software for working with AI, and publish the methods behind that work.

## REED model releases

Start with the **[REED model catalog](https://prysai.com/models/)** for public checkpoints, release notes, Civitai downloads, and SeaArt access.

## Software and learning

<dl>
  <dt><a href="https://docs.prysai.com/piko/">Piko</a></dt>
  <dd>A personal AI assistant for Apple devices, the web, and browser extensions, with editable memory and user approval for actions. In active development.</dd>
  <dt><a href="https://docs.prysai.com/llm-playbook/">Prysai LLM Playbook</a></dt>
  <dd>An open curriculum for making clear requests and checking model output. The <a href="https://github.com/Prysai/Prysai-LLM-Playbook">source and exercises</a> are public; the curriculum is still a candidate.</dd>
</dl>

## Research and methods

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
