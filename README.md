# Variable-reader-by-Hanson
A Python GUI tool for researchers to securely extract and consolidate variables from distributed sources (SSH/PostgreSQL) like ProNET, PRESCIENT, PNL and DB.  Supports variable search from multiple sources, asynchronous processing, and secure data management for psychiatry and neuroimaging research.

## Key Features
* **Multi-Source Search**: Query data from different research networks through a single unified interface.
* **Support for Multiple Variables**: Search for multiple variables simultaneously using comma-separated inputs.
* **Asynchronous Processing**: Utilizes threading to perform remote searches without freezing the GUI.
* **Secure Credential Management**: Uses the `keyring` library to securely store and retrieve user credentials in the system's native keychain.
* **Automated Formatting**: Consolidates results from various files and events into a clean, readable report.

## Prerequisites
* Python 3.8+.
* Institutional VPN access (if required for server/DB access).
* SSH key authentication configured for remote servers.

## Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/variable-reader.git
   cd variable-reader

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   (Ensure you have paramiko, psycopg2-binary, pandas, and keyring installed.)

3. **Configure Connection Details:**
> [!NOTE]
> Open **variable_reader_engine.py** and **variable_reader_gui.py** to configure your server settings.
> Replace the placeholders (e.g., **YOUR_SERVER_IP**, **YOUR_DB_HOST**) with your actual server and database configurations.
## Usage
```bash
python variable_reader_gui.py
```

* **Global Search Parameters**: Enter the Subject ID and the Variable Name(s).
* **Authentication**: Enter your credentials for the specific data source. Check "Remember" to save them securely via **keyring**.
* **Execution**: Click the "Find" button corresponding to the source and data type (Surveys, RPMS, or DB).
* **Results**: View the formatted output in the result box below each section.

> [!TIP]
Multiple Variables > You can search for multiple variables at once by separating them with commas (e.g., **chrpsychs_fu_e27**, **chrscid_a30**, **chrbprs_bprs_somc**).

## Security Note
> [!WARNING]
> This application uses the **keyring** library to store passwords securely. **Never** hardcode your actual passwords in `variable_reader_engine.py` or any other source files.
