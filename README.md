# API-Documentation

### **Authentication APIs**

#### **1. OKTA Token Authentication**

**Purpose:** Retrieve an OKTA Bearer Token for authenticating with Epic API endpoints.
**Base URL:** `https://derivco.okta-emea.com`
**Endpoint:** Token request endpoint (managed internally via `Epic.WebApi.Client.DLL`)
**Authentication Type:** Username / Password
**Token Lifetime:** 2 hours

**Python Implementation:**

```python
import requests
from datetime import datetime, timedelta

def get_okta_token(username, password, client_id="0oa1l6jqqgsJbUHyu0i7", okta_host="derivco.okta-emea.com"):
    """
    Request an OKTA Bearer Token for Epic API access.
    """
    url = f"https://{okta_host}/oauth2/v1/token"
    headers = {'Content-Type': 'application/x-www-form-urlencoded'}
    data = {
        'grant_type': 'password',
        'username': username,
        'password': password,
        'client_id': client_id,
        'scope': 'openid profile email'
    }
    response = requests.post(url, headers=headers, data=data)
    response.raise_for_status()
    token_data = response.json()
    return {
        'token': token_data['access_token'],
        'expiry': datetime.now() + timedelta(hours=2)
    }
```

**Response Structure:**

```json
{
    "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiry": "2025-10-31T14:30:00"
}
```

---

#### **2. Casino Portal Token Authentication**

**Purpose:** Retrieve a Bearer Token for authenticating with the Casino Portal API.
**Base URL:** `https://casinoportal.gameassists.co.uk`
**Endpoint:** `/api/Security/{API_KEY}`
**Authentication Type:** API Key (secured and stored in local DLL metadata)
**Token Lifetime:** 1 hour

**Python Implementation:**

```python
import requests
from datetime import datetime, timedelta

def get_portal_token(api_key, portal_host="casinoportal.gameassists.co.uk"):
    """
    Request a Bearer Token for Casino Portal API access.
    """
    url = f"https://{portal_host}/api/Security/{api_key}"
    response = requests.post(url)
    response.raise_for_status()
    token = response.text  # API returns token string directly
    return {
        'token': token,
        'expiry': datetime.now() + timedelta(hours=1)
    }
```

**Response Structure:**

```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiry": "2025-10-31T15:00:00"
}
```

---

#### **3. Helix ITSM OKTA Token Authentication**

**Purpose:** Generate an OKTA access token for authenticating with the **Helix ITSM API**.
**Base URL:** `<OKTA_TOKEN_URL>` (organization-specific endpoint)
**Authentication Type:** Username/Password (service account)
**Token Lifetime:** ~10 minutes (auto-renewed if expired)

**Python Implementation:**

```python
import requests
from datetime import datetime, timedelta

def get_helix_okta_token(username, password, okta_token_url, okta_auth_header):
    """
    Request an OKTA access token for Helix ITSM API authentication.
    """
    headers = {
        "Accept": "application/json",
        "Authorization": okta_auth_header,
        "Content-Type": "application/x-www-form-urlencoded"
    }

    data = {
        "username": username,
        "password": password,
        "grant_type": "password",
        "scope": "openid roles"
    }

    response = requests.post(okta_token_url, headers=headers, data=data, verify=False)
    response.raise_for_status()

    token_data = response.json()
    return {
        "token": token_data["access_token"],
        "expiry": datetime.now() + timedelta(minutes=10)
    }
```

**Response Structure:**

```json
{
    "token": "eyJraWQiOiJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiry": "2025-10-31T15:00:00"
}
```


---

### **Incident Management APIs**

#### **4. Create New Helix ITSM Incident**

**Purpose:** Create a new incident record in the **Helix ITSM system**.
**Base URL:** `<Helix_ITSM_Base_URL>`
**Endpoint:** `/api/arsys/v1/entry/HPD:IncidentInterface_Create` *(example — replace with actual `$LogIncidentURL`)*
**Authentication Type:** Bearer Token (from Helix OKTA authentication)

**Python Implementation:**

```python
import requests

def create_helix_incident(token, incident_url):
    """
    Create a new incident in the Helix ITSM system.
    """
    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }

    body = {
        "RequestedFor_FirstName": "Bernhard",
        "RequestedFor_LastName": "Heije",
        "Requested_By_FirstName": "Bernhard",
        "Requested_By_LastName": "Heije",
        "Summary": "MIGS CS Test ticket",
        "Status": "New",
        "Urgency": "Medium",
        "Site": "Derivco Durban FP 1",
        "Support_Organization": "Customer Service Desk",
        "Support_Group": "MIGS - Customer Solutions",
        "SupportCompany": "Derivco",
        "Channel": "Quickfire",
        "RemedyUsername": "bernhardh",
        "OperatorId": "56718",
        "Notes": (
            "Casino Gameplay Related To?: Gameplay Assessment\n"
            "Casino ID / Server ID / Product ID: 2512\n"
            "Player ID / MGS Login Name: HQ_97286SZ\n"
            "Game Round / Transaction IDs: 86957"
        )
    }

    response = requests.post(incident_url, headers=headers, json=body, verify=False)
    response.raise_for_status()

    return {
        "success": True,
        "incident_number": response.json().get("IncidentNumber")
    }
```

**Response Structure:**

```json
{
    "success": true,
    "incident_number": "INC0000123456"
}
```

---

#### **5. Get Helix ITSM Incident Details**

**Purpose:** Retrieve details of an incident or request from the **Helix ITSM system**, including parsed description fields.
**Base URL:** `<Helix_ITSM_Base_URL>`
**Endpoint:** `/api/arsys/v1/entry/HPD:IncidentInterface_Get` *(example — replace with actual `$GetIncidentURL`)*
**Authentication Type:** Bearer Token (from Helix OKTA authentication)

**Parameters:**

| Name             | Type     | Description                                           |
| ---------------- | -------- | ----------------------------------------------------- |
| `IncidentNumber` | `string` | Incident or request ID (e.g., `INC12345`, `REQ56789`) |

**Python Implementation:**

```python
import requests

def get_helix_incident(token, incident_number, incident_url):
    """
    Retrieve details for a given incident or request from Helix ITSM.
    """
    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/x-www-form-urlencoded"
    }

    if incident_number.startswith("INC"):
        body = {"incidentID": incident_number}
    elif incident_number.startswith("REQ"):
        body = {"RequestId": incident_number}
    else:
        return {"success": False, "result": "Invalid incident number format"}

    response = requests.post(incident_url, headers=headers, data=body, verify=False)
    if response.text.strip() == "The Incident is not found with provided IncidentNumber/RequestId":
        return {"success": False, "result": response.text}

    data = response.json()

    # Optional: Parse "Notes" field if structured
    description_fields = {}
    if "Notes" in data and data["Notes"]:
        for line in data["Notes"].split("\n"):
            if ": " in line:
                key, value = line.split(": ", 1)
                description_fields[key.strip()] = value.strip()

    return {
        "success": True,
        "result": data,
        "description_fields": description_fields
    }
```

**Response Structure:**

```json
{
    "success": true,
    "result": {
        "IncidentNumber": "INC0000123456",
        "Status": "In Progress",
        "Summary": "Login issue reported by user",
        "Notes": "Player ID: HQ_97286SZ\nGame ID: 2512"
    },
    "description_fields": {
        "Player ID": "HQ_97286SZ",
        "Game ID": "2512"
    }
}
```

---

### **6. Update Helix ITSM Incident**

**Purpose:**
Update an existing **Incident** in the **Helix ITSM system**, such as changing the assigned user, status, status reason, or team notes.

**Base URL:** `<Helix_ITSM_Base_URL>`
**Endpoint:** `/api/arsys/v1/entry/HPD:IncidentInterface_Update` *(example — replace with actual `$UpdateIncidentURL`)*
**Authentication Type:** Bearer Token (from Helix Okta token)

---

#### **Parameters**

| Name             | Type     | Required | Description                                         |
| ---------------- | -------- | -------- | --------------------------------------------------- |
| `IncidentNumber` | `string` | ✅        | The unique incident ID to update (e.g., `INC12345`) |
| `RemedyUsername` | `string` | ❌        | Username of the person to assign the incident to    |
| `Status`         | `string` | ❌        | Updated status (e.g., `Pending`, `In Progress`)     |
| `StatusReason`   | `string` | ❌        | Status reason matching the selected status          |
| `TeamNotes`      | `string` | ❌        | Comments or notes to add to the incident            |

---

#### **Python Implementation**

```python
import requests
import json

def update_helix_incident(token, update_url, incident_number, remedy_username=None,
                          status=None, status_reason=None, team_notes=None):
    """
    Update an existing Helix ITSM incident.
    """

    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }

    body = {"IncidentNumber": incident_number}
    if remedy_username:
        body["RemedyUsername"] = remedy_username
    if status:
        body["Status"] = status
    if status_reason:
        body["StatusReason"] = status_reason
    if team_notes:
        body["TeamNotes"] = team_notes

    try:
        response = requests.post(update_url, headers=headers, data=json.dumps(body), verify=False)
        response.raise_for_status()
        return {"success": True, "result": response.json()}
    except requests.exceptions.RequestException as e:
        return {"success": False, "result": str(e)}
```

---

#### **Example Usage**

```python
token = "<Okta_Access_Token>"
update_url = "<Helix_UpdateIncident_URL>"

response = update_helix_incident(
    token=token,
    update_url=update_url,
    incident_number="INC1240186",
    remedy_username="bernhardh",
    status="Pending",
    status_reason="Customer Feedback Provided",
    team_notes="Updated incident after user confirmation"
)

print(response)
```

---

#### **Sample Response**

```json
{
  "success": true,
  "result": {
    "IncidentNumber": "INC1240186",
    "Status": "Pending",
    "StatusReason": "Customer Feedback Provided",
    "TeamNotes": "Updated incident after user confirmation",
    "Message": "Incident updated successfully"
  }
}
```

---

#### 7. Resolve Remedy Incident

**Purpose:** Update and resolve a specific incident in the Remedy system with required resolution details.
**Base URL:** Remedy API Endpoint (internal – managed via `$ResolveIncidentURL`)
**Method:** `POST`
**Authentication:** Uses Remedy default headers (`Get-QFRemedyDefaultHeader`)

**Required Parameters:**

| Parameter                           | Description                             |
| ----------------------------------- | --------------------------------------- |
| `IncidentNumber`                    | Unique incident ID (e.g., `INC1240248`) |
| `RemedyUsername`                    | Remedy user resolving the incident      |
| `Status`                            | Resolution status (e.g., `Resolved`)    |
| `StatusReason`                      | Reason for resolution                   |
| `ResolutionMethod`                  | Method of resolution                    |
| `DetailedRootCause`                 | Root cause description                  |
| `ServiceCategory`, `Tier1`, `Tier2` | Categorization fields                   |
| `Product`, `Market`, `Site`         | Additional classification info          |
| `ResolutionText`                    | Final resolution note                   |

**PowerShell Implementation (simplified):**

```powershell
$headers = Get-QFRemedyDefaultHeader
$body = @{
    IncidentNumber = "INC1240248"
    RemedyUsername = "bernhardh"
    Status = "Resolved"
    StatusReason = "Customer Follow-Up Required"
    ResolutionMethod = "Remedy"
    DetailedRootCause = "Operator - Insufficient Feedback Received"
    ServiceCategory = "Quickfire"
    ServiceCategoryTier1 = "Operator - Knowledge"
    ServiceCategoryTier2 = "Non-issue"
    Product = "Quickfire"
    Market = "N/A"
    Site = "Malta Quickfire"
    ResolutionText = "Resolution text"
} | ConvertTo-Json

$response = Invoke-RestMethod $ResolveIncidentURL -Method 'POST' -Headers $headers -Body $body -ContentType 'application/json'
```

**Response Structure:**

```json
{
  "Success": true,
  "Result": "Incident Updated Successfully"
}
```

---


### 8. Generate Play Check Report

**Purpose:**
Retrieve a Play Check report for a player using their `Login`, `CasinoID`, and one or more `TransactionID`s.
Play Checks provide detailed game round information, optionally saved as PDF.

**Base URL:**
`https://redirector3.valueactive.eu/casino/default.aspx`

**Method:**
`GET`

**Authentication:**
None (publicly accessible endpoint; player context defined by parameters)

**Required Parameters:**

| Parameter  | Description                                            |
| ---------- | ------------------------------------------------------ |
| `Login`    | Player login ID (not numeric UserID)                   |
| `CasinoID` | Casino or Server ID for the player                     |
| `TransID`  | One or more transaction IDs (comma-separated or array) |

**Optional Parameters:**

| Parameter   | Description                                                                 |
| ----------- | --------------------------------------------------------------------------- |
| `Hostname`  | Alternate Play Check domain (default: `redirector3.valueactive.eu`)         |
| `SavePDF`   | If `True`, saves the Play Check HTML as a PDF                               |
| `NoViewPDF` | If `True`, saves the PDF silently without opening it                        |
| `FileName`  | Base name for saved PDF file(s). Transaction IDs are appended automatically |

**Example Python Implementation:**

```python
import requests
import urllib.parse

def get_playcheck(login, casino_id, trans_ids, hostname="redirector3.valueactive.eu", save_pdf=False, filename_prefix="PlayCheck"):
    """
    Generate PlayCheck URLs or save reports as PDF for given transactions.
    """
    base_url = f"https://{hostname}/casino/default.aspx"
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
    }

    for trans_id in trans_ids:
        params = {
            "applicationID": "1001",
            "ServerID": casino_id,
            "username": urllib.parse.quote(login.strip()),
            "password": "PTS_ADMIN",
            "lang": "en",
            "TransactionID": trans_id,
            "Clienttype": "5"
        }
        response = requests.get(base_url, params=params, headers=headers)
        playcheck_url = response.url
        print(f"PlayCheck URL for {trans_id}: {playcheck_url}")

        if save_pdf:
            import pdfkit
            output_file = f"{filename_prefix}_{trans_id}.pdf"
            pdfkit.from_url(playcheck_url, output_file)
            print(f"Saved: {output_file}")
```

**Example Usage:**

```python
# Single transaction
get_playcheck("Player123", 54321, [100])

# Multiple transactions, save PDFs
get_playcheck("Player123", 54321, [100, 200, 300], save_pdf=True, filename_prefix="CasinoGame")
```

**Response / Output:**

* When viewed: Opens PlayCheck report in browser.
* When `save_pdf=True`: Saves one PDF per transaction.
* Each output PDF includes detailed round data (GameName, CID, MID, ETI if available).

**Typical PlayCheck URL Format:**

```
https://redirector3.valueactive.eu/casino/default.aspx?
applicationID=1001&
ServerID=54321&
username=Player123&
TransactionID=100&
password=PTS_ADMIN&
lang=en&
Clienttype=5
```

---


### **Casino Portal Data Retrieval API**

**Purpose:**
Retrieve information from the **QuickFire Casino Portal API** including casinos, games, operators, currencies, and related credentials.
This API consolidates multiple endpoints under one logical access layer.

**Base URL:**
`https://casinoportal.gameassists.co.uk`

**Authentication:**
Bearer Token (retrieved using `Get-QFPortalToken` API)

**Common Header:**

```json
{
  "Authorization": "Bearer <your_token_here>"
}
```

---

#### **Endpoints Overview**

| Use Case                 | Endpoint                                                | Method | Notes                       |
| ------------------------ | ------------------------------------------------------- | ------ | --------------------------- |
| All Casinos              | `/api/Casino/Ggl/`                                      | GET    | Retrieve all casino details |
| All Games                | `/api/Games/List/`                                      | GET    | Retrieve all games          |
| All Operators            | `/api/Operator/Ggl/`                                    | GET    | Retrieve all operators      |
| Casino by ID             | `/api/Casino/Ggl/{CasinoID}`                            | GET    | One or more casino IDs      |
| Casino by Name           | `/api/Casino/Ggl/Name/Contains/{CasinoName}`            | GET    | Partial match               |
| Casinos by Operator      | `/api/Casino/Ggl/OperatorID/{OperatorID}`               | GET    | Linked to Operator          |
| Games by MID/CID         | `/api/Games/List/` (filter locally)                     | GET    | No direct API filter        |
| Games by Name            | `/api/Games/List/Name/{GameName}`                       | GET    | Partial match               |
| Operator by ID           | `/api/Operator/Ggl/{OperatorID}`                        | GET    | One or more IDs             |
| Currencies by Operator   | `/api/BetSettings/{OperatorID}/Currencies`              | GET    | Defaults to 41662           |
| Operator Security (Prod) | `/api/Passwords/Ggl/BackOffice/{OperatorID}/Production` | GET    | Back office credentials     |
| Operator Security (UAT)  | `/api/Passwords/Ggl/BackOffice/{OperatorID}/UAT`        | GET    | Test credentials            |
| Website Credentials      | `/api/Passwords/Ggl/Website/{CasinoID}`                 | GET    | Casino website access       |

---

#### **Example Python Implementation**

```python
import requests

def get_qfportal_data(endpoint, token, host="casinoportal.gameassists.co.uk"):
    """
    Retrieve data from Casino Portal API using bearer authentication.
    """
    url = f"https://{host}{endpoint}"
    headers = {"Authorization": f"Bearer {token}"}
    response = requests.get(url, headers=headers)
    response.raise_for_status()
    return response.json()

# Example 1: Get Casino details
token = "<YOUR_BEARER_TOKEN>"
casino_id = 54321
casino_data = get_qfportal_data(f"/api/Casino/Ggl/{casino_id}", token)

# Example 2: Search by Game Name
game_name = "Reel Thunder"
games = get_qfportal_data(f"/api/Games/List/Name/{game_name}", token)

# Example 3: Get currencies for an Operator
currencies = get_qfportal_data(f"/api/BetSettings/41662/Currencies", token)
```

---

#### **Sample Response (Casino Info)**

```json
{
  "productId": 54321,
  "productName": "Quickfire Casino",
  "OperatorId": 12345,
  "OperatorName": "ABC Gaming",
  "GamingSystemName": "GGL",
  "HostingSiteId": 1001,
  "marketType": "Production",
  "Environment": "Live",
  "BepType": "Standard",
  "GamingServerId": 98765,
  "loginPrefix": "QFCASINO"
}
```

---

#### **Notes**

* The `CasinoType` defaults to `"Ggl"`.
* Use the `/api/swagger/index.html` page for schema and testing.
* Filtering by `MID` and `CID` must be done client-side (Python) as the API does not provide a direct lookup.
* Response objects vary depending on endpoint type.
* Recommended: cache `/api/Games/List/` results for 24 hours to optimize repeated lookups.

---

## **Player Audit Retrieval API**

**Purpose:**
Retrieve **transaction** or **financial** audit details for a player from the **Back Office Help Desk Express API**.

This API is used for compliance, reporting, and troubleshooting — to analyze player activity, balances, and transaction history between specific dates.

---

### **Base URL**

```
https://api{HostingSiteID}.api.valueactive.eu
```

(Example: `https://api3.api.valueactive.eu` for Malta)

---

### **Endpoints**

| Audit Type        | Endpoint                                                            | Method |
| ----------------- | ------------------------------------------------------------------- | ------ |
| Transaction Audit | `/BackOffice/HelpDeskExpress/v1/financialAudits/transactionDetails` | POST   |
| Financial Audit   | `/BackOffice/HelpDeskExpress/v1/financialAudits/financialDetails`   | POST   |

---

### **Headers**

| Header          | Description              |
| --------------- | ------------------------ |
| `Authorization` | `Bearer <OperatorToken>` |
| `Content-Type`  | `application/json`       |

---

### **Request Body (JSON)**

| Field           | Type              | Required | Description                                                                              |
| --------------- | ----------------- | -------- | ---------------------------------------------------------------------------------------- |
| `UserId`        | int               | ✅        | Player ID whose audit data is being requested                                            |
| `ProductId`     | int               | ✅        | Casino/Product ID                                                                        |
| `StartDate`     | string (ISO 8601) | ✅        | Start date/time in UTC                                                                   |
| `EndDate`       | string (ISO 8601) | ✅        | End date/time in UTC                                                                     |
| `SortDirection` | string            | ✅        | `"1"` = ascending, `"2"` = descending                                                    |
| `moduleFilter`  | object            | Optional | Used only for Transaction Audits (example: `{ "moduleIdMin": 123, "moduleIdMax": 123 }`) |

---

### **Python Example Implementation**

```python
import requests
from datetime import datetime, timedelta

def get_qf_audit(
    token: str,
    hosting_site_id: int,
    user_id: int,
    casino_id: int,
    start_date: datetime = None,
    end_date: datetime = None,
    financial_audit: bool = False,
    module_id: int = None,
    sort_ascending: bool = False,
    no_currency_conversion: bool = False,
    api_host: str = "api.valueactive.eu"
):
    """
    Retrieve player transaction or financial audit from Back Office Help Desk Express API.
    """

    # Prepare endpoint and body
    base_url = f"https://api{hosting_site_id}.{api_host}"
    path = "/BackOffice/HelpDeskExpress/v1/financialAudits/financialDetails" if financial_audit \
           else "/BackOffice/HelpDeskExpress/v1/financialAudits/transactionDetails"
    url = f"{base_url}{path}"

    start_date = start_date or (datetime.utcnow() - timedelta(days=40))
    end_date = end_date or datetime.utcnow()

    body = {
        "UserId": user_id,
        "ProductId": casino_id,
        "StartDate": start_date.strftime("%Y-%m-%dT%H:%M:%SZ"),
        "EndDate": end_date.strftime("%Y-%m-%dT%H:%M:%SZ"),
        "SortDirection": "1" if sort_ascending else "2"
    }

    if module_id and not financial_audit:
        body["moduleFilter"] = {"moduleIdMin": module_id, "moduleIdMax": module_id}

    headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}

    # Retry logic for flaky endpoints
    for attempt in range(3):
        try:
            response = requests.post(url, headers=headers, json=body, timeout=30)
            response.raise_for_status()
            data = response.json()
            break
        except requests.RequestException as e:
            if attempt < 2 and response.status_code in [404, 500, 502, 503, 504]:
                continue
            raise RuntimeError(f"Failed to retrieve audit data: {e}")

    # Convert currency to cents if required
    if not no_currency_conversion:
        if financial_audit:
            for record in data.get("financialAuditDetails", []):
                record["changeAmount"] = record.get("changeAmount", 0) * 100
                record["finalBalance"] = record.get("finalBalance", 0) * 100
        else:
            for record in data.get("transactionAuditDetails", []):
                amount = record.get("amount", 0)
                record["amount"] = abs(amount) * 100

    # Return parsed data
    return data.get("financialAuditDetails") if financial_audit else data.get("transactionAuditDetails")

```

---

### **Example Usage**

```python
token = "<OperatorBearerToken>"
hosting_site_id = 3  # Malta
user_id = 12345678
casino_id = 98765

# Get last 30 days of transaction audit
transactions = get_qf_audit(
    token,
    hosting_site_id,
    user_id,
    casino_id,
    start_date=datetime.utcnow() - timedelta(days=30),
)

# Get financial audit
financials = get_qf_audit(
    token,
    hosting_site_id,
    user_id,
    casino_id,
    financial_audit=True
)
```

---

### **Sample Transaction Audit Response**

```json
[
  {
    "transactionNumber": 456789,
    "userId": 12345678,
    "userName": "player001",
    "amount": 2500,
    "currencyCode": "EUR",
    "transactionTime": "2025-10-01T12:45:00Z",
    "transactionType": "BET",
    "statusDescription": "SUCCESS",
    "externalGameName": "Mega Moolah",
    "moduleId": 1002
  }
]
```

---

### **Sample Financial Audit Response**

```json
[
  {
    "transactionNumber": 456789,
    "clientId": 12345678,
    "changeAmount": 5000,
    "finalBalance": 125000,
    "gameName": "Roulette Royale",
    "sessionId": 998877,
    "transactionTime": "2025-10-01T10:45:00Z",
    "event": "DEPOSIT"
  }
]
```

---

### **Notes**

* All timestamps must be in **UTC**.
* The `HostingSiteID` determines which regional cluster is queried.
  Example: `2 = Malta`, `3 = Canada`, `9 = Gibraltar`.
* Currency is expressed in **cents** by default for consistency with SQL data.
* Retry logic handles transient API failures (e.g., 502/503).

---


## **Player Lookup API**

**Purpose:**
Validate whether a player (by login name) exists on a given **CasinoID**, and retrieve their corresponding **UserID** if found.

---

### **Base URL**

```
https://api{HostingSiteID}.api.valueactive.eu
```

(Example: `https://api3.api.valueactive.eu` for MIT – Canada)

---

### **Endpoint**

| Method | Path                                   |
| ------ | -------------------------------------- |
| `POST` | `/Account/v1/accounts/checkUserExists` |

---

### **Headers**

| Header          | Description              |
| --------------- | ------------------------ |
| `Authorization` | `Bearer <OperatorToken>` |
| `Content-Type`  | `application/json`       |

---

### **Request Body (JSON)**

| Field       | Type   | Required | Description                                                 |
| ----------- | ------ | -------- | ----------------------------------------------------------- |
| `productId` | int    | ✅        | The Casino/Product ID where the player is registered        |
| `username`  | string | ✅        | The player's login name (must exactly match CasinoDB entry) |

**Example:**

```json
{
  "productId": 98765,
  "username": "GuyIncognito"
}
```

---

### **Successful Response (200)**

| Field                 | Type | Description                                           |
| --------------------- | ---- | ----------------------------------------------------- |
| `RegisteredProductId` | int  | The Casino ID that owns the player account            |
| `UserId`              | int  | The system-generated internal user ID for that player |

**Example Response:**

```json
{
  "RegisteredProductId": 98765,
  "UserId": 12345678
}
```

---

### **Error Responses**

| HTTP Code | Description                                                       |
| --------- | ----------------------------------------------------------------- |
| `403`     | Invalid or expired token / token not authorized for this CasinoID |
| `404`     | User not found                                                    |
| `500`     | Server or HostingSiteID mismatch                                  |
| `502–504` | Temporary API downtime or timeout                                 |

---

### **Python Implementation**

```python
import requests

def get_qf_user(token: str, hosting_site_id: int, login: str, casino_id: int, api_host: str = "api.valueactive.eu"):
    """
    Validate if a player login exists on a specific CasinoID and retrieve their UserID.

    Args:
        token (str): Operator bearer token (retrieved using Get-QFOperatorToken equivalent).
        hosting_site_id (int): Hosting site ID (e.g., 2 = Malta, 3 = Canada, 9 = Gibraltar, etc.).
        login (str): Player login name (exact match required, no wildcards).
        casino_id (int): Casino/Product ID.
        api_host (str): Base API hostname (default: "api.valueactive.eu").

    Returns:
        dict: { "casinoId": <int>, "userId": <int> } if user exists, otherwise None.

    Raises:
        RuntimeError: If request fails or invalid parameters are supplied.
    """

    # Clean host name (remove protocol and extra paths)
    api_host = api_host.lower().replace("https://", "").replace("http://", "").split("/")[0]
    url = f"https://api{hosting_site_id}.{api_host}/Account/v1/accounts/checkUserExists"

    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }

    payload = {
        "productId": casino_id,
        "username": login.strip()
    }

    try:
        response = requests.post(url, headers=headers, json=payload, timeout=30)
        if response.status_code == 200:
            data = response.json()
            return {
                "casinoId": data.get("RegisteredProductId"),
                "userId": data.get("UserId")
            }
        elif response.status_code == 403:
            raise RuntimeError("Invalid token or insufficient permissions for this CasinoID.")
        elif response.status_code == 500:
            raise RuntimeError("Server error or incorrect HostingSiteID. Try again later.")
        elif response.status_code == 404:
            return None  # user not found
        else:
            raise RuntimeError(f"Unexpected error ({response.status_code}): {response.text}")
    except requests.RequestException as e:
        raise RuntimeError(f"Failed to call Account API: {e}")
```

---

### **Example Usage**

```python
token = "<OperatorBearerToken>"
hosting_site_id = 3  # MIT (Canada)
casino_id = 98765
login = "GuyIncognito"

user = get_qf_user(token, hosting_site_id, login, casino_id)

if user:
    print(f"User found! ID: {user['userId']} on Casino: {user['casinoId']}")
else:
    print("No matching user found.")
```

---

### **Notes**

* The `Login` **must exactly match** the player's username in the Casino database.
  Wildcards or partial matches are not supported.
* You can omit the Casino login prefix (e.g., `CA_`), as the system handles this internally.
* HostingSiteIDs correspond to regional clusters:

  * `2`: Malta (MAL)
  * `3`: Canada (MIT)
  * `9`: Gibraltar (GIC)
  * `25`: Croatia (CIL)
  * `29`: IOA Staging

---

## **Reconciliation API (Quickfire)**

**Purpose:**
Interact with the Reconciliation service to manage **pending transactions**, **commit/rollback queues**, **unlock rounds**, and **fetch game round details** for operators.

---

### **Base URL**

```
https://api{HostingSiteID}.api.valueactive.eu/ExternalOperators/Reconciliation/v1/api
```

**Example:**
For Canada (MIT, HostingSiteID = 3)

```
https://api3.api.valueactive.eu/ExternalOperators/Reconciliation/v1/api
```

---

## ⚙️ **Endpoints**

| Function               | Method | Path                                                                                       | Description                                                                       |
| ---------------------- | ------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| **Round Info**         | `GET`  | `/pendingtransactions/transaction/{TransactionID}/user/{UserID}/product/{CasinoID}`        | Fetch details for a specific game round                                           |
| **Queue Info**         | `POST` | `/pendingtransactions/all`                                                                 | Retrieve queue status for Commit, Rollback, PendingAdminEvent, and IncompleteGame |
| **Unlock Transaction** | `POST` | `/pendingtransactions/transaction/{TransactionID}/user/{UserID}/product/{CasinoID}/unlock` | Unlock stuck transactions from Commit/Rollback queues                             |

---

### **Authentication**

| Header          | Value                    |
| --------------- | ------------------------ |
| `Authorization` | `Bearer <OperatorToken>` |
| `Content-Type`  | `application/json`       |

> 🔐 The `Token` is retrieved using the **Get-QFOperatorToken** function (or equivalent API).

---

## 🧾 **Endpoints in Detail**

### 1️⃣ **Get Round Info**

**Request**

`GET /pendingtransactions/transaction/{TransactionID}/user/{UserID}/product/{CasinoID}`

**Response Example**

```json
{
  "transactionId": 10012345,
  "productId": 98765,
  "userId": 654321,
  "status": "Commit",
  "betAmount": 1.25,
  "winAmount": 2.50,
  "currency": "EUR",
  "timestamp": "2025-10-31T09:41:21Z"
}
```

---

### 2️⃣ **Get Queue Info**

**Request**

`POST /pendingtransactions/all`

**Body Example**

```json
{
  "CommitQueue": { "include": "true" },
  "RollbackQueue": { "include": "true" },
  "IncompleteGameQueue": { "include": "true" },
  "PendingAdminEventQueue": { "include": "true" },
  "productIds": [98765],
  "UserId": 654321
}
```

**Response Example**

```json
{
  "CommitQueue": { "total": 2, "transactions": [1001, 1002] },
  "RollbackQueue": { "total": 0 },
  "IncompleteGameQueue": { "total": 1, "transactions": [1005] }
}
```

---

### 3️⃣ **Unlock Transaction**

**Request**

`POST /pendingtransactions/transaction/{TransactionID}/user/{UserID}/product/{CasinoID}/unlock`

**Body Example**

```json
{ "externalReference": "Manual_Unlock_2025_10_31" }
```

**Response Example**

```json
{
  "transactionId": 1005,
  "status": "Unlocked",
  "message": "Transaction successfully committed."
}
```

---

## **Python Implementation**

Here’s a unified Python version of the PowerShell cmdlet:

```python
import requests

class QFReconciliationAPI:
    def __init__(self, token: str, hosting_site_id: int, casino_id: int, api_host="api.valueactive.eu"):
        self.token = token
        self.hosting_site_id = hosting_site_id
        self.casino_id = casino_id
        self.api_host = api_host.replace("https://", "").replace("http://", "").split("/")[0]
        self.base_url = f"https://api{hosting_site_id}.{self.api_host}/ExternalOperators/Reconciliation/v1/api"
        self.headers = {
            "Authorization": f"Bearer {self.token}",
            "Content-Type": "application/json"
        }

    def get_round_info(self, user_id: int, transaction_ids: list[int]):
        results = []
        for tid in sorted(set(transaction_ids)):
            url = f"{self.base_url}/pendingtransactions/transaction/{tid}/user/{user_id}/product/{self.casino_id}"
            try:
                res = requests.get(url, headers=self.headers, timeout=30)
                if res.status_code == 200:
                    results.append(res.json())
                else:
                    print(f"[{tid}] Failed ({res.status_code}): {res.text}")
            except requests.RequestException as e:
                print(f"[{tid}] Error: {e}")
        return results

    def get_queue_info(self, user_id: int | None = None):
        url = f"{self.base_url}/pendingtransactions/all"
        body = {
            "CommitQueue": {"include": "true"},
            "RollbackQueue": {"include": "true"},
            "IncompleteGameQueue": {"include": "true"},
            "PendingAdminEventQueue": {"include": "true"},
            "productIds": [self.casino_id]
        }
        if user_id:
            body["UserId"] = user_id
        res = requests.post(url, headers=self.headers, json=body, timeout=30)
        if res.status_code == 200:
            return res.json()
        raise RuntimeError(f"Queue info failed ({res.status_code}): {res.text}")

    def unlock_transaction(self, user_id: int, transaction_ids: list[int], reference: str | None = None):
        responses = []
        for tid in sorted(set(transaction_ids)):
            url = f"{self.base_url}/pendingtransactions/transaction/{tid}/user/{user_id}/product/{self.casino_id}/unlock"
            body = {"externalReference": reference or "ManualUnlock"}
            try:
                res = requests.post(url, headers=self.headers, json=body, timeout=30)
                status_msg = "Unlocked" if res.status_code == 200 else f"Failed ({res.status_code})"
                responses.append({
                    "transactionId": tid,
                    "status": status_msg,
                    "details": res.text
                })
            except requests.RequestException as e:
                responses.append({
                    "transactionId": tid,
                    "status": "Error",
                    "details": str(e)
                })
        return responses
```

---

### **Example Usage**

```python
token = "<OperatorBearerToken>"
hosting_site_id = 2   # MALTA
casino_id = 98765
user_id = 654321

recon = QFReconciliationAPI(token, hosting_site_id, casino_id)

# 1. Get queue info
queues = recon.get_queue_info(user_id)
print(queues)

# 2. Get round details
rounds = recon.get_round_info(user_id, [1001, 1002])
print(rounds)

# 3. Unlock transactions
unlock_results = recon.unlock_transaction(user_id, [1001, 1002], reference="ManualUnlock_Test")
print(unlock_results)
```

---

### **Notes**

* All calls require a **valid Operator Token** (retrieved via `Get-QFOperatorToken`).
* Transaction unlocks **commit or rollback** pending entries in the **VanguardState DB**.
* Always notify the operator when unlocking — player balances may be affected.
* The API is **idempotent** for unlocks: unlocking an already processed transaction returns success (`200 OK`) with no effect.

---


