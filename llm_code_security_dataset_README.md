# Can We Trust Large Language Model Generated Code?

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Dataset and research-artifact guide

This repository accompanies an empirical study of prompt-level ICL security guidance for LLM-generated code. The study evaluates four code-generation systems as they were named during the experiments—ChatGPT, Google Bard, GitHub Copilot, and Amazon CodeWhisperer—on software tasks in C++, C#, and Python. These names identify the historical systems evaluated; they do not imply results for current product versions.

The study combines SAST, manual security review, code-smell analysis, and a Code Security Risk Measure (CSRM). Security guidance reduced some detected vulnerabilities, but the effects varied by system and task, and vulnerabilities remained.

## Materials in this repository

| Location | Description |
| --- | --- |
| [ICL-CoT-secpattern-dataset](ICL-CoT-secpattern-dataset/) | Programming-problem and ICL security-pattern CSV files |
| [LLM-Input Templates](LLM-Input%20Templates/) | Prompt and security-pattern templates in Markdown, HTML, and JSON |
| [ICL-template-Devops](ICL-template-Devops/) | ICL prompts and workflow templates for agentic AI coding and secure vibe coding |
| [Vulnerability examples](Vulnreabilties/) | Vulnerability examples grouped by evaluated system; this is the existing directory spelling |
| [Copilot archive](Coding-copilots-Codex%20-Whisperer.zip) | Archived coding-copilot artifacts |
| [Prompt-driven generator archive](LLM%20Code%20Generators-ChatGTP,%20Gemini.zip) | Archived prompt-driven generator artifacts |
| [Analysis notebook](example_notebook_dataset_analysis.ipynb) | Exploratory notebook example |
| Root XLSX files | Additional vulnerability and CWE analysis materials |

The archives and spreadsheets contain study artifacts in different formats. Their schemas and levels of detail are not uniform, so inspect the relevant file before analysis.

## Fields in the ICL pattern CSVs

The pattern datasets include fields such as the programming problem, security description, annotation level (for example, zero-shot, one-shot, or few-shot), security-standard references, and Chain-of-Thought reasoning. Some prompt-template CSVs also include the code language, security requirements, and output instructions. Column names vary between files; each CSV header is the authoritative description of that file's fields.

The repository does not expose every artifact through one canonical table with a common schema. In particular, do not assume that every file contains fields such as generated_code, vulnerabilities, code_smells, or security_score. Check the individual CSV or spreadsheet and the documentation supplied with it.

## Reproducing or extending analysis

The example notebook is provided as an exploratory starting point, not as a validated end-to-end reproduction pipeline for every repository file. Before using it, confirm that the selected input file has the columns expected by the notebook and document any preprocessing or exclusions. The notebook and repository materials do not replace the study's evaluation protocol or security-tool configuration.

For reproducible reporting, identify the evaluated system and version, programming task, prompt condition, baseline and comparison counts, and calculation used for every aggregate result. The study's observed effects vary across tasks; report task-level results and any increases as well as reductions.

## Safe use

Some artifacts intentionally contain insecure code or vulnerability examples for research and testing. Do not deploy these examples in production systems. Review and test any code independently before using it in another context.

## Citation and preprint

An earlier version of the study is available as [arXiv:2406.12513](https://arxiv.org/abs/2406.12513). Cite the arXiv record when referring to that preprint. The current manuscript is being prepared for submission to *Empirical Software Engineering*; use a journal citation only after publication.

## License and reuse

Unless otherwise noted, original research materials and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material and files carrying separate notices are excluded and remain subject to their own terms. See the repository [LICENSE](LICENSE) file and any file-specific notices.

## Contact

Ahmad Mohsin — [a.mohsin@ecu.edu.au](mailto:a.mohsin@ecu.edu.au)
