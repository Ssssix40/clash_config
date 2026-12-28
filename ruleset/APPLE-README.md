# Apple service routing

This directory contains narrow, domain-based Apple overrides for Mihomo and sing-box.

## Categories and recommended defaults

| Rule category | Mihomo group | Default | Why |
|---|---|---|---|
| core | 苹果基础服务 | DIRECT | Activation, Apple ID and APNs are sensitive to routing. |
| intelligence | Apple Intelligence | Singapore proxy | Private Cloud Compute/Siri endpoints may need overseas routing; **routing cannot enable region- or account-restricted features**. |
| relay | iCloud Private Relay | DIRECT | Separate control for Apple's relay; enabling it alongside another proxy can conflict. |
| update | 苹果系统更新 | DIRECT | Large downloads should prefer local CDN routes. |
| cloud | iCloud | DIRECT | iCloud sync and photos; China iCloud domains included. |
| media | Apple Music & TV | Default proxy | Only exact music.apple.com and tv.apple.com are included; media delivery can share Store/CDN domains. |
| store | App Store | DIRECT | Store catalog and commonly shared CDN domains. |

The order is **specific overrides first**, then upstream generic Apple geosite / ACL4SSR Apple, then broad CN/geolocation/GeoIP matches. Apple IP address rules are **fallbacks**, not suitable for distinguishing Apple services.

Apple publishes host requirements: https://support.apple.com/en-us/101555 . Hostname rules are best-effort and can change. Shared endpoints (itunes.apple.com / mzstatic.com) may serve both Store and media, so fine-grained separation is not always possible by DNS alone. The Apple Intelligence endpoint set is not a guarantee of regional availability.

All remote URLs reference `main`; before the PR merges, new rule-set URLs are not publicly served from `main`. Test the configuration on the feature branch locally or use the branch's raw URLs. After merge, refresh providers and examine Mihomo / sing-box connection logs.

For diagnostics, test Apple ID sign-in, notifications, iCloud Photos, App Store install/update, macOS updates, Apple Music playback, and Private Relay availability individually. Do not TLS-intercept Apple service connections. APNs can use TCP 5223/443 and should not be blocked by a transport-only proxy.

The `for-sing-box_momo-universal.json` config retains its existing global QUIC reject rule; the Apple domain-specific overrides are placed earlier, but non-Apple QUIC behavior is otherwise unchanged. Existing ads/custom rule precedence is intentionally preserved outside the Apple-specific overrides.
