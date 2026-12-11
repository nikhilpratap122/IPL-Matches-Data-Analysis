# IPL Matches Data Analysis (2008–2017)

## Project overview
This is a beginner-level Exploratory Data Analysis (EDA) project using an IPL match dataset. The project uses Python and Pandas to clean the data and Matplotlib/Seaborn to create basic visualisations.

## Files
- `matches.csv` - original dataset
- `cleaned_matches.csv` - cleaned dataset
- `IPL_Matches_Analysis.ipynb` - step-by-step analysis notebook
- `requirements.txt` - required Python libraries

## Dataset information
- Original rows: 636
- Original columns: 18
- Seasons: 2008 to 2017
- Missing city values: 7
- Missing winner values: 3
- `umpire3` was completely empty.

## Cleaning steps
1. Converted `date` to datetime format.
2. Filled the 7 missing city values with `Dubai`, because all those rows list Dubai International Cricket Stadium as the venue.
3. Replaced missing winners with `No Result`.
4. Replaced missing player-of-the-match values with `Not Awarded`.
5. Replaced missing umpire names with `Not Available`.
6. Removed `umpire3` because all 636 values were missing.
7. Kept all 636 match records.

## Main findings from this dataset
- Total matches: 636.
- Mumbai Indians have the most wins (92).
- Chennai Super Kings have 79 wins.
- Kolkata Knight Riders have 77 wins.
- CH Gayle has the most Player of the Match awards (18).
- Teams chose to field 363 times and bat 273 times after winning the toss.
- The city with the most matches is Mumbai (85).
- 325 out of 633 matches with a recorded winner were won by the toss-winning team (about 51.3%).

## Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## How to run
1. Install Python.
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Keep `matches.csv` in the project folder.
4. Open `IPL_Matches_Analysis.ipynb` in Jupyter Notebook or VS Code.
5. Run the notebook cells from top to bottom.

## Note
This analysis is based only on the supplied IPL dataset covering 2008–2017. It is a learning project and does not represent current IPL statistics.
