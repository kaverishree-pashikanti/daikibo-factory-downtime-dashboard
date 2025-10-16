# daikibo-factory-downtime-dashboard
This project analyzes machine telemetry data from four Daikibo Industrial factories to identify where machines experienced the most downtime in May 2021.


 Daikibo Factory Downtime Dashboard

This project analyzes machine telemetry data from four Daikibo Industrial factories to identify where machines experienced the most downtime in May 2021.

---

Project Overview

Daikibo Industrials collected telemetry messages every 10 minutes from 9 machine types across 4 factories:

- **Daikibo Factory Meiyo** — Tokyo, Japan  
- **Daikibo Factory Seiko** — Osaka, Japan  
- **Daikibo Berlin** — Berlin, Germany  
- **Daikibo Shenzhen** — Shenzhen, China  

The goal of this analysis was to answer two questions:

1. In which location did machines break down the most?  
2. Which machines broke most often in that location?

---

 Data and Calculation

Dataset:daikibo-telemetry-data.json  
The dataset contained telemetry status updates (healthy/unhealthy) for every machine, every 10 minutes, throughout May 2021.

Calculated Field in Tableau:
if status is healthy then 10 else 0 must be given.
