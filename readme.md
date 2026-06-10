AWS LAB EXECUTION DOCUMENTATION 
Automated Static Website Deployment to S3 using CodeCommit, CodePipeline, 
CodeBuild & EventBridge. 
USE CASE OVERVIEW 
Objective: 
To automate deployment of a static website (HTML) to an Amazon S3 bucket, such 
that: 
➢ Any code change pushed to CodeCommit 
➢ Automatically triggers a CI/CD pipeline 
➢ Deploys updated website files to S3 
➢ No manual upload is required 
AWS SERVICES USED 
Service 
Purpose 
Amazon S3 
Host static website 
AWS CodeCommit 
Source code repository 
AWS CodePipeline 
CI/CD orchestration 
AWS CodeBuild 
Deploy files to S3 
IAM 
Permissions for CI/CD 
Terraform 
Infrastructure as Code 
ARCHITECTURE FLOW 
Developer 
↓ (git push) 
AWS CodeCommit 
↓ 
AWS CodePipeline 
↓ 
AWS CodeBuild 
↓ 
Amazon S3 (Static Website Hosting) 
PREREQUISITES 
➢ AWS Account 
➢ IAM user with admin access (for lab) 
➢ Terraform installed 
➢ AWS CLI configured 
➢ Git installed 
STEP 1: CREATE STATIC WEBSITE FILE 
1)Create a folder locally as ROOT USER: 
➢ mkdir my_use_case 
➢ cd my_use_case 
2)Create index.html:  
STEP 2: CREATE TERRAFORM PROJECT 
➢ mkdir terraform 
➢ cd terraform 
Create these files: 
➢ provider.tf 
➢ s3.tf 
➢ iam.tf 
➢ codecommit.tf 
➢ codebuild.tf 
➢ codepipeline.tf 
STEP 3: TERRAFORM PROVIDER CONFIGURATION 
provider.tf 
STEP 4: CREATE S3 STATIC WEBSITE 
s3.tf 
Enables public static website hosting. 
STEP 5: CREATE CODECOMMIT REPOSITORY 
codecommit.tf 
STEP 6: CREATE IAM ROLES FOR CI/CD 
iam.tf 
 
 
 
 
 
STEP 7: CREATE CODEBUILD PROJECT 
codebuild.tf 
 
STEP 8: CREATE CODEPIPELINE 
codepipeline.tf 
 
 
STEP 9: DEPLOY INFRASTRUCTURE 
 
  
STEP 10: PUSH WEBSITE CODE TO CODECOMMIT 
1) Clone repository: 
➢ git clone ssh://git-codecommit.ap-south-1.amazonaws.com/v1/repos/static
website-repo-2472501 
➢ cd static-website-repo-2472501 
2) Copy website file: 
➢ cp ../my_use_case/index.html . 
3)Commit and push: 
➢ git add index.html 
➢ git commit -m "Initial website deployment" 
➢ git push origin main 
 
 
STEP 11: VERIFIED PIPELINE EXECUTION 
AWS Console → CodePipeline 
 
 
STEP 12: VERIFIED WEBSITE 
Website URL: 
https://simple-codecommit-site-2472501.s3.ap-south-1.amazonaws.com/index.html 
STEP 13: TESTING AUTOMATIC DEPLOYMENT 
1) Edit website: 
➢ nano index.html 
Add text: 
➢ <body style="background-color: #121212; color: white;"> 
2) Commit and push: 
➢ git add index.html 
➢ git commit -m "Test auto deployment" 
➢ git push origin main 
Pipeline runs automatically 
Website updates automatically 
FINAL RESULT 
✔ Static website hosted in S3 
✔ CI/CD pipeline fully automated 
✔ Terraform used for infrastructure 
✔ Changes deployed automatically 
ADDITIONAL EXECUTION DOCUMENTATION 
Adding Email Notifications using Amazon EventBridge & SNS 
Notification Flow 
CodePipeline Execution Event 
↓ 
Amazon EventBridge Rule 
↓ 
Amazon SNS Topic 
↓ 
Email Notification 
Create an SNS topic 
1)Create an SNS topic (Standard) 
➢ Subscribe an email address and confirm it 
2)Create an EventBridge rule 
➢ Go to Amazon EventBridge → Create rule 
➢ Choose CodePipeline as the event source 
➢ Select Pipeline Execution State Change events 
3)Filter the event 
➢ Filter for the specific pipeline name 
➢ Configure the rule to trigger only when the pipeline state is SUCCEEDED (or 
FAILED) 
4)Configure SNS as the target 
➢ Set the SNS topic as the target 
➢ Allow EventBridge to create an IAM role to publish to SNS 
5)Test the setup 
➢ Push a code change to CodeCommit 
➢ Pipeline runs automatically 
➢ EventBridge captures the pipeline event 
➢ SNS sends an email notification 
