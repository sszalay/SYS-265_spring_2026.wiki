## Network Management

<img width="344" height="496" alt="image" src="https://github.com/user-attachments/assets/b9c7953d-b79b-42e4-815a-093c5e33f5f7" />

## LAB STEPS & DELIVERABLES:

1.

#### *Set up web01*

First make sure that `web01` is cabled to LAN.

<img width="458" height="96" alt="Screenshot 2026-02-19 at 2 53 10 PM" src="https://github.com/user-attachments/assets/a5ee7e7d-7094-4a1f-85e6-71e399a921d4" />

2.

Once you've logged in on `web01` run these commands to create a new sudo user and change the hostname:

```
sudo adduser scott
sudo passwd scott
sudo usermod -aG wheel scott
sudo hostnamectl set-hostname web01-scott
```

Then run `nmtui` and set the IP, Gateway, DNS, and domain.

<img width="305" height="175" alt="Screenshot 2026-02-19 at 3 07 18 PM" src="https://github.com/user-attachments/assets/b7fd7f5d-a9f6-4d8b-acf6-5bc23db2934e" />

Then after this reboot and login as the new user.

3.











