# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

FERA-Analyst is a commodity price curve anomaly detection and feature engineering system. It consists of Jupyter notebooks designed to run in Snowflake Notebooks (Streamlit environment) for analyzing forward curve behavior across multiple commodities (energy, metals, etc.).

## Data Architecture

### Data Sources
- **Source**: `RW_CF_FERA.EXT_CURVEDATA_TIMESERIES` (external curve data)
- **Output Schemas**: `RW_CF_FERA` (row-wise tables), `AN_FERA` (analytics tables)

### Key Data Transformations
The notebooks transform commodity forward curves through this pipeline:
1. **Raw Data**: TRADE_DATE, START_DATE, END_DATE, PRICE per commodity
2. **Pivoted Format**: Each maturity month (M0, M1, M2...) becomes a column, indexed by TRADE_DATE
3. **Feature Extraction**: Statistical metrics, technical indicators, anomaly scores
4. **Output**: Both pivoted (wide) and unpivoted (long) formats to Snowflake tables

### Data Flow
```
RW_CF_FERA.EXT_CURVEDATA_TIMESERIES
  ↓
Pivot by maturity months (MAT_MONTH)
  ↓
Feature Engineering → AN_FERA.* / RW_CF_FERA.* tables
```

## Notebook Architecture

### 1. FERA Notebook Curve Behavior Detection V1
**Purpose**: Basic curve behavior analysis and baseline feature creation

**Key Functions**:
- `build_trade_date_vectors()`: Pivots raw data to TRADE_DATE × maturity month matrix
- `compute_zscore()`: Rolling z-scores with windows [2, 10, 20, 60]
- `calculate_ema()`: Exponential moving averages for baseline smoothing
- `write_2_snowflake()`: Writes DataFrames to Snowflake tables

**Outputs**:
- `AN_FERA.CDS_PRICE_CURVES_ALL` (pivoted prices)
- `RW_CF_FERA.CDS_PRICE_CURVES_ALL` (unpivoted prices)
- `AN_FERA.CDS_ZSCORE_FULLW_ALL` (z-scores)
- `AN_FERA.EMA_ALL` (exponential moving averages)
- `AN_FERA.CDS_SPREAD_ALL` (commodity spreads, e.g., JKM-TTF)

### 2. FERA_FEATURE_ENGINEERING_V2.ipynb
**Purpose**: Comprehensive feature engineering for ML/anomaly detection

**Configuration** (cell with `# Configuration`):
- `WINDOWS = [2, 10, 20, 60]`: Rolling window sizes for all metrics
- Technical indicator periods (RSI=14, MACD=12/26/9, Bollinger=20, ATR=14, ADX=14)

**Feature Categories**:
- **Returns**: Simple returns, log returns (multi-period)
- **Volatility**: Rolling volatility, Parkinson volatility, realized variance
- **Statistical Moments**: Rolling skewness, kurtosis, Jarque-Bera test
- **Technical Indicators**: RSI, Stochastic Oscillator, Williams %R, Rate of Change
- **Curve Shape**: Term structure metrics, Nelson-Siegel parameters, polynomial coefficients

### 3. FERA_CROSS_COMMODITY_ANOMALY_V2.ipynb
**Purpose**: Unified anomaly detection pipeline with multiple algorithms

**Configuration**:
- `WINDOWS = [2, 10, 20, 60]`
- `TABLE_PREFIX = 'AN_FERA'`

**Anomaly Detection Methods**:
- **Univariate**: Z-score, Modified Z-score (robust), Grubbs' test, Generalized ESD test
- **Multivariate**: Mahalanobis distance, PCA anomaly scores, ICA anomaly detection, Hotelling's T²
- **Time Series**: ARIMA residual anomaly, EWMA volatility, STL decomposition, CUSUM
- **Change Point**: PELT algorithm
- **Ensemble**: Relative anomaly scores, adjusted ensemble scores, probabilistic ensemble, soft ensemble scores

**Pipeline Flow**:
1. Data pull from Snowflake
2. Pivot to wide format per commodity
3. Compute features (returns, volatility, term structure)
4. Run anomaly detection algorithms (multiple methods in parallel)
5. Ensemble scoring (combine multiple signals)
6. Write results to Snowflake

### 4. FERA_STATISTICAL_ANOMALY_DETECTION.ipynb
**Purpose**: Focused statistical anomaly detection methods

**Organized Sections**:
- Section 2: Univariate methods (Z-score, Modified Z-score, Grubbs, ESD)
- Section 3: Multivariate methods (Mahalanobis, PCA, ICA, Hotelling's T²)
- Section 4: Time series methods (ARIMA, GARCH, STL)
- Section 5: Change point detection (CUSUM, PELT)

## Key Implementation Patterns

### Pivoting Pattern
All notebooks use a consistent pattern for pivoting commodity data:
```python
# 1. Add maturity month column
df["MAT_MONTH"] = pd.to_datetime(df["START_DATE"]).dt.to_period("M")

# 2. Pivot with duplicate handling
pivot = df.pivot_table(
    index="TRADE_DATE",
    columns="MAT_MONTH",
    values="PRICE",
    aggfunc="first"  # or "mean" or "last"
)

# 3. Sort columns by maturity (M0, M1, M2...)
pivot = pivot.reindex(sorted(pivot.columns, key=lambda c: int(str(c)[1:])), axis=1)
```

### Rolling Window Calculations
Standard windows: `[2, 10, 20, 60]` days
- Window=2: Day-over-day percentage change
- Window=10: Short-term trends (2 weeks)
- Window=20: Medium-term (1 month)
- Window=60: Long-term (3 months)

### Forward Columns Pattern
"Forward columns" refer to maturity month columns (M0, M1, M2...) containing prices:
```python
forward_cols = [c for c in df.columns if c not in ['TRADE_DATE', 'COMMODITY']]
```

### Snowflake Session
All notebooks use Snowpark session:
```python
from snowflake.snowpark.context import get_active_session
session = get_active_session()
```

## Running the Notebooks

### Prerequisites
- Snowflake account with access to `RW_CF_FERA` schema
- Snowflake Notebooks environment (Streamlit)
- Python packages: pandas, numpy, scipy, sklearn, statsmodels, streamlit, snowflake-snowpark-python

### Execution Order
1. **FERA Notebook Curve Behavior Detection V1** (baseline)
2. **FERA_FEATURE_ENGINEERING_V2** (features)
3. **FERA_STATISTICAL_ANOMALY_DETECTION** or **FERA_CROSS_COMMODITY_ANOMALY_V2** (anomaly detection)

### Typical Workflow
1. Pull data from `RW_CF_FERA.EXT_CURVEDATA_TIMESERIES`
2. Parse commodity names (handle special cases: reuters_1730, oil_eod_fc, lng_eod_fc)
3. Pivot data per commodity into wide format
4. Compute features/metrics with rolling windows
5. Run anomaly detection algorithms
6. Write results to both pivoted (AN_FERA) and unpivoted (RW_CF_FERA) tables

## Common Modifications

### Adding a New Commodity
1. Ensure data exists in `RW_CF_FERA.EXT_CURVEDATA_TIMESERIES`
2. Update commodity name parsing logic if needed (see container/bucket splitting)
3. No code changes needed - notebooks process all commodities automatically

### Adding a New Window Size
1. Update `windows` or `WINDOWS` configuration list
2. All metrics will automatically compute for new window

### Adding a New Anomaly Detection Method
1. Add function in appropriate section (univariate/multivariate/time-series)
2. Follow naming convention: `compute_*()` or `*_anomaly_detection()`
3. Ensure function accepts `df, forward_cols, window` parameters
4. Return DataFrame with TRADE_DATE, COMMODITY, WINDOW columns + metric columns
5. Add to ensemble scoring if desired

### Modifying Output Tables
Update `write_2_snowflake()` calls at end of notebook with desired table names.

## Important Constraints

### Data Quality
- Duplicate handling: Use `duplicate_policy` in `build_trade_date_vectors()` (options: "first", "mean", "last")
- Missing data: Algorithms handle NaN values differently - check `min_periods` in rolling calculations
- Date filtering: Most queries use `WHERE START_DATE < '2029-01-01'` to exclude far-future contracts

### Computational Considerations
- Large datasets: Some anomaly methods (ICA, ARIMA) can be slow on full history
- Memory: Pivoted format creates wide DataFrames (one column per maturity month)
- Rolling calculations: Higher windows require more historical data, early dates will be NaN

### Snowflake-Specific
- All notebooks are designed for Snowflake Notebooks environment (not standard Jupyter)
- Use `session.create_dataframe()` to convert pandas → Snowpark DataFrame
- Write mode options: "overwrite", "append"
- Table names are case-sensitive in Snowflake
