This application is a small student management system that stores the information of students in a class. 👩‍💻
The system adds students, lists them, searches for students, and displays basic statistics. 📊


Data Sources
IMDb Non-Commercial Datasets: https://datasets.imdbws.com/
Files used: title.basics.tsv.gz, title.ratings.tsv.gz

Installation and Execution

Install required packages:
pip install pandas numpy matplotlib


Open the repository/folder and run the imdb_analysis.ipynb notebook.
Set the correct file paths for the dataset at the beginning of the notebook.
Run all cells to generate the visualizations and export CSV summary files:

genre_summary.csv

top20_over_5k_votes.csv

yearly_summary.csv

Key Findings
Between 2000 and 2024, the number of movies increased while the average IMDb rating remained stable around 6.5–7.0.
Applying the 5,000+ vote threshold made the rating distribution more consistent and reliable.
The most common genres were Drama, Action, and Comedy, while some niche genres had higher average ratings.
The relationship between movie duration and IMDb rating showed a weak negative correlation (Pearson ≈ −0.18; after trimming ≈ −0.21).