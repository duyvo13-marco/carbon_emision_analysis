# carbon_emision_analysis

## Introduction
<img width="640" height="427" alt="image" src="https://github.com/user-attachments/assets/3a0348dc-c0c4-4fda-8741-5c376eaf704f" />
This report aims to analyze carbon emissions to examine the carbon footprint across various industries. We aim to identify sectors with the highest levels of emissions by analyzing them across countries and years, as well as to uncover trends.

## Data Overview
### Data structure
The dataset consists of 4 tables containing information regarding carbon emissions generated during the production of goods.
<img width="687" height="487" alt="image" src="https://github.com/user-attachments/assets/e5b3bbf9-8437-437e-976a-fe261d62cfc8" />

### Data Detail
#### Table 'product_emission'
Query
```sql
SELECT * FROM product_emissions
LIMIT 5;
```
Result

| id           | company_id | country_id | industry_group_id | year | product_name                                                    | weight_kg | carbon_footprint_pcf | upstream_percent_total_pcf | operations_percent_total_pcf | downstream_percent_total_pcf | 
| -----------: | ---------: | ---------: | ----------------: | ---: | --------------------------------------------------------------: | --------: | -------------------: | -------------------------: | ---------------------------: | ---------------------------: | 
| 10056-1-2014 | 82         | 28         | 2                 | 2014 | Frosted Flakes(R) Cereal                                        | 0.7485    | 2                    | 57.50                      | 30.00                        | 12.50                        | 
| 10056-1-2015 | 82         | 28         | 15                | 2015 | "Frosted Flakes, 23 oz, produced in Lancaster, PA (one carton)" | 0.7485    | 2                    | 57.50                      | 30.00                        | 12.50                        | 
| 10222-1-2013 | 83         | 28         | 8                 | 2013 | Office Chair                                                    | 20.68     | 73                   | 80.63                      | 17.36                        | 2.01                         | 
| 10261-1-2017 | 14         | 16         | 25                | 2017 | Multifunction Printers                                          | 110       | 1488                 | 30.65                      | 5.51                         | 63.84                        | 
| 10261-2-2017 | 14         | 16         | 25                | 2017 | Multifunction Printers                                          | 110       | 1818                 | 25.08                      | 4.51                         | 70.41                        | 


### Table 'Companies'
Query
```sql
SELECT * FROM companies
LIMIT 5;
```
Result

| id | company_name                  | 
| -: | ----------------------------: | 
| 1  | "Autodesk, Inc."              | 
| 2  | "Casio Computer Co., Ltd."    | 
| 3  | "Cisco Systems, Inc."         | 
| 4  | "CNX Coal Resources, LP"      | 
| 5  | "Coca-Cola Enterprises, Inc." | 

### Table 'countries'
Query
```sql
SELECT * FROM countries
LIMIT 5;
```
Result

| id | country_name | 
| -: | -----------: | 
| 1  | Australia    | 
| 2  | Belgium      | 
| 3  | Brazil       | 
| 4  | Canada       | 
| 5  | Chile        | 

### Table 'industry_groups'
Query
```sql
SELECT * FROM industry_groups
LIMIT 5;
```
Result
| id | industry_group                                                         | 
| -: | ---------------------------------------------------------------------: | 
| 1  | "Consumer Durables, Household and Personal Products"                   | 
| 2  | "Food, Beverage & Tobacco"                                             | 
| 3  | "Forest and Paper Products - Forestry, Timber, Pulp and Paper, Rubber" | 
| 4  | "Mining - Iron, Aluminum, Other Metals"                                | 
| 5  | "Pharmaceuticals, Biotechnology & Life Sciences"                       | 

### Which products contribute the most to carbon emissions?
Query
```sql
SELECT
	COUNT(id) AS 'Total observations',
	COUNT(DISTINCT product_name) AS 'Number of distinct product'
FROM product_emissions;
```
Result
| Total observations | Number of distinct product | 
| -----------------: | -------------------------: | 
| 1037               | 661                        | 
There are 1037 observations but there are only 661 products.

###
Query
```sql
SELECT
	product_name, ROUND(AVG(carbon_footprint_pcf),2) AS 'Avg. Carbon Footprint pcf'
FROM product_emissions
GROUP BY product_name
ORDER BY AVG(carbon_footprint_pcf) DESC
LIMIT 10;
```
Result
| product_name                                                                                                                       | Avg. Carbon Footprint pcf | 
| ---------------------------------------------------------------------------------------------------------------------------------: | ------------------------: | 
| Wind Turbine G128 5 Megawats                                                                                                       | 3718044.00                | 
| Wind Turbine G132 5 Megawats                                                                                                       | 3276187.00                | 
| Wind Turbine G114 2 Megawats                                                                                                       | 1532608.00                | 
| Wind Turbine G90 2 Megawats                                                                                                        | 1251625.00                | 
| Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.                                                                 | 191687.00                 | 
| Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall | 167000.00                 | 
| TCDE                                                                                                                               | 99075.00                  | 
| Mercedes-Benz GLE (GLE 500 4MATIC)                                                                                                 | 91000.00                  | 
| Mercedes-Benz S-Class (S 500)                                                                                                      | 85000.00                  | 
| Mercedes-Benz SL (SL 350)                                                                                                          | 72000.00                  | 

	Wind Turbine, Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit,  Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall TCDE, Mercedes-Benz GLE (GLE 500 4MATIC), Mercedes-Benz S-Class (S 500), Mercedes-Benz SL (SL 350) contribute the most to carbon emissions.
	
### What are the industry groups of these products?
Query
```sql
SELECT
	pe.product_name, ig.industry_group,
	ROUND(AVG(pe.carbon_footprint_pcf),2) AS 'Avg. Carbon Footprint pcf'
FROM product_emissions pe
JOIN industry_groups ig ON ig.id = pe.industry_group_id
GROUP BY pe.product_name
ORDER BY ROUND(AVG(pe.carbon_footprint_pcf),2) DESC
LIMIT 10;
```
Result
| product_name                                                                                                                       | industry_group                     | Avg. Carbon Footprint pcf | 
| ---------------------------------------------------------------------------------------------------------------------------------: | ---------------------------------: | ------------------------: | 
| Wind Turbine G128 5 Megawats                                                                                                       | Electrical Equipment and Machinery | 3718044.00                | 
| Wind Turbine G132 5 Megawats                                                                                                       | Electrical Equipment and Machinery | 3276187.00                | 
| Wind Turbine G114 2 Megawats                                                                                                       | Electrical Equipment and Machinery | 1532608.00                | 
| Wind Turbine G90 2 Megawats                                                                                                        | Electrical Equipment and Machinery | 1251625.00                | 
| Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.                                                                 | Automobiles & Components           | 191687.00                 | 
| Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall | Materials                          | 167000.00                 | 
| TCDE                                                                                                                               | Materials                          | 99075.00                  | 
| Mercedes-Benz GLE (GLE 500 4MATIC)                                                                                                 | Automobiles & Components           | 91000.00                  | 
| Mercedes-Benz S-Class (S 500)                                                                                                      | Automobiles & Components           | 85000.00                  | 
| Mercedes-Benz SL (SL 350)                                                                                                          | Automobiles & Components           | 72000.00                  | 

	the industry groups of products contribute the most to carbon emissions are Electrical Equipment and Machinery, Automobiles & Components, Automobiles & Components.
### What are the industries with the highest contribution to carbon emissions?
Query
```sql
SELECT
	pe.product_name, ig.industry_group,
	ROUND(SUM(pe.carbon_footprint_pcf),2) AS 'Avg. Carbon Footprint pcf'
FROM product_emissions pe
JOIN industry_groups ig ON ig.id = pe.industry_group_id
GROUP BY pe.product_name
ORDER BY ROUND(SUM(pe.carbon_footprint_pcf),2) DESC
LIMIT 10;
```
Result
| product_name                                                                                                                       | industry_group                     | Avg. Carbon Footprint pcf | 
| ---------------------------------------------------------------------------------------------------------------------------------: | ---------------------------------: | ------------------------: | 
| Wind Turbine G128 5 Megawats                                                                                                       | Electrical Equipment and Machinery | 3718044.00                | 
| Wind Turbine G132 5 Megawats                                                                                                       | Electrical Equipment and Machinery | 3276187.00                | 
| Wind Turbine G114 2 Megawats                                                                                                       | Electrical Equipment and Machinery | 1532608.00                | 
| Wind Turbine G90 2 Megawats                                                                                                        | Electrical Equipment and Machinery | 1251625.00                | 
| TCDE                                                                                                                               | Materials                          | 198150.00                 | 
| Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.                                                                 | Automobiles & Components           | 191687.00                 | 
| Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall | Materials                          | 167000.00                 | 
| Electric Motor                                                                                                                     | Capital Goods                      | 160655.00                 | 
| Audi A6                                                                                                                            | Automobiles & Components           | 111282.00                 | 
| Average of all GM vehicles produced and used in the 10 year life-cycle.                                                            | Automobiles & Components           | 100621.00                 | 

	The industries with the highest contribution to carbon emissions are Electrical Equipment and Machinery, Materials, Automobiles & Components, Capital Goods, Automobiles & Components.   	
### What are the companies with the highest contribution to carbon emissions?
Query
```sql
SELECT
	pe.product_name, co.company_name,
	ROUND(SUM(pe.carbon_footprint_pcf),2) AS 'Sum. Carbon Footprint pcf'
FROM product_emissions pe
JOIN companies co ON co.id = pe.industry_group_id
GROUP BY pe.product_name
ORDER BY ROUND(SUM(pe.carbon_footprint_pcf),2) DESC
LIMIT 10;
```
Result
| product_name                                                                                                                       | company_name                            | Sum. Carbon Footprint pcf | 
| ---------------------------------------------------------------------------------------------------------------------------------: | --------------------------------------: | ------------------------: | 
| Wind Turbine G128 5 Megawats                                                                                                       | "Interface, Inc."                       | 3718044.00                | 
| Wind Turbine G132 5 Megawats                                                                                                       | "Interface, Inc."                       | 3276187.00                | 
| Wind Turbine G114 2 Megawats                                                                                                       | "Interface, Inc."                       | 1532608.00                | 
| Wind Turbine G90 2 Megawats                                                                                                        | "Interface, Inc."                       | 1251625.00                | 
| TCDE                                                                                                                               | "Osaka Gas Co., Ltd."                   | 198150.00                 | 
| Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.                                                                 | "Daikin Industries, Ltd."               | 191687.00                 | 
| Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall | "Osaka Gas Co., Ltd."                   | 167000.00                 | 
| Electric Motor                                                                                                                     | "Elitegroup computer systems co., Ltd." | 160655.00                 | 
| Audi A6                                                                                                                            | "Daikin Industries, Ltd."               | 111282.00                 | 
| Average of all GM vehicles produced and used in the 10 year life-cycle.                                                            | "Daikin Industries, Ltd."               | 100621.00                 | 

	The companies with the highest contribution to carbon emissions are Interface, Inc., Osaka Gas Co., Ltd, Daikin Industries, Ltd., Osaka Gas Co., Ltd., Elitegroup computer systems co., Ltd.
### What are the countries with the highest contribution to carbon emissions?
Query
```sql
SELECT
	pe.product_name, cou.country_name,
	ROUND(SUM(pe.carbon_footprint_pcf),2) AS 'Sum. Carbon Footprint pcf'
FROM product_emissions pe
JOIN countries cou ON cou.id = pe.industry_group_id
GROUP BY pe.product_name
ORDER BY ROUND(SUM(pe.carbon_footprint_pcf),2) DESC
LIMIT 10;
```
Result
| product_name                                                                                                                       | country_name | Sum. Carbon Footprint pcf | 
| ---------------------------------------------------------------------------------------------------------------------------------: | -----------: | ------------------------: | 
| Wind Turbine G128 5 Megawats                                                                                                       | Indonesia    | 3718044.00                | 
| Wind Turbine G132 5 Megawats                                                                                                       | Indonesia    | 3276187.00                | 
| Wind Turbine G114 2 Megawats                                                                                                       | Indonesia    | 1532608.00                | 
| Wind Turbine G90 2 Megawats                                                                                                        | Indonesia    | 1251625.00                | 
| TCDE                                                                                                                               | Malaysia     | 198150.00                 | 
| Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.                                                                 | Colombia     | 191687.00                 | 
| Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall | Malaysia     | 167000.00                 | 
| Electric Motor                                                                                                                     | Finland      | 160655.00                 | 
| Audi A6                                                                                                                            | Colombia     | 111282.00                 | 
| Average of all GM vehicles produced and used in the 10 year life-cycle.                                                            | Colombia     | 100621.00                 | 

	The countries with the highest contribution to carbon emission are Indonesia, Malaysia, Colombia, Finland.
### What is the trend of carbon footprints (PCFs) over the years?
Query
```sql
SELECT
	pe.year,
	ROUND(SUM(pe.carbon_footprint_pcf),2) AS total_pcf
FROM product_emissions pe
GROUP BY pe.year
ORDER BY pe.year;
```
Result
| year | total_pcf   | 
| ---: | ----------: | 
| 2013 | 503857.00   | 
| 2014 | 624226.00   | 
| 2015 | 10840415.00 | 
| 2016 | 1640182.00  | 
| 2017 | 340271.00   | 

### Which industry groups has demonstrated the most notable decrease in carbon footprints (PCFs) over time?
Query
```sql
SELECT
	ig.industry_group, pe.year,
	ROUND(SUM(pe.carbon_footprint_pcf),2) AS 'Sum. Carbon Footprint pcf'
FROM product_emissions pe
JOIN industry_groups ig ON ig.id = pe.industry_group_id
GROUP BY ig.id, year
ORDER BY ig.id, year;
```
Rsult
| industry_group                                                         | year | Sum. Carbon Footprint pcf | 
| ---------------------------------------------------------------------: | ---: | ------------------------: | 
| "Consumer Durables, Household and Personal Products"                   | 2015 | 931.00                    | 
| "Food, Beverage & Tobacco"                                             | 2013 | 4995.00                   | 
| "Food, Beverage & Tobacco"                                             | 2014 | 2685.00                   | 
| "Food, Beverage & Tobacco"                                             | 2015 | 0.00                      | 
| "Food, Beverage & Tobacco"                                             | 2016 | 100289.00                 | 
| "Food, Beverage & Tobacco"                                             | 2017 | 3162.00                   | 
| "Forest and Paper Products - Forestry, Timber, Pulp and Paper, Rubber" | 2015 | 8909.00                   | 
| "Mining - Iron, Aluminum, Other Metals"                                | 2015 | 8181.00                   | 
| "Pharmaceuticals, Biotechnology & Life Sciences"                       | 2013 | 32271.00                  | 
| "Pharmaceuticals, Biotechnology & Life Sciences"                       | 2014 | 40215.00                  | 
| "Textiles, Apparel, Footwear and Luxury Goods"                         | 2015 | 387.00                    | 
| Automobiles & Components                                               | 2013 | 130189.00                 | 
| Automobiles & Components                                               | 2014 | 230015.00                 | 
| Automobiles & Components                                               | 2015 | 817227.00                 | 
| Automobiles & Components                                               | 2016 | 1404833.00                | 
| Capital Goods                                                          | 2013 | 60190.00                  | 
| Capital Goods                                                          | 2014 | 93699.00                  | 
| Capital Goods                                                          | 2015 | 3505.00                   | 
| Capital Goods                                                          | 2016 | 6369.00                   | 
| Capital Goods                                                          | 2017 | 94949.00                  | 
| Chemicals                                                              | 2015 | 62369.00                  | 
| Commercial & Professional Services                                     | 2013 | 1157.00                   | 
| Commercial & Professional Services                                     | 2014 | 477.00                    | 
| Commercial & Professional Services                                     | 2016 | 2890.00                   | 
| Commercial & Professional Services                                     | 2017 | 741.00                    | 
| Consumer Durables & Apparel                                            | 2013 | 2867.00                   | 
| Consumer Durables & Apparel                                            | 2014 | 3280.00                   | 
| Consumer Durables & Apparel                                            | 2016 | 1162.00                   | 
| Containers & Packaging                                                 | 2015 | 2988.00                   | 
| Electrical Equipment and Machinery                                     | 2015 | 9801558.00                | 
| Energy                                                                 | 2013 | 750.00                    | 
| Energy                                                                 | 2016 | 10024.00                  | 
| Food & Beverage Processing                                             | 2015 | 141.00                    | 
| Food & Staples Retailing                                               | 2014 | 773.00                    | 
| Food & Staples Retailing                                               | 2015 | 706.00                    | 
| Food & Staples Retailing                                               | 2016 | 2.00                      | 
| Gas Utilities                                                          | 2015 | 122.00                    | 
| Household & Personal Products                                          | 2013 | 0.00                      | 
| Materials                                                              | 2013 | 200513.00                 | 
| Materials                                                              | 2014 | 75678.00                  | 
| Materials                                                              | 2016 | 88267.00                  | 
| Materials                                                              | 2017 | 213137.00                 | 
| Media                                                                  | 2013 | 9645.00                   | 
| Media                                                                  | 2014 | 9645.00                   | 
| Media                                                                  | 2015 | 1919.00                   | 
| Media                                                                  | 2016 | 1808.00                   | 
| Retailing                                                              | 2014 | 19.00                     | 
| Retailing                                                              | 2015 | 11.00                     | 
| Semiconductors & Semiconductor Equipment                               | 2014 | 50.00                     | 
| Semiconductors & Semiconductor Equipment                               | 2016 | 4.00                      | 
| Semiconductors & Semiconductors Equipment                              | 2015 | 3.00                      | 
| Software & Services                                                    | 2013 | 6.00                      | 
| Software & Services                                                    | 2014 | 146.00                    | 
| Software & Services                                                    | 2015 | 22856.00                  | 
| Software & Services                                                    | 2016 | 22846.00                  | 
| Software & Services                                                    | 2017 | 690.00                    | 
| Technology Hardware & Equipment                                        | 2013 | 61100.00                  | 
| Technology Hardware & Equipment                                        | 2014 | 167361.00                 | 
| Technology Hardware & Equipment                                        | 2015 | 106157.00                 | 
| Technology Hardware & Equipment                                        | 2016 | 1566.00                   | 
| Technology Hardware & Equipment                                        | 2017 | 27592.00                  | 
| Telecommunication Services                                             | 2013 | 52.00                     | 
| Telecommunication Services                                             | 2014 | 183.00                    | 
| Telecommunication Services                                             | 2015 | 183.00                    | 
| Tires                                                                  | 2015 | 2022.00                   | 
| Tobacco                                                                | 2015 | 1.00                      | 
| Trading Companies & Distributors and Commercial Services & Supplies    | 2015 | 239.00                    | 
| Utilities                                                              | 2013 | 122.00                    | 
| Utilities                                                              | 2016 | 122.00                    | 
