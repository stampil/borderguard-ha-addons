# Home Assistant Add-on: Borderguard

This add-on joins Home Assistant to your company's Borderguard network, as a server: the members of its tunnels reach Home Assistant through them, and VPN Manager sets it up afterwards.

It is a first version, not yet tried on Home Assistant OS.

## Installation

1. Add this repository to Home Assistant, then install the add-on "Borderguard".
2. In VPN Manager, open the page Users and choose to add a server. The window "Enroll a server" opens: take its tab "With installation", choice "Immediate installation". It shows a command:

   `curl -fsSL <link> | sh -s -- --code <code>`

3. In the options of the add-on, set `install_script_url` to the `<link>`, and `enrollment_code` to the `<code>`.
4. Start the add-on. The server then appears in the page Users of VPN Manager.

The code is valid ten minutes and works once: once the add-on is enrolled, the option `enrollment_code` can be emptied.

## Configuration

### Option: `install_script_url`

The link of the installation script, as VPN Manager shows it between `curl -fsSL` and `|`. At each start, the add-on downloads the client from it, so that it is the newest the registrar offers. The link holds the key of your company: keep it private.

### Option: `enrollment_code`

The code of 8 characters (XXXX-XXXX) that VPN Manager gives to enroll one server. It is only used when this machine is not enrolled yet.

### Option: `name`

The name this server takes in VPN Manager (default `homeassistant`): letters, digits and dashes.

## Settings

Once enrolled, the settings of this server are set from VPN Manager: tunnels, networks it shares, exit node, updates.
