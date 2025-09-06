# iCloud Hide My Email Generator

A Go-based CLI tool to authenticate with iCloud, fetch existing Hide My Email (HME) addresses, and create new ones.  
Generated emails are saved to CSV files for easy management.

## Features

- Authenticate with your iCloud account (supports OTP verification).
- Fetch existing HME addresses and export them to `existing.csv`.
- Create new HME addresses with automatic labeling and logging to `created.csv`.
- Rate-limited creation (5 emails every 30 minutes, 30s delay between each).
- Configurable via environment variables or interactive prompts.

## Installation

Clone the repo and build the binary:

```bash
git clone https://github.com/yourusername/icloud-hme-generator.git
cd icloud-hme-generator
go build -o hme main.go
