# UNJOIN: Enhancing Multi-Table Text-to-SQL Generation via Schema Simplification

[[Paper]](https://arxiv.org/abs/2505.18122) [[Website]](https://coral-lab-asu.github.io/unjoin/) [[Python]](https://www.python.org/) [[License]](LICENSE)

[[UNJOIN Architecture]](docs/images/method_main.png)

## Abstract

**UNJOIN** is a two-stage framework for multi-table Text-to-SQL generation that decouples schema element retrieval from SQL logic generation. Unlike existing methods that attempt to handle schema complexity and SQL generation simultaneously, UNJOIN simplifies the problem by first flattening multi-table schemas into a single-table representation, then generating SQL on this simplified schema and translating it back to the original multi-table format with proper JOINs and relational logic.

**Paper**: [UNJOIN: Enhancing Multi-Table Text-to-SQL Generation via Schema Simplification](https://arxiv.org/abs/2505.18122)

## Quick Start

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/CoRAL-ASU/unjoin.git
cd unjoin
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

### Setup Configuration

1. **Configure your API keys** for the LLM provider:
```bash
cp .env.example .env
# Edit .env with your API key
```

2. **Download datasets**:
- [SPIDER](https://yale-lily.github.io/spider) — Place in `datasets/spider/`
- [BIRD](https://bird-bench.github.io/) — Place in `datasets/bird/`

## Usage

### Schema Simplification

```python
from unjoin.schema_simplification import simplify_schema

# Input: multi-table database schema
# Output: single-table schema with prefixed columns (TableName.ColumnName)
simplified = simplify_schema(database_schema)
```

### Query Generation (Simplified Schema)

```python
from unjoin.query_generation import generate_query

# Generate SQL on the simplified single-table schema
simplified_sql = generate_query(
    question="Which customers have a loan amount greater than 10000?",
    schema=simplified,
    model="gpt-4o"
)
```

### Query Translation (Back to Original Schema)

```python
from unjoin.query_translation import translate_query

# Translate simplified SQL back to multi-table SQL with JOINs
final_sql = translate_query(
    simplified_sql=simplified_sql,
    original_schema=database_schema,
    simplified_schema=simplified
)
```

### End-to-End Evaluation

```bash
# Run on SPIDER dataset
python evaluate.py --dataset spider --model gpt-4o --method unjoin_mp

# Run on BIRD dataset
python evaluate.py --dataset bird --model gpt-4o --method unjoin_sp
```

## Project Structure

```
├── unjoin/
│   ├── schema_simplification.py   # Stage 1: Schema flattening
│   ├── query_generation.py        # Stage 2a: SQL generation on simplified schema
│   ├── query_translation.py       # Stage 2b: Translation back to original schema
│   └── post_processing.py         # Edit-distance based correction
├── prompts/                        # Prompt templates for SP and MP variants
├── datasets/                       # Dataset directory
├── outputs/                        # Model outputs and results
├── evaluate.py                     # Evaluation script
├── requirements.txt
└── docs/
    └── images/
```

## Experiments & Results

UNJOIN has been evaluated on two major Text-to-SQL benchmarks:

| Method | Type | SPIDER (EM) | BIRD (EM) |
|--------|------|:-----------:|:---------:|
| CoT (Llama 70B) | Prompting | 75.28 | 53.55 |
| DIN-SQL (GPT-4o) | ICL | 75.56 | 49.32 |
| RSL-SQL | ICL | 76.04 | 54.30 |
| CodeS-7B | SFT | 74.72 | 51.14 |
| DeepSeek-R1 (Llama 70B) | Reasoning | 61.08 | 44.54 |
| **UNJOIN_SP (GPT-4o)** | **Ours** | **76.13** | 51.74 |
| **UNJOIN_MP (Llama 70B)** | **Ours** | **77.13** | **56.35** |

### Open-Book Setting

When combined with retrievers, UNJOIN consistently improves EM by +14.9% to +19.6%:

| Retriever | CoT → UNJOIN |
|-----------|:------------:|
| ARM | 31.7 → 51.3 (+19.6) |
| DTR | 30.4 → 49.9 (+19.5) |
| Contriever | 29.7 → 48.0 (+18.3) |
| JAR (DTR) | 36.9 → 52.6 (+15.7) |
| JAR (Contriever) | 36.2 → 51.1 (+14.9) |

For detailed results and analysis, see our [paper](https://arxiv.org/abs/2505.18122).

## Architecture

UNJOIN's pipeline consists of two stages:

1. **Schema Simplification** (Deterministic, no LLM): Flattens multi-table schema into a single table by prefixing each column with its table name.
2. **Query Generation & Translation** (LLM-based):
   - Generates SQL on the simplified schema (single-table, no JOINs)
   - Translates back to original schema with proper JOINs and relational logic
   - Applies edit-distance correction for schema consistency

Two variants are available:
- **UNJOIN_SP**: Single-prompt (both stages in one LLM call)
- **UNJOIN_MP**: Multi-prompt (separate LLM calls for generation and translation)

## Datasets

| Dataset | Queries | Databases | Source |
|---------|:-------:|:---------:|--------|
| SPIDER | 443 (multi-table) | 81 | [Link](https://yale-lily.github.io/spider) |
| BIRD | 1095 (multi-table) | 77 | [Link](https://bird-bench.github.io/) |

## Citation

If you use UNJOIN in your research, please cite our paper:

```bibtex
@inproceedings{ganesan2026unjoin,
  title     = {UNJOIN: Enhancing Multi-Table Text-to-SQL Generation
               via Schema Simplification},
  author    = {Ganesan, Poojah and Jha, Rajat Aayush and
               Roth, Dan and Gupta, Vivek},
  booktitle = {Proceedings of the SURGeLLM Workshop at ACL 2026},
  year      = {2026},
  address   = {San Diego, USA}
}
```

## Acknowledgments

This work was conducted at the [Complex Data Analysis and Reasoning Lab (CoRAL)](https://coral-lab-asu.github.io/) at Arizona State University and the Cognitive Computation Group at the University of Pennsylvania.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
