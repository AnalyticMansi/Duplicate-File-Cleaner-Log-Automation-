#  Duplicate File Cleaner & Log Automation Script

##  Overview
This Python project automatically scans a directory, identifies duplicate files using MD5 checksum, deletes duplicates, generates log files, and also supports periodic scheduling

##  Objectives
 - To automatically detect duplicate files using checksum comparison.
 - To clean directories by deleting duplicate files safely.
 - To generate timestamped log files for every execution.
 - To automate the process using the schedule library.
---
##  Technologies Used
Python
- **os / sys** — Directory and system operations
- **hashlib** — MD5 checksum creation
- **schedule** — Automating periodic execution
- **smtplib** — Sending logs via email
- **time** — Timestamp generation
- **file handling** — Log creation and writing
---
##  Workflow
- **Directory Input:** Accepts directory path from the user via command-line arguments.
- **Checksum Generation:** Uses MD5 hashing to generate a checksum for each file.
- **Duplicate Detection:** Stores checksums in a dictionary to find duplicate files.
- **Duplicate Deletion:**  Deletes all duplicate files while keeping the first instance.
- **Log File Generation:** Creates a log file with timestamp and process summary.
- **Scheduling (Optional):** Uses the schedule library to run the script periodically.
- **Email Automation (Optional):** Sends the generated log file to a specified email as a report.

--- 
##  How to Run the Project
- Open the project in VS Code, PyCharm, or Terminal.
- Run the script with a directory path: (python DuplicateFileDelte_File_Aautomation.py)
- To view help: (python DuplicateFileDelte_File_Aautomation.py --h  )
- To view usage: ( python DuplicateFileDelte_File_Aautomation.py --u )

---
##  Future Scope
 - Add a GUI interface using Tkinter or PyQt.
 - Store logs in a central database instead of local files.
 - Create a dashboard for viewing deleted files and logs.
 - Add support for cloud storage (Google Drive, S3, OneDrive).
 - Implement multi-threading for faster processing on large directories.


