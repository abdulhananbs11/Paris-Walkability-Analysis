# Paris Walkability Analysis

In this project, the presence of essential services in Paris is visualised. However, the aim of this project was to analyze how close do these essential services are from the centre of the city.
For this purpose, we analyse only the largest and the smallest arrondissement of Paris (by population).

# Datasets

Two datasets were used from the official website of open source datasets concerning the city of Paris; [Official Website](https://opendata.paris.fr/pages/home/)

The first dataset contains information about the presence of municipal services in Paris ((parks, pools, libraries, etc.), categorized by type); [Lieux municipaux](https://opendata.paris.fr/explore/assets/lieux-municipaux/)

The second dataset contains information about Paris's arrondissements, including their polygon boundaries; [Arrondissements](https://opendata.paris.fr/explore/assets/arrondissements/)

# Approach
# Data Cleaning

The Lieux municipaux dataset contained some services in areas surrounding Paris as well, which were not included in our analysis. Similarly some services that are not essential and not necessary for living comfortably were removed and not included in our analysis. From the Arrondissements dataset, we used the name of arrondissements to map them on postal codes in Lieux municipaux dataset.

# Data Analysis

1. Visualizing the presence of municipal services in Paris:
![Paris municipal services map](Maps/Map1.png)

For this project, our analysis only concerns the 15th and 1st arrondissement of Paris. The 15th is the largest arrondissement of Paris by population and the 1st is the smallest arrondissement of Paris by population. The purpose of only selecting these two arrondissements was to analyze how population influences the presence of these services, and how comfortably the residents of these two arrondissements can access these services by walking.

We visualize a boundary and calculate the centre of these arrondissements. Then we calculate the walking distance of services such as Healthcare, Education and Leisure from the centre.

2. Calculating the walking distance of Healthcare, Education and Leisure services from the centre of the 15th arrondissement;

Healthcare:
![Paris 15 healthcare services map](Maps/Map7.png)

Education:
![Paris 15 healthcare services map](Maps/Map9.png)

Lesiure:
![Paris 15 healthcare services map](Maps/Map8.png)

3. Calculating the walking distance of Healthcare, Education and Leisure services from the centre of the 1st arrondissement;

Healthcare:
![Paris 1 healthcare services map](Maps/Map11.png)

Education:
![Paris 1 healthcare services map](Maps/Map13.png)

Lesiure:
![Paris 1 healthcare services map](Maps/Map12.png)


