### How can I get help?

_Join the [Juice Labs Discord Server](https://discord.gg/xWHXNX8b3V), and ask in the #questions channel._

### How can I provide feedback?

_Join the [Juice Labs Discord Server](https://discord.gg/xWHXNX8b3V), and ask in the #feedback channel._

### Can I run the Juice Client and Juice Server on the same machine just to try it out?

_Yes, this is called Loopback Mode.  Just point the client to_ `127.0.0.1`_.  Of course the machine will need a physical GPU to act as a Juice Server._

### Can I run the Juice Client inside a virtual machine or a container?

_Yes._

### Can I run the Juice Server inside a virtual machine or a container?

_Yes, as long as the server software has access to the attached physical GPU._

### Does anything about the Juice Client and Juice Server operating environments need to match?

_No, you can run any combination of Client and Server (Windows or Ubuntu, physical machines or VMs or containers) - the Juice communication protocol between the Client and Server is always the same, so the systems do not need to match._

### I'm running out of disk space - how can I clear (part of) the Juice Server cache?

_In_ `JuiceServer-*\agent\juicecache` _, you will see a directory for each application you've tried via Juice. You can safely clear or remove these directories, and the cache will refill as needed through usage._

### Is there a way to aggregate or manage multiple GPU instances at once?

_Yes, watch this space for imminent developments!_

### Where do I find logs?

| OS | Client/Server | Log location |
|:---:|:---:|---|
|Ubuntu|Client|`logFile` parameter in `juice.cfg`|
|Ubuntu|Server|`JuiceServer/agent/log`|
|Windows|Client|`logFile` parameter in `juice.cfg`|
|Windows|Server|`JuiceServer-windows/agent/log`|

### This is cool! Can I use Juice for commercial purposes?

_You're using the Community Version of Juice, which is limited to non-commercial use according to the_ [Terms and Conditions](https://github.com/Juice-Labs/juice-hub/wiki/Terms-and-Conditions) _.  To license Juice for your organization or business, reach out to us at_ `info@juicelabs.co` 