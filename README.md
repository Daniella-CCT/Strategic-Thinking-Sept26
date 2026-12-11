# Where to Invest Next: Prioritising Mobile Network Investment

Capstone project for the **Strategic Thinking** module – Higher Diploma in Data Analytics for Business, CCT College Dublin (2026–2027).

- **Student:** Daniella Silveira e Silva
- **Lecturer:** Taufique Ahmed

## About the project

Mobile operators have a limited budget for network investment. This project builds a data-driven method to rank geographic areas by their need for investment, using crowdsourced mobile measurements.

The project follows the CRISP-DM methodology.

**Update after CA2:** the exploratory analysis showed that `signal_level`, the variable planned in CA1, has no relationship with location, environment or time. The target was therefore changed to **service-loss events** (*Full Service Loss* for more than 2 minutes), which are strongly concentrated: the top 1% of 500 m areas have 66.5% of all events.

## Dataset

- **Name:** Synthetic Mobile Network Performance (cell-service-data)
- **Source:** [Hugging Face – joefee/cell-service-data](https://huggingface.co/datasets/joefee/cell-service-data)
- **Size:** 31,504,616 records in 9 CSV files (4.41 GB), March to June 2025
- **Licence:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

**Citation:** joefee (2025) *Synthetic Mobile Network Performance (cell-service-data)* [Dataset]. Hugging Face. doi: 10.57967/hf/6654.

The data is not stored in this repository because of its size. To run the notebook, download the 9 CSV files (`np_extract_part_1.csv` to `np_extract_part_9.csv`) and save them in a folder called `data/` next to the notebook.

## Repository contents

| File | Content |
|---|---|
| `2026613_CA1_Strategic_Thinking.docx` | CA1 – project proposal |
| `2026613_CA2_Strategic_Thinking.ipynb` | CA2 – data loading, exploratory data analysis, statistical tests and data preparation |
| `2026613_CA2_Strategic_Thinking.docx` | CA2 – report |
| `2026613_Capstone_Project_Schedule.xlsx` | Project schedule (Gantt chart) with progress |

## Project progress

- [x] **CA1** – Project proposal (October 2026)
- [x] **CA2** – Exploratory data analysis, data preparation and report (December 2026)
- [ ] **Semester 2** – Modelling, evaluation and dashboard (January to May 2027)
