## Network Management

<img width="344" height="496" alt="image" src="https://github.com/user-attachments/assets/b9c7953d-b79b-42e4-815a-093c5e33f5f7" />

## LAB STEPS & DELIVERABLES:

1.

#### *Set up web01*

First make sure that `web01` is cabled to LAN.

<img width="458" height="96" alt="Screenshot 2026-02-19 at 2 53 10 PM" src="https://github.com/user-attachments/assets/a5ee7e7d-7094-4a1f-85e6-71e399a921d4" />

Once you've logged in on `web01` run these commands to create a new sudo user and change the hostname:

```
sudo adduser scott
sudo passwd scott
sudo usermod -aG wheel scott
sudo hostnamectl set-hostname web01-scott
```

Then run `nmtui` and set the IP, Gateway, DNS, and domain.
Then after this reboot and login as the new user.

<img width="305" height="175" alt="Screenshot 2026-02-19 at 3 07 18 PM" src="https://github.com/user-attachments/assets/b7fd7f5d-a9f6-4d8b-acf6-5bc23db2934e" />

Next go onto `mgmt01` to create records for the `web01`.

<img width="363" height="46" alt="Screenshot 2026-02-19 at 3 12 51 PM" src="https://github.com/user-attachments/assets/2acac195-17ee-4ae4-af3d-a31a40d224b1" />

<img width="364" height="33" alt="Screenshot 2026-02-19 at 3 13 11 PM" src="https://github.com/user-attachments/assets/724ca059-a8c6-443a-a3f1-b48614604d73" />

2.

#### *Configure fw01's SNMP Service*

Hop on `mgmt01` and open the pfsense firewall in the browser. Then click services and SNMP.

<img width="624" height="313" alt="Screenshot 2026-02-24 at 12 25 22 PM" src="https://github.com/user-attachments/assets/4da9b9dd-3b2f-4f2b-bbc7-604d67f112c5" />

Then make sure it is on LAN.

<img width="349" height="129" alt="Screenshot 2026-02-24 at 12 26 31 PM" src="https://github.com/user-attachments/assets/977c1d90-9dd3-4396-9ef8-e366b94aca04" />

Then click the restart service button.

<img width="86" height="42" alt="Screenshot 2026-02-24 at 12 27 36 PM" src="https://github.com/user-attachments/assets/e204e038-500b-4c9e-b06f-eed44d45da04" />

3.

#### *Configure nmon01*

Add a new network device and cable it to the LAN.

<img width="404" height="32" alt="Screenshot 2026-02-24 at 12 32 21 PM" src="https://github.com/user-attachments/assets/346c84dc-a578-4b7d-bb25-dee6170b60b6" />












