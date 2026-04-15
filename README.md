# 🚀 AWS Cost Optimization using Lambda

## 📌 Overview
This project automatically deletes old EBS snapshots to reduce unnecessary AWS costs.

---

## 🛠️ Tech Stack
- AWS Lambda
- Amazon EC2
- CloudWatch
- IAM
- Python (boto3)

---

## 🧠 Architecture
CloudWatch Event (Scheduler)
        ↓
AWS Lambda (Python code)
        ↓
Find old snapshots
        ↓
Delete unused ones

---

## ⚙️ How It Works
1. CloudWatch triggers Lambda daily
2. Lambda scans snapshots
3. Deletes snapshots older than 7 days

---

## 📷 Screenshots
![screen-1](screenshot/S-1.png)
![screen-2](screenshot/S-2.png)
![screen-3](screenshot/S-3.png)
![screen-4](screenshot/S-4.png)

---

## 💡 Key Features
- Automated cleanup
- Cost optimization
- Serverless architecture

---

## 📚 What I Learned
- Event-driven architecture
- AWS automation
- Cost management strategies

---

## 🔥 Future Improvements
- SNS alert before deletion
- Tag-based filtering