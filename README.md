# 🧠 Amazon Bedrock Agent Architecture

This project demonstrates how to use **Amazon Bedrock** as an LLM Agent to coordinate multiple **AWS Lambda functions** for flight search automation.

![Architecture Diagram](architecture/bedrock-agent-architecture.png)

---

## 🚀 Overview

The system interprets a natural language query such as:

> “Find flights from Toronto to Paris on Nov 4”

Using **Amazon Bedrock’s LLM Agent**, it:
1. Extracts intent, origin, destination, and date.
2. Calls a Lambda function to convert city names → IATA codes.
3. Calls another Lambda function to fetch flight info using those codes.

---

## 🧩 Components

### 🟢 Amazon Bedrock (LLM Agent)
- Parses user requests in plain language.
- Triggers actions via AWS Lambda based on identified tasks.

### 🟧 AWS Lambda: `GetIATACode`
Maps a city name to its IATA airport code.

```python
# lambdas/get_iata_code/index.py
def lambda_handler(event, context):
    city_to_code = {
        "Toronto": "YYZ",
        "Paris": "CDG",
        "New York": "JFK",
        "London": "LHR"
    }
    city = event.get("city")
    return {"iata_code": city_to_code.get(city, "UNKNOWN")}
