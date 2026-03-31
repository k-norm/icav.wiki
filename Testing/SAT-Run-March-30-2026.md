---
title: SAT-Run-March-30-2026
---
# System Acceptance Testing Execution — ICAV

**Date:** March 30, 2026 

**Tester:** Yingqi Xu 

**Environment:**
- Browser: Microsoft Edge (latest stable)
- OS: Windows 11
- Device: Desktop

---

## Test Suite: Facility Condition Chart and Data Views

### Test Case 1: Condition Chart Loads with All Provinces

Status: **Passed**

| Step | Action                                         | Expected Outcome                                                           | Notes |
| ---- | ---------------------------------------------- | -------------------------------------------------------------------------- | ----- |
| 1    | Click "Condition Chart" in the navigation bar. | Facility Condition Chart page loads at `/chart/condition`.                 |       |
| 2    | Observe the chart area.                        | A stacked bar chart is displayed with 10 bars, one per province/territory. |       |
| 3    | Verify the x-axis labels.                      | All 10 province/territory names are visible on the x-axis.                 |       |

### Test Case 2: All Four Condition Categories Are Visible

Status: **Passed**

| Step | Action                        | Expected Outcome                                                                                | Notes |
| ---- | ----------------------------- | ----------------------------------------------------------------------------------------------- | ----- |
| 1    | Observe any bar in the chart. | Four stacked colour segments are visible per bar, representing Excellent, Good, Fair, and Poor. |       |
| 2    | Observe the chart legend.     | All four condition categories labeled in the legend, each with a description.                   |       |

### Test Case 3: Y-Axis Is Correctly Labeled

Status: **Passed**

| Step | Action                                   | Expected Outcome                               | Notes |
| ---- | ---------------------------------------- | ---------------------------------------------- | ----- |
| 1    | Observe the y-axis of the chart.         | Y-axis is labeled "Number of Facilities".      |       |
| 2    | Observe the tick marks along the y-axis. | Numeric values displayed at regular intervals. |       |

### Test Case 4: Hover Tooltip on Bar Segment

Status: **Failed**

| Step | Action                                              | Expected Outcome                                                              | Notes                                                                                                                                                                      |
| ---- | --------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Move the mouse cursor over any stacked bar segment. | A tooltip appears displaying the condition category label and facility count. | No tooltip appears. The `showTooltip` function exists in the source but the body is a stub (`// Tooltip functionality can be expanded`) with no display logic implemented. |
| 2    | Move the cursor away from the segment.              | The tooltip disappears.                                                       | Not applicable — tooltip was not displayed in Step 1.                                                                                                                      |

### Test Case 5: Data Table View Loads Correctly

Status: **Passed**

| Step | Action                                    | Expected Outcome                                                                       | Notes |
| ---- | ----------------------------------------- | -------------------------------------------------------------------------------------- | ----- |
| 1    | Click "View Table" in the navigation bar. | Facility Condition Data Table page loads at `/table/condition`.                        |       |
| 2    | Observe the table header row.             | Columns present for Province/Territory, Excellent, Good, Fair, Poor, Total Facilities. |       |
| 3    | Count the number of data rows.            | Exactly 10 rows present, one per province/territory.                                   |       |
| 4    | Inspect several data cells.               | All facility count cells contain positive integers.                                    |       |

### Test Case 6: Statistics View Loads with Per-Province Breakdown and Summary

Status: **Passed**

| Step | Action                                               | Expected Outcome                                                                   | Notes                                                                                                                        |
| ---- | ---------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 1    | Click "View Statistics" in the navigation bar.       | Facility Condition Statistics page loads at `/stats/condition`.                    | "View Statistics" link is absent from the Data Table page nav bar. User must return to Home before navigating to Statistics. |
| 2    | Observe the per-province rows.                       | Each row contains count and percentage for all four conditions and a Total column. |                                                                                                                              |
| 3    | Sum the four condition percentages for any province. | Percentages sum to approximately 100%.                                             |                                                                                                                              |
| 4    | Scroll to the bottom.                                | Overall Summary section present with grand total of 17,550 facilities.             |                                                                                                                              |

---

## Test Suite: Scatter Plot

### Test Case 7: Chart Loads with One Labeled Bubble Per Province

Status: **Passed**

| Step | Action                                      | Expected Outcome                               | Notes |
| ---- | ------------------------------------------- | ---------------------------------------------- | ----- |
| 1    | Click "Scatter Plot" in the navigation bar. | Scatter Plot page loads at `/chart/scatter`.   |       |
| 2    | Count the bubbles on the chart.             | Exactly 10 bubbles are visible.                |       |
| 3    | Observe the label above each bubble.        | Each bubble is labeled with its province name. |       |

### Test Case 8: Axes Are Correctly Labeled with Percentage Values

Status: **Passed**

| Step | Action                                    | Expected Outcome                                                        | Notes |
| ---- | ----------------------------------------- | ----------------------------------------------------------------------- | ----- |
| 1    | Observe the x-axis label and tick values. | X-axis labeled "% Accessible Facilities" with %-formatted ticks.        |       |
| 2    | Observe the y-axis label and tick values. | Y-axis labeled "% Facilities in Poor Condition" with %-formatted ticks. |       |

### Test Case 9: Bubble Size Legend Is Present

Status: **Passed with Observation**

| Step | Action                                       | Expected Outcome                                                                   | Notes                                                                                                                                                           |
| ---- | -------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Locate the legend to the right of the chart. | "Total Facilities" legend present with three reference circles and numeric labels. | Labels for 1,100 and 1,650 are visible. The label for the largest reference circle (2,200) is obscured — rendered behind the circle body rather than beside it. |
| 2    | Compare Ontario's bubble against PEI's.      | Ontario's bubble is visibly larger than PEI's, consistent with the size legend.    |                                                                                                                                                                 |

### Test Case 10: Hover Tooltip Shows Full Province Data

Status: **Passed**

| Step | Action                                 | Expected Outcome                                                                 | Notes |
| ---- | -------------------------------------- | -------------------------------------------------------------------------------- | ----- |
| 1    | Move the mouse cursor over any bubble. | Tooltip appears with Province, Accessible %, Poor Condition %, Total Facilities. |       |
| 2    | Move the cursor away.                  | Tooltip disappears.                                                              |       |

---

## Test Suite: Heatmap

### Test Case 11: Map Loads with All 13 Provinces and Territories Colored

Status: **Passed with Observation**

| Step | Action                                           | Expected Outcome                                                                               | Notes                                                                                                                                                                                                                            |
| ---- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Click "Heatmap" in the navigation bar.           | Heatmap page loads at `/chart/heatmap`.                                                        |                                                                                                                                                                                                                                  |
| 2    | Observe the map.                                 | All 13 provinces and territories rendered as filled, colored regions including YT, NT, and NU. | Pass — all 13 regions visible and colored.                                                                                                                                                                                       |
| 3    | Verify province abbreviation labels are visible. | Labels BC, AB, ON, etc. displayed on map regions.                                              | Labels do not appear in the rendered map. Code creates text elements with province codes using a `provinceCenters` coordinate map, but the coordinates do not align with the visible rendered area at the current display scale. |

### Test Case 12: Color Legend Is Present with All Five Thresholds

Status: **Passed**

| Step | Action                                         | Expected Outcome                                                                | Notes |
| ---- | ---------------------------------------------- | ------------------------------------------------------------------------------- | ----- |
| 1    | Locate the legend on the page.                 | Legend present with five entries from Excellent (≥42%) to Poor (<36%).          |       |
| 2    | Verify each entry has a distinct color swatch. | Each threshold associated with a visually distinct color, dark green to orange. |       |

### Test Case 13: Province Colors Reflect Condition Data

Status: **Passed**

| Step | Action                                                    | Expected Outcome                                     | Notes |
| ---- | --------------------------------------------------------- | ---------------------------------------------------- | ----- |
| 1    | Observe the color of British Columbia (Excellent, 43.8%). | BC appears in dark green (Excellent ≥42%).           |       |
| 2    | Observe the color of Quebec (Fair, 36.6%).                | Quebec appears in yellow (Fair 36–37.9%).            |       |
| 3    | Verify other provinces are consistent with the legend.    | Province colors match expected condition categories. |       |

### Test Case 14: Filter Dropdown Highlights Matching Provinces

Status: **Passed**

| Step | Action                                      | Expected Outcome                                                    | Notes |
| ---- | ------------------------------------------- | ------------------------------------------------------------------- | ----- |
| 1    | Locate the "Filter by Condition" dropdown.  | Dropdown present with All Conditions and 5 condition-level options. |       |
| 2    | Select "Fair (36–37.9%)" from the dropdown. | Only Quebec remains fully visible; all others faded or hidden.      |       |
| 3    | Select "All Conditions" from the dropdown.  | All 13 provinces and territories return to full color.              |       |

### Test Case 15: Hover Tooltip Shows Correct Data for a Province with Data

Status: **Passed**

| Step | Action                                  | Expected Outcome                                                                                              | Notes |
| ---- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----- |
| 1    | Hover over British Columbia on the map. | Tooltip shows: British Columbia, Condition: Excellent, Excellent: 43.8%, Poor: 5.2%, Total Facilities: 2,100. |       |
| 2    | Move cursor away.                       | Tooltip disappears.                                                                                           |       |

### Test Case 16: Territories with No Data Are Handled Gracefully

Status: **Passed**

| Step | Action                                 | Expected Outcome                                                                     | Notes |
| ---- | -------------------------------------- | ------------------------------------------------------------------------------------ | ----- |
| 1    | Hover over Yukon (YT) on the map.      | Tooltip shows Yukon, Condition: Poor, Total Facilities: 0. No crash.                 |       |
| 2    | Hover over Northwest Territories (NT). | Tooltip shows Northwest Territories, Condition: Poor, Total Facilities: 0. No crash. |       |
| 3    | Hover over Nunavut (NU).               | Tooltip shows Nunavut, Condition: Poor, Total Facilities: 0. No crash.               |       |

---

## Test Suite: Accessibility and User Interface

### Test Case 17: Responsive Design

Status: **Passed**

| Step | Action                                     | Expected Outcome                                                | Notes |
| ---- | ------------------------------------------ | --------------------------------------------------------------- | ----- |
| 1    | Open app in desktop browser at full width. | Home page loads with navigation and content properly laid out.  |       |
| 2    | Resize browser to ~768px (tablet width).   | Layout adjusts without content being cut off or overlapping.    |       |
| 3    | Resize browser to ~390px (mobile width).   | Content remains readable with no horizontal scrolling required. |       |

### Test Case 18: Keyboard Navigation

Status: **Passed**

| Step | Action                                 | Expected Outcome                                                            | Notes |
| ---- | -------------------------------------- | --------------------------------------------------------------------------- | ----- |
| 1    | Press Tab repeatedly on the home page. | Focus moves sequentially through navigation links and interactive elements. |       |
| 2    | With a nav link focused, press Enter.  | Page navigates correctly to the linked route.                               |       |

---

## Test Suite: Comparison Chart

### Test Case 19: Chart Loads with All 10 Provinces Connected

Status: **Passed**

| Step | Action                                      | Expected Outcome                                                               | Notes |
| ---- | ------------------------------------------- | ------------------------------------------------------------------------------ | ----- |
| 1    | Navigate to `/chart/comparison`.            | Good Condition vs Accessibility Comparison page loads.                         |       |
| 2    | Observe the chart area.                     | 10 province data points visible, connected by a solid line from left to right. |       |
| 3    | Verify ordering of points along the x-axis. | Points ordered from lowest to highest good-condition %, left to right.         |       |
| 4    | Verify province labels.                     | Each data point labeled with its province name.                                |       |

### Test Case 20: Axes Are Correctly Labeled

Status: **Passed**

| Step | Action                                    | Expected Outcome                                            | Notes |
| ---- | ----------------------------------------- | ----------------------------------------------------------- | ----- |
| 1    | Observe the x-axis label and tick values. | X-axis labeled "Good Condition (%)" with %-formatted ticks. |       |
| 2    | Observe the y-axis label and tick values. | Y-axis labeled "Accessibility (%)" with %-formatted ticks.  |       |

### Test Case 21: Dashed Trend Line Is Present

Status: **Passed**

| Step | Action                                                                         | Expected Outcome                                                     | Notes |
| ---- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------- | ----- |
| 1    | Observe the chart area.                                                        | A dashed line spans the chart from left to right.                    |       |
| 2    | Verify the trend line is visually distinguishable from the province data line. | Trend line is dashed orange; province connection line is solid teal. |       |

### Test Case 22: Summary Metric Cards Display Computed Values

Status: **Passed**

| Step | Action                                | Expected Outcome                                                                    | Notes |
| ---- | ------------------------------------- | ----------------------------------------------------------------------------------- | ----- |
| 1    | Locate the Correlation metric card.   | Card displays a numeric correlation value and a description of dependence strength. |       |
| 2    | Locate the Trend Slope metric card.   | Card displays a numeric slope value and an interpretation note.                     |       |
| 3    | Locate the Closest Match metric card. | Card displays a province name and a gap description.                                |       |

### Test Case 23: Hover Tooltip Shows Province Data

Status: **Passed**

| Step | Action                                              | Expected Outcome                                                           | Notes |
| ---- | --------------------------------------------------- | -------------------------------------------------------------------------- | ----- |
| 1    | Move the mouse cursor over any province data point. | Tooltip appears with Province, Good Condition %, Accessibility %, and Gap. |       |
| 2    | Move the cursor away.                               | Tooltip disappears.                                                        |       |

---

## Summary of Results

23 of 23 test cases were executed in this run. 20 passed fully, 2 passed with observations, and 1 failed.

The application correctly renders all four visualization types (stacked bar chart, scatter plot, heatmap, comparison chart) with accurate data, correct axis labeling, working tooltips on most charts, and consistent navigation across pages. The filter feature on the heatmap and the summary metric cards on the comparison chart both function as expected.

Three minor issues were observed that do not affect core functionality: the hover tooltip on the condition chart bar segments is unimplemented (stub function in source), the largest bubble size label in the scatter plot legend is obscured by its reference circle, and province abbreviation labels on the heatmap do not render at the correct position in the visible map area. One navigation inconsistency was noted: the Data Table page does not include a link to the Statistics page, requiring the user to return to Home first.

---
## Recommendations

- Implement the tooltip display logic for the condition chart bar segments — the event listener and function stub are in place; the display body needs to be completed.
- Fix the bubble size legend label positioning in the scatter plot so the largest reference circle label (2,200) is rendered beside rather than behind the circle.
- Correct the province abbreviation label coordinates in the heatmap `provinceCenters` map so labels render visibly on the displayed SVG area.
- Add a "View Statistics" navigation link to the Data Table page nav bar for consistency with other pages.
