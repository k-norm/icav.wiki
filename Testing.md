# Testing

This page documents the testing approach and quality assurance processes for the ICAV (Infrastructure Condition & Accessibility Visualization) application. It covers unit testing strategy, CI-reported code coverage, and system acceptance testing.

---

## System Acceptance Testing

### SAT Plan

**Application:** ICAV – Infrastructure Condition & Accessibility Visualization 

**URL:** https://saffron-site.socs.uoguelph.ca/ 

**Scope:** All user stories implemented and deployed through Sprint 7. The Comparison Scatterplot (Sprint 8) test cases will be added after that feature is deployed.

---

### Test Suite: Facility Condition Chart and Data Views

*[User Story #3](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) (Sprint 5) — As a Parks and Recreation Manager, I want to view a stacked bar chart showing facility condition mix by province so that I can quickly compare infrastructure quality across regions.*

#### Test Case 1: Condition Chart Loads with All Provinces

**Description:** Verify the stacked bar chart loads and displays data for all 10 provinces and territories. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Click "Condition Chart" in the navigation bar.|Facility Condition Chart page loads at `/chart/condition`.|
|2|Observe the chart area.|A stacked bar chart is displayed with 10 bars, one per province/territory.|
|3|Verify the x-axis labels.|All 10 province/territory names are visible on the x-axis: Alberta, British Columbia, Manitoba, New Brunswick, Newfoundland and Labrador, Nova Scotia, Ontario, Prince Edward Island, Quebec, Saskatchewan.|

#### Test Case 2: All Four Condition Categories Are Visible

**Description:** Verify each bar contains all four condition categories as stacked segments, and the legend correctly identifies them. **Preconditions:** User is on the Facility Condition Chart page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Observe any bar in the chart.|Four stacked colour segments are visible per bar, representing Excellent, Good, Fair, and Poor.|
|2|Observe the chart legend.|All four condition categories (Excellent, Good, Fair, Poor) are labeled in the legend, each with a description of what the condition means.|

#### Test Case 3: Y-Axis Is Correctly Labeled

**Description:** Verify the y-axis displays the correct label and a numeric scale. **Preconditions:** User is on the Facility Condition Chart page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Observe the y-axis of the chart.|Y-axis is labeled "Number of Facilities".|
|2|Observe the tick marks along the y-axis.|Numeric values are displayed at regular intervals (e.g., 0, 440, 880, 1320, 1760, 2200).|

#### Test Case 4: Hover Tooltip on Bar Segment

**Description:** Verify hovering over a bar segment displays a tooltip with the condition label and facility count. **Preconditions:** User is on the Facility Condition Chart page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Move the mouse cursor over any stacked bar segment.|A tooltip appears displaying the condition category label (e.g., "Excellent") and the corresponding facility count for that province.|
|2|Move the cursor away from the segment.|The tooltip disappears.|

#### Test Case 5: Data Table View Loads Correctly

**Description:** Verify the data table displays facility condition data for all 10 provinces with correct columns. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Click "View Table" in the navigation bar.|Facility Condition Data Table page loads at `/table/condition`.|
|2|Observe the table header row.|Columns are present for: Province/Territory, Excellent, Good, Fair, Poor, Total Facilities.|
|3|Count the number of data rows in the table.|Exactly 10 rows are present, one per province/territory.|
|4|Inspect several data cells at random.|All facility count cells contain positive integers (no empty or zero-only rows for the 10 provinces).|

#### Test Case 6: Statistics View Loads with Per-Province Breakdown and Summary

**Description:** Verify the statistics page displays percentage breakdowns per province and an overall summary. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Click "View Statistics" in the navigation bar.|Facility Condition Statistics page loads at `/stats/condition`.|
|2|Observe the per-province rows.|Each row contains the province name, count and percentage for each of Excellent, Good, Fair, and Poor, and a Total column.|
|3|For any single province row, mentally sum the four condition percentages.|The four percentages sum to approximately 100%.|
|4|Scroll to the bottom of the page.|An "Overall Summary" section is present, displaying aggregate counts and percentages across all provinces combined, with a grand total of 17,550 facilities.|

---

### Test Suite: Scatter Plot

*[User Story #4](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) (Sprint 6) — As a Parks and Recreation Manager, I want a scatter plot showing % accessible vs % poor condition, with bubble size representing total facilities, so that I can identify provinces with both low accessibility and deteriorating infrastructure.*

#### Test Case 7: Chart Loads with One Labeled Bubble Per Province

**Description:** Verify the scatter plot loads with exactly 10 bubbles, one per province, each labeled with its province name. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Click "Scatter Plot" in the navigation bar.|Scatter Plot page loads at `/chart/scatter`.|
|2|Count the bubbles on the chart.|Exactly 10 bubbles are visible on the chart.|
|3|Observe the label above each bubble.|Each bubble is labeled with its province/territory name (e.g., Ontario, Quebec, British Columbia).|

#### Test Case 8: Axes Are Correctly Labeled with Percentage Values

**Description:** Verify both axes have correct labels and percentage-formatted tick values. **Preconditions:** User is on the Scatter Plot page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Observe the x-axis label and tick values.|X-axis is labeled "% Accessible Facilities" and tick values are formatted as percentages (e.g., "87.6%").|
|2|Observe the y-axis label and tick values.|Y-axis is labeled "% Facilities in Poor Condition" and tick values are formatted as percentages (e.g., "6.1%").|

#### Test Case 9: Bubble Size Legend Is Present

**Description:** Verify a legend explaining bubble size by total facility count is displayed. **Preconditions:** User is on the Scatter Plot page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Locate the legend to the right of the chart.|A legend labeled "Total Facilities" is present, showing three reference circles of different sizes with corresponding numeric facility count labels.|
|2|Compare a visually larger bubble (e.g., Ontario, 2,200 facilities) against a smaller one (e.g., Prince Edward Island, 1,100 facilities).|The bubble for the province with more facilities is visibly larger, consistent with the size legend.|

#### Test Case 10: Hover Tooltip Shows Full Province Data

**Description:** Verify hovering over a bubble shows a tooltip with all required province data fields. **Preconditions:** User is on the Scatter Plot page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Move the mouse cursor over any bubble.|A tooltip appears containing: Province name, % Accessible value, % Facilities in Poor Condition value, and Total Facilities count.|
|2|Move the cursor away from the bubble.|The tooltip disappears.|

---

### Test Suite: Heatmap

*[User Story #12](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12) (Sprint 7) — As a Parks and Recreation Manager, I want a heatmap showing facility condition across provinces, so that I can quickly analyze regions with higher concentrations of poor and excellent infrastructure.*

#### Test Case 11: Map Loads with All 13 Provinces and Territories Colored

**Description:** Verify the map renders all 13 Canadian provinces and territories, each filled with a condition-based color. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Click "Heatmap" in the navigation bar.|Canada Facility Condition Heatmap page loads at `/chart/heatmap`.|
|2|Observe the map.|All 13 provinces and territories are rendered as filled, colored regions — including Yukon (YT), Northwest Territories (NT), and Nunavut (NU).|
|3|Verify that province abbreviation labels are visible.|Labels BC, AB, SK, MB, ON, QC, NB, NS, PE, NL, YT, NT, and NU are displayed on or near their respective map regions.|

#### Test Case 12: Color Legend Is Present with All Five Thresholds

**Description:** Verify the color legend displays all five condition thresholds with matching color swatches. **Preconditions:** User is on the Heatmap page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Locate the legend on the page.|A legend is present with five entries: Excellent (≥42%), Very Good (40–41.9%), Good (38–39.9%), Fair (36–37.9%), and Poor (<36%).|
|2|Verify each entry has a distinct color swatch.|Each threshold is associated with a visually distinct color, ranging from dark green (Excellent) to orange (Poor).|

#### Test Case 13: Province Colors Reflect Condition Data

**Description:** Verify provinces are colored according to their actual facility condition data. **Preconditions:** User is on the Heatmap page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Observe the color of British Columbia (Excellent, 43.8%).|BC appears in dark green, consistent with the Excellent (≥42%) threshold.|
|2|Observe the color of Quebec (Fair, 36.6%).|Quebec appears in yellow, consistent with the Fair (36–37.9%) threshold.|
|3|Verify that the colors of other provinces are consistent with the legend thresholds.|Province colors match expected condition categories based on their data values.|

#### Test Case 14: Filter Dropdown Highlights Matching Provinces

**Description:** Verify the condition filter correctly highlights matching provinces and fades non-matching ones. **Preconditions:** User is on the Heatmap page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Locate the "Filter by Condition" dropdown above the map.|Dropdown is present and contains: All Conditions, Excellent (≥42%), Very Good (40–41.9%), Good (38–39.9%), Fair (36–37.9%), Poor (<36%).|
|2|Select "Fair (36–37.9%)" from the dropdown.|Only provinces in the Fair category (Quebec) remain fully visible; all other provinces are faded or hidden.|
|3|Select "All Conditions" from the dropdown.|All 13 provinces and territories return to their original colored state.|

#### Test Case 15: Hover Tooltip Shows Correct Data for a Province with Data

**Description:** Verify hovering over a province with facility data displays a tooltip with all correct fields. **Preconditions:** User is on the Heatmap page with filter set to "All Conditions".

|Step|Action|Expected Outcome|
|---|---|---|
|1|Move the mouse cursor over British Columbia on the map.|A tooltip appears displaying: Province name (British Columbia), Condition (Excellent), Excellent percentage (43.8%), Poor percentage (5.2%), and Total Facilities (2,100).|
|2|Move the cursor away from British Columbia.|The tooltip disappears.|

#### Test Case 16: Territories with No Data Are Handled Gracefully

**Description:** Verify Yukon, Northwest Territories, and Nunavut appear on the map and show tooltips without errors, despite having no facility data in the dataset. **Preconditions:** User is on the Heatmap page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Move the mouse cursor over Yukon (YT) on the map.|A tooltip appears showing: Province name (Yukon), Condition (Poor), Total Facilities: 0. No error message or crash occurs.|
|2|Move the cursor over Northwest Territories (NT).|Tooltip shows: Northwest Territories, Condition: Poor, Total Facilities: 0. No error occurs.|
|3|Move the cursor over Nunavut (NU).|Tooltip shows: Nunavut, Condition: Poor, Total Facilities: 0. No error occurs.|

_Note: Yukon, Northwest Territories, and Nunavut do not have data in the Statistics Canada dataset (Table 34-10-0180-01) used by this application. Their appearance on the map and display of 0 facilities is expected and correct behaviour — the application handles missing data gracefully rather than crashing or leaving regions unrendered._

---

### Test Suite: Accessibility and User Interface

#### Test Case 17: Responsive Design

**Description:** Verify the app displays and functions correctly across desktop, tablet, and mobile screen widths. **Preconditions:** User has access to a desktop browser that can be resized.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Open https://saffron-site.socs.uoguelph.ca/ in a desktop browser at full width.|The home page loads; navigation bar and page content are fully visible and properly laid out.|
|2|Resize the browser window to approximately tablet width (768px).|The layout adjusts to fit the narrower width without content being cut off or overlapping; navigation links remain accessible.|
|3|Resize the browser window to approximately mobile width (390px).|The layout adjusts to mobile width; content remains readable and navigable without horizontal scrolling.|

#### Test Case 18: Keyboard Navigation

**Description:** Verify the user can navigate through the application using only keyboard controls. **Preconditions:** User is on the ICAV home page.

|Step|Action|Expected Outcome|
|---|---|---|
|1|Press the "Tab" key repeatedly to move through page elements.|Keyboard focus moves sequentially through the navigation links and interactive elements on the page.|
|2|With a navigation link focused (e.g., "Scatter Plot"), press "Enter".|The Scatter Plot page loads, confirming the link is keyboard-activatable.|

---

### Test Suite: Comparison Chart

*[User Story #1](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/1) (Sprint 8) — As a Parks and Recreation Manager, I want a comparison chart showing whether provinces with a higher share of facilities in good condition also tend to have higher accessibility, so that I can identify whether condition improvements align with accessibility outcomes.*

#### Test Case 19: Chart Loads with All 10 Provinces Connected

**Description:** Verify the comparison chart loads and displays all 10 province data points connected by a line, ordered left to right by good-condition percentage.
**Preconditions:** User is on the ICAV home page.

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to `/chart/comparison` using the navigation bar or URL. | Good Condition vs Accessibility Comparison page loads. |
| 2 | Observe the chart area. | 10 province data points are visible, connected by a solid line from left to right. |
| 3 | Verify the ordering of points along the x-axis. | Points are ordered from lowest to highest good-condition percentage, left to right. |
| 4 | Verify province labels. | Each data point is labeled with its province name. |

#### Test Case 20: Axes Are Correctly Labeled

**Description:** Verify both axes have correct labels and percentage-formatted tick values.
**Preconditions:** User is on the Comparison Chart page.

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Observe the x-axis label and tick values. | X-axis is labeled "Good Condition (%)" and tick values are formatted as percentages (e.g., "31.5%"). |
| 2 | Observe the y-axis label and tick values. | Y-axis is labeled "Accessibility (%)" and tick values are formatted as percentages. |

#### Test Case 21: Dashed Trend Line Is Present

**Description:** Verify a dashed linear trend line is drawn across the chart to summarize the overall dependence between condition and accessibility.
**Preconditions:** User is on the Comparison Chart page.

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Observe the chart area. | A dashed line spans the chart from left to right, visually distinct from the solid province connection line. |
| 2 | Verify the trend line is visually distinguishable from the province data line. | The trend line is dashed and in a different colour (orange) from the solid teal province connection line. |

#### Test Case 22: Summary Metric Cards Display Computed Values

**Description:** Verify the three summary metric cards (Correlation, Trend Slope, Closest Match) are present and display computed values, not placeholder text.
**Preconditions:** User is on the Comparison Chart page and data has loaded.

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Locate the Correlation metric card. | The card displays a numeric correlation value (e.g., "0.73") and a description of the dependence strength (e.g., "Strong positive dependence between good condition and accessibility."). |
| 2 | Locate the Trend Slope metric card. | The card displays a numeric slope value and an interpretation note explaining what a +1% change in good condition implies for accessibility. |
| 3 | Locate the Closest Match metric card. | The card displays a province name and a description of the gap between good condition and accessibility for that province. |

#### Test Case 23: Hover Tooltip Shows Province Data

**Description:** Verify hovering over a data point displays a tooltip with the province's good condition %, accessibility %, and gap.
**Preconditions:** User is on the Comparison Chart page.

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Move the mouse cursor over any province data point on the chart. | A tooltip appears displaying: Province name, Good Condition percentage, Accessibility percentage, and Gap (difference between the two values). |
| 2 | Move the cursor away from the point. | The tooltip disappears. |

