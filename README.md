# Cloudflare-WAF-Log-Monitoring-Analysis-Dashboard-Using-Splunk

## 1. Project Overview

This project focuses on learning Splunk SIEM fundamentals through the analysis of sample Cloudflare HTTP request logs. I used Splunk Search Processing Language (SPL) to filter, analyse, and aggregate web traffic data and developed a dashboard to visualize important traffic metrics and WAF activities.

The objective was to understand how SIEM platforms can transform raw log data into meaningful information that supports security monitoring and investigation.

## 2. Project Objectives

- Understand Splunk SIEM fundamentals and SPL syntax.
- Import and explore JSON-formatted Cloudflare HTTP request logs.
- Write SPL queries to filter and analyse web traffic.
- Monitor Cloudflare WAF actions, including blocked and challenged requests.
- Identify frequently accessed URIs and IP addresses.
- Perform IP geolocation analysis.
- Build a centralized dashboard to visualize traffic statistics.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise | Log searching, analysis, and dashboard development |
| SPL | Searching, filtering, and aggregating events |
| Cloudflare HTTP Request Logs | Sample dataset used for analysis |
| JSON | Log data format |
| IP Geolocation | Identifying geographical locations associated with IP addresses |

## 4. Dashboard Development and Analysis

I developed a dashboard containing seven panels to monitor different aspects of the sample Cloudflare HTTP request data.

### 4.1 Total Requests

**Objective:** Calculate the total number of HTTP request events in the dataset.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json"
| stats count AS "Total Request"
```

**Analysis:** Used the `stats` command to calculate the total number of events and display the result as a dashboard metric.

### 4.2 Successful HTTP Responses

**Objective:** Identify HTTP requests that returned a 200 status code.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json" Status=200
| stats count AS "Successful Response"
```

**Analysis:** Filtered events based on HTTP status codes to monitor successful responses.

### 4.3 WAF Challenges

**Objective:** Monitor requests for which the Cloudflare WAF action was recorded as `challenge`.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json" WAFAction="challenge"
| stats count AS "WAF Challenges"
```

**Analysis:** Identified requests associated with WAF challenge actions.

### 4.4 WAF Blocked Requests

**Objective:** Identify requests recorded with a WAF block action.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json" WAFAction="block"
| stats count AS "WAF Blocked"
```

**Analysis:** Aggregated blocked-request events to provide visibility into WAF enforcement activity.

### 4.5 Top Visited URIs

**Objective:** Identify the most frequently accessed URIs.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json"
| stats count AS "Hits" by URI
| sort - Hits
| head 10
```

**Analysis:** Grouped requests by URI, sorted them by request frequency, and displayed the ten most frequently accessed URIs.

### 4.6 Top IP Addresses by Request Volume

**Objective:** Identify the IP addresses generating the highest number of requests.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json"
| stats count AS "Hits" by OriginIP
| sort - Hits
| head 10
```

**Analysis:** Aggregated request counts by `OriginIP` to identify the IP addresses with the highest request volumes.

### 4.7 Geographical Traffic Distribution

**Objective:** Visualize the geographical distribution of incoming requests using client IP addresses.

```spl
source="cloudflare_http_requests_full_.json" host="splunk" sourcetype="_json"
| iplocation ClientIP
| stats count by Country
| geom geo_countries featureIdField="Country"
```

**Analysis:** Used the `iplocation` command to retrieve geographical information associated with client IP addresses and the `geom` command to generate a geographical visualization.

## 5. SPL Concepts Practised

During this project, I used practical experience with the following SPL commands:

| SPL Command | Application |
|---|---|
| `stats` | Statistical calculations and event aggregation |
| `sort` | Sorting results |
| `head` | Retrieving the top results |
| `iplocation` | IP geolocation lookup |
| `geom` | Geographical map visualization |
| Field filtering | Searching events using specific field values |
| `AS` | Renaming output fields |
| `by` | Grouping events by field values |

## 6. Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding how a SIEM platform processes and analyses log data.
- Writing basic SPL queries to search and filter events.
- Aggregating HTTP request data to identify traffic patterns.
- Monitoring WAF actions through log analysis.
- Identifying frequently accessed URIs and high-volume IP addresses.
- Creating dashboard visualizations for security monitoring.
- Using IP geolocation to understand geographical traffic distribution.

This project helped me develop foundational Splunk and SPL skills and understand how log analysis supports security monitoring activities.

## 7. Project Scope and Limitations

- The project uses publicly available sample Cloudflare HTTP request logs rather than live production traffic.
- The dashboard focuses on traffic monitoring and basic log analysis.
- No custom alerting, advanced correlation searches, or automated incident response workflows were implemented.
- High request volume or a WAF action does not independently establish malicious activity.

## 8. Conclusion

This project provided hands-on experience with Splunk Enterprise and its Search Processing Language. By analysing sample Cloudflare WAF logs and developing a monitoring dashboard, I gained a practical understanding of SIEM-based log analysis, event filtering, statistical aggregation, and security data visualization.
It represents my foundational experience with Splunk and my continued development toward a SOC Analyst role.

## 9. Dashboard
<div>
  <img src="Dashboard/Clodflare-Dashboard-2026-12-06 142252.png">
</div>

<div>
  <img src="https://img.shields.io/badge/-Splunk-000000?&style=for-the-badge&logo=splunk&logoColor=white" width=300px height=150px />
</div>
