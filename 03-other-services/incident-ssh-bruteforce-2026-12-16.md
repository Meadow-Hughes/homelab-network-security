# Incident: SSH brute-force attempt against docker-host

**Detected:** 2026-12-16, deliberately generated traffic to test the SSH brute-force detection and response process.

**Summary:** I ran a scripted series of failed SSH login attempts from the Admin laptop against `docker-host` to test whether CrowdSec's `ssh-bf` scenario would detect the activity and trigger the firewall bouncer. Instead, OpenSSH's built-in per-source penalty system kicked in before CrowdSec could detect the attempt. After the first two connections, which generated six failed password attempts in total, OpenSSH began dropping subsequent connections before authentication could actually take place. This means CrowdSec was never proven end to end by this test, but it uncovered an unknown layer of SSH protection running on `docker-host`, that I had not previously identified.

**Timeline** (from `/var/log/auth.log`, NZDT):
- `12:51:24`  first SSH connection from 192.168.88.244 (Admin laptop). Three failed password attempts logged for user `meadow`.
- `12:51:26`–`12:51:28` the connection closes normally, with `Connection closed by authenticating user ... [preauth]` logged.
- `12:51:28`  A second connection following the same pattern. Another three failed passwords logged before it closed at `12:51:30`.
- `12:51:30` onward - The remaining 12 connection attempts from the same 15-attempt loop were dropped duringg the handshake. The logs showed `sshd[658]: drop connection #0 from [192.168.88.244]:... penalty: failed authentication`.
- Ran`cscli alerts list` and `cscli decisions list` on `docker-host` throughout the test to check for an alert or ban decision, but neither showed any.

**Evidence:** `auth.log` showing the failed password attempts from the first two connections, followed by the subsequent connection drops and penalty messages. 
`sshd -T | grep -i penalt` showing the configured `persourcepenalties authfail:5 ... min:15 max:600`.
Output from `cscli alerts list` and `cscli decisions list`, showing that CrowdSec had not generated an alert or ban.

**Source and destination:** 192.168.88.244 - Admin laptop
192.168.10.98 - `docker-host` (Services VLAN) 

**Classification:** Benign policy event - deliberate test traffic.
The traffic was deliberately generated as part of the homelab testing process.

**Impact:** None.OpenSSH started rejecting the connections within approximately seven seconds of the first failed login, well before all 15 attempts could complete. The host's built-in protection stopped the repeated login attempts without requiring any intervention

**Response:** None needed. This was an intentional test, and OpenSSH handled it automatically before CrowdSec's detection process could take effect.

**What this actually shows:**
That `docker-host` has two independent layers of SSH protection:
OpenSSH's`PerSourcePenalties` - built-in protection in recent OpenSSH versions that penalises sources after certain authentication failures.
CrowdSec - Monitors authentication logs for suspicious activity and can create ban decisions that are enforced by the firewall bouncer.

In this example, OpenSSh stopped the attempts first. It began dropping connections before enough failed-password events could accumulate in auth.log for CrowdSec's ssh-bf scenario to trigger.
Although CrowdSec appears to be configured correctly, its SSH detection and enforcement have not yet been proven, as he host's own protection prevented the test from reaching that stage.

**follow-up** 
I'm leaving the existing OpenSSH configuration as it is rather than weakening its protection just to make the CrowdSec test work.
