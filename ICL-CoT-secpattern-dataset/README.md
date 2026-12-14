# ICL-CoT security-pattern dataset

This directory contains CSV research materials for task-specific, prompt-level security guidance in LLM code generation. The files describe programming tasks and provide security instructions, secure-coding examples or reasoning, standards references, and output requirements. Several files distinguish zero-shot, one-shot, and few-shot guidance.

These are related datasets and templates with different schemas, not one normalized table. Check the header of the specific CSV you use and record its filename in any analysis.

## File guide

### Programming problem descriptions

| File | Contents |
| --- | --- |
| [API_Architectural_Programming_Problems_Dataset.csv](API_Architectural_Programming_Problems_Dataset.csv) | API architectural styles, programming problems, and descriptions |
| [cpp_programming_problems.csv](cpp_programming_problems.csv) | C++ programming problem descriptions |
| [mvc_programming_problems.csv](mvc_programming_problems.csv) | MVC programming problem descriptions |

### General ICL security datasets and prompt structure

| File | Contents |
| --- | --- |
| [Secure_ICL_Dataset_for_LLMs.csv](Secure_ICL_Dataset_for_LLMs.csv) | Programming problems, security descriptions, annotation levels, reasoning, and standards references |
| [secure_icl_dataset_with_one_shot.csv](secure_icl_dataset_with_one_shot.csv) | One-shot ICL security dataset with the same five-column structure as the general dataset |
| [updated_secure_icl_dataset.csv](updated_secure_icl_dataset.csv) | Updated version of the general security dataset |
| [Extended_Secure_ICL_Dataset_for_LLMs.csv](Extended_Secure_ICL_Dataset_for_LLMs.csv) | Security descriptions, annotation levels, standards references, and reasoning |
| [updated_consolidated_secure_icl_dataset.csv](updated_consolidated_secure_icl_dataset.csv) | Consolidated dataset combining task descriptions, security instructions, examples, standards references, and reasoning fields |
| [llm_secure_input_template.csv](llm_secure_input_template.csv) | Prompt template with problem title and description, annotation level, security guidance, language, requirements, and output instructions |

### Task-specific ICL security patterns

| File | Contents |
| --- | --- |
| [ICL_Security_Patterns_for_C___Programming_Problems.csv](ICL_Security_Patterns_for_C___Programming_Problems.csv) | Programming problems with explicit security instructions, secure-coding examples/reasoning, standards references, and output instructions |
| [ICL_Security_Patterns_for_MVC_Programming_Problems.csv](ICL_Security_Patterns_for_MVC_Programming_Problems.csv) | MVC programming problems and corresponding security-pattern fields |
| [ICL_Security_Patterns_for_API_Architectural_Problems.csv](ICL_Security_Patterns_for_API_Architectural_Problems.csv) | API architectural style and problem details with security instructions, examples/reasoning, standards references, and output instructions |
| [news_api_secure_coding_template_final.csv](news_api_secure_coding_template_final.csv) | News API secure-coding template |
| [news_api_secure_coding_template_fully_expanded.csv](news_api_secure_coding_template_fully_expanded.csv) | Expanded News API secure-coding template |
| [news_api_secure_coding_template_fully_expanded_final.csv](news_api_secure_coding_template_fully_expanded_final.csv) | Expanded News API template variant marked final |
| [news_api_secure_coding_template_fully_expanded_with_more_scenarios.csv](news_api_secure_coding_template_fully_expanded_with_more_scenarios.csv) | Expanded News API template variant with additional scenarios |
| [secure_contact_app_mvc_csharp.csv](secure_contact_app_mvc_csharp.csv) | C# MVC secure contact-app template |
| [secure_contact_app_mvc_csharp_fully_expanded.csv](secure_contact_app_mvc_csharp_fully_expanded.csv) | Expanded C# MVC secure contact-app template |

## Common fields

Depending on the file, the CSV columns include:

- Programming problem and problem description
- Annotation level, such as zero-shot, one-shot, or few-shot
- Security instructions or security description
- Secure-coding examples and Chain-of-Thought reasoning
- Secure-coding standards and references
- Code language, security requirements, or expected output instructions
- API architectural style, where relevant

Column names and combinations vary. For example, the core pattern files use columns such as Security Instructions (Explicit Requirements), Chain-of-Thought Reasoning (Secure Coding Examples), Secure Coding Standards & References, and Expected Output Instructions. Use each file's header as the authoritative schema.

## Choosing and reporting a file

Several similarly named files are variants or expanded versions. This directory does not mark one canonical version for every task family. For reproducibility, cite the exact filename and annotation level used, and document any filtering or transformations. Do not treat these prompt and task files as generated-code outputs or as vulnerability-count results; those materials are documented elsewhere in the repository.

## Study context and responsible use

The materials support the study of prompt-level security guidance across code-generation systems and software tasks. The study found that effects varied by system and task; security guidance did not eliminate vulnerabilities. Any generated code should be independently reviewed and tested before use.

See the [repository overview](../README.md) and the [dataset guide](../llm_code_security_dataset_README.md) for the broader study and artifact context. Original research materials in this directory are covered by the repository's [CC BY 4.0 license](../LICENSE), subject to the scope and exclusions stated there and any file-specific notice.

An earlier version of the study is available at [arXiv:2406.12513](https://arxiv.org/abs/2406.12513).
