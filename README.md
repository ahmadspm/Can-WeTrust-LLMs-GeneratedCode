# Can We Trust Large Language Model Generated Code?

![Diagram of the study workflow, showing problem formulation, ICL security patterns, code generation, and security analysis](assets/LLM-Sec-Coding-Approach.jpg)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## A Framework for In-Context Learning, Security Patterns, and Code Evaluations

[LLM-Sec-Coding-Approach-final.pdf](https://github.com/user-attachments/files/36309979/LLM-Sec-Coding-Approach-final.pdf)


This repository provides research materials for an empirical study of whether prompt-level, In-Context Learning (ICL) security guidance affects the security of LLM-generated code. The approach uses structured security patterns at generation time; it does not retrain the underlying models.

The study compares four code-generation systems as they were evaluated: ChatGPT, Google Bard, GitHub Copilot, and Amazon CodeWhisperer. It examines tasks in C++, C#, and Python, spanning data-structure and algorithm problems, MVC programming, and REST/API development. Product names and versions refer to the study period and should not be interpreted as current product versions.

## Study and evaluation

Generated outputs were assessed using Static Application Security Testing (SAST), manual security review, code-smell analysis, and the study's Code Security Risk Measure (CSRM). The empirical results are task- and system-dependent: security guidance reduced some detected vulnerabilities, but improvements were not uniform and vulnerabilities remained.

The results are not evidence that generated code is safe to deploy. All generated code should be independently reviewed and tested in its intended context.

## Repository contents

| Location | Contents |
| --- | --- |
| [ICL-CoT-secpattern-dataset](ICL-CoT-secpattern-dataset/) | Programming tasks, ICL security-pattern datasets, and prompt-related CSV files |
| [LLM-Input Templates](LLM-Input%20Templates/) | Reusable prompt and security-pattern templates in Markdown, HTML, and JSON |
| [ICL-template-Devops](ICL-template-Devops/) | ICL prompts, agentic-AI DevOps guidance, and secure vibe-coding workflow templates |
| [Vulnerability examples](Vulnreabilties/) | Vulnerability examples grouped by code-generation system; the directory name is retained as it currently exists to avoid breaking links |
| [Coding-copilot archive](Coding-copilots-Codex%20-Whisperer.zip) | Archived coding-copilot artifacts |
| [Prompt-driven generator archive](LLM%20Code%20Generators-ChatGTP,%20Gemini.zip) | Archived prompt-driven generator artifacts |
| [Example analysis notebook](example_notebook_dataset_analysis.ipynb) | Exploratory analysis example; it is not a turnkey pipeline for every artifact |
| [Dataset README](llm_code_security_dataset_README.md) | Dataset scope, available materials, and field notes |

The repository contains files in CSV, XLSX, ZIP, and notebook formats. Schemas differ across files; consult each file's header and its accompanying documentation rather than assuming a single normalized dataset schema.

## Interpreting the results

The study reports task-level variation, including cases with vulnerability reductions, no change, and increases. This README does not provide one aggregate reduction percentage per system because the current repository summary does not document the aggregation method, baseline counts, or a reproducible calculation for those percentages. Use the paper and linked data for task-specific results; report aggregate values only with their formula and supporting counts.

## Citation and manuscript status

The current manuscript is titled “Can We Trust Large Language Model Generated Code? A Framework for In-Context Learning, Security Patterns, and Code Evaluations” and is being prepared for submission to *Empirical Software Engineering* (Springer). An earlier version is available as [arXiv:2406.12513](https://arxiv.org/abs/2406.12513).

For work based on the preprint, cite the arXiv record. Use the final journal citation only after publication; the manuscript's draft year should not be presented as a publication year.

## License and reuse

Unless otherwise noted, original research materials and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material and files carrying separate notices are excluded and remain subject to their own terms. See the [LICENSE](LICENSE) file and any file-specific notices.

## Contact

Ahmad Mohsin — [a.mohsin@ecu.edu.au](mailto:a.mohsin@ecu.edu.au)
