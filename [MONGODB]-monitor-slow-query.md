## PYTHON SCRIPT
```
import re
import time

# Warna ANSI
RED = "\033[91m"
YELLOW = "\033[93m"
GREEN = "\033[92m"
RESET = "\033[0m"

# Path file log MongoDB
log_path = "/var/log/mongodb/mongod.log"

# Threshold waktu eksekusi (ms)
threshold_ms = 1000

# Regex untuk menangkap query yang lambat
pattern = re.compile(
    r'^(?P<date>\S+)\s+\S+\s+I COMMAND\s+\[.*?\]\s+command\s+(?P<ns>\S+)\s+command:\s+(?P<cmd>\w+)\s+(?P<query>.*?)\s+(?P<time>\d+)ms$'
)

print(f"🔍 Monitoring MongoDB slow queries (> {threshold_ms}ms)...\n")
print(f"{'Date':<25} {'Namespace':<25} {'Command':<10} {'Time (ms)':<10} Query Snippet")
print("="*110)

# Fungsi untuk tail file
def follow(file):
    file.seek(0, 2)  # Pindah ke akhir file
    while True:
        line = file.readline()
        if not line:
            time.sleep(0.1)
            continue
        yield line

with open(log_path, "r", encoding="utf-8", errors="ignore") as logfile:
    loglines = follow(logfile)
    for line in loglines:
        match = pattern.search(line.strip())
        if match:
            time_ms = int(match.group("time"))
            if time_ms >= threshold_ms:
                # Pilih warna berdasarkan waktu
                if time_ms > 5000:
                    color = RED
                elif time_ms > 2000:
                    color = YELLOW
                else:
                    color = GREEN

                print(
                    f"{color}{match.group('date'):<25} "
                    f"{match.group('ns'):<25} "
                    f"{match.group('cmd'):<10} "
                    f"{time_ms:<10} "
                    f"{match.group('query')[:200]}{RESET}"
                )

```