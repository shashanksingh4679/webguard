# WEBGUARD — Known Limitations

WEBGUARD is currently under active development. This document explains its current protection boundaries so that users understand what the software can and cannot do.

## 1. Platform Coverage

- Current development focus: Windows.
- Supported browser targets: Google Chrome and Microsoft Edge.
- Android protection is planned but not yet implemented.
- iOS protection is planned for a future stage.
- Independent, system-wide Windows protection is not currently implemented.

## 2. Browser Protection

WEBGUARD currently relies on its browser extension and local protection agent.

- Browser protection depends on the extension being installed and enabled.
- Private browsing protection requires the relevant browser permission.
- Removing or disabling the extension removes its browser protection.
- Other browsers and applications are not protected by the current browser integration.

## 3. URL Analysis

- URL analysis uses the existing local analysis engine.
- Analysis of previously unknown URLs may occur after navigation has started.
- If the local agent is unavailable, unknown URLs may not be checked.
- A URL that receives a low-risk result is not guaranteed to be safe.

## 4. Threat Intelligence

- Protection depends on the availability and freshness of configured threat intelligence feeds.
- Feed coverage is incomplete and cannot identify every malicious website.
- Expired or unavailable threat intelligence can reduce protection.
- Feed licensing and commercial-use permissions must be respected.
- A website absent from the threat database should not be assumed safe.

## 5. Agent Availability

The browser extension communicates with a local protection agent.

If the agent stops, crashes, becomes unresponsive, or cannot start, URL analysis may become unavailable.

Recognized threats already covered by active browser blocking rules may remain blocked while those rules remain installed and valid. This does not mean all browsing remains protected.

## 6. Security Boundaries

WEBGUARD is not currently:

- A replacement for antivirus software.
- A replacement for Windows Defender or a firewall.
- A complete Windows-wide network protection system.
- A guarantee against phishing, malware, scams, or data theft.
- A certified enterprise endpoint security solution.

## 7. Beta Software Warning

Experimental software may contain defects, incomplete functionality, or unexpected behaviour.

Users should:

- Keep Windows and their browsers updated.
- Keep existing security protections enabled.
- Avoid relying on WEBGUARD as their only security measure.
- Report suspected vulnerabilities responsibly.

## 8. Future Development

Potential future improvements include:

- Independent Windows background protection.
- Improved threat intelligence coverage and reliability.
- Android DNS/VPN-based protection.
- Future iOS support.
- Unified security dashboard.
- Improved agent recovery and protection-status reporting.

These are development goals, not currently available features.

---

**Last updated:** December 2026  
**Project:** WEBGUARD  
**Status:** Early development / beta preparation
