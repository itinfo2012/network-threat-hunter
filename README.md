# network-threat-hunter
Network traffic analysis and threat detection tool using behavioral analysis, anomaly detection, and MITRE ATT&amp;CK mapping.
network-threat-hunter/
│
├── core/
│   ├── analyzer.py
│
├── modules/
│   ├── anomaly.py
│   ├── behavioral.py
│
├── examples/
│   ├── sample.txt
│
├── main.py
├── requirements.txt
└── README.md            def load_data(file_path):
    with open(file_path, "r") as f:
        data = f.readlines()
    return data
    modules/anomaly.py
    def detect_anomalies(data):
    suspicious = []
    for line in data:
        if "suspicious" in line.lower():
            suspicious.append(line.strip())
    return suspicious
    modules/behavioral.py
    def analyze_behavior(data):
    return {
        "total_lines": len(data),
        "note": "basic behavioral overview"
    }
    main.py
    import sys
from core.analyzer import load_data
from modules.anomaly import detect_anomalies
from modules.behavioral import analyze_behavior

def main(file_path):
    print("[*] Network Threat Hunter Starting...\n")

    data = load_data(file_path)

    anomalies = detect_anomalies(data)
    behavior = analyze_behavior(data)

    print("[ANALYSIS]")
    print(f"Total Entries: {behavior['total_lines']}")
    print(f"Suspicious Entries: {len(anomalies)}")

    if anomalies:
        print("\n[ALERT]")
        for a in anomalies:
            print(f"- {a}")
    else:
        print("\nNo threats detected.")

    print("\n[*] Done.")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python main.py <file>")
        sys.exit(1)

    main(sys.argv[1])

    examples/sample.txt

    normal traffic
user login
suspicious connection to external ip
file transfer
suspicious data exfiltration

python main.py examples/sample.txt
