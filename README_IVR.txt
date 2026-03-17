# Automated Veteran ID Verification IVR System

## 🚀 Project Overview
This project is an automated Interactive Voice Response (IVR) system designed to streamline the verification of Veteran IDs for billing departments. By automating the data collection and validation process, this solution reduces manual agent workload and provides 24/7 service availability.

## 🛠️ Tech Stack
* **Platform:** Twilio Studio
* **Communication Channel:** Voice (Programmable Voice)
* **Logic Engine:** Twilio Split Widgets & Liquid Templates
* **Integration:** REST API via HTTP Request (Simulation via httpbin.org)

## ⚙️ How it Works
1. **Trigger:** The user calls the dedicated Twilio number.
2. **Input Collection:** The system prompts the user to enter their 9-digit Veteran ID via the keypad.
3. **Conditional Logic:** * If the ID matches the database (e.g., `123456789`), the call proceeds to a "Success" message.
   * If the ID is incorrect, a recursive loop triggers a retry message: *"That ID was not recognized. Please try again."*
4. **Processing:** Valid IDs are sent via a POST request to a backend endpoint for processing.

## 📊 Agile & Technical Highlights
* **MVP Development:** Focused on core functionality (Gather -> Validate -> Process).
* **Error Handling:** Implemented "No Match" paths to ensure high user retention.
* **Scalability:** The HTTP widget allows for seamless integration with live AWS Lambda or Google Cloud Function databases.
Note:“This project is a 2026 modernization of an original 2007 hardware-based automation system. While the original Assembly code is lost to the 'hardware era,' the logic has been successfully migrated to a Python/Twilio cloud architecture.”
---
*Created as a Case Study for Technical Agile Coordination.*
