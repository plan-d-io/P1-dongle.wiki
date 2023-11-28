**Previous:** [Dongle configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-dongle-configuration)  

The P1-dongle has native support for [EnergyID](https://www.energyid.eu/en/), an open and cooperative platform allowing you to gather energy data from different devices and platforms (digital meter, solar inverter, home battery, ...) in one place and link it to the services of your choosing. Depending on your subscription, data can be stored from a daily interval up to 5 minutes resolution.

> EnergyID is a [cooperative organisation with a social purpose](https://www.energyid.eu/en/about-us/), developing accessible and inclusive tools to help accelerate the energy transition. Please be sure to take a minute to read about their goals and, if possible, support them.

## Enabling the EnergieID integration
1. Open the EnergieID tab, check the `Use EnergieID' box
2. Copy or write down the alphanumeric `Claim code`
3. Make sure you have completed the other required configuration (at least WiFi credentials) and reboot the dongle by clicking the `Reboot` button
> The dongle will now reboot, connect to your WiFi and register itself with EnergieID
4. Create your [free EnergyID account](https://identity.energyid.eu/account/register). After logging in, create a new 'record' by following the provided steps on their site.
5. On your record, in the lower left corner, click on `Apps`. Look for the [Plan-D app](https://app.energyid.eu/integrations/plan-d).
6. Activate the app and add it to your record. Under `Code`, fill in the claim code of your dongle.
> You have 24 hours to fulfill this step. Otherwise, the claim code will become invalid and you have to factory reset your dongle.
7. After 1 to 20 minutes, the P1-dongle will start uploading data to your EnergyID record. The relevant sensors and data points get generated automatically.
