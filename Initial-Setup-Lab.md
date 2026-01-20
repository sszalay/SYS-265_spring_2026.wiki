## Initial Setup Lab

<img width="344" height="496" alt="{969AD03B-3FE0-4BB1-B597-90213F4CBE13}" src="https://github.com/user-attachments/assets/f898d75a-4257-4e72-a4e2-1afaef9533f6" />

## LAB STEPS & DELIVERABLES:

1.

Add a new network device to `fw01` and make sure you have one for the `WAN` and the `LAN`

<img width="677" height="309" alt="{B7AD5315-C895-438F-9FE6-8FB068BDD1F1}" src="https://github.com/user-attachments/assets/2527ed4c-2bed-4ece-bee0-b444f13b68d4" />

2.

First on `fw01` make sure the interfaces are assigned correctly.

<img width="1044" height="213" alt="Screenshot 2026-01-19 at 3 41 21 PM" src="https://github.com/user-attachments/assets/38be4223-fdc1-401b-9aa4-2db37e7b34bb" />

3.

Set interfaces IPs and set the WAN interface to your assigned WAN IP.

<img width="333" height="299" alt="Screenshot 2026-01-19 at 3 43 36 PM" src="https://github.com/user-attachments/assets/16360e6c-ccde-4e78-b31c-d06aa87b8d68" />

4.

Don't forget to add the upstream gateway while doing the WAN interface.

<img width="1038" height="126" alt="Screenshot 2026-01-19 at 3 45 33 PM" src="https://github.com/user-attachments/assets/58287a90-8944-46ed-87b9-55273488bb25" />

5.

Next set LAN interface to `10.0.5.2`

<img width="1033" height="73" alt="Screenshot 2026-01-19 at 3 46 12 PM" src="https://github.com/user-attachments/assets/49a2d11c-e811-4419-b9e9-f9d51dcb70e9" />

6.

Now the `fw01` interfaces should look like this:

<img width="891" height="81" alt="Screenshot 2026-01-19 at 3 46 39 PM" src="https://github.com/user-attachments/assets/1b5bafc8-4214-4d94-8ff4-a42852bdda64" />

7.

To test that everything is setup correctly on `fw01` select shell and run:

```
ping 8.8.8.8
```
<img width="1033" height="160" alt="Screenshot 2026-01-19 at 3 49 09 PM" src="https://github.com/user-attachments/assets/610c2202-9c86-4a85-b286-da3f32895e15" />

8.

Now we switch to working on `wks01`. First add a network device connected to **LAN**.

<img width="549" height="47" alt="Screenshot 2026-01-19 at 3 54 18 PM" src="https://github.com/user-attachments/assets/e2ed1817-b111-4fc6-b8d5-5bf35792ae94" />

9.

Change the host name to be `wks01-scott`

<img width="239" height="169" alt="Screenshot 2026-01-19 at 3 59 18 PM" src="https://github.com/user-attachments/assets/82eede34-ec09-4762-8ce5-8bd16e33e167" />

10.

Set `wks01` IP, Subnet Mask, and Default Gateway.

<img width="252" height="310" alt="Screenshot 2026-01-19 at 4 01 53 PM" src="https://github.com/user-attachments/assets/1a0dbfda-d63c-4410-baf1-4a9733474db9" />

11.

Next we need a new Named Local Admin so search `lusrmgr.msc` and open it.

<img width="284" height="77" alt="Screenshot 2026-01-19 at 4 06 28 PM" src="https://github.com/user-attachments/assets/4592d7da-eb2a-4faa-bd77-0ce8a8b09ba3" />

12.

After making a new user and saving the pasword somewhere. Open that user in properties and the user to `Administrators`. After this you can reboot an log in as that new user.

<img width="561" height="329" alt="Screenshot 2026-01-19 at 4 09 27 PM" src="https://github.com/user-attachments/assets/522a34fb-4ccd-407d-a651-c773f350ed37" />

13.

After logging back in open a web browser and type in `10.0.5.2` and login with `admin/pfsense`.

<img width="526" height="415" alt="Screenshot 2026-01-19 at 4 18 54 PM" src="https://github.com/user-attachments/assets/0bf9d780-cd98-4b8b-82a2-ec39d9b113f7" />

14.

Follow the FW wizard and make the following changes:

```
hostname:fw01-yourfirstname
Domain: yourfirstname.local
Primary DNS Server 8.8.8.8
Uncheck block RFC1918 Private Networks (Step 4)
If you change the password, take steps to remember it
```

15.

Once done with that make sure you can ping `10.0.5.2` and `google.com`.

<img width="540" height="490" alt="Screenshot 2026-01-19 at 4 24 23 PM" src="https://github.com/user-attachments/assets/ea4eab6f-5db8-4ac7-bedf-1e9725e1b566" />

16.

Next we are working on `ad01`. First edit the network device so that it is on LAN.

<img width="549" height="35" alt="Screenshot 2026-01-19 at 4 25 53 PM" src="https://github.com/user-attachments/assets/26f4508d-4d30-47a0-98e9-c0fadbb2c5ab" />

17.

Once were in run `sconfig` and configure these settings:

```
IP:  10.0.5.5
Netmask: 255.255.255.0
Gateway: 10.0.5.2
Preferred DNS: 10.0.5.2
Computer Name:  ad01-yourname
Manual Windows Update
```

18.

After the reboot and invoke Powershell. Then run:

```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
Then run this after:

```
Install-ADDSForest -DomainName scott.local
```

19.

Now were working on `mgmt01`. First add a network device and make it on the LAN.

<img width="606" height="30" alt="Screenshot 2026-01-19 at 4 52 01 PM" src="https://github.com/user-attachments/assets/e8787e4d-d9da-4444-90a5-36fd5768ab8c" />

20.

Once were in `mgmt01` open up `sconfig` and change these settings:

```
Make updates manual
MGMT01 should have the IP address of 10.0.5.10
gateway of 10.0.5.2
DNS should be set to the IP of the new DNS server
Hostname should be mgmt01-firstname
Join it to your domain
```

21.

When joining `mgmt01-scott` to the domain you need Domain Admin creds I used:

```
Administrator
ad01-scott
```

22.

When logging back into `mgmt01-scott` it should look like this. And again Domain Admin creds.

<img width="474" height="126" alt="Screenshot 2026-01-19 at 5 12 31 PM" src="https://github.com/user-attachments/assets/63d1648f-4dc7-470f-9585-7159562b41c5" />

23.

Next go to `Manage > Add Roles & Features`

<img width="205" height="61" alt="Screenshot 2026-01-19 at 5 13 57 PM" src="https://github.com/user-attachments/assets/f772ee81-67ee-4bcf-9f2f-afa57807715b" />

Then under `Features` check these boxes:

<img width="466" height="309" alt="Screenshot 2026-01-19 at 6 13 49 PM" src="https://github.com/user-attachments/assets/1b15bc41-50b1-413f-a740-3f84fd327180" />

24.

Go to `Manage > Add Servers` then find `ad01-scott` and add it.

<img width="636" height="488" alt="Screenshot 2026-01-19 at 5 22 22 PM" src="https://github.com/user-attachments/assets/676114ff-446b-4394-b556-ed8bd5f6079e" />

25.

Next in `Active Directory Users and Computers` we are going to create 2 new users:

<img width="407" height="342" alt="Screenshot 2026-01-19 at 6 15 17 PM" src="https://github.com/user-attachments/assets/ebc6a52f-7a3f-438b-bc13-0afd87af95d1" />

Add this one to Domain Admins group:

<img width="420" height="357" alt="Screenshot 2026-01-19 at 6 18 19 PM" src="https://github.com/user-attachments/assets/a39a346f-e628-4273-85fe-c62b184903e8" />

<img width="270" height="62" alt="Screenshot 2026-01-19 at 6 20 16 PM" src="https://github.com/user-attachments/assets/c3a7f14d-bd49-4ea4-a4d9-b9c3895ab262" />

26.

Now open `DNS Manager`. We need to make both A and PTR records for everything.

First make a new Zone for Reverse Lookup:

<img width="485" height="179" alt="Screenshot 2026-01-19 at 6 21 57 PM" src="https://github.com/user-attachments/assets/b1dc120e-3d0f-4785-ad14-61ca62cb4271" />

Heres my reverse lookup zone after making the PTR records:

<img width="429" height="100" alt="Screenshot 2026-01-19 at 6 25 21 PM" src="https://github.com/user-attachments/assets/5e2505cb-92ef-4626-9e8d-7efee789acf3" />

27.

Now go back on `wks01` to join it to the domain with the Named Domain User. If you get an error that says the ADDS could not be contacted go make sure that `wks01` DNS is pointing to `ad01-scott`.

<img width="446" height="357" alt="Screenshot 2026-01-19 at 6 47 54 PM" src="https://github.com/user-attachments/assets/b57a22be-4670-4f8b-bac2-dac1d9ccc62a" />

28.

### Deliverable 1:

```
Get-ADComputer -Filter *
```

<img width="571" height="561" alt="Screenshot 2026-01-19 at 6 54 26 PM" src="https://github.com/user-attachments/assets/09802d93-42ad-4336-938e-6243f3894eff" />

### Deliverable 2:

```
Get-ADUser -filter 'Name -like "scot*"' -Properties MemberOf
```

<img width="701" height="532" alt="Screenshot 2026-01-19 at 6 56 46 PM" src="https://github.com/user-attachments/assets/65dc358c-1462-4483-9f64-1def424cf5c3" />

### Deliverable 3:

```
Get-DnsServerClientAddress
```

<img width="783" height="277" alt="Screenshot 2026-01-19 at 6 58 41 PM" src="https://github.com/user-attachments/assets/f323c58b-c3a2-40fb-81b8-c673e0718f6f" />

```
Get-DnsServerResourceRecord -ZoneName scott.local -ComputerName ad01-scott -RRType A
```

<img width="880" height="293" alt="Screenshot 2026-01-19 at 7 00 26 PM" src="https://github.com/user-attachments/assets/30f70322-fb94-4465-a1a2-7f645c7530d0" />

### Deliverable 4:

```
Test-NetConnection champlain.edu -TraceRoute -Hops 3
```

<img width="765" height="343" alt="Screenshot 2026-01-19 at 7 03 34 PM" src="https://github.com/user-attachments/assets/db97df09-4720-47c4-b781-2b35817fdf5e" />

### Deliverable 5:

```
Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-scott -RRType PTR
```

<img width="907" height="224" alt="Screenshot 2026-01-19 at 7 11 17 PM" src="https://github.com/user-attachments/assets/72a9ab26-d6a7-46bc-b258-e170d1f2fcb8" />
