# Malaria and the full blood count in Ghanaian children

I am learning data analysis by building projects. This is one of them.

I wanted to answer one question: **which blood count values best separate severe malaria, uncomplicated malaria and other infections in children in Ghana?**

## What I found

- **Platelets are the clearest sign.** Children with uncomplicated malaria had about half the platelets of children with other infections. I saw this in both Accra and Kintampo.
- **Platelets alone did well on a new site.** I trained a simple model on one site and tested it on the other. The AUC was 0.79 in Kintampo and 0.83 in Accra (0.5 is guessing, 1.0 is perfect).
- **More blood values did not always help.** With all 17 values, the AUC was 0.72 in Kintampo and 0.86 in Accra.
- **Children with severe malaria had very low hemoglobin.** But I am less sure about this one. See the limits below.

![Box plots of six blood values by diagnosis within each site](figures/boxplots_by_site.png)

![ROC curves for models tested on a site they had not seen](figures/roc_across_sites.png)

## What this cannot tell you

- All the severe cases came from Navrongo, from 2002 to 2004. So the place and the time could explain part of the difference.
- Severe anemia is one of the standard criteria for severe malaria, so low hemoglobin may be partly built in.
- The table has no ages, so I could not adjust for age.
- I added the model without platelet distribution width (PDW) after I saw the test results. It needs checking on new data.
- This is a learning project. It is not a tool for diagnosing malaria.

## The data

The data is not mine. It is Additional file 2 (Table S2) from this paper:

"Machine learning approaches classify clinical malaria outcomes based on haematological parameters", BMC Medicine 2020, 18:375. https://pmc.ncbi.nlm.nih.gov/articles/PMC7702702

It covers 2,207 children from Kintampo, Accra and Navrongo, and it is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I kept the Excel file as it was. In `table_s2_clean.csv` I only made the column names simpler.

## What is in this project

- `01_first_look.ipynb`: the full analysis, with the charts and results
- `data/`: the original Excel file and the clean table
- `figures/`: the charts
- `requirements.txt`: the packages you need

## How to run it (Windows)

1. Install Python 3.12 from python.org and tick "Add python.exe to PATH".
2. Open PowerShell in this folder and run these one at a time:

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyterlab 01_first_look.ipynb
```

If Windows says "An Application Control policy has blocked this file", the package may be too new for Smart App Control. An older version worked for me. That is why two packages in `requirements.txt` have fixed versions.

## Help I had

I built this with Claude, an AI assistant. It wrote most of the code and explained the steps to me.
