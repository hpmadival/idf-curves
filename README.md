# Intensity–Duration–Frequency (IDF) Curves

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/idf-curves/blob/main/IDF-Curves.ipynb)

Build IDF curves from annual maximum rainfall of several durations and fit a single IDF design equation.

A ready-to-run Google Colab notebook for water resources and hydrology students. It explains the theory in plain English, works through it step by step in Python, and ends with exercises.

**What you will learn**

1. Turn annual maximum rainfall **depths** for several durations into **intensities**.
2. Fit a Gumbel distribution for each duration and get intensities for 2 to 100-year return periods.
3. Fit a single **IDF equation** $\;i = \dfrac{K\,T^{a}}{(t+b)^{n}}\;$ that you can use in design (e.g. the rational method in notebook 06).

**Why it matters:** storm drains, culverts and urban drainage are designed from IDF curves. Short, intense bursts matter most for small catchments.

## How to use it

1. Click **Open in Colab** above (you need a Google account).
2. Press **Runtime → Run all**, or run cells one by one with **Shift + Enter**.
3. The notebook **makes its own sample data**, built so that the true answer is known — you can check that each method recovers it.
4. To use **your own data**, set `USE_MY_OWN_DATA = True` in the data cell and upload a CSV. The required columns are written just above that cell.
5. Download the results table as CSV at the end. Use **File → Save a copy in Drive** to keep your changes.

Only NumPy, pandas, SciPy and Matplotlib are used — all pre-installed on Colab.

## References
Subramanya, ch. 2; Chow, Maidment & Mays, ch. 14; CPHEEO *Manual on Sewerage and Sewage Treatment* (2013), storm water chapter.

## Other notebooks in this series

| # | Notebook | Open |
|---|---|---|
| 01 | [Rainfall Data Checks and Areal Rainfall](https://github.com/hpmadival/rainfall-data-checks) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/rainfall-data-checks/blob/main/Rainfall-Data-Checks.ipynb) |
| 02 | [Flood Frequency Analysis](https://github.com/hpmadival/flood-frequency-analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/flood-frequency-analysis/blob/main/Flood-Frequency-Analysis.ipynb) |
| 03 | **Intensity–Duration–Frequency (IDF) Curves** (this one) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/idf-curves/blob/main/IDF-Curves.ipynb) |
| 04 | [Streamflow Analysis: Baseflow, Flow Duration Curve and Low Flows](https://github.com/hpmadival/streamflow-baseflow-fdc) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/streamflow-baseflow-fdc/blob/main/Streamflow-Baseflow-and-Flow-Duration.ipynb) |
| 05 | [Unit Hydrograph](https://github.com/hpmadival/unit-hydrograph) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/unit-hydrograph/blob/main/Unit-Hydrograph.ipynb) |
| 06 | [Runoff Estimation: SCS Curve Number and Rational Method](https://github.com/hpmadival/scs-cn-rational-method) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/scs-cn-rational-method/blob/main/SCS-CN-and-Rational-Method.ipynb) |
| 07 | [Evapotranspiration: FAO-56 Penman–Monteith and Hargreaves](https://github.com/hpmadival/evapotranspiration-fao56) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/evapotranspiration-fao56/blob/main/Evapotranspiration-FAO56.ipynb) |
| 08 | [Rainfall–Runoff Modelling with GR4J](https://github.com/hpmadival/gr4j-rainfall-runoff-model) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/gr4j-rainfall-runoff-model/blob/main/GR4J-Rainfall-Runoff-Model.ipynb) |
| 09 | [Flood Routing: Muskingum and Modified Puls](https://github.com/hpmadival/flood-routing-muskingum-puls) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/flood-routing-muskingum-puls/blob/main/Flood-Routing-Muskingum-and-Reservoir.ipynb) |
| 10 | [Pumping Test Analysis: Theis and Cooper–Jacob](https://github.com/hpmadival/pumping-test-analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/pumping-test-analysis/blob/main/Pumping-Test-Theis-and-Cooper-Jacob.ipynb) |
| 11 | [Drought (SPI) and Trend Analysis](https://github.com/hpmadival/drought-spi-trend-analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/drought-spi-trend-analysis/blob/main/Drought-SPI-and-Trend-Analysis.ipynb) |
| 12 | [Reservoir Sizing: Mass Curve and Sequent Peak](https://github.com/hpmadival/reservoir-sizing-sequent-peak) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/reservoir-sizing-sequent-peak/blob/main/Reservoir-Sizing-Mass-Curve-and-Sequent-Peak.ipynb) |

## Links

| What | Link |
|---|---|
| GitHub repository | https://github.com/hpmadival/idf-curves |
| Open in Colab | see the button at the top |
| Series index | https://github.com/hpmadival/hydrology-colab-notebooks |
| Website (GitHub Pages) | *add link here* |
| Video walkthrough | *add link here* |
| Paper or report | *add link here* |

## License

MIT — free to use, change and share for teaching and research.
