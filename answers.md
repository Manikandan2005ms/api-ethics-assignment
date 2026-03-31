# API Ethics Assignment

Prepared by: Manikandan
Role: Data Analyst (Student)

---

## Task 1 — Classify and Handle PII Fields

### PII Classification and Handling

| Field           | Type of PII    | Action               | Justification                                                 |
| --------------- | -------------- | -------------------- | ------------------------------------------------------------- |
| full_name       | Direct PII     | Drop or Pseudonymize | Directly identifies a person and is not required for analysis |
| email           | Direct PII     | Drop                 | Highly sensitive and unnecessary for research                 |
| date_of_birth   | Indirect PII   | Mask                 | Convert to age or age group to reduce identification risk     |
| zip_code        | Indirect PII   | Mask                 | Use partial zip (e.g., first 3 digits)                        |
| job_title       | Indirect PII   | Generalize           | Can group into categories to avoid rare identification        |
| diagnosis_notes | Sensitive Data | Pseudonymize         | Remove personal identifiers and keep only medical insights    |

---

### Summary

* Direct PII → Remove or pseudonymize
* Indirect PII → Mask or generalize
* Sensitive data → Carefully anonymize

---

## Task 2 — Audit the API Script for Ethical Compliance

### Original Script Issues

---

### Issue 1: Hardcoded API Key

#### Problem

The API key is written directly in the code, which is insecure and violates best practices.

#### Solution

Store API keys securely using environment variables.

```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

response = requests.get(API_URL, params={"page": 1, "key": API_KEY})
```

---

### Issue 2: Excessive Data Collection and No Rate Limiting

#### Problem

The script fetches 100 pages without checking API limits, which may violate Terms of Service.

#### Solution

Limit requests and add delay to respect API rules.

```python
import requests
import time
import os

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []

for page in range(1, 11):  # Limit to 10 pages
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break
    
    data = response.json()
    records.extend(data.get("results", []))
    
    time.sleep(1)  # Respect rate limits

# Store only necessary fields
cleaned_records = [
    {
        "age_group": r.get("date_of_birth"),
        "region": r.get("zip_code"),
        "job_title": r.get("job_title"),
        "diagnosis": r.get("diagnosis_notes")
    }
    for r in records
]

save_to_database(cleaned_records)
```

---

## Conclusion

This assignment demonstrates ethical data handling by applying:

* Data minimization
* Anonymization and masking
* Secure API key management
* Respect for API rate limits

These practices ensure privacy protection and compliance with ethical data standards.

---
