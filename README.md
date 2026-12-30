<p align="center">
  <img src="https://raw.githubusercontent.com/44johnny/44johnny/main/assets/banner.svg?v=3" alt="Johnny. Infrastructure, networking and automation. English and Español." width="100%">
</p>

I design, build and run small, dependable systems: the servers, the networks they sit on, and the scripts that keep both predictable. I work in English and Spanish.

## Now

Co-founding **[Norte Compute](https://github.com/Norte-Compute)** with my dad: a hosting and IT business in Northwest Indiana that runs its own hardware and serves customers in both languages. I am responsible for the technical side.

<p align="center">
  <img src="https://raw.githubusercontent.com/44johnny/44johnny/main/assets/diagram.svg?v=3" alt="How the Norte Compute setup fits together: a customer orders through the billing system, which triggers scripted server creation on a Proxmox VE host. The host is managed only through a private WireGuard VPN and sends encrypted backups every night to an off-site Proxmox Backup Server." width="100%">
</p>

What that picture means in practice:

- **One path in for customers.** An order goes through billing, and a script creates the server.
- **One path in for me.** The host is managed only through a private VPN, with keys instead of passwords.
- **Backups leave the building.** Every night, encrypted, to a machine in a different place. A restore is tested before the first customer.
- **Everything is written down.** Setup, support, outages, billing and cancellation each have a procedure.

## What I work with

| Area | Tools and skills |
|---|---|
| **Servers** | Proxmox VE, KVM, Debian, cloud-init, Proxmox Backup Server |
| **Networking** | Firewalls, NAT, reverse proxies, WireGuard, IPv4 and IPv6 addressing |
| **On site** | Business networks, Wi-Fi, IP cameras and recorders |
| **Automation** | Bash, Git, repeatable setup from scripts |

## How I work

- **Write it down** before doing it a second time.
- **Dry run first.** Anything that can lock me out or delete data needs an explicit flag.
- **A backup counts only after a restore.**
- **Say what is true.** If something is not built or not tested yet, the page says so.
- **Plain language**, in whichever of two languages the customer speaks.

---

<p align="center"><sub>Hablo español · Northwest Indiana</sub></p>
