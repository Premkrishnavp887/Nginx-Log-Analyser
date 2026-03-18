Nginx Log Analyzer (Shell Script)
https://roadmap.sh/projects/nginx-log-analyser
A lightweight CLI tool to analyze Nginx access logs using Bash.
This project demonstrates practical usage of Unix tools like awk, sort, uniq, grep, and sed for log processing.

Features

Top 5 IP addresses with most requests

Top 5 requested endpoints (paths)

Top 5 HTTP status codes

Top 5 user agents

Fast and efficient (stream-based processing)

Built using pure shell scripting (no external dependencies)

Project Structure
log-analyzer/
├── scripts/
│   └── log_analyzer.sh
├── sample_logs/
│   └── access.log
├── output/
│   └── report.txt
├── README.md
├── LICENSE
└── .gitignore
Sample Log Format

The script expects logs in standard Nginx format:

IP - - [date] "METHOD PATH HTTP/1.1" STATUS SIZE "REFERRER" "USER_AGENT"

Example:

45.76.135.253 - - [12/Mar/2026:10:00:00 +0000] "GET /api/v1/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
Installation

Clone the repository:

git clone https://github.com/your-username/log-analyzer.git
cd log-analyzer

Make the script executable:

chmod +x scripts/log_analyzer.sh
Usage
./scripts/log_analyzer.sh <log_file>

Example:

./scripts/log_analyzer.sh sample_logs/access.log
Example Output
Top 5 IP addresses with the most requests:
45.76.135.253 - 1000 requests
142.93.143.8 - 600 requests

Top 5 most requested paths:
/api/v1/users - 1000 requests

Top 5 response status codes:
200 - 1000 requests

Top 5 user agents:
Mozilla/5.0 - 800 requests
How It Works

The script uses Unix pipelines:

awk → Extract fields

sort → Group data

uniq -c → Count occurrences

sort -nr → Rank results

head → Limit output

Learning Objectives

Practice shell scripting

Understand log parsing

Work with real-world server logs

Build CLI-based DevOps tools

Future Improvements

 Add CLI flags (--top, --filter-status)

 Export results to JSON/CSV

 Add Docker support

 Real-time log monitoring (tail -f)

 Interactive dashboard (using fzf or TUI)

License

This project is licensed under the MIT License.

Contributing

Pull requests are welcome. Feel free to improve features or add enhancements.

Support

If you found this useful, consider starring the repository on GitHub.
