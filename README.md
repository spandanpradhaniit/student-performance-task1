# Data Science / Data Analysis with Python Internship — Task 1

## Student Performance Dataset

This project follows the uploaded Task 1 brief and analyzes the UCI `student-mat.csv` dataset.

### Requirements covered
- Load `student-mat.csv` with Pandas.
- Check missing values with `.isnull()`.
- Remove duplicate rows.
- Inspect dataset shape and data types.
- Calculate average final grade (`G3`).
- Count students with `G3 > 15`.
- Check correlation between study time and final grade.
- Compare average final grades by gender.
- Create a grade histogram, study-time/grade scatterplot and gender average-score bar chart.
- Explain each stage using Markdown in the Jupyter Notebook.

## Project files
- `Student_Performance_Analysis_Task_1.ipynb` — full documented notebook.
- `requirements.txt` — Python dependencies.
- `README.md` — setup and run instructions.
- `.gitignore` — ignores temporary notebook and OS files.

## Dataset
The task PDF links to the UCI dataset ZIP:
https://archive.ics.uci.edu/ml/machine-learning-databases/00320/student.zip

The notebook attempts to download and extract the dataset automatically. If that fails, download `student.zip`, extract `student-mat.csv`, and place the CSV beside the notebook. The file is semicolon-separated, and the notebook uses `pd.read_csv(..., sep=";")`.

## Run in Google Colab
1. Upload `Student_Performance_Analysis_Task_1.ipynb` to Google Colab.
2. Run cells from top to bottom.
3. If automatic download is unavailable, upload `student-mat.csv` when prompted.
4. Confirm all tables and three required charts are displayed.
5. Save/download the executed notebook (`.ipynb`) for submission.

## Run locally
```bash
python -m pip install -r requirements.txt
jupyter notebook
```
Open the notebook and choose **Restart & Run All**.

## Submission checklist
- [ ] Notebook includes documented data loading and exploration.
- [ ] Missing-value check is shown.
- [ ] Duplicate removal is shown.
- [ ] Shape and data types are inspected.
- [ ] Average G3 is calculated.
- [ ] Count of students with G3 > 15 is calculated.
- [ ] Study time / G3 correlation is calculated and interpreted.
- [ ] Average score by gender is compared.
- [ ] Grade histogram is included.
- [ ] Study-time vs grades scatterplot is included.
- [ ] Male vs female average-score bar chart is included.
- [ ] Notebook has been executed and saved with outputs.

**Important:** The ZIP includes the analysis notebook, not the dataset itself. Run the notebook and save its real outputs before submitting. Do not fabricate results or screenshots.
