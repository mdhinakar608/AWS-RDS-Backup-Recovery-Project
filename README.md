# AWS-RDS-Backup-Recovery-Project

# AWS RDS Backup & Recovery Project

## Project Overview

This project demonstrates how to implement **data backup and recovery strategies** in AWS RDS.

It covers:

* Automated backups
* Manual snapshots
* Disaster simulation
* Data recovery using snapshots

---

## Project Goal

* Ensure data protection
* Handle real-world failure scenarios
* Recover lost data efficiently
* Understand production-level backup strategies

---

## Architecture

EC2 → RDS (MySQL)

* EC2 used for database connection
* RDS used for managed database

---

## Technologies Used

* AWS RDS (MySQL)
* AWS EC2
* MySQL

---

## Implementation Steps

### 1)  Enable Automated Backups

* Backup retention: 7 days
* Backup window: default

---

### 2) Generate Sample Data

```sql
CREATE TABLE users (
  id INT,
  name VARCHAR(50)
);

INSERT INTO users VALUES (1, 'dhinakar');
INSERT INTO users VALUES (2, 'naresh');
```

---

### 3) Take Manual Snapshot

* RDS → Actions → Take Snapshot
* Name: `mydb-snapshot-1`

---

### 4) Simulate Disaster 

```sql
DELETE FROM users WHERE id = 2;
```

 Or delete full table

---

### 5) Restore from Snapshot

* Go to Snapshots
* Select snapshot → Restore

 New DB instance will be created

```sql
SELECT * FROM users;
```

👉 Data restored successfully

---

## 📸 Screenshots
<img width="1738" height="894" alt="Screenshot 2026-04-10 070542" src="https://github.com/user-attachments/assets/93165c97-676c-4ed4-8951-a1f4513c7832" />
<img width="1394" height="425" alt="Screenshot 2026-04-10 070824" src="https://github.com/user-attachments/assets/07022b7e-a102-4faf-a346-b3d53cdaeff0" />
<img width="1107" height="886" alt="Screenshot 2026-04-10 071607" src="https://github.com/user-attachments/assets/210f6279-28fb-41e0-9b4d-105d479e88e2" />
<img width="1022" height="351" alt="Screenshot 2026-04-10 072432" src="https://github.com/user-attachments/assets/49d28614-1b95-4466-b2f1-4579eedf6e25" />
<img width="1330" height="669" alt="Screenshot 2026-04-10 072620" src="https://github.com/user-attachments/assets/3e318c87-b3d0-480a-b255-71410777affb" />



##  Key Learnings

* Automated vs manual backups
* Snapshot-based recovery
* Disaster recovery strategy
* Real production data protection

---


## Author

Dhinakar M
