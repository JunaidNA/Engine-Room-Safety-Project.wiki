# **1. Overview**
The Intelligent Engine Room Monitoring System (IERMS) integrates blockchain technology to log safety incidents using a smart contract. This approach ensures that all flame, smoke, and temperature-related events are immutably stored on the Ethereum blockchain. The smart contract allows real-time logging, transparent access, and verifiable incident tracking, offering tamper-proof data integrity especially important for regulatory compliance and auditing in maritime environments.

# **2. Key Features**

Immutable Logging: Incidents are permanently recorded and cannot be altered.
Transparency: Events are visible on the blockchain to any authorized stakeholders.
Decentralization: The contract runs on a public Ethereum test network.
Automation: Incidents are automatically logged upon detection.
Auditability: Every incident is time-stamped and assigned a unique ID.

### **3.3 Functionality**

* **Incident Struct:** Holds each event’s ID, type (flame, smoke, temperature), message, and timestamp.
* **Logging Mechanism:** `logIncident()` function accepts sensor type and event message, creates a log, stores it in a mapping and array, and emits an event.
* **Retrieval Functions:**

  * `getIncident(uint id)` returns a specific log.
  * `getAllIncidents()` retrieves all logs for review or analysis.

### **3.4 Implementation**

The smart contract was written in **Solidity (v0.8.0)** and deployed using **Remix Ethereum IDE** on the **Remix VM (Prague)** environment. The contract was tested using simulated function calls:

```solidity
logIncident("Flame", "🔥 Flame detected near switchboard in Engine room");
logIncident("Smoke", "💨 Smoke detected around fuel pipes in Engine room");
logIncident("Temperature", "🌡️ High temperature detected near exhaust manifold");
```

The incidents were successfully stored and displayed via `getIncident()` and `getAllIncidents()` functions.

### **3.5 Test and Validation**

Testing was conducted via:

* **Function Calls** in Remix UI.
* **Event Logs** to verify emission after each call.
* **State Variables** such as `incidentCount` to confirm increment with each entry.
* **Gas Cost Analysis:** Logging a single incident used \~341356 gas units. At 20 Gwei and ETH = \$3000, the cost is \~\$20.48. This confirms that logging is effective for important events, but batching or Layer-2 solutions may be needed for real-world deployments.

### **3.6 Benefits**

* **Tamper-Proof Storage:** Ensures high data integrity and trustworthiness.
* **Regulatory Compliance:** Provides a transparent and auditable trail for IMO and SOLAS compliance.
* **Remote Access:** Enables shipowners or port authorities to inspect logs from anywhere.
* **Scalability:** Can be integrated with more sensors or extended for automated authority notifications in the future.

---

Let me know if you'd like a **graphic** for this chapter or **a PDF** version of this section for your report.
