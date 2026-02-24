# Language Model Evaluation Plot

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/release/python-360/)

A Python package for visualizing and analyzing results from the [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness). This tool makes it easy to create publication-ready plots and perform comparative analysis of language model evaluation results.

## Features

- 📊 **Multiple Plot Types**: Line plots, bar charts, and grid layouts
- 🔍 **Flexible Data Selection**: Filter and group results by various dimensions
- 💾 **Data Persistence**: Save and load processed data using Feather format
- 🎨 **Customizable Visualizations**: Built on top of Seaborn for beautiful plots
- 📈 **Comparative Analysis**: Easy comparison across models, tasks, and metrics

## Installation

```bash
pip install lm_plot
```

Or install from source:

```bash
git clone https://github.com/igor0/lm-plot.git
cd lm-plot
pip install -e .
```

## Quick Start

### Basic Usage

```python
import lm_plot

# Define a metadata extractor to parse your evaluation file names
class MyMetaExtractor:
    def from_run_id(self, run_id):
        # Extract metadata from the run ID in your file names
        # Return a dictionary with metadata fields
        return {"model": run_id.split("_")[0]} if run_id else {}

    def from_config(self, config):
        # Extract metadata from the evaluation config
        return {"batch_size": config.get("batch_size", 1)}

    def columns(self):
        # Define column types for proper data handling
        return [("model", "str"), ("batch_size", "int")]

# Collect and process evaluation results
meta_extractor = MyMetaExtractor()
eval_data = lm_plot.collect("path/to/eval_results_*.json", meta_extractor)

# Create visualizations
eval_data.line(x="model", metric="acc", task="hellaswag")
eval_data.bar(x="model", metric="acc", task="arc_easy")
```

### Working with Saved Data

```python
# Save processed data for later use
eval_data.to_feather("my_eval_results.feather")

# Load previously processed data
eval_data = lm_plot.read_feather("my_eval_results.feather")
```

## File Format Requirements

The tool expects evaluation result files to follow this naming convention:
```
[run_id_]eval_results_[timestamp].json
```

Examples:
- `eval_results_2023-10-15.json`
- `gpt2_large_eval_results_2023-10-15.json`
- `llama_7b_eval_results_2023-10-15-14-30.json`

The JSON files should contain the standard Language Model Evaluation Harness output format with `results` and `config` sections.

## API Reference

### Core Functions

#### `lm_plot.collect(path_name, meta_extractor)`
Collect and process evaluation results from JSON files.

**Parameters:**
- `path_name` (str): Glob pattern for evaluation result files
- `meta_extractor`: Object implementing metadata extraction methods

**Returns:** `_LMEval` object for creating visualizations

#### `lm_plot.read_feather(file_path)`
Load previously processed evaluation data from a Feather file.

**Parameters:**
- `file_path` (str): Path to the Feather file

**Returns:** `_LMEval` object for creating visualizations

### Visualization Methods

All plotting methods support the following common parameters:
- `x` (str): Column to use for x-axis
- `title_prefix` (str, optional): Prefix for plot titles
- `metric` (str, optional): Specific metric to plot
- `legend` (bool): Whether to show legend (default: True)
- `**axes`: Additional filtering parameters

#### Line Plots

```python
# Single line plot
eval_data.line(x="model", metric="acc", task="hellaswag")

# Grid of line plots
eval_data.line_grid(grid="task", x="model", metric="acc")
```

#### Bar Charts

```python
# Single bar chart
eval_data.bar(x="model", metric="acc", task="arc_easy")

# Grid of bar charts
eval_data.bar_grid(grid="task", x="model", metric="acc")
```

### Data Access Methods

#### `data(x, title_prefix=None, metric=None, **axes)`
Get filtered data as a pandas DataFrame.

#### `raw()`
Get the raw underlying DataFrame.

#### `all(axis)`
Get all unique values for a given column.

#### `to_feather(path)`
Save the processed data to a Feather file.

## Examples

### Comparing Models Across Tasks

```python
# Create a grid showing accuracy across different tasks
eval_data.bar_grid(
    grid="task",
    x="model",
    metric="acc",
    title_prefix="Model Comparison"
)
```

### Analyzing Performance Trends

```python
# Show how performance changes with model size
eval_data.line(
    x="model_size",
    metric="acc",
    task="hellaswag",
    title_prefix="Scaling Analysis"
)
```

### Custom Data Analysis

```python
# Get raw data for custom analysis
df = eval_data.data(x="model", metric="acc", task="arc_easy")
print(df.describe())

# Get all available tasks
tasks = eval_data.all("task")
print(f"Available tasks: {tasks}")
```

## Dependencies

- Python 3.6+
- pandas
- seaborn
- matplotlib (via seaborn)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Citation

If you use this tool in your research, please consider citing:

```bibtex
@software{lm_plot,
  author = {Igor Ostrovsky},
  title = {Language Model Evaluation Plot},
  url = {https://github.com/igor0/lm-plot},
  version = {0.1.1},
  year = {2023}
}
```

## Related Projects

- [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - The evaluation framework this tool is designed to work with
- [Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard) - Community leaderboard using similar evaluation metrics
