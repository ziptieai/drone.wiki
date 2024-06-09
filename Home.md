ZiptieAI provides a lot of detailed instructions (shows you what I did) and conceptual guidance for building AI drones. ZiptieAI is a work-in-progress (WIP) that I started 6 months ago. 

In particular, for first time drone builders, ZiptieAI provides detailed step-by-step hands-on instructions to
- Build/fly your first drones (a small FPV drone and then a larger AI drone)
- Add AI to the larger drone

<!-- 
*One of the main goals ZiptieAI is to avoid [the rabbit holes of getting started with drones](https://www.youtube.com/watch?v=YFUZN3QIwJ0). Note that the linked youtube is fun to watch, and provides a lot of great general advice. But it provides no detailed documentation, no specific path to take (typical of youtube videos), and the last 2/3 is about racing. When you really start to build/fly, you don't need entertaining videos (especially about racing), but rather dry straight-to-the-point step-by-step guidance that enables you to get into the air ASAP. That is truly exciting. That is ZiptieAI (WIP).*  -->

<!-- (note the link to [Radiomaster TX16S Beginner's How To Series](https://www.youtube.com/playlist?list=PL1fGEpsCNIpYLt6lJq8HiRf6XE5-t0mST)) -->

The following is a quick intro to ZiptieAI and this wiki: 

<!-- - [The ZiptieAI project](The-ZiptieAI-project) -->
- [Project sites](Project-sites)
- **[Wiki organization](Wiki-organization)** *(reorg'd 24.0607.. after 6 months of working on this project, I think I finally got the core conceptual wiki structure right).*
- [Why ZiptieAI?](Why-ZiptieAI)
  - [Chinese brand components](Chinese-brand-components)
- [Why the name ZiptieAI?](Why-the-name-ZiptieAI)

*I keep rearranging the Git topics. And renaming Git pages is a bit complicated. So you may notice page headings that dont match the right column "TOC". I'll fix this later.*

<br><br>

----------

<br>

# Latest progress

<br>

## 24.0609 Object detection using Jetson Nano + logitech 920s camera

person detected at 22 fps :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/77eb8622-2d47-4f93-9652-c988c5d81521)



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9348a6f5-6869-4dd5-bff1-e69589abc498)

[step by step doc (my test)](https://docs.google.com/document/d/1ElHSIn1wKxLFrstDzSmmiO_sTtMrIPCT/edit?usp=drive_link)


<br>

## 24.0609 Switching pixhawk flight modes via pymavlink program on JNano

[Test document](https://docs.google.com/document/d/1ccjOOJCxbzmLXJ7gts9NyyDBL8HMHLHP)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/82602433-cd47-461a-a498-783aba80b1ed)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6cf35bdb-e3a2-4c54-ab70-80414b060cad)



Switch between RTL and land works.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ae8d9e01-d149-4da6-86cf-f889f38e8f57)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/288f2aab-9a38-4558-8a77-b2417bd0a044)

Now need to 
- 1 add 920s camera to jnano (did this before).. or picam? (920s is usb connection.. simpler, good quality, but at distance?)
- 2 Add obj recog to Jnano (did this months ago)
- 3 Figure out how to power Jnano (own battery or split from drone battery?)
- 4 start up procedure

then plan to test (very simple test)
- 0 HITL test? (jmavsim... done this before)
- 1 copter flies simple mission.
- 2 I walk in front of camera, jnano recognizes me, and commands copter to land

mavlink links
  - https://mavlink.io/en/mavgen_python/
  - https://mavlink.io/en/messages/common.html

do with mavsdk in future?
  - https://mavsdk.mavlink.io/main/en/python/quickstart.html

<br>


## 24.0607 [Flawless first mission flight test for PX4 X500](2a.3-Pix-PX4-mission-test-flight)

Strange feeling after all the problems with the FPV drone :) .

[docx](https://docs.google.com/document/d/1QTMzZgpjy6Z1K_9o4BfTpAAmx3s8Xwc5)

[Video of mission plan flight (I flicked a switched and the copter did the rest by itself](https://drive.google.com/file/d/1wAwOtslBJI40Zr1tmWk_j1v63eGQvKlD/view?usp=drive_link)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2b686d16-a422-432c-9c2d-46a3fc447074)


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/746be019-72d3-43f6-b76b-e727f3a1828d)

<br>


## 24.0606 [Flawless (no crashes) maiden flight for PX4 X500](https://github.com/terrytaylorbonn/auxdrone/wiki/2a.2-Pix-PX4-second-outdoor-flight)

Making stupid mistakes with cheap FPV and then training on Liftoff simulator paid off. :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/40954d33-1657-4e7e-956b-e18590594016)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f87da154-ee0e-48d0-b332-2e70bc4d6bf3)



[Video of loiter/hold + land in wind](https://drive.google.com/file/d/1vpM2oIKN95tgz7lNovNeswSDh1VA4rpL).



<br>


## 24.0606 [New wiki page about how to setup PI5/JNano for PX4 X500](https://github.com/terrytaylorbonn/auxdrone/wiki/6-Platform-3-Pixhawk6c-PX4-with-AI)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5a41dfc8-a29f-4e2e-9dfa-f6ac70f54f38)


<br>


## 24.0605 Pixhawk 6c drone (not touched in a month) still works :)


this works:
- motor test spin 
- take outside and get a gps lock
- rc inputs

See 
- [video](https://drive.google.com/file/d/1CiRPCQmWWr9ziAMhTEcSMKGtPXCD-MHB)
- 4b.5-11_config_pix_px4_(mine-works+mads)_v04_24.0505_0516_0605.docx @ [Gdrive](https://drive.google.com/drive/folders/104pkLrftQQUlhyl-oLAbFuMGUx39IbgD).


seems like everything need for test flight. but..
- but need to add legs.


rain today.. first attempt flight maybe tomorrow.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a02b5ad9-8074-4f81-bc7c-bf04bf1ce2ec)


 




<br>



## 24.0605 FPV drone is shot

tested this morning.. one motor messed up, flipped over and hit (wet) dirt. This will take some time to fix. time to switch to Pixhawk 6c drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d8f6c91-96f4-4ae6-8140-aab09d987aae)


<br>


## 24.0604 The laughably bad quality of the INAV mission implementation


[1a.5 Flight 5 (missions / flight modes)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.5-SBee-INAV-tuning-missions)


<br>


## 24.0604 Simulation with Liftoff

Click [Simulation video](https://drive.google.com/file/d/13xic4ta1rnqPwMTtw8K4Uwj2XosschiF/view?usp=drive_link) to see how I recommend to any beginner to train on Liftoff simulator.  For more info see [FPV simulators](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-simulators).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ab593f49-7e18-4b96-9e02-00038e9cfe52)


<br>


## 24.0603 drone flies good (phone [video of last part of RTH](https://drive.google.com/file/d/1uZPRV3h2o5oAtxDXFydky_33LaWY2Nqc/view?usp=drive_link)): Failsafe, Angle and RTH modes work

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4b8d1b96-9069-4f5c-857c-49f8d7ad2e67)


*Training with the simulator + working angle mode made it much more relaxing flying (under control)*.

MODES tested:
- 1 Beep OK
- 2 Failsafe (land) OK
- 3 Nav poshold.. seemed to start rocketing into space again.. FAILED?
- 4 NAV RTH (return to home) OK
- 5 Angle OK (Great)
- 6 Nav WP (waypoints, mission) TOMORROW.. not enough battery and gps blinking strange... will try mission tomorrow.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ff25d73-2c25-4564-8107-8f07886ba782)

VTX tx wire came loose.. cheap wires (SBEE wires)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/70788c9c-1f51-4a98-9ff9-18b45c12db33)



<br>


## 24.0603 speedybee junk vtx

[1a.3d SBee VTX tests 24.0603](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3d-SBee-VTX-tests)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3e459e51-96b2-4f98-9841-df58e736c03f)


<br>


## 24.0602 was able to set zeus vtx band/channels using rc (1) switch, (2) lua, (3) sticks

[1a.3b-Smart-audio#setting-levels-band--works-240602-using-tx12-lua-and-switch](1a.3b-Smart-audio#setting-levels-band--works-240602-using-tx12-lua-and-switch)

switch 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ac529b64-d3dd-41c3-902a-1eb6ff3fa4f3)

lua 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a59d0d77-134b-4423-a625-15d4a493620c)  

sticks 

[1a.3c VTX control in OSD](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3c-VTX-control-OSD)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6f32005a-aa27-47d0-a29f-1720511be211)


<br>


## 24.0602 Added a new part to this wiki: [X Special projects](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-X-Special-projects) 24.0602

Right now only contains 2 sections:
- [X.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth). The idea is to have a drone that makes no wireless comm emissions.
- [X.2 ESP32 Radar](https://github.com/terrytaylorbonn/auxdrone/wiki/X.2-ESP32-Radar). Not sure about this.. Just discovered today. Seems to be a way to discover those (uavs) around you if they have the same equipment? Or is it like real radar?

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/62ade22b-cc82-4826-97c5-1bca431940b4)

<br>


## 24.0601 Cheapo VTX works! (I bought it to verify my SBee VTX failed) 

[1a.3 Flight 3 (video)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3-SBee-INAV-video)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/579eb0b3-c1e0-4e44-8fde-1325fff93ac6)




<br>


## 24.0601 Getting ready to test [INAV mission flight](1a.5-SBee-INAV-tuning-missions) (not this weekend... bad weather)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/11f6dce8-3e2f-4377-bab7-14790fc7960d)



<br>


## 24.0601 I finally started honing drone flying skills on a simulator

Liftoff was $20 very well spent. See [FPV-simulators](FPV-simulators).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4ebbf6fb-30fe-4e08-a60c-54902ff37e22)

<br>


## 24.0531 [INAV xplane HITL only works for plane (not copter)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.5-SBee-INAV-tuning-missions#inav-xplane-hitl-only-works-for-plane-not-copter)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0fb40f4-f77f-4c87-89b9-009c11976602)




<br>


## 24.0531

[Why INAV climbs rapidly in Altitude Hold mode?](https://www.youtube.com/watch?v=aE5oVbBtlig). This video explains why in one of my first flights when I took off the copter shot up into the sky, straight up?? There is an error in the flight algorigthms in INAV?

<br>


## 24.0530 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1924a6a1-72c0-4a71-8b00-2fce9554848c)



<br>


## 24.0529 successful several-minute flights, several crashes, copter still works

([details](1a.4-SBee-INAV-carbon-frame))

i am starting to appreciate how flying an FPV is like learning to drive a car. when i first learned to drive, i could not keep the car going straight, was constantly correctly the steering wheel. braking was a challenge. i hated it... moving a ton of steel down the road at 100 km/h was not fun. but after a while you subconciously learn to make inputs that smooth out movements. 

same with flying a drone. except
- you are in air (more complex)
- crashing wont kill you (if the copter does not crash into you)

crashed several times.. battery thrown off, 2-3 zipties broken that held it in place. but the copter still works. impressive. 
today was the first day i could hold it in the air for a few minutes and move around.. just now starting to get used to the sticks.
just like when i first started drive a car.
**i have now learned respect for the skills of good copter pilots**. 
amazing that these aspects for first pilots are never discussed by the experts.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/21f85b35-6df2-411c-a9aa-84973d5a7a9e)







<br>


## 24.0527 Ready for flight test with new carbon frame 

(I added a piece of plywood down the middle to mount the GPS and RX on (so that its not so crowded).  For [flight 2 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.8-Flight-2).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ea53364-9088-431a-b7f0-5e1a90907310)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0764112e-a02f-43c4-8619-0e478a27d51e)  

<br>


## 24.0524 First fairly useful version of the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) posted.

<br>


## 24.0521 Added my first tech overview (*[7a Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes)*). 

These tech overviews will explain tech concepts behind major copter subsystems that the experts never explain (or problems/issues they conveniently ignore when telling you how easy things are).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b54aec24-4921-4b40-bad8-5a67ea101687)


<br>


## 24.0520 SBee/INAV first (outdoor, untethered) flight is a success! 

See [4a.5 Flight 1 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.5-Flight-1).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ac5360f-5de3-401d-8801-923d66735d40)   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ee90344f-b6bf-4f55-9fdc-da8352043af2)
 
<br>


## 24.0515 Created page [Part 7 Config files](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Config-files). 

Describes types of config files that will be stored on the [gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05). These files are the critical result of configurations, but for some reason the experts rarely talk about them. File types include .hex, .bin, .yml, .etx, .txt.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7442baf9-9b35-4523-8999-0c9f1ba05cd9)


<br>


## 24.0514 Updated [The AI part](https://github.com/terrytaylorbonn/auxdrone/wiki/The-AI-part) 

with a unique definition of AI for the the ZiptieAI project.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f598ae27-feb7-4402-b15e-c8223ab903b0)

<br>


## 24.05 Started to build/modify/understand the messaging chain for PX4 drone 

(goal is, among other things, "stealth" drone (all comms over wire, no wireless xmissions... see [5.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth))):
- *24.0511 Built edgtx (rc firmware). Goal is to understand how RC comms with FC (via Rx). See [5.5 PA5 RxTx dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.5-TxRx-dev)*.
- *24.0505 Ran my first px4 mod. Tested on Pixhawk 6c. See [5.2 FC FW dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-FC-firmware-dev).*
- *24.05 Built PX4 (firmware). Tested on Pixhawk 6c. See [4b.4 PB4 Firmware build](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.4-Firmware-build-6c)*.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5b9e4f1b-162b-420c-9389-2e73ede69d62)

<br>


## 24.04-05 Built and kitchen flight tested my 2 test platforms:
- *24.0507 Installed INAV on SpeedyBee F405 and completed "kitchen table flight test". See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*

- *24.0415 Installed Betaflight (BF) on SpeedyBee F405 and completed "kitchen table flight test" (my very first build). See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c9cd3113-1937-4e86-96af-f959df6ae49e)

- *24.0422 Installed PX4 on Pixhawk 6c and completed "kitchen table flight test". See [4b.5 Pixhawk 6c config](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.5-Pixhawk-6c-config).*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5edb83ca-52c7-4f23-99f4-18741ee2286c)







