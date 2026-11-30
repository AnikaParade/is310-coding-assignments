\# Library Checkout Analysis: Top 500 Greatest Novels



\## Project Overview



This project explores library checkout data for the Top 500 Greatest Novels using the Seattle Public Library's checkout records.



The purpose of this project is to examine the dataset, identify which novels received the most checkouts, and create an interactive visualization using Altair.



\## Research Question



Which novels received the most library checkouts in the Seattle Public Library system?



\## Dataset



The dataset comes from \[Responsible Datasets in Context](https://www.responsible-datasets-in-context.com/).



It contains information about the Top 500 Greatest Novels, including:

\- Book titles and authors

\- Monthly library checkout counts

\- Checkout years and months

\- Publication information

\- Genres and original languages



The dataset contains 350,893 rows and 46 columns.



\## Tools and Libraries



\- Python

\- Pandas

\- Altair

\- Jupyter Notebook



\## Analysis



The notebook uses Pandas to:

\- Load the dataset into a DataFrame.

\- Examine the first five rows.

\- Check the dataset's dimensions and column information.

\- Explore numerical statistics.

\- Calculate total checkouts for each novel.

\- Identify the 10 most checked-out novels.



Altair is used to create an interactive bar chart showing the 10 novels with the highest checkout counts. Tooltips allow readers to view each book's title, author, and total checkouts.



\## Main Findings



Gone Girl by Gillian Flynn received the highest number of checkouts, with 35,366. The Handmaid's Tale by Margaret Atwood came second with 33,240.



The top 10 novels each received more than 24,000 checkouts.



\## How to Run



1\. Clone or download this repository.

2\. Install the required libraries:



&#x20;  `py -m pip install pandas altair jupyter`



3\. Navigate to the `pandas-eda` folder.

4\. Start Jupyter Notebook:



&#x20;  `py -m jupyter notebook`



5\. Open `library\_checkout\_analysis.ipynb`.

6\. Run the notebook cells from top to bottom.



\## Limitations



The checkout counts represent activity in the Seattle Public Library system. They do not necessarily represent the overall popularity of these novels.



\## Files



\- `library\_checkout\_analysis.ipynb` – Jupyter notebook containing the data exploration, analysis, and visualization.

\- `README.md` – Project description and instructions.



