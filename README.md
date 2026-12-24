# EIGRP Dynamic Routing Lab - Cisco Packet Tracer

## 📌 About This Project
This is my EIGRP lab in Cisco Packet Tracer. After Static Routing and RIP, I learned EIGRP (Enhanced Interior Gateway Routing Protocol), which is a Cisco proprietary dynamic routing protocol.

## 🛠️ Lab Setup
- **Tool:** Cisco Packet Tracer
- **Routers:** 7 x Cisco 2911 Routers
- **Switches:** 5 x 2960-24TT Switches
- **PCs:** 10 PCs (PC0 to PC9)
- **Networks:** 192.168.1.0/24 to 192.168.7.0/24
- **Protocol:** EIGRP AS 100

## ⚙️ Configuration Commands
enable
configure terminal
router eigrp 100
network 192.168.1.0 0.0.0.255
network 192.168.7.0 0.0.0.255
no auto-summary
end

> Note: All routers use the same AS number 100. Network address changes on each router.

## ✅ Verification
- `show ip eigrp neighbors`
- `show ip route` - EIGRP routes are shown with **D**
- `ping` - PC to PC pings were Successful

## 💡 What I Learned
1. EIGRP is faster than RIP because it does not wait for periodic updates.
2. All routers must have the same AS number to become neighbors.
3. EIGRP uses bandwidth and delay to choose the best path, not just hop count like RIP.

## 🚀 Next Step
Next, I will learn OSPF.

---
*Learning in Public | Networking Student*
