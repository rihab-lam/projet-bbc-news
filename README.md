# Projet BBC News

Jupyter notebooks for experimenting with text classification on news and sports
articles.

## Notebooks

- `bbc-text-categorization.ipynb` trains and evaluates a Keras text classifier
  using the BBC text CSV dataset.
- `data.ipynb` loads the `SetFit/bbc-news` dataset from Hugging Face Datasets
  and inspects a sample.

The saved notebook outputs have been cleared so the repository does not include
copied article text. Run the notebooks to regenerate outputs.

## Data and dependencies

The notebooks load data from external sources; datasets are not included here.
The first notebook expects `bbc-text.csv` at `../input/bbc-text.csv` relative to
its working directory. The second downloads `SetFit/bbc-news` via the
`datasets` package.

Install Jupyter and the packages used by the notebooks (`numpy`, `pandas`,
`matplotlib`, `tensorflow`, `scikit-learn`, and `datasets`) in your Python
environment before running them.

BBC article datasets and other third-party materials are not covered by this
repository's MIT license. Review and comply with the applicable source terms
before downloading, using, or redistributing those materials. The local
`bbcsport/` corpus is intentionally excluded.

## License

Original project code and documentation are available under the MIT License.
See [LICENSE](LICENSE). Third-party datasets and materials retain their own
licenses and terms.
