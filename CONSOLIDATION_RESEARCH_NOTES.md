# FERA Notebook Consolidation Research Notes

## Research Objective
Investigate how to combine the 4 existing Jupyter notebooks into a single, structured anomaly detection system for market price curve data.

---

## Phase 1: Architecture Analysis

### Current State Assessment

#### Notebooks Inventory
| Notebook | Size | Primary Purpose | Dependencies |
|----------|------|-----------------|--------------|
| V1 Curve Behavior Detection | 26 KB | Baseline: pivoting, z-scores, EMAs | None (entry point) |
| Feature Engineering V2 | 169 KB | Comprehensive feature generation | V1 outputs |
| Cross-Commodity Anomaly V2 | 145 KB | Full anomaly pipeline | V1/V2 concepts |
| Statistical Anomaly Detection | 136 KB | Focused statistical methods | V1/V2 concepts |

#### Redundancy Analysis (CRITICAL FINDING)

**Duplicated Helper Functions (found in 3-4 notebooks each):**
- `_to_datetime_index()` - V1, V2 Feature, V2 Anomaly
- `build_trade_date_vectors()` - V1, V2 Feature, V2 Anomaly
- `write_2_snowflake()` - V1, V2 Feature, V2 Anomaly
- `get_forward_cols()` - V2 Feature, V2 Anomaly

**Duplicated Feature Functions (found in 2 notebooks):**
- `compute_simple_returns()` - Feature V2, Anomaly V2
- `compute_log_returns()` - Feature V2, Anomaly V2
- `compute_rolling_volatility()` - Feature V2, Anomaly V2 (TWICE in Anomaly!)
- `compute_term_structure_metrics()` - Feature V2, Anomaly V2
- `compute_nelson_siegel_params()` - Feature V2, Anomaly V2
- `compute_polynomial_coefficients()` - Feature V2, Anomaly V2
- `compute_rolling_skewness()` - Feature V2, Anomaly V2
- `compute_rolling_kurtosis()` - Feature V2, Anomaly V2
- `compute_jarque_bera()` - Feature V2, Anomaly V2
- `compute_rsi()` - Feature V2, Anomaly V2
- `compute_stochastic_oscillator()` - Feature V2, Anomaly V2
- `compute_williams_r()` - Feature V2, Anomaly V2
- `compute_roc()` - Feature V2, Anomaly V2

**Duplicated Configuration:**
- `WINDOWS = [2, 10, 20, 60]` - All 4 notebooks
- Session initialization - All 4 notebooks
- Import blocks - All 4 notebooks

**Estimated Code Duplication: ~40-50% across notebooks**

---

## Phase 2: Hypothesis Development

### Hypothesis Tree

```
CONSOLIDATION APPROACH
├── H1: Single Monolithic Notebook
│   ├── Confidence: 45%
│   ├── Pros: Simple, all-in-one, easy deployment
│   └── Cons: Large file, hard to maintain, slow to load
│
├── H2: Modular Single Notebook with Sections
│   ├── Confidence: 75% ★ CURRENT LEADER
│   ├── Pros: Organized, clear sections, single deployment
│   └── Cons: Still one large file, section navigation
│
├── H3: Python Module + Thin Notebook
│   ├── Confidence: 60%
│   ├── Pros: Clean separation, reusable code, testable
│   └── Cons: Snowflake Notebooks may not support external modules easily
│
└── H4: Orchestrated Multi-Notebook Pipeline
    ├── Confidence: 35%
    ├── Pros: Keep current structure, flexibility
    └── Cons: Doesn't address redundancy, complex orchestration
```

### Hypothesis Details

#### H1: Single Monolithic Notebook
**Description:** Merge all code into one large notebook with minimal structure.
**Risk:** Could become unwieldy (~500 KB, 3000+ lines)
**Confidence: 45%** - Too large for practical maintenance

#### H2: Modular Single Notebook with Clear Sections ★
**Description:** One notebook with well-defined sections, shared utilities at top, progressive feature/anomaly sections.
**Structure Vision:**
```
Section 0: Configuration & Imports
Section 1: Shared Utilities
Section 2: Data Ingestion & Pivoting
Section 3: Feature Engineering
Section 4: Anomaly Detection (Univariate)
Section 5: Anomaly Detection (Multivariate)
Section 6: Anomaly Detection (Time Series)
Section 7: Ensemble Scoring
Section 8: Output & Visualization
Section 9: Pipeline Execution
```
**Confidence: 75%** - Best balance for Snowflake Notebooks environment

#### H3: Python Module + Thin Notebook
**Description:** Extract all functions to a Python module (`fera_utils.py`), notebook just orchestrates.
**Challenge:** Snowflake Notebooks run in isolated environment - external module imports may be restricted.
**Confidence: 60%** - Good if module imports work in Snowflake

#### H4: Orchestrated Multi-Notebook Pipeline
**Description:** Keep separate notebooks, create orchestration notebook that calls them.
**Challenge:** Doesn't reduce duplication, just adds complexity.
**Confidence: 35%** - Doesn't solve core problems

---

## Phase 3: Data Flow Mapping

### Current Data Flow
```
┌─────────────────────────────────────────────────────────────────────┐
│                    SNOWFLAKE DATA SOURCE                            │
│            RW_CF_FERA.EXT_CURVEDATA_TIMESERIES                      │
│  (COMMODITY, TRADE_DATE, START_DATE, END_DATE, PRICE)              │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    V1: DATA PREPARATION                             │
│  • Parse commodity names (container/bucket splitting)               │
│  • Pivot: TRADE_DATE × MAT_MONTH matrix                            │
│  • Basic features: z-scores, EMAs                                   │
│  OUTPUT → AN_FERA.CDS_PRICE_CURVES_ALL, etc.                       │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    V2: FEATURE ENGINEERING                          │
│  • Returns (simple, log)                                            │
│  • Volatility (rolling, Parkinson, realized)                        │
│  • Statistical moments (skewness, kurtosis, JB)                    │
│  • Technical indicators (RSI, Stochastic, Williams %R, ROC)        │
│  • Curve structure (Nelson-Siegel, polynomial)                     │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                V3: ANOMALY DETECTION                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │  Univariate  │ │ Multivariate │ │ Time Series  │                │
│  │  • Z-score   │ │ • Mahalanobis│ │ • ARIMA      │                │
│  │  • Mod Z     │ │ • PCA        │ │ • EWMA       │                │
│  │  • Grubbs    │ │ • ICA        │ │ • STL        │                │
│  │  • ESD       │ │ • Hotelling  │ │ • CUSUM/PELT │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                            │                                        │
│                            ▼                                        │
│                   ┌──────────────┐                                 │
│                   │   ENSEMBLE   │                                 │
│                   │   SCORING    │                                 │
│                   └──────────────┘                                 │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    OUTPUT TO SNOWFLAKE                              │
│  • AN_FERA.* (pivoted/analytics)                                   │
│  • RW_CF_FERA.* (unpivoted/row-wise)                              │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Phase 4: Shared Code Inventory

### Core Utilities (to be defined once)
```python
# Data Utilities
_to_datetime_index(df)
build_trade_date_vectors(df, duplicate_policy)
get_forward_cols(df)
write_2_snowflake(df, mode, table_name)

# Rolling Helpers
rolling_mean(group, window)
rolling_sd(group, window)
```

### Feature Functions (to be defined once)
```python
# Price Features
compute_simple_returns(df, price_cols, periods)
compute_log_returns(df, price_cols, periods)

# Volatility Features
compute_rolling_volatility(df, price_cols, windows)
compute_parkinson_volatility(df, price_cols, windows)
compute_realized_variance(df, price_cols, windows)

# Statistical Moments
compute_rolling_skewness(df, price_cols, windows)
compute_rolling_kurtosis(df, price_cols, windows)
compute_jarque_bera(df, price_cols, windows)

# Technical Indicators
compute_rsi(df, price_cols, period)
compute_stochastic_oscillator(df, price_cols, period)
compute_williams_r(df, price_cols, period)
compute_roc(df, price_cols, periods)
calculate_ema(df, window)

# Curve Structure
compute_term_structure_metrics(df, forward_cols)
compute_nelson_siegel_params(df, forward_cols)
compute_polynomial_coefficients(df, forward_cols, degree)
```

### Anomaly Detection Functions (to be defined once)
```python
# Univariate
compute_zscore(df, forward_cols, window)
compute_modified_zscore(df, forward_cols, window)
grubbs_test(data, alpha)
generalized_esd_test(data, max_outliers, alpha)

# Multivariate
compute_mahalanobis_distance(df, forward_cols, window)
compute_pca_anomaly_scores(df, forward_cols, n_components, window)
ica_anomaly_detection(df, forward_cols, n_components)
hotellings_t2_test(df, forward_cols, window)

# Time Series
arima_residual_anomaly(df, forward_cols, order)
ewma_volatility_fixed(df, forward_cols, lam, thresh_std, min_obs)
stl_anomaly_detection(df, forward_cols, period)
compute_cusum(df, forward_cols, threshold)
pelt_change_point_detection(df, forward_cols, penalty)

# Ensemble
compute_relative_anomaly_score(...)
compute_adjusted_ensemble_score(...)
compute_probabilistic_ensemble(...)
compute_soft_ensemble_score(...)
```

---

## Phase 5: Self-Critique & Risk Assessment

### Current Approach Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Consolidated notebook too large | Medium | High | Use collapsible sections, clear navigation |
| Breaking existing functionality | Medium | High | Test each section independently |
| Snowflake env compatibility | Low | High | Test in actual Snowflake Notebooks |
| Performance regression | Low | Medium | Profile critical paths |
| Loss of visualization (Statistical nb) | Medium | Medium | Preserve Plotly integration |

### Questions to Resolve
1. **Does Snowflake Notebooks support external Python modules?** → Affects H3 viability
2. **What's the max practical notebook size for Snowflake?** → Affects H2 implementation
3. **Are there existing table dependencies?** → Affects migration strategy
4. **Should visualization be included or separate?** → Design decision needed

---

## Phase 6: Recommended Structure (H2 Implementation)

### Proposed Unified Notebook Structure

```
FERA_UNIFIED_ANOMALY_DETECTION.ipynb
│
├── [SECTION 0] CONFIGURATION
│   ├── Global imports
│   ├── Snowflake session initialization
│   ├── Configuration parameters (WINDOWS, thresholds, etc.)
│   └── Output table names
│
├── [SECTION 1] CORE UTILITIES
│   ├── _to_datetime_index()
│   ├── build_trade_date_vectors()
│   ├── get_forward_cols()
│   ├── write_2_snowflake()
│   └── Rolling helpers
│
├── [SECTION 2] DATA INGESTION
│   ├── SQL query definition
│   ├── Commodity name parsing
│   ├── Pivot transformation
│   └── Data validation
│
├── [SECTION 3] FEATURE ENGINEERING
│   ├── 3.1 Price Features (returns)
│   ├── 3.2 Volatility Features
│   ├── 3.3 Statistical Moments
│   ├── 3.4 Technical Indicators
│   └── 3.5 Curve Structure Features
│
├── [SECTION 4] ANOMALY DETECTION - UNIVARIATE
│   ├── 4.1 Z-Score Analysis
│   ├── 4.2 Modified Z-Score (Robust)
│   ├── 4.3 Grubbs' Test
│   └── 4.4 Generalized ESD Test
│
├── [SECTION 5] ANOMALY DETECTION - MULTIVARIATE
│   ├── 5.1 Mahalanobis Distance
│   ├── 5.2 PCA Anomaly Scores
│   ├── 5.3 ICA Anomaly Detection
│   └── 5.4 Hotelling's T² Test
│
├── [SECTION 6] ANOMALY DETECTION - TIME SERIES
│   ├── 6.1 ARIMA Residual Analysis
│   ├── 6.2 EWMA Volatility
│   ├── 6.3 STL Decomposition
│   └── 6.4 Change Point Detection (CUSUM, PELT)
│
├── [SECTION 7] ENSEMBLE SCORING
│   ├── 7.1 Relative Anomaly Scores
│   ├── 7.2 Weighted Ensemble
│   ├── 7.3 Probabilistic Ensemble
│   └── 7.4 Soft Ensemble Scoring
│
├── [SECTION 8] VISUALIZATION (Optional)
│   ├── Interactive anomaly plots
│   ├── Curve visualization
│   └── Dashboard components
│
├── [SECTION 9] OUTPUT & PERSISTENCE
│   ├── Write pivoted results (AN_FERA.*)
│   ├── Write unpivoted results (RW_CF_FERA.*)
│   └── Summary statistics
│
└── [SECTION 10] PIPELINE ORCHESTRATION
    ├── Full pipeline execution
    ├── Selective execution (choose methods)
    └── Progress monitoring
```

---

## Confidence Tracker

| Research Phase | Confidence | Notes |
|---------------|------------|-------|
| Redundancy Analysis | 95% | Clear evidence of duplication |
| Data Flow Understanding | 90% | Well-documented in CLAUDE.md |
| H2 Viability | 75% | Best fit for Snowflake env |
| Implementation Complexity | 70% | Need to verify function compatibility |
| Migration Risk | 65% | Some unknowns about dependencies |

---

## Next Steps

1. [ ] Verify Snowflake Notebooks module import capabilities
2. [ ] Create unified notebook skeleton
3. [ ] Migrate utilities section first
4. [ ] Progressively add feature sections
5. [ ] Add anomaly detection sections
6. [ ] Test pipeline execution
7. [ ] Compare outputs with original notebooks

---

## Phase 7: Output Tables Inventory

### Complete Output Tables from V1 Notebook
| Table Name | Format | Content |
|------------|--------|---------|
| `AN_FERA.CDS_PRICE_CURVES_ALL` | Pivoted | Price curves by maturity month |
| `RW_CF_FERA.CDS_PRICE_CURVES_ALL` | Unpivoted | Price curves (MONTH, PRICE) |
| `AN_FERA.CDS_ZSCORE_FULLW_ALL` | Pivoted | Z-scores across windows |
| `AN_FERA.CDS_SPREAD_ALL` | Pivoted | Commodity spreads (JKM-TTF) |
| `RW_CF_FERA.CDS_SPREAD_ALL` | Unpivoted | Spreads |
| `AN_FERA.EMA_ALL` | Pivoted | Exponential moving averages |
| `RW_CF_FERA.EMA_ALL` | Unpivoted | EMAs |
| `AN_FERA.DERIV_W_EMA_ALL` | Pivoted | Derivatives with EMA |
| `RW_CF_FERA.DERIV_W_EMA_ALL` | Unpivoted | Derivatives with EMA |
| `AN_FERA.DERIV_AONE_ALL` | Pivoted | Derivative metrics |
| `RW_CF_FERA.DERIV_AONE_ALL` | Unpivoted | Derivative metrics |

### Unified Notebook Should Write
1. **Price Data**: `AN_FERA.CDS_PRICE_CURVES_UNIFIED` / `RW_CF_FERA.CDS_PRICE_CURVES_UNIFIED`
2. **Features**: `AN_FERA.FEATURES_UNIFIED` / `RW_CF_FERA.FEATURES_UNIFIED`
3. **Anomaly Scores**: `AN_FERA.ANOMALY_SCORES_UNIFIED` / `RW_CF_FERA.ANOMALY_SCORES_UNIFIED`
4. **Ensemble Results**: `AN_FERA.ENSEMBLE_RESULTS_UNIFIED`

---

## Phase 8: Visualization Analysis

### Current Visualization Implementations

**Statistical Anomaly Notebook (Plotly):**
- Interactive anomaly plots with `plotly.express` and `plotly.graph_objects`
- Time series visualizations
- Distribution plots

**Cross-Commodity Anomaly Notebook (Streamlit Dashboard):**
```python
st.title("Cross-Commodity Anomaly Detection Results")
st.header("1. Score Distribution")
st.bar_chart(final_df['ANOMALY_PROBABILITY']...)
st.header("2. Anomaly Type Distribution")
st.bar_chart(type_counts)
st.header("3. Market Coherence Over Time")
st.line_chart(...)
st.header("4. Mean Relative Anomaly Score by Commodity")
st.bar_chart(commodity_scores)
st.header("5. Top Isolated Anomalies")
st.dataframe(isolated.nlargest(20, 'ADJUSTED_ENSEMBLE_SCORE')...)
```

### Recommendation for Unified Notebook
- Include **both** Plotly (for detailed analysis) and Streamlit (for dashboard) visualizations
- Section 8 should be optional/modular
- Consider Streamlit dashboard as final "summary" section

---

## Phase 9: Final Design Recommendation

### RECOMMENDED APPROACH: Modular Single Notebook (H2)

**Confidence Level: 80%** (increased after full analysis)

### Rationale
1. **Snowflake Compatibility**: Single notebook deploys easily
2. **Code Reuse**: Eliminates ~45% duplication
3. **Maintainability**: Clear sections, single source of truth
4. **Flexibility**: Can run sections independently
5. **Visualization**: Can include both Plotly and Streamlit

### Implementation Blueprint

```
FERA_UNIFIED_ANOMALY_DETECTION.ipynb
│
│  ═══════════════════════════════════════════════════════════════
│  PART I: FOUNDATION
│  ═══════════════════════════════════════════════════════════════
│
├── [0] IMPORTS & CONFIGURATION (~50 lines)
│   ├── All imports (pandas, numpy, scipy, sklearn, streamlit, snowpark)
│   ├── WINDOWS = [2, 10, 20, 60]
│   ├── Technical indicator periods
│   ├── Anomaly thresholds
│   └── Output table configuration
│
├── [1] CORE UTILITIES (~150 lines)
│   ├── _to_datetime_index()
│   ├── build_trade_date_vectors()
│   ├── get_forward_cols()
│   ├── write_2_snowflake()
│   └── rolling_mean(), rolling_sd()
│
├── [2] DATA INGESTION (~100 lines)
│   ├── SQL query (from EXT_CURVEDATA_TIMESERIES)
│   ├── Commodity name parsing (container/bucket logic)
│   ├── Pivot transformation
│   ├── Data validation & logging
│   └── Creates: df_pivoted, df_unp, forward_cols
│
│  ═══════════════════════════════════════════════════════════════
│  PART II: FEATURE ENGINEERING
│  ═══════════════════════════════════════════════════════════════
│
├── [3] PRICE FEATURES (~100 lines)
│   ├── compute_simple_returns()
│   ├── compute_log_returns()
│   └── Execution cell
│
├── [4] VOLATILITY FEATURES (~150 lines)
│   ├── compute_rolling_volatility()
│   ├── compute_parkinson_volatility()
│   ├── compute_realized_variance()
│   └── Execution cell
│
├── [5] STATISTICAL MOMENTS (~100 lines)
│   ├── compute_rolling_skewness()
│   ├── compute_rolling_kurtosis()
│   ├── compute_jarque_bera()
│   └── Execution cell
│
├── [6] TECHNICAL INDICATORS (~200 lines)
│   ├── compute_rsi()
│   ├── compute_stochastic_oscillator()
│   ├── compute_williams_r()
│   ├── compute_roc()
│   ├── calculate_ema()
│   └── Execution cell
│
├── [7] CURVE STRUCTURE (~200 lines)
│   ├── compute_term_structure_metrics()
│   ├── compute_nelson_siegel_params()
│   ├── compute_polynomial_coefficients()
│   └── Execution cell
│
│  ═══════════════════════════════════════════════════════════════
│  PART III: ANOMALY DETECTION
│  ═══════════════════════════════════════════════════════════════
│
├── [8] UNIVARIATE ANOMALY DETECTION (~250 lines)
│   ├── compute_zscore()
│   ├── compute_modified_zscore()
│   ├── grubbs_test() + grubbs_critical_value()
│   ├── generalized_esd_test()
│   └── Execution cell (runs all univariate methods)
│
├── [9] MULTIVARIATE ANOMALY DETECTION (~300 lines)
│   ├── compute_mahalanobis_distance()
│   ├── compute_pca_anomaly_scores()
│   ├── ica_anomaly_detection()
│   ├── hotellings_t2_test()
│   └── Execution cell
│
├── [10] TIME SERIES ANOMALY DETECTION (~350 lines)
│   ├── arima_residual_anomaly()
│   ├── ewma_volatility_fixed()
│   ├── stl_anomaly_detection()
│   ├── compute_cusum()
│   ├── pelt_change_point_detection()
│   └── Execution cell
│
│  ═══════════════════════════════════════════════════════════════
│  PART IV: ENSEMBLE & OUTPUT
│  ═══════════════════════════════════════════════════════════════
│
├── [11] ENSEMBLE SCORING (~300 lines)
│   ├── compute_relative_anomaly_score()
│   ├── compute_adjusted_ensemble_score()
│   ├── compute_probabilistic_ensemble()
│   ├── compute_soft_ensemble_score()
│   └── Execution cell (combines all scores)
│
├── [12] VISUALIZATION DASHBOARD (~150 lines)
│   ├── Streamlit dashboard components
│   ├── Score distribution charts
│   ├── Anomaly type distribution
│   ├── Market coherence timeline
│   ├── Commodity anomaly scores
│   └── Top anomalies table
│
├── [13] OUTPUT TO SNOWFLAKE (~100 lines)
│   ├── Write price curves (AN_FERA, RW_CF_FERA)
│   ├── Write features
│   ├── Write anomaly scores
│   ├── Write ensemble results
│   └── Summary statistics
│
└── [14] PIPELINE ORCHESTRATION (~100 lines)
    ├── run_full_pipeline() - Execute all steps
    ├── run_feature_pipeline() - Features only
    ├── run_anomaly_pipeline() - Anomalies only
    ├── Configuration flags for selective execution
    └── Progress logging
```

### Estimated Unified Notebook Size
- **Total Lines**: ~2,200 lines (vs ~4,000 across 4 notebooks)
- **Reduction**: ~45% code reduction
- **Size**: ~120-150 KB (manageable for Snowflake)

---

## Phase 10: Alternative Consideration - Hybrid Approach (H2.5)

### If Single Notebook is Too Large

Consider a **two-notebook hybrid**:

```
FERA_CORE_LIBRARY.ipynb          FERA_ANOMALY_PIPELINE.ipynb
├── [0-1] Config + Utilities      ├── [0] Import from Core
├── [2] Data Ingestion            ├── [1] Run Anomaly Detection
├── [3-7] Feature Engineering     ├── [2] Ensemble Scoring
└── (No execution, just defs)     ├── [3] Visualization
                                  └── [4] Output & Pipeline
```

**Pros**: Cleaner separation, smaller files
**Cons**: Need to manage two files, cross-notebook dependencies

**Confidence: 65%** - Viable fallback if H2 proves too large

---

## Confidence Summary (Final)

| Assessment | Confidence | Status |
|------------|------------|--------|
| Code duplication analysis | 95% | ✅ Complete |
| Data flow mapping | 95% | ✅ Complete |
| Output table inventory | 90% | ✅ Complete |
| H2 design viability | 80% | ✅ High confidence |
| Visualization strategy | 85% | ✅ Include both Plotly & Streamlit |
| Migration risk | 70% | ⚠️ Moderate (test carefully) |
| Performance impact | 75% | ⚠️ Need profiling |

---

## Action Items for Implementation

### Immediate (Required)
1. [x] Complete redundancy analysis
2. [x] Map data flow
3. [x] Design unified structure
4. [ ] Create notebook skeleton with sections
5. [ ] Migrate utilities (Section 1)
6. [ ] Migrate data ingestion (Section 2)

### Short-term (Feature Migration)
7. [ ] Migrate feature engineering (Sections 3-7)
8. [ ] Test feature outputs match originals
9. [ ] Migrate anomaly detection (Sections 8-10)
10. [ ] Test anomaly outputs match originals

### Medium-term (Integration)
11. [ ] Implement ensemble scoring (Section 11)
12. [ ] Add visualization dashboard (Section 12)
13. [ ] Configure output tables (Section 13)
14. [ ] Build pipeline orchestration (Section 14)

### Final (Validation)
15. [ ] End-to-end pipeline test
16. [ ] Compare outputs with original notebooks
17. [ ] Performance benchmarking
18. [ ] Documentation update

---

## Version History
- v1.0 (2025-12-10): Initial research analysis
- v2.0 (2025-12-10): Added output tables, visualization analysis, final design blueprint
