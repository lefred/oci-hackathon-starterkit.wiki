To connect to the deployed compute instance, you need to save the private SSH key that was created during the deployment.

This key is hidden and can be found in the "**Job resources**" of the Resource Manager's Stack details of the apply job:

<img width="1145" height="594" alt="Screenshot From 2025-09-08 13-00-37" src="https://github.com/user-attachments/assets/c5b89686-e908-4f90-a91a-304df4fcc878" />

<img width="1143" height="593" alt="Screenshot From 2025-09-08 13-01-08" src="https://github.com/user-attachments/assets/517ddb90-b0d7-41af-801c-e0945e43b7aa" />

<img width="1145" height="593" alt="Screenshot From 2025-09-08 13-01-21" src="https://github.com/user-attachments/assets/b211e545-1220-4b91-8e67-f387536cdeb2" />

Copy the key and paste it into a file on your disk. You need to fix the key by removing the enclosing double quotes and replacing all the '\n' with a real carriage return, using, for example, the command `:1,$s/\\n/\r/g` on Vi:

<img width="927" height="600" alt="Screenshot From 2025-09-08 13-08-22" src="https://github.com/user-attachments/assets/18a110b1-ea11-4074-ab64-b1efec63e3ba" />

Then you can change the file permissions to 600.

You can then connect to the compute instance using the key, the **opc** user and the public IP:

<img width="920" height="602" alt="Screenshot From 2025-09-08 13-11-16" src="https://github.com/user-attachments/assets/c0c62270-ac55-42ec-adb3-27bb89002e7e" />

You are now connected to the compute instance.

You can also check this video:


https://github.com/user-attachments/assets/75f96eed-cb99-4b56-b27d-7cdb51bb4c53


