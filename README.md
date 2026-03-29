# Predictive Maintenance & Failure Analysis

## Background and Overview
This project focuses on analyzing machine sensor data to understand failure patterns and identify early warning signals before breakdowns occur.
In real world industrial environments, unexpected equipment failures can lead to production downtime, increased costs, and operational inefficiencies. The goal of this project is to use historical machine data to detect patterns that indicate failures and support better maintenance decisions.

Using telemetry data, failure logs, error records, and maintenance history, I built an analysis pipeline to identify high risk machines, failure prone components, and key sensor behaviors associated with failures.

## Data Structure Overview
The dataset consists of multiple tables that capture different aspects of machine behavior:

**Telemetry Data: ** Hourly sensor readings for each machine including voltage, rotation, pressure, and vibration.

**Failures Data:** Records of component level failures with timestamps.

**Error Logs:** Non-critical errors that occur during machine operation and may act as early warning signals.

**Maintenance Data:** Records of both scheduled and unscheduled maintenance activities.

**Machine Metadata:** Information about machine model and age.

## Relationship Between Tables
-MachineID connects all datasets

-Datetime aligns events across telemetry, failures, errors, and maintenance

-Failures are a subset of maintenance events

-Errors occur before failures and do not stop machine operation

## Executive Summary
-Failure rate is extremely low at around 0.087%, which indicates failures are rare events and difficult to predict.

-Vibration increases significantly before failures, making it the strongest early indicator of machine breakdown.

-Component 2 contributes to about 34% of total failures, making it the most critical component.

-A small number of machines account for a large portion of failures, highlighting clear high risk assets.

## Insights Deep Dive

Machines that failed showed a clear increase in vibration, with average change rising from nearly 0 in normal conditions to about 0.31 before failure, indicating that vibration spikes are a strong early indicator of breakdown and can be used as a key predictive metric.

Component 2 recorded the highest number of failures at 386 out of 761 total failures, contributing to roughly 34 percent of breakdowns, which highlights it as the most critical component requiring focused preventive maintenance.

Machines that failed had higher error occurrences, with average error counts increasing from 0.0044 to 0.0062, suggesting that even small operational errors can act as early warning signals leading up to failure over time.

A small subset of machines showed significantly higher failure counts, with some machines experiencing up to 26 failures, indicating the presence of high risk machines that require continuous monitoring and targeted maintenance strategies.

Maintenance events were more frequent in machines with failures, showing a higher failure rate in maintained machines, which indicates that maintenance actions in this dataset are mostly reactive and performed after issues are detected rather than preventing failures.


## Recommendations

-Use Vibration as a Key Monitoring Metric

Since vibration shows a clear increase before failure, it should be continuously monitored with alert thresholds.

-Prioritize Component 2 for Inspection

Component 2 has the highest failure rate and should be the focus of preventive maintenance strategies.

-Monitor Error Logs Proactively

Instead of ignoring minor errors, they should be tracked and analyzed as early indicators of potential failure.

-Focus on High Risk Machines

Machines with repeated failures should be flagged for detailed inspection and possibly replaced or upgraded.

-Shift from Reactive to Preventive Maintenance

Current maintenance patterns suggest actions are taken after failure. Implementing predictive maintenance can reduce downtime and cost.

## Tools and Technologies Used
-Python for data cleaning, merging, and analysis

-Statistical methods for anomaly detection

-Tableau for dashboard visualization

## Dashboard 
[Link](https://public.tableau.com/app/profile/sriya.kakkera/viz/Predictive-Maintenance-Dashboard/Dashboard1?publish=yes)

The dashboard provides an interactive view of:

-Failure trends over time

-Failure distribution across components

-High risk machines

-Sensor behavior before failure

-Error patterns associated with failures

## Final Note

This project demonstrates how data can be used to move from reactive maintenance to predictive decision making by identifying patterns, detecting early signals, and focusing on high risk areas.
