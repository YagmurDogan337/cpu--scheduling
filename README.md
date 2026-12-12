[fcfs.py](https://github.com/user-attachments/files/36257293/fcfs.py)
import random

# Sentetik veri üret
processes = []
for i in range(1, 6):
    processes.append({
        "pid": f"P{i}",
        "arrival": random.randint(0, 5),
        "burst": random.randint(1, 10)
    })

print("Süreçler:", processes)

# FCFS algoritması
time = 0
for p in sorted(processes, key=lambda x: x["arrival"]):
    start = max(time, p["arrival"])
    finish = start + p["burst"]
    wait = start - p["arrival"]
    turnaround = finish - p["arrival"]

    print(f"{p['pid']} -> Başlangıç: {start}, Bitiş: {finish}, Bekleme: {wait}, Turnaround: {turnaround}")

    time = finish
