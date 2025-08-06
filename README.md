**Brent Oil Market Analysis**

Overview
This project examines the influence of significant geopolitical events, OPEC decisions, and economic shocks on Brent oil prices, aiming to derive statistically robust insights relevant to oil market business goals.
Goals

Establish Data Analysis Workflow
Comprehend Model and Data
Generate Statistically Valid Insights

*🧠 Analysis Framework*

Data Analysis Workflow:

Defined the process for analyzing Brent oil prices.
Compiled a dataset of key oil market events, including start dates and details.
Clarified assumptions and limitations, distinguishing correlation from causation.
Selected media channels and formats for sharing results with stakeholders.


*Model and Data Comprehension:*

Studied references to understand relevant concepts and models.
Examined time series characteristics of Brent oil prices, focusing on trends and stationarity.
Described the role of change point models in detecting structural shifts in price fluctuations, highlighting expected outcomes and limitations.



Change Point Analysis and Insights
Core Analysis (Required)

Change Point Model Implementation:

Utilized a Bayesian Change Point detection model with PyMC3 to pinpoint significant structural shifts in Brent oil price data.


Change Point Identification:

Analyzed model outputs to identify likely dates of notable price behavior changes.


Linking Changes to Causes:

Correlated detected change points with documented events to hypothesize triggers for price shifts.


Impact Quantification:

Measured the quantitative effects of events tied to change points (e.g., average daily price changes).



Interactive Dashboard Development
🔧 Backend (Flask)

Developed a modular Flask backend using Blueprints.
Created API endpoints to deliver analysis results:
/api/oil-prices: Provides historical Brent oil price data.
/api/events: Supplies major political and economic events impacting oil markets.
/api/log-returns: Offers precomputed log return values for Brent oil prices.
/api/summary-stats: Returns statistical summaries of price trends.


Ensured consistent, structured JSON responses for frontend compatibility.

💻 Frontend (React + Vite)

Built a React-based dashboard to visualize Flask backend data.
Developed interactive components:
BrentOilChart: Displays monthly Brent oil prices using recharts.
LogReturnsChart: Shows log returns over time.
EventsList: Lists significant events influencing oil prices.
SummaryStats: Presents key statistical summaries.


Designed a responsive, user-friendly interface with clean styling and structured components.
Integrated APIs using axios and visualized data with recharts for interactive, responsive charts.

🧠 Results

The dashboard enables users to explore oil price trends and their alignment with major events.
Data flows seamlessly from a centralized Flask backend to a modern React frontend, facilitating intuitive interaction and insight discovery.
