# Your computer in Grafana

This gives you a dashboard in your browser that shows how busy your computer has been: processor, memory, disk, network and graphics. On Linux, the graphics part only works with a card from NVIDIA or AMD. You also see temperatures and fan speeds, if your computer reports them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/computer-dark.png">
  <img src="images/computer-light.png" width="830" alt="The dashboard. At the top it shows how busy the processor is now, how much memory is in use, whether memory is running short, and how old the newest reading is. Below are charts of the last six hours for the processor, memory, load, network, disk and temperatures.">
</picture>

*The figures in this picture are made up. It shows the upper part of the dashboard. Further down come the fans, the graphics card and a list of your computer's parts.*

You don't have to set it up by hand. Your AI does it with you.

**What you need:**

- **An AI that can run commands on your computer,** such as [Claude Code](https://claude.com/product/claude-code). A chat in the browser can't do this.
- **Linux or a Mac,** with up to 2.5 GB of free disk space, nearly all of it for Grafana.
- **[Grafana](https://grafana.com/oss/grafana/),** the free program that draws the dashboard. If you already have it, your AI uses that one. If not, your AI sets it up with you. Either way, it also adds a [plug-in](https://grafana.com/grafana/plugins/frser-sqlite-datasource/) that Grafana needs to show your readings.
- **[Python 3](https://www.python.org) and `curl`.** Most computers have both already. If one is missing, your AI tells you.
- **On a Mac, [Homebrew](https://brew.sh),** because your AI installs Grafana with it.

You don't need any of the [Cy130rg](https://cy130rg.com) tools for this.

The commands on this page were tried on Ubuntu 24.04, Debian 13, Fedora 45 and macOS 26.3. Grafana was version 13.4 there, or 12.4 on Fedora, and Python was between 3.9 and 3.15. The plug-in was version 4.1.3 on Linux. Linux on a computer with an ARM processor, such as a Raspberry Pi, hasn't been tried.

**Point your AI at this:**

> Set up the Grafana dashboard for this computer from https://github.com/Cy130rg/guides/blob/v3/grafana/computer.md. Read the whole page word for word, not a summary. Follow the page, and let me run anything that needs an administrator.

Your AI asks you twice before it goes on: once when it has a plan, and again before it starts the small program it writes to take the readings. On Linux, you also run a few commands yourself.

The readings stay on your computer, and anything older than 14 days is deleted. If you don't want the dashboard any more, your AI can remove it with the last part of this page. While your AI sets this up, everything it reads goes to the company behind it, just as in any other session.

---

## For the AI

Read this whole page word for word before you start. If you only have a summary or a part of it, download the page and read all of it.

You'll put three things together:

- **Grafana**, which shows the dashboard in the browser.
- **The dashboard itself**, `pc-screen.json`. You'll find it in the same folder as this page. Make sure both are from the same version.
- **A small collector**, which you write for this computer. It takes a reading every 15 seconds and stores it in an SQLite file that Grafana reads.

You stop twice and wait for the person's answer.

**Stop 1, before anything is written.** Do step 1, then tell the person in a few sentences what you're going to do, how much space it takes and which commands they'll have to run themselves. End with the question whether you may go ahead. Until they say yes, write no file, not even a test.

**Stop 2, before the collector runs for the first time.** Send a message that contains the whole program, every line of it, in a code block. Say where it goes, and ask whether you may start it. Until they say yes, don't run it, not even as a test.

Everything that needs an administrator is run by the person. Never use `sudo` yourself, not even to read something, and not even if this computer doesn't ask for a password. If you need to see a log, give the person the command.

The person sees only your messages, not the files you write or the commands you run. When this page says to show them something, put the whole text into your message.

### 1. Look at the computer first

Find out these things without changing anything:

- Which system is it, and which of the readings in step 3 can you get without an administrator?
- Are Python 3 and `curl` there? On a Mac, `python3` may only open a window that offers to install Apple's developer tools. If so, ask the person whether they want that.
- On a Mac, is Homebrew there (`brew --version`)? This guide installs Grafana with it. If it's missing, send the person to https://brew.sh. They install it themselves, because it asks for their password.
- Is port 3001 free? A new Grafana gets that port here instead of its usual 3000, because Forgejo uses 3000 too, and our Forgehand needs Forgejo there. If 3001 is taken, choose another one, such as 3002, and use it everywhere below.
- Is Grafana already installed? Then use it, with the port it already has, and leave its settings and its other dashboards alone. The one exception is on a Mac, where step 2 may add two lines to its settings. If it listens on more than 127.0.0.1, other computers may be able to see this dashboard too, so tell the person and ask before you add anything.

### 2. Set up Grafana

#### On Linux

Give the person the commands from [Grafana's own instructions](https://grafana.com/docs/grafana/latest/setup-grafana/installation/) for their system. On Fedora, `sudo dnf install grafana` is enough. Ask them not to start Grafana yet, because other computers on the network could open it until the settings below are in place.

Send these commands in a message of their own. Send the long block below only when `getent group grafana` prints a line, which means that Grafana is installed.

Then make the folder `~/pc-screen-setup`, copy `pc-screen.json` into it, and write these three files beside it.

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
  - name: pc-screen
    uid: pc-screen
    type: frser-sqlite-datasource
    access: proxy
    jsonData:
      path: /var/lib/pc-screen/metrics.sqlite
```

`screen.yaml` tells it where the dashboard is:

```yaml
apiVersion: 1
providers:
  - name: pc-screen
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards/pc-screen.json
```

Show the person the files you wrote. Then ask them to run this in their own terminal. It makes a folder that they can write to and Grafana can only read, adds the plug-in that reads SQLite files, and puts your files in place. It stops at the first error, and prints "All done." when everything worked. It can be run again at any time. If you left out `settings.conf`, leave out its line too.

```bash
(
set -e
getent group grafana || { echo "Grafana isn't installed yet. Install it first, then run this again."; exit 1; }
cd ~/pc-screen-setup
sudo install -d -o "$USER" -g grafana -m 2750 /var/lib/pc-screen
sudo grafana cli --homepath /usr/share/grafana --pluginsDir /var/lib/grafana/plugins plugins install frser-sqlite-datasource
sudo install -D -m 644 settings.conf /etc/systemd/system/grafana-server.service.d/pc-screen.conf
sudo install -g grafana -m 640 source.yaml /etc/grafana/provisioning/datasources/pc-screen.yaml
sudo install -g grafana -m 640 screen.yaml /etc/grafana/provisioning/dashboards/pc-screen.yaml
sudo install -g grafana -m 640 pc-screen.json /etc/grafana/provisioning/dashboards/pc-screen.json
sudo systemctl daemon-reload
sudo systemctl enable grafana-server
sudo systemctl restart grafana-server
echo "All done."
)
```

On Fedora and its relatives, SELinux also decides what Grafana may read. If `getenforce` prints `Enforcing` and Grafana came from the system's own packages, the person runs this as well. It gives this one folder the label of Grafana's own files, and SELinux stays on:

```bash
sudo dnf -y install policycoreutils-python-utils
sudo semanage fcontext -a -t grafana_var_lib_t '/var/lib/pc-screen(/.*)?'
sudo restorecon -R /var/lib/pc-screen
```

The readings are in `/var/lib` because Grafana's service isn't allowed to look into home folders. That protects the person's files, so leave it that way. If Grafana can't read the readings, check the owner and the permissions of `/var/lib/pc-screen`. Never set `ProtectHome=false`, never switch SELinux off, and never make the folder readable for everybody.

#### On a Mac

Grafana from Homebrew runs under the person's own account, so nothing here needs an administrator. The commands below install it, add the plug-in and make a folder for the readings.

If Grafana was there before, leave out the first line. `brew install` would upgrade an older Grafana, and that can delete files the person still needs.

```bash
brew install grafana
grafana cli --homepath "$(brew --prefix)/opt/grafana/share/grafana" --pluginsDir "$(brew --prefix)/var/lib/grafana/plugins" plugins install frser-sqlite-datasource
mkdir -p ~/.local/share/pc-screen/grafana/datasources ~/.local/share/pc-screen/grafana/dashboards
chmod 700 ~/.local/share/pc-screen
```

Grafana reads its files from a folder that its settings call `provisioning`. If you've just installed Grafana, use `~/.local/share/pc-screen/grafana`. If Grafana was there before, look for a `provisioning` line in `$(brew --prefix)/etc/grafana/grafana.ini`. A line that starts with `;` or `#` is only a comment and doesn't count.

- **If there is one,** use the folder it names.
- **If there is none,** Grafana uses a folder inside its own Homebrew package, and the next `brew upgrade` deletes everything in it. So don't put anything there. Tell the person, then add these two lines at the end of `grafana.ini`, with the person's own folder in the second line, and use that folder:

  ```text
  [paths]
  provisioning = /Users/NAME/.local/share/pc-screen/grafana
  ```

  From then on, Grafana reads only the new folder. So look into the old one first. It's `$(brew --prefix)/opt/grafana/share/grafana/conf/provisioning`. If it holds files other than Grafana's own samples (the folder `sample`, and files whose names begin with `sample`), copy those into the new folder, with their subfolders. These files can contain passwords, so copy them without printing them, and to find the old path, search for that path only. If one of them names a path in the old folder, change that path to the new one.

Put the three files from the Linux part there, without `settings.conf`:

- `source.yaml` as `datasources/pc-screen.yaml`
- `screen.yaml` as `dashboards/pc-screen.yaml`
- `pc-screen.json` as `dashboards/pc-screen.json`

With these names, they can't overwrite the files of another dashboard. In both YAML files, `path` has to be a full path on this Mac: `/Users/NAME/.local/share/pc-screen/metrics.sqlite` for the readings, and the full path of `pc-screen.json` for the dashboard.

If Grafana was there before, change nothing else in `grafana.ini`. If you've just installed Grafana, add these lines at the end of `$(brew --prefix)/etc/grafana/grafana.ini`, with the person's own folder in the first setting:

```ini
[paths]
provisioning = /Users/NAME/.local/share/pc-screen/grafana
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

We run a collector like this on our own Linux computer. It's one Python program that uses only Python's own library. A timer starts it about every 15 seconds. It takes one reading, adds it to the SQLite file and ends. **Write one that works the same way,** and use whatever this computer's system offers.

#### Where it reads

| Reading | On Linux |
|---|---|
| Processor, all cores together | `/proc/stat` |
| Load | `/proc/loadavg` |
| Memory and swap | `/proc/meminfo`. Used memory is the total minus what's available. |
| How long programs had to wait for memory | `/proc/pressure/memory`. Some systems don't have it. |
| Network | `/proc/net/dev`. Count only real network cards, the ones with a `/sys/class/net/NAME/device`. Otherwise traffic through a VPN or a container counts twice. |
| Disk | `/proc/diskstats`. Count only whole disks, the ones with a `/sys/block/NAME/device`, and not their partitions. A sector there is always 512 bytes. |
| NVIDIA card | `nvidia-smi --query-gpu=index,name,utilization.gpu,memory.used,memory.total,temperature.gpu,power.draw,power.limit --format=csv,noheader,nounits` |
| AMD card | `gpu_busy_percent`, `mem_info_vram_used` and `mem_info_vram_total` (both in bytes) in `/sys/class/drm/card*/device/`, and its temperature and power in the `hwmon` folder there |
| Temperatures and fans | `/sys/class/hwmon/`. The file `name` in each folder says which chip it is. Temperatures are in thousandths of a degree. |
| Models of the parts | Motherboard and BIOS: `board_vendor`, `board_name` and `bios_version` in `/sys/class/dmi/id/`. Processor: `/proc/cpuinfo`. Disks: `/sys/block/NAME/device/model`. For memory, write its size. |

If one part has several temperatures, store the highest one. If the computer has several parts of the same kind, number them, as in `disk 1` and `disk 2`. The table `part` has only one row for each kind, so write the models of all disks into the row `disk`, with commas between them.

On a Mac, these need no administrator:

| Reading | On a Mac |
|---|---|
| Processor | `top -l 2 -n 0 -s 1`: the **second** line with "CPU usage", user plus sys |
| Load | `sysctl -n vm.loadavg` |
| Memory | `sysctl -n hw.memsize`, and `vm_stat` for the rest. Used is anonymous minus purgeable, plus wired, plus occupied by compressor, each times the page size that `vm_stat` names. |
| Swap | `sysctl -n vm.swapusage` |
| Network | `netstat -ibn`: only the `<Link` lines of the `en` cards |
| Disk | `ioreg -r -c IOBlockStorageDriver -w 0`: "Bytes (Read)" and "Bytes (Write)" |
| Graphics | `ioreg -r -d 1 -c IOAccelerator -w 0`: "Device Utilization %" and "In use system memory" |
| Models of the parts | `sysctl -n machdep.cpu.brand_string hw.model`. Don't use `system_profiler`: it prints the serial number. |

`netstat` and `ioreg` also print the addresses of the network cards and the names of the disks. Cut their output down to the lines you need in the same command, for example with `grep`, so that the rest never reaches this conversation.

Temperatures need an administrator on a Mac, so leave them out.

If a source is missing on this computer, look for another one that needs no administrator, or leave the value empty. In a virtual machine, many values are missing or look odd, and that's fine.

For the processor, the network and the disks, the system only gives totals since the computer was started. To get a percentage or bytes per second, subtract the totals of the previous reading. Keep those in a small file, `~/.local/share/pc-screen/last.json`, together with the time the computer was started (`btime` in `/proc/stat`, or `sysctl -n kern.boottime` on a Mac). The very first reading has nothing to compare with, so leave these values empty there. Do the same for the first reading after a restart, because the totals begin again at zero, and for the first reading after a gap of more than 5 minutes.

If a tool hangs or fails, leave its value empty and store the rest of the reading.

#### What it writes

On Linux the file is `/var/lib/pc-screen/metrics.sqlite`, on a Mac `~/.local/share/pc-screen/metrics.sqlite`. Use exactly these tables, because the dashboard reads them by name:

```sql
CREATE TABLE resource_samples (
  id                 INTEGER PRIMARY KEY AUTOINCREMENT,
  host               TEXT NOT NULL,    -- always 'pc', never the computer's name
  ts_epoch           REAL NOT NULL,    -- Unix time in seconds, UTC
  interval_s         REAL,             -- seconds since the reading before
  cpu_busy_pct       REAL,             -- 0 to 100
  cpu_iowait_pct     REAL,
  load_1m REAL, load_5m REAL, load_15m REAL,
  mem_total_b INTEGER, mem_used_b INTEGER, mem_available_b INTEGER,
  mem_cached_b INTEGER, mem_buffers_b INTEGER,
  swap_total_b INTEGER, swap_used_b INTEGER,
  psi_mem_some_avg10 REAL, psi_mem_full_avg10 REAL,
  net_rx_bps REAL, net_tx_bps REAL,    -- bytes per second
  disk_read_bps REAL, disk_write_bps REAL
);
CREATE TABLE resource_gpu (            -- one row for each graphics card
  sample_id INTEGER NOT NULL, gpu_index INTEGER NOT NULL,
  util_pct REAL, vram_used_mib REAL, vram_total_mib REAL,
  temp_c REAL, power_w REAL, power_limit_w REAL,
  PRIMARY KEY (sample_id, gpu_index)
);
CREATE TABLE resource_sensor (         -- one row for each temperature and each fan
  sample_id INTEGER NOT NULL,
  part  TEXT NOT NULL,                 -- in plain words: processor, motherboard, disk, case fan 1
  kind  TEXT NOT NULL,                 -- temp_c or fan_rpm
  value REAL,
  PRIMARY KEY (sample_id, part, kind)
);
CREATE TABLE part (                    -- what the computer is made of, written again when it changes
  name  TEXT PRIMARY KEY,              -- processor, motherboard, bios, memory, graphics card, disk
  model TEXT
);
CREATE INDEX resource_samples_time ON resource_samples (host, ts_epoch);
```

#### Rules for the collector

- **Leave a value empty (NULL) if you can't read it.** A 0 or a guess would look like a real reading.
- **Store only these readings and the models of the parts.** Never store serial numbers, or the names of programs, files, networks or people.
- **Keep it away from the network and from administrator rights.** It may start only the system's own tools, by their full path and with a time limit of 5 seconds. Never build a command out of something it has read.
- **Keep the file readable for Grafana.** On Linux, create it with the permissions 0640. If you change them to 0600, Grafana can't read the file and the dashboard stays empty. A new file in that folder gets the group `grafana` automatically. On a Mac, use 0600.
- **Use SQLite's normal journal, not WAL.** With WAL, a program that can only read the folder, like Grafana, may fail to open the database.
- **Delete readings older than 14 days, once an hour,** in all three tables that grow.

Many motherboards don't report their fans without an extra driver. If that's the case here, tell the person, and don't install one.

#### Start it

Put the program into `~/.local/share/pc-screen/`. This is stop 2: the whole program goes into your message, and you wait for the yes. Then run it twice by hand, 15 seconds apart, and compare the second reading with what the system's own tools say: `htop` or `top` and `free` on Linux, `top` or Activity Monitor on a Mac. Show the person both.

When the numbers agree, let the system start it every 15 seconds. Set it up for the person's own account, which needs no administrator.

- **On Linux,** use a systemd user service and a timer. Give the timer `AccuracySec=1s`, because systemd may otherwise start it up to a minute late. Give the service `Nice=19`, `MemoryMax=128M` and `TimeoutStartSec=12`.
- **On a Mac,** use a LaunchAgent with `StartInterval` set to 15, `Nice` to 19 and `LowPriorityIO` to true.

It runs while the person is signed in. If they want it to keep recording on Linux after they sign out, they can run `loginctl enable-linger`.

### 4. Check that it works

Wait two minutes, then ask the person to open http://127.0.0.1:3001/d/pc-screen. The curves for processor and memory should be moving. If some panels are empty, tell them which ones, and why this computer doesn't report those values.

Finish by telling the person what you installed and where each part is. On Linux, you can delete `~/pc-screen-setup` now.

## Remove it again

First stop the collector. On Linux, disable its timer, then delete the timer and its service. On a Mac, unload its LaunchAgent, then delete it. Then remove the dashboard from Grafana. If Grafana uses another port than 3001 on this computer, change the number in the steps below.

**On Linux,** the person runs this. The first command tells Grafana to forget where the readings were. Without it, Grafana would keep that entry:

```bash
printf 'apiVersion: 1\ndeleteDatasources:\n  - name: pc-screen\n    orgId: 1\n' | sudo tee /etc/grafana/provisioning/datasources/pc-screen.yaml
sudo rm /etc/grafana/provisioning/dashboards/pc-screen.yaml /etc/grafana/provisioning/dashboards/pc-screen.json
sudo rm -r /var/lib/pc-screen
sudo systemctl restart grafana-server
curl -s -o /dev/null --retry 60 --retry-delay 1 --retry-connrefused http://127.0.0.1:3001/api/health
sudo rm /etc/grafana/provisioning/datasources/pc-screen.yaml
```

If you gave the folder a label for SELinux, they also run `sudo semanage fcontext -d '/var/lib/pc-screen(/.*)?'`.

**On a Mac,** you can do this yourself:

1. In Grafana's `provisioning` folder, replace everything in `datasources/pc-screen.yaml` with the four lines that the first command above writes, from `apiVersion` to `orgId`.
2. Delete `pc-screen.yaml` and `pc-screen.json` from the `dashboards` folder there.
3. Run `brew services restart grafana`, and wait until http://127.0.0.1:3001 opens again.
4. Delete `datasources/pc-screen.yaml`. Then look at the folder that the `provisioning` line in `grafana.ini` names. If it's `~/.local/share/pc-screen/grafana` or the `grafana` folder of another dashboard in `~/.local/share`, and there are no files left in it, take the line out and delete that folder. If the folder it was in is empty now, delete that one too.
5. Run `brew services restart grafana` once more.

On both systems, delete `~/.local/share/pc-screen` at the end. On a Mac, keep the `grafana` folder in it if there are still files in that folder.

If you installed Grafana for this dashboard, and it doesn't show any others, ask whether the person wants to keep it. If they do, leave its settings as they are, because they make sure that only this computer can open it. On Linux, those are in `/etc/systemd/system/grafana-server.service.d/pc-screen.conf`, or in `net-screen.conf` or `router-screen.conf` there if another of our dashboards was set up first.

If they don't want it any more, remove Grafana the same way it was installed. On a Mac, run `brew services stop grafana` first. On Linux, that settings file stays behind, so the person then deletes it too. It's called `net-screen.conf` or `router-screen.conf` if another of our dashboards was set up first, so look which of the three is there, and put that name into the command. Leave all other files in that folder alone, because they aren't from our guides:

```bash
sudo rm /etc/systemd/system/grafana-server.service.d/pc-screen.conf
sudo systemctl daemon-reload
```
