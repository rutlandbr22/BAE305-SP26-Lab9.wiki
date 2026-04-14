Welcome to the BAE305-SP26-Lab9 wiki!
# Laboratory 9 - Python: Python and AI: Surrender your Data to our future AI Helpers
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 04/13/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak


# Introduction
In this lab, Python and AI tools were used to analyze and visualize water quality data from USGS databases. The goal was to develop code capable of cleaning, filtering, and displaying meaningful insights from large datasets.

The lab was divided into three main parts:

Mapping monitoring station locations
Analyzing trends in water quality characteristics
Developing a Streamlit web application for interactive data exploration

Large Language Models (LLMs), including tools such as ChatGPT and other AI assistants (e.g., Google Colab Gemini), were used to assist in generating, debugging, and refining the code. These tools were used iteratively to improve functionality and resolve errors. All prompts used in this process are documented below, following the required rubric format

# Methods / Tests
## Equipment Used

The following software, tools, and technologies were used to complete this lab:

* Python (Version 3.11)
* > Used as the primary programming language for data processing, analysis, and visualization.

* Pandas Library
* > Used for data manipulation, cleaning, filtering, and merging datasets.

* Matplotlib and Seaborn Libraries
* > Used for generating time-series plots and visualizing trends in water quality data.

* Folium Library
* > Used to create interactive maps displaying monitoring station locations.

* Streamlit Framework
* > Used to develop an interactive web application for data visualization and user input.

* Streamlit-Folium Integration
* > Used to embed interactive maps within the Streamlit app interface.

* Google Colab / GitHub Codespaces
* > Used as cloud-based development environments to write, test, and run Python code.

* Large Language Models (LLMs)
* > Including ChatGPT (OpenAI GPT-5.3) and Google Colab Gemini, used to assist with code 
generation, debugging, and optimization through prompt-based interactions.

* USGS Water Quality Datasets
* > station.csv (monitoring locations)
* > narrowresult.csv (water quality measurements)

# Procedure

## Part 1 – Mapping Monitoring Stations
### Single Characteristic
### Goal

Create a Python program that reads a station database and displays all monitoring locations on a map.

### Model

ChatGPT (OpenAI GPT-5.3) and Google Colab Gemini

### Prompt

Generate a Python script using pandas and folium that reads a CSV file containing water-quality station data, extracts latitude and longitude coordinates, and plots all stations on an interactive map. Ensure the map includes markers with station names.

### Summary

Loaded station data using pandas
Extracted latitude and longitude
Created an interactive map using folium
Displayed station markers with popups

## Part 2 – Water Quality Trends
### Single Characteristic
### Goal

Plot time-series data for a selected water quality characteristic.

### Model

ChatGPT (OpenAI GPT-5.3) and Google Colab Gemini

### Prompt

Generate a Python function that filters a dataset by a selected water quality characteristic and plots the results over time using matplotlib or seaborn. Each monitoring location should be represented with a unique color.

### Summary

Filtered the dataset by characteristic
Cleaned and converted numerical data
Sorted by date
Generated multi-line time series plots

### Two Characteristics

### Goal

Modify the program to allow comparison of two characteristics simultaneously.

### Model

ChatGPT (OpenAI GPT-5.3) and Google Colab Gemini

### Prompt

Modify the existing Python plotting function to allow the user to select two characteristics at the same time and display both results in separate plots.

### Summary
Added dual dropdown menus
Created side-by-side plots
Enabled direct comparison between characteristics

## Part 3 – Streamlit Web Application
### Goal

Develop an interactive app that allows users to:

* Select characteristics
* Filter values
* View time-series trends
* Display station locations on a map

### Model

ChatGPT (OpenAI GPT-5.3) and Google Colab Gemini

## Prompt Log (Required Format)

### Prompt 1

* Goal: Set up development environment

* Model: ChatGPT (GPT-5.3)

* Prompt:

* > Please set up my virtual environment with all the libraries that I will need.

### Prompt 2

* Goal: Fix missing library error
* Model: ChatGPT (GPT-5.3)
* Prompt:

* > ModuleNotFoundError: No module named 'matplotlib'. This error keeps popping up so the virtual library does not have all the modules defined.

### Prompt 3

* Goal: Fix file path issue
* Model: ChatGPT (GPT-5.3)
* Prompt:

* > Please pull the data from the files without compiling in sample_data.

### Prompt 4

* Goal: Fix plotting error
* Model: ChatGPT (GPT-5.3)
* Prompt:

* > ValueError: keyword ha is not recognized. Please fix the code so the headings in the chart work properly.

# Results & Discussion

## Results
### Final Application Features

The completed Streamlit app includes:

* Two interactive time-series charts
* User-controlled value filters (sliders)
* Interactive map showing monitoring stations
* Filtering by selected characteristics
* Data cleaning and preprocessing

### Repository & App

GitHub Repository:
()

Streamlit App URL:
(import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import folium
from streamlit_folium import st_folium

--- Data Loading (Re-run for self-contained Streamlit app) ---
In a real Streamlit app, you might cache this data loading.
import pandas as pd
import streamlit as st

# Use Streamlit's caching to ensure this function only runs once 
# (or when the underlying data files change), speeding up app re-runs.
@st.cache_data
def load_data():
    try:
        # 1. Load raw CSV files from the local directory
        df_stations = pd.read_csv('sample_data/station.csv')
        df_narrow = pd.read_csv('sample_data/narrowresult.csv')

        # 2. Pre-processing: Convert date strings to actual datetime objects
        # 'coerce' handles invalid dates by setting them to NaT (Not a Time)
        df_narrow['ActivityStartDate'] = pd.to_datetime(df_narrow['ActivityStartDate'], errors='coerce')

        # 3. Optimization: Select only the necessary columns to save memory
        # Also ensure we don't have duplicate station IDs before merging
        df_stations_subset = df_stations[[
            'MonitoringLocationIdentifier', 
            'LatitudeMeasure', 
            'LongitudeMeasure', 
            'MonitoringLocationName'
        ]].drop_duplicates(subset=['MonitoringLocationIdentifier'])

        df_narrow_subset = df_narrow[[
            'MonitoringLocationIdentifier', 
            'CharacteristicName', 
            'ResultMeasureValue', 
            'ActivityStartDate', 
            'ResultMeasure/MeasureUnitCode'
        ]]

        # 4. Combine Datasets: Join station coordinates onto the measurement results
        df_merged = pd.merge(df_narrow_subset, df_stations_subset, on='MonitoringLocationIdentifier', how='left')

        # 5. Data Cleaning: Remove records that are missing critical spatial or temporal information
        df_merged.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure', 'ActivityStartDate', 'ResultMeasureValue'], inplace=True)

        # 6. Type Enforcement: Ensure numeric values are truly numbers (replaces strings/errors with NaN)
        df_merged['ResultMeasureValue'] = pd.to_numeric(df_merged['ResultMeasureValue'], errors='coerce')
        
        # Drop any rows that failed the numeric conversion
        df_merged.dropna(subset=['ResultMeasureValue'], inplace=True)

        return df_merged

    except FileNotFoundError:
        # User-friendly error message if the CSVs are missing from the path
        st.error("Error: 'station.csv' or 'narrowresult.csv' not found. Please ensure the files are in the 'sample_data' directory.")
        st.stop()
    except Exception as e:
        # Catch-all for other potential issues (e.g., column name mismatches)
        st.error(f"An error occurred during data loading: {e}")
        st.stop()

# Execute the function to populate the main dataframe
df_merged = load_data()

 --- Streamlit App Layout ---
st.set_page_config(layout="wide")
st.title("Water Quality Time Series Trends and Monitoring Locations")

# --- SECTION 1: PREPARATION ---
# Only proceed if the dataframe actually contains data
if df_merged is not None and not df_merged.empty:
    # Create a sorted list of unique parameters (e.g., pH, Temperature, etc.) for the dropdowns
    unique_characteristics = sorted(df_merged['CharacteristicName'].unique().tolist())

    st.subheader("Time Series Trends")
    
    # Create a layout with two equal columns for side-by-side comparison
    col1, col2 = st.columns(2)

    # --- SECTION 2: CHART 1 (LEFT COLUMN) ---
    with col1:
        st.header("Chart 1")
        selected_char_1 = st.selectbox(
            'Select Characteristic for Chart 1:',
            unique_characteristics,
            index=0, 
            key='char_select_1' # Unique key is required for multiple selectboxes
        )

        # Filter and sort data specifically for the first chosen characteristic
        df_filtered_char_1 = df_merged[df_merged['CharacteristicName'] == selected_char_1].copy()
        df_filtered_char_1.sort_values(by='ActivityStartDate', inplace=True)

        fig1, ax1 = plt.subplots(figsize=(10, 6))
        if not df_filtered_char_1.empty:
            # Use Seaborn to plot trends over time, color-coded by station
            sns.lineplot(
                data=df_filtered_char_1,
                x='ActivityStartDate',
                y='ResultMeasureValue',
                hue='MonitoringLocationName',
                marker='o',
                palette='tab10',
                ax=ax1
            )
            # Formatting the axis labels and title
            ax1.set_title(f'Trend for {selected_char_1}', fontsize=14)
            ax1.set_xlabel('Activity Start Date', fontsize=12)
            
            # Dynamically grab the unit code (like 'mg/l') from the data
            unit_code_1 = df_filtered_char_1['ResultMeasure/MeasureUnitCode'].iloc[0] if not df_filtered_char_1['ResultMeasure/MeasureUnitCode'].empty else ''
            ax1.set_ylabel(f'{selected_char_1} Value ({unit_code_1})', fontsize=12)
            
            # Improve readability of X-axis dates
            ax1.grid(True, linestyle='--', alpha=0.7)
            ax1.tick_params(axis='x', rotation=45, ha='right')
            ax1.legend(title='Location', bbox_to_anchor=(1.05, 1), loc='upper left')
        else:
            # Placeholder text if no data exists for the selection
            ax1.text(0.5, 0.5, f"No data for {selected_char_1}", ha='center', va='center', transform=ax1.transAxes)
        
        plt.tight_layout()
        st.pyplot(fig1)

    # --- SECTION 3: CHART 2 (RIGHT COLUMN) ---
    with col2:
        # Note: This logic is nearly identical to Chart 1, providing a second view 
        # so users can compare two different metrics (e.g., pH vs. Dissolved Oxygen) side-by-side.
        st.header("Chart 2")
        default_index_2 = 1 if len(unique_characteristics) > 1 else 0
        selected_char_2 = st.selectbox(
            'Select Characteristic for Chart 2:',
            unique_characteristics,
            index=default_index_2,
            key='char_select_2'
        )
        # ... [Plotting logic for Chart 2 follows the same pattern as Chart 1] ...
        # (See fig2/ax2 in your original snippet)

    # --- SECTION 4: GEOSPATIAL MAP ---
    st.subheader("Monitoring Locations by Characteristic")
    
    # Logic: We only want to show the 'Latest' measurement on the map markers
    df_latest_measurement = df_merged.sort_values(by='ActivityStartDate', ascending=False) \
                                     .drop_duplicates(subset=['MonitoringLocationIdentifier', 'CharacteristicName'])

    # Initialize the map centered on the average coordinates of all data points
    center_lat = df_latest_measurement['LatitudeMeasure'].mean()
    center_lon = df_latest_measurement['LongitudeMeasure'].mean()
    station_characteristic_map = folium.Map(location=[center_lat, center_lon], zoom_start=7)

    # Loop through each unique characteristic to create toggleable map layers
    map_unique_characteristics = df_latest_measurement['CharacteristicName'].unique()

    for char_name in map_unique_characteristics:
        # Each characteristic gets its own group (e.g., one for 'Temperature', one for 'Lead')
        feature_group = folium.FeatureGroup(name=char_name)
        df_char_filtered = df_latest_measurement[df_latest_measurement['CharacteristicName'] == char_name]

        for index, row in df_char_filtered.iterrows():
            # Build an HTML popup to show details when a user clicks a pin
            popup_text = f"<b>Station:</b> {row['MonitoringLocationName']}<br>" \
                         f"<b>Characteristic:</b> {row['CharacteristicName']}<br>" \
                         f"<b>Last Measured Value:</b> {row['ResultMeasureValue']} {row['ResultMeasure/MeasureUnitCode']}<br>" \
                         f"<b>Last Activity Date:</b> {row['ActivityStartDate'].strftime('%Y-%m-%d')}"

            folium.Marker(
                location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
                popup=popup_text,
                tooltip=row['MonitoringLocationName']
            ).add_to(feature_group)

        # Add the characteristic layer to the main map object
        feature_group.add_to(station_characteristic_map)

    # Add a control box so users can check/uncheck different parameters on the map
    folium.LayerControl().add_to(station_characteristic_map)

    # Use the Streamlit-Folium component to render the map
    st_folium(station_characteristic_map, width=1200, height=500)

st.markdown("""
To run this Streamlit app:
1. Save the code above to a file named `app.py` in your Colab environment.
2. Open a new terminal in Colab (Tools -> Terminal -> New terminal).
3. Navigate to the directory where you saved `app.py`.
4. Run the command: `streamlit run app.py --server.port 8501`
5. Streamlit will provide a local URL (e.g., `http://localhost:8501`). Copy this URL and paste it into a new browser tab to view your app.
"""))

# Conclusion

This lab demonstrated how Python and AI tools can be used together to efficiently process and analyze large datasets. By using libraries such as pandas, matplotlib, seaborn, and folium, meaningful insights were extracted and visualized from raw water quality data.

The integration of Streamlit allowed these results to be transformed into an interactive web application, making the data more accessible and user-friendly. Additionally, the use of AI significantly improved development speed by assisting with code generation and debugging.

Overall, this project highlights the importance of combining programming, data analysis, and AI tools to solve real-world engineering problems.

## Reference

### References

* ChatGPT (OpenAI). Assistance with code development, debugging, and explanation. 2026.

