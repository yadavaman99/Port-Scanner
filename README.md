import socket
import threading
import csv
from datetime import datetime
print("=" * 60)
print("        PORT SCANNER")
print("=" * 60)

target = input("Enter Target IP or Website: ")

try:
    target_ip = socket.gethostbyname(target)
except socket.gaierror:
    print("[-] Invalid Website or IP Address")
    exit()

print(f"\n[+] Target IP: {target_ip}")
print(f"[+] Scan Started: {datetime.now()}")
print("-" * 60)

# Common Ports Dictionary
common_ports = {
    20: "FTP Data",
    21: "FTP",
    22: "SSH",
    23: "Telnet",
    25: "SMTP",
    53: "DNS",
    67: "DHCP",
    68: "DHCP",
    69: "TFTP",
    80: "HTTP",
    110: "POP3",
    119: "NNTP",
    123: "NTP",
    135: "RPC",
    137: "NetBIOS",
    138: "NetBIOS",
    139: "NetBIOS",
    143: "IMAP",
    161: "SNMP",
    194: "IRC",
    443: "HTTPS",
    445: "SMB",
    3306: "MySQL",
    3389: "RDP",
    5432: "PostgreSQL",
    8080: "HTTP Proxy"
}

# Store Results
open_ports = []

# Lock for threading
lock = threading.Lock()


def scan_port(port):
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        socket.setdefaulttimeout(1)

        result = s.connect_ex((target_ip, port))

        if result == 0:
            service = common_ports.get(port, "Unknown Service")

            with lock:
                print(f"[OPEN] Port {port:<5} | Service: {service}")
                open_ports.append([port, service, "OPEN"])

        s.close()

    except:
        pass


# Thread List
threads = []

# Scan Ports 1 - 1024
for port in range(1, 1025):
    thread = threading.Thread(target=scan_port, args=(port,))
    threads.append(thread)
    thread.start()

# Wait for all threads to finish
for thread in threads:
    thread.join()

# Save Results to CSV
filename = "scan_results.csv"

with open(filename, mode="w", newline="") as file:
    writer = csv.writer(file)

    writer.writerow(["Port", "Service", "Status"])

    for result in open_ports:
        writer.writerow(result)

print("-" * 60)
print(f"[+] Scan Completed: {datetime.now()}")
print(f"[+] Total Open Ports Found: {len(open_ports)}")
print(f"[+] Results Saved in: {filename}")
print("=" * 60)
