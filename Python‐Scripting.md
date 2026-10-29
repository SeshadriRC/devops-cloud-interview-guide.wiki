[Disk Usage Monitoring](https://github.com/SeshadriRC/python-for-devops/wiki/Python%E2%80%90Scripting#disk-usage-monitoring)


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
