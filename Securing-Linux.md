The Linux PC for the test bed should only need basic security rules applied. Taken from the Ubuntu Wiki for Basic Security:

```
1. immediately install security updates when you're notified;
2. do not install antivirus, as you *really* don't need it in Linux;unless you share files with Windows
3. enable the firewall (sudo ufw enable) without further tweaks;
4. stick to the official repo's as much as possible, and only deviate from them when strictly necessary and with much caution;
5. keep Java (both openJDK and Oracle Java) disabled by default in your browser, and only enable it when needed;
6. use Wine with caution;
7. and most important of all: use your common sense. The biggest security threat is generally found between keyboard and chair.
```

All of these rules should be sufficient for securing the Linux device. It is also highly recommended that this test bed is only operational in an isolated network. There is no real need for internet connectivity, therefore it is the recommendations of the creators that it is not connected at all.

More resources on securing Linux can be found:

```
https://wiki.ubuntu.com/BasicSecurity
https://wiki.archlinux.org/index.php/Security
```