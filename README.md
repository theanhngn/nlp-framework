# How did Boston news outlets cover the MBTA?

A Python text-analysis project that separates parsing from visualization. The same collection of word counts can answer two questions. Which words dominate one article? Which words connect several articles?

## From articles to figures

Start with [main.py](main.py) to see how the example loads the corpus. The parser turns article text into tokens and counts. A word cloud emphasizes frequent terms within a document. A Sankey diagram connects documents to the terms they share. To compare a new collection, keep the visualization code and adapt the input parser.

## Run the coursework example

In a fresh Python environment, from the repository root:


```bash
python -m pip install nltk matplotlib wordcloud plotly pandas afinn
python -m nltk.downloader punkt punkt_tab stopwords
cp boston_25_mbta boston_25_mbta.txt
python main.py
```

The copy supplies the filename expected by the driver on macOS or Linux. On Windows, make the same copy in Explorer. Use a graphical session for the plots. These are setup notes for the original submission, with no locked package versions.

## Interpretation and reuse

Long articles can dominate a count plot. A frequent word alone says little about the writer's position. The sample is a collection of news articles about the MBTA, with no claim to represent all coverage. Article rights remain with the original publishers. For a new analysis, supply texts you have permission to use.

**Course project team** · Anh Nguyen, Nathan Brito, Tung Giang and Kelly Chen. Parsing and visualization are credited to the group.
