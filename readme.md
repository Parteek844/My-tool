# Computer Forensic Tool

This Python script collects forensic information from a Windows system and generates a detailed PDF report. The collected information includes:

- WiFi profiles and passwords
- Connected and previously connected USB devices
- System usernames
- Recently used applications
- Recently installed software
- Recently uninstalled software
- Recently opened documents

## Features

- Automatically installs required Python packages (`wmi` and `reportlab`) if not already installed.
- Gathers data from Windows registry, system commands, and user folders.
- Generates a comprehensive PDF report summarizing the collected forensic data.
- Designed for use on Windows operating systems.

## Usage

1. Ensure you have Python installed on your Windows system.
2. Run the script `Computer forensic.py`. The script will automatically install any missing dependencies.
3. The script will generate a PDF report at `report/forensic_report.pdf`.
4. Open the PDF report to review the collected forensic information.

## Requirements

- Python 3.x
- Windows operating system
- Packages: `wmi`, `reportlab` (automatically installed by the script if missing)

## Notes

- The script collects data primarily from Windows registry keys and system folders.
- Some data, such as installation and uninstallation dates, may be incomplete or unavailable depending on system configuration.
- The report includes timestamps and organizes data into sections for easy review.

## Disclaimer

This tool is intended for authorized forensic analysis and system auditing. Use responsibly and ensure you have permission to collect system information.
