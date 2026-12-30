# Transaction Data: the New Fingerprint

What can a supermarket learn about you from your receipts? We took two years of purchases from 2,500 households and tried to find out, starting with no knowledge about the people.

**[Read the data story](https://jeromel05.github.io/ADA_project/)** · **[See the poster](Poster/ADA%20Poster.pdf)**

<p align="center">
  <img src="images/households.png" width="820" alt="Two scatter plots of 2,500 households. Drivers, smokers and drinkers, and new parents form separate groups.">
  <br>
  <em>Each dot is a household, placed by what it buys. Three groups stand out from the rest.</em>
</p>

Project for the Applied Data Analysis course at EPFL, 2019–2020, by Jérôme Lüscher, Yann Mentha, Daniel Pacheco and Raphaël Reis. This is a fork of the [team's repository](https://github.com/raphaelreiss/ADA_project).

## What we found

### Purchases sort people into groups

An algorithm that only saw shopping lists found four groups. We named them after what they buy most: drivers (777 households), smokers and drinkers (315), new parents (185) and everyone else (1,223).

The groups fit what we know about the people. Some households had given their age, which the algorithm never saw. "New parents" are most common at 25 to 34, and there are none from 55 on:

<p align="center">
  <img src="images/ages.png" width="820" alt="Bar charts with the share of each group by age. New parents peak at 25 to 34 and drop to zero from 55.">
  <br>
  <em>Share of households in each group, in percent, by age.</em>
</p>

### Shopping baskets tell stories

We linked items that are often bought together. Among 753 items, small groups appear that anyone would recognise:

<p align="center">
  <img src="images/baskets.png" width="820" alt="Six small networks of items bought together: pizza night, Halloween, holiday dinner, the car, spring cleaning and a cold.">
  <br>
  <em>Six groups from the network. The links come from the data, the titles from us.</em>
</p>

### Receipts reveal diets

We matched food items with the nutrition database of the US Department of Agriculture. This shows what each household eats on average, and which ones buy unusually large amounts of fat, sugar or cholesterol. Lower-income households bought food with slightly more cholesterol and fat.

## Explore the figures

- [Household groups in 3D](https://jeromel05.github.io/ADA_project/_media/kmeans_clusters.html)
- [Network of items bought together](https://jeromel05.github.io/ADA_project/_media/graph_commodities.html) (takes a moment to settle)
- [Households with unusual diets](https://jeromel05.github.io/ADA_project/_media/Outliers_detection.html)
- [Alcohol purchases of single households over time](https://jeromel05.github.io/ADA_project/_media/Alcohol_timeseries.html)

## How it works

1. **Clean:** read weights and volumes from free text such as `4PK/12 OZ`, and match shop items with nutrition data by name.
2. **Group households:** weight the items with TF-IDF, reduce them to a few themes with SVD, then cluster with k-means. Four groups gave the best silhouette score.
3. **Link items:** count how often two items share a basket, divide by the count of the more popular one, and keep the strongest links.
4. **Find unusual diets:** flag households far outside the usual range for a nutrient (interquartile range).

## Limits

- The group names are our interpretation. Buying nappies doesn't prove that someone is a new parent.
- Purchases are not consumption: people also eat elsewhere, and shop for others.
- Matching items by name makes mistakes, and some weights in the data look wrong, such as bananas sold by 40 pounds.
- We didn't check all the assumptions behind the income comparison, so treat it as a hint.

## Files

| Path | What |
|---|---|
| `src/TermProject.ipynb` | The main notebook: cleaning, nutrition, household groups |
| `src/Graph_of_commodities.ipynb` | The network of items |
| `src/Health/` | Matching items with nutrition data |
| `docs/` | The website with the data story |
| `Poster/` | The poster and its pictures |

The purchase data is "The Complete Journey" from [dunnhumby](https://www.dunnhumby.com/source-files/) and is not included here. To see the website on your own computer, run `python3 -m http.server -d docs` and open `http://localhost:8000`.

<p align="center">
  <a href="Poster/ADA%20Poster.pdf"><img src="images/poster.jpg" width="420" alt="Our poster, with sections on nutrition, household groups, alcohol and the network of items"></a>
</p>
