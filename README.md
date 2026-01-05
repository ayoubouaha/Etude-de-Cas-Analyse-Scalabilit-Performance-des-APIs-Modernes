

## Objectif

This project provides an in-depth analysis and comparison of REST, SOAP, GraphQL, and gRPC API technologies. Through extensive load testing and benchmarking, we evaluate each technology across multiple dimensions including performance, scalability, resource consumption, and implementation complexity.

### Key Findings

| Technology | Avg Latency | Throughput | Best For |
|------------|-------------|------------|----------|
| **gRPC** | 28.5ms | 2150 RPS | High-performance microservices |
| **GraphQL** | 35.2ms | 1650 RPS | Mobile apps, flexible queries |
| **REST** | 42.8ms | 1480 RPS | Public APIs, rapid development |
| **SOAP** | 87.3ms | 720 RPS | Enterprise security, legacy systems |

## 🚀 Features

- **Complete API Implementations** for all four technologies
- **Dockerized Environment** for consistent testing
- **Automated Load Testing** with k6 and Locust
- **Real-time Monitoring** using Prometheus and Grafana
- **Comprehensive Benchmarks** across different load scenarios
- **Detailed Documentation** with decision frameworks


## 🔧 Prerequisites

- Docker Desktop 4.25.0+
- Docker Compose 2.0+
- Node.js 18+ (for GraphQL service)
- Java 17+ (for REST/SOAP services)
- 8GB RAM minimum (16GB recommended)
- 10GB free disk space


Expected output:
```
NAME                STATUS              PORTS
postgres            Up                  5432
rest-api            Up                  8080
soap-api            Up                  8081
graphql-api         Up                  4000
grpc-api            Up                  50051
prometheus          Up                  9090
grafana             Up                  3000
```

 **Access the services**
- REST API: http://localhost:8080
- SOAP API: http://localhost:8081/ws
- GraphQL Playground: http://localhost:4000/graphql
- gRPC: localhost:50051
- Grafana Dashboard: http://localhost:3000 (admin/admin)
- Prometheus: http://localhost:9090

## � Project Objectives

This practical assignment aims to:

1. **Compare Performance Across API Technologies** - Evaluate REST, SOAP, GraphQL, and gRPC in a controlled environment
2. **Analyze Scalability** - Determine breaking points and maximum throughput for each technology
3. **Measure Resource Consumption** - Benchmark CPU, memory, and network usage across different load scenarios
4. **Evaluate Implementation Complexity** - Compare development time, lines of code, and learning curves
5. **Provide Decision Framework** - Help select the appropriate API technology based on specific project requirements
6. **Hands-on Experience** - Gain practical knowledge of microservices architecture, load testing, and monitoring tools
7. **Real-world Scenario Testing** - Use a hotel reservation system as a realistic case study for API comparison

## 🧪 Running Tests

### Quick Test (100 users, 2 minutes)
```bash
./run-tests.sh --quick
```

### Full Test Suite (10-1000 users)
```bash
./run-tests.sh --full
```

### Individual API Test
```bash
# Test REST API
./run-tests.sh --api rest --users 100 --duration 5m

# Test GraphQL API
./run-tests.sh --api graphql --users 500 --duration 10m
```

### Custom Load Test
```bash
k6 run --vus 100 --duration 5m tests/k6/rest-load-test.js
```

## 📊 Results Summary

### Performance Comparison (100 concurrent users)

| Metric | REST | SOAP | GraphQL | gRPC | Winner |
|--------|------|------|---------|------|--------|
| **Latency (ms)** | 42.8 | 87.3 | 35.2 | **28.5** | 🥇 gRPC |
| **Throughput (RPS)** | 1480 | 720 | 1650 | **2150** | 🥇 gRPC |
| **CPU Usage (%)** | 26.5 | 40.2 | 30.1 | **22.3** | 🥇 gRPC |
| **Memory (MB)** | 295 | 465 | 360 | **265** | 🥇 gRPC |
| **Error Rate (%)** | 1.8 | 5.2 | 1.4 | **0.9** | 🥇 gRPC |
| **Implementation Time (h)** | **18** | 52 | 35 | 40 | 🥇 REST |
| **Lines of Code** | **920** | 2650 | 1800 | 2050 | 🥇 REST |

### Payload Size Comparison

```
gRPC:    385 bytes  ████████░░░░░░░░░░░░ (52% smaller than REST)
REST:    802 bytes  ███████████████░░░░░
GraphQL: 965 bytes  ██████████████████░░
SOAP:    3245 bytes ████████████████████ (305% larger than REST)
```

### Scalability Breaking Points

| Technology | Breaking Point | Max Throughput | Error Rate at Break |
|------------|----------------|----------------|---------------------|
| gRPC | 950+ users | 780 RPS | 1.95% |
| GraphQL | 620 users | 550 RPS | 3.42% |
| REST | 520 users | 495 RPS | 3.87% |
| SOAP | 380 users | 210 RPS | 7.85% |

## 📁 Project Structure

```
api-comparison/
│
├── services/
│   ├── rest-api/              # Spring Boot REST implementation
│   ├── soap-api/              # Spring WS SOAP implementation
│   ├── graphql-api/           # Apollo GraphQL implementation
│   └── grpc-api/              # gRPC Protocol Buffers implementation
│
├── tests/
│   ├── k6/                    # k6 load test scripts
│   ├── locust/                # Locust test scenarios
│   └── results/               # Test results and reports
│
├── monitoring/
│   ├── prometheus/            # Prometheus configuration
│   ├── grafana/               # Grafana dashboards
│   └── jaeger/                # Distributed tracing
│
├── docs/
│   ├── comparison-report.md   # Detailed analysis report
│   ├── decision-framework.md  # Technology selection guide
│   └── api-documentation/     # API specs for each technology
│
├── docker-compose.yml         # Docker orchestration
├── run-tests.sh              # Test automation script
└── README.md                 # This file
```

## 🛠️ Technologies Used

### Backend Implementations
- **REST**: Spring Boot 3.2.0, Spring Data JPA
- **SOAP**: Spring Web Services 4.0.0, JAXB, WS-Security
- **GraphQL**: Apollo Server 4.0, Node.js 18, Express
- **gRPC**: gRPC Java 1.59.0, Protocol Buffers 3.24

### Database
- PostgreSQL 15 with connection pooling (HikariCP)

### Testing & Monitoring
- **Load Testing**: k6, Locust
- **Monitoring**: Prometheus, Grafana
- **Tracing**: Jaeger
- **Containerization**: Docker, Docker Compose

## 📈 Use Case Recommendations

### Choose REST if:
- ✅ Building public APIs
- ✅ Need rapid development (MVP/prototype)
- ✅ Want maximum simplicity
- ✅ HTTP caching is important
- ✅ Team is small or learning

### Choose SOAP if:
- ✅ Legacy system integration required
- ✅ Enterprise security is critical (WS-Security)
- ✅ Need formal contracts (WSDL)
- ✅ Distributed transactions required
- ✅ Financial/healthcare compliance

### Choose GraphQL if:
- ✅ Building mobile applications
- ✅ Need flexible client queries
- ✅ Want to eliminate over/under-fetching
- ✅ Working with complex relational data
- ✅ Building rich dashboards

### Choose gRPC if:
- ✅ Performance is critical (< 50ms latency)
- ✅ Building microservices architecture
- ✅ Need bidirectional streaming
- ✅ Bandwidth is limited (IoT, mobile)
- ✅ Internal service communication
