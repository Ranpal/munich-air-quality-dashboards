# Munich air quality dashboards

Small follow-up to [munich-air-quality-temperature](https://github.com/Ranpal/munich-air-quality-temperature): SQL queries and two dashboards (Power BI, Tableau Public) on the same data.

## Question
Does NO2 in Munich differ between traffic and background stations, between weekdays and weekends, and across temperature bands (2025)?

## Dashboards
- Tableau Public: [Munich air quality: NO2 and PM10, 2025](https://public.tableau.com/app/profile/surendra.ranpal/viz/MunichairqualityNO2andPM102025/Munichairquality2025)
- Power BI: `munich_air_quality.pbix` (Power BI reports are not published online; see screenshot)

![Power BI report](powerbi_report.png)
![Tableau dashboard](tableau_dashboard.png)

Both dashboards show: mean value by station, daily values over time, and daily temperature against value, with filters for pollutant and station type. NO2 is selected by default. In the Power BI scatter, each day has one point per station type. In the Tableau scatter, each day has one point (mean of the selected stations).

## Data
- Air quality: Umweltbundesamt (UBA) Luftdaten API, hourly NO2 and PM10, 2025, four Munich stations. Source: "Umweltbundesamt mit Daten der Messnetze der Länder und des Bundes". Licence: Datenlizenz Deutschland – Namensnennung – Version 2.0 (as listed in the catalogue record for the API).
- Temperature: Deutscher Wetterdienst (DWD), station München-Stadt (03379), hourly. Licence: CC BY 4.0. Datenbasis: Deutscher Wetterdienst, eigene Bearbeitung.
- Stations: Landshuter Allee and Stachus (Verkehr, traffic); Lothstraße and Allach (Hintergrund, background). Allach has no PM10 data.
- The data was downloaded, cleaned and stored in a SQLite database in the first project. The database file is not stored here.

## Files
- `sql/queries.sql`: four SQL queries (JOIN, GROUP BY, CASE WHEN, LEFT JOIN)
- `daily_station.csv`: daily means per station and pollutant, exported by query 4 (2555 rows)
- `munich_air_quality.pbix`: Power BI report
- `powerbi_report.png`, `tableau_dashboard.png`: screenshots

## How to reproduce
1. Build the database by running all cells of `01_station_metadata.ipynb` in the first project (internet needed).
2. Run the queries in `sql/queries.sql` on `munich_air_temp.db`. Export query 4 as `daily_station.csv`.
3. Open the CSV in Power BI Desktop or Tableau Public and rebuild the views: bar chart by station, line chart over time, scatter of temperature against value, with filters for pollutant and station type. Use the average, not the sum, of the daily means.

## Findings (2025)
- **Station type:** mean NO2 was 31.1 µg/m³ at the traffic stations and 17.4 µg/m³ at the background stations (query 1).
- **Weekdays and weekends:** NO2 was lower on weekends at both types. Traffic: 32.6 (weekdays) vs 27.4 (weekends). Background: 18.3 vs 15.1. In relative terms the drop is about 16 to 17% at both types (query 2).
- **Temperature bands:** mean NO2 was 28.2 µg/m³ below 5 °C, 24.6 between 5 and 15 °C, and 20.5 at 15 °C and above (query 3). The band limits are simple cut-offs I chose, not a standard.
- **Day-to-day view:** in the dashboards, the scatter of daily mean NO2 against daily mean temperature is widely scattered. In the first project, the daily correlation was about -0.3.

These are descriptive comparisons. No significance tests were done, and the reasons for the differences were not tested.

## Checks
- Row counts in query 2 match the calendar (261 weekdays and 104 weekend days in 2025, times 24 hours and 2 stations per type).
- The three temperature bands in query 3 add up to 34,752 rows (35,040 NO2 hours minus 288 without temperature).
- The bar chart agrees with the station means of the first project (checked by eye).

## Limitations
- One year (2025) and one temperature station for all four air quality stations.
- Weekdays follow the UBA calendar date. The UBA time zone is assumed to be a fixed CET (see the first project), so values near midnight may fall on the neighbouring day. Public holidays are counted as weekdays.
- Allach has no PM10 data, and 72 hours of temperature are missing (not filled).
- Daily means mix hours with different traffic and weather conditions. Colder periods also coincide with winter, heating and weather situations, which were not separated.
- Associations, not causes.
- The Tableau Public dashboard and its data are public.

## AI assistance
AI assistance (Claude) was used for learning and debugging. It provided query frames and step-by-step guidance. I completed and corrected the SQL queries, built both dashboards, and checked the results against the first project.

