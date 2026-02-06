Huawei Olt Command


#display current-configuration | include rokib106(For User Info)
#display ont info by-sn 485754430312E2A0
#display ont info by-desc username
Onu Delete
#undo service-port port 0/1/12 ont 97
##interface gpon 0/1
##ont delete 13 2

*Vlan Tag*
#config
#display ont autofind all
#interface gpon 0/1 ( Je pon e onu duke seta)
#ont confirm 15(GPON)  sn-auth 48434B54A7B2D81E omci ont-lineprofile-id 11      ont-srvprofile-id 11 desc (UserID)
#quit
#conf
 (Vlan tag command)
#service-port vlan 104 gpon 0/1/15 ont 19(ONT NUMBER) eth 1 multi-service user-vlan untagged

* Pon Modulare Power Check * 
#interface gpon 0/1/14
#display port state 14 (14 number gpon)

* Onu power Check Command *
#interface gpon 0/1
##display ont optical-info 14 4 (14 4 bolte bujai 14 pon er 4 number onu)

* Onu Descration Modify *
# interface gpon 0/1
## ont modify 13 2 desc Rasel (13 number pon 2 number onu description)

* Onu Delete Command *
##interface gpon 0/1 
###ont delete 13 18 (13 number pon 18 seq number) 

* ONU Thake Lan Router MAC CHECK *
## display mac-address port 0/1/13 ont 8

*Onu Port state UP/DOWN*
##interface gpon0/1
##display ont port state 6 59 eth-port all

**Onu Power Check Single& all *
##interface gpon0/1
##display ont optical-info 13 all
##display ont optical-info 13 2 (13 number pon 2number onu power)

* Huawei ONu UpTime Check *
##interface gpon0/1
##display ont info 13 12 (13 number pon 12number onu)

*PON user Check*
##display ont info 0 1 13 all (0 1 broad er 13 number pon)

* ONU Reboot*
##interface gpon 0/1
##ont reset 13 2 (13 number pon 2number onu)

*ONU MAC Modify*
## interface gpon 0/1
##ont modify 13 1 authtype sn-auth [New Mac]
## interface gpon 0/1
##display ont info 5 21



BDCOM EPON and GPON OLT Command List
EPON
1. All link (up or down) -- show interface brief 
2. show epon onu-information interface ePON (number) 
3. All user active -- show epon active-onu interface ePON (number) 
4. All user inactive -- show epon inactive-onu interface ePON (number) 
5. Single user onu reboot -- epon reboot onu interface ePON (number) 
6. Single user onu power -- show epon interface ePON (number) onu cte optical-transceiver-diagnosis 
7. All user's onu power -- show epon onu-ctc-optical-transceiver-diagnosis interface ePON (number) 
       show epon optical-transceiver-diagnosis interface epON 0/5
GPON
1. All link (up or down) -- show interface brief 
2. All user information-- show gpon onu-information interface gPON (number) 
3.  All user active -- show gpon active-onu interface gPON (number) 
4.  All user inactive -- show gpon inactive-onu interface gPON (number) 
5.  Single user onu reboot  -- gpon reboot onu interface gPON (number) 
6.  Single user onu power -- show gpon interface gpON (number) onu optical-transceiver-diagnosis 
7.  All user's onu power -- show gpon onu-optical-transceiver-diagnosis interface gpON (number) 

ONU Delete
EPON
X_OLT> enable
X_OLT# config
X_OLT#interface epon 0/1
X_OLT#no epon bind-onu sequence 3(onu serial Number)

ONU Tag
EPON
Config
interface EPON0/4:9
epon onu description akash142
epon onu port 1 ctc vlan mode tag 147
epon onu port 1 ctc loopback detect
epon onu port 1 ctc notify loopback

X_OLT> enable
X_OLT# config
X_OLT_config# interface ePON (number)
X_OLT_config_(number)# epon onu description (user_name)
X_OLT_config_(number)# epon onu port 1 ctc vlan mode tag (number)
X_OLT_config_(number)# epon onu port 1 ctc loopback detect
X_OLT_config_(number)# epon onu port 1 ctc notify loopback
GPON
interface GPON0/3:110
gpon onu description noor2
gpon onu uni 1 vlan-profile 723

X OLT> enable
X_OLT# config
X_OLT_config# interface ePON (number)
X_OLI_config_(number)# no epon bind-onu sequence (number)
X_OLT> enable
X_OLT# config
X_OLT_config# interface gpON (number)
X-OLT_config_gpon(number)# gpon onu uni 1 vlan-profile (Id)
X_OLT_config_gpon(number)# gpon onu loopback-detect
protocol private
X_OLT_config_gpon(number)# gpon onu uni 1 loopback-detect
ONU Delete/MAC Free 
enable
Didar-OLT#config

Didar-OLT_config#interface epON 0/3

Didar-OLT_config_epON0/3#no epon bind-onu sequence 10

Didar-OLT_config_epON0/3#exit
Didar-OLT_config_epON0/3#write all






