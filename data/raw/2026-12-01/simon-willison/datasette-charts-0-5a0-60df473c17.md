---
title: "datasette-charts 0.5a0"
url: "https://simonwillison.net/2026/Nov/28/datasette-charts/"
source_url: "https://simonwillison.net/2026/Nov/28/datasette-charts/"
canonical_url: "https://simonwillison.net/2026/Nov/28/datasette-charts/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-11-28T02:50:55+00:00"
fetched_at: "2026-12-01T11:32:57+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-charts 0.5a0
After some extensive prototyping, I added three new chart types to Datasette Charts:
Calendar heatmaps
, where density of dates over a year is represented as a heatmap calendar.
Box plots
, capturing the variance of a numeric value by representing the quartiles, median, minimum and maximum values.
Active over time
, which detects
start
/
end
date pairs and uses them to determine how many records were active during different time periods.
Here's
a calendar heat map demo
in Datasette Lite, showing the publish dates of releases in the Datasette package ecosystem.
Tags:
datasette-charts
,
datasette
,
visualization
