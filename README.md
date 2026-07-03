# Crop Yield & Climate Analysis Pipeline

### Dashboard Link : https://app.powerbi.com/links/FXhQADLQC6?ctid=5c5713d0-1ced-4fe1-90ad-30e113d43db8&pbi_source=linkShare

## Problem Statement

This dashboard helps understand how rainfall, temperature, humidity, and crop yield are related across different locations, crops, and seasons in Karnataka's agricultural regions between 2004 and 2019. Through year-wise, location-wise, crop-wise, and season-wise breakdowns, it helps identify which regions and crops are most sensitive to weather conditions, and which seasons deliver the best yields. This allows stakeholders to plan irrigation, crop selection, and resource allocation more effectively.

Since Rabi season shows the highest average yield (24,916.97) compared to Kharif (20,184.69) and Zaid (21,995.53), while rainfall stays fairly similar across seasons (~2,790–2,823 mm), factors other than rainfall alone appear to drive yield differences across seasons.

Also, since Bangalore records the highest average rainfall (3,494.96 mm) among all 11 locations while Mysuru records the lowest (2,618.25 mm), there is a clear geographic variation that can be used for irrigation planning.

### Steps followed

- Step 1 : Created an S3 Bucket named "pbi.project" in AWS and loaded the dataset (data_season.csv, 3,158 records across 12 columns — Year, Location, Area, Rainfall, Temperature, Soil type, Irrigation, Yields, Humidity, Crops, Price, and Season) into it.
- Step 2 : Created a Role named "powerbi-role" in AWS.
- Step 3 : Created an integration object in Snowflake to establish a connection between Snowflake and AWS. Once the Snowflake integration code was run, the EXTERNAL_ID (Snowflake) and USER_ARN (Snowflake) values were copied into AWS, and the Trust Relationship code for the IAM role in AWS was updated with these values to complete the connection.
- Step 4 : Loaded data into Snowflake:

  (i) Created a database (PBI_database) and a stage object (PowerBI.PBI_Data), then copied data from the database to the stage (pbi_stage).

- Step 5 : Performed data profiling and data transformation directly in Snowflake. Added two new calculated columns:

  (1) Year_Group

  (2) Rainfall_Group

  Categorized the Rainfall column as:

  (i) 255 – 1200 → 'low'

  (ii) 1200 – 2800 → 'medium'

  (iii) 2800 – 4103 → 'high'

  Similarly, categorized the Year column as:

  (i) 2004 – 2009 → 'y1'

  (ii) 2010 – 2015 → 'y2'

  (iii) 2016 – 2019 → 'y3'

- Step 6 : Imported the transformed data from Snowflake into Power BI to build the season-wise data analysis report.
- Step 7 : Created Rainfall, Temperature, Humidity, and Yield Analysis pages in Power BI, each broken down by Season, Crop, Location, and Year.
- Step 8 : In the report view, under the view tab, theme was selected.
- Step 9 : On each page, a shape with a text title (e.g. "Rainfall Analysis", "Temperature Analysis", "Humidity Analysis", "Yield Analysis") was added at the top using the insert tab to clearly label the page.
- Step 10 : On each of the four pages, four bar chart visuals were added, breaking down the metric by:

  (a) Year

  (b) Location

  (c) Crops

  (d) Season

- Step 11 : Each bar chart was configured to aggregate its measure using AVERAGE (not SUM), so that the visuals show "Average Rainfall by Year", "Average Temperature by Location", "Average Humidity by Crops", "Average Yield by Season", etc., giving a fair per-record comparison rather than inflated totals for categories with more records.
- Step 12 : Bar charts were sorted so that the highest-value category appears first, making it easy to immediately spot the top-performing/highest-value Year, Location, Crop, or Season for each metric.
- Step 13 : The four pages together let a user compare, side by side, how the same category (say, a Location or a Crop) behaves across all four metrics — rainfall received, temperature, humidity, and resulting yield.
- Step 14 : The report was then published to Power BI Service.


# Insights

A four-page report was created on Power BI Desktop covering Rainfall, Temperature, Humidity, and Yield Analysis, and it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Dataset Overview

   Total Records = 3,158

   Years covered = 2004 to 2019 (16 years)

   Locations = 11 (Mangalore, Kodagu, Kasaragodu, Raichur, Gulbarga, Madikeri, Hassan, Mysuru, Chikmangaluru, Bangalore, Davangere)

   Crops = 13 (Coconut, Cocoa, Coffee, Cardamum, Pepper, Arecanut, Ginger, Tea, Paddy, Groundnut, Blackgram, Cashew, Cotton)

   Seasons = 3 (Kharif, Rabi, Zaid)

   Irrigation types = 3 (Drip, Basin, Spray)

### [2] Overall Averages (across all records)

    a) Average Rainfall - 2,813.13 mm
    b) Average Temperature - 65.89
    c) Average Humidity - 55.58 %
    d) Average Yield - 23,258.98

### [3] Average Rainfall by Location (highest to lowest)

    a) Bangalore - 3,494.96 mm
    b) Raichur - 2,934.39 mm
    c) Kasaragodu - 2,906.10 mm
    d) Mangalore - 2,882.78 mm
    e) Chikmangaluru - 2,842.58 mm
    f) Hassan - 2,807.79 mm
    g) Gulbarga - 2,801.89 mm
    h) Kodagu - 2,749.37 mm
    i) Davangere - 2,726.40 mm
    j) Madikeri - 2,708.29 mm
    k) Mysuru - 2,618.25 mm

        thus, Bangalore receives the highest average rainfall while Mysuru receives the lowest.

### [4] Average Yield by Crop (highest to lowest)

    a) Cotton - 51,246.86
    b) Coconut - 34,211.07
    c) Ginger - 26,344.12
    d) Tea - 22,776.75
    e) Blackgram - 15,880.41
    f) Coffee - 12,636.54
    g) Pepper - 11,301.27
    h) Paddy - 10,061.33
    i) Groundnut - 9,250.67
    j) Arecanut - 8,842.21
    k) Cardamum - 7,319.37
    l) Cashew - 2,598.49
    m) Cocoa - 1,429.58

        thus, Cotton delivers by far the highest average yield among all crops, while Cocoa delivers the lowest.

### [5] Average Yield by Season

    a) Rabi - 24,916.97
    b) Zaid - 21,995.53
    c) Kharif - 20,184.69

        thus, Rabi season records the highest average yield, followed by Zaid and then Kharif.

### [6] Average Rainfall by Season

    a) Rabi - 2,822.78 mm
    b) Kharif - 2,815.54 mm
    c) Zaid - 2,790.53 mm

        thus, rainfall is fairly consistent across all three seasons, so the yield difference between seasons is likely driven more by crop mix and temperature/humidity conditions than by rainfall alone.

### [7] Average Yield by Year (highest to lowest)

    a) 2008 - 28,671.75
    b) 2018 - 27,213.44
    c) 2014 - 27,787.24
    d) 2009 - 25,658.70
    e) 2013 - 24,544.38
    f) 2010 - 24,723.50
    (remaining years range between roughly 16,398 and 23,013)

        thus, 2008 recorded the highest average yield across the 16-year period, while 2012 recorded the lowest (16,398.22).

These averages will change if different visual filters will be applied.

### Data Quality Note

Data profiling was performed in Snowflake (Step 5) rather than in Power Query. Only the "Soil type" column had missing values (58 rows, under 2% of the dataset); all numeric fields used in the visuals (Rainfall, Temperature, Humidity, Yields) were complete with no nulls, so no exclusions were needed for the Average calculations shown above.
