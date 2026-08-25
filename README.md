# Repurposing My Old Phone

This project documents the journey of turning an old Redmi Note 10 Pro into a functional Linux server. It begins from unlocking the bootloader and ends when the server is accessible over SSH.

# Goal

Take an old Android phone and repurpose it into a web server capable of hosting a website. Minimum success criteria were:
- Boot into a Linux OS
- Working USB networking
- Working storage
- Working Wi-FI

# Key Challanges faced
- Unlocking the bootloader
- Modifying the Google USB Driver configuration and bypassing signature enforcement
- Unable to interact with the server once Linux was installed
- Server not charging

# Repository Contents
- 'pmbootstrap_v3.cfg' configuration used to build postmarketOS image.
- 'u-boot-sm7150-xiaomi-sweet.img' secondary bootloader
- The guide 'repurposingMyOldPhone.html'
- Recovery image is not included because of it's size (6.6 GB). It can be found here 'https://xmfirmwareupdater.com/miui/sweet/stable/V14.0.8.0.TKFMIXM/'

# How to use this
- Follow the given guide
- Proceed with caution. High-risk work. Understand that you can damage/brick your device beyond the recovery scope of this project

# Further Reading
- Fix the charging issue (if you encounter one): https://www.sushantadk.com/SupportingDocuments/fixingUSBChargingByEditingTheDeviceTree.html
- Build a web server: https://www.sushantadk.com/SupportingDocuments/buildingAServer.html

