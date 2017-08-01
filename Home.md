## Moodle Plugin-Auto Activate Quiz Attempt Button

### Background and Need
1. In a quiz where the start time is crucial students tend to refresh the page every now and then just to make sure if the attempt is available.
2. This unnecessarily increases the server load, if there are too many such ‘unwanted’ requests.

### Solution
The “Activate Attempt” plugin makes the “Attempt quiz now” button auto-appear at quiz open timing without requiring to refresh the page. This is done by a client side countdown timer (javascript) which is initiated when the page is rendered in the browser. The plugin is implemented as an access-rules plugin overriding the default page renderer.  The page, by default, displays the time remaining (in minutes) to start the quiz, and counts down to the last minute. We have deliberately avoided to display the remaining time in seconds as this too can increase the server load since several students will tend to send a server request the next second the button appears. Whereas, in when displayed in minutes, the requests are likely to be spread over several seconds to a minute.

### Installation
1. Download it into /mod/quiz/accessrule
2. Log in into Moodle
3. A notification will appear stating “Plugins requiring attention”.

![](https://lh6.googleusercontent.com/9B6Gda5sKXevaOH1VU7vBw4jL3ar_z5QRfBoUpUaxVNSGdCgWtkuZCbk061BUP4JLaT_860_XGL2RjcI7WxIMiKyIzOYP1txqBk5WTmaAB0x7Gi-HalgyNiWeFmooHOfCTFNrRV2)
_Fig. 1 - Plugin Installation Notification_


4. Complete the installation by clicking on “Upgrade Moodle database now”,click on continue after the success notification appears on the page.

![](https://lh5.googleusercontent.com/7faPzzEClFlH404-Rg13KGqkMjNjSGXYCoa0bIONUCW3jvMUbr6GUlK9RUiK8kOpu4tQ_2wkHSRRMeGubvbrFkwTGP-hCvZJUE64JWHvPuHLO9LBCWNt2uMjTvUBbhRtTsR53i0n)
_Fig. 2 - Installation Success Notification_

### Usage
If you enable quiz open time in quiz settings, quiz students will no longer have to manually refresh the page in order to get “Attempt Quiz Now” button at the quiz open timing.

![](https://lh6.googleusercontent.com/z5ul069i164ropBRo7L2pLNEigMzMCIkFPjhW3cM2hI1WcfBEA9yrYvdToRf2_r5IDU4KQNISRKkP7rQw5vZtkoSExMf0kBukP5McRRT1_hNdFPin2uv38fNJ1srASyJuTLJ6k3V)
_Fig. 3 - Enabling Quiz Open Time_


![](https://lh6.googleusercontent.com/wwGqpjK0Y-RnTT4KrfbcNW-noWtR7E_OV3UQdE6XxmZQ-JeICdTo0D-Quv4_vXc59pnUbi_F6QmxXQCQtfob4Fo2pyVMe3okkmjH63ojnFWLUOzIQj-dM2VIYrlLWzPZGyvevz9X)
_Fig. 4 - Timer notification if you visit quiz page before quiz open time_


![](https://lh3.googleusercontent.com/tg9Y0uwS2XbGqD-snUs8wSxRR4U3zjKGpsuzVcUec9RP5C6b1oFVMJpi7lJWKQBdxKM5wHAwkfep_vZZsD-0TYIMTUnDrD96vZDXLTCRN0CR2NiQHQc9Y1lCWjX2ff1Fy_LnbasR)
_Fig. 5 - Attempt Quiz Now Button appears without refreshing the page_


