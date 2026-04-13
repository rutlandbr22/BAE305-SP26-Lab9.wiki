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

###Repository & App

GitHub Repository:
()

Streamlit App URL:
(import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import folium
from streamlit_folium import st_folium

# --- Data Loading (Re-run for self-contained Streamlit app) ---
# In a real Streamlit app, you might cache this data loading.
@st.cache_data
def load_data():
    try:
        df_stations = pd.read_csv('sample_data/station.csv')
        df_narrow = pd.read_csv('sample_data/narrowresult.csv')

        # Convert 'ActivityStartDate' to datetime objects for df_narrow
        df_narrow['ActivityStartDate'] = pd.to_datetime(df_narrow['ActivityStartDate'], errors='coerce')

        # Select relevant columns and merge dataframes
        df_stations_subset = df_stations[['MonitoringLocationIdentifier', 'LatitudeMeasure', 'LongitudeMeasure', 'MonitoringLocationName']].drop_duplicates(subset=['MonitoringLocationIdentifier'])
        df_narrow_subset = df_narrow[['MonitoringLocationIdentifier', 'CharacteristicName', 'ResultMeasureValue', 'ActivityStartDate', 'ResultMeasure/MeasureUnitCode']]

        df_merged = pd.merge(df_narrow_subset, df_stations_subset, on='MonitoringLocationIdentifier', how='left')

        # Drop rows where location data is missing after merge
        df_merged.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure', 'ActivityStartDate', 'ResultMeasureValue'], inplace=True)

        # Ensure ResultMeasureValue is numeric
        df_merged['ResultMeasureValue'] = pd.to_numeric(df_merged['ResultMeasureValue'], errors='coerce')
        df_merged.dropna(subset=['ResultMeasureValue'], inplace=True)

        return df_merged

    except FileNotFoundError:
        st.error("Error: 'station.csv' or 'narrowresult.csv' not found. Please ensure the files are in the 'sample_data' directory.")
        st.stop()
    except Exception as e:
        st.error(f"An error occurred during data loading: {e}")
        st.stop()

df_merged = load_data()

# --- Streamlit App Layout ---
st.set_page_config(layout="wide")
st.title("Water Quality Time Series Trends and Monitoring Locations")

if df_merged is not None and not df_merged.empty:
    unique_characteristics = sorted(df_merged['CharacteristicName'].unique().tolist())

    st.subheader("Time Series Trends")
    # Use st.columns for side-by-side plots
    col1, col2 = st.columns(2)

    with col1:
        st.header("Chart 1")
        selected_char_1 = st.selectbox(
            'Select Characteristic for Chart 1:',
            unique_characteristics,
            index=0, # Default to the first characteristic
            key='char_select_1'
        )

        df_filtered_char_1 = df_merged[df_merged['CharacteristicName'] == selected_char_1].copy()
        df_filtered_char_1.sort_values(by='ActivityStartDate', inplace=True)

        fig1, ax1 = plt.subplots(figsize=(10, 6))
        if not df_filtered_char_1.empty:
            sns.lineplot(
                data=df_filtered_char_1,
                x='ActivityStartDate',
                y='ResultMeasureValue',
                hue='MonitoringLocationName',
                marker='o',
                palette='tab10',
                ax=ax1
            )
            ax1.set_title(f'Trend for {selected_char_1}', fontsize=14)
            ax1.set_xlabel('Activity Start Date', fontsize=12)
            unit_code_1 = df_filtered_char_1['ResultMeasure/MeasureUnitCode'].iloc[0] if not df_filtered_char_1['ResultMeasure/MeasureUnitCode'].empty else ''
            ax1.set_ylabel(f'{selected_char_1} Value ({unit_code_1})', fontsize=12)
            ax1.grid(True, linestyle='--', alpha=0.7)
            ax1.tick_params(axis='x', rotation=45, ha='right')
            ax1.legend(title='Location', bbox_to_anchor=(1.05, 1), loc='upper left')
        else:
            ax1.text(0.5, 0.5, f"No data for {selected_char_1}", horizontalalignment='center', verticalalignment='center', transform=ax1.transAxes, fontsize=12)
            ax1.set_title(f'Trend for {selected_char_1}', fontsize=14)
        plt.tight_layout()
        st.pyplot(fig1)

    with col2:
        st.header("Chart 2")
        # Ensure a different default characteristic if available
        default_index_2 = 1 if len(unique_characteristics) > 1 else 0
        selected_char_2 = st.selectbox(
            'Select Characteristic for Chart 2:',
            unique_characteristics,
            index=default_index_2,
            key='char_select_2'
        )

        df_filtered_char_2 = df_merged[df_merged['CharacteristicName'] == selected_char_2].copy()
        df_filtered_char_2.sort_values(by='ActivityStartDate', inplace=True)

        fig2, ax2 = plt.subplots(figsize=(10, 6))
        if not df_filtered_char_2.empty:
            sns.lineplot(
                data=df_filtered_char_2,
                x='ActivityStartDate',
                y='ResultMeasureValue',
                hue='MonitoringLocationName',
                marker='o',
                palette='tab10',
                ax=ax2
            )
            ax2.set_title(f'Trend for {selected_char_2}', fontsize=14)
            ax2.set_xlabel('Activity Start Date', fontsize=12)
            unit_code_2 = df_filtered_char_2['ResultMeasure/MeasureUnitCode'].iloc[0] if not df_filtered_char_2['ResultMeasure/MeasureUnitCode'].empty else ''
            ax2.set_ylabel(f'{selected_char_2} Value ({unit_code_2})', fontsize=12)
            ax2.grid(True, linestyle='--', alpha=0.7)
            ax2.tick_params(axis='x', rotation=45, ha='right')
            ax2.legend(title='Location', bbox_to_anchor=(1.05, 1), loc='upper left')
        else:
            ax2.text(0.5, 0.5, f"No data for {selected_char_2}", horizontalalignment='center', verticalalignment='center', transform=ax2.transAxes, fontsize=12)
            ax2.set_title(f'Trend for {selected_char_2}', fontsize=14)
        plt.tight_layout()
        st.pyplot(fig2)

    st.subheader("Monitoring Locations by Characteristic")
    # Aggregate to get the latest measurement for each station and characteristic
    df_latest_measurement = df_merged.sort_values(by='ActivityStartDate', ascending=False) \
                                     .drop_duplicates(subset=['MonitoringLocationIdentifier', 'CharacteristicName'])

    # Create a base map centered around the average latitude and longitude of the merged data
    center_lat = df_latest_measurement['LatitudeMeasure'].mean()
    center_lon = df_latest_measurement['LongitudeMeasure'].mean()
    station_characteristic_map = folium.Map(location=[center_lat, center_lon], zoom_start=7)

    # Get unique characteristic names to create separate layers
    map_unique_characteristics = df_latest_measurement['CharacteristicName'].unique()

    for char_name in map_unique_characteristics:
        # Create a feature group for each characteristic, which can be toggled on/off
        feature_group = folium.FeatureGroup(name=char_name)

        # Filter data for the current characteristic
        df_char_filtered = df_latest_measurement[df_latest_measurement['CharacteristicName'] == char_name]

        # Add markers for each unique monitoring location within this characteristic group
        for index, row in df_char_filtered.iterrows():
            popup_text = f"<b>Station:</b> {row['MonitoringLocationName']}<br>" \
                         f"<b>Characteristic:</b> {row['CharacteristicName']}<br>" \
                         f"<b>Last Measured Value:</b> {row['ResultMeasureValue']} {row['ResultMeasure/MeasureUnitCode']}<br>" \
                         f"<b>Last Activity Date:</b> {row['ActivityStartDate'].strftime('%Y-%m-%d')}"

            folium.Marker(
                location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
                popup=popup_text,
                tooltip=row['MonitoringLocationName'] # Show station name on hover
            ).add_to(feature_group)

        # Add the feature group to the map
        feature_group.add_to(station_characteristic_map)

    # Add a layer control to the map so the user can toggle characteristic layers
    folium.LayerControl().add_to(station_characteristic_map)

    # Display the map in Streamlit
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

