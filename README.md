
# 🧭 **Spring Cloud Monitoring Documentation**

## **Plan → Document → Development → Build → Test → Release → Monitor**

### **Objective**

To establish a centralized monitoring architecture for all Microservices (MS#) using **Spring Boot Actuator** and **Spring Cloud Admin Server**, integrated with **Zipkin** and **Sleuth** for distributed tracing.

---

## 📝 **1. PLAN**

### **Purpose**

In a microservices architecture, multiple independent services run simultaneously. Monitoring and managing their health, configurations, and performance is essential.

The goal is to implement:

- **Spring Boot Actuator** → For exposing operational endpoints.
- **Spring Cloud Admin Server** → For GUI-based centralized monitoring.
- **Zipkin & Sleuth** → For tracing requests across services.

---

## 📘 **2. DOCUMENT**

### **Monitoring Tools Overview**

| Tool | Purpose | Description |
| --- | --- | --- |
| **Spring Boot Actuator** | Operational endpoints | Provides production-ready endpoints for metrics, health, environment, etc. |
| **Spring Cloud Admin Server** | Centralized GUI | Monitors multiple microservices’ actuator endpoints in one dashboard. |
| **Zipkin & Sleuth** | Distributed Tracing | Tracks and visualizes requests as they propagate through microservices. |

---

## ⚙️ **3. DEVELOPMENT**

### **A. Spring Boot Actuator Setup**

### **Step 1: Add Actuator Dependency**

Add the following to your microservice’s `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

```

### **Step 2: Enable Actuator Endpoints**

Add the following in `application.properties` or `application.yml`:

```
management.endpoints.web.exposure.include=*
# Optional: expose only specific endpoints
# management.endpoints.web.exposure.include=health,info,beans,env

```

### **Step 3: Access Endpoints**

Once the service is running:

```
http://localhost:<port>/actuator

```

Examples:

```
http://localhost:8082/actuator/health
http://localhost:8082/actuator/beans
http://localhost:8082/actuator/env

```

**Notes:**

- If no endpoints are specified, only `health` (and `info` for older versions) will be active by default.
- Actuator endpoints provide crucial data such as health status, environment variables, mappings, heap, threads, and caches.

---

### **B. Spring Cloud Admin Server Setup**

### **1. Create Admin Server Application**

**Project Name:** `SpringCloudAdminServer`

**Dependencies:**

- Spring Boot Admin Server
- Spring Boot Starter Web
- (Optional) Eureka Client, if using service discovery

**Main Class:**

```java
@SpringBootApplication
@EnableAdminServer
public class SpringCloudAdminServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringCloudAdminServerApplication.class, args);
    }
}

```

**application.properties:**

```
server.port=9999
spring.application.name=admin-server

```

---

### **2. Configure Each Microservice (MS#)**

Each MS# that needs to be monitored must include **Actuator** and **Admin Client** dependencies.

**Dependencies (in `pom.xml`):**

```xml
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

```

**application.properties:**

```
# Actuator Configuration
management.endpoints.web.exposure.include=*

# Register with Admin Server
spring.boot.admin.client.url=http://localhost:9999

```

---

### **C. Execution Order**

1. **Start Core Services:**
    - Eureka Server (if using Service Discovery)
    - Config Server (if centralized configuration is enabled)
    - Admin Server
2. **Start Microservices:**
    - Start each MS# instance after core services.

**Access URLs:**

- Eureka: `http://localhost:8761/`
- Config Refresh: `http://localhost:8888/actuator/refresh`
- Admin Server Dashboard: `http://localhost:9999/applications`

---

## 🧩 **4. BUILD**

Use Maven or Gradle build tools.

```bash
mvn clean install

```

or

```bash
gradle build

```

Ensure all services build successfully before deployment.

---

## 🧪 **5. TEST**

### **Verification Steps**

- Access each service’s actuator endpoints manually to verify activation.
- Check Admin Server Dashboard for all connected MS# applications.
- Verify real-time health and status updates in the GUI.

### **Optional Distributed Tracing:**

Integrate **Zipkin** and **Sleuth** for trace analysis.

**Dependencies:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>

```

**application.properties:**

```
spring.zipkin.base-url=http://localhost:9411/
spring.sleuth.sampler.probability=1.0

```

**Zipkin Dashboard:**

`http://localhost:9411/`

---

## 🚀 **6. RELEASE**

- Deploy services to target environments (e.g., AWS EC2, Kubernetes, Docker).
- Ensure Admin Server has network access to all MS# actuator endpoints.
- Secure endpoints with authentication if needed.

---

## 🧠 **7. MONITOR**

Once deployed:

- Access the Admin Server GUI (`http://localhost:9999`) to view:
    - Service Health
    - Metrics
    - Logs
    - Environment details
- Use Zipkin (`http://localhost:9411`) to view request traces and latency.

**Tools Summary:**

| Tool | Function | Access URL |
| --- | --- | --- |
| Admin Server | GUI for monitoring MS# | `http://localhost:9999` |
| Actuator | Production-ready endpoints | `/actuator` |
| Zipkin | Distributed tracing dashboard | `http://localhost:9411` |

---

## ✅ **Conclusion**

By integrating **Spring Boot Actuator** with **Spring Cloud Admin Server**, supported by **Zipkin** and **Sleuth**, your system achieves:

- Centralized health and metrics visualization.
- Real-time microservice monitoring.
- End-to-end request tracing.
- Faster debugging and better operational insights.

---