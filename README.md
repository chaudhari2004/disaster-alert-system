<div align="center">

# 🚨 DisAlert

### Smart Disaster Alert & Emergency Response System

**A cloud-based emergency communication platform powered by Python, Flask & AWS**

<br>

<a href="https://lnkd.in/p/d6dU4bPC">
  <img src="https://img.shields.io/badge/▶%20WATCH%20PROJECT%20DEMO-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Watch Project Demo"/>
</a>

<br><br>

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-Web%20Application-000000?style=flat-square&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-Cloud-FF9900?style=flat-square&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20Lambda-Serverless-FF9900?style=flat-square&logo=awslambda&logoColor=white"/>
<img src="https://img.shields.io/badge/DynamoDB-Database-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white"/>
<img src="https://img.shields.io/badge/S3-Storage-569A31?style=flat-square&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/SNS-Notifications-FF9900?style=flat-square&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/CloudWatch-Monitoring-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white"/>

<br><br>

**Real-Time Alerts** • **SOS Requests** • **Serverless Automation** • **Cloud Monitoring**

</div>

---

## 📌 About DisAlert

**DisAlert** is a cloud-based disaster alert and emergency response system designed to facilitate rapid communication during emergency situations.

The application combines a **Python/Flask web application** with multiple **AWS cloud services** to provide:

- 🚨 Real-time disaster notifications
- 🆘 Emergency SOS requests
- ☁️ Cloud-based data management
- ⚡ Event-driven serverless automation
- 📊 Monitoring and logging

The project demonstrates how cloud technologies can be integrated to build a scalable and automated emergency-response platform.

---

## 🎥 Project Demo

<div align="center">

### See DisAlert in Action

<a href="https://lnkd.in/p/d6dU4bPC">

<img src="https://img.shields.io/badge/▶%20WATCH%20FULL%20PROJECT%20VIDEO-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>

</a>

<br><br>

*The demo showcases the application interface, disaster alerts, SOS functionality, AWS integration and overall system workflow.*

</div>

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🚨 Real-Time Alerts

- Emergency notifications
- Disaster alert broadcasting
- Fast communication workflow
- AWS SNS integration

</td>

<td width="50%">

### 🆘 Emergency SOS

- Submit emergency requests
- Store emergency information
- Centralized response management
- Cloud-based data storage

</td>
</tr>

<tr>
<td width="50%">

### ☁️ AWS Integration

- Amazon S3
- Amazon DynamoDB
- AWS Lambda
- Amazon SNS

</td>

<td width="50%">

### 📊 Monitoring

- CloudWatch monitoring
- Application logging
- Emergency activity tracking
- Operational visibility

</td>
</tr>
</table>

---

## 🏗️ System Architecture

<div align="center">

```text
                         ┌─────────────────┐
                         │      USER       │
                         └────────┬────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │    FLASK WEB APP        │
                    │   Python Backend        │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
       ┌────────────┐     ┌────────────┐     ┌────────────┐
       │    SNS     │     │  DynamoDB  │     │     S3     │
       │  Alerts    │     │ Emergency  │     │  Storage   │
       │            │     │    Data    │     │            │
       └────────────┘     └────────────┘     └─────┬──────┘
                                                    │
                                                    ▼
                                           ┌────────────────┐
                                           │  S3 Event      │
                                           │   Trigger      │
                                           └───────┬────────┘
                                                   │
                                                   ▼
                                           ┌────────────────┐
                                           │ AWS LAMBDA     │
                                           │ Automation     │
                                           └───────┬────────┘
                                                   │
                                                   ▼
                                           ┌────────────────┐
                                           │  CloudWatch    │
                                           │ Monitoring     │
                                           └────────────────┘
```

</div>

---

## ☁️ AWS Services

| Service | Purpose |
|:---:|---|
| 📢 **Amazon SNS** | Emergency and disaster notifications |
| 🗄️ **Amazon DynamoDB** | Emergency data storage |
| 📦 **Amazon S3** | Cloud file/object storage |
| ⚡ **AWS Lambda** | Event-driven serverless automation |
| 📊 **Amazon CloudWatch** | Monitoring and logging |
| 🔐 **AWS IAM** | Access and permission management |

---

## 🔄 Event-Driven Workflow

```text
User Action
    │
    ▼
Flask Application
    │
    ├──────────────► SNS ─────────────► Emergency Alert
    │
    ├──────────────► DynamoDB ────────► Emergency Data
    │
    └──────────────► S3
                         │
                         ▼
                    S3 Event
                         │
                         ▼
                      Lambda
                         │
                         ▼
                    Automation
                         │
                         ▼
                    CloudWatch
```

---

## 🛠️ Technology Stack

<div align="center">

### Backend

<img src="https://skillicons.dev/icons?i=python,flask" />

<br><br>

### Cloud & Infrastructure

<img src="https://skillicons.dev/icons?i=aws" />

<br><br>

### Frontend

<img src="https://skillicons.dev/icons?i=html,css" />

<br><br>

### Development

<img src="https://skillicons.dev/icons?i=github,vscode" />

</div>

---

## 📂 Project Structure

```text
DisAlert/
│
├── aws/
│   ├── dynamodb_service.py
│   ├── s3_service.py
│   └── sns_service.py
│
├── lambda_functions/
│   ├── lambda_function.py
│   └── lambda_function.zip
│
├── templates/
│   ├── dashboard.html
│   ├── home.html
│   ├── index.html
│   ├── login.html
│   ├── sos.html
│   └── success.html
│
├── app.py
├── main.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/chaudhari2004/disaster-alert-system.git
```

### 2️⃣ Navigate to Project

```bash
cd disaster-alert-system
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure AWS

Configure the required AWS credentials and IAM permissions for:

```text
Amazon S3
Amazon SNS
Amazon DynamoDB
AWS Lambda
Amazon CloudWatch
```

### 5️⃣ Run Application

```bash
python app.py
```

---

## 🔐 Security Considerations

The application uses **AWS IAM** to manage access permissions for cloud resources.

For production deployment:

- Store credentials securely using environment variables or AWS IAM roles.
- Follow the principle of least privilege.
- Avoid committing AWS credentials to GitHub.
- Configure appropriate access policies for each AWS service.

---

## 📊 Skills Demonstrated

<div align="center">

| Area | Technologies / Concepts |
|---|---|
| **Programming** | Python |
| **Web Development** | Flask, HTML, CSS |
| **Cloud** | AWS |
| **Database** | DynamoDB |
| **Storage** | Amazon S3 |
| **Notifications** | Amazon SNS |
| **Serverless** | AWS Lambda |
| **Monitoring** | CloudWatch |
| **Security** | AWS IAM |
| **Architecture** | Event-Driven & Serverless |

</div>

---

## 🎯 Project Highlights

> **Cloud-Native Architecture**  
> Integrated multiple AWS services to build a cloud-based emergency response platform.

> **Serverless Automation**  
> Used AWS Lambda to process events and automate cloud workflows.

> **Real-Time Communication**  
> Implemented AWS SNS for emergency notification delivery.

> **Cloud Data Management**  
> Used DynamoDB and S3 for scalable cloud-based data and storage requirements.

> **Monitoring & Observability**  
> Integrated CloudWatch for application monitoring and logging.

---

## 📸 Project Showcase

<div align="center">

### 🚨 Disaster Alerts

**Real-time emergency communication and alert management**

<br>

### 🆘 Emergency SOS

**Submit and manage emergency assistance requests**

<br>

### ☁️ AWS Cloud

**Serverless cloud services powering the application**

<br>

### 📊 Monitoring

**Cloud-based monitoring and operational visibility**

</div>

---

## 🚀 Future Enhancements

Potential future improvements include:

- Integration with external disaster APIs
- GPS-based emergency location tracking
- SMS and email notification channels
- AI-based disaster severity classification
- Mobile application support
- Multi-region cloud deployment
- Advanced analytics dashboard

---

## 👨‍💻 Developer

<div align="center">

### Vivek Chaudhari

**B.Tech — Computer Science & Engineering (Data Science)**

📍 Pune, Maharashtra, India

<br>

<a href="mailto:chaudharivivek2004@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<a href="https://linkedin.com/in/vivek-chaudhari-a033b6259">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="https://github.com/chaudhari2004">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

<div align="center">

## 🚨 DisAlert

### *Technology Empowering Faster Emergency Response*

**Built with Python • Flask • AWS**

<br>

⭐ **If you find this project useful, consider starring the repository.**

</div>
