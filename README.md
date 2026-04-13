

#  NSW Bus Network Analysis (SQL + Tableau)

##  Project Overview

This project analyzes public transport bus operations using GTFS data from Transport for NSW. The goal is to uncover patterns in service frequency, peak travel hours, and route-level demand using SQL and Tableau.

---

##  Objectives

* Analyze peak bus service hours
* Identify high-frequency bus routes
* Find busiest bus stops (transport hubs)
* Understand how demand varies across routes and time

---

##  Tools & Technologies

* PostgreSQL (pgAdmin) – Data cleaning & SQL analysis
* Tableau Public – Data visualization & dashboard
* Excel – Data inspection

---

##  Dataset

* Source: GTFS static data (NSW Bus Network)
* Tables used:

  * stops
  * routes
  * trips
  * stop_times

---

##  Data Processing

* Imported GTFS text files into PostgreSQL
* Fixed data type and schema issues
* Handled time format beyond 24 hours (GTFS format)
* Created derived column:

  * `adj_hour` (normalized hour using modulo 24)

---

##  Key Analysis

### 1. Peak Hour Analysis

* Identified busiest hours using aggregated trip counts
* Observed strong commuter patterns (morning & evening peaks)

### 2. Top Bus Routes

* Ranked routes based on service frequency
* Identified high-demand transit corridors

### 3. Busiest Bus Stops

* Determined major transport hubs based on stop activity

### 4. Route vs Hour Heatmap

* Visualized how route demand changes throughout the day

---

##  Tableau Dashboard

An interactive dashboard was created to visualize:

* Peak travel hours
* Top routes
* Top stops
* Route-hour demand patterns

 (https://public.tableau.com/views/TableauDashboardforTransportNSWBusRoute/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

##  Key Insights

* Bus demand peaks during morning and evening commute hours
* Certain routes operate significantly more frequently
* Major stops act as central hubs in the network
* Demand patterns vary by route and time of day

---



##  About Me

Aspiring Data Analyst with hands-on experience in SQL and data visualization.
Currently building real-world projects to strengthen analytical skills.

---


