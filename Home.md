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


## Discussion

For this lab, it was broken into two sections. First, set up the PID and verify that the code outputs the PID values correctly. Once this was done, we incorporated the PID to affect the robot. This meant that the PID would now tell the robot to move forward or backwards as the error built up. From here, all that was left was to change the Kp, Ki, and Kd values for calibration. This was done until the robot responded at a desired speed without excessive overshooting. The final values for this are listed above in the results Final Values.


# Conclusion

This laboratory exercise demonstrated how feedback systems can be implemented in robotics using sensors and actuators. The ultrasonic sensor was successfully used to measure distance, and the motor driver enabled precise control of robot movement.

By integrating these components, a basic control system was developed that could detect obstacles and automatically stop the robot, preventing collisions. This represents a fundamental application of feedback control systems used in modern engineering.

The lab also introduced the concept of PID control, which can further improve system performance by enabling smoother and more adaptive responses. These principles are widely used in applications such as autonomous vehicles, robotics, and industrial automation.

## Reference

References
* SparkFun Electronics. SparkFun Inventor’s Kit Experiment Guide – Circuit 5B: Remote Control Robot.
        Available at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40

* Arduino. Arduino Language Reference.
        Available at: https://www.arduino.cc/reference/en/

* Beauregard, B. PID Library for Arduino (PID_v2).
        Available through Arduino Library Manager

* ChatGPT (OpenAI). Assistance with code development, debugging, and explanation. 2026.
Used to:
> * Assist in modifying motor control logic
> * Implement ultrasonic sensor integration
> * Develop and refine collision avoidance condition (distance < 10 cm)
> * Provide explanations of code functionality for documentation
