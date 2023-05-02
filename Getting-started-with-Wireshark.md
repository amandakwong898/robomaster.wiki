**Steps for getting started:**

1. [Download the Wireshark PCAP file.](https://mega.nz/file/KPQjyZAA#LJB8vjUjuoIeAWAVcNDWmvde0-6FfNi-U9R-YnlIgn8)
2. Import the PCAP file into Wireshark. (File -> Open).
3. Sort the captured packets by "Protocol" in Wireshark.
4. The packets for the loaded program will be be marked as "FTP-DATA" in the Protocol column.

[**Try editing the packets**](https://stackoverflow.com/questions/67931745/insert-remove-and-modify-bytes-from-packet-of-pcap-file-in-linux):
1. Export the captured packets to plain text with **only the Packet Bytes** option set. (File -> Export File Dissections -> As Plain Text)
2. Modify the captured packets in plain text.
3. Import the modified packets back to Wireshark. (File -> Import From Hex Dump)

**Needs research:**
1. Research how to resend the modified packets from Wireshark to the RoboMaster


