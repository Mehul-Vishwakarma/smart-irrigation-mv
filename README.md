# Smart Irrigation Prediction System

A Scikit-learn multi-output classification system that predicts irrigation need for
3 parcels from 20 environmental sensor features, with a Streamlit dashboard for
exploring inputs and predictions.

Built during the AI & Green Skills internship at the Edunet Foundation /
AICTE / Shell India programme (Jul–Aug 2025).

**Status:** Completed coursework model — offline dataset, no deployed hardware.

## Verified results

Dataset: `irrigation_machine.csv` — 2,000 rows, 20 integer sensor features
(`sensor_0`–`sensor_19`), 3 binary parcel targets (`parcel_0`–`parcel_2`).

Model: `MultiOutputClassifier(RandomForestClassifier(n_estimators=200,
max_depth=10, min_samples_split=4, min_samples_leaf=2, max_features='sqrt',
random_state=42))` with a MinMaxScaler, 80/20 train/test split
(1,600 / 400 rows). This is multi-output **classification**, not regression.

| Parcel | Test accuracy |
|---|---|
| Parcel 0 | 86.75% |
| Parcel 1 | 90.75% |
| Parcel 2 | 88.00% |
| **Average (per-parcel)** | **88.50%** |
| **Exact-match (all 3 parcels correct)** | **70.75%** |

These numbers are the notebook outputs in `irrigstion_SYS_mv.ipynb`. They
supersede the higher figures in earlier descriptions and the placeholder values
hardcoded in `app.py` — the app display values are **not** measured results.

> No water-saving percentage is claimed: there is no supporting calculation in
> this repository, and no sensors are deployed in the field. Inputs come from
> the dataset above and from manual slider values in the dashboard.

## Run it

```bash
git clone https://github.com/Mehul-Vishwakarma/smart-irrigation-mv.git
cd smart-irrigation-mv
pip install -r requirements.txt
streamlit run app.py
```

Open http://localhost:8501 in your browser.

To retrain, open `irrigstion_SYS_mv.ipynb` (note the filename typo is in the
repo). The trained model is saved as `Farm_Irrigation_System.pkl`.

## Project layout

```text
app.py                       # Streamlit dashboard (20 sliders -> prediction)
irrigstion_SYS_mv.ipynb      # training / evaluation notebook
irrigation_machine.csv       # 2,000-row dataset
Farm_Irrigation_System.pkl   # trained model
requirements.txt
assets/
```

## Tech stack

Python, Scikit-learn, Pandas, NumPy, Streamlit, Plotly, Joblib.

## Author

Mehul Vishwakarma — B.Tech CSE (AI & ML), SRIT Jabalpur (2023–2027)

- GitHub: https://github.com/Mehul-Vishwakarma
- LinkedIn: https://www.linkedin.com/in/mehulvishwakarma/
- Portfolio: https://mehulvishwakarma.vercel.app/
- Email: mehulvinodv@gmail.com

## License

No `LICENSE` file is included in this repository; all rights are reserved by
the author unless otherwise stated.
