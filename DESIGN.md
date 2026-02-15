# 🎨 NexusFlow - System Design Document

## Overview

NexusFlow is a production-ready AI-powered anomaly detection system that uses unsupervised machine learning to identify unknown patterns and deviations in real-time streaming data without requiring labeled training data.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   HTML/CSS   │  │  Chart.js    │  │  JavaScript  │      │
│  │  Dashboard   │  │ Visualizer   │  │   Controls   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTP/SSE
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Flask Web Server (app.py)               │   │
│  │  • REST API Endpoints                                │   │
│  │  • Server-Sent Events Stream                         │   │
│  │  • Request Routing & State Management                │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                       Engine Layer                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          Discovery Engine (engine.py)                │   │
│  │                                                       │   │
│  │  ┌─────────────────┐  ┌──────────────────┐          │   │
│  │  │ AnomalyDetector │  │ ClusterAnalyzer  │          │   │
│  │  │ (Isolation      │  │ (DBSCAN + PCA)   │          │   │
│  │  │  Forest)        │  └──────────────────┘          │   │
│  │  └─────────────────┘                                 │   │
│  │                                                       │   │
│  │  ┌─────────────────┐  ┌──────────────────┐          │   │
│  │  │  AlertSystem    │  │   DataStream     │          │   │
│  │  │  (Severity      │  │   (Simulator)    │          │   │
│  │  │   Thresholds)   │  └──────────────────┘          │   │
│  │  └─────────────────┘                                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      ML/Data Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  scikit-learn│  │    NumPy     │  │   Pandas     │      │
│  │   Models     │  │  Operations  │  │  Processing  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

## Component Design

### 1. Frontend Layer

#### Dashboard (index.html)
- **Purpose**: User interface for monitoring and control
- **Components**:
  - Control panel (Start/Stop/Reset buttons)
  - Real-time metrics display (4 metric cards)
  - Alert feed with severity indicators
  - 4 interactive charts (timeline, distribution, clusters, stats)

#### Styling (style.css)
- **Design Philosophy**: Modern, gradient-based UI with glassmorphism
- **Key Features**:
  - Responsive grid layouts
  - Smooth animations and transitions
  - Color-coded severity levels
  - Mobile-first responsive design

#### Application Logic (app.js)
- **Purpose**: Client-side data handling and visualization
- **Key Functions**:
  - Chart.js initialization and updates
  - Server-Sent Events (SSE) connection management
  - Real-time data buffering and rendering
  - User interaction handling

### 2. Application Layer

#### Flask Server (app.py)
- **Purpose**: Web server and API gateway
- **Endpoints**:
  - `GET /` - Serve dashboard
  - `GET /api/status` - Engine status
  - `GET /api/stream` - SSE data stream
  - `GET /api/clusters` - Cluster analysis data
  - `GET /api/statistics` - Statistical summary
  - `GET /api/history` - Score timeline
  - `GET /api/alerts` - Recent alerts
  - `GET /api/start` - Start detection
  - `GET /api/stop` - Stop detection
  - `GET /api/reset` - Reset engine

- **Threading Model**:
  - Main thread: Flask request handling
  - Background thread: Engine initialization
  - SSE generator: Per-client streaming

### 3. Engine Layer

#### DiscoveryEngine (engine.py)
- **Purpose**: Main orchestrator
- **Responsibilities**:
  - Component lifecycle management
  - Data buffer management
  - Metrics tracking
  - Baseline learning coordination

#### AnomalyDetector
- **Algorithm**: Isolation Forest
- **Key Parameters**:
  - `contamination=0.1` - Expected anomaly rate
  - `n_estimators=100` - Number of trees
  - `random_state=42` - Reproducibility
- **Features**:
  - StandardScaler normalization
  - Anomaly score calculation
  - Binary classification (normal/-1 anomaly)

#### ClusterAnalyzer
- **Algorithms**: 
  - PCA (Principal Component Analysis) - Dimensionality reduction
  - DBSCAN (Density-Based Spatial Clustering) - Pattern discovery
- **Key Parameters**:
  - `eps=0.5` - Neighborhood radius
  - `min_samples=5` - Minimum cluster size
  - `n_components=2` - PCA dimensions for visualization

#### AlertSystem
- **Purpose**: Intelligent anomaly alerting
- **Severity Levels**:
  - CRITICAL: score < -0.5 (red)
  - WARNING: score < -0.3 (orange)
  - NORMAL: score >= -0.3 (no alert)
- **Features**:
  - Alert history buffer (max 100)
  - Timestamp tracking
  - Color-coded severity

#### DataStream
- **Purpose**: Simulated real-time data source
- **Data Generation**:
  - Normal: Multi-dimensional Gaussian with temporal patterns
  - Anomalies: Spikes, shifts, and noise injections
- **Configurable**:
  - `n_features` - Data dimensionality
  - `anomaly_rate` - Injection frequency

## Data Flow

### Initialization Phase
```
1. User starts app.py
2. Flask server initializes
3. Background thread creates DiscoveryEngine
4. Engine generates baseline data (100-200 samples)
5. AnomalyDetector trains Isolation Forest
6. StandardScaler fits normalization parameters
7. Engine status → "ready"
```

### Detection Phase
```
1. User clicks "Start Detection"
2. Frontend opens SSE connection to /api/stream
3. Server starts data generation loop:
   a. DataStream generates next point
   b. AnomalyDetector scores the point
   c. Buffers updated (data, scores, timestamps)
   d. AlertSystem evaluates severity
   e. Data packet serialized to JSON
   f. SSE sends data to client
4. Frontend receives data:
   a. Updates metric cards
   b. Appends to chart datasets
   c. Triggers chart re-renders
   d. Displays alerts if severity > normal
5. Periodic cluster analysis (every 10 points)
6. Loop continues until "Stop" clicked
```

### Visualization Update Flow
```
Timeline Chart: Every data point → append to line chart
Distribution: Every 10 points → recalculate histogram
Clusters: Every 10 points → fetch /api/clusters → scatter plot
Stats: Every data point → update doughnut chart
Alerts: On severity trigger → prepend to alert feed
```

## Design Patterns

### 1. Observer Pattern
- **Implementation**: Server-Sent Events
- **Purpose**: Real-time data push from server to clients
- **Benefits**: Low latency, automatic reconnection, HTTP-based

### 2. Singleton Pattern
- **Implementation**: Global `engine` instance
- **Purpose**: Single source of truth for detection state
- **Thread Safety**: `engine_lock` for concurrent access

### 3. Strategy Pattern
- **Implementation**: Pluggable anomaly detection algorithms
- **Purpose**: Easy algorithm swapping (Isolation Forest → LOF, etc.)
- **Extension Point**: `AnomalyDetector` interface

### 4. Buffer Pattern
- **Implementation**: `deque` with `maxlen`
- **Purpose**: Memory-efficient rolling windows
- **Benefits**: O(1) append/pop, automatic size management

## Scalability Considerations

### Current Limitations
- Single-threaded detection loop
- In-memory data storage
- Simulated data source
- Single-server deployment

### Production Enhancements

#### 1. Data Ingestion
```python
# Replace DataStream with real sources
from kafka import KafkaConsumer
from redis import Redis

class KafkaDataStream:
    def __init__(self, topic):
        self.consumer = KafkaConsumer(topic)
    
    def next(self):
        message = next(self.consumer)
        return parse_message(message.value)
```

#### 2. Persistence
```python
# Add database layer
from sqlalchemy import create_engine
from influxdb import InfluxDBClient

class DataPersistence:
    def __init__(self):
        self.db = InfluxDBClient(host='localhost', port=8086)
    
    def store_anomaly(self, timestamp, score, data):
        self.db.write_points([{
            'measurement': 'anomalies',
            'time': timestamp,
            'fields': {'score': score, 'data': data}
        }])
```

#### 3. Horizontal Scaling
```python
# Multi-worker architecture
from celery import Celery

app = Celery('nexusflow', broker='redis://localhost:6379')

@app.task
def detect_anomaly(data_point):
    return detector.detect(data_point)
```

#### 4. Model Versioning
```python
# MLflow integration
import mlflow

with mlflow.start_run():
    mlflow.sklearn.log_model(detector.model, "isolation_forest")
    mlflow.log_param("contamination", 0.1)
    mlflow.log_metric("detection_rate", rate)
```

## Security Considerations

### Current Implementation
- No authentication/authorization
- No input validation
- No rate limiting
- Local deployment only

### Production Hardening
1. **Authentication**: JWT tokens, OAuth2
2. **Input Validation**: Schema validation, sanitization
3. **Rate Limiting**: Flask-Limiter, Redis-based
4. **HTTPS**: SSL/TLS certificates
5. **CORS**: Restrict origins in production
6. **Secrets Management**: Environment variables, Vault

## Performance Optimization

### Current Performance
- Detection latency: <1ms per point
- Update frequency: 10 Hz (100ms intervals)
- Chart rendering: Throttled updates
- Memory footprint: ~50MB

### Optimization Strategies
1. **Batch Processing**: Process multiple points per iteration
2. **Async I/O**: Use asyncio for non-blocking operations
3. **Caching**: Redis for cluster analysis results
4. **WebSockets**: Replace SSE for bidirectional communication
5. **Chart Decimation**: Downsample data for large datasets

## Technology Stack

### Backend
- **Python 3.9+**: Core language
- **Flask 2.0+**: Web framework
- **scikit-learn 1.0+**: ML algorithms
- **NumPy**: Numerical operations
- **Pandas**: Data manipulation

### Frontend
- **HTML5**: Structure
- **CSS3**: Styling (Grid, Flexbox, Animations)
- **Vanilla JavaScript**: Logic (ES6+)
- **Chart.js 3.x**: Visualization library

### Development
- **Git**: Version control
- **pip**: Dependency management
- **Virtual environments**: Isolation

## Deployment Architecture

### Local Development
```
localhost:5000 → Flask Dev Server → Single Process
```

### Production Deployment
```
Internet → Nginx (Reverse Proxy) → Gunicorn (WSGI) → Flask App
                                  ↓
                            Redis (Cache/Queue)
                                  ↓
                            PostgreSQL (Persistence)
```

## Future Enhancements

### Phase 1: Core Improvements
- [ ] Multiple anomaly detection algorithms (LOF, One-Class SVM)
- [ ] Adaptive threshold learning
- [ ] Feature importance analysis
- [ ] Anomaly explanation (SHAP values)

### Phase 2: Enterprise Features
- [ ] User authentication and multi-tenancy
- [ ] Historical data replay
- [ ] Custom alert rules and notifications
- [ ] Export reports (PDF, CSV)

### Phase 3: Advanced Analytics
- [ ] Time series forecasting
- [ ] Causal analysis
- [ ] Automated root cause detection
- [ ] Integration with monitoring tools (Prometheus, Grafana)

## Conclusion

NexusFlow demonstrates a clean, modular architecture that balances simplicity with extensibility. The separation of concerns across layers enables independent scaling and testing of components. The design prioritizes real-time performance while maintaining code clarity and maintainability.
