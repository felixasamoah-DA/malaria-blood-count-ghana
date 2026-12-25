# Malaria and the full blood count in Ghanaian children

[View my analysis on Kaggle](https://www.kaggle.com/code/felixasamoah1/malaria-and-full-blood-counts-in-ghanaian-children) · [Open the notebook](01_first_look.ipynb)

As a medical laboratory scientist in Ghana, I wanted to answer a question that comes up when looking at a full blood count. If two children have a fever and only one has malaria, which results are likely to differ?

I started with 2,207 records from Accra, Kintampo and Navrongo. My initial plan was to compare all three diagnostic groups. When I counted the cases at each site, I realised there was a problem. All 526 severe malaria cases came from Navrongo, but none of the children with other infections came from there.

I decided to make two comparisons. In Accra and Kintampo, I compared uncomplicated malaria with other infections. In Navrongo, I looked at what differed between uncomplicated and severe malaria.

![Diagnostic groups by study site](figures/outcome_by_site.png)

## What I found

| Site | Groups compared, in order | Measurement with the clearest difference | Median in each group |
| --- | --- | --- | --- |
| Accra | Other infection and uncomplicated malaria | Platelet count | 296 and 148.5 |
| Kintampo | Other infection and uncomplicated malaria | Platelet count | 280 and 134 |
| Navrongo | Uncomplicated and severe malaria | Haemoglobin | 10.2 and 5.6 g/dL |

What caught my attention was how similar the pattern was in Accra and Kintampo. In both places, the median platelet count in children with uncomplicated malaria was about half that of children with other infections. The table uses the platelet values as reported in Table S2.

In Navrongo, haemoglobin showed the clearest difference. I would want to know how much the study team relied on haemoglobin to classify severe cases before interpreting that finding.

[View the full rankings](data/rankings.csv) · [Compare the site summaries](data/site_summary.csv)

## How I compared the results

I ranked 17 measurements by how often a reading from one group exceeded a reading from the other, counting ties as half. I excluded missing results separately for each measurement. The notebook shows the group sizes, distributions and calculations.

These comparisons describe the study sample. I could not adjust for age because the workbook has no age field. I would need independent data before assessing how well these findings apply to other children.

## Explore the results

Open [the completed notebook](01_first_look.ipynb) for the charts and calculations. To rerun it, install the packages in requirements.txt and launch JupyterLab in this folder. The notebook reads [the cleaned data](data/table_s2_clean.csv) and generates the charts and summary tables locally.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

## Data source

Morang’a et al. (2020). [Machine learning approaches classify clinical malaria outcomes based on haematological parameters](https://doi.org/10.1186/s12916-020-01823-3). BMC Medicine, 18, 375. Additional file 2, Table S2. [Published article and supplements](https://pmc.ncbi.nlm.nih.gov/articles/PMC7702702/). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

I removed sample identifiers and unrelated fields from the published data and standardised the column names. I used AI assistance with coding, testing and editing.
