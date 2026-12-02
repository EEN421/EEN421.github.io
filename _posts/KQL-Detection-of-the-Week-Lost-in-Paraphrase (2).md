---
layout: post
title: "KQL Detection of the Week: Lost in Paraphrase"
subtitle: "Seventeen Detections, Fourteen Contexts Their Sources Don't Support, and Where the Meaning Changed"
date: 2026-12-01
author: DevSecOpsDad
tags:
  - KQL Detection of the Week
  - kql
---

![Lost in Paraphrase](/assets/img/LostInParaphrase/Hero.png)

Every detection in a Detection Engineering Brief opens with an **Intelligence Context** section: a link to the source, and a sentence or two saying what that source reported. Everything below it is built on that sentence. The table choice, the join, the threshold, and the severity all assume the sentence is an accurate summary. This week I checked each of those sentences against the page it cites.

The [DevSecOpsDadAttack Detection Engineering pipeline](https://devsecopsdadattack.com/detectionengineering/) produced seventeen detections across five days. Six cover the vCenter authentication bypass CVE-2026-123890, four cover the Zimbra impersonation bug CVE-2026-73571, three cover ARTEX, and one each covers the newer vCenter directory bug CVE-2026-123903, Webworm's SoftEther bridge, an NGINX HTTP/2 use-after-free, and a vishing-to-exfiltration chain. Eight source articles in all, and every one of them was fetched and read for this edition.

**Fourteen of the seventeen intelligence context sections say something their source doesn't.** Not typos, and not vague summaries. Specific, checkable claims: port numbers the source never gave, crash signatures the source warned against, threat actors the source didn't attribute that activity to. In one case, the context says the opposite of what the source says. The three that are faithful to their sources are also the three detections whose logic follows the attack as the source describes it. That doesn't make them correct (one of them doesn't compile), but it's worth noticing.

[Two Things Called SharePoint](https://devsecopsdadattack.com/2026-11-12-KQL-Detection-of-the-Week-Two-Things-Called-SharePoint/) was about reports that were *ambiguous*: the word "SharePoint" could mean two products, and the pipeline picked the wrong one. This week's reports weren't ambiguous. Rapid7 and Microsoft wrote clearly, in several places explicitly, and the meaning changed somewhere between their page and the brief. Last week was a reading problem. This week the problem is in the retelling.

The misquotes come in four kinds:

| Kind | What happened | Example this week |
|---|---|---|
| **Invented detail** | a specific the source never gives, written as if it did | "Rapid7 reported ... LDAP ports (389, 636, 3268)". Rapid7's post gives no port numbers |
| **Borrowed verdict** | the pipeline's own judgment, placed in the source's section | "high-fidelity" appears in five vCenter and Zimbra contexts. None of those sources assesses fidelity. One of them, Wednesday's, attaches it to the exact two events Rapid7 says don't establish exploitation on their own |
| **Widened attribution** | activity attributed to more actors than the source names | six actors "abusing ARTEX to accelerate credential attacks". Microsoft names one |
| **Inversion** | the source's caution, restated as the opposite | Unit 42 calls an NGINX worker exit on its own weak evidence. Wednesday's NGINX context says Unit 42 identified repeated worker crashes as "a detectable post-exploitation signal" |

And the paraphrasing doesn't stop at the threat report. Act II is a detection that paraphrases *a log*: Entra writes "strong authentication required" and the query reads "failed". The edition then has to avoid over-reading the same log in the other direction. The bonus round is a detection that paraphrases a log line into existence. The lightning round is a set of caveats that paraphrase *their own query*, and get it wrong. The Common Thread turns all of this into a four-rule quote check the pipeline can run before any KQL gets written.

Same note as always: every replacement in this edition has been checked structurally against the documented schemas of the tables it uses, not run against live tenant data. Telemetry population varies by workspace, connector, licensing, and diagnostic setting. Treat each one as a hunting query until it passes the validation checks in your own environment. None of them is deployment-ready until it has run against representative telemetry.

**Where these queries run.** The acts use Log Analytics tables: `Syslog`, `SigninLogs`, `CommonSecurityLog`, and one `SecurityEvent` check. One lightning-round query uses Defender XDR's `DeviceRegistryEvents`. Everything runs in a Sentinel workspace with the Defender XDR connector, or in the Defender portal with that workspace onboarded.

<br/>

### The Week at a Glance

| Day | Detections | Context says something its source doesn't | Clusters |
|---|---|---|---|
| [Mon 23 Nov](https://devsecopsdadattack.com/2026-11-23-detection-engineering-brief-monday-november-23-2026/) | 5 | 5 | vCenter ×2, Zimbra ×2, SoftEther |
| [Tue 24 Nov](https://devsecopsdadattack.com/2026-11-24-detection-engineering-brief-tuesday-november-24-2026/) | 5 | 4 | vCenter ×2, Zimbra ×2, vishing |
| [Wed 25 Nov](https://devsecopsdadattack.com/2026-11-25-detection-engineering-brief-wednesday-november-25-2026/) | 3 | 2 | vCenter ×2, NGINX |
| [Thu 26 Nov](https://devsecopsdadattack.com/2026-11-26-detection-engineering-brief-thursday-november-26-2026/) | 1 | 1 | ARTEX spray |
| [Sun 29 Nov](https://devsecopsdadattack.com/2026-11-29-detection-engineering-brief-sunday-november-29-2026/) | 3 | 2 | vmdir LDAP, ARTEX spray, ARTEX web |
| **Total** | **17** | **14** | |

No detection briefs were published Friday or Saturday. The three faithful contexts are Wednesday D1 (vCenter, which correctly summarizes Rapid7's TCP 2012 mechanism), Tuesday D4 (vishing, which matches Unit 42's account of one cluster enrolling its own MFA device within minutes of authenticating, then automating exfiltration with Python scripts), and Sunday D3 (ARTEX web, whose error-burst signal is the same kind Microsoft's own hunting query uses, with looser thresholds). Being faithful to the source doesn't make a query correct. Wednesday D1 has a column that doesn't exist (see the lightning round). But each of those three at least starts from what the source said.

<br/>

---

<br/>

## 🥇 Act I: What Rapid7 Said, and What the Briefs Heard

![Act I — What Rapid7 Said](/assets/img/LostInParaphrase/ActI.png)

CVE-2026-123890 is an authentication bypass in vCenter's directory service, vmdir. [Rapid7's first post](https://www.rapid7.com/blog/post/etr-cve-2026-123890-critical-authentication-bypass-vmware-vcenter) reports that Mandiant confirmed in-the-wild exploitation by ARMORY CASTLE, a Chinese state-linked actor, with activity as early as September. CISA added it to KEV on November 20. That first post names no ports, no services, and no log artifacts. Rapid7's later [root-cause analysis](https://www.rapid7.com/blog/post/ra-rapid7-analysis-vmware-vcenter-srp-authentication-bypass-to-root-cve-2026-123890) supplied all three.

The pipeline produced six detections over three days. Here's what each one's context says the source said:

| Detection | The context says | The source says |
|---|---|---|
| Mon D1 | the bypass "produces successful HTTP responses to management endpoints from unauthenticated external sources" | no ports, protocols, HTTP endpoints, or log artifacts at all |
| Mon D2 | Administrator logons from unseen IPs "represent a high-fidelity post-exploitation signal" | no detection guidance at all |
| Tue D1 | admin logon from a new IP "is a high-fidelity post-exploit signal" | no detection guidance at all |
| Tue D2 | a management-port connection then an admin logon "is a high-fidelity exploitation indicator" | no detection guidance at all |
| Wed D1 | exploited "via the DCE/RPC interface exposed on TCP port 2012" | ✅ yes, that's the root-cause analysis |
| Wed D2 | a 2012 connection then an admin logon "is a high-fidelity compound signal" | a 2012 connection or an administrator SRP login **"on its own does not establish exploitation"** |

Monday and Tuesday wrote detection logic for a source that hadn't published any, and the context section credited the source with it. Wednesday's brief cites the root-cause analysis, which *does* publish detection guidance, and its context section attaches a verdict Rapid7 never gave. Strictly, that's not an inversion. Rapid7 says each event on its own doesn't establish exploitation, and it doesn't rule on the pair. But the pair is built from exactly the two events Rapid7 singled out as insufficient, and the context adds none of the features Rapid7 says to weigh for the bypass itself (query volume, interface, operation, authentication state, handle pattern). It's a borrowed verdict placed right next to a caution.

The guidance makes sense once you see the mechanism.

**The attack.** vmdir exposes a helper interface over DCE/RPC on TCP 2012 for SRP, a password-proof login protocol. The function that returns an SRP session key doesn't check whether the caller authenticated or owns the login in progress. Context handles are UUIDv1 values with predictable fields, so an anonymous connection can guess the handle of an administrator's login that's happening right now, read its session key, and finish that administrator's login without the password. Rapid7's lab needed a few thousand guesses in under a second.

That's why the login can't be the signal. The attacker doesn't create a suspicious login. They complete a real administrator's login, so the login is genuinely the administrator's.

**And then it keeps going, because a directory session isn't root.** With the administrator session, the attacker calls vmdir's database-copy interface and downloads `/storage/db/vmware-vmdir/data.mdb`. That file contains the STS signing key, so the attacker can forge an administrator SAML assertion, open an API session, create a local appliance account in the `superAdmin` group, enable SSH and the Bash shell, and `sudo` to root. Neither the SSO password nor the root password is ever needed.

Rapid7 lists the artifacts each of those steps left in its lab, file by file. It calls them administrative operations that can occur legitimately, and says their *sequence*, and whether they fit expected activity, is what gives them value as indicators:

| Log file on the appliance | What it recorded |
|---|---|
| `vmdird-syslog.log` | a remote database-copy grant for `data.mdb` |
| `endpoint-access.log` | the API requests, including `POST /rest/appliance/local-accounts/...` |
| `applmgmt.log` | account creation and deletion (INFO), SSH and Bash settings changes (DEBUG) |
| `audit.log` | `EXECVE` records for `useradd` and for `sudo -n /bin/bash -i` |
| `sshinfo.log` | the SSH login, a sudo entry running `/bin/bash -i`, and the account's deletion |

None of the six detections reads any of it.

There's a second problem underneath the misquote, and it's a repeat offender. Four of the six anchor on Windows `SecurityEvent` 4624/4648 for `AccountName =~ "Administrator"`. The vCenter Server Appliance runs Photon OS. It doesn't write a Windows Security log, and the account in the reporting is the SSO principal in vCenter's own directory, not a Windows account. [The Activity Log Is Not the Activity](https://devsecopsdadattack.com/2026-10-05-KQL-Detection-of-the-Week-The-Activity-Log-Is-Not-The-Activity/) made that argument in October: start by asking whether the table can record the event at all. Every one of the four briefs answers that question correctly in its own caveats, and then joins on the table anyway. Two specifics are worth knowing even outside vCenter:

- **Tuesday D1's `SecurityEvent` branch has no host filter.** It alerts whenever any Windows account named Administrator logs on to *any* Windows machine from an IP it hasn't used in thirty days.
- **Monday D2 scopes with `WorkstationName has_any (vCenterHosts)`.** In a 4624, `WorkstationName` is the *client* the logon came from. The target is `Computer`. Once the placeholders are filled in, the query finds logons *from* vCenter, the opposite direction.

> **Ledger note.** In August, [A Heap of Trouble](https://devsecopsdadattack.com/2026-08-03-KQL-Detection-of-the-Week_-A-Heap-of-Trouble-Detecting-Spring-Boot-Heapdump-Theft-When-the-Exfiltration-Is-a-GET-Request_/) listed an earlier vCenter directory-service bypass, CVE-2026-59309, in passing among that week's briefs, and never came back to it. Same component, different bug: Rapid7 says CVE-2026-123890 is distinct, and that systems already patched for 59309 still need the new update. A one-line mention in August was a component worth building telemetry for, and this is the week that shows it.

<br/>

### Read the log files Rapid7 read

Rapid7's own recommendation is the sequence, so the detection is the sequence. The anchor is the database-copy grant. Rapid7 notes that legitimate directory replication can use the same interface, so a grant has an innocent explanation, and it's one that should have a change record behind it. Without an expected administrative explanation, a remote grant for `data.mdb` is a potential exposure of the STS signing key. The steps after it (a new local account, SSH and the shell turned on, an interactive root shell) are each things an admin might do on an ordinary day. After a grant, together, they're the chain Rapid7 recorded.

All of it is written to the appliance's own logs. vCenter can forward those to a syslog collector, and from there they reach `Syslog`. That's the table.

### The KQL

```kql
let lookback       = 7d;
let SequenceWindow = 24h;
// ============================================================
// STAGE 1: THE APPLIANCE'S OWN RECORD.
// Each signal is a step Rapid7 recorded in its CVE-2026-123890
// lab, read from the log file that recorded it. None of them is a
// Windows event, and none of them is "a login".
// ============================================================
let VcsaSignals =
    Syslog
    | where TimeGenerated >= ago(lookback)
    // Cheap term prefilter before the per-row case().
    | where SyslogMessage has_any ("data.mdb", "local-accounts", "appliance", "superAdmin", "bash")
    | extend Signal = case(
          // vmdird-syslog.log: a remote database-copy GRANT for data.mdb,
          // which holds the STS signing key. A grant, not a confirmed transfer.
          SyslogMessage has "Remote DB transfer" and SyslogMessage has "data.mdb"
            and SyslogMessage has "granted",                                         "DirectoryDBTransferGranted",
          // endpoint-access.log: a write REQUEST against local accounts
          // (create, change, or delete; the lab deleted its account afterward).
          SyslogMessage matches regex
            @"(?i)\b(POST|PUT|PATCH|DELETE)\s+/(rest|api)/appliance/local-accounts", "LocalAccountWriteRequested",
          // endpoint-access.log: a write to the SSH or shell settings. The
          // method says "write". It doesn't say "enable", or that it worked.
          SyslogMessage matches regex
            @"(?i)\b(POST|PUT|PATCH)\s+/(rest|api)/appliance/access/(ssh|shell)",   "SSHOrShellSettingsWrite",
          // audit.log (EXECVE): an account placed in superAdmin.
          SyslogMessage has "superAdmin"
            and SyslogMessage has_any ("useradd", "usermod", "add-user", "add-user-to-group"),
                                                                                     "SuperAdminUserAddCommand",
          // sshinfo.log writes "COMMAND=/bin/bash -i". audit.log's EXECVE
          // record quotes each argument separately: a2="/bin/bash" a3="-i".
          SyslogMessage has "sudo"
            and SyslogMessage matches regex @"/bin/(ba)?sh(""\s+a\d+="")?\s*-i\b",    "InteractiveShellCommandObserved",
                                                                                     "")
    | where isnotempty(Signal)
    // coalesce() skips nulls AND empty strings, so an empty HostName falls through.
    | extend Device = coalesce(HostName, HostIP)
    | project TimeGenerated, Device, Signal, SyslogMessage;
let Grants =
    VcsaSignals
    | where Signal == "DirectoryDBTransferGranted"
    | project Device, GrantTime = TimeGenerated, GrantLine = SyslogMessage;
let FollowOns =
    VcsaSignals
    | where Signal != "DirectoryDBTransferGranted"
    | project Device, FollowTime = TimeGenerated, FollowSignal = Signal, FollowLine = SyslogMessage;
// ============================================================
// STAGE 2: WHAT CAME AFTER EACH GRANT.
// Order is checked per event, not per device: a follow-on only
// counts if it happened after THIS grant and inside the window.
// A grant with nothing after it is still kept (leftouter).
// ============================================================
let GrantSequences =
    Grants
    | join kind=leftouter FollowOns on Device
    | extend InSequence = isnotnull(FollowTime)
                          and FollowTime between (GrantTime .. (GrantTime + SequenceWindow))
    | summarize
        FollowOnSignals = make_set_if(FollowSignal, InSequence),
        FirstFollowOn   = minif(FollowTime, InSequence),
        FollowOnLines   = make_set_if(FollowLine, InSequence, 10)
      by Device, GrantTime, GrantLine
    | extend Verdict = case(
          set_has_element(FollowOnSignals, "InteractiveShellCommandObserved")
            or set_has_element(FollowOnSignals, "SuperAdminUserAddCommand"), "DBTransferGrantThenRootPathCommands",
          set_has_element(FollowOnSignals, "LocalAccountWriteRequested")
            or set_has_element(FollowOnSignals, "SSHOrShellSettingsWrite"),    "DBTransferGrantThenAccessSettingsWrite",
                                                                         "DBTransferGrantAlone")
    | project Device, Verdict, FirstSeen = GrantTime, FirstFollowOn, FollowOnSignals,
              Evidence = array_concat(pack_array(GrantLine), FollowOnLines);
// ============================================================
// STAGE 3: THE CHAIN WITHOUT ITS FIRST LINK.
// If vmdird's log isn't forwarded, the grant is invisible. Two or
// more DIFFERENT follow-on steps on one appliance, in one window,
// with no grant anywhere near them, still deserve a look.
// ============================================================
let OrphanChains =
    FollowOns
    | summarize
        FollowOnSignals = make_set(FollowSignal),
        FirstFollowOn   = min(FollowTime),
        LastFollowOn    = max(FollowTime),
        Evidence        = make_set(FollowLine, 10)
      by Device, Window = bin(FollowTime, SequenceWindow)
    | where array_length(FollowOnSignals) >= 2
    | join kind=leftouter (Grants | project Device, GrantTime) on Device
    | summarize
        GrantsNearby   = countif(GrantTime between ((FirstFollowOn - SequenceWindow) .. LastFollowOn)),
        FollowOnSignals = take_any(FollowOnSignals),
        Evidence        = take_any(Evidence)
      by Device, Window, FirstFollowOn
    | where GrantsNearby == 0
    | project Device, Verdict = "AccessSettingsWritesNoGrantObserved", FirstSeen = FirstFollowOn,
              FirstFollowOn, FollowOnSignals, Evidence;
// ============================================================
// THE VERDICT.
// ============================================================
union GrantSequences, OrphanChains
| extend Severity = case(
      Verdict == "DBTransferGrantThenRootPathCommands",                  1,
      Verdict == "DBTransferGrantThenAccessSettingsWrite",     1,
      Verdict == "AccessSettingsWritesNoGrantObserved", 2,
                                                          3)
| project Severity, Verdict, Device, FirstSeen, FirstFollowOn, FollowOnSignals, Evidence
| order by Severity asc, FirstSeen desc
```

<br/>

### The lines that do the work

![Act I — The Grant and What Followed](/assets/img/LostInParaphrase/ActI-Export.png)

`DirectoryDBTransferGranted` is the anchor, and outside of replication work it's the rarest signal in the query. How rare depends on how often your directory replicates, which is why check two below matters. That isn't a design choice of mine. It's Rapid7's guidance, read as written: the sequence matters, and the connection and the login don't on their own. The briefs, working from contexts that said otherwise, anchored on the connection and the login and tried to filter normal traffic out with baselines and allowlists. Even `DBTransferGrantAlone` at severity 3 deserves a phone call to whoever owns vCenter: either expected administrative activity was under way, or someone may have obtained access to the database that holds the signing key.

**The names claim only what the line shows.** A grant isn't a completed transfer. A write to the SSH settings could be turning SSH *off*, and the request may have failed. A sudo command line isn't proof the shell ran. So the signals are named for the log line (`...Granted`, `...WriteRequested`, `...SettingsWrite`, `...CommandObserved`), and the verdicts are named for the sequence of lines, not for the outcome. The sequence is what Rapid7 says carries the weight.

**The order check is per event, not per device.** An earlier version of this query took the first timestamp of each signal per appliance and compared them. That breaks on the case that matters: an admin who created a legitimate local account on Monday makes Thursday's post-grant account creation look like it came *before* the grant. Joining each grant to each follow-on, and keeping only follow-ons between that grant and `SequenceWindow` after it, is what lets the verdict say "then". Last week's peer review renamed a verdict from `...Then...` to `...Observed` because the query never checked order. This one does, so it gets to keep the word.

**`OrphanChains` exists because the anchor depends on one log file.** If your vCenter forwards `endpoint-access.log` and `audit.log` but not `vmdird-syslog.log`, the first branch sees nothing, ever. Two different follow-on steps in one window with no grant nearby is weaker evidence, so it sits at severity 2, but it's the chain with its first link hidden, not nothing. The `GrantsNearby` check stops the same activity from being reported twice when the grant *is* visible.

**`Device` is the appliance as Syslog names it.** There's no device ID to join on here, and nothing to join to. Every signal comes from one host's own logs, so the per-host grouping is a match on the same field from the same source, not a guess across tables.

<br/>

### Validate before you deploy

```kql
// 1. Where does your vCenter appear, and where doesn't it?
//    Hosts writing vCenter service logs to Syslog, and whether any
//    of them ever wrote a Windows security event.
let VcsaHosts =
    Syslog
    | where TimeGenerated >= ago(7d)
    | where ProcessName has_any ("vmdird", "vpxd", "applmgmt", "vmafdd")
         or SyslogMessage has_any ("vmdird", "vpxd")
    | extend Host = tolower(tostring(split(coalesce(HostName, HostIP), ".")[0]))
    | summarize SyslogEvents = count() by Host;
let WinHosts =
    SecurityEvent
    | where TimeGenerated >= ago(7d)
    | extend Host = tolower(tostring(split(Computer, ".")[0]))
    | summarize SecurityEvents = count() by Host;
VcsaHosts
| join kind=leftouter WinHosts on Host
| project Host, SyslogEvents, SecurityEvents = coalesce(SecurityEvents, tolong(0))
```

```kql
// 2. Which of the appliance's logs actually arrive?
//    The signals are rare by design, so count the LOG FILES, not the signals.
Syslog
| where TimeGenerated >= ago(7d)
| extend Device = coalesce(HostName, HostIP)
| summarize
    VmdirLines        = countif(ProcessName has "vmdir" or SyslogMessage has "vmdir"),
    ApplianceApiLines = countif(SyslogMessage has_any ("/rest/appliance", "/api/appliance")),
    AuditdLines       = countif(SyslogMessage has "msg=audit"),
    SudoLines         = countif(ProcessName =~ "sudo" or SyslogMessage has "COMMAND="),
    TotalLines        = count()
  by Device
| where VmdirLines > 0 or ApplianceApiLines > 0
```

Check one is this act in one query. Expect `SecurityEvents` to be zero for every vCenter that shows up, which is why four of the six briefs' detections can't fire on one. If no hosts show up at all, no vCenter service logs were observed in this workspace. That usually means forwarding isn't configured, but confirm it with a known event before concluding that. Start in vCenter's appliance management settings, not in KQL.

Check two decides which branch of the main query can work. The signals themselves are rare, so a zero in a signal column tells you nothing. The log columns count patterns that a forwarded file produces all day, so a zero over seven days is strong evidence that the file isn't arriving. It's still evidence, not proof: message formats differ by build. Confirm it with a controlled event, like toggling a harmless appliance setting in a lab and watching for the line. If it's confirmed missing, `VmdirLines` at zero means `DBTransferGrantAlone` and both `DBTransferGrantThen...` verdicts can never appear, and `OrphanChains` is your only coverage. Collection differs by vCenter version and by how the appliance's syslog forwarding is configured, so this is the check to run first, not last.

<br/>

### Keeping it honest

- **The log lines come from one lab.** Rapid7 recorded them on vCenter 8.0.2 running Photon OS 4.0. Message wording can differ across builds, and the `case()` matches terms and short phrases from Rapid7's published lines. The `EXECVE` format matters most: auditd quotes each argument separately, and it hex-encodes any argument that contains a space, so the sudo regex covers the quoted form, not the hex one. If you can, re-run the public Metasploit module against a lab appliance and compare its output with the regexes before you trust a zero.
- **Legitimate replication uses the same interface.** Rapid7 says so directly. Check the change calendar for replication or node work before you escalate a `DBTransferGrantAlone`, but do check it. That's the point of anchoring here.
- **`OrphanChains` uses fixed time buckets.** A chain that straddles a `bin()` boundary gets split, and each half may have only one signal. If you're running this retrospectively after an incident, widen `SequenceWindow` or replace the bucket with a per-event self-join like Stage 2.
- **This is post-exploitation, by design.** It won't see the bypass. It sees what the bypass is *for*. Rapid7 describes a network signature for the bypass itself: repeated calls, unauthenticated at the RPC layer, to operation 1 of the SRP verifier helper interface, with context UUIDs that differ mainly in their timestamp fields, landing between a pending login's bind and its SRP proof. That needs DCE/RPC parsing from a network sensor, not a firewall log, so check whether your NDR has a rule for it.
- **Patch anyway.** Broadcom's fix is 8.0 U3m (and the equivalents on other branches), and Quick Patch can't apply it. If the query ever returns a `DBTransferGrantThen...` row that triage can't explain, respond as if the STS signing key is gone. That's an incident-response assumption, not something the row proves, but it's the safe one: rotating the key, and every credential the appliance holds, is part of recovery, not an optional extra.

<br/>

---

<br/>

## 🥈 Act II: What Entra Means by "Failed"

![Act II — What Entra Means by Failed](/assets/img/LostInParaphrase/ActII.png)

Microsoft's [November 25 ARTEX post](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) produced three detections on Thursday and Sunday. Two of them are password spray detections:

- **Thursday D1** counts failed logons per source IP in 10-minute bins across `SigninLogs`, `SecurityEvent` 4625, and `DeviceLogonEvents`, and alerts at 20 failures across 5 or more accounts.
- **Sunday D2** does the same in `SigninLogs` with 1-hour bins, then looks for any successful sign-in (`ResultType == 0`) from the same IP within two hours of the last failure.

Start with the paraphrase of the report. Thursday's context says Storm-0940, Onyx Sleet, and Salt Typhoon were "reported abusing" ARTEX "to accelerate credential attacks." Sunday's widens that to six actors, credential attacks "against identity platforms," and "successful authentication events across multiple accounts." Microsoft's post says Storm-0940 used ARTEX to accelerate password spraying against Microsoft 365, and that other actors, unnamed, have used it to spray identity providers. It lists the other five as having integrated ARTEX into their tooling, without attributing credential attacks to them. It doesn't describe the success pattern at all. Turning "unnamed others" into Onyx Sleet and Salt Typhoon is widened attribution. It doesn't change a query, but it does change a triage call: an analyst who reads "Salt Typhoon" in the alert's context escalates differently than one who reads "Storm-0940".

What the post does give is the scale. In one Storm-0940 campaign, Microsoft recorded "more than 151,000 failed sign-ins, peaking at 2,900 failures per minute." It also says operators rotate source IPs, user agents, and VPN, proxy, and Tor infrastructure when blocked.

> **Ledger note.** Per-IP thresholds against a rotating source are a problem this series has already covered. In June, [The Attack That Stayed Under the Threshold](https://devsecopsdadattack.com/2026-06-19-KQL-of-the-Week_-The-Attack-That-Stayed-Under-the-Threshold/) watched a coordinated SSH campaign spread across a hundred IPs and argued for changing what you count, distinct sources per target instead of failures per source. It also said that the spray is only the cost of doing business, and the goal is the moment one guess lands. Both detections this week count per IP, so it's a repeat offender, and the fix below borrows June's per-target count rather than re-arguing it. What June didn't have to deal with is what follows. On Linux SSH, a guess that lands looks like a success. In Entra ID, with MFA enforced, it usually doesn't.

**The log says something the query doesn't hear.** Both queries define "failed" as `ResultType != 0`. That's a paraphrase of the sign-in log, and a lossy one. Entra writes a specific code for each outcome, and several of the non-zero codes are written only after the sign-in got **past primary authentication**:

| ResultType | What Entra says | What it can mean in a spray |
|---|---|---|
| 50126 | invalid username or password | a miss |
| 50034 | the user doesn't exist | a miss (and a wasted guess) |
| 50074, 50076 | strong authentication required | primary authentication completed, then MFA was required |
| 50072, 50079 | user must enroll for second-factor authentication | primary authentication completed, and the attacker may get a chance to register their own device if enrollment controls allow it |
| 500121 | strong authentication failed or wasn't completed | primary authentication completed, and the MFA step didn't finish |
| 53003 | blocked by Conditional Access | primary authentication completed. Microsoft documents that Conditional Access is enforced after first-factor authentication |
| 50140 | "keep me signed in" interrupt | nothing. It's a prompt |

"Primary authentication completed" isn't the same as "the password was correct." Primary authentication can be satisfied by federation, a passwordless method, or a claim carried over from an earlier session. In a spray, though, the attacker is presenting passwords, and the sign-in log records which method satisfied each step. So the codes tell you where to look, and `AuthenticationDetails` tells you what you found.

In a tenant with MFA enforced, a guess that lands against an MFA-protected user doesn't *have* to produce `ResultType 0`. It produces a 0 only if the attacker also gets through MFA, for example when a user approves a prompt. Otherwise it produces one of these codes, and the attacker stops there or starts pushing prompts. Thursday D1 counts that row as one more failure toward its threshold. Sunday D2 waits for a 0 that may never come. **When the guess was right, the row it produces is filed under failures in both of them.**

Collapsing those codes into "failed" also inflates the count. Because `!= 0` includes the interrupts, Thursday's threshold (20 "failures" across 5 accounts in 10 minutes, from one IP) is met by a corporate NAT on a normal morning, one "stay signed in?" prompt and MFA challenge at a time. And Sunday D2 joins the success to the failures on `IPAddress` without checking that the user who succeeded was one of the users targeted, so behind a NAT, one user's typos and another user's normal sign-in become an "attack followed by success."

> **Ledger note.** Last week's Act I said the ARTEX story was short: an agentic framework that finds leaked OAuth secrets on GitHub and uses them. That was accurate to the November 5 and 6 posts it was built on. The November 25 post describes ARTEX as primarily a web application penetration testing tool whose agents also spray passwords, guess weak passwords, and abuse account recovery. Last week described one use of the framework as if it were the framework, which is a small instance of this week's problem. A detection tagged "ARTEX" should say which technique it watches, because the tool name covers several.

<br/>

### Read the code Entra wrote

The fix is to stop paraphrasing the log, and that applies to my own reading as much as the briefs'. Entra's result codes say that a sign-in was interrupted *after* the primary-authentication stage. They don't say what satisfied that stage. Usually it's a password, but it can be federation, a passwordless method, or a claim carried over from an earlier session. The sign-in log records which one in `AuthenticationDetails`, a step-by-step list of methods and whether each succeeded. So the query classifies each row by its result code, then reads `AuthenticationDetails` before it says anything about a password.

Use June's per-target count to find the sprayed accounts, and record *when* each account became a spray target, not just that it did. Then look for those accounts getting past primary authentication from somewhere they don't normally sign in from, after that moment. The hit is joined on the **account**, not the IP, because Microsoft says the infrastructure rotates.

### The KQL

```kql
let DetectionStart  = ago(1d);
let BaselineStart   = ago(15d);
let HitWindow       = 12h;  // how long after the last miss a hit still counts
let MinSprayBreadth = 5;    // a source must miss against this many accounts to count as a sprayer
let MinMissSources  = 3;    // OR an account must be missed from this many sources
// ResultType is a string in SigninLogs. Compare it to strings.
// The guess was WRONG, or the account doesn't exist.
let PasswordMiss = dynamic(["50126", "50034"]);
// The sign-in got PAST primary authentication and was then stopped or
// interrupted: MFA required, MFA registration required, MFA not
// completed, Conditional Access (enforced after first-factor
// authentication), an external challenge, an expired password.
// What satisfied the primary step is in AuthenticationDetails, read below.
let PostPrimaryAuthInterrupt = dynamic(["50074", "50076", "50072", "50079", "500121", "53003", "50158", "50055"]);
let Recent =
    SigninLogs
    | where TimeGenerated >= DetectionStart
    | where isnotempty(UserPrincipalName) and isnotempty(IPAddress)
    | extend UPN = tolower(UserPrincipalName)
    | extend Outcome = case(
          ResultType == "0",                        "Success",
          ResultType in (PostPrimaryAuthInterrupt), "PostPrimaryAuthInterrupt",
          ResultType in (PasswordMiss),             "PasswordMiss",
                                                    "Other")
    // "Other" includes 50140 and the rest of the interrupts that
    // inflate a != 0 count without saying anything about the account.
    | where Outcome != "Other"
    | project TimeGenerated, UPN, IPAddress, ResultType, Outcome, AppDisplayName,
              UserAgent, AuthenticationDetails;
// ============================================================
// STAGE 1: WHO WAS SPRAYED, AND FROM WHEN.
// ============================================================
let SpraySources =
    Recent
    | where Outcome == "PasswordMiss"
    | summarize SprayBreadth = dcount(UPN) by IPAddress
    | where SprayBreadth >= MinSprayBreadth;
let MissesByOrigin =
    Recent
    | where Outcome == "PasswordMiss"
    | lookup kind=leftouter SpraySources on IPAddress
    | summarize
        FirstMissFromIP = min(TimeGenerated),
        LastMissFromIP  = max(TimeGenerated),
        MissCount       = count(),
        SprayerMisses   = countif(isnotnull(SprayBreadth))
      by UPN, IPAddress;
let Targeted =
    MissesByOrigin
    | summarize
        FirstMiss          = min(FirstMissFromIP),
        LastMiss           = max(LastMissFromIP),
        Misses             = sum(MissCount),
        MissSources        = count(),
        MissesFromSprayers = sum(SprayerMisses),
        // Path 1: the first miss that came FROM a spray source. The
        // user's own typo earlier in the day doesn't start the clock.
        SprayEvidenceAt    = minif(FirstMissFromIP, SprayerMisses > 0),
        SourceArrivals     = make_list(FirstMissFromIP),
        SampleMissIPs      = make_set(IPAddress, 10)
      by UPN
    // Path 2: the moment the Nth distinct source first missed. Before
    // that moment, there was no rotation to see.
    | extend RotationEvidenceAt = iff(MissSources >= MinMissSources,
          todatetime(array_sort_asc(SourceArrivals)[MinMissSources - 1]), datetime(null))
    | extend EvidenceAt = case(
          isnull(SprayEvidenceAt),              RotationEvidenceAt,
          isnull(RotationEvidenceAt),           SprayEvidenceAt,
          SprayEvidenceAt < RotationEvidenceAt, SprayEvidenceAt,
                                                RotationEvidenceAt)
    | where isnotnull(EvidenceAt)
    | project-away SourceArrivals;
// Where each account normally signs in successfully from.
let KnownOrigins =
    SigninLogs
    | where TimeGenerated between (BaselineStart .. DetectionStart)
    | where ResultType == "0"
    | extend UPN = tolower(UserPrincipalName)
    | distinct UPN, IPAddress;
// ============================================================
// STAGE 2: PAST PRIMARY AUTHENTICATION, AFTER THE SPRAY STARTED.
// Joined on the ACCOUNT, not the IP. An agent that rotates after
// being blocked will land its hit from somewhere new.
// ============================================================
let Hits =
    Recent
    | where Outcome in ("Success", "PostPrimaryAuthInterrupt")
    | join kind=inner (Targeted | project UPN, EvidenceAt, LastMiss) on UPN
    | where TimeGenerated between (EvidenceAt .. (LastMiss + HitWindow))
    | join kind=leftanti KnownOrigins on UPN, IPAddress
    // What satisfied primary authentication? Only a successful Password
    // step lets the verdict say anything about the password.
    | extend AuthSteps = todynamic(AuthenticationDetails)
    | mv-apply Step = AuthSteps on (
          summarize PasswordSteps = countif(tostring(Step.authenticationMethod) =~ "Password"
                                            and tobool(Step.succeeded))
      )
    | lookup kind=leftouter SpraySources on IPAddress
    | summarize
        FirstHit             = min(TimeGenerated),
        Successes            = countif(Outcome == "Success"),
        PasswordVerifiedHits = countif(Outcome == "PostPrimaryAuthInterrupt" and PasswordSteps > 0),
        MfaNotCompleted      = countif(ResultType == "500121"),
        Interrupts           = countif(Outcome == "PostPrimaryAuthInterrupt"),
        HitCodes             = make_set(ResultType, 10),
        HitIPs               = make_set(IPAddress, 10),
        HitsFromSprayers     = countif(isnotnull(SprayBreadth)),
        Apps                 = make_set(AppDisplayName, 10),
        // Context, not a filter: ARTEX's default user agents, which
        // Microsoft notes are often changed to evade simple rules.
        DefaultArtexUA       = countif(UserAgent has_any ("artex-enrich", "norma"))
      by UPN;
// ============================================================
// THE VERDICT.
// Each name says what the rows show, and no more.
// ============================================================
Hits
| lookup kind=inner Targeted on UPN
| extend MinutesFromEvidence = datetime_diff('minute', FirstHit, EvidenceAt)
| extend Verdict = case(
      Successes > 0,            "SprayedThenSignedInFromNewOrigin",
      PasswordVerifiedHits > 0, "SprayedThenPasswordVerifiedThenInterrupted",
      MfaNotCompleted > 0,      "SprayedThenMFANotCompleted",
                                "SprayedThenAuthControlInterrupted")
| extend Severity = case(
      Verdict == "SprayedThenSignedInFromNewOrigin",           1,
      Verdict == "SprayedThenPasswordVerifiedThenInterrupted", 1,
      Verdict == "SprayedThenMFANotCompleted",                 2,
                                                               3)
| project
    Severity, Verdict, UPN, EvidenceAt, FirstHit, MinutesFromEvidence,
    HitCodes, HitIPs, HitsFromSprayers, Misses, MissSources, MissesFromSprayers,
    SampleMissIPs, Successes, PasswordVerifiedHits, MfaNotCompleted, Interrupts, Apps, DefaultArtexUA
| order by Severity asc, FirstHit desc
```

<br/>

### The lines that do the work

![Act II — Reading the Result Code](/assets/img/LostInParaphrase/ActII-Codes.png)

`PostPrimaryAuthInterrupt` is the fix, and its name is deliberately narrower than the claim it replaces. Those eight codes moved out of the "failure" bucket because each one is written after the primary-authentication stage. That's true for 53003 by documentation, because Conditional Access is enforced after first-factor authentication completes, and for the MFA codes by what they require. What the codes *don't* say is which method satisfied that stage, so the bucket name doesn't claim a password.

**`PasswordSteps` is where the password claim is earned.** `AuthenticationDetails` lists each authentication step with its method and whether it succeeded. A `PostPrimaryAuthInterrupt` row with a successful `Password` step is the row both briefs filed under failures: a sprayed account whose password just worked, stopped only by whatever came next. That's `SprayedThenPasswordVerifiedThenInterrupted`, at severity 1 alongside an outright success, because the response is the same: reset the password and revoke sessions. A row *without* a verified password step stays at `SprayedThenAuthControlInterrupted`, severity 3. It still crossed primary authentication from a new origin during a spray, which is worth a look, but the query doesn't claim more than the log does.

**`EvidenceAt` narrows a timing gap.** An earlier version required the hit only to come after the account's *first* miss. So a user who mistyped at 08:00 and signed in legitimately from a new phone at 08:05 would be reclassified as a spray victim if a spray reached their account at 16:00. Now the clock starts at the first miss *from a spray source*, or at the moment the Nth distinct source missed, whichever came first. A hit must land between that moment and `HitWindow` after the last miss. The user's own typo doesn't start the clock. The two paths measure different things, though. The rotation path marks when there was *enough evidence* to call it a spray. The spray-source path marks, in hindsight, when activity from a source that later qualified *began*. That's the right lower bound for a hunt, and the caveats below explain why it's a weaker one for a scheduled rule.

**The join on `UPN` is the rotation fix.** The hit doesn't have to come from the IP that missed. It has to come after `EvidenceAt`, from an IP the account hasn't successfully signed in from in the previous two weeks. `HitsFromSprayers` tells you whether it came from a spray source anyway, which is useful for triage, but the query doesn't require it.

**`MissSources >= MinMissSources` is June's fix, applied to Entra.** A sprayer that switches IPs every few guesses never reaches five accounts from one source, so `SpraySources` stays empty. Counting distinct sources per *account* is the per-target count from June's SSH edition. The same account being missed from three different places in a day is what rotation looks like from the account's side, and `RotationEvidenceAt` marks when that picture first became visible.

**`DefaultArtexUA` is a column, not a `where`.** [The Field That Wasn't There](https://devsecopsdadattack.com/2026-08-24-KQL-Detection-of-the-Week-The-Field-That-Wasnt-There/) called this filter-to-enrichment: when a field is cheap for the attacker to change, filtering on it makes the detection fail silently the day they change it. As a column, it still points the analyst at the careless ones.

<br/>

### Validate before you deploy

```kql
// 1. What's actually inside your "failures"?
SigninLogs
| where TimeGenerated >= ago(7d)
| where ResultType != "0"
| summarize SignIns = count(), Users = dcount(UserPrincipalName) by ResultType, ResultDescription
| order by SignIns desc
| take 15
```

```kql
// 2. What satisfied primary authentication on your MFA interrupts?
//    This is the check that decides how often the password claim is earned.
SigninLogs
| where TimeGenerated >= ago(1d)
| where ResultType in ("50074", "50076", "500121", "53003")
| mv-expand Step = todynamic(AuthenticationDetails)
| summarize Steps = count() by Method = tostring(Step.authenticationMethod),
                               Succeeded = tostring(Step.succeeded)
| order by Steps desc
```

```kql
// 3. Could Thursday's per-IP threshold see a sprayer that rotates?
//    Same bucket size as the brief: 20 misses per IP per 10 minutes.
SigninLogs
| where TimeGenerated >= ago(7d)
| where ResultType in ("50126", "50034")
| summarize Misses = count() by IPAddress, bin(TimeGenerated, 10m)
| summarize PeakBucket = max(Misses), SourceMisses = sum(Misses) by IPAddress
| summarize
    Sources                = count(),
    SourcesNeverAtThreshold = countif(PeakBucket < 20),
    MissesNeverAtThreshold  = sumif(SourceMisses, PeakBucket < 20),
    TotalMisses             = sum(SourceMisses)
```

Check one is this act on your own data. In most tenants, the top of the list isn't 50126. It's the interrupts and MFA challenges: 50140, 50074, 50076. That's the volume both briefs' thresholds were sitting on. Check two tells you how much weight `PasswordVerifiedHits` can carry in your tenant. If most of your MFA interrupts follow a successful `Password` step, the verdict will usually earn its name. If your users are mostly passwordless or federated, the severity-3 verdict will be the common one, and that's correct. Check three uses Thursday's own bucket size, so it measures what Thursday's rule could actually see. If `MissesNeverAtThreshold` is a large share of `TotalMisses`, a rotating sprayer would live there.

<br/>

### Keeping it honest

- **Non-interactive sign-ins are a separate table.** Some protocols and clients log to `AADNonInteractiveUserSignInLogs`. If check one shows legacy or token-based activity there, union it into `Recent` and `KnownOrigins` with the same projection.
- **`AuthenticationDetails` field names are what I expect, not what I've seen in your tenant.** The query reads `authenticationMethod` and `succeeded` from each step. Check two is what confirms the names and values. If the method shows up as something other than `Password` (a federated flow, for example), adjust the comparison rather than trusting a zero in `PasswordVerifiedHits`.
- **50055 is a judgment call.** "Password expired" says the password was evaluated, and Microsoft's description stops there. It's in the interrupt list so it reaches `AuthenticationDetails`. If your tenant has a lot of expiring passwords, give it its own verdict rather than dropping it.
- **New-origin is relative to two weeks of successes.** Travel, a new phone carrier, or a new VPN egress will look new. A row also needs the account to have been sprayed *before* the hit, which legitimate travel rarely coincides with.
- **`SpraySources` is still a whole-day judgment about the IP.** A source that missed against this account at 08:00 and against four others at 16:00 counts as a spray source from 08:00. That's deliberate, because the 08:00 miss came from the sprayer. But it does mean an early hit can be confirmed only at the end of the day, which is fine for a hunt and worth knowing for a scheduled rule.
- **Account recovery is a separate path.** Microsoft lists abuse of account-recovery flows among ARTEX's credential techniques. A sprayed account followed by a self-service password reset from a new origin belongs in `AuditLogs`, not here. It's worth its own hunt.

<br/>

---

<br/>

## 🎖 Honorable Mention: Three Port Numbers Rapid7 Never Published

![Honorable Mention — Three Port Numbers](/assets/img/LostInParaphrase/HonorableMention.png)

CVE-2026-123903 arrived on Sunday: a second authentication bypass in the same directory service, this time reachable over LDAP. [Rapid7's post](https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter) says a public proof of concept exists and that Rapid7 validated it. There were no public reports of in-the-wild exploitation, and the post describes no log artifacts. Sunday D1's context paraphrases it like this:

> Rapid7 reported that ... The vulnerability enables authentication bypass via network-reachable LDAP ports (389, 636, 3268)

Rapid7's post, as published, says LDAP and gives no port numbers. That's an invented detail, and one of the three is wrong in a way that matters. On the appliance, vmdir serves LDAP on 389 and 636. **3268 is the Active Directory Global Catalog.** vCenter *connects to* 3268 on your domain controllers when AD is an identity source. It doesn't listen on it. Because the number arrived with Rapid7's name attached, it went straight into the query:

```kql
let vmdir_ports = dynamic([389, 636, 3268]);
```

With no `DeviceName` scope (the brief's own tuning note suggests adding one "to prevent domain controller LDAP traffic from generating false positives"), the `DeviceNetworkEvents` branch watches every DC you own, on every LDAP port, for new clients. On a DC, a new LDAP client is any workstation that hasn't talked to it in the past week. A port number that's wrong but attributed to a respected source is harder to catch in review than one that's obviously made up. That's what makes this kind of misquote expensive.

Fix the ports and there's still no detection to write, because the source published nothing to detect. The series has turned an honorable mention into an exposure hunt twice before, in [A Heap of Trouble](https://devsecopsdadattack.com/2026-08-03-KQL-Detection-of-the-Week_-A-Heap-of-Trouble-Detecting-Spring-Boot-Heapdump-Theft-When-the-Exfiltration-Is-a-GET-Request_/) and [Sins of the Grandfather](https://devsecopsdadattack.com/2026-08-12-KQL-Detection-of-the-Week-Sins-of-the-Grandfather/). The reason this time is narrower: the source gives you nothing else to work from. And one thing is different. This time the exposure query has to start from the ports the *appliance documentation* lists, not the ones the brief attributed to Rapid7. The question is what traffic toward vmdir you can see from places that shouldn't be sending it, and it covers 2012 from Act I as well:

```kql
// Your vCenter appliances. Better: _GetWatchlist('vCenterAppliances') | project SearchKey
let VcsaIPs = dynamic(["10.20.30.11", "10.20.30.12"]);
// Networks that are SUPPOSED to reach the directory service: management
// jump hosts, backup, and the vCenters themselves (linked mode uses these ports).
let AllowedSourceRanges = dynamic(["10.20.30.0/24", "10.99.0.0/24"]);
// vmdir on the appliance: LDAP 389, LDAPS 636, DCE/RPC 2012 (Act I's port).
let VmdirPorts = dynamic([389, 636, 2012]);
CommonSecurityLog
| where TimeGenerated >= ago(7d)
| where DestinationIP in (VcsaIPs) and DestinationPort in (VmdirPorts)
| where isnotempty(SourceIP)
// Vendor action strings vary: deny, denied, Drop, blocked, reset-both.
// Match substrings. An exact !in~ list misses "denied".
| where not(DeviceAction matches regex @"(?i)den(y|ied)|drop|block|reject|reset")
// ipv4_is_in_any_range() returns null for an IPv6 source, and not(null)
// is null, which would silently DROP the row. Default to "not allowed".
| where not(coalesce(ipv4_is_in_any_range(SourceIP, AllowedSourceRanges), false))
| summarize
    Connections = count(),
    Ports       = make_set(DestinationPort),
    FirstSeen   = min(TimeGenerated),
    LastSeen    = max(TimeGenerated),
    Reporters   = make_set(strcat(DeviceVendor, " ", DeviceProduct), 3)
  by SourceIP, DestinationIP
| extend SourceType = case(
      isnull(ipv4_is_private(SourceIP)), "NonIPv4",
      ipv4_is_private(SourceIP),         "Internal",
                                         "External")
// External first, then anything that isn't IPv4, then internal.
| extend SortKey = case(SourceType == "External", 0, SourceType == "NonIPv4", 1, 2)
| order by SortKey asc, Connections desc
| project-away SortKey
```

Every row is **observed traffic toward vmdir's interfaces, from outside the networks you said should reach them, without an explicit block action**. That's not confirmed reachability: an unrecognized action string, an attempt that was dropped further along, or a session that never completed can all land here. And it's not a detection of CVE-2026-123903 or of CVE-2026-123890. It's a list of the places either exploit could come from, which is the list Rapid7's analysis asks you to shrink when it recommends limiting access to the directory service's interfaces. (Broadcom lists no workaround. Patching is the fix.) `External` sorts first, and any row there warrants urgent investigation whether or not anything was exploited. The query can't tell you it's an incident. The investigation can.

Caveats: this only sees traffic that crosses a device sending CEF to the workspace. Management hosts on the same VLAN as vCenter often don't cross a firewall at all, so an empty result can mean "no exposure" or "no visibility". Rows with an empty `DeviceAction` are kept on purpose, because over-including is the right failure for an exposure hunt. And the allowed ranges are the whole query. Get them from whoever owns vCenter, not from what the traffic currently looks like, or you'll allowlist the exposure you're trying to find.

<br/>

---

<br/>

## 🥊 Bonus Round: One Log Line, Three Log Files

![Bonus Round — One Line, Three Files](/assets/img/LostInParaphrase/Bonus.png)

CVE-2026-73571 is an authorization bypass in Zimbra's `SaveDraftRequest` handling, covered in Rapid7's [Metasploit wrap-up](https://www.rapid7.com/blog/post/pt-metasploit-wrap-up-breaking-zimbra-s-identity-boundaries). An ordinary authenticated user can send mail as another local mailbox without any delegation grant, and the message also lands in the victim's own Sent folder. The module is `admin/http/zimbra_email_impersonation`, validated against Zimbra 10.1.16 Network Edition. The wrap-up names no log artifacts.

The four detections' contexts say otherwise. Monday D4's says the mismatch between session identity and envelope sender "is the primary detectable artifact." Tuesday D3's calls it "a specific, high-fidelity signal for this abuse pattern." Monday D5 and Tuesday D5 describe POST-volume and multi-identity patterns as signals. Those are four borrowed verdicts for a source that offered none, and once the context says an artifact exists, the query goes looking for the log line that would hold it.

Monday D4 is representative:

```kql
| where SyslogMessage has_any ("SendMsg", "saveDraft", "SendMsgRequest")
| extend AuthUser = trim(@"\s", extract(@"account=([^;]+)", 1, SyslogMessage))
| extend EnvelopeFrom = trim(@"\s", extract(@"from=<([^>]+)>", 1, SyslogMessage))
```

This time the paraphrase reaches the log itself. For that to return a row, one log line has to contain a SOAP request name, an `account=` key, and an envelope sender in angle brackets. In Zimbra's standard logging, those come from three different files. SOAP request names appear in `mailbox.log`, the mailbox server's log. `account=` is the format of the security audit lines (`cmd=Auth; account=...`), which record authentication, not mail. `from=<...>` is Postfix's format, in the MTA log, where the mailbox server is just a local client handing over a message. No single line carries all three, so the query is checking a line that doesn't exist. Tuesday D3 and D5 extract `authUser=`, which isn't a key in `mailbox.log`'s context block. Two runs, two invented key names, and both briefs flag "assumed Zimbra log format" as a deployment gate instead of as the reason the query can't run. Last week's lightning round collected column names with nothing behind them. This is the same problem scaled up to a whole log line.

Tuesday D5 also turns the shape of the attack around. It counts distinct *authenticated* users per source IP and alerts at three. That measures how many people share an IP: a webmail proxy, a NAT, an office. The attack is the other way round: **one** authenticated account acting on **several** mailboxes. Count the mailboxes per account, not the accounts per IP.

Here's a version that starts from what Rapid7 actually wrote. It rests on one inference, and since this edition is about claims that lost their source, it's labeled as an inference. Rapid7 says the forged message lands in the *victim's* Sent folder, which suggests the request runs in the victim's mailbox context, not the attacker's. When an authenticated account acts on a different mailbox, `mailbox.log`'s context block normally records both: `name=` for the mailbox acted on and `aname=` for the authenticated account. **I haven't confirmed that the module produces an `aname`.** Run it against a lab instance and look before you rely on this.

```kql
// Zimbra mailbox.log, wherever it lands for you. Shown here in Syslog.
// If you collect it as a custom text log, change the table and column.
Syslog
| where TimeGenerated >= ago(7d)
| where SyslogMessage has_any ("SaveDraftRequest", "SendMsgRequest")
// mailbox.log context block:
// [name=<mailbox acted on>;aname=<authenticated account, when different>;ip=...;oip=...;ua=...;]
| extend MailboxName = tolower(extract(@"[\[;]name=([^;\]]+)", 1, SyslogMessage)),
         AuthName    = tolower(extract(@"[\[;]aname=([^;\]]+)", 1, SyslogMessage)),
         Oip         = extract(@"[\[;]oip=([^;\]]+)", 1, SyslogMessage),
         Ip          = extract(@"[\[;]ip=([^;\]]+)", 1, SyslogMessage),
         Request     = extract(@"(SaveDraftRequest|SendMsgRequest)", 1, SyslogMessage)
// extract() returns "" on no match. coalesce() skips empty strings too.
| extend ClientIP = coalesce(Oip, Ip)
| where isnotempty(AuthName) and isnotempty(MailboxName) and AuthName != MailboxName
// One AUTHENTICATED account, many mailboxes. Not many accounts per IP.
| summarize
    Requests         = count(),
    MailboxesActedOn = dcount(MailboxName),
    Mailboxes        = make_set(MailboxName, 20),
    RequestTypes     = make_set(Request),
    ClientIPs        = make_set(ClientIP, 10),
    FirstSeen        = min(TimeGenerated),
    LastSeen         = max(TimeGenerated)
  by AuthName, Host = HostName
| order by MailboxesActedOn desc, Requests desc
```

Legitimate delegation (shared mailboxes, send-as and send-on-behalf grants, admins acting on mailboxes) produces exactly these rows. That's not a flaw in the query. It's what the query is for: once you've listed who acts on whose mailbox, the bug is any pair that *isn't* backed by a grant. Pull the grants from Zimbra, check them against `AuthName` → `Mailboxes`, and anything left over is the finding. Before any of that, run this and read twenty lines:

```kql
Syslog
| where TimeGenerated >= ago(1d)
| where SyslogMessage has "SaveDraftRequest"
| take 20
| project TimeGenerated, HostName, ProcessName, SyslogMessage
```

If it returns nothing, no matching lines were observed, which isn't the same as `mailbox.log` not arriving. There may have been no drafts saved, the wording may differ, or ingestion may lag. Confirm with a known event: save a draft from a test account and look for it. If that doesn't show up either, none of the four briefs' detections, or this one, has anything to read.

One footnote from the same wrap-up: it also shipped `scanner/http/zimbra_graphql_brute` for CVE-2026-93637, which tests credentials in GraphQL *batches*, with a configurable number of guesses per request. The pipeline wrote four detections for the impersonation module and none for that one. A request-count threshold, like the briefs' in Act II, would count a whole batch as one attempt.

<br/>

### ⚡ Lightning Round: Two More Sources, and Caveats Paraphrasing Their Own Query

![Lightning Round](/assets/img/LostInParaphrase/Lightning.png)

**Webworm's SoftEther bridge (Monday D3).** The context says Rapid7 described a tool that "may execute from non-standard paths with renamed binaries" and that "detection focuses on SoftEther process names and default port usage." Half of that is faithful. [Rapid7's write-up](https://www.rapid7.com/blog/post/tr-spying-on-governments-no-malware-custom-webworms-toolkit-softether-bridge) describes a modified build of SoftEther's `vpnbridge_x64.exe` whose metadata now says `netcapa.exe`, "Network Monitor Software." So renaming is real. The paths and the ports aren't: the write-up gives no on-disk path, no port numbers, and not even the sample's on-disk filename. The query matches on stock SoftEther filenames and on ports 992, 1194, and 5555, none of which come from the source. Its caveats say port 443 was *removed* to reduce noise, while the source says the C2 runs over HTTP(S) and SoftEther's own protocol. Rapid7's own suggested detection is a POST to the replaced endpoint `/update/picture.cgi` carrying a PNG header under an `image/jpeg` content type, which needs TLS inspection. Without that, the source still leaves two artifacts it says the rebrand didn't remove: the service name `SEVPNBRIDGE`, and registry paths that still reference the "SoftEther Project." A renamed binary still has to register what it registers:

```kql
DeviceRegistryEvents
| where Timestamp >= ago(30d)
| where RegistryKey has_any ("SEVPNBRIDGE", "SoftEther")
// services.exe writes the service key, so the binary is in ImagePath,
// not in InitiatingProcessFileName.
| extend ServiceBinary = iff(RegistryValueName =~ "ImagePath", RegistryValueData, "")
| summarize
    FirstSeen       = min(Timestamp),
    Keys            = make_set(RegistryKey, 10),
    ServiceBinaries = make_set_if(ServiceBinary, isnotempty(ServiceBinary), 5),
    Writers         = make_set(InitiatingProcessFolderPath, 10)
  by DeviceId, DeviceName
```

Compare `ServiceBinaries` and `Writers` against your sanctioned SoftEther installs. A SoftEther bridge service that no one in your organization installed is the shape Rapid7 describes. Rapid7 also calls branding the easiest change for the actor to make next, so treat a zero as "not this build," not "not Webworm."

**NGINX HTTP/2 (Wednesday D3).** The first draft of this edition listed this as one of the week's soundest detections, before I'd read the source. The context says Unit 42 reported that exploitation "may trigger crash or sanitizer-like anomalies," and that "repeated NGINX worker crashes or segfault messages" are "a detectable post-exploitation signal." [Unit 42's post](https://unit42.paloaltonetworks.com/cve-2026-123633-nginx-http2-vulnerability/) describes a sanitizer abort in its own AddressSanitizer test build. It says a release build may keep running after reading freed memory, doesn't mention segfaults, and says outright that a worker exit on its own is weak evidence of exploitation. That's an inversion: the source's caveat became the detection's anchor. Unit 42's own lead is a log warning, `worker_connections are not enough, reusing connections`, read alongside resolver traffic and connection pressure, which NGINX only logs if `error_log` is set to `warn` or lower:

```kql
Syslog
| where TimeGenerated >= ago(1d)
| where ProcessName has "nginx" or SyslogMessage has "nginx"
| extend Signal = case(
      SyslogMessage has "worker_connections are not enough",  "ConnectionDrainWarning",
      SyslogMessage has_any ("exited on signal", "segfault"), "WorkerExit",
                                                              "")
| where isnotempty(Signal)
| summarize
    DrainWarnings = countif(Signal == "ConnectionDrainWarning"),
    WorkerExits   = countif(Signal == "WorkerExit"),
    Samples       = make_set(SyslogMessage, 5)
  by HostName, Window = bin(TimeGenerated, 10m)
// The warning is the lead. An exit next to it is context, not proof.
| where DrainWarnings > 0
| order by WorkerExits desc, DrainWarnings desc
```

Unit 42 notes the drain warning also appears under ordinary load, so this is a lead to read against traffic, not a verdict. NGINX writes its error log to a file unless it's configured with `error_log syslog:...`, so check that before trusting a zero here.

**The caveats paraphrase their own query.** In August, [The Field That Wasn't There](https://devsecopsdadattack.com/2026-08-24-KQL-Detection-of-the-Week-The-Field-That-Wasnt-There/) said the caveats were the honest part of each detection, the place where it admitted its blind spots. They're still honest. This week, several of them are honest about a different query. The pipeline writes caveats and gates, then hardens the KQL, and doesn't regenerate them:

| Detection | The caveat or gate says | The shipped query |
|---|---|---|
| Sun D3 (ARTEX web) | **Gate:** the integer comparison `HttpStatusCode >= 400` will return no results on string fields | already casts with `toint()`. The gate blocks deployment for a bug that isn't in the query |
| Wed D3 (NGINX) | a secondary filter for `ProcessName == "kernel"` with `nginx` in the message "may be needed" | already has it, in its first `where` clause |
| Mon D5 (Zimbra) | `ResponseCode == 200` may fail silently on a string field | already compares `tostring(ResponseCode) == "200"` |
| Tue D2 (vCenter) | `ConnectionSuccess` isn't a valid inbound ActionType | already uses `InboundConnectionAccepted` |
| Tue D1 (vCenter) | the hardened query fixes an invalid join "using `mv-expand`" | contains no `mv-expand`. The `distinct` + `leftanti` it uses is fine, but the caveat describes a different fix |
| Sun D1 (vmdir) | `HttpStatusCode` and `RequestURL` from "the original query's" union branch aren't present | describes a branch that isn't in the query |

The opposite failure is worse. **Monday D1's caveats say, correctly, that the `SecurityEvent` leg will produce no results on a vCenter appliance.** The classifier read that and labeled the detection "requires environment mapping." No environment mapping turns Photon OS into Windows. The week had zero rejected detections, and at least four of them have caveats that say they can't fire.

Three quick ones:

- **Wednesday D1 summarizes `make_set(InitiatingProcessName, 5)`.** The `DeviceNetworkEvents` column is `InitiatingProcessFileName`. The best-sourced vCenter detection of the week doesn't compile.
- **Template gates, repeat offender.** Tuesday D2 and Sunday D1 are network-connection queries, and both carry the gate "Defender for Endpoint file-event coverage must be confirmed." Neither reads a file event. Last week it was an Entra ID P2 gate on a process query.
- **Tuesday D4 (vishing) has the most faithful context of the week, and it shows.** [Unit 42](https://unit42.paloaltonetworks.com/com-affiliate-vishing-attacks/) describes one cluster enrolling an unauthorized MFA device within minutes of authenticating, then automating exfiltration with Python scripts, and the detection is exactly that sequence. Three small upgrades, all from the source or the schema: lower-case both sides of the `UPN == UserId` join, because `AuditLogs` and `OfficeActivity` don't agree on case; drop `FileAccessed` from the bulk-export list, because opening a file isn't exporting it; and carry the user agents in Unit 42's IOC list (`python-requests`, `kiota-dotnet`, `Microsoft.Graph.Client`) as an enrichment column wherever the activity table records one. Unit 42 also mentions `python-httpx` in its text but not in its IOC list, so match on the product names and treat the version strings as examples. Unit 42 calls the MFA device names it saw standard phone models, not indicators, so those stay out.

<br/>

---

<br/>

## 🪡 The Common Thread

![The Common Thread — Source, Summary, Query](/assets/img/LostInParaphrase/CommonThread.png)

Line up this week's failures and they're mostly not KQL failures. Monday D2's query faithfully implements "an Administrator logon from a new IP is a high-fidelity signal." Sunday D1's faithfully watches 389, 636, and 3268. Wednesday D3's faithfully counts segfaults. Each query does what its context sentence said. The context sentence is where the meaning changed.

Each detection is a chain of retellings: the source, then the context sentence summarizing it, then the query implementing the summary, then the caveats describing the query. Every link is a paraphrase, and this week every link drifted somewhere:

- **Source → context:** fourteen of seventeen, in the four ways the opening table lists.
- **Log → query:** Entra's "strong authentication required" became "failed". Zimbra's three log files became one line.
- **Query → caveats:** six caveats describe a version of the query that didn't ship.

The four kinds of misquote aren't equally dangerous. An invented port is checkable, and checking it is how this edition found it. The **borrowed verdict** is the one to fear. A source that says "exploited in the wild, no indicators published" leaves a gap, and a summarizer asked "what should we detect?" fills it with the most plausible detection it can think of. Then it writes that guess in the source's voice. "High-fidelity" shows up in five context sections this week, and none of those sources made an assessment of fidelity. That word does work further down: it nudges severity up, it makes a reviewer less likely to question the logic, and once it's written under Rapid7's name, it reads as Rapid7's.

The three faithful contexts are the three detections whose logic follows the attack. The vishing chain is Unit 42's own description of the attack. The ARTEX web burst is the same kind of signal as Microsoft's own hunting query. Wednesday D1's port is Rapid7's own mechanism, even though its query doesn't compile and a 2012 connection on its own is something Rapid7 says doesn't establish exploitation. Faithful is necessary, not sufficient. But three for three points in a direction.

The pipeline has picked up a telemetry check, a lineage check, and since last week, a disambiguation step. This edition's addition is a **quote check**, and it's mechanical enough to automate:

1. **Every claim in an intelligence context carries the source passage, or passages, it came from.** A conclusion that legitimately combines two observations in the source cites both. If no passage supports it, it isn't a claim about the source. It moves to a separate line labeled as the pipeline's own inference, where a reviewer can see it's a guess.
2. **Verdicts never appear under a source's name.** "High-fidelity," "primary artifact," and "detectable signal" are judgments about the detection. They belong in the detection's metadata, not in the summary of someone else's research.
3. **Caveats and gates are generated from the final KQL,** after hardening. Any caveat that quotes code the final query doesn't contain gets dropped.
4. **A caveat that says the anchor table can't contain the event means "rejected."** It isn't an environment-mapping task.

The first rule catches all fourteen before any KQL is written. Twelve of them would have changed the query. The other two, Thursday's and Sunday's widened ARTEX attributions, only change how an analyst triages the alert. This edition held itself to the same rule: every source was fetched and read before it was characterized, and the one claim that couldn't be traced to a source (Zimbra's `aname=`) is labeled as an inference where it's used.

### Drafting and review ledger

This edition went through one outside technical review before publishing. These are the changes made while drafting it and after that review, published for the same reason as always:

- **The premise changed after checking the archive.** The first draft argued that detections watch entry steps everyone takes instead of steps only the attacker takes. Read against earlier editions, that was largely [The Attack That Stayed Under the Threshold](https://devsecopsdadattack.com/2026-06-19-KQL-of-the-Week_-The-Attack-That-Stayed-Under-the-Threshold/) and [The Login Was Never the Point](https://devsecopsdadattack.com/2026-07-06-KQL-Detection-of-the-Week_-The-Login-Was-Never-the-Point/) again. The vCenter and spray queries survived the rewrite. The framing didn't, and June's per-target count is now credited where Act II uses it.
- **This edition misquoted Rapid7 in its own first draft.** It said Rapid7 calls a 2012 connection or an admin login on its own "not indicative." Rapid7's word is "establish," which is a stronger and more specific claim. A re-check against every source also corrected `applmgmt.log` (INFO and DEBUG, not DEBUG only), the legitimate-export case (replication, per Rapid7, not specifically a node join), the ARTEX attribution (Microsoft does mention unnamed other sprayers), and Unit 42's user-agent list. Every fix in this ledger was found by checking against the source. That's the quote check working on the edition that proposes it.
- **The sudo regex now matches auditd's `EXECVE` format.** The source shows that `sudo -n /bin/bash -i` lands in `audit.log` as an `EXECVE` record with each argument quoted separately. The first regex only matched sudo's own `COMMAND=` line, and `sshinfo.log` hadn't been listed.
- **A reviewer caught four more, after the source re-check.** These are listed separately because the quote check didn't find them, and they're the more instructive ones.
  - **`coalesce()` skips empty strings.** Microsoft's documentation says it returns "the first non-null (or non-empty for string) expression." This draft said otherwise in two comments. So did [Sins of the Grandfather](https://devsecopsdadattack.com/2026-08-12-KQL-Detection-of-the-Week-Sins-of-the-Grandfather/) in August, and [Two Things Called SharePoint](https://devsecopsdadattack.com/2026-11-12-KQL-Detection-of-the-Week-Two-Things-Called-SharePoint/) in November, where it was written into the peer-review ledger as a correction. The `iff(isnotempty(...))` code in all three still works. The explanation was a misquote of the documentation that went three editions without anyone checking it against the page. That's the borrowed-verdict pattern at series scale: once a claim appears in a ledger, it reads as already verified. Both earlier editions should carry a correction note pointing here, and the queries in this one now use `coalesce()`.
  - **Act II read too much into the result codes.** The first version called the interrupt codes "PasswordAccepted" and told readers the attacker "knows the password." The codes show that a sign-in got past primary authentication. They don't show what satisfied it. The bucket is now `PostPrimaryAuthInterrupt`, and the password claim is made only when `AuthenticationDetails` records a successful `Password` step. That's the same mistake this edition criticizes, made in the opposite direction: over-reading a log instead of under-reading it.
  - **Wednesday D2 was filed as an inversion.** Rapid7 rules on each event alone, not on the pair, so it's a borrowed verdict. The inversion count went from two to one.
  - **Act II's hit could precede the evidence.** A hit only had to follow the account's first miss, so an early legitimate sign-in could be reclassified by a spray that arrived hours later. It now has to follow `EvidenceAt`. Act I's signals were also renamed for what each line shows: a grant, a write request, a settings write, a command observed. The exposure hunt now says "observed traffic" instead of "reachability." Several "a zero means it isn't forwarded" lines now say "not observed; confirm with a known event."
  - **A second review pass caught five sentences that still claimed more than their evidence.** Two treated a database-copy grant as a completed transfer. One said nothing could stop MFA enrollment. One said a correct password *can't* produce a successful sign-in under MFA, when it can if MFA is satisfied. And one described a column as sorting results when the query doesn't sort on it. Each one is the edition's own argument applied to a sentence in the edition.
- **The first draft praised the NGINX detection.** That was before reading Unit 42, which calls a worker exit on its own weak evidence. It moved to the lightning round as an inversion.
- **Act I's order check moved from per-device to per-event.** The first version compared each signal's first timestamp per appliance. An older legitimate local account would have made a post-grant account creation look like it came first.
- **50053 came out of the miss list in Act II.** It covers locked accounts, but Entra also returns it when it blocks a sign-in from an IP it considers malicious, which isn't the same as a wrong guess. 50055 went *in* to the accepted list, with a caveat.
- **The honorable mention's action filter changed from an exact `!in~` list to a substring regex.** The briefs' `!in~ ("deny", "block", "drop")` lets "denied" and "blocked" through as accepted traffic.
- **The honorable mention now defaults IPv6 sources to "not allowed".** `ipv4_is_in_any_range()` returns null for them, and `not(null)` silently dropped the rows.
- **The Zimbra query's reliance on `aname=` is labeled as an inference.** The first draft stated it as how the exploit appears in logs. Rapid7 published no artifacts, and the module hasn't been run against it here.

The pattern behind them is this edition's argument applied to itself: a claim is only as strong as the sentence you can point to for it.

<br/>

This kind of detection content is published _daily_: fresh threat intel turned straight into detection candidates, so you spend your time validating, tuning, and shipping instead of reading and re-deriving. That's the whole point of the **[Daily Detection Engineering Brief at DevSecOpsDadAttack.com](https://devsecopsdadattack.com/detectionengineering/)**.

<br/>

![Detect! (Check the Source)](/assets/img/LostInParaphrase/Closer.png)

<br/>

---

<br/>

## Helpful Links and References:

This Week's Detection Engineering Briefs:
- [Monday, 23rd November](https://devsecopsdadattack.com/2026-11-23-detection-engineering-brief-monday-november-23-2026/)
- [Tuesday, 24th November](https://devsecopsdadattack.com/2026-11-24-detection-engineering-brief-tuesday-november-24-2026/)
- [Wednesday, 25th November](https://devsecopsdadattack.com/2026-11-25-detection-engineering-brief-wednesday-november-25-2026/)
- [Thursday, 26th November](https://devsecopsdadattack.com/2026-11-26-detection-engineering-brief-thursday-november-26-2026/)
- [Sunday, 29th November](https://devsecopsdadattack.com/2026-11-29-detection-engineering-brief-sunday-november-29-2026/)

DevSecOpsDadAttack Tags:
- [detection-engineering](https://devsecopsdadattack.com/tags/#detection-engineering)
- [kql](https://devsecopsdadattack.com/tags/#kql)
- [CVE-2026-123890](https://devsecopsdadattack.com/tags/#CVE-2026-123890)
- [CVE-2026-123903](https://devsecopsdadattack.com/tags/#CVE-2026-123903)
- [ARMORY CASTLE](https://devsecopsdadattack.com/tags/#ARMORY-CASTLE)
- [VMware vCenter](https://devsecopsdadattack.com/tags/#VMware-vCenter)
- [VMware Directory Service](https://devsecopsdadattack.com/tags/#VMware-Directory-Service)
- [ARTEX](https://devsecopsdadattack.com/tags/#ARTEX)
- [Storm-0940](https://devsecopsdadattack.com/tags/#Storm-0940)
- [CVE-2026-73571](https://devsecopsdadattack.com/tags/#CVE-2026-73571)
- [Zimbra](https://devsecopsdadattack.com/tags/#Zimbra)
- [Syslog](https://devsecopsdadattack.com/tags/#Syslog)
- [SigninLogs](https://devsecopsdadattack.com/tags/#SigninLogs)
- [CommonSecurityLog](https://devsecopsdadattack.com/tags/#CommonSecurityLog)
- [Microsoft Sentinel](https://devsecopsdadattack.com/tags/#Microsoft-Sentinel)
- [Webworm](https://devsecopsdadattack.com/tags/#Webworm)
- [SoftEther VPN](https://devsecopsdadattack.com/tags/#SoftEther-VPN)
- [NGINX](https://devsecopsdadattack.com/tags/#NGINX)
- [DeviceRegistryEvents](https://devsecopsdadattack.com/tags/#DeviceRegistryEvents)
- [T1110.003](https://devsecopsdadattack.com/tags/#T1110.003)
- [T1190](https://devsecopsdadattack.com/tags/#T1190)

ATT&CK Coverage in This Article:

**Detected by the queries above.** These are split by what a row shows on its own, and what it supports only after triage.

*Observed directly in the row:*
- **T1110.003** — Brute Force: Password Spraying (Act II. Wrong-password events against an account from a broad or rotating source.)

*Consistent with, pending triage:*
- **T1552.004** — Unsecured Credentials: Private Keys (Act I, `DBTransferGrant...` verdicts. The remote copy grant for the database holding the STS signing key is observed. An adversary actually acquiring the key isn't.)
- **T1136.001** — Create Account: Local Account (Act I. A write *request* against local appliance accounts after a grant. Whether it created an account, and whether it succeeded, is in the evidence lines.)
- **T1548.003** — Abuse Elevation Control Mechanism: Sudo and Sudo Caching (Act I. A `sudo ... /bin/bash -i` command observed, in sequence after a grant.)
- **T1078.004** — Valid Accounts: Cloud Accounts (Act II. A sprayed account that signed in, or verified its password, from a new origin. Use by the adversary is the hypothesis triage tests.)
- **T1656** — Impersonation (Bonus. Cross-mailbox activity by one authenticated account. It becomes impersonation only after the grant comparison the section describes finds no grant.)
- **T1543.003** — Create or Modify System Process: Windows Service (Lightning. SoftEther bridge service and registry artifacts. Unauthorized only if nobody in your organization installed them.)

**Context, not detected here:**
- **T1621** — Multi-Factor Authentication Request Generation. A single `500121` doesn't establish prompt bombing. Repeated `500121`s on one account during a spray could support that hypothesis, and `MfaNotCompleted` counts them, but no verdict in Act II asserts it.
- **T1190** — Exploit Public-Facing Application. The vmdir bypasses themselves. Act I detects what follows them, and the honorable mention hunts the exposure they need.
- **T1606.002** — Forge Web Credentials: SAML Tokens. What the stolen STS key is for. It happens in vCenter's SSO service, after the grant Act I anchors on.

**Mis-mapped by the pipeline this week:**
- **Sunday D2 (ARTEX spray)** was tagged T1190, Exploit Public-Facing Application. Password spraying is **T1110.003**, which is what Thursday D1 tagged the same attack three days earlier. Two runs, one right answer.
- **Tuesday D3 and D5 (Zimbra)** were tagged T1580, Cloud Infrastructure Discovery. Nothing is discovered, and nothing is cloud infrastructure. Sending mail as a colleague is **T1656**, and using it to phish inside the organization is **T1534**, Internal Spearphishing.
- **Monday D3 (Webworm SoftEther)** was left unmapped. A SoftEther bridge used for persistent covert access is **T1572**, Protocol Tunneling, and renamed SoftEther binaries, which the brief itself anticipates, are **T1036.005**, Masquerading: Match Legitimate Name or Location.

**Deliberately unmapped:**
- **The honorable mention's exposure hunt.** It finds observed traffic toward restricted interfaces, not adversary behavior. It's here because Rapid7 published no artifacts for CVE-2026-123903, so a look at observed traffic toward restricted interfaces is the honest query for now.

References:
- Rapid7. *Rapid7 Analysis: VMware vCenter SRP Authentication Bypass to Root (CVE-2026-123890).* <https://www.rapid7.com/blog/post/ra-rapid7-analysis-vmware-vcenter-srp-authentication-bypass-to-root-cve-2026-123890>
- Rapid7. *CVE-2026-123890: Critical Authentication Bypass in VMware vCenter.* <https://www.rapid7.com/blog/post/etr-cve-2026-123890-critical-authentication-bypass-vmware-vcenter>
- Rapid7. *CVE-2026-123903: Critical VMware Directory Service Authentication Bypass affects vCenter.* <https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter>
- Microsoft Security Blog. *What defenders need to know about ARTEX, the agentic AI framework threat actors abuse.* <https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/>
- Rapid7. *Metasploit Wrap Up: Breaking Zimbra's Identity Boundaries.* <https://www.rapid7.com/blog/post/pt-metasploit-wrap-up-breaking-zimbra-s-identity-boundaries>
- Rapid7. *Spying on Governments with Zero Lines of Malware: A Custom SoftEther Bridge in Webworm's Toolkit.* <https://www.rapid7.com/blog/post/tr-spying-on-governments-no-malware-custom-webworms-toolkit-softether-bridge>
- Unit 42. *NGINX HTTP/2 Use-After-Free: CVE-2026-123633.* <https://unit42.paloaltonetworks.com/cve-2026-123633-nginx-http2-vulnerability/>
- Unit 42. *Dialing for Data: Inside the Com's High-Profile Heists.* <https://unit42.paloaltonetworks.com/com-affiliate-vishing-attacks/>
- Microsoft Learn. *Microsoft Entra authentication and authorization error codes.* <https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes>
- Microsoft Learn. *SigninLogs table.* <https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs>
- Microsoft Learn. *Syslog table.* <https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog>
- Microsoft Learn. *CommonSecurityLog table.* <https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/commonsecuritylog>
- Microsoft Learn. *DeviceRegistryEvents table in the advanced hunting schema.* <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceregistryevents-table>
- Microsoft Learn. *DeviceNetworkEvents table in the advanced hunting schema.* <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table>
- Microsoft Learn. *coalesce() function.* <https://learn.microsoft.com/en-us/kusto/query/coalesce-function>
- Microsoft Learn. *What is Conditional Access?* <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>
- Microsoft Learn. *ipv4_is_in_any_range() function.* <https://learn.microsoft.com/en-us/kusto/query/ipv4-is-in-any-range-function>
- Microsoft Learn. *lookup operator.* <https://learn.microsoft.com/en-us/kusto/query/lookup-operator>
- MITRE ATT&CK. *Brute Force: Password Spraying (T1110.003).* <https://attack.mitre.org/techniques/T1110/003/>
- MITRE ATT&CK. *Valid Accounts: Cloud Accounts (T1078.004).* <https://attack.mitre.org/techniques/T1078/004/>
- MITRE ATT&CK. *Multi-Factor Authentication Request Generation (T1621).* <https://attack.mitre.org/techniques/T1621/>
- MITRE ATT&CK. *Unsecured Credentials: Private Keys (T1552.004).* <https://attack.mitre.org/techniques/T1552/004/>
- MITRE ATT&CK. *Forge Web Credentials: SAML Tokens (T1606.002).* <https://attack.mitre.org/techniques/T1606/002/>
- MITRE ATT&CK. *Create Account: Local Account (T1136.001).* <https://attack.mitre.org/techniques/T1136/001/>
- MITRE ATT&CK. *Abuse Elevation Control Mechanism: Sudo and Sudo Caching (T1548.003).* <https://attack.mitre.org/techniques/T1548/003/>
- MITRE ATT&CK. *Impersonation (T1656).* <https://attack.mitre.org/techniques/T1656/>
- MITRE ATT&CK. *Internal Spearphishing (T1534).* <https://attack.mitre.org/techniques/T1534/>
- MITRE ATT&CK. *Protocol Tunneling (T1572).* <https://attack.mitre.org/techniques/T1572/>
- MITRE ATT&CK. *Create or Modify System Process: Windows Service (T1543.003).* <https://attack.mitre.org/techniques/T1543/003/>
- DevSecOpsDadAttack.com. *Last Edition: Two Things Called SharePoint* (corrected in Act II's ledger note). <https://devsecopsdadattack.com/2026-11-12-KQL-Detection-of-the-Week-Two-Things-Called-SharePoint/>
- DevSecOpsDadAttack.com. *The Field That Wasn't There* (filter-to-enrichment). <https://devsecopsdadattack.com/2026-08-24-KQL-Detection-of-the-Week-The-Field-That-Wasnt-There/>
- DevSecOpsDadAttack.com. *The Login Was Never the Point* (cited in the drafting and review ledger). <https://devsecopsdadattack.com/2026-07-06-KQL-Detection-of-the-Week_-The-Login-Was-Never-the-Point/>
- DevSecOpsDadAttack.com. *The Attack That Stayed Under the Threshold* (the per-target count Act II reuses). <https://devsecopsdadattack.com/2026-06-19-KQL-of-the-Week_-The-Attack-That-Stayed-Under-the-Threshold/>
- DevSecOpsDadAttack.com. *The Activity Log Is Not the Activity* (the table check behind Act I's repeat offender). <https://devsecopsdadattack.com/2026-10-05-KQL-Detection-of-the-Week-The-Activity-Log-Is-Not-The-Activity/>
- DevSecOpsDadAttack.com. *A Heap of Trouble* (Act I's ledger note on CVE-2026-59309). <https://devsecopsdadattack.com/2026-08-03-KQL-Detection-of-the-Week_-A-Heap-of-Trouble-Detecting-Spring-Boot-Heapdump-Theft-When-the-Exfiltration-Is-a-GET-Request_/>
- DevSecOpsDadAttack.com. *Sins of the Grandfather* (the earlier exposure hunt). <https://devsecopsdadattack.com/2026-08-12-KQL-Detection-of-the-Week-Sins-of-the-Grandfather/>

<br/>

---

<br/>

# Stay Ahead of Emerging Threats

_Looking for actionable threat intelligence and detection engineering insights?_

DevSecOpsDadAttack publishes daily:

📈 Threat Intelligence Briefs focused on active campaigns, exploitation trends, and operational risk <br/><br/>
🛠️ Detection Engineering Briefs with ATT&CK mappings, telemetry requirements, KQL detections, tuning guidance, and triage workflows <br/><br/>
🔍 Practical analysis designed for SOC teams, threat hunters, detection engineers, and security leaders <br/><br/>

Visit [DevSecOpsDadAttack.com](https://devsecopsdadattack.com) for the latest intelligence and detection content.

<br/><br/>

# 📚 Want to go deeper?

Anyone can aggregate threat intel.
Very few teams can prove why they acted—or why they didn't.

The below books are about closing that gap; turning curated signal into defensible decisions across KQL, PowerShell, and the Microsoft security stack.

<br/><br/>

<div style="text-align:center; margin: 2.5em 0;">
  <a href="https://a.co/d/hZ1TVpO" target="_blank" rel="noopener noreferrer">
    <img 
      src="/assets/img/KQL Toolbox Cover.jpg"
      alt="KQL Toolbox: Turning Logs into Decisions in Microsoft Sentinel"
      style="width: 215px; margin: 0 auto; box-shadow: 0 16px 40px rgba(0,0,0,.45); border-radius: 8px;"
    />
  </a>
  <p style="margin-top: 0.75em; font-size: 0.95em; opacity: 0.85;">
    🛠️ <strong>KQL Toolbox:</strong> Turning Logs into Decisions in Microsoft Sentinel
  </p>
</div>

<br/>

<div style="text-align:center; margin: 2.5em 0;">
  <a href="https://a.co/d/ifIo6eT" target="_blank" rel="noopener noreferrer">
    <img 
      src="/assets/img/PowerShell-Cover.jpg"
      alt="PowerShell Toolbox: Hands-On Automation for Auditing and Defense"
      style="width: 215px; margin: 0 auto; box-shadow: 0 16px 40px rgba(0,0,0,.45); border-radius: 8px;"
    />
  </a>
  <p style="margin-top: 0.75em; font-size: 0.95em; opacity: 0.85;">
    🧰 <strong>PowerShell Toolbox:</strong> Hands-On Automation for Auditing and Defense
  </p>
</div>

<br/>

<div style="text-align:center; margin: 2.5em 0;">
  <a href="https://a.co/d/4vveVCI" target="_blank" rel="noopener noreferrer">
    <img 
      src="/assets/img/Ultimate%20XDR%20for%20Full%20Spectrum%20Cyber%20Defense/cover11.jpg"
      alt="Ultimate Microsoft XDR for Full Spectrum Cyber Defense"
      style="max-width: 340px; box-shadow: 0 16px 40px rgba(0,0,0,.45); border-radius: 8px;"
    />
  </a>
  <p style="margin-top: 0.75em; font-size: 0.95em; opacity: 0.85;">
    📖 <strong>Ultimate Microsoft XDR for Full Spectrum Cyber Defense</strong><br/>
    Real-world detections, Sentinel, Defender XDR, and Entra ID — end to end.
  </p>
</div>

<br/>
