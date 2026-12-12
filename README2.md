[sjf.py](https://github.com/user-attachments/files/36257339/sjf.py)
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

# SJF algoritması
time = 0
ready = []
remaining = processes.copy()

while remaining or ready:
    ready += [p for p in remaining if p["arrival"] <= time]
    remaining = [p for p in remaining if p["arrival"] > time]

    if not ready:
        time += 1
        continue

    p = min(ready, key=lambda x: x["burst"])
    ready.remove(p)

    start = time
    finish = start + p["burst"]
    wait = start - p["arrival"]
    turnaround = finish - p["arrival"]

    print(f"{p['pid']} -> Başlangıç: {start}, Bitiş: {finish}, Bekleme: {wait}, Turnaround: {turnaround}")

    time = finish
