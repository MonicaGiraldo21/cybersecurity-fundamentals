# 🖥️ Windows Server Backup, Recovery and Group Policy

I completed this practical as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. In a Hyper-V lab, I used Active Directory Group Policy to scope a browser setting to a training organisational unit (OU) and verified that I could recover a file using Windows Server Backup.

## 🎯 Lab Objectives

- Link a Group Policy Object (GPO) to the Training OU.
  <img width="612" height="481" alt="image" src="https://github.com/user-attachments/assets/a5f44ded-5d02-4282-9e7e-549ecde8cbbd" />

- Schedule a daily backup to a dedicated virtual drive.
  <img width="745" height="195" alt="image" src="https://github.com/user-attachments/assets/67a12961-ba68-47af-a568-43ee1d8bc6a1" />

- Run a backup and verify recovery by restoring an individual file.

 


## 🛠️ Group Policy Configuration

I linked a GPO to the Training OU to configure a browser homepage for the training environment. Linking the GPO to that OU scoped the policy to the training environment within the lab domain.
<img width="745" height="550" alt="image" src="https://github.com/user-attachments/assets/588f7c41-563e-4b7c-8818-3711b93c3586" />


## 💾 Backup and Recovery

I attached a dedicated virtual hard disk (VHDX) to the domain controller and configured a daily backup using Windows Server Backup. I ran a manual backup using the scheduled settings and checked that Windows Server Backup reported a successful completion.

<img width="380" height="734" alt="image" src="https://github.com/user-attachments/assets/1234f197-63b7-4ff0-8d1e-87ebf703e3b2" />


To test recovery, I restored `RestoreTest.txt` from the backup. This confirmed that I could recover an individual file without restoring the entire server.
 <img width="745" height="603" alt="image" src="https://github.com/user-attachments/assets/86d4acd7-7b4f-4063-8bfa-24e8248ec15b" />

## 💡 What I Learned

A successful backup tells me that the backup job ran. A restore test gives me direct evidence that I can recover a file when needed.

[← Back to Cybersecurity Fundamentals](../README.md)
