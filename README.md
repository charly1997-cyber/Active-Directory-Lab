# Active-Directory-Lab
# Active Directory Lab Setup (Windows Server 2022)
# 💯ObJECTIVE-To build a hands-on Active Directory environment using VMware to simulate real-world IT support and user management scenarios. 
# LAB ENVIRONMENT-- VMware Workstation
-Windows Server 2022 (Domain Controller)
- Windows Client Machine
- pfSense (DHCP & Gateway)
- Network: 192.168.134.0/24

# STEPS PERFORMED-1. Installed Windows Server 2022
2. Configured static IP:
   - IP: 192.168.134.10
   - Gateway: 192.168.134.2
   - DNS: 127.0.0.1

3. Installed Active Directory Domain Services (AD DS)
4. Promoted server to Domain Controller
5. Created domain: charlycyber.local
6. Accessed Active Directory Users and Computers
7. Created a test user account

8. # USER CREATED-- Username: Bob
- Domain: charlycyber.local

# screenshots<img width="3024" height="4032" alt="IMG_1C8B631C-C98B-442F-9176-9A79F59AB248" src="https://github.com/user-attachments/assets/13ec289b-4e54-40b2-8d53-97ac28e36f6b" />
<img width="4032" height="3024" alt="IMG_E7116865-8064-4E09-969D-AD05BC10AD72" src="https://github.com/user-attachments/assets/6b2c992d-aeb6-4fab-a8d6-c603174f9a94" />

# NEXT STEPS- 
- Join Windows client to domain
- Implement Group Policy
- Simulate IT support tasks (password reset, account lockout)

- 
One key thing I learned is how critical DNS is in Active Directory. Without proper DNS configuration, domain services will fail.”
