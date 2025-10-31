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

