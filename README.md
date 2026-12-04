# RackNerd VPS deals: which plan do you actually need, does the price hold at renewal, and what happened to the $15.98 promo? (full plan table, limits, refunds)

RackNerd's current VPS specials start at **$21.99 a year** for a 1 GB KVM server, and the official specials page lists five plans topping out at 8 GB for **$119.99 a year**. All five are billed yearly, paid up front, and the company's FAQ says they are "lifetime recurring," so the renewal invoice comes in at the same rate for as long as you keep the server.

The $15.98 1 GB plan that filled Black Friday roundups is a separate promo lineup, not a coupon applied to the plan above. It sold while stock lasted, and a public plan tracker logged that $15.98 tier as sold out on 1 December. The promo specs don't line up with today's page either: Black Friday's 4 GB came with 4 vCPU and 10 TB of transfer, while the 4 GB on the specials page today has 3 vCPU and 7 TB.

Below are the five plans as they stand now, which one fits what you want to run, what a year costs against the monthly list price, and the refund and backup terms that decide whether cheap stays cheap.

> **Quick picks**
> - Most people: **2 GB at $35.99/year**, or 4 GB at $59.99/year if you plan to stack apps.
> - One lightweight job (WireGuard, a static site, uptime checks): 1 GB at $21.99/year.
> - Ollama, AnythingLLM, LibreChat or Hermes Agent: 4 GB minimum.
> - OpenClaw: 8 GB, $119.99/year.
>
> 👉 [See the five current plans and their yearly prices](https://my.racknerd.com/aff.php?aff=22782)

## The five plans on RackNerd's specials page right now

| Plan | vCPU / RAM / SSD | Monthly transfer | Price, billed yearly | Order |
| --- | --- | --- | --- | --- |
| 1 GB KVM | 1 vCPU / 1 GB / 20 GB SSD | 3 TB | **$21.99/year** | [Order the 1 GB](https://my.racknerd.com/aff.php?aff=22782) |
| 2 GB KVM | 2 vCPU / 2 GB / 35 GB SSD | 5 TB | **$35.99/year** | [Order the 2 GB](https://my.racknerd.com/aff.php?aff=22782) |
| 4 GB KVM | 3 vCPU / 4 GB / 60 GB SSD | 7 TB | **$59.99/year** | [Order the 4 GB](https://my.racknerd.com/aff.php?aff=22782) |
| 6 GB KVM | 6 vCPU / 6 GB / 100 GB SSD | 12 TB | **$89.99/year** | [Order the 6 GB](https://my.racknerd.com/aff.php?aff=22782) |
| 8 GB KVM | 7 vCPU / 8 GB / 150 GB SSD | 20 TB | **$119.99/year** | [Order the 8 GB](https://my.racknerd.com/aff.php?aff=22782) |

Every plan carries full root access, one dedicated IPv4, a 1 Gbps port, SSD storage, the ctrl control panel, a choice of data centers at checkout, and provisioning right after payment clears.

The Black Friday promo tiers ($15.98 / $27.98 / $47.98 / $74.98 / $94.98) were built on different vCPU and transfer allocations. They are not what the specials page shows today, and promo stock moves hour to hour during sale weeks. The cart is the only place where the price and the remaining inventory are both true at once.

## Which plan is enough for what you want to run

Match RAM to the software, not to the price. RackNerd publishes memory floors for the apps in its one-click catalog, which gives you a harder rule than guesswork.

**1 GB ($21.99/year).** A WireGuard endpoint, a static site behind nginx, an uptime monitor, a small Discord or Telegram bot. Full root access means you can install anything, but 1 GB disappears the moment a database and a web server share the box. This tier is also the one that sells out first during promotions, since it's the cheapest entry point.

**2 GB ($35.99/year).** One WordPress site with a caching plugin, or a few light containers. RackNerd says n8n and Coolify are comfortable from 2 GB, so a small automation stack fits here. This is the tier to pick when you know you'll add a second service in month three.

**4 GB ($59.99/year).** The floor for local AI tooling. Ollama, AnythingLLM, LibreChat and Hermes Agent all want at least 4 GB according to RackNerd's FAQ. It's also a sensible size for several sites plus a database, or a password manager, a photo backup and a dashboard sharing one server.

**6 GB and 8 GB ($89.99 and $119.99/year).** OpenClaw needs 8 GB minimum, so self-hosting it starts at the top plan. The 6 GB sits in between for many containers or a busier database, and its 12 TB of transfer matters if you serve media rather than text.

👉 [Compare the 4 GB and 8 GB yearly prices side by side](https://my.racknerd.com/aff.php?aff=22782)

## What a year actually costs

The yearly special is roughly a tenth of paying the monthly rate for the same year, and the gap is wide enough that the yearly term is the only one worth considering for a server you'll keep.

| Plan | Special, yearly | Works out to | Regular monthly price | 12 months at monthly rate |
| --- | --- | --- | --- | --- |
| 1 GB | $21.99 | about $1.83/month | $17.99/month | $215.88 |
| 4 GB | $59.99 | about $5.00/month | $24.59/month | $295.08 |
| 8 GB | $119.99 | about $10.00/month | $36.59/month | $439.08 |

The monthly plans are configured differently, so read this as a cost comparison rather than a spec sheet: the 1 GB monthly plan, for instance, comes with 2 vCPU, 50 GB of SSD and 1 TB of transfer, trading disk and cores for far less bandwidth.

Renewal is the part worth pinning down, because it's where budget hosts usually spring the surprise. RackNerd's FAQ is explicit that the specials are lifetime recurring and renew at the same rate for as long as you keep the service. Your order summary is the document that governs your account, so screenshot it at checkout and compare it to the first renewal invoice.

## What you give up for the price

**No refund window by default.** RackNerd's terms state that refunds are handled case by case "since by default no refunds are provided once payment is received," and account credit you've prepaid cannot be refunded. On a $21.99 plan that's a small bet. On three or four larger plans it isn't. If you want to try the platform before committing a year, the monthly plan costs more but caps your exposure at one month.

**No backups.** VPS plans don't include managed backups, and RackNerd says it isn't responsible for data integrity. Whatever you put on the server needs a copy somewhere else. ctrl can reinstall an OS in minutes; it can't bring your data back.

**Unmanaged.** RackNerd covers the hardware, power and network, and staffs support around the clock for platform issues. The operating system, updates, firewall rules and application config are yours. A control panel with a nice UI doesn't change that.

**Fair share on resources.** Sustained CPU or disk I/O abuse isn't allowed, and RackNerd points heavy 24/7 workloads at dedicated servers instead. Docker, Docker Compose, LXC/LXD, Kubernetes and K3s are all explicitly permitted. Running VMs, hypervisors or emulators that need hardware virtualization inside the KVM guest is not permitted without written approval, and VT-x/AMD-V flags aren't guaranteed.

**Banned uses** include crypto mining, spam, brute-force attacks, outbound DDoS and traffic exchange.

**The SLA pays in credit, not cash.** Uptime is 99.9% per month, with network and power measured separately. Compensation is 2% of the monthly fee per full hour of unavailability, capped at 50% of the monthly fee, and you have to open a ticket within 30 days while the account is in good standing. Host node failures count; your own reinstall or migration doesn't. On a $59.99 yearly plan the maximum credit is around $2.50, which tells you what the guarantee is really for.

👉 [Open the order page and check the plan, term and location before paying](https://my.racknerd.com/aff.php?aff=22782)

## The ctrl panel is the part that isn't commodity

ctrl is RackNerd's in-house panel and it ships free with every VPS, including for customers who bought before it existed. From one interface you can reboot, reinstall or switch the OS, open an HTML5 VNC console out of band, reset the root password, watch usage graphs and upgrade the plan.

The feature that's genuinely unusual at this price is the ctrl Network Firewall, which filters inbound traffic on RackNerd's network before it reaches your server, so blocked traffic never touches the guest.

The one-click catalog holds 13 apps, among them AdminBolt, OpenClaw, Hermes Agent, AnythingLLM, Ollama, LibreChat, n8n, Coolify, Portainer and WireGuard. Credentials appear in the panel once the install finishes. OS templates cover CentOS, Rocky Linux, AlmaLinux, Fedora, Debian and Ubuntu, with custom ISO installs available through a support ticket. A free Clientexec license comes with every plan on request.

For context on whether the company will still be around at renewal: RackNerd placed #3693 on the 2026 Inc. 5000, its sixth appearance on the list.

## Locations, and the mainland China question

KVM locations include Los Angeles, San Jose, Seattle, Dallas, Atlanta, Chicago, New York, Ashburn, Amsterdam, France, Dublin and Toronto. Not every plan offers every city, and availability shifts as stock is added or sells out, so the dropdown at checkout is the authoritative list.

The Los Angeles page references an "Asia Optimized Network," but no carriers are named and nothing states CN2 GIA. If latency from mainland China decides the purchase for you, ping a test IP in the location you want before you commit to twelve months.

## Who should skip this

RackNerd is a poor fit if you need a refund window, managed backups, nested virtualization for running VMs inside your VPS, or a documented premium route to China. It's also the wrong buy if you want someone else to patch the OS. A managed host costs several times more per month and that's the service you're paying for.

It's a good fit if you can administer a Linux box, you want a fixed yearly price that doesn't jump at renewal, and the workload is one to five services rather than a cluster.

## Before you pay, confirm two things

The price and billing term shown in the cart, and whether your preferred data center is in stock for that specific plan. Both move during sale periods, and neither is fixed by anything you read published in November.

Then pick by workload: one lightweight service, **1 GB at $21.99/year**. WordPress plus a few containers, **2 GB at $35.99** or **4 GB at $59.99/year**. Local models or a stack of containers, **8 GB at $119.99/year**. Anything needing OpenClaw starts at the 8 GB tier and no lower.

👉 [Start from RackNerd's current specials and pick your plan](https://my.racknerd.com/aff.php?aff=22782)
