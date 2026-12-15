# Expected Wins Above Replacement (xWAR)

**Riley D. Smith | Montana Technological University | STAT 453 | Fall 2026**

## Research question
How many batting runs should a hitter produce given their underlying hitting characteristics, and can those estimates help forecast future offensive production?

This project develops expected batting runs (xBat) using ridge regression and incorporates the estimate into FanGraphs WAR. It is an offensively adjusted valuation metric, not a complete projection of future WAR.

## Data and methods
- 2,156 MLB player-seasons from FanGraphs and Baseball Savant; minimum 200 PA per season.
- Training: 2021–2024 (1,447); validation: 2025 (348); independent test: 2026 (361).
- Compared linear regression, principal component regression, ridge regression and neural networks. The selected ridge model uses 29 predictors covering contact quality, plate discipline, batted-ball direction and sprint speed.
- The model was refitted on 2021–2025 for the independent same-season evaluation. Separate linear forecasting models used prior-season predictors to estimate next-season batting runs.

## Results
| Same-season estimation | Validation (2025) | Test (2026) |
|---|---:|---:|
| R² | 0.6564 | 0.6174 |
| RMSE | 10.5607 | 10.2315 |
| MAE | 8.2161 | 7.8925 |

Errors are batting runs per 600 PA. Ridge narrowly led the validation comparison (alpha = 37.2759).

| Independent next-season forecasting (263 matched players) | Correlation | RMSE |
|---|---:|---:|
| xBat | 0.4748 | 15.3281 |
| xwOBA | 0.4736 | 14.5843 |
| Actual batting runs | 0.4130 | 15.0601 |
| wRC+ | 0.4129 | 15.0557 |

Although xBat had slightly higher correlation, xwOBA had lower forecasting error. A paired bootstrap (10,000 resamples) estimated an RMSE difference (xBat minus xwOBA) of 0.7438 runs, with a 95% interval of [0.1615, 1.3257], conditional on the fitted models and matched players.

## Metric construction
`xBat = predicted batting runs per 600 PA × PA / 600`

`xWAR = (RAR − observed batting runs + xBat) / runs per win`

All non-batting WAR components and observed playing time are retained. xWAR is intended as a complementary player evaluation tool, not a replacement for fWAR.

## Limitations and next steps
Forecasts overestimated production by 4.37 runs per 600 PA on average. Error analysis identified age, calibration and possible park effects as areas for improvement. The historical forecasting analysis is retrospective because the specification was selected using 2025 validation data. The independent evaluation covers one season, and the consecutive-season PA cutoff may introduce selection bias. Future work would incorporate aging curves, park factors and reliability weighting, then evaluate on a new untouched season.

## Repository guide
- [Analysis notebook](xWAR_Analysis.ipynb): original modeling code organized into 17 sections.
- [Research report](Research_Report.docx): full methodology, results and discussion.
- [Presentation](Research_Presentation.pptx): project summary and visualizations.
- [Data sources and setup](DATA_SOURCES.md): required exports and reproduction instructions.
- [Python dependencies](requirements.txt).

The notebook is shared without saved outputs or raw data exports. Results above are reported in the original research report; the source files are required to reproduce them. No claim is made that xBat outperformed xwOBA in independent forecasting.
