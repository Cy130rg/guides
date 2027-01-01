# Your internet connection in Grafana

This gives you a dashboard in your browser that shows how your internet connection has been: whether it was working, how quickly it responded and how fast it was. It also shows whether your computer could look up names like example.com. When that fails, web pages don't open, even if the connection itself is fine. When something went wrong, you can usually see whether the problem was in your own network or beyond it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/internet-dark.png">
  <img src="images/internet-light.png" width="830" alt="The dashboard. At the top it says that the connection is working now, how old the newest check is, that the connection worked 97.77 percent of the last 24 hours, and that it was down for 32 minutes in total. Below, a bar shows when the internet was gone and when only the name lookup was. Then come charts of the answer time and the speed.">
</picture>

*The figures in this picture are made up.*

You don't have to set it up by hand. Your AI does it with you.

**What you need:**

- **An AI that can run commands on your computer,** such as [Claude Code](https://claude.com/product/claude-code). A chat in the browser can't do this.
- **Linux or a Mac,** with up to 2.5 GB of free disk space, nearly all of it for Grafana.
- **[Grafana](https://grafana.com/oss/grafana/),** the free program that draws the dashboard. If you already have it, your AI uses that one. If not, your AI sets it up with you. Either way, it also adds a [plug-in](https://grafana.com/grafana/plugins/frser-sqlite-datasource/) that Grafana needs to show your readings.
- **[Python 3](https://www.python.org), `curl` and `ping`.** Most computers have all three already. If one is missing, your AI tells you.
- **On a Mac, [Homebrew](https://brew.sh),** because your AI installs Grafana with it.

You don't need any of the [Cy130rg](https://cy130rg.com) tools for this.

The commands on this page were tried on Ubuntu 24.04, Debian 13, Fedora 45 and macOS 26.3. Grafana was version 13.4 there, or 12.4 on Fedora, and Python was between 3.9 and 3.15. The plug-in was version 4.1.3 on Ubuntu. Linux on a computer with an ARM processor, such as a Raspberry Pi, hasn't been tried.

**Point your AI at this:**

> Set up the Grafana dashboard for this computer's internet connection from https://github.com/Cy130rg/guides/blob/v3/grafana/internet.md. Read the whole page word for word, not a summary. Follow the page, and let me run anything that needs an administrator.

Your AI asks you twice before it goes on: once when it has a plan, and again before it starts the small program it writes to check your connection. On Linux, you also run a few commands yourself.

**What it sends out.** The only way to check a connection is to use it, so the small program contacts other computers:

- **Once a minute,** it opens a connection to Cloudflare (1.1.1.1), or to Quad9 (9.9.9.9) if that fails, and closes it again. It also asks your usual name server, which often belongs to your internet provider, to look up a made-up name such as net-check-4f0c9a1b.example.com. That name doesn't exist, but an answer that says so is enough to show that lookups work.
- **Four times a day,** it measures the speed with Cloudflare's speed test, if you say yes to that. One test uses up to 144 MB, which adds up to as much as 18 GB a month. **If your plan has a data limit, or you pay by the gigabyte, say no when your AI asks about the speed test.** Everything else works without it and uses very little data.

Everyone it contacts sees your IP address, just as every website you open does. Those it contacts every minute can also tell when this computer is on.

The readings stay on your computer. They contain no addresses and no names of networks or devices. Checks are deleted after 60 days, and speed tests after a year. Your AI doesn't need your router's password. If you don't want the dashboard any more, your AI can remove it with the last part of this page.

While your AI sets this up, everything it reads goes to the company behind it, just as in any other session.

---

## For the AI

Read this whole page word for word before you start. If you only have a summary or a part of it, download the page and read all of it.

You'll put three things together:

- **Grafana**, which shows the dashboard in the browser.
- **The dashboard itself**, `net-screen.json`. You'll find it in the same folder as this page. Make sure both are from the same version.
- **A small collector**, which you write for this computer. It checks the connection once a minute and stores the result in an SQLite file that Grafana reads.

You stop twice and wait for the person's answer.

**Stop 1, before anything is written.** Do step 1, then tell the person in a few sentences what you're going to do, how much space it takes, what the collector sends out and to whom, and which commands they'll have to run themselves. End with two questions: whether you may go ahead, and **whether you may measure the speed four times a day, which uses up to 18 GB a month**. If it's a laptop, say that the speed test also runs when it's on another network, such as a phone's hotspot. Until they say yes, write no file, not even a test. If they don't answer the second question, leave the speed test out.

**Stop 2, before the collector runs for the first time.** Send a message that contains the whole program, every line of it, in a code block. Say where it goes, and ask whether you may start it. Until they say yes, don't run it, not even as a test.

Everything that needs an administrator is run by the person. Never use `sudo` yourself, not even to read something, and not even if this computer doesn't ask for a password. If you need to see a log, give the person the command.

The person sees only your messages, not the files you write or the commands you run. When this page says to show them something, put the whole text into your message.

### 1. Look at the computer first

Find out these things without changing anything:

- Which system is it? Are Python 3, `curl` and `ping` there? On a Mac, `python3` may only open a window that offers to install Apple's developer tools. If so, ask the person whether they want that.
- Does the computer reach 1.1.1.1 on port 443? If not, ask the person which other address they'd like to use. Some companies and schools block this one.
- Does the computer or its network belong to a company or a school? If so, tell the person, and ask them to check with their IT department first. To that department, a lookup of a made-up name every minute can look like malware.
- Is a VPN on? If so, tell the person that the collector will measure the connection through the VPN.
- On a Mac, is Homebrew there (`brew --version`)? This guide installs Grafana with it. If it's missing, send the person to https://brew.sh. They install it themselves, because it asks for their password.
- Is port 3001 free? A new Grafana gets that port here instead of its usual 3000, because Forgejo uses 3000 too, and our Forgehand needs Forgejo there. If 3001 is taken, choose another one, such as 3002, and use it everywhere below.
- Is Grafana already installed? Then use it, with the port it already has, and leave its settings and its other dashboards alone. The one exception is on a Mac, where step 2 may add two lines to its settings. If it listens on more than 127.0.0.1, other computers may be able to see this dashboard too, so tell the person and ask before you add anything.

Don't print the computer's own addresses, the name of its wireless network, or the list of devices in the house. You don't need them.

### 2. Set up Grafana

#### On Linux

Give the person the commands from [Grafana's own instructions](https://grafana.com/docs/grafana/latest/setup-grafana/installation/) for their system. On Fedora, `sudo dnf install grafana` is enough. Ask them not to start Grafana yet, because other computers on the network could open it until the settings below are in place.

Send these commands in a message of their own. Send the long block below only when `getent group grafana` prints a line, which means that Grafana is installed.

Then make the folder `~/net-screen-setup`, copy `net-screen.json` into it, and write these three files beside it.

`settings.conf` keeps Grafana on this computer: nobody else on the network can open it, and it doesn't send usage counts to its maker or look for updates. Leave this file out if Grafana was already installed.

```ini
[Service]
Environment=GF_SERVER_HTTP_ADDR=127.0.0.1
Environment=GF_SERVER_HTTP_PORT=3001
Environment=GF_SERVER_DOMAIN=127.0.0.1
Environment=GF_SERVER_ENFORCE_DOMAIN=true
Environment=GF_ANALYTICS_REPORTING_ENABLED=false
Environment=GF_ANALYTICS_CHECK_FOR_UPDATES=false
Environment=GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false
Environment=GF_SECURITY_DISABLE_GRAVATAR=true
Environment=GF_NEWS_NEWS_FEED_ENABLED=false
Environment=GF_PLUGINS_PREINSTALL_DISABLED=true
```

`source.yaml` tells Grafana where the readings are:

```yaml
apiVersion: 1
datasources:
  - name: net-screen
    uid: net-screen
    type: frser-sqlite-datasource
    access: proxy
    jsonData:
      path: /var/lib/net-screen/network.sqlite
```

`screen.yaml` tells it where the dashboard is:

```yaml
apiVersion: 1
providers:
  - name: net-screen
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards/net-screen.json
```

Show the person the files you wrote. Then ask them to run this in their own terminal. It makes a folder that they can write to and Grafana can only read, adds the plug-in that reads SQLite files, and puts your files in place. It stops at the first error, and prints "All done." when everything worked. It can be run again at any time. If you left out `settings.conf`, leave out its line too.

```bash
(
set -e
getent group grafana || { echo "Grafana isn't installed yet. Install it first, then run this again."; exit 1; }
cd ~/net-screen-setup
sudo install -d -o "$USER" -g grafana -m 2750 /var/lib/net-screen
sudo grafana cli --homepath /usr/share/grafana --pluginsDir /var/lib/grafana/plugins plugins install frser-sqlite-datasource
sudo install -D -m 644 settings.conf /etc/systemd/system/grafana-server.service.d/net-screen.conf
sudo install -g grafana -m 640 source.yaml /etc/grafana/provisioning/datasources/net-screen.yaml
sudo install -g grafana -m 640 screen.yaml /etc/grafana/provisioning/dashboards/net-screen.yaml
sudo install -g grafana -m 640 net-screen.json /etc/grafana/provisioning/dashboards/net-screen.json
sudo systemctl daemon-reload
sudo systemctl enable grafana-server
sudo systemctl restart grafana-server
echo "All done."
)
```

On Fedora and its relatives, SELinux also decides what Grafana may read. If `getenforce` prints `Enforcing` and Grafana came from the system's own packages, the person runs this as well. It gives this one folder the label of Grafana's own files, and SELinux stays on:

```bash
sudo dnf -y install policycoreutils-python-utils
sudo semanage fcontext -a -t grafana_var_lib_t '/var/lib/net-screen(/.*)?'
sudo restorecon -R /var/lib/net-screen
```

The readings are in `/var/lib` because Grafana's service isn't allowed to look into home folders. That protects the person's files, so leave it that way. If Grafana can't read the readings, check the owner and the permissions of `/var/lib/net-screen`. Never set `ProtectHome=false`, never switch SELinux off, and never make the folder readable for everybody.

#### On a Mac

Grafana from Homebrew runs under the person's own account, so nothing here needs an administrator. The commands below install it, add the plug-in and make a folder for the readings.

If Grafana was there before, leave out the first line. `brew install` would upgrade an older Grafana, and that can delete files the person still needs.

```bash
brew install grafana
grafana cli --homepath "$(brew --prefix)/opt/grafana/share/grafana" --pluginsDir "$(brew --prefix)/var/lib/grafana/plugins" plugins install frser-sqlite-datasource
mkdir -p ~/.local/share/net-screen/grafana/datasources ~/.local/share/net-screen/grafana/dashboards
chmod 700 ~/.local/share/net-screen
```

Grafana reads its files from a folder that its settings call `provisioning`. If you've just installed Grafana, use `~/.local/share/net-screen/grafana`. If Grafana was there before, look for a `provisioning` line in `$(brew --prefix)/etc/grafana/grafana.ini`. A line that starts with `;` or `#` is only a comment and doesn't count.

- **If there is one,** use the folder it names.
- **If there is none,** Grafana uses a folder inside its own Homebrew package, and the next `brew upgrade` deletes everything in it. So don't put anything there. Tell the person, then add these two lines at the end of `grafana.ini`, with the person's own folder in the second line, and use that folder:

  ```text
  [paths]
  provisioning = /Users/NAME/.local/share/net-screen/grafana
  ```

  From then on, Grafana reads only the new folder. So look into the old one first. It's `$(brew --prefix)/opt/grafana/share/grafana/conf/provisioning`. If it holds files other than Grafana's own samples (the folder `sample`, and files whose names begin with `sample`), copy those into the new folder, with their subfolders. These files can contain passwords, so copy them without printing them, and to find the old path, search for that path only. If one of them names a path in the old folder, change that path to the new one.

Put the three files from the Linux part there, without `settings.conf`:

- `source.yaml` as `datasources/net-screen.yaml`
- `screen.yaml` as `dashboards/net-screen.yaml`
- `net-screen.json` as `dashboards/net-screen.json`

With these names, they can't overwrite the files of another dashboard. In both YAML files, `path` has to be a full path on this Mac: `/Users/NAME/.local/share/net-screen/network.sqlite` for the readings, and the full path of `net-screen.json` for the dashboard.

If Grafana was there before, change nothing else in `grafana.ini`. If you've just installed Grafana, add these lines at the end of `$(brew --prefix)/etc/grafana/grafana.ini`, with the person's own folder in the first setting:

```ini
[paths]
provisioning = /Users/NAME/.local/share/net-screen/grafana
[server]
http_addr = 127.0.0.1
http_port = 3001
domain = 127.0.0.1
enforce_domain = true
[analytics]
reporting_enabled = false
check_for_updates = false
check_for_plugin_updates = false
[security]
disable_gravatar = true
[news]
news_feed_enabled = false
[plugins]
preinstall_disabled = true
```

Then run `brew services restart grafana`.

#### The password

Skip this part if Grafana was there before, because the person already has a password.

A new Grafana starts with the name `admin` and the password `admin`. Ask the person to open http://127.0.0.1:3001 now, sign in with those, and choose a password of their own when Grafana asks. They shouldn't skip that step, and they shouldn't tell you the password.

Check that the old password no longer works. This has to print `401`:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -u admin:admin http://127.0.0.1:3001/api/user
```

### 3. Write the collector

It's one Python program that uses only Python's own library and the system's `ping` and `curl`, and on a Mac also `route`. It has two jobs, and a timer for each: **the check**, once a minute, and **the speed test**, four times a day. Each time a timer starts it, the program does that one job, adds one row to the SQLite file and ends.

#### The check

| Reading | How |
|---|---|
| Is there a network? | Yes if the computer has a default route: a line for 0.0.0.0 in `/proc/net/route` or for ::/0 in `/proc/net/ipv6_route` on Linux. Leave out lines for the device `lo`: Linux always lists one for ::/0, even without a network. On a Mac, look for a line `gateway:` or a line `interface:` in the answer of `route -n get default`. Either one is enough, because with a VPN there may be no `gateway:`. Don't go by the exit code, which is 0 even without a route, and don't ask `netstat` as well. If there's no default route, the internet and the name lookup are "no", and the router stays empty. |
| Does the router answer? | One `ping`, started by its full path, to the gateway of the default route. With a VPN there may be no router to ask, and then you don't ping and leave the value empty. On a Mac, take the address from the line `gateway:` only if it's a plain IPv4 address and the line `interface:` doesn't start with `utun`. Otherwise you'd ping the VPN's tunnel and call the router dead. On Linux, a gateway of 0.0.0.0 or :: means that there is none. The computer itself answers a ping to 0.0.0.0, so the router would always look fine. `ping -W` counts seconds on Linux and milliseconds on a Mac, so write `-W 1000` there, and stop the command after 5 seconds. Some routers never answer a ping. As long as this one never has, leave the value empty and don't write "no". Then the dashboard can't tell whose fault an outage was, so tell the person. |
| Does the internet answer? | Open a TCP connection to 1.1.1.1 on port 443 and close it again. If there's no connection after 2 seconds, try 9.9.9.9, then 2606:4700:4700::1111 and 2620:fe::fe. One that answers is enough. The time it took to open is the answer time. |
| Does name lookup work? | Send a DNS question over UDP to the name servers in `/etc/resolv.conf`, one after the other, 3 seconds each. Ask for a new random name every time, always with the same start, such as `net-check-4f0c9a1be27d5538.example.com`. Connect the socket to that one server, and accept only an answer that carries the number of your question. Read nothing else from it but the code. An answer that says the name doesn't exist (code 3) is good, and so is code 0. Any other code, or none, is "no". If `/etc/resolv.conf` is missing, you couldn't look, so leave the value empty. |

Don't use Python's `getaddrinfo` for the name lookup: it can answer from memory while the connection is down, and it has no time limit.

**Look twice before you write "no".** If the internet or the name lookup fails, wait 10 seconds and do the whole check once more. Write only the second result. If the previous reading is more than 3 minutes old, the computer has probably just woken up and its network isn't ready yet, so wait 30 seconds instead of 10.

**If the whole check took more than 80 seconds, throw the result away and write nothing.** A check is normally done sooner, even when nothing answers, so the computer probably fell asleep in the middle. Measure this with `time.time()`, because other clocks can stop while the computer sleeps.

#### The speed test

Write this part only if the person said yes to it. Use `curl`, just as it is, because the server refuses Python's own requests. Start it with `-q` as the very first argument, or it reads the person's own `~/.curlrc` and may send what's in there. Add `--proto =https` and `-o /dev/null`, let `-w` print only the code, the bytes and the times, and never use `-L` or `-k`. Never pretend to be a browser, and if the server refuses `curl` too, write `failed`.

1. Get 1 MB from `https://speed.cloudflare.com/__down?bytes=1000000`. From this you know roughly how fast the connection is.
2. Get four pieces at the same time, each so large that all four together take about 5 seconds, but never more than 25 MB each. A larger piece may be refused.
3. Do the same for the other direction: send 1 MB of zeros to `https://speed.cloudflare.com/__up`, then four pieces at once, never more than 10 MB each.

Give every transfer 20 seconds at most. Count only transfers that finished with code 200. The speed is their bytes times 8, divided by the seconds from the start of the first one (`time_pretransfer`) to the end of the last one (`time_total`). Now and then the server accepts a connection and then sends nothing, although the line is fine. So if the first 1 MB fails, try it once more, and of the four pieces, three that finish are enough. If the 1 MB fails twice, or fewer than three pieces finish, that direction has no number and the result is `failed`. Then don't measure again before the next turn.

`curl` can print the answer's headers, and they contain the person's internet address. Don't print or store them.

Above about 500 Mbit/s, the pieces are too short for an exact number, and the result comes out too low. If that's the case here, tell the person. The dashboard still shows when the connection gets slower.

When a computer wakes up, it may start every speed test it missed while it was asleep. So don't measure if the last test is less than 3 hours old.

While the speed test runs, the check has to skip its turn, because the line is full and would look slow. Use a lock that the system releases when the program ends (`fcntl.flock`), on a file in `~/.local/share/net-screen`, not in `/tmp`. If the lock were only a file that exists, it would still be there after a crash, and the check would never run again.

#### What it writes

On Linux the file is `/var/lib/net-screen/network.sqlite`, on a Mac `~/.local/share/net-screen/network.sqlite`. Use exactly these tables, because the dashboard reads them by name:

```sql
CREATE TABLE net_check (            -- one row for each check
  ts_epoch    REAL NOT NULL,        -- Unix time in seconds, UTC
  link_ok     INTEGER,              -- 1 yes, 0 no, empty if you couldn't look
  router_ok   INTEGER,
  router_ms   REAL,                 -- milliseconds, empty if there was no answer
  internet_ok INTEGER,
  internet_ms REAL,
  dns_ok      INTEGER,
  dns_ms      REAL
);
CREATE TABLE net_speed (            -- one row for each speed test
  ts_epoch  REAL NOT NULL,
  result    TEXT NOT NULL,          -- ok or failed, nothing else
  down_mbps REAL,                   -- million bits per second
  up_mbps   REAL,
  used_b    INTEGER                 -- bytes in both directions together
);
CREATE INDEX net_check_time ON net_check (ts_epoch);
CREATE INDEX net_speed_time ON net_speed (ts_epoch);
```

#### Rules for the collector

- **"No" and "couldn't look" are different things.** Write 0 only if you asked and got no answer. If `ping` is missing or isn't allowed, or your own program fails, leave the value empty (NULL).
- **Store only what's in these tables.** Never store an address, the name of a network or a device, or the text of an error.
- **Talk only to the addresses on this page:** the router with one ping, the four addresses above or the ones the person chose instead, the computer's own name servers, and speed.cloudflare.com. Never search the network for other devices.
- **Run without administrator rights.** The collector may start only the system's own tools, by their full path and with a time limit. Never build a command out of something it has read. The one exception is the router's address: check that it is an address, and start `ping` with a list of arguments, never through a shell. If it isn't an address, as can happen with a VPN on a Mac, leave the router empty.
- **Keep the file readable for Grafana.** On Linux, create it with the permissions 0640. If you change them to 0600, Grafana can't read the file and the dashboard stays empty. A new file in that folder gets the group `grafana` automatically. On a Mac, use 0600.
- **Use SQLite's normal journal, not WAL.** With WAL, a program that can only read the folder, like Grafana, may fail to open the database.
- **Once an hour, delete checks older than 60 days** and speed tests older than a year.

#### Start it

Put the program into `~/.local/share/net-screen/`. This is stop 2: the whole program goes into your message, and you wait for the yes. Then run the check twice by hand and compare it with `ping -c 5 1.1.1.1`, or with the address the person chose instead. The answer times should be close to each other. If the person said yes to the speed test, run it once, and ask them to compare it with https://speed.cloudflare.com in their browser. That uses more data, and the page has its own terms. Show them your numbers.

When the numbers agree, let the system start both jobs, or only the check if the person said no to the speed test. Set them up for the person's own account, which needs no administrator.

- **On Linux,** use two systemd user services, each with a timer. The check runs every minute with `AccuracySec=1s`, because systemd may otherwise start it up to a minute late. The speed test runs at 07:00, 12:00, 17:00 and 22:00 with `RandomizedDelaySec=2h`, so that not everybody measures at the same moment. Give both services `Nice=19` and `MemoryMax=256M`. Give the check `TimeoutStartSec=90`, and the speed test `TimeoutStartSec=150`.
- **On a Mac,** use two LaunchAgents: one with `StartInterval` set to 60, and one with `StartCalendarInterval` for the same four times. There the program waits a random time of up to 2 hours before it measures. It must take the lock only after that wait, or no check would run during all that time. When you run it by hand, it shouldn't wait. Set `Nice` to 19 for both. If macOS asks whether Python may find devices on the local network, the person should say yes. Otherwise the router and the name lookup stay "no".

They run while the person is signed in. If the person wants them to keep running on Linux after signing out, they can run `loginctl enable-linger`.

### 4. Check that it works

Wait three minutes, then ask the person to open http://127.0.0.1:3001/d/net-screen. The panel "Answer time" should show its first points.

Then ask them to try it out: they switch the network off for three minutes, and on again. If you need the internet to work, or reach this computer through that network, tell them beforehand that they won't hear from you until it's back.

The dashboard should show these minutes as a yellow block, "no network". An empty place means something else: nothing was checked then, because the computer was off or asleep. On a Mac that goes to sleep, such places are normal.

Finish by telling the person what you installed and where each part is. On Linux, you can delete `~/net-screen-setup` now.

## Remove it again

First stop the collector. On Linux, disable its timers, then delete them and their services. On a Mac, unload its LaunchAgents, then delete them. Then remove the dashboard from Grafana. If Grafana uses another port than 3001 on this computer, change the number in the steps below.

**On Linux,** the person runs this. The first command tells Grafana to forget where the readings were. Without it, Grafana would keep that entry:

```bash
printf 'apiVersion: 1\ndeleteDatasources:\n  - name: net-screen\n    orgId: 1\n' | sudo tee /etc/grafana/provisioning/datasources/net-screen.yaml
sudo rm /etc/grafana/provisioning/dashboards/net-screen.yaml /etc/grafana/provisioning/dashboards/net-screen.json
sudo rm -r /var/lib/net-screen
sudo systemctl restart grafana-server
curl -s -o /dev/null --retry 60 --retry-delay 1 --retry-connrefused http://127.0.0.1:3001/api/health
sudo rm /etc/grafana/provisioning/datasources/net-screen.yaml
```

If you gave the folder a label for SELinux, they also run `sudo semanage fcontext -d '/var/lib/net-screen(/.*)?'`.

**On a Mac,** you can do this yourself:

1. In Grafana's `provisioning` folder, replace everything in `datasources/net-screen.yaml` with the four lines that the first command above writes, from `apiVersion` to `orgId`.
2. Delete `net-screen.yaml` and `net-screen.json` from the `dashboards` folder there.
3. Run `brew services restart grafana`, and wait until http://127.0.0.1:3001 opens again.
4. Delete `datasources/net-screen.yaml`. Then look at the folder that the `provisioning` line in `grafana.ini` names. If it's `~/.local/share/net-screen/grafana` or the `grafana` folder of another dashboard in `~/.local/share`, and there are no files left in it, take the line out and delete that folder. If the folder it was in is empty now, delete that one too.
5. Run `brew services restart grafana` once more.

On both systems, delete `~/.local/share/net-screen` at the end. On a Mac, keep the `grafana` folder in it if there are still files in that folder.

If you installed Grafana for this dashboard, and it doesn't show any others, ask whether the person wants to keep it. If they do, leave its settings as they are, because they make sure that only this computer can open it. On Linux, those are in `/etc/systemd/system/grafana-server.service.d/net-screen.conf`, or in `pc-screen.conf` or `router-screen.conf` there if another of our dashboards was set up first.

If they don't want it any more, remove Grafana the same way it was installed. On a Mac, run `brew services stop grafana` first. On Linux, that settings file stays behind, so the person then deletes it too. It's called `pc-screen.conf` or `router-screen.conf` if another of our dashboards was set up first, so look which of the three is there, and put that name into the command. Leave all other files in that folder alone, because they aren't from our guides:

```bash
sudo rm /etc/systemd/system/grafana-server.service.d/net-screen.conf
sudo systemctl daemon-reload
```
