# Build log: mistakes and fixes

Real problems hit during the build and how they were resolved.

| # | What happened | Cause | Fix / lesson |
|---|---|---|---|
| 1 | Switch showed devices on the wrong ports after re-cabling | The console's device and client lists lagged; the live port diagram was correct | Trust the live port diagram. Test one device at a time. |
| 2 | Installer USB would not boot | The ISO was copied onto the stick as a file | Write it with Rufus in DD image mode |
| 3 | Package updates failed on Proxmox | Enterprise repositories need a subscription | Disable them, enable the no-subscription repo |
| 4 | NAS web UI would have been blocked from the admin PC | The NAS UI ports were not in any allow rule | Caught before setup; added a dedicated, named rule |
| 5 | NAS DNS was set to the NAS's own planned address | Wrong field entry during the static-IP step | Caught on review before applying; set DNS to the gateway |
| 6 | Firewall edit appeared not to apply | The policy list still showed two ports after the first attempt | Verified by reloading the live policy list, not by trusting the form |
| 7 | Plain-HTTP NAS access left open | Rule allowed both ports during setup | Narrowed the rule to HTTPS only after confirming it worked (rule change verified in the policy list; blocked-port test from the PC pending) |
| 8 | Console would not type `:` or `$` | Shift-modified keys did not register in the browser VNC console | Used unshifted characters (backtick, apostrophe, backslash) and `printf` octal for the colon; long-form flags instead of capital-letter flags |
| 9 | Download script printed to screen instead of saving | Capital `-O` needs Shift; the flag was not applied | Used `--remote-name`; verified the checksum before running |
| 10 | `su -` failed twice | `su` rejected the password while `sudo` worked, so root is probably disabled (the installer does this when the root password is left blank) | Used `sudo`; no root password needed |
| 11 | Proxmox shutdown task errored early | Most likely the guest agent was not installed yet, so Proxmox could not ask the guest to power down | Installed qemu-guest-agent; shutdown and snapshots now quiesce cleanly |
| 12 | Snapshot included RAM against the plan | The "Include RAM" box is ticked by default | Removed and retook a disk-only snapshot |
| 13 | Tailscale could not start in the container | Unprivileged LXC lacks `/dev/net/tun` and the needed features | Added the TUN device passthrough and enabled `keyctl` and `nesting` |
| 14 | A command reported the network interface did not exist | The container NIC was named `net0` in the wizard, but the guest expects `eth0`; my review of the confirm screen missed it | Renamed the interface to `eth0` and restarted. Check the interface name field explicitly. |
| 15 | The container got a random DHCP address, not the reserved one | The reservation was not applied until the container was power-cycled | Confirmed the reservation by MAC, shut down and started the container |
| 16 | The Tailscale SSH rule survived the first policy edit | A separate rule type lives in its own tab | Deleted it and read the policy back |
| 17 | A note said MagicDNS was not enabled | I assumed it from earlier notes; the DNS page showed it already on | Read the live admin page before stating a setting |
| 18 | Admin token line lost its closing quote | Copying from a pasted line cut off the last character | Found with `tail -c 8` piped through `cat -A`, fixed with `sed`. Check the end of a pasted line. |
| 19 | The password hash vanished from the screen when the editor opened | The text was copied after the editor started, not before | Copy first, then open the editor |
| 20 | NAS mount failed with a logon error | Wrong password in the credentials file | Reset the NAS account password and re-entered it through a hidden prompt, checking the length |
| 21 | Looked for shared-folder creation in Control Panel | A vendor article described a different UGOS layout | It is in the Files app. Verify against the actual UI, not an article. |
| 22 | NAS apps showed times 5 hours off | UGOS apps display UTC; the NAS clock itself is Eastern | Read app times as UTC |
| 23 | Could not type a pipe in the VM console | Shifted characters fail in the browser console | Used SSH, then the node shell with `qm guest exec` |
| 24 | A screenshot of environment variables included the admin token hash | The command printed every variable | It is a one-way hash on a tailnet-only service, so low risk. Crop or filter output before sharing. |
| 25 | Printing worked from the phone but not the PC | The PC reaches the printer (on the ISP gateway's network) through the gateway, so only TCP 9100 helped | Tested with Test-NetConnection. This path will break when the ISP gateway goes to passthrough; move the printer to its own VLAN first. |
| 26 | SSH from the PC timed out instead of being refused after SSH was disabled | Not identified (something drops the packets) | Harmless here; to understand during firewall cleanup |
| 27 | VM account password sometimes fails first time | Not identified | Unresolved; do not store it in the vault until it works reliably |
| 28 | The second user's phone first joined a separate tailnet of her own | Signing in with her own identity created a new tailnet instead of joining the invited one | Switched the phone to the invited tailnet and confirmed by the machine count. Check the machine list, not just that the invite was accepted. |
| 29 | Her first password-manager registration showed "Load failed" | Probably the VPN dropping for a moment (unverified) | Worked on retry. |
| 30 | She could open the vault but not Jellyfin remotely | The default-deny policy only had a grant for the vault node | Added a second narrow grant (TCP 8096 to the media node); her login then worked. The policy doing its job. |
| 31 | I said from memory that Jellyfin locks accounts after a few failed logins | The profile screens showed lockout disabled on both accounts | Read the setting instead of recalling it. Admin lockout is deferred until unlock behavior is looked up, so the only admin cannot be locked out. |
| 32 | Locked out of both NAS accounts | A vault entry was saved with a generated password before it was applied on the NAS, then guesses followed. No session was open and there was no saved copy or password history. | NAS hardware reset (reset hole, password-reset account with a blank password, then a wizard). Data, accounts, the backup share and snapshots survived. See the lessons below. |
| 33 | After the reset the NAS web UI timed out from the admin PC | The reset put the NAS back on DHCP, so it took a new address. The firewall rules match one address, so they silently dropped the traffic. A timeout, not a refusal, pointed to a firewall drop. | A fixed-IP reservation in the gateway gave it the old address back. Rules and the backup script worked again with no rule edits. |
| 34 | The gateway shows the NAS as a 2-bay model | It guesses the model from a fingerprint; the device is 4-bay | Cosmetic. Trust the device's own name. |
| 35 | Clicking an admin's name on the gateway selected the row and offered Deactivate and Remove | The list uses row selection, not an edit panel | Cleared the selection and left it. A look-only step can still expose destructive bulk actions. |
| 36 | No password option in the gateway's profile menu, and its "Identity" page was a sign-up page for an unrelated product | Account editing lives under the People page in this version | Found the editor there. Menus differ between versions; look before changing. |
| 37 | Searches for the NAS password reset mostly returned another vendor's pages | Different products share keywords | Did not carry those steps over. Used the vendor's own manuals for sibling models and treated them as unverified until the reset worked. |
| 38 | The password manager's hash command failed when fed a password through a pipe ("No such device or address") | It reads the password from a terminal device, and the hypervisor's guest agent has none | Gave it a pseudo-terminal with `script` and fed the input with short pauses. Tested with a dummy value first. |
| 39 | The new admin password showed in plain text in a screenshot of the terminal | The terminal echoes what is pasted, and the result line was on the same screen | Treated it as exposed and rotated again, this time with silent input. Once a paste also landed in the chat box instead of the terminal, so click into the terminal first. |
| 40 | Root-owning the two install files looked finished, but the install folder itself was still owned by the VM's user account | Whoever owns a folder can rename or replace files in it, whatever the files' owners | Listed the folder with hidden entries, root-owned the folder too, then re-ran a backup. |
| 41 | SSH on the DNS container still answered after the SSH service was disabled | Socket activation: `ssh.socket` kept port 22 open | Masked both the socket and the service, then checked the listening ports |
| 42 | The DNS console would not load from the admin PC | The allow rule for its port had been planned but never created | Created the named rule. Make the rule before the test, not after the timeout. |
| 43 | The default admin login worked on the first visit | The product ships a known default password | Changed at once, new one generated in the vault, login re-proven from the vault copy |
| 44 | A test domain was blocked for everyone right after install | The app's shipped example configuration was live | Replaced it with a reviewed baseline, then added the real lists |
| 45 | The wrong query-log app was installed | Two similarly named apps; the MySQL one needs an external database server | Uninstalled it and installed the SQLite one |
| 46 | The new DNS firewall rule had no effect | Source zone was set to the built-in "Internal" zone instead of Trusted | Changed the source to Trusted and re-tested with a lookup |
| 47 | The admin PC ignored the DNS address handed out by DHCP | The Windows adapter had a manual public resolver with encrypted DNS, which overrides DHCP | Set the adapter back to automatic and read the effective servers back with the command line |
| 48 | The browsers could still bypass the server | One browser had "secure DNS" on; in it, a wrong value (the console's own address) was also typed into the provider box | Cleared it and turned the feature off; checked the other browser |
| 49 | My memory estimate for two block lists was 3 to 6 times too high | Guessed from list size instead of measuring | Measured about 100 MB extra; size from measurements |
| 50 | A new DNS rule was about to be saved with protocol "All" | The form defaults to every protocol | Changed to TCP/UDP before saving |
| 51 | Containers still used the gateway as DNS after a reboot | The firewall rule existed, but the network's DHCP DNS setting had not taken effect. A rule only permits; it does not point clients anywhere | Set and applied the network's DNS setting, rebooted, and read the resolver file back |
| 52 | The TV had a correct address and DNS but no app worked | The DNS rule's destination zone was External, so it never matched | The DNS log showed no queries from the TV, which pointed at the firewall; set the destination zone to Servers |
| 53 | Every non-trusted zone could reach the gateway web page | The zones' default toward the gateway is Allow All, and only zone-to-zone traffic had been reviewed | One block rule per zone for TCP 22, 80, 443; from Servers the request went from answered to timed out |
| 54 | A second-factor QR code showed as colored lines | Probably the browser's fingerprinting protection (inferred) | Typed the secret into the authenticator by hand |
| 55 | The NAS page failed on a phone over the tailnet | The forward was fine (command line and PC browser loaded it). One phone browser sent plain HTTP (cause not identified); the NAS UI does not serve phone browsers | Use the NAS from the PC; removed the forward |
| 56 | The admin forwarder accepted any inbound connection | Its network card had the firewall flag, but no container rules existed, unlike the media node | Enabled the container firewall with Input DROP; a ping that had answered was then lost |
| 57 | A new allow rule would never have matched | It was created below the block rule it was meant to override | Reordered the two rules, then tested both the allowed and blocked source |
| 58 | A static address sat inside the DHCP pool | The pool started at the address later given to the admin forwarder, which also holds a firewall permission | Moved the pool start to `.100` |
| 59 | The new VM had a DHCP address although a static one was planned | The installer configured the network by itself and never asked | Set the static address after install, then check address, DNS and a name lookup |
| 60 | Names stopped resolving after setting the static address | The DNS server line had come from DHCP | Added it to `resolv.conf` and checked that it survived a reboot |
| 61 | Shift and Ctrl did not work in the VM console | Probably the browser or console tab (not verified) | Used keys without modifiers, then ran commands through the guest agent |
| 62 | The document web page timed out from the admin PC | Default-deny between zones and no allow rule yet | Added a rule for that one address and port |
| 63 | Documents stayed down after a reboot | Docker started before the network share had mounted; ordering on the general remote-filesystem target was not enough | Ordered Docker after the share's own mount unit; the next reboot passed |
| 64 | The management tool locked its first-run page | Its one-time setup window ran out | Restarted the container and finished setup straight away |
| 65 | A new VM's firewall file was never written while the app was already running | A multi-line paste carried invisible terminal characters, so the command failed | Wrote the file with a single command and read it back |
| 66 | A new web page would not have loaded | Its gateway rule was saved as Block instead of Allow | Checked the rule list, then changed the action |
| 67 | The push notification topic appeared in a screenshot | The topic had been typed into the server address field, which is shown in clear text | Made a new random topic, moved both senders and the phone to it |
| 68 | A heartbeat token appeared in a screenshot | The warning covered the edit page, but the monitor's main page shows it too | Deleted and recreated the monitor; screenshot only the monitor list |

## Lessons

- Verify against a live source before blaming hardware.
- Review every address field before applying a network change on a device you manage over that network.
- Make setup-time exceptions separate and named, so they are easy to remove.
- Confirm a change by reading the result back, not by trusting that the click worked.
- A text-mode installer may echo what you type, including passwords. Crop screenshots and change anything that was visible.
- Check the install script's own checks (OS release, free space) before pressing Enter on third-party repositories.
- Pin a server's address before anything depends on it; it is cheapest to change while nothing points at it.
- Default-deny the overlay network too: replace the default allow-all with a narrow grant on day one.
- Take a clean-baseline snapshot as soon as a service works.
- Never copy a live SQLite file; use the application's own backup command.
- Keep the decryption key off the machine being backed up (public key on the server, private key on paper).
- Prove the way back in before closing a door: the guest agent was tested before SSH was disabled.
- Test a closed signup with an address that was never invited.
- Do a reboot test while you are present, not during the first power cut.
- Change a credential and its vault entry together: generate it in the vault, paste it into the device, and prove it with a fresh sign-in. Never apply a value typed from memory, and never save an entry for a value that was not applied.
- Keep an old session (or a second way in) open until the new credential is proven in a separate window.
- A timeout rather than a refusal usually means a firewall drop. After any address change, check the rules pinned to the old address.
- Read a setting before stating how it behaves.
- Another vendor's or a sibling model's instructions are not proof for your device; mark them unverified.
- After a recovery, re-test the whole dependent path (here the backup to the NAS), not only the login.
- A physical reset button means anyone with physical access can reset an admin password. Disk encryption is what protects the data in that case.
- Pass a secret as silent input (standard input or `read -rs`), never on a command line, in shell history, or in a screenshot. A terminal echoes pasted text, so click into the target window before pasting and clear the screen afterward.
- Test a tool that needs a terminal with a dummy value before using a real secret.
- Weigh what a protection costs: lockout on the only admin is a worse risk than guessing a long random password.
- The identity provider account is the root of trust: protect it before anything it unlocks.
- Check a folder's own owner, not just its files'; a listing needs hidden entries and the folder line to prove a hardening step.
- Change a product's default credentials and review its shipped default configuration before anything depends on it.
- A socket-activated service needs its socket unit disabled too, or the port stays open.
- Create the allow rule before the test, and check that the zone you pick is the one you mean (similar names exist).
- A device's own DNS setting, or a browser's secure-DNS setting, overrides what DHCP hands out. Read what the client actually uses.
- Name the exact app when several have similar names.
- Measure resource use before sizing a machine for it.
- A firewall rule and a DHCP setting are two separate changes; confirm both by reading what the client actually received.
- An empty query log for a device means its lookups never arrive: look at the firewall before the block lists.
- Check a rule's destination zone as carefully as its source zone.
