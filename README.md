
# Aether

### A cross-platform browser built around the native experience.

Aether is an independently developed browser for macOS, Windows, and Android, designed to deliver a lightweight, privacy-focused browsing experience while respecting the design and capabilities of each platform.

Rather than forcing every platform into the same implementation, Aether uses technologies suited to each ecosystem.

## Platform Architecture

| Platform | Browser Engine | Technology |
|:---|:---|:---|
| macOS | WebKit | Swift |
| Windows | Gecko | Native Windows |
| Android | Gecko | Native Android |

Each edition is independently developed to follow its platform's interface conventions, interaction patterns, and performance requirements.

## Benchmark Results — Aether 1.9.6 (Mac Version)

We tested Aether alongside Safari and Brave to compare blocking effectiveness, browser performance, and memory usage.

| Benchmark | Safari | Brave | Aether |
|:---|---:|---:|---:|
| Turtlecute Ad Block Test | 63% | 62% | **98%** |
| Super Ad Block Test | 69% | 70% | **97%** |
| JetStream 3 | 154.23 | 164.49 | **168.54** |
| Speedometer 3.1 | 19.30 | 24.30 | **19.70** |
| Memory Usage | 2.21 GB | 2.09 GB | **1.01 GB** |

Aether achieved the highest JetStream 3 score in our comparison, alongside substantially lower visible process memory usage and stronger results in both ad-blocking tests.

*Benchmarks were conducted on the same Mac, under the same conditions.*

## Development Philosophy

Aether is built around a few simple principles:

- **Native by design:** Respect the conventions and capabilities of each operating system.
- **Privacy by default:** Built-in protection without depending on extensions.
- **Lightweight:** Keep resource usage and unnecessary overhead low.
- **Platform independence:** Use the technologies that make the most sense for each environment.

## Privacy & Data Handling

Privacy is a fundamental part of how Aether is designed.

Aether is still under active development, with individual platforms at different stages of maturity. While privacy remains a priority, Aether cannot guarantee absolute protection against websites, trackers, or other third parties.

For complete information about our data handling practices and privacy commitments, please read our [Privacy Policy](PRIVACYPOLICY.md).
## Downloads & Releases

Aether is currently in **Public Alpha**. All three platform editions are under active development, and features, performance, and compatibility may continue to evolve.

Official builds, updates, and version information are available through GitHub Releases.

**[Download Aether](https://github.com/ninjacoder26/aether/releases)**

**[Official Website](https://browseaether.vercel.app)**

## A Note to Our Users

Aether is still growing, and we know there's room for improvement. We're sorry if you encounter any inconvenience while using it.

As an early-stage project, some websites or web applications may not work perfectly, customization options are currently limited, and certain features may still be incomplete. You might also notice occasional visual inconsistencies, unexpected behaviour, or differences between platforms.

We're continuously working to make Aether more compatible, polished, and reliable.

Thank you for giving Aether a try and being part of its journey. Your patience and feedback genuinely help us make it better.

## Project Information

| Property | Details |
|:---|:---|
| Project | Aether |
| Category | Cross-platform web browser |
| Platforms | macOS, Windows, Android |
| macOS Engine | WebKit |
| Windows Engine | Gecko |
| Android Engine | Gecko |
| Development | Independent |
| Release Stage | Public Alpha |

**Licensing:** See the [LICENSE](LICENSE) file for applicable terms.

---

*Aether — An independent approach to native browsing experiences.*
