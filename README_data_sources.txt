
README — Combined Country-Year Socioeconomic & Environmental Dataset
====================================================================

This dataset was constructed by programmatically downloading and merging data
from Our World in Data (OWID) and the World Bank. Each row represents a unique
country-year observation, identified by country name, ISO 3166-1 alpha-3 code,
and year. Each column corresponds to a distinct indicator.

--------------------------------------------------------------------
STRUCTURE
--------------------------------------------------------------------
Rows:
- Country × Year

Key columns:
- country     : Country or territory name
- iso_code    : ISO 3166-1 alpha-3 country code
- year        : Calendar year

All other columns are indicators described below.

--------------------------------------------------------------------
INDICATORS, MEANINGS, AND SOURCES
--------------------------------------------------------------------

1. life_expectancy
   Meaning:
   Average number of years a newborn is expected to live if current mortality
   rates persist.
   Source:
   Human Mortality Database, United Nations (via Our World in Data)
   Citation:
   Our World in Data — “Life expectancy at birth”
   https://ourworldindata.org/grapher/life-expectancy-hmd-unwpp

2. share_population_urban
   Meaning:
   Percentage of the population living in urban areas.
   Source:
   United Nations, World Bank (via Our World in Data)
   Citation:
   Our World in Data — “Urban population (% of total population)”
   https://ourworldindata.org/grapher/share-of-population-urban

3. gdp_per_capita
   Meaning:
   Gross Domestic Product per person, adjusted for inflation and purchasing
   power parity.
   Source:
   World Bank (via Our World in Data)
   Citation:
   Our World in Data — “GDP per capita”
   https://ourworldindata.org/grapher/gdp-per-capita-worldbank

4. internet_users_total
   Meaning:
   Total number of individuals using the internet.
   Source:
   International Telecommunication Union (via Our World in Data)
   Citation:
   Our World in Data — “Number of internet users”
   https://ourworldindata.org/grapher/number-of-internet-users

5. pm25_annual_mean
   Meaning:
   Population-weighted annual mean concentration of PM2.5 air pollution
   (micrograms per cubic meter).
   Source:
   Global Burden of Disease (via Our World in Data)
   Citation:
   Our World in Data — “PM2.5 air pollution”
   https://ourworldindata.org/grapher/average-exposure-pm25-pollution

6. annual_temperature_anomaly
   Meaning:
   Deviation of annual average temperature from a long-term baseline.
   Source:
   Met Office Hadley Centre, NOAA (via Our World in Data)
   Citation:
   Our World in Data — “Annual temperature anomalies”
   https://ourworldindata.org/grapher/annual-temperature-anomalies

7. broadband_penetration
   Meaning:
   Fixed broadband subscriptions per 100 people.
   Source:
   International Telecommunication Union (via Our World in Data)
   Citation:
   Our World in Data — “Broadband subscriptions”
   https://ourworldindata.org/grapher/broadband-penetration-by-country

8. gini_index
   Meaning:
   Measure of income inequality (0 = perfect equality, 100 = perfect inequality).
   Source:
   World Bank, LIS (via Our World in Data)
   Citation:
   Our World in Data — “Economic inequality (Gini index)”
   https://ourworldindata.org/grapher/economic-inequality-gini-index

9. happiness_cantril
   Meaning:
   Average self-reported life satisfaction score (Cantril Ladder, 0–10).
   Source:
   Gallup World Poll (via Our World in Data)
   Citation:
   Our World in Data — “Happiness (Cantril Ladder)”
   https://ourworldindata.org/grapher/happiness-cantril-ladder

10. refugee_population_origin
    Meaning:
    Number of refugees originating from a given country.
    Source:
    UNHCR (via Our World in Data)
    Citation:
    Our World in Data — “Refugee population by country of origin”
    https://ourworldindata.org/grapher/refugee-population-by-country-or-territory-of-origin

11. unemployment_rate
    Meaning:
    Percentage of the labor force that is unemployed.
    Source:
    International Labour Organization (via Our World in Data)
    Citation:
    Our World in Data — “Unemployment rate”
    https://ourworldindata.org/grapher/unemployment-rate

12. one_person_households
    Meaning:
    Share of households consisting of one person.
    Source:
    National statistical offices, Eurostat (via Our World in Data)
    Citation:
    Our World in Data — “One-person households”
    https://ourworldindata.org/grapher/one-person-households

13. antidepressants_per_capita
    Meaning:
    Average number of antidepressant doses consumed per person per year.
    Source:
    OECD (via Our World in Data)
    Citation:
    Our World in Data — “Antidepressant consumption”
    https://ourworldindata.org/grapher/antidepressants-per-capita

14. mobile_subs_per_100
    Meaning:
    Mobile cellular subscriptions per 100 people.
    Source:
    International Telecommunication Union (via Our World in Data)
    Citation:
    Our World in Data — “Mobile cellular subscriptions”
    https://ourworldindata.org/grapher/mobile-cellular-subscriptions-per-100-people

15. cpi_inflation
    Meaning:
    Annual percentage change in consumer prices.
    Source:
    World Bank (via Our World in Data)
    Citation:
    Our World in Data — “Inflation, consumer prices”
    https://ourworldindata.org/grapher/inflation-of-consumer-prices

16. youth_not_in_education_employment_training
    Meaning:
    Percentage of young people not in education, employment, or training (NEET).
    Source:
    International Labour Organization, OECD (via Our World in Data)
    Citation:
    Our World in Data — “Youth not in education, employment or training”
    https://ourworldindata.org/grapher/youth-not-in-education-employment-training

17. alcohol_consumption_litres_per_capita
    Meaning:
    Average annual alcohol consumption per adult (liters of pure alcohol).
    Source:
    World Health Organization (via Our World in Data)
    Citation:
    Our World in Data — “Alcohol consumption per capita”
    https://ourworldindata.org/grapher/total-alcohol-consumption-per-capita-litres-of-pure-alcohol

18. share_men_smoking
    Meaning:
    Percentage of adult men who smoke tobacco.
    Source:
    World Health Organization (via Our World in Data)
    Citation:
    Our World in Data — “Share of men who smoke”
    https://ourworldindata.org/grapher/share-of-men-who-are-smoking

19. pv_per_rnk
    Meaning:
    Political Stability and Absence of Violence/Terrorism percentile rank.
    Higher values indicate better political stability.
    Source:
    World Bank — Worldwide Governance Indicators (WGI)
    Citation:
    World Bank (2023). Worldwide Governance Indicators.
    Indicator code: PV.PER.RNK
    https://data.worldbank.org/indicator/PV.PER.RNK

--------------------------------------------------------------------
LICENSE & ATTRIBUTION
--------------------------------------------------------------------
OWID data and visualizations are licensed under Creative Commons BY 4.0.
World Bank data is open-access under the World Bank Data License.

When using this dataset, you must cite:
- Our World in Data (https://ourworldindata.org)
- World Bank Worldwide Governance Indicators

--------------------------------------------------------------------
END OF README
--------------------------------------------------------------------
