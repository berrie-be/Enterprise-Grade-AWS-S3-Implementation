# Complete Setup of the S3 Bucket  

### Created two storage accounts   
Bucket A  
Name: pixelwave-assets-kaveri    
Purpose: Store images, campaign files, and design assets.  
  
Bucket B  
Name: pixelwave-web-kaveri  
Purpose: Host static microsites.  
  
Bucket settings:  
Blocked all public access enabled for now  
Versioning disabled  
Default encryption off  
  
Tags:  
project: pixelwave  
environment: training  
  
### Created a index.html file for the storage account  
<img width="284" height="119" alt="image" src="https://github.com/user-attachments/assets/79c75a03-e085-4524-a235-77e9cd491832" />   

# Versioning and Lifecycle Policy  
  
### Enabled versioning for the S3 bucket to see different version gets stored for the same file. Even after deletion also, because of the versioning, object creates a delete marker.  
Deleted logo.png and delete marker can be seen in the next screenshot.  
<img width="1012" height="275" alt="image" src="https://github.com/user-attachments/assets/d600c6e5-c446-4f27-9959-28b61cb56cdb" />  
  
### Created a lifecycle policy with the following settings  
Transition previous versions to Standard-IA storage class After: 30 days  
Transition previous versions to Glacier Flexible Retrieval After: 180 days  
Expire previous versions After: 365 days  

<img width="1082" height="502" alt="image" src="https://github.com/user-attachments/assets/f3c68370-4b04-4dea-842a-2a2abca11a5e" />  

# Overview of Access Management in S3  
  
### IAM Policies  
These define what authenticated users (designers, developers, automation roles) can do with S3.  
  
### Bucket Policies  
These define who can access a specific bucket from anywhere (internal or external).  
Used to enforce organization-wide rules.  
  
### ACLs (Access Control Lists)  
Granting object-level access to external partners  
Fine-grained control for special cases  
ACLs are generally discouraged unless required.  
  
### Created two groups in the IAM console  
Group 1: pixelwave-designers  
Group 2: pixelwave-automation   
  
### Created IAM users in the console  
User 1  
Name: designer-alex  
Purpose: Upload/edit assets.  
Assigned this user to group1  
  
User 2  
Name: automation-uploader  
Purpose: Automated system for batch uploads.  
Assigned this user to group2  
  
### Created IAM policies and attach to respective groups  
Designers can upload new assets, download existing assets, and list bucket contents. They cannot delete or modify lifecycle rules, versioning, or bucket settings.  
Policy Name: pixelwave-designer-policy  
<img width="343" height="405" alt="image" src="https://github.com/user-attachments/assets/0fa8d6b4-e223-495f-ad0b-2be103710fea" />  
  
Automation scripts can upload assets but cannot read, modify, or delete existing ones.    
Policy Name: pixelwave-automation-upload-policy  
<img width="404" height="297" alt="image" src="https://github.com/user-attachments/assets/8f485f26-cae5-4f3a-a61c-dca08490cf27" />  

### Edit the Bucket Policy for the bucket 'pixelwave-assets-kaveri'  
<img width="500" height="256" alt="image" src="https://github.com/user-attachments/assets/98221ba8-b149-41f8-945d-1767ab36a712" />  

This denies all access unless the requester is from my AWS account. Even if an object becomes public accidentally, this bucket policy prevents exposure.  
  
### Edit ACL for the object banner.jpeg in the bucket 'pixelwave-assets-kaveri'  
<img width="978" height="129" alt="image" src="https://github.com/user-attachments/assets/29c37434-0bb1-498b-b026-bbb20cb6d477" />  
  
# Testing Phase  
### Designer Permission  
Logged in as designer-alex (using IAM user console URL):

Try uploading a file → Should work (It did work but it woirked with the URL where upload button will be seen)
Try deleting a file → Should fail (It failed as expected)
Try listing bucket → Should work (This didnt work and I had to make changes to the IAM policy for the group where the user is assigned )
<img width="279" height="362" alt="image" src="https://github.com/user-attachments/assets/54fa1753-d96f-46a7-a594-9bc6796e34ba" />

### Automation Permission
Try uploading a file → Should work (It did work but it woirked with the URL where upload button will be seen)
Try downloading a file → Should fail (It failed)
<img width="255" height="152" alt="image" src="https://github.com/user-attachments/assets/e0f92deb-a4dd-42e2-98dd-b0d257e8df78" />

### Bucket Policy Enforcement
Log out and try accessing bucket URL in browser:
You should see access denied.
As expected, I got a denied access thing.

### ACL Demonstration
Provide the object URL to your trusted external partner.
They should be able to access only that specific object, not the whole bucket.

Here it didnt work with only the object URL, it gave me a access denied thing.

I generated a signed object URL and then tried accessing the same URL from the same browser where the partner ID was logged in.
<img width="1461" height="99" alt="image" src="https://github.com/user-attachments/assets/65dbb320-bb80-463f-a7b2-9367e3c5cc1c" />
<img width="908" height="564" alt="image" src="https://github.com/user-attachments/assets/d9be24a8-bfb3-4d4a-a2a4-484a03504062" />

# Understanding S3 Encryption Options








