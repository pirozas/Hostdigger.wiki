
## Hostdigger

**Hostdigger** is a versatile and powerful command-line tool designed to help users globally find bughosts for free internet access and bypass ISP firewalls. This universal scanner supports various scanning modes and offers a range of customizable options to efficiently discover and enumerate network hosts across all countries.

### Key Features

1. **Ping Scan**:
   - **Purpose**: Assess the availability and responsiveness of hosts by sending ICMP echo requests.
   - **Usage**: Quickly determine if a host is reachable or down, useful for network diagnostics.
   - **Example**:
     - **File Input**:
       ```bash
       hostdigger ping -f targets.txt
       ```
       - **Description**: Pings all hosts listed in `targets.txt` to check their status.
     - **CIDR Input**:
       ```bash
       hostdigger ping -c [192.168.1.0/24](http://192.168.1.0/24)
       ```
       - **Description**: Pings all IP addresses within the CIDR range `[192.168.1.0/24](http://192.168.1.0/24)` to check their status.

2. **TLS Scan**:
   - **Purpose**: Identify and verify TLS/SSL certificates on designated ports to ensure secure communication.
   - **Usage**: Assess the validity, configuration, and details of TLS certificates on web servers.
   - **Example**:
     - **File Input**:
       ```bash
       hostdigger tls -f domains.txt -p 443
       ```
       - **Description**: Scans all domains listed in `domains.txt` on port 443 for TLS certificates and their details.
     - **CIDR Input**:
       ```bash
       hostdigger tls -c [192.168.1.0/24](http://192.168.1.0/24) -p 443
       ```
       - **Description**: Scans all IP addresses within the CIDR range `[192.168.1.0/24](http://192.168.1.0/24)` on port 443 for TLS certificates.

3. **SNI Scan**:
   - **Purpose**: Extract Server Name Indication (SNI) from TLS handshakes to reveal hostnames associated with IP addresses.
   - **Usage**: Useful for identifying virtual hosts on a server and understanding the hosted services.
   - **Note**: For SNI scans, domains must be used rather than CIDRs or IP ranges.
   - **Example**:
     - **File Input**:
       ```bash
       hostdigger sni -f domains.txt
       ```
       - **Description**: Extracts SNI information from all domains listed in `domains.txt`, showing the hostnames served by those domains.

4. **SSH Scan**:
   - **Purpose**: Test SSH services to evaluate their responses and behavior using customizable payloads. This feature is particularly useful for identifying vulnerabilities or configurations in SSH servers.
   - **Usage**: Conduct SSH scans with the option to specify a custom payload. If no payload is provided, an inbuilt default payload is used. Supports input files or CIDR ranges for specifying the targets.
   - **Options**:
     - `--server` or `-s`: Define the SSH server (domain or IP address) to use for sending SSH requests.
     - `--payload` or `-d`: Specify a custom payload to be used in the SSH scan. If omitted, the inbuilt default payload is used.
     - `--file` or `-f`: Specify a file containing a list of targets (domains, IPs, or CIDRs) to scan.
     - `--cidr` or `-c`: Directly provide CIDR blocks for scanning.
   - **Examples**:
     - **With Custom Payload**:
       - **File Input**:
         ```bash
         hostdigger ssh -f targets.txt -s [ssh.example.com](http://ssh.example.com/) -d "custom_payload"
         ```
         - **Description**: Tests SSH services on hosts listed in `targets.txt` using `[ssh.example.com](http://ssh.example.com/)` as the server for sending requests, with the provided `custom_payload`.

       - **CIDR Input**:
         ```bash
         hostdigger ssh -c [192.168.1.0/24](http://192.168.1.0/24) -s [ssh.example.com](http://ssh.example.com/) -d "custom_payload"
         ```
         - **Description**: Scans all IP addresses within the CIDR range `[192.168.1.0/24](http://192.168.1.0/24)` for SSH services, using `[ssh.example.com](http://ssh.example.com/)` as the server and applying the `custom_payload`.

     - **Without Custom Payload**:
       - **File Input**:
         ```bash
         hostdigger ssh -f targets.txt -s [ssh.example.com](http://ssh.example.com/)
         ```
         - **Description**: Tests SSH services on hosts listed in `targets.txt` using `[ssh.example.com](http://ssh.example.com/)` as the server, with the inbuilt default payload.

       - **CIDR Input**:
         ```bash
         hostdigger ssh -c [192.168.1.0/24](http://192.168.1.0/24) -s [ssh.example.com](http://ssh.example.com/)
         ```
         - **Description**: Scans all IP addresses within the CIDR range `[192.168.1.0/24](http://192.168.1.0/24)` for SSH services, using `[ssh.example.com](http://ssh.example.com/)` as the server with the inbuilt default payload.

5. **Probe Scan**:
   - **Purpose**: Send specific requests to ports to identify services or extract information from servers.
   - **Usage**: Useful for probing various services and gathering information based on predefined probes. This feature does not accept custom payloads but sends standard probes to specified ports.
   - **Options**:
     - `--file` or `-f`: Specify a file containing a list of targets to probe.
     - `--port` or `-p`: Define the port to probe.
   - **Example**:
     - **File Input**:
       ```bash
       hostdigger probe -f targets.txt -p 80
       ```
       - **Description**: Sends standard probes to port 80 on all hosts listed in `targets.txt` to identify active services.
     - **CIDR Input**:
       ```bash
       hostdigger probe -c [192.168.1.0/24](http://192.168.1.0/24) -p 80
       ```
       - **Description**: Sends standard probes to port 80 on all IP addresses within the CIDR range `[192.168.1.0/24](http://192.168.1.0/24)` to identify active services.

6. **Sweep Scan**:
   - **Purpose**: Perform a series of HTTP/HTTPS requests to detect services behind CDNs and proxies.
   - **Usage**: Discover services obscured by CDNs, proxies, or load balancers.
   - **Options**:
     - `--file` or `-f`: Specify a file containing a list of targets to sweep.
   - **Example**:
     - **File Input**:
       ```bash
       hostdigger sweep -f domains.txt
       ```
       - **Description**: Sends a series of HTTP/HTTPS requests to all domains listed in `domains.txt` to identify services that may be hidden behind CDNs or proxies.

For any questions or support, feel free to reach out via Telegram: [@pirozas](https://t.me/pirozas).