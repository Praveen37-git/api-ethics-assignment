**Task 1 — Classify and Handle PII Fields**

**Direct PII**
full_name, email

**Indirect PII**
date_of_birth, zip_code, job_title, diagnosis_notes

- **full_name**: Pseudonymize - As direct PII, replace with a unique identifier to protect individual identity while maintaining data relationships for analysis.
- **email**: Drop - Direct PII that is not essential for health statistics research and poses a high risk of re-identification through contact information.
- **date_of_birth**: Mask - Convert to age or age group to reduce temporal precision and minimize the risk of combining with other data for identification.
- **zip_code**: Mask - Generalize to broader geographic areas (e.g., state level) to prevent location-based re-identification while retaining regional insights.
- **job_title**: Pseudonymize - Replace with standardized job categories to preserve occupational analysis without revealing specific identifying details.
- **diagnosis_notes**: Mask - Redact or remove any embedded PII within the notes, as they contain sensitive health information that could lead to re-identification if shared directly.

**Task 2 — Audit the API Script for Ethical Compliance**

import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])

# Store all records permanently in company database
save_to_database(records)

**Ethical or TOS violations**

1. **Hardcoded API Key**: The API key is hardcoded directly in the script as a string literal. This is a security risk because sensitive credentials can be exposed in version control systems, logs, or shared code. Many APIs' Terms of Service require secure handling of keys, and ethically, it endangers data privacy if the key is compromised.  
   **Corrected Code**:  
   ```python
   import os
   API_KEY = os.getenv("API_KEY")  # Load from environment variable
   ```

2. **Lack of Rate Limiting**: The script sends 100 requests in rapid succession without any delays, which can violate the API's rate limits, potentially leading to account suspension or bans under the TOS. Ethically, this constitutes unfair use of the service and could overload the server.  
   **Corrected Code**:  
   ```python
   import time
   # ... existing code ...
   for page in range(1, 101):
       response = requests.get(API_URL, params={"page": page, "key": API_KEY})
       data = response.json()
       records.extend(data["results"])
       time.sleep(1)  # Add 1-second delay between requests
   ```


