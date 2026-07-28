# Complete Guide to OpenWrt IPv6 Configuration

## Foreword

This solution aims to help you elegantly configure and use IPv6 functionality in an **OpenWrt main router PPPoE environment**.

> **To "hand-holders" and Side-Gateway users**
> * **No configuration schemes for side-gateways (bypass gateways) are provided.** Using a main router is strongly recommended; [see reasons here](https://web.archive.org/web/20250410000101/https://github.com/Aethersailor/Custom_OpenClash_Rules/wiki/关于旁路由的一些吐槽).
> * This document does not cover secondary routers; please search for relevant tutorials.
> * Please read the documentation in full before asking questions to ensure your query is not already answered.

---

## Quick Guide: Check Your Network Environment

Before starting, please determine your broadband environment. This will decide which configuration scheme you need to follow.

1.  **Confirm Modem Operating Mode**:
    *   **Bridge Mode**: The modem only handles optical-electrical conversion, and the router performs PPPoE dialing. **This is the recommended mode.**
    *   **Route Mode**: The modem handles dialing and routing, and the router acts as a secondary router. This mode may cause IPv6-PD allocation issues; it is recommended to switch to Bridge Mode.

2.  **Confirm IPv6-PD (Prefix Delegation) Availability**:
    *   **IPv6-PD Available**: Your ISP assigns an address block (usually `/56` or `/60`), allowing your router to assign public IPv6 addresses to LAN devices. **This is the ideal scenario.**
    *   **No IPv6-PD**: Your ISP only assigns a `/64` address to the router's WAN port, which cannot be delegated downward. This is common in some campus networks or special network environments.

**Based on your findings, choose the corresponding scheme:**

*   **【Scheme 1: IPv6-PD (Recommended)】** If you can obtain IPv6-PD, please continue reading the subsequent sections of this document.
*   **【Scheme 2: IPv6 Relay】** If you cannot obtain IPv6-PD but the WAN port has a `/64` address, please jump directly to 👉 **[IPv6 Relay Scheme](./ipv6中继.md)**.

---

## Scheme 1: IPv6-PD Setup (Recommended)

This scheme applies to the vast majority of home broadband environments.

### Step 1: WAN Interface Settings

**Goal**: Allow the router to obtain an IPv6 address and an IPv6-PD prefix via dialing.

We provide "Automatic" and "Manual" methods. **The "Automatic" method is recommended** unless you have special requirements.

#### Automatic Creation (Recommended)

1.  **Delete the old WAN6 interface** (if any).
2.  Go to `Network > Interfaces > WAN` and click "Edit".
3.  Under **Advanced Settings**, configure as follows:
    *   **Request IPv6 address**: Set to `Automatic`.
    *   **Use built-in IPv6 management**: `Checked`.
    *   **Use DNS servers advertised from peer**: `Checked`.
    *   **Delegate IPv6 prefix**: `Checked`.
    *   **IPv6 assignment length**: `Disabled`.
    *   **IPv6 preference**: `Leave blank`.
    ![WAN Advanced Settings](/pics/v6-1.png)
    ![WAN Advanced Settings](/pics/v6-2.png)
4.  Switch to **DHCP Server > IPv6 Settings** and ensure all services here are `Disabled`.
    ![WAN Interface DHCP IPv6 Settings](/pics/v6-3.png)
5.  Save & Apply.

Once completed, you should see a virtual interface named `wan_6` on the interface home page, and it should have successfully obtained an **IPv6 Address** and **IPv6-PD Prefix**.
![WAN IPv6-PD Address Confirmation](/pics/wan.png)

> **If an IPv6-PD address was not obtained**:
> 1.  **Check the modem**: Confirm the modem is in bridge mode and IPv4/IPv6 dual-stack is enabled.
> 2.  **Contact Maintenance**: Contact the installation technician directly to confirm that your broadband package supports IPv6-PD. This is more effective than calling 100XX customer service.

#### Manual Creation (Backup)

If you do not want to automatically create a `wan_6` interface, you can configure it manually:

1.  Ensure that IPv6-related options in the WAN port advanced settings are `Disabled`.
2.  On the `Network > Interfaces` page, create a new interface named `WAN6`.
3.  **Protocol**: `DHCPv6 client`.
4.  **Request IPv6 prefix of length**: `Automatic`.
5.  Configure **General Settings** and **Advanced Settings** as shown in the figures below:
    ![WAN6 Interface Configuration 1](/pics/wan6-1.png)
    ![WAN6 Interface Configuration 2](/pics/wan6-2.png)
6.  Save & Apply.

### Step 2: LAN Interface Settings

**Goal**: Allow devices in the local area network to obtain public IPv6 addresses and access the internet normally.

Go to `Network > Interfaces > LAN` and click "Edit".

1.  In **DHCP Server > General Settings**, ensure `Ignore interface` is **unchecked**.
2.  Switch to **DHCP Server > IPv6 Settings**, which is the core of the configuration.
    *   **Router Advertisement-Service (RA)**: `server mode`.
    *   **DHCPv6-Service**: `disabled`.
    *   **NDP-Proxy**: `disabled`.
    *   **Announced DNS servers**: `Leave blank`.
    ![LAN DHCP Server IPv6 Settings 1](/pics/v6-5.png)
    ![LAN DHCP Server IPv6 Settings 2](/pics/v6-6.png)
3.  Switch to **RA Settings**.
    *   **Default router**: `forced`.
    *   **Announced DNS servers**: `Leave blank`.
    *   **Suppress default router advertisements**: `Unchecked`.
    *   **Other configurations**: `Unchecked`.

### Step 3: DNS Settings (Important)

**Core Principle: Make all devices use the router's IPv4 address as the sole DNS server. This allows them to resolve both IPv4 and IPv6 domains and is the most stable and compatible solution.**

1.  **Global DNS Settings**
    *   Go to `Network > DHCP/DNS`.
    *   In **Advanced Settings**, **uncheck** `Filter IPv6 AAAA records`. This allows Dnsmasq itself to handle AAAA records.
    ![Dnsmasq IPv6 AAAA Record Filter Settings](/pics/v6-7.png)

2.  **LAN Port DNS Announcement Settings**
    *   In the LAN port configuration in **Step 2**, we disabled all IPv6-related DNS pushes. This forces all client devices to obtain only the router's IPv4 address (e.g., `192.168.1.1`) as the DNS server.
    *   **Why do this?**
        *   **Avoid Complexity**: No need to tinker with IPv6 DNS, reducing the possibility of errors.
        *   **Improve Compatibility**: Some devices (especially Windows) may experience resolution confusion or latency when obtaining both IPv4 and IPv6 DNS.
        *   **How it works**: DNS queries are application-layer protocols. Whether initiated via IPv4 or IPv6, as long as the DNS server (Dnsmasq) supports it, it can return AAAA (IPv6) records.
        ![OpenWrt IPv4 Address as DNS](/pics/nslookup.png)

### Step 4: IPv6 Suffix and Fixed Addresses (Optional)

By default, devices use SLAAC (Stateless Address Autoconfiguration) to generate a random IPv6 address suffix, which may cause addresses to change frequently. To obtain a fixed, predictable IPv6 address, using the EUI-64 suffix is recommended.

1.  Go to `Network > Interfaces > LAN` and click "Edit".
2.  In **Advanced Settings**, find `IPv6 suffix` and enter `eui64`.
    ![LAN IPv6 Suffix Settings](/pics/eui64.png)
3.  Save & Apply.

This ensures the device's IPv6 address suffix is generated based on its MAC address, keeping it consistent. For more technical details, refer to [Notes on EUI-64](./关于eui64的一些说明.md).

### Step 5: Testing IPv6 Connectivity

1.  **Disable browser Secure DNS (DoH)**, otherwise, it will bypass your router's DNS.
2.  Use browsers like `Edge` / `Chrome` to visit [https://testipv6.cn/](https://testipv6.cn/).
3.  If everything is correct, you should see a "Passed" result.
    ![IPv6 Test Results](/pics/ipv6test.png)

> **Note**: Using Firefox for testing is not recommended as it enables DoH by default and prioritizes IPv4.

---

## Firewall and Port Opening

**Core Concept: IPv6 does not have NAT; devices obtain public addresses. Therefore, "Port Forwarding" does not exist; there is only "Firewall Allowing".**

By default, for security reasons, the OpenWrt firewall blocks all inbound connections from the public network to LAN devices (except ICMPv6).

If you need to access a device inside the LAN from the outside (e.g., NAS, server), you must manually create a firewall rule.

1.  Go to `Network > Firewall > Traffic Rules`.
2.  Create a new rule:
    *   **Source zone**: `wan`
    *   **Destination zone**: `lan`
    *   **Destination address**: Enter the **suffix** part of the device's IPv6 address (e.g., `::xxxx:xxxx:xxxx:xxxx`). Entering only the suffix prevents the rule from failing if the ISP changes the prefix.
    *   **Destination port**: Enter the port you need to open (e.g., `5000`).
    *   **Action**: `accept`.

For detailed settings, refer to: [ImmortalWrt FAQ - How to correctly configure port forwarding for IPv6?](https://web.archive.org/web/20250410000101/https://github.com/immortalwrt/user-FAQ/blob/main/immortalwrt%20常见问题指北.md#6-ipv6如何正确配置端口转发)

---

## Lean's Lede Firmware Reference

The Lede settings interface differs slightly, but the principles are the same. Below are the key configuration items for your reference.

*   **WAN Port**:
    *   Advanced Settings > `Use built-in IPv6 management`
    *   Advanced Settings > `Use DNS servers advertised from peer`
    *   Advanced Settings > `Disable IPv6 assignment length`
    *   Advanced Settings > `Delegate IPv6 prefix`
*   **LAN Port**:
    *   DHCP Server > IPv6 Settings > `Router Advertisement Service`: `server mode`
    *   DHCP Server > IPv6 Settings > `DHCPv6 Service`: `server mode`
    *   DHCP Server > IPv6 Settings > `NDP Proxy`: `disabled`
*   **Dnsmasq**:
    *   Network > Dnsmasq > `Filter IPv6 AAAA records`: `Unchecked`

---

## FAQ

1.  **Why can't my device obtain an IPv6 address?**
    *   **Modem Mode**: Confirm it is in bridge mode and IPv4/IPv6 dual-stack is enabled.
    *   **ISP Support**: Confirm your broadband package supports IPv6-PD.
    *   **OpenWrt Settings**: Carefully double-check the WAN and LAN settings in this document.
    *   **The Reboot Method**: Restart the router and the client devices.

2.  **Why is IPv6 slow or unstable?**
    *   **DNS Issues**: Check if you followed the DNS settings suggestions in this document to avoid using IPv6 DNS.
    *   **Hardware Performance**: Older routers may not handle IPv6 traffic efficiently.
    *   **ISP Network**: Sometimes the quality of the ISP's IPv6 network itself may fluctuate.

3.  **How to test via command line?**
    *   `ping -6 ipv6.google.com` (Windows) or `ping6 ipv6.google.com` (Linux/macOS)
    *   `nslookup -q=AAAA ipv6.google.com`
