\# Jenkins CI/CD Assignment



\## 1. Project Overview



This project demonstrates Continuous Integration and Continuous Deployment (CI/CD) using Jenkins, GitHub Webhooks, AWS EC2, Flask and Express.js.



The Flask backend and Express frontend are deployed on an AWS EC2 Ubuntu instance. Jenkins automates deployment whenever new code changes are pushed to GitHub.



\## 2. Technologies Used



\- AWS EC2

\- Ubuntu Linux

\- Jenkins

\- Git and GitHub

\- GitHub Webhooks

\- Python and Flask

\- Node.js and Express.js

\- Gunicorn

\- Linux systemd



\## 3. Project Architecture





Developer

&#x20;   |

&#x20;   | Git Push

&#x20;   v

GitHub Repository

&#x20;   |

&#x20;   | Webhook

&#x20;   v

Jenkins

&#x20;   |

&#x20;   +-------------------+

&#x20;   |                   |

&#x20;   v                   v

Flask Pipeline     Express Pipeline

&#x20;   |                   |

&#x20;   v                   v

Deploy Flask       Deploy Express

&#x20;   |                   |

&#x20;   v                   v

Restart Service    Restart Service

&#x20;   |                   |

&#x20;   v                   v

Port 5000           Port 3000





\## 4. GitHub Repository



Repository: https://github.com/Noor-git-01/Docker-Assignment



The repository contains:



\- backend/ – Flask backend application

\- frontend/ – Express frontend application

\- backend/Jenkinsfile – Flask deployment pipeline

\- frontend/Jenkinsfile – Express deployment pipeline



\## 5. AWS EC2 Deployment



An Ubuntu EC2 instance was created in the AWS Mumbai region (ap-south-1).



Instance type: t3.small



| Application | Port |

|---|---:|

| Flask Backend | 5000 |

| Express Frontend | 3000 |

| Jenkins | 8080 |



\### Flask Deployment



\- Installed Python and pip.

\- Created a Python virtual environment.

\- Installed Flask and Gunicorn.

\- Configured Flask using a systemd service.

\- Started the application on port 5000.



\### Express Deployment



\- Installed Node.js and npm.

\- Installed Express dependencies.

\- Configured Express using a systemd service.

\- Started the application on port 3000.



\### Verify Services





sudo systemctl status flask-app

sudo systemctl status express-app

sudo systemctl status jenkins





\## 6. Jenkins Configuration



Jenkins was installed and configured on the EC2 instance.



The following plugins and tools were configured:



\- Git

\- Pipeline

\- GitHub

\- GitHub Integration

\- Python

\- Node.js and npm



Two Jenkins pipeline jobs were created.



\### Flask-CI-CD



Pipeline script path: backend/Jenkinsfile



Stages:



1\. Checkout source code from GitHub.

2\. Copy Flask backend files to the deployment directory.

3\. Install Python dependencies.

4\. Restart Flask systemd service.

5\. Verify the Flask application using an HTTP POST request.



\### Express-CI-CD



Pipeline script path: frontend/Jenkinsfile



Stages:



1\. Checkout source code from GitHub.

2\. Copy Express frontend files to the deployment directory.

3\. Install npm dependencies.

4\. Restart Express systemd service.

5\. Verify the Express application using an HTTP request.



\## 7. GitHub Webhook Configuration



A GitHub webhook was configured to connect the repository with Jenkins.



Payload URL:



http://<EC2\_PUBLIC\_IP>:8080/github-webhook/



Content type: application/json



Event: Push events



Both Jenkins jobs were configured with:



GitHub hook trigger for GITScm polling



When code is pushed to GitHub, GitHub sends a webhook notification to Jenkins, triggering the configured pipelines.



\## 8. Testing and Verification



The following tests were completed successfully:



\- Flask backend HTTP POST request.

\- Express frontend browser access.

\- Contact form submission.

\- Flask Jenkins pipeline execution.

\- Express Jenkins pipeline execution.

\- GitHub webhook delivery.

\- Automatic Jenkins pipeline triggering after a GitHub push.



Both Jenkins pipelines completed with:



Finished: SUCCESS



\## 9. Screenshots



Screenshots are stored in the screenshots/ directory.



The submission includes local application testing screenshots. Jenkins pipeline execution, automatic build and GitHub webhook screenshots should also be included in their respective folders.



\## 10. Conclusion



This project demonstrates an automated CI/CD workflow using Jenkins, GitHub Webhooks and AWS EC2.



Both Flask and Express applications were deployed successfully. GitHub Webhooks automatically triggered the Jenkins pipelines after code changes were pushed to the repository.



The project demonstrates source code checkout, dependency installation, automated deployment, service restart and application verification.

