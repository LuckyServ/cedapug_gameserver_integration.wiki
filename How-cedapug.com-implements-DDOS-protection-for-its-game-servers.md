### Problem
Source engine servers are easily overwhelmed by adversarial packets.

### Target audience
This is intended for [Sourcemod](https://www.sourcemod.net/) server owners / maintainers who wish to implement a more robust DDOS protection.

### Solution
Dynamically protect your servers from DDOS attacks and unwanted requests using the kernel level firewall `iptables` and a little [Python](https://www.python.org/downloads/).

Hosting provider aside, one of the best ways to protect your game servers on your end is to restrict requests through `iptables`. Requests are blocked before they can reach the server. Ideally, only the players should be allowed to make requests to the server. 

### Disclaimer
To be clear, this is an extreme measure. This method will prevent any random player from joining to spectate or other services from properly listing your server and its information through [Server queries](https://developer.valvesoftware.com/wiki/Server_queries).

Also, the provided scripts are crude but good enough. Python's not really my thing. Also, I'd highly suggest blocking port 5000 or whatever port your python server is running on from receiving requests from non localhost sources.

### Requirements
* Linux host with root priviledges
* [Python 3](https://www.python.org/downloads/)
* [System2 extension for sourcemod](https://github.com/dordnung/System2)
* [sm-json](https://github.com/clugg/sm-json)

***


### Setup

You'll need to make your own sourcemod plugin that calls `StartProtectServer()` depending on whatever trigger you decide. It goes a little something like this:

1. [Sourcemod plugin](#sourcemod-plugin) sends list of current player ips to a small python server [iptables.py](#iptablespy).
2. Python server writes a few `iptables` rules making sure only those ips are allowed to make requests to the game server.
3. Python server or [iptables_clear.py](#iptables_clearpy) will later remove those rules once they are no longer needed.

### Example iptables rules
The EXPIRE comment is used by the [iptables_clear.py](#iptables_clearpy) script in case the python server doesn't cleanup the rules for whatever reason.

```bash
-A INPUT -p udp -m udp --dport 27026 -m length --length 2521:65535 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -p udp -m udp --dport 27026 -m length --length 60 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -p udp -m udp --dport 27026 -m length --length 46 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -p udp -m udp --dport 27026 -m length --length 30:32 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -p udp -m udp --dport 27026 -m length --length 0:28 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -s xxx.xxx.xxx.xxx/32 -p udp -m udp --dport 27026 -m limit --limit 200/sec --limit-burst 10 -m comment --comment "EXPIRE 1712812277" -j ACCEPT
-A INPUT -p tcp -m tcp --dport 27026 -m comment --comment "EXPIRE 1712812277" -j DROP
-A INPUT -p udp -m udp --dport 27026 -m comment --comment "EXPIRE 1712812277" -j DROP
```


***


### sourcemod plugin

- Game starting or something like a `!ddos_start` command should call `StartProtectServer()`.
- Game ending or something like `!ddos_end` should call to `EndProtectServer()`.

```sourcepawn
public void StartProtectServer()
{
    JSON_Array ipsJSON = GetPlayerIPs();
    char ipsData[MAX_DATA_SIZE];
    ipsJSON.Encode(ipsData, sizeof(ipsData));
    json_cleanup_and_delete(ipsJSON);

    char url[MAX_DATA_SIZE];
    char port[10];

    GetConVarString(FindConVar("hostport"), port, sizeof(port));

    strcopy(url, sizeof(url), "http://127.0.0.1/start?port=");
    StrCat(url, sizeof(url), port);
    StrCat(url, sizeof(url), "&ips=");
    StrCat(url, sizeof(url), ipsData);

    System2HTTPRequest httpRequest = new System2HTTPRequest(PrintResponseCallback, url);
    httpRequest.SetPort(5000);
    httpRequest.GET();
    delete httpRequest;
}

public void EndProtectServer()
{
    char url[MAX_DATA_SIZE];
    char port[10];
    GetConVarString(FindConVar("hostport"), port, sizeof(port));

    strcopy(url, sizeof(url), "http://127.0.0.1/end?port=");
    StrCat(url, sizeof(url), port);

    System2HTTPRequest httpRequest = new System2HTTPRequest(PrintResponseCallback, url);
    httpRequest.SetPort(5000);
    httpRequest.GET();
    delete httpRequest;
}

public JSON_Array GetPlayerIPs()
{
    JSON_Array ipsJSON = new JSON_Array();
    char ip[100];

    for (new client = 0; client <= MaxClients; client++) {
        if (IsHumanPlaying(client))
        {
            GetClientIP(client, ip, 100, true);
            ipsJSON.PushString(ip);
        }
    }
    
    return ipsJSON;
}
```

### crontab
Python server should be run on reboot, while the clear script should run every minute to remove expired rules.

```bash
@reboot /usr/bin/nohup /usr/bin/python3 /home/steam/cedapug-servers/.scripts/iptables.py
* * * * * /usr/bin/python3 /home/steam/cedapug-servers/.scripts/iptables_clear.py
```

### iptables.py
Python server that receives the sourcemod plugin ips and adds the iptables rules. You don't need to touch your already existing iptables rules since the `-I` flag will put these rules first.

```python
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse
from urllib.parse import parse_qs
import json
import time
import os
import subprocess
import re
import requests
import base64

class IPTablesHandler(BaseHTTPRequestHandler):
    def _set_response(self):
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()

    def do_GET(self):
        if (self.client_address[0] != '127.0.0.1'):
            self.send_response(404)
            self.wfile.write(bytes("Not Authorized", "utf-8"))
            return

        self._set_response()

        if "/end" in self.path:
            self.end()
        elif "/start" in self.path:
            self.start()
        elif "/demos" in self.path:
            self.demos()

    def demos(self):
        self.demos_clear()

        params = parse_qs(urlparse(self.path).query)

        if ("gameid" not in params or "map" not in params):
            return

        self.demos_upload(params["gameid"][0], params["map"][0])

    def demos_clear(self):
        with os.scandir("/home/steam/l4d2/sourcetv") as files:
            for file in files:
                age = time.time() - file.stat().st_mtime
                if (age > 7200):
                    os.remove(file.path)


    def demos_upload(self, gameId, map):
        fileName = f"{gameId}_{map}.dem"
        filePath = f"/home/steam/l4d2/sourcetv/{fileName}"

        try:
            with open(filePath, "rb") as demoFile:
                encodedBody = base64.b64encode(demoFile.read())
                postData = {
                    "name": fileName,
                    "body": encodedBody.decode("ascii"),
                    "key": "1A87B4FC-A591-4F5A-A2E7-A7232E582CA0"
                }
                response = requests.post("https://cedapug.com/cedapug/php/api/demo.php", json=postData)
                if (response.status_code != 200):
                    print(f"bad response code: {response.status_code}")
                    print(response.text)
                    return

            os.remove(filePath)
        except IOError:
            print(f"File error: {filePath}")

    def start(self):
        params = parse_qs(urlparse(self.path).query)

        if ("ips" not in params or "port" not in params):
            return

        ips = json.loads(params["ips"][0])
        port = params["port"][0]
        commands = []
        current_time = int(time.time())

        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")
        commands.append(f"/sbin/iptables -I INPUT -p tcp --dport {port} -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")

        for ip in ips:
            commands.append(f"/sbin/iptables -I INPUT -s {ip} -p udp --dport {port} -j ACCEPT -m limit --limit 200/sec --limit-burst 10 -m comment --comment \"EXPIRE {current_time+3600}\"")

        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -m length --length 0:28 -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")
        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -m length --length 30:32 -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")
        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -m length --length 46 -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")
        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -m length --length 60 -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")
        commands.append(f"/sbin/iptables -I INPUT -p udp --dport {port} -m length --length 2521:65535 -j DROP -m comment --comment \"EXPIRE {current_time+3600}\"")

        for command in commands:
            print(command)
            os.system(command)

    def end(self):
        params = parse_qs(urlparse(self.path).query)

        if "port" not in params:
            return

        port = params["port"][0]

        proc = subprocess.Popen(['/sbin/iptables','-S'], stdout=subprocess.PIPE)

        while True:
            line = proc.stdout.readline()

            if not line:
                break

            line = line.decode("utf-8").strip()

            # Check if iptables is an expire rule
            if f"--dport {port}" not in line:
                continue

            # Check if expired
            print(f"/sbin/iptables -D {line[2:]}");
            os.system(f"/sbin/iptables -D {line[2:]}");

def run(server_class=HTTPServer, handler_class=IPTablesHandler, port=5000):
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    print('Starting httpd...')
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass
    httpd.server_close()
    print('Stopping httpd...\n')

if __name__ == '__main__':
    run()
```

### iptables_clear.py
Python script to cleanup expired rules.

```python
#!/usr/bin/env python3
import os
import subprocess
import re
import time

proc = subprocess.Popen(['/sbin/iptables','-S'], stdout=subprocess.PIPE)

while True:
    line = proc.stdout.readline()

    if not line:
        break

    line = line.decode("utf-8").strip()

    # Check if iptables is an expire rule
    if "EXPIRE" not in line:
        continue

    # Check if expired
    expire_index = line.find("EXPIRE") + len("EXPIRE") + 1
    expire_time = int(re.compile("(\d+)").match(line[expire_index:]).group(1))
    current_time = int(time.time())

    if current_time >= expire_time:
        print(f"/sbin/iptables -D {line[2:]}");
        os.system(f"/sbin/iptables -D {line[2:]}");
```