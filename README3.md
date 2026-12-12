[round_robin.py](https://github.com/user-attachments/files/36257355/round_robin.py)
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

quantum = 4
time = 0
queue = []
remaining = {p["pid"]: p["burst"] for p in processes}
plist = sorted(processes, key=lambda x: x["arrival"])
results = {}

while plist or queue:
    while plist and plist[0]["arrival"] <= time:
        queue.append(plist.pop(0))

    if not queue:
        time = plist[0]["arrival"]
        queue.append(plist.pop(0))

    p = queue.pop(0)
    pid = p["pid"]

    run = min(quantum, remaining[pid])
    remaining[pid] -= run
    time += run

    while plist and plist[0]["arrival"] <= time:
        queue.append(plist.pop(0))

    if remaining[pid] > 0:
        queue.append(p)
    else:
        finish = time
        turnaround = finish - p["arrival"]
        wait = turnaround - p["burst"]
        results[pid] = (finish, wait, turnaround)

for pid, (finish, wait, turnaround) in results.items():
    print(f"{pid} -> Bitiş: {finish}, Bekleme: {wait}, Turnaround: {turnaround}")
