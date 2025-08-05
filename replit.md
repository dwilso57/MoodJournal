# Overview

A Streamlit-based mood tracking and journaling application that allows users to log daily moods, write journal entries, and analyze patterns over time. The app provides comprehensive analytics, calendar views, historical data browsing, and data export capabilities to help users understand their emotional well-being trends.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: Streamlit web framework for rapid development and deployment
- **Multi-page Structure**: Organized using Streamlit's native multi-page app architecture with separate page files
- **Interactive Visualizations**: Plotly integration for creating dynamic charts and graphs
- **Responsive Design**: Custom CSS styling with a two-column layout and sidebar navigation

## Data Storage
- **File-based Storage**: CSV file system for persistent data storage (mood_log.csv)
- **Data Management**: Centralized DataManager class handling all CRUD operations
- **Data Structure**: Simple schema with date, mood rating (1-5), and journal text fields

## Core Components

### Data Layer
- **DataManager**: Handles CSV file operations, data validation, and entry management
- **MoodAnalytics**: Processes mood data to calculate trends, patterns, and statistical insights
- **Data Validation**: Ensures data integrity and handles missing files gracefully

### Visualization Layer
- **Plotly Charts**: Line charts, bar charts, heatmaps, and distribution plots
- **Multiple Chart Types**: Trend analysis, weekly patterns, monthly views, and mood distributions
- **Interactive Elements**: Hover effects, zoom capabilities, and customizable date ranges

### User Interface
- **Main Dashboard**: Entry form for logging mood and journal entries
- **Analytics Page**: Comprehensive data analysis with multiple visualization types
- **Calendar View**: Month-by-month mood visualization in calendar format
- **History Browser**: Searchable and filterable list of all mood entries
- **Export Functionality**: Data export in multiple formats (CSV, JSON)

## Design Patterns
- **Session State Management**: Streamlit session state for maintaining navigation and temporary data
- **Caching Strategy**: Resource caching for data manager initialization
- **Component Separation**: Utility modules for analytics, visualizations, and data management
- **Error Handling**: Graceful degradation when no data is available

# External Dependencies

## Core Libraries
- **Streamlit**: Web framework for the user interface
- **Pandas**: Data manipulation and analysis
- **Plotly**: Interactive data visualization and charting
- **NumPy**: Numerical computing support

## Standard Libraries
- **CSV**: File-based data persistence
- **OS**: File system operations
- **Datetime**: Date and time handling
- **Calendar**: Calendar view functionality
- **JSON**: Data export formatting
- **Base64/IO**: File encoding and streaming for exports