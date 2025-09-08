# Kafka with Core Java – Producer & Consumer Examples  

This repository demonstrates how to implement **Apache Kafka Producers and Consumers** using the **Kafka Java Client API** (Core Java, without Spring Boot).  
It covers both **basic and advanced Kafka concepts**, including callbacks, keys, consumer groups, rebalancing, and offset management.  

---

## 📚 Topics Implemented  

### 🔹 Kafka Producer Implementations  
1. **Simple Producer** – Basic producer sending a message to Kafka  
2. **Producer with Callback** – Handle acknowledgments and errors  
3. **Producer with Keys** – Ensures messages with the same key go to the same partition  

### 🔹 Kafka Consumer Implementations  
4. **Simple Consumer** – Reads messages from a Kafka topic  
5. **Consumer with Graceful Shutdown** – Closes safely with shutdown hook  
6. **Consumer inside Consumer Group** – Demonstrates load balancing across consumers  
7. **Consumer with Cooperative Rebalancing** – Uses `CooperativeStickyAssignor` for incremental rebalancing  
8. **Consumer Auto Offset Commit (Manual Commit)** – Shows how to manage offsets explicitly  

