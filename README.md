🚫 Website Blocker

A simple Python script to block distracting websites (like Facebook, Instagram, etc.) for a specific time period by modifying the system hosts file. Stay focused and boost productivity! 💻⚡

✨ Features

✅ Blocks chosen websites until a given date & time
✅ Automatically unblocks them after the set period
✅ Runs in the background, checking every 5 seconds
✅ Lightweight & beginner-friendly

🛠️ Built With

Python 🐍

Libraries:

datetime → For setting block/unblock time

time → For scheduling checks

📜 How It Works

Define an end date until which sites should be blocked.

Add websites you want to block in the site_block list.

The script modifies your system’s hosts file:

Redirects blocked sites to 127.0.0.1

Removes them automatically after the end date

💻 Example

Blocked Websites List:

site_block = ["www.instagram.com", "www.facebook.com"]


Output while running:

Start Blocking Website


After the end date (e.g., Dec 4, 2025), sites will be unblocked automatically.


⚠️ Important:

Run as Administrator (Windows) or use sudo (Linux/Mac) since it modifies the hosts file.

Path to hosts file (Windows):

C:/Windows/System32/drivers/etc/hosts

📌 Author

Made with ❤️ in PyCharm to help stay focused and distraction-free.
