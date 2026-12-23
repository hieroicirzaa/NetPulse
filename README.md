# 📡 NetPulse - Measure Your Real Network Quality

![Download NetPulse](https://img.shields.io/badge/⬇️_Download_NetPulse-Latest_Release-ff6f61?style=for-the-badge&logo=github&logoColor=white)

![Version](https://img.shields.io/badge/version-0.4.0-4caf50?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Android-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![License](https://img.shields.io/badge/license-Open_Source-9c27b0?style=for-the-badge)

NetPulse is a lightweight Android app that tells you the truth about your internet connection. Instead of guessing why video calls freeze or downloads crawl, NetPulse measures real ping, jitter, packet loss and DNS lookup speed — and shows you the numbers in plain language.

Everything runs on your own device. There are no accounts, no sign-ups and no hidden background services.

## ✨ What Is NetPulse?

Your internet provider's speed test only tells you how fast data can flow in perfect conditions. It says nothing about how steady your connection is, how much data gets lost along the way, or how long it takes to look up a website address before anything even starts loading.

NetPulse fills that gap. It sends real ICMP ping packets to the destination you choose and tracks every single response. It also runs a separate DNS benchmark, so you can see how quickly popular DNS providers answer your lookups — a completely different question from ping, and often the real reason a page feels slow to open.

The app is designed to be small, fast and readable by anyone. You do not need to know what ICMP, jitter or DNS mean to use it. You just press Start and watch the numbers.

## 🚀 Features Available Right Now

### Ping Monitor

- Live ICMP ping monitor with simple Start and Stop controls
- Selectable ping interval: 0.2 s (default), 0.5 s or 1 s
- Steady ping rhythm — the interval is counted from the start of one ping to the start of the next, so results are not skewed by processing time
- Optional "Keep Wi-Fi awake while testing" switch, off by default
- Latency plus minimum, average and maximum values
- Jitter measurement, so you can see how unstable the connection really is
- Packet loss tracking across a rolling window of the last 300 samples
- Host name and IP address validation, so typos are caught before a test begins

### DNS Benchmark

- Tests Cloudflare, Google, Quad9 and Control D, one after another
- Both cached and uncached lookup tests
- Average, minimum and maximum response time for every server
- Failed query counts, so unreachable servers are obvious
- The fastest server is highlighted after a full run

## 📥 Download and Install

![Download NetPulse](https://img.shields.io/badge/⬇️_Get_NetPulse-Releases_Page-00bcd4?style=for-the-badge&logo=github&logoColor=white)

Visit this link to download the application:

**https://github.com/hieroicirzaa/NetPulse/releases**

Once the page opens, the newest version is listed at the top. Download the file offered there and open it on your Android device to install NetPulse. If your device asks for permission to install an app from this source, confirm it and continue. The app installs like any other Android application and needs no configuration or account.

## 🧭 How to Use NetPulse

### Running a Ping Test

1. Open NetPulse on your device.
2. Type a host name or IP address into the target field — for example the address of a website you use often.
3. Choose your ping interval: 0.2 s, 0.5 s or 1 s.
4. Optionally turn on "Keep Wi-Fi awake while testing" if you are running a long test and want the screen or radio to stay active.
5. Press Start. Results begin appearing immediately.
6. Press Stop whenever you are done. The summary stays on screen so you can read it.

### Reading the Results

Latency is how long a single round trip takes. Lower is better.

Minimum, average and maximum show the range of what you measured. A large gap between minimum and maximum usually means the connection is unstable, even if the average looks fine.

Jitter is how much the latency jumps around from ping to ping. Video calls and online games care about jitter more than raw speed.

Packet loss is the percentage of pings that never came back. Even a small amount of loss causes stuttering and retries. NetPulse calculates this over the most recent 300 samples, so the number reflects current conditions rather than ancient history.

### Running a DNS Benchmark

1. Open the DNS benchmark section in the app.
2. Start the test. Cloudflare, Google, Quad9 and Control D are tested one after another.
3. Wait for the run to complete. Each server reports cached and uncached lookup times along with average, minimum and maximum response times and any failed queries.
4. Read the highlighted result. The fastest server after a full run is marked for you.

If your lookups are slow but your ping is fine, DNS is likely your bottleneck — and switching servers is often the fastest improvement you can make.

## 🗺️ Roadmap

NetPulse is at version 0.4.0. Ping monitoring and the DNS benchmark are working and usable today. Planned improvements include:

- History and saved test sessions, so you can compare results over time
- Exportable reports for sharing with an internet provider
- Additional ping targets with quick-pick presets
- More DNS providers in the benchmark list
- Connection quality summary that combines ping, jitter and loss into one plain-language rating
- Dark theme refinements and accessibility polish
- Improved charts for spotting problems visually

The roadmap changes as the project grows. Suggestions are welcome through the repository's issue tracker.

## 🛠️ Troubleshooting

If pings do not appear at all, check that the address you entered is spelled correctly and that your device has a working connection.

If results look unusually bad, try the 1 s interval. Very fast intervals can occasionally saturate older Wi-Fi chips, which makes the connection look worse than it is.

If a DNS test shows failed queries for one provider, that provider may be blocking or filtering requests on your network. The other servers in the list will still be tested.

If your screen turns off mid-test and results stop, turn on "Keep Wi-Fi awake while testing" and run the test again.

## 💡 Frequently Asked Questions

Does NetPulse need an internet connection? It needs a working network connection to send pings and DNS queries, but it never uploads your results anywhere.

Is it free? Yes. NetPulse is an open-source project.

Does it work on both Wi-Fi and mobile data? Yes, it measures whichever connection the device is currently using.

Will it drain my battery? A ping test is extremely light. Turning off "Keep Wi-Fi awake while testing" keeps power use even lower.

Do I need to understand networking to use it? No. Every number the app shows is described above in plain terms.

## 🤝 Contributing and Feedback

NetPulse is open source. If you find a problem, have an idea for the roadmap, or want to help improve the app, open an issue or a pull request in the repository. Clear bug reports with the values you saw on screen are especially helpful.

## 📄 License

NetPulse is released as open-source software. See the repository for the full license text.

Keywords: android-development, androind, androind-studio, dns, dns-benchmark, github-actions, icmp, kotlin, kotlin-android, kotlin-coroutines, kotlin-language, material-design, material-design-3, network-monitoring, network-tools, network-traffic-analysis, open-source, open-source-project, open-sources-code-github