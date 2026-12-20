# Linux System Health and Troubleshooting

Date: 2026-12-20
Status: Planned revision exercise

## Objective

Practice basic Linux infrastructure monitoring
and troubleshooting on an Azure Ubuntu VM.

## Revision Commands

- uptime
  Check system uptime and load averages.

- free -h
  Review memory and swap utilization.

- df -h
  Check filesystem capacity and available space.

- top
  Observe CPU, memory and running processes.

- ip addr
  Review network interface configuration.

- ip route
  Inspect the system routing table.

- ss -tuln
  List listening TCP and UDP sockets.

- systemctl --failed
  Identify failed systemd services.

- journalctl -p err -b --no-pager
  Review errors from the current boot.

## Practical Checklist

- [ ] Connect securely to the Azure Ubuntu VM.
- [ ] Inspect CPU and memory utilization.
- [ ] Review disk capacity.
- [ ] Check network interfaces and routes.
- [ ] Inspect listening services.
- [ ] Review failed services and system errors.
- [ ] Document actual observations.
- [ ] Deallocate the Azure VM after practice.

## Safety

Do not publish IP addresses, credentials,
access tokens or sensitive system logs.

Avoid modifying services during this
read-only troubleshooting exercise.

## Expected Outcome

Develop foundational Linux troubleshooting
skills for Cloud Operations, DevOps and SRE.

Practical completion is not yet verified.