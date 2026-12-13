# Factory Sim Siemens S7 (OPC UA) Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **Siemens S7 PLCs (S7comm + OPC UA)**
simulator (`s7-siemens`), which is [Part 1, Factory Sim Siemens S7 (OPC UA)](https://marketplace.fuuz.com/apps/factory-sim-siemens-s7-opc-ua) and runs in Docker on your own computer.

Siemens S7-1500, S7-1200 and S7-300 CPUs on S7comm, with the CPU's OPC UA server. Connect to Siemens PLCs with an S7 driver or over OPC UA.

The package adds 1 device, 24 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim Siemens S7 (OPC UA)](https://marketplace.fuuz.com/apps/factory-sim-siemens-s7-opc-ua): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Siemens S7 (OPC UA)@1.1.2.fuuz](Plant%20Sim%20Siemens%20S7%20(OPC%20UA)@1.1.2.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **Siemens S7 Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsS7Opcua
- Screens: Plant Sim Siemens S7 Dashboard
- Routes: Siemens S7 Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsS7OpcuaLive
- Roles: Plant Simulators
- Device subscriptions: 24

Version 1.1.2. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
