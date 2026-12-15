# 📦 TRACEWISE
### Supply Chain Visibility and Shipment Integrity Management System

TRACEWISE is a Python-based application designed to improve supply chain transparency, shipment tracking, and product integrity. It monitors shipment activities across manufacturers, transporters, warehouses, and distributors while helping auditors identify suspicious discrepancies.

## 🚀 Key Features

- **Role-Based Login:** Separate access for Manufacturers, Transporters, Warehouses, Distributors, and Auditors.
- **Shipment Registration:** Create shipment records with product, batch, quantity, source, and destination details.
- **Checkpoint Tracking:** Record shipment movements, quantities, locations, and timestamps.
- **Package Integrity Monitoring:** Identify damaged packages, broken seals, missing seals, and tampering indicators.
- **Fraud Source Backtracking:** Identify the earliest recorded checkpoint where a discrepancy appears.
- **Evidence Verification:** Upload supporting documents and generate SHA-256 hashes.
- **Audit Dashboard:** Monitor shipments, checkpoint records, and investigation findings.
- **Shipment History:** View complete shipment activities and inspection records.
- **CSV Reports:** Download shipment investigation reports.

## 🛠️ Technologies Used

- Python
- Streamlit
- SQLite
- SHA-256 Hashing
- HTML & CSS
- CSV

## 📂 Project Structure

```text
TRACEWISE/
│
├── app.py
├── requirements.txt
├── tracewise.db
├── evidence/
└── README.md
```

## ⚙️ Installation and Execution

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project folder**

```bash
cd TRACEWISE
```

**3. Install dependencies**

```bash
pip install streamlit
```

**4. Run the application**

```bash
streamlit run app.py
```

## 🔐 Demo Login Credentials

All demo accounts use the password `demo123`.

| Username | Role |
|---|---|
| manufacturer | Manufacturer |
| transporter | Transporter |
| warehouse | Warehouse |
| distributor | Distributor |
| auditor | Auditor |

## 💡 Working Principle

1. Manufacturer registers a shipment.
2. Supply chain participants update checkpoint records.
3. Package condition, seal status, and quantities are recorded.
4. The system checks for shipment discrepancies.
5. Auditor investigates the earliest recorded anomaly.
6. Investigation reports can be downloaded in CSV format.

## 🎯 Project Objective

To develop a centralized shipment monitoring system that improves supply chain visibility, detects inconsistencies, supports evidence-based investigations, and strengthens accountability throughout the product delivery process.

## 🔮 Future Enhancements

- QR code-based shipment tracking.
- GPS-based real-time location monitoring.
- AI-based anomaly detection.
- Blockchain-based shipment record verification.
- Real-time notifications and alerts.

## 👥 Project Category

**Domain:** Supply Chain, Logistics & Product Authenticity Security

**Project Name:** TRACEWISE

**Application Type:** Web-Based Application

---
