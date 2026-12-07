# How a Normative Z-Score Is Calculated

An interactive explainer for the normative z-score step of the fetal pHET analysis
(Heart Institute, FRIEND Lab).

Step through the calculation, or drag the case fetus anywhere in the plot and watch
the residual and z-score update:

1. Healthy controls across gestation
2. Fit the normative model on healthy controls only
3. Residual = observed volume − predicted volume
4. z = residual ÷ SD of the healthy control residuals

A toggle scores the same fetus against the overall mean volume instead of the growth
model, showing why gestational age has to be modelled.

## Note on the data

The points are simulated to show the geometry of the calculation. In the study the
model is `volume ~ GA + GA² + fetal sex + site`, fit on healthy controls only and
projected onto every fetus, across 114 regional volumes.

## Running it

No build step and no dependencies. Open `index.html` in a browser, or serve the
folder with any static host.
