[Python-Repo](https://github.com/SeshadriRC/python-for-devops/tree/main)

---
[Disk Usage Monitoring](https://github.com/SeshadriRC/python-for-devops/wiki/Python%E2%80%90Scripting#disk-usage-monitoring)

[File processing — Count Blocked IP Addresses from a Log File](https://github.com/SeshadriRC/devops-cloud-interview-guide/wiki/Python%E2%80%90Scripting#file-processing--count-blocked-ip-addresses-from-a-log-file)

[Python Boto3](https://github.com/SeshadriRC/python-for-devops/tree/main/Day-13)

# Disk Usage Monitoring

## Objective

Monitor Linux disk usage and print a warning if any filesystem exceeds 80% usage.

## Python Script

```python
import shutil  # Provides utilities for disk and file operations

threshold = 80  # Set the disk usage warning threshold to 80%

# Get total, used, and free space for the root filesystem (/)
disk = shutil.disk_usage("/")

# Convert bytes to GiB (1024 bytes × 1024 × 1024)
total = disk.total / (1024 ** 3)
used = disk.used / (1024 ** 3)
free = disk.free / (1024 ** 3)

# Calculate disk usage percentage
usage_percent = (disk.used / disk.total) * 100

# Display disk statistics with two decimal places
print(f"Total Disk: {total:.2f} GB")
print(f"Used Disk: {used:.2f} GB")
print(f"Free Disk: {free:.2f} GB")
print(f"Usage: {usage_percent:.2f}%")

# Check whether disk usage has reached or exceeded the threshold
if usage_percent >= threshold:
    print("WARNING: Disk usage is above the threshold!")
else:
    print("OK: Disk usage is normal.")
```

## Sample Output

```text
Total Disk: 50.00 GB
Used Disk: 30.00 GB
Free Disk: 20.00 GB
Usage: 60.00%
OK: Disk usage is normal.
```

*Note: The output above is illustrative; actual values depend on your system.*

## Real DevOps Use Case

- Monitor disk usage on Linux servers.
- Detect disks approaching capacity.
- Integrate the script into a cron job.
- Extend it to send alerts through email or Slack.

## Interview Answer

"I use Python's `shutil` module to monitor disk usage on Linux servers. The script calculates the percentage of used disk space and compares it with a configured threshold. If usage reaches or exceeds the threshold, it raises a warning. This helps identify disk capacity issues before they affect applications."


---

# File processing — Count Blocked IP Addresses from a Log File

## Objective

Download a log file from a URL, read its contents, and count how many times the word `Block` appears.

## Python Script with Comments

```python
import requests  # Imports the requests library to fetch data from a URL

count = 0  # Initializes a counter to track the number of blocked IP addresses

# Send an HTTP GET request to download the log file
response = requests.get(
    'https://github.com/SeshadriRC/python-for-devops/blob/main/Log-files/test_log.txt'
)

# Check whether the HTTP request was successful
response.raise_for_status()

# Store the downloaded log file content as a string
file_txt = response.text

# Split the entire text into individual words using whitespace
split_file = file_txt.split()

# Loop through each word in the downloaded log file
for word in split_file:

    # Check whether the current word is exactly "Block"
    if word == "Block":

        # Increment the counter whenever "Block" is found
        count += 1

# Print the total number of blocked IP address events
print("Total count of Block is:", count)
```

## What Is `requests` in Python?

**`requests` is a Python library used to send HTTP requests to websites, APIs, and web servers.**

For example, when your script needs to download a log file from a URL, the `requests` library helps retrieve the data.

### Important Parts

| Code | Explanation |
|---|---|
| `import requests` | Imports the Requests library |
| `requests.get(url)` | Sends an HTTP GET request to the URL |
| `response` | Stores the HTTP response returned by the server |
| `response.status_code` | Provides the HTTP status code, such as `200` |
| `response.raise_for_status()` | Raises an exception if the server returns an unsuccessful HTTP status |
| `response.text` | Returns the response body as a string |
| `response.json()` | Parses a JSON response into Python data structures, when the response contains valid JSON |

### How Does `requests.get()` Work?

```python
import requests

# Send a GET request to a website
response = requests.get("https://github.com/SeshadriRC/python-for-devops/blob/main/Log-files/test_log.txt")

# Print the HTTP status code
print(response.status_code)

# Print the downloaded HTML content
print(response.text)
```

Example output:

```text
200
<!doctype html>
<html>
...
```

A status code of `200` means the HTTP request succeeded.

## How the Log Counting Works

Example log:

```text
2021-05-07 00:01:30.034 Block 74.152.237.66
2021-05-07 00:05:05.984 Block 79.118.67.43
2021-05-07 00:13:08.376 Release 74.152.237.66
```

After executing `file_txt.split()`, Python produces individual words:

```python
[
    "2021-05-07",
    "00:01:30.034",
    "Block",
    "74.152.237.66",
    "2021-05-07",
    "00:05:05.984",
    "Block",
    "79.118.67.43",
    "2021-05-07",
    "00:13:08.376",
    "Release",
    "74.152.237.66"
]
```

The loop checks each word:

- If the word is `Block`, increment `count`.
- If the word is `Release`, do nothing.

For this example, the final count is `2`.

## Expected Output

For the complete log file, the expected result is:

```text
Total count of Block is: 668
```

## How to Install Requests

If the library is not installed, run:

```bash
# Install the Requests library
python3 -m pip install requests
```

# Display the names available inside the requests module
# print(dir(requests))

## DevOps Use Cases

- Download application logs from HTTP endpoints.
- Fetch monitoring data from REST APIs.
- Retrieve deployment status from CI/CD systems.
- Automate health checks and infrastructure reporting.
- Collect data from external services for operational analysis.

## Interview Explanation

"I use Python's `requests` library to download the log file from a URL using an HTTP GET request. I read the response using `response.text`, split the content into individual words, and count every occurrence of `Block`. Finally, I print the total number of blocked IP address events."

---