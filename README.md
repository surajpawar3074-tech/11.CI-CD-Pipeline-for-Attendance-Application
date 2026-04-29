# 11.CI-CD-Pipeline-for-Attendance-Application

## Project Overview
This project demonstrates a **CI/CD pipeline for deploying an Attendance Application automatically** using AWS services.

The application is deployed to AWS (S3/EC2) whenever code is updated in GitHub, ensuring continuous delivery.

---

## Objective
To:
- Automate deployment of attendance system  
- Enable continuous integration and delivery  
- Reduce manual deployment effort  

---

## AWS Services Used

- AWS CodePipeline – Automates deployment workflow  
- :contentReference[oaicite:1]{index=1} – Hosts static website  
- :contentReference[oaicite:2]{index=2} – Optional backend/server hosting  
- :contentReference[oaicite:3]{index=3} – Source code repository  

---

## Architecture Flow

GitHub → CodePipeline → S3 / EC2 → Application Live

---

## Features

-  Auto deployment on code push  
-  Static website hosting using S3  
-  Optional EC2 backend support  
-  Continuous delivery pipeline  

---

1.Bucket s3 :

<img width="1316" height="560" alt="Screenshot 2026-04-29 184501" src="https://github.com/user-attachments/assets/c525cd76-fad5-497a-9683-26038db65a1f" />


2.EC2 instance

<img width="1160" height="493" alt="Screenshot 2026-04-29 184306" src="https://github.com/user-attachments/assets/fb0795e7-e530-4c56-9820-9d58c579f427" />

Output –

   https://attendance-app-bucket-123pj11.s3.ap-south-1.amazonaws.com/index.html 

<img width="879" height="167" alt="Screenshot 2026-04-29 184725" src="https://github.com/user-attachments/assets/e116b97c-3d11-440d-91d2-5bd57260267c" />


<img width="1483" height="669" alt="Screenshot 2026-04-29 184912" src="https://github.com/user-attachments/assets/3a098bb4-782e-46f2-9877-0bc53c4835ba" />


<img width="1470" height="591" alt="Screenshot 2026-04-29 184956" src="https://github.com/user-attachments/assets/022d32c4-8921-4f01-b307-3f3ab6237742" />


## Conclusion
This project shows how to implement a CI/CD pipeline for a real-world application, ensuring faster and automated deployments.
