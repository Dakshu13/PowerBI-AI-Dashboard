# AI adoption dashboard (Power BI)

![AI adoption dashboard built on sample data](dashboard.png)

*All figures come from a small sample dataset. They are not real market figures.*

## Why I built it

"Are we behind on AI, and where should the money go?" is a question many organisations face. Answering it means comparing things that usually sit in separate places: how widely AI is used, how much is invested, and what productivity gain comes back.

I built this to practise turning that question into one page a manager could read.

## Why sample data is enough here

This project cannot say which country or industry is really ahead. What it shows is the method: choosing the questions, picking a visual for each and combining the numbers correctly. With real data, the figures would need a trusted source and weighting by organisation size.

## Questions the page answers

| Question | Answer in the sample data |
|---|---|
| Which countries have the highest average adoption? | China and Japan; the USA is fourth |
| Which AI tool receives the most investment? | Tesla AI |
| What is the average productivity gain? | 56% |
| How does adoption vary by field and region? | See the table, filtered by field |

## What I learned

Percentages cannot be added. An earlier version summed adoption rates, which made the USA appear to dominate. Switching to averages changed the ranking. These are simple averages; real data would need weighted ones.

## Data and files

- Sample data: 40 AI use cases across eight sectors, including Healthcare, Education, Finance and Manufacturing.
- **`AI tools analysis - corrected.pbix`** is the current report, shown in the screenshot.
- The other two `.pbix` files are earlier versions. At least one still adds percentages together, so don't rely on their totals.
- Open them with [Power BI Desktop](https://powerbi.microsoft.com/desktop).

## Author

**Dakshina Moorthy Ramesh** | [LinkedIn](https://www.linkedin.com/in/dakshina-moorthy-ramesh-22651221a/)
