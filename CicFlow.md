To match the flow which the CICFlowMeter exports, the duplicate features: `Mean Packet Length` and `Fwd Header Length` are included in the export twice. When selecting the non-contaminant version (`-n` or `--no-contaminant-features`) these will not be exported as the other contaminant features.

| No. | Feature Name                                       | Description                                                             |
|-----|----------------------------------------------------|-------------------------------------------------------------------------|
| 1   | **Flow ID**                                        | Unique identifier for the network flow                                  |
| 2   | **Source IP**                                      | IP address of the source                                                |
| 3   | **Source Port**                                    | Network port of the source                                              |
| 4   | **Destination IP**                                 | IP address of the destination                                           |
| 5   | **Destination Port**                               | Network port of the destination                                         |
| 6   | **Protocol**                                       | Transport layer protocol used                                           |
| 7   | **Start Time**                                     | Timestamp when the flow started                                         |
| 8   | **Duration**                                       | Total duration of the flow in microseconds                              |
| 9   | **Forward Packet Count**                           | Number of packets from ingress traffic                                  |
| 10  | **Backward Packet Count**                          | Number of packets from egress traffic                                   |
| 11  | **Total Forward Packet Length**                    | Total size of packets from ingress traffic                              |
| 12  | **Total Backward Packet Length**                   | Total size of packets from egress traffic                               |
| 13  | **Maximum Forward Packet Length**                  | Maximum size of a single packet from ingress traffic                    |
| 14  | **Minimum Forward Packet Length**                  | Minimum size of a single packet from ingress traffic                    |
| 15  | **Mean Forward Packet Length**                     | Average size of packets from ingress traffic                            |
| 16  | **Standard Deviation of Forward Packet Length**    | Standard deviation in size of packets from ingress traffic              |
| 17  | **Maximum Backward Packet Length**                 | Maximum size of a single packet from egress traffic                      |
| 18  | **Minimum Backward Packet Length**                 | Minimum size of a single packet from egress traffic                      |
| 19  | **Mean Backward Packet Length**                    | Average size of packets sent from egress traffic                              |
| 20  | **Standard Deviation of Backward Packet Length**   | Standard deviation in size of packets from egress traffic                |
| 21  | **Flow Bytes per Second**                          | Average flow byte rate                                                  |
| 22  | **Flow Packets per Second**                        | Average flow packet rate                                                |
| 23  | **Mean Inter-Arrival Time of Flow**                | Average time between packets in the flow                                |
| 24  | **Standard Deviation of Inter-Arrival Time**       | Standard deviation of time between packets in the flow                  |
| 25  | **Maximum Inter-Arrival Time**                     | Maximum time between packets in the flow                                |
| 26  | **Minimum Inter-Arrival Time**                     | Minimum time between packets in the flow                                |
| 27  | **Total Forward Inter-Arrival Time**               | Total time between packets from ingress traffic                         |
| 28  | **Mean Forward Inter-Arrival Time**                | Average time between packets from ingress traffic                       |
| 29  | **Standard Deviation of Forward Inter-Arrival Time** | Standard deviation of time between packets from ingress traffic       |
| 30  | **Maximum Forward Inter-Arrival Time**             | Maximum time between packets from ingress traffic                       |
| 31  | **Minimum Forward Inter-Arrival Time**             | Minimum time between packets from ingress traffic                       |
| 32  | **Total Backward Inter-Arrival Time**              | Total time between packets from egress traffic                           |
| 33  | **Mean Backward Inter-Arrival Time**               | Average time between packets from egress traffic                         |
| 34  | **Standard Deviation of Backward Inter-Arrival Time** | Standard deviation of time between packets from egress traffic         |
| 35  | **Maximum Backward Inter-Arrival Time**            | Maximum time between packets from egress traffic                         |
| 36  | **Minimum Backward Inter-Arrival Time**            | Minimum time between packets from egress traffic                         |
| 37  | **Forward PSH Flag Count**                         | Number of PSH flags set in packets from ingress traffic                 |
| 38  | **Backward PSH Flag Count**                        | Number of PSH flags set in packets from egress traffic                   |
| 39  | **Forward URG Flag Count**                         | Number of URG flags set in packets from ingress traffic                 |
| 40  | **Backward URG Flag Count**                        | Number of URG flags set in packets from egress traffic                   |
| 41  | **Forward Header Length**                          | Total length of all headers from ingress traffic                    |
| 42  | **Backward Header Length**                         | Total length of all headers from egress traffic                   |
| 43  | **Forward Packets per Second**                     | Rate of packets from ingress traffic per second                         |
| 44  | **Backward Packets per Second**                    | Rate of packets from egress traffic per second                           |
| 45  | **Minimum Packet Length**                          | Smallest packet size observed in the flow                               |
| 46  | **Maximum Packet Length**                          | Largest packet size observed in the flow                                |
| 47  | **Mean Packet Length**                             | Average packet size observed in the flow                                |
| 48  | **Standard Deviation of Packet Length**            | Variability in packet size observed in the flow                         |
| 49  | **Variance of Packet Length**                      | Statistical measure of the dispersion of packet sizes in the flow       |
| 50  | **Total FIN Flag Count**                           | Combined count of FIN flags from both directions                        |
| 51  | **Total SYN Flag Count**                           | Combined count of SYN flags from both directions                        |
| 52  | **Total RST Flag Count**                           | Combined count of RST flags from both directions                        |
| 53  | **Total PSH Flag Count**                           | Combined count of PSH flags from both directions                        |
| 54  | **Total ACK Flag Count**                           | Combined count of ACK flags from both directions                        |
| 55  | **Total URG Flag Count**                           | Combined count of URG flags from both directions                        |
| 56  | **Total CWE Flag Count**                           | Combined count of CWE flags from both directions                        |
| 57  | **Total ECE Flag Count**                           | Combined count of ECE flags from both directions                        |
| 58  | **Download/Upload Ratio**                          | Ratio of downlink to uplink traffic                                     |
| 59  | **Mean Packet Length (Forward)**                   | Average packet size from ingress traffic                                |
| 60  | **Mean Packet Length (Backward)**                  | Average packet size from egress traffic                                  |
| 61  | **Forward Bytes in Bulk**                          | Total bytes sent in bulk from ingress traffic                                |
| 62  | **Forward Packets in Bulk**                        | Total packets sent in bulk from ingress traffic                              |
| 63  | **Forward Bulk Rate**                              | Rate at which data is sent in bulk from ingress traffic                      |
| 64  | **Backward Bytes in Bulk**                         | Total bytes received in bulk from egress traffic                              |
| 65  | **Backward Packets in Bulk**                       | Total packets received in bulk from egress traffic                            |
| 66  | **Backward Bulk Rate**                             | Rate at which data is received in bulk from egress traffic                    |
| 67  | **Subflow Forward Packets**                        | Number of packets in the subflow from ingress traffic                        |
| 68  | **Subflow Forward Bytes**                          | Number of bytes in the subflow from ingress traffic                          |
| 69  | **Subflow Backward Packets**                       | Number of packets in the subflow from egress traffic                          |
| 70  | **Subflow Backward Bytes**                         | Number of bytes in the subflow from egress traffic                            |
| 71  | **Initial Window Bytes (Forward)**                 | Initial window size in bytes from ingress traffic                  |
| 72  | **Initial Window Bytes (Backward)**                | Initial window size in bytes from egress traffic                 |
| 73  | **Active Packets**                                 | Number of packets sent during active periods of flow                    |
| 74  | **Minimum Forward Header Length**                  | Minimum header length from ingress traffic                          |
| 75  | **Mean Active Time**                               | Average time in which the flow is actively sending data                 |
| 76  | **Standard Deviation of Active Time**              | Variability in the active times of the flow                             |
| 77  | **Maximum Active Time**                            | Longest time the flow was active without interruption                   |
| 78  | **Minimum Active Time**                            | Shortest active period of the flow                                      |
| 79  | **Mean Idle Time**                                 | Average time in which the flow is not actively sending data             |
| 80  | **Standard Deviation of Idle Time**                | Variability in the idle times of the flow                               |
| 81  | **Maximum Idle Time**                              | Longest idle time without any packets sent                              |
| 82  | **Minimum Idle Time**                              | Shortest idle period of the flow                                        |
