# Uber ride analysis | New York City, April 2014

Of 564,516 pickup records, 555,423 remained after filtering the study area and removing repeated rows. **Friday led on average with 22,199 pickups per day.** Wednesday had the highest monthly total because April included five Wednesdays and four Fridays.

The busiest hour started at **5 PM on weekdays** and **6 PM on weekends**. Weekend days averaged 928 pickups between midnight and 1 AM, compared with 194 on weekdays. A dispatch team could check whether late-night weekend coverage matched this pattern. Pickup data alone cannot establish a shortage.

---

![Average pickup activity](reports/heatmap.png)

## What the analysis covers

- Reconcile record counts after filtering and check whether keeping exact repeats changes the overall peak hour. It remains 5 PM.
- Compare 22 weekdays with 8 weekend days using daily averages. The heatmap uses the same correction for each weekday.
- Measure dispatch base shares and inspect a reproducible sample of pickup locations. B02682 accounted for 40.5% of cleaned records.

![Day comparisons](reports/calendar.png)
![Hour comparisons](reports/hours.png)
![Base and location summaries](reports/locations.png)

## Scope

Source data comes from [FiveThirtyEight's Uber FOIL repository](https://github.com/fivethirtyeight/uber-tlc-foil-response). The geographic window is approximate. Two separate rides could have matching recorded fields. The one-month sample covers recorded pickups and cannot support conclusions about year-round demand, fares or cancellations.


## Run locally on Windows

1. Extract the ZIP and open the extracted project folder in VS Code. The saved outputs are already visible in **Uber_Ride_Analysis.ipynb**.
2. To rerun, use Python 3.12 and open a terminal in the folder containing the notebook.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt ipykernel
```

3. Open the notebook with the VS Code Jupyter extension. Select the .venv kernel and choose **Run All**. Running again replaces the reports in this folder.
4. The first cell reuses `data/uber-raw-data-apr14.csv` or downloads the [original CSV](https://raw.githubusercontent.com/fivethirtyeight/uber-tlc-foil-response/master/uber-trip-data/uber-raw-data-apr14.csv). If your network blocks Python downloads, save that link manually under the same name in data and run again. No account or API key is needed for the linked mirror.

The ZIP contains the executed notebook, charts and CSV summaries. Raw records are excluded. For GitHub, keep the notebook, reports, README and requirements together. Check the source terms before sharing raw files.
