# [wine visualization.md](https://github.com/user-attachments/files/35900045/wine.visualization.md)
# Visualizing Wine Chemistry

A simple data visualization project: what makes three Italian wine cultivars different? Built with Python, pandas, matplotlib and seaborn on the classic Wine dataset (178 wines, 13 chemical measurements).

📓 Code and step-by-step notes: [`wine_visualization.ipynb`](wine_visualization.ipynb)

## Key findings
- The three cultivars have clearly different chemical signatures.
- **Cultivar 1:** high alcohol, flavanoids and especially proline.
- **Cultivar 2:** low alcohol, light color and low proline.
- **Cultivar 3:** low flavanoids, dark color and high malic acid.

## 1. How many wines per cultivar?
The groups are fairly balanced (59, 71 and 48 wines).

![Wines per cultivar](images/01_counts.png)

## 2. How do key measurements differ?
Cultivar 1 has the highest alcohol and proline, Cultivar 3 has by far the lowest flavanoids and the darkest color, and Cultivar 2 is the lightest and lowest in alcohol.

![Boxplots of key measurements](images/02_boxplots.png)

## 3. Do two measurements together separate the cultivars?
Yes. Pairs of measurements separate the groups much better than any single one: Cultivar 3 stands out by low flavanoids, and Cultivar 1 by high proline.

![Scatterplots](images/03_scatterplots.png)

## 4. Which measurements are related?
Total phenols and flavanoids move together very strongly (about 0.86), and hue falls as malic acid and color intensity rise. Many measurements overlap in the information they carry.

![Correlation heatmap](images/04_correlation.png)

## 5. A chemical profile for each cultivar
Each measurement is converted to a z-score (standard deviations from the overall average) so different units can be compared. Red is above average, blue is below.

![Cultivar profiles](images/05_cultivar_profiles.png)

## Limitations
Only 178 wines from one region. The charts show visual patterns and associations, not statistical tests or causes.

## Run it
```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook wine_visualization.ipynb
```
The dataset ships with scikit-learn, so no download is needed.

*Reference: Forina, M. et al. Wine dataset, UCI Machine Learning Repository.*
